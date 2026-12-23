 第1节：登录认证前端 Vuex 流转对接与后端 MD5 鉴权及 Token 签发设计

### 一、用户管理接口复用回顾与登录组件 `login/index.vue` 入口改造（00:00 - 09:40）

#### 1.1 昨天用户管理模块的两处核心接口复用回顾

在正式进入认证模块前，我们先回顾昨天在 `user/views.py` 中沉淀的两处接口复用设计思路——把“特例”统一归并到“通用接口”中，避免为相似业务重复编写多套 SQL 与视图接口：

- **分页查询与动态条件搜索复用（`user_page`）**：如果直接把 `username`、`email`、`is_active` 写死在 `User.objects.filter(...)` 中，当用户只传部分筛选条件或完全不传条件时，查询条件无法动态拼接。我们把“全量分页”看作“无搜索条件的分页特例”，先创建空条件对象 `q = Q()`（逻辑等价于 SQL 中的 `WHERE 1=1`，保证语法完整性），再按参数是否有值逐项通过 `&=` 动态拼接。
- **单条删除与批量删除复用（`delete`）**：单条删除本质上是只选中 1 条数据的批量删除。前端把单条删除的 `id` 也包装为列表（如 `[id]`）传入，后端 `delete` 方法统一按集合处理 `id__in=ids`，两个业务即可共用同一个接口。

```
class UserView(View):
    def delete(self, request):
        ids = CustomerUtils.get_params(request)
        # 删除用户数据  [9,8,7]  where id in (9,8,7) ===   where id =9 or id =8 or id=7
        User.objects.filter(id__in=ids).delete()
        return CustomerUtils.response_json_data(ResponseResult.success())

    # 所有数据的分页 搜索数据分页   没有条件
    def user_page(self, request):
        # 获取用户的搜索字段 username  email  state
        search_params = CustomerUtils.get_params(request)
        username = search_params.get('username')
        email = search_params.get('email')
        is_active = search_params.get('is_active')

        # 创建空条件  保证查询语法完整性
        q = Q()
        if username.strip():
            q &= Q(username__icontains=username)
        if email.strip():
            q &= Q(email__icontains=email)
        if is_active:
            q &= Q(is_active=is_active)

        users = User.objects.filter(q)
```

有了用户管理模块，系统才能维护真实账号数据；更重要的是，在 `User` 表中我们为每个用户保存了 `password` 字段（新增时默认密码 `'123456'` 经 MD5 摘要后落库），这正是接下来做用户登录认证的数据基础。

##### 1.2 改造 `src/views/login/index.vue` 的 `handleLogin` 入口

打开系统时，用户不能直接进入后台页面（如 `http://localhost:9528/#/system/user`），必须先在登录页（`http://localhost:9528/#/login`）完成身份认证。

我们先查看前端模板 `src/views/login/index.vue` 的既有结构：页面主体是一个关联了 `loginForm` 数据和 `loginRules` 校验规则的 `el-form` 表单，内部绑定用户名 `loginForm.username` 与密码 `loginForm.password`，点击“登录”按钮时通过 `@click.native.prevent="handleLogin"` 触发 `handleLogin` 方法（密码框还支持 `@keyup.enter.native="handleLogin"` 回车提交）：

```
<template>
  <div class="login-container">
    <el-form
      ref="loginForm"
      :model="loginForm"
      :rules="loginRules"
      class="login-form"
      label-position="left"
    >
      ...
      <el-button
        :loading="loading"
        type="primary"
        style="width:100%;margin-bottom:30px;"
        @click.native.prevent="handleLogin"
      >登录
      </el-button>
    </el-form>
  </div>
</template>
```

此前因为后端认证接口尚未编写，为了在开发阶段能直接进入后台调试用户/角色/部门页面，我们在 `handleLogin()` 中临时写死了 `this.$router.push({ path: '/' })`（编程式路由导航），并注释了原本的 Vuex 登录调用：

```
    handleLogin() {
      this.$refs.loginForm.validate(valid => {
        if (valid) {
          this.loading = true
          this.$router.push({ path: '/' })
          // this.$store.dispatch('user/login', this.loginForm).then(() => {
          //   this.$router.push({ path: '/' })
          //   this.loading = false
          // }).catch(() => {
          //   this.loading = false
          // })
        } else {
          console.log('error submit!!')
          return false
        }
      })
    }
```

