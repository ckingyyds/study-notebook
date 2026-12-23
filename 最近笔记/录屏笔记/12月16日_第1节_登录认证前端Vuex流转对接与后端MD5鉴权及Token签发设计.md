 第1节：登录认证前端 Vuex 流转对接与后端 MD5 鉴权及 Token 签发设计

### 七、Vuex 状态管理模块化架构、`actions`/`mutations` 异步闭环与 Cookie 持久化(讲什么玩意)

#### 7.1 `src/store/index.js` 模块化拆分与 `namespaced` 命名空间


> [!tip] 提示
> src/store/（含 index.js、getters.js、modules/）： 集成了 Vuex 全局状态管理。例如用户登录成功后后端返回的 token以及当前用户信息，后续多个组件都需要读取和共享，就统一存放在store 中管理。

   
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

#### 7.2 Vuex 核心流转机制：`Dispatch`、`Actions`、`Commit`、`Mutations` 与 `State`

结合 Vuex 官方架构图，我们来明确组件与全局状态之间的数据流闭环：
![image92](assets/image92.png)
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

#### 7.3 `actions.login` 的 Promise 异步流转与 `src/utils/auth.js` Cookie 持久化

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


#### 7.4看不懂看总结

这整段教程写得确实绕，堆了一大堆概念词，但翻译成人话其实**就讲了一件事**：

> **用户点“登录”拿到后端的 Token 之后，前端怎么把它分门别类存好、怎么通知页面跳转，以及怎么保证按 `F5` 刷新不掉线。**

把那三小节拆开来看，其实都很直白：
==🔴7.1 讲的啥？—— 把“全局仓库”分抽屉、贴标签==

Vuex 就是前端的**全局共享仓库**（就像一个全项目都能读写的公共大字典），专门放“登录 Token、用户名、头像、角色”这种好几个页面都要用的东西。
- **模块化拆分（`modules`）**：如果把全项目的全局数据全塞一个文件里会乱成一锅粥，所以 `src/store/index.js` 按功能拆成 5 个小抽屉：`user`（用户和登录）、`permission`（路由权限）、`app`/`settings`（界面设置）等。
- **命名空间（`namespaced: true`）**：相当于给每个抽屉贴上标签，防止两个抽屉里的方法重名打架。
- **对应代码**：你在登录页写 `this.$store.dispatch('user/login', this.loginForm)`，翻译过来就是——**“去找叫 `user` 的那个抽屉，触发里面的 `login` 方法。”**


==🔴7.2 讲的啥？—— 为什么改个 Token 要绕那么大一圈？==

不要被那张箭头图吓到，把 `user.js` 里的三个词当成**一家小公司里的三个角色**：

- **`State`（账本）**：真正存数据的地方（`token`、`name`、`avatar`、`roles`）。
- **`Mutations`（记账会计）**：**唯一**能拿笔改账本的人，但他只干“赋值/清空”这种瞬间完成的简单活（同步），不能出门发网络请求。比如 `SET_TOKEN` 就是把新 Token 写到账本上。
- **`Actions`（跑腿小哥）**：专门干耗时的活（异步发 Axios 请求调后端接口）。
为什么不让“会计”直接发网络请求？因为网络请求有快有慢，如果多个请求同时改账本，调试工具（Vue Devtools）就抓不到“账本到底是哪一刻、被谁改的”。所以规定死流程：**组件喊跑腿小哥（`dispatch` → `Actions`）去拿数据 → 小哥拿到后喊会计（`commit` → `Mutations`）把数据记到账本（`State`）里。**

至于那个 `getDefaultState()` 工厂函数，也很简单：它把“空账本长什么样”包成一个函数。退出登录时调用一下 `Object.assign(state, getDefaultState())`，就能**一键把名字、头像、角色全恢复成空**，省得手写四五遍清空。

  
==🔴7.3 讲的啥？—— 3 个实操细节==

这段其实就是把 `actions.login` 里的代码扒开讲了三件事：
1. **为什么要写 `return new Promise(...)`？** 可以把它理解成**给登录页的“回执单”**。登录页在等结果：成功了才跳首页、失败了就只关掉按钮上的加载转圈。由于调 Django 接口需要时间，外面包一层 `Promise`：
    - 等后端真返回成功、Token 也存好了，才喊 **`resolve()`**（“搞定了，登录页可以跳转首页了！”）。
    - 如果报错了，就喊 **`reject(error)`**（“失败了，别跳，关掉 `loading` 提示错误！”）。
        
2. **为什么要“双份保存” Token？**
    - `commit('SET_TOKEN', data.token)` → 存进 Vuex（**内存**），优点是读取快、页面能实时响应；缺点是用户一按 **`F5` 刷新浏览器，内存清空，数据全没**。
    - `setToken(data.token)` → 存进 Cookie（**浏览器本地文件**），按 `F5` 刷新也不会丢。刷新页面后，`getDefaultState()` 里的 `token: getToken()` 会第一时间把 Token 从本地捡回内存，用户不用重新登录。
        