现在我们要接入真实的后端认证，**不能在表单校验通过后无条件跳转首页**，而是必须先向后端发起认证请求：如果用户名和密码校验通过并签发回 `token`，再放行跳转首页；如果失败则停止加载转圈并留在登录页提示错误。因此我们在 `src/views/login/index.vue` 中注释掉直跳代码，恢复基于 Vuex 的条件跳转逻辑：

```javascript
    handleLogin() {
      this.$refs.loginForm.validate(valid => {
        if (valid) {
          this.loading = true
          // this.$router.push({ path: '/' })
          this.$store.dispatch('user/login', this.loginForm).then(() => {
            this.$router.push({ path: '/' })
            this.loading = false
          }).catch(() => {
            this.loading = false
          })
        } else {
          console.log('error submit!!')
          return false
        }
      })
    }
```

> **为什么登录请求不直接在组件里写 Axios 调用，而要绕道 `this.$store.dispatch('user/login', ...)`？**
> 因为登录成功后后端会返回一个用于全局身份识别的 `token`，后续在 `request.js` 请求拦截器、路由守卫以及多个业务组件中都要读取和携带这个 `token`。把登录流程托管给 Vuex 的全局 `store` 对象，就能在拿到响应后顺便把 `token` 存入全局 `state` 与本地持久化存储中，让所有组件共享登录状态。

---

#### 二、Vuex 状态管理模块化架构、`actions`/`mutations` 异步闭环与 Cookie 持久化（09:41 - 26:00）

##### 2.1 `src/store/index.js` 模块化拆分与 `namespaced` 命名空间

点击进入 `src/store/index.js`，可以看到模板并没有把全项目所有状态堆在同一个 `state` 对象里，而是通过 `modules` 配置项按业务领域拆分成多个子模块，再统一挂载到 `new Vuex.Store(...)` 中：

```
import Vue from 'vue'
import Vuex from 'vuex'
import getters from './getters'
import app from './modules/app'
import settings from './modules/settings'
import user from './modules/user'
import permission from './modules/permission'
import tagsView from './modules/tagsView'
Vue.use(Vuex)

const store = new Vuex.Store({
  modules: {
    app,
    settings,
    user,
    permission,
    tagsView
  },
  getters
})

export default store
```

对应我们在组件中写的 `this.$store.dispatch('user/login', this.loginForm)`，前面的 `'user/'` 指的就是 `modules` 中注册的 `user` 模块（位于 `src/store/modules/user.js`），后面的 `'login'` 则是该模块 `actions` 中定义的 `login` 方法。这要求 `src/store/modules/user.js` 底部必须开启命名空间 `namespaced: true`，否则 `'user/login'` 这种带模块前缀的调用路径会无法识别。

##### 2.2 Vuex 核心流转机制：`Dispatch`、`Actions`、`Commit`、`Mutations` 与 `State`

结合 Vuex 官方架构图，我们来明确组件与全局状态之间的数据流闭环：

```
Vue Components --(Dispatch)--> Actions <--(Async)--> Backend API
      ^                           |
      |                        (Commit)
   (Render)                       v
      |                       Mutations
      |                           |
      +---------- State <---------+ (Mutate)
```

- **`State`**：存储全局共享数据（如登录后的 `token`、用户名 `name`、头像 `avatar`、角色列表 `roles`），组件通过渲染依赖响应式读取它们。
- **`Mutations`**：专门用来**同步修改 `State`** 的方法集合，通过 `commit('方法名', 数据)` 触发。**不要在 `mutations` 里直接发异步网络请求**（这会破坏状态变更的可追踪性，也无法与 Devtools 调试快照对齐）。
- **`Actions`**：专门处理**异步操作（如请求后端接口 `Backend API`）**，通过 `dispatch('模块名/方法名', 参数)` 分发触发。

我们可以用一个简单的计数器场景理解二者的分工：假设全局 `state` 中维护了一个 `num = 0`，现在需要把 `num` 加上一个由后端接口动态返回的值 `n`（可能是 `1`、`10` 或 `20`）。由于 `n` 必须发异步请求才能拿到，正确写法是：组件先 `dispatch` 一个 `action`，由 `action` 去请求后端接口拿到 `n`，随后在 `action` 内部再调用 `commit` 触发 `mutation`，把 `n` 传给 `mutation` 去执行 `state.num += n`。

回到 `src/store/modules/user.js`，先看只读的默认状态构造函数 `getDefaultState()`、`state` 初始化与 `mutations` 定义：

```
const getDefaultState = () => {
  return {
    token: getToken(),
    name: '',
    avatar: '',
    roles: []
  }
}

const state = getDefaultState()

const mutations = {
  RESET_STATE: (state) => {
    Object.assign(state, getDefaultState())
  },
  SET_TOKEN: (state, token) => {
    state.token = token
  },
  SET_NAME: (state, name) => {
    state.name = name
  },
  SET_ROLES: (state, roles) => {
    state.roles = roles
  },
  SET_AVATAR: (state, avatar) => {
    state.avatar = avatar
  }
}
```

> **设计细节**：这里没有直接写死一个 `state = { ... }` 字面量，而是封装了 `getDefaultState()` 工厂函数。这样在退出登录或重置 Token 时，只需 `Object.assign(state, getDefaultState())` 就能一键把状态恢复成初始值；同时 `token: getToken()` 保证了页面刷新重建 Vuex 实例时，能第一时间从本地 Cookie 中把尚未过期的 `token` 自动读回内存 `state`。

##### 2.3 `actions.login` 的 Promise 异步流转与 `src/utils/auth.js` Cookie 持久化

接下来我们查看并整理 `src/store/modules/user.js` 中 `actions.login` 的执行步骤，按代码执行链条逐步拆解（我们在关键位置补充了注释并简化了格式）：

```javascript
const actions = {
  // user login
  login({
    commit
  }, userInfo) {
    const {username, password} = userInfo
    return new Promise((resolve, reject) => {
      login({
        username: username.trim(),
        password: password
      }).then(response => {
        // 解析token
        const {data} = response
        // mutations SET_TOKEN
        commit('SET_TOKEN', data.token)
        setToken(data.token)
        resolve()
      }).catch(error => {
        reject(error)
      })
    })
  },
```

1. **ES6 解构与去除首尾空格**：`userInfo` 接收的是登录页传来的 `this.loginForm` 对象，先解构出 `username` 和 `password`，调用 `username.trim()` 过滤掉用户误输入的空格。
2. **返回 `Promise` 控制登录页跳转时机**：`actions.login` 外层包装了一个 `return new Promise((resolve, reject) => { ... })`，内部真正调用从 `@/api/user` 导入的 `login(...)` 发请求。只有当请求成功进入 `.then(...)` 并执行 `resolve()` 后，外层 `login/index.vue` 的 `.then(() => { this.$router.push({ path: '/' }); this.loading = false })` 才会触发路由跳转；一旦请求失败进入 `.catch(...)`，调用 `reject(error)`，登录页的 `.catch()` 就会只关闭 `this.loading = false` 而不跳转。
3. **双份保存 `token`（内存 + 本地 Cookie）**：从 `response` 中解构出 `data`，后续我们的后端登录接口会把签发好的 Token 放在 `data.token` 中返回。拿到 `data.token` 后立刻执行两步：
   - `commit('SET_TOKEN', data.token)`：调用 `mutations` 中的 `SET_TOKEN`，把 `token` 写入 Vuex 内存 `state.token`。
   - `setToken(data.token)`：调用 `src/utils/auth.js` 中的持久化方法，把 `token` 写入浏览器的 Cookie 中。

跟踪进 `src/utils/auth.js`，我们在第 5 行补充注释说明其用途，整个文件通过 `js-cookie` 库操作键名为 `'vue_admin_template_token'` 的 Cookie：

```javascript
import Cookies from 'js-cookie'

const TokenKey = 'vue_admin_template_token'

// 将token存储在cookie中  避免刷新丢失   cookie 本地数据持久化
export function getToken() {
  return Cookies.get(TokenKey)
}

export function setToken(token) {
  return Cookies.set(TokenKey, token)
}

export function removeToken() {
  return Cookies.remove(TokenKey)
}
```

这里有一个容易混淆的概念需要辨析：**前后端分离模式下我们弃用的是“Cookie + Session 服务端会话认证机制”，而不是不能用 Cookie 本身。**
- 在传统的 Cookie + Session 模式中，服务端保存 Session，浏览器用 Cookie 自动携带 `sessionid` 来维持会话；而在当前前后端分离架构中，我们使用无状态的 JWT Token 在请求头中传递身份。
- Vuex 的 `state` 存储在内存中，一旦用户按 `F5` 刷新浏览器，内存中的 `state` 会全部清空丢失。因为我们当前开发的是 **PC 端浏览器管理后台**，所以使用 `Cookie`（当然在移动端或 H5 场景也可以改用 `localStorage` / `sessionStorage`）仅用于**前端本地数据持久化**，确保刷新页面后 `token` 不会丢失。