3. **前面不是说弃用 Session/Cookie 了吗，这里怎么又用上 Cookie 了？** 这只是**借同一个工具干了不同的事**：
    - 以前你写传统 Django 项目用的是 **“Cookie + Session 认证模式”**（服务端存一份 Session 记录，浏览器靠 Cookie 自动带 `sessionid` 让后端查你是谁）。
    - 现在前后端分离用 **JWT Token**，服务端不存会话；`src/utils/auth.js` 里的 `js-cookie` **只是借浏览器 Cookie 当个“小储物格”存 Token，防止刷新丢失**（换成 `localStorage` 存效果也一样），真正发请求时还是靠 Axios 请求拦截器手动从这里拿出来放进请求头里。
        

==🔴串起来看一遍：点下“登录”按钮到底发生了什么==
1. 登录页调用 `this.$store.dispatch('user/login', 表单数据)`。
2. `user.js` 里的 `actions.login` 去掉用户名前后空格，调 `api/user` 里的登录接口发请求给 Django。
3. Django 校验通过，返回 `data.token`。
4. 立刻双份保存：一份 `commit('SET_TOKEN', data.token)` 存内存，一份 `setToken(data.token)` 存 Cookie 防刷新丢失。
5. 调用 `resolve()`，通知登录页：“妥了，可以跳首页了”。

---

### 八、封装 `src/api/user.js` 登录接口、CORS `OPTIONS` 预检验证与 `UserView.post` 路由占位

#### 8.1 在 `src/api/user.js` 中替换模板 `login` 接口以对齐后端约定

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

而我们自己封装的用户管理接口都在文件下方，统一使用 `@/utils/request` 导出的 `instance` 实例与 `user/?action=xxx` 风格（如 `userPage`、`userState`、`userAdd`）。为了与后端路由约定保持一致，同时**避免改动 `store/modules/user.js` 里的导入和调用名**（一开始我们尝试命名为 `userLogin`，意识到改名会导致 `store/modules/user.js` 也要跟着改，于是直接保留函数名为 `login`），我们删掉模板自带的 `login` 函数(上面那个)，在底部新增：

```javascript
export const login = (formData) => instance.post('user/?action=login', formData)
```

修改后保存文件，WebStorm 终端显示热更新编译成功：

```
DONE  Compiled successfully in 170ms
```

#### 8.2 DevTools 验证跨域 `OPTIONS` 预检与 `POST 500 -> 200` 占位联调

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

### 九、修正 PyJWT `exp` 过期时区校验、MD5 密码比对、禁用拦截与 `payload` 组装

#### 9.1 复习 `CustomerUtils` 的 JWT 工具方法并定位 `exp` 过期校验失效根因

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

#### 9.2 用 `datetime.utcnow()` 修复时区偏差并验证 1 秒过期与 7 天有效期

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

#### 9.3 编写 `user_login` 完整鉴权校验与 `payload` 组装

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


```

校验全部通过后，我们组装 JWT 载荷 `payload`（将此前占位键 `"roles"` 修正为 `"role"`，写入 `user.username`、`user.id`、外键关联的角色英文标识 `user.role.role_en` 以及 `7` 天过期时间 `exp`），再调用 `CustomerUtils.create_token(payload)` 签发 Token 并封装为 `ResponseResult.success_data({'token': token})` 返回给前端：

```python


	def user_login(self, request):
		......
        # 登录成功 生成token 7天有效
        payload = {
            "username": user.username,
            "id": user.id,
            "role": user.role.role_en,
            "exp": datetime.utcnow() + timedelta(days=7)
        }

        token = CustomerUtils.create_token(payload)
        return CustomerUtils.response_json_data(ResponseResult.success_data({'token': token}))
```

这里后端无需像传统 Cookie + Session 方案那样在服务端内存或缓存中持久化保存 Token：因为用户的核心身份与过期时间已经签名写入 JWT 载荷，前端后续每次请求携带该 Token 时，服务端只需校验签名真伪与有效期即可识别身份。

#### 9.4 登录态三阶段联调排错与默认测试账号配置

查看数据库 `kgc2617.user` 表中的两条测试记录：

- `id = 8`：`username` 为 `admin`，`password` 为 `e10adc3949ba59abbe56e057f20f883e`（`123456` 的 MD5 摘要），此时 `is_active = 0`（禁用状态）。
- `id = 14`：`username` 为 `student`，`password` 同样为 `123456` 的 MD5 摘要，`is_active = 1`（启用状态）。

我们按以下三步完成登录接口联调，并同步在登录页预填默认测试账号：

1. **错误密码校验**：在前端 `http://localhost:9528/#/login` 输入 `admin` 和 `111111` 点击登录，`POST user/?action=login` 返回 HTTP `200`，页面弹出错误提示 `用户名或密码错误`。
2. **预设测试表单并验证禁用态拦截**：为了方便后续反复联调，我们修改前端 `src/views/login/index.vue` 中 `data()` 返回的 `loginForm` 默认值：

```javascript
      loginForm: {
        username: 'admin',
        password: '123456'
      },
```

保存后重新点击登录，由于密码正确但数据库 `admin` 账号 `is_active = 0`，后端命中禁用分支并返回 `账号被禁用，请联系管理员`。

3. **启用账号并签发 Token**：在 Navicat 中手动将 `admin` 记录的 `is_active` 改为 `1` 并保存，刷新登录页再次点击登录，前端成功跳转至 `http://localhost:9528/#/dashboard`，开发者工具 Network 显示 `user/?action=login` 返回 `200`，响应 JSON 中已成功携带签发好的 `token`：

```
{"code": 20000, "message": "\u64cd\u4f5c\u6210\u529f", "data": {"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."}}
```

---