---

#### 三、封装 `src/api/user.js` 登录接口、CORS `OPTIONS` 预检验证与 `UserView.post` 路由占位（26:01 - 33:25）

##### 3.1 在 `src/api/user.js` 中替换模板 `login` 接口以对齐后端约定

按住 `Ctrl` 点击 `user.js` 中的 `login(...)`，跳转到 `src/api/user.js`。可以看到模板原本自带了一个 `export function login(data)`，请求旧路径 `'/users/login'`：

```
export function login(data) {
  return request({
    url: '/users/login',
    method: 'post',
    data
  })
}
```

而我们自己封装的用户管理接口都在文件下方，统一使用 `@/utils/request` 导出的 `instance` 实例与 `user/?action=xxx` 风格（如 `userPage`、`userState`、`userAdd`）。为了与后端路由约定保持一致，同时**避免改动 `store/modules/user.js` 里的导入和调用名**（一开始我们尝试命名为 `userLogin`，意识到改名会导致 `store/modules/user.js` 也要跟着改，于是直接保留函数名为 `login`），我们删掉模板自带的 `login` 函数，在底部新增：

```javascript
export const login = (formData) => instance.post('user/?action=login', formData)
```

修改后保存文件，WebStorm 终端显示热更新编译成功：

```
DONE  Compiled successfully in 170ms
```

##### 3.2 DevTools 验证跨域 `OPTIONS` 预检与 `POST 500 -> 200` 占位联调

回到浏览器 `http://localhost:9528/#/login`，打开 DevTools 的 `Network` 面板，在登录页使用用户名 `admin` 与密码 `111111` 点击“登录”，立即抓到两条同名请求 `user/?action=login`：

```
Request URL: http://localhost:8000/user/?action=login
Request Method: OPTIONS
Status Code: 200 OK
Remote Address: 127.0.0.1:8000
Referrer Policy: strict-origin-when-cross-origin
Access-Control-Allow-Headers: accept, accept-encoding, authorization, content-type, dnt, origin, user-agent, x-csrftoken, x-requested-with, X-token
```

```
Request URL: http://localhost:8000/user/?action=login
Request Method: POST
Status Code: 500 Internal Server Error
Remote Address: 127.0.0.1:8000
Referrer Policy: strict-origin-when-cross-origin
Access-Control-Allow-Origin: *
Connection: close
```

这组抓包结果非常典型，直接印证了前后端跨域异步请求的执行过程：
1. **第 1 条 `OPTIONS` 预检请求（`200 OK`）**：由于前端运行在 `localhost:9528`，后端运行在 `localhost:8000`，属于跨域请求且携带 `JSON` 体 / 自定义请求头。浏览器在发真实请求前，先自动发一条 `OPTIONS` 预检请求试探后端是否允许跨域；因为我们昨天已经在 `settings.py` 全局配置好了 `django-cors-headers` 跨域支持，后端顺利放行返回 `200 OK`。
2. **第 2 条 `POST` 真实请求（`500 Internal Server Error`）**：预检通过后浏览器正式发出 `POST` 请求，但此时后端 `UserView.post` 还没有处理 `action == 'login'` 的分支（甚至没有返回 `HttpResponse` 对象），导致 Django 视图抛出服务端 `500` 错误。

接着我们切换到 PyCharm 打开 `user/views.py`，先检查 `UserView.post` 原有代码（只有 `page` 和 `add` 两个分支）：

```
    def post(self, request):
        action = request.GET.get('action')
        if action == 'page':
            return self.user_page(request)
        elif action == 'add':
            user_dict = CustomerUtils.get_params(request)
            # 设置用户的默认密码
            user_dict['password'] = hashlib.md5('123456'.encode('utf-8')).hexdigest()
            try:
                User(**user_dict).save()
                return CustomerUtils.response_json_data(ResponseResult.success())
            except IntegrityError as e:
                return CustomerUtils.response_json_data(ResponseResult.failure(message=str(e)))
```

我们在 `UserView.post` 中补充 `elif action == "login":` 分支，并在类下方编写一个带参数打印的 `user_login` 占位方法，先跑通前后端请求链路、确认参数已正确抵达后端：

```python
        elif action == "login":
            return self.user_login(request)
```

```python
    # 用户认证流程
    def user_login(self, request):
        user_dict = CustomerUtils.get_params(request)
        print(user_dict)
        return CustomerUtils.response_json_data(ResponseResult.success())
```

保存后刷新前端页面重新点击“登录”，在 DevTools 中可以看到接口已经畅通：
- **Headers**：`POST http://localhost:8000/user/?action=login` -> `200 OK`
- **Payload**：Query String 为 `action: login`，Request Payload 为 `{username: "admin", password: "111111"}`
- **Response**：返回了标准的成功 JSON 结构体：

```
{"code": 20000, "message": "\u64cd\u4f5c\u6210\u529f"}
```

同时观察 PyCharm 底部 Django 开发服务器终端，后端成功解析并打印出了前端提交的字典：

```
{'username': 'admin', 'password': '111111'}
[16/Dec/2026 09:04:31] "POST /user/?action=login HTTP/1.1" 200 54
```

> **注意**：此时虽然 `user/?action=login` 返回了 `20000`，但因为还没有在 `data` 里返回 `token`，整个登录认证流程尚未结束，后面还需要在 `user_login` 里做数据库鉴权并签发真正的 Token。

---

#### 四、修正 PyJWT `exp` 过期时区校验、MD5 密码比对、禁用拦截与 `payload` 组装（33:26 - 44:46）

##### 4.1 复习 `CustomerUtils` 的 JWT 工具方法并定位 `exp` 过期校验失效根因

登录认证通过后需要由后端签发 Token，因此我们打开昨天在 `utils/customer_utils.py` 中封装的 JWT 工具方法，先检查 `create_token`、`parse_token` 与 `verify_token` 的实现：

```
    @staticmethod
    def create_token(payload: dict):
        # 参数1 载荷 参数2 秘钥 参数3 算法
        token = jwt.encode(payload, settings.SECRET_KEY, algorithm='HS256')
        return token

    @staticmethod
    def parse_token(token: str):
        data = jwt.decode(token, settings.SECRET_KEY, algorithms=['HS256'])
        return data

    @staticmethod
    def verify_token(token: str) -> bool:
        try:
            jwt.decode(token, settings.SECRET_KEY, algorithms=['HS256'])
            return True
        except Exception as e:
            print(e)
            return False
```

JWT 由三部分构成：**Header（头部）**、**Payload（载荷，用于存放 `username`、`id`、`roles` 等身份识别信息）** 以及 **Signature（签名，由前两部分结合 `settings.SECRET_KEY` 秘钥通过 `HS256` 算法计算得出）**。由于 `parse_token` 在遇到过期或被篡改的 Token 时会直接抛出异常，我们通常先调用 `verify_token` 捕获异常并返回布尔值做真伪与有效期校验。

昨天在 `customer_utils.py` 底部的 `__main__` 测试中，我们给 `payload` 设置了 `"exp": datetime.now() + timedelta(seconds=1)`（1 秒后过期），并在 `time.sleep(2)`（休眠 2 秒）后再次调用 `verify_token(token)`，但输出结果却异常地连续打印两次 `True`，过期拦截完全没有生效：

```
if __name__ == '__main__':
    payload = {
        "username": "student",
        "role": "user",
        "exp": datetime.now() + timedelta(seconds=1)
    }
```

**原因剖析**：
- **PyJWT 内部默认使用 UTC 标准时间** 来比对 `exp`（Expiration Time）声明是否过期。
- 我们在中国使用的是**东八区时间（UTC+8）**，直接调用 `datetime.now()` 拿到的是本地东八区时间（比 UTC 标准时间快了整整 **8 个小时**）。
- 当我们写 `datetime.now() + timedelta(seconds=1)` 时，PyJWT 把这个时间当成 UTC 时间去理解，相当于设置了 **“8 小时零 1 秒之后才过期”**。因此只休眠 2 秒后去校验，Token 在 PyJWT 看来依然远未过期，结果自然一直返回 `True`。

##### 4.2 用 `datetime.utcnow()` 修复时区偏差并验证 1 秒过期与 7 天有效期

修正方案有两种：使用 `datetime.utcnow()` 获取标准 UTC 时间，或者显式传入带 `timezone.utc` 时区的时间（如 `datetime.now(timezone.utc)`）。我们在 `utils/customer_utils.py` 第 81 行将 `datetime.now()` 改为 `datetime.utcnow()` 并先保留 `seconds=1` 运行验证：

```python
if __name__ == '__main__':
    payload = {
        "username": "student",
        "role": "user",
        "exp": datetime.utcnow() + timedelta(seconds=1)
    }

    token = CustomerUtils.create_token(payload)
    print("生成的token:", token)

    # 立即校验
    bol = CustomerUtils.verify_token(token)
    print("校验结果:", bol)

    time.sleep(2)

    # 2秒后校验
    bol = CustomerUtils.verify_token(token)
    print("2秒后校验结果:", bol)
```

重新运行 `customer_utils.py`，PyCharm Run 控制台输出了预期的过期拦截结果（`jwt.decode` 捕获到 `Signature has expired` 异常并打印，`verify_token` 返回 `False`）：

```
D:\anaconda3\envs\django_vue_back\python.exe E:\PycharmProjects\python2617\django_vue_back2617\utils\customer_utils.py
生成的token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
校验结果: True
Signature has expired
2秒后校验结果: False

Process finished with exit code 0
```

验证过期机制彻底生效后，我们把测试代码中的 `timedelta(seconds=1)` 调整为实际业务所需的 `timedelta(days=7)`，用于实现常见的“7 天免登录”有效期策略：

```python
        "exp": datetime.utcnow() + timedelta(days=7)
```

##### 4.3 编写 `user_login` 完整鉴权校验与 `payload` 组装

确认 Token 工具类无误后，我们回到 `user/views.py` 的 `user_login` 方法（第 123 行起），去掉刚才用于调试的 `print(user_dict)` 与无条件成功返回，正式编写用户鉴权逻辑。

回顾 `UserView.post` 中 `action == 'add'` 的入库代码（第 55 行）：数据库里 `password` 字段存的并不是明文，而是经过 `hashlib.md5(...encode('utf-8')).hexdigest()` 计算得到的 **MD5 十六进制摘要密文**。因此，收到前端发来的明文密码后，必须先做一次完全相同的 MD5 摘要，再去数据库联合查询：

```python
    # 用户认证流程
    def user_login(self, request):
        user_dict = CustomerUtils.get_params(request)
        username = user_dict.get('username')
        password = user_dict.get("password")
        md5_pwd = hashlib.md5(password.encode('utf-8')).hexdigest()

        # 查询用户信息
        user = User.objects.filter(username=username, password=md5_pwd).first()
        if not user:
            return CustomerUtils.response_json_data(ResponseResult.failure(message="用户名或密码错误"))

        # 判定用户是否被禁用
        if not user.is_active:
            return CustomerUtils.response_json_data(ResponseResult.failure(message="账号被禁用,请联系管理员"))

        # 登录成功  生成token
        payload = {
            "username": user.username,
            "id": user.id,
            "roles": user.role.role_en,
            "exp":datetime.datetime.utcnow() + datetime.timedelta(days=7)
        }
```

整段鉴权与载荷组装的关键逻辑如下：
1. **双重条件精准查库（`.first()`）**：`User.objects.filter(username=username, password=md5_pwd).first()` 返回单个模型对象（或 `None`）。只要用户名不存在或密码 MD5 不匹配，即进入 `if not user:`，统一返回 `"用户名或密码错误"`（不单独暴露究竟是账号错还是密码错，提升安全性）。
2. **账号启用状态二次校验（`is_active`）**：数据库中 `is_active` 为 `1`（True）表示可用、`0`（False）表示禁用。即使密码正确，若账号已被禁用（`if not user.is_active:`），也必须拦截并返回 `"账号被禁用,请联系管理员"`。
3. **构建面向前端权限校验的 `payload`**：
   - `"username": user.username`、`"id": user.id`：标识当前用户身份，供后续接口免传用户 ID 直接从 Token 解析获取。
   - `"roles": user.role.role_en`：一开始我们误写了 `user.role.role_zh`，立刻改回了英文角色标识 `user.role.role_en`（如 `'admin'`、`'teacher'`、`'student'`），通过外键关联直接从 `User` 模型关联的 `Role` 对象上读取英文标识，用于后续前端路由与按钮权限匹配。
   - `"exp": datetime.datetime.utcnow() + datetime.timedelta(days=7)`：赋予 Token 7 天标准 UTC 过期时间（注意在 `user/views.py` 顶部需要确保已引入 `datetime` 模块）。

> **本节进度衔接点**：截至 `44:46` 下课，我们已在 `user_login` 中完成 `payload` 字典构造；下一节将继续导入 `datetime`、调用 `CustomerUtils.create_token(payload)` 生成 Token 并通过 `ResponseResult.success_data(...)` 返回给前端，进而联调前端拿到 `data.token` 后的跳转与请求拦截器携带逻辑。

---
