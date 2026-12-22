### 第4节：PyJWT 生成解析校验实战与 exp 过期时间排查详解

#### 本节推进脉络总览

本节紧接上一节在 `utils/customer_utils.py` 中写好的 `create_token` 方法，围绕 **PyJWT 完整工具链封装 → 本地 `__main__` 篡改校验自测 → `exp` 过期时间踩坑与根因定位 → 前后端认证流程衔接规划** 推进：

1. **工具方法闭环（00:00 - 03:55）**：回顾 `create_token` 的三段式签名原理，补全 `parse_token` 解析载荷与异常捕获式 `verify_token` 校验方法。
2. **本地自测与篡改验证（03:56 - 11:12）**：在 `if __name__ == '__main__':` 中生成 `student` / `user` 测试 Token，验证签名段与载荷段被篡改时 `jwt.decode` 触发 `Signature verification failed` 并返回 `False`，以及通过 `parse_token` 提取字典字段。
3. **`exp` 过期时间踩坑实录与标准解法（11:13 - 19:01）**：完整记录设置 `"exp": datetime.now() + timedelta(...)` 后却始终返回 `True`、改名为 `"expr"` 后抛出 `TypeError: Object of type datetime is not JSON serializable`、调短为 `seconds=1` 仍未失效的排查全过程，并从 PyJWT 源码层定位 **naive 本地时间与 UTC+8 八小时时差** 根因，给出可立即落地的标准 `exp` 写法。
4. **认证集成预习（19:02 - 21:09）**：梳理后端登录签发、前端 `src/views/login/index.vue` 与 `src/permission.js` 路由守卫在后续认证模块中的衔接方式。

---

#### 十六、补全 `parse_token` 与异常捕获式 `verify_token` 工具方法（00:00 - 03:55）

##### 16.1 回顾 `create_token` 签名原理并补全 `parse_token`（00:00 - 02:00）

在 `django_vue_back2617/utils/customer_utils.py` 中，上一节已经完成了 `CustomerUtils.create_token` 的封装（此处仅回顾，不作改动）：

```
    @staticmethod
    def create_token(payload: dict):
        # 参数1 载荷 参数2 秘钥 参数3 算法
        token = jwt.encode(payload, settings.SECRET_KEY, algorithm='HS256')
        return token
```

`jwt.encode` 最终生成的 JWT 字符串由英文句号 `.` 分隔为三部分：
- **Header（头部）**：声明令牌类型（`typ: JWT`）和签名算法（`alg: HS256`），写法基本固定，由 PyJWT 自动编码。
- **Payload（载荷）**：业务需要携带的用户信息字典（如用户名、角色等），经 Base64Url 编码后作为第二部分。
- **Signature（签名）**：将前两部分的 Base64Url 编码结果用 `.` 拼接，再结合服务端密钥 `settings.SECRET_KEY` 通过 `HS256`（HMAC-SHA256）计算摘要得到，用来防篡改。

后端签发 Token 并交给前端保存后，后续前端携带 Token 发起请求时，我们需要从 Token 中把原始载荷字典还原出来。PyJWT 模块提供了对应的 `jwt.decode` 方法，我们在 `CustomerUtils` 中补全 `parse_token`：

```python
    @staticmethod
    def parse_token(token: str):
        data = jwt.decode(token, settings.SECRET_KEY, algorithms=['HS256'])
        return data
```

这里有一个极易写错的参数细节：
- 加密生成时 `jwt.encode(...)` 传入的是单数参数 `algorithm='HS256'`（字符串）；
- 解密解析时 `jwt.decode(...)` 传入的是复数参数 `algorithms=['HS256']`（算法名称列表），用于显式限定允许的签名算法，防止算法降级或伪造攻击。

`jwt.decode` 在签名校验通过后，会将 Payload 反序列化为 Python `dict` 并赋给 `data` 返回。

##### 16.2 编写异常捕获式 `verify_token` 校验真伪与有效期（02:01 - 03:55）

PyJWT 模块本身并没有单独提供一个返回 `True` / `False` 的 `verify()` 方法；实际上，只要调用 `jwt.decode(token, settings.SECRET_KEY, algorithms=['HS256'])`，它就会在内部自动校验签名是否匹配、Token 格式是否合法以及是否过期：
- 如果 Token 合法且未过期，`jwt.decode` 正常执行完毕，不会抛出任何异常；
- 如果 Token 被篡改、密钥不一致、格式损坏或已过期，`jwt.decode` 会直接抛出相应异常。

因此，我们在编码阶段最初虽然看到 IDE 提示了 `except jwt.ExpiredSignatureError:`，但为了统一兜底所有校验失败场景（过期、签名篡改、结构异常等），我们将其泛化为 `except Exception as e:`，封装出返回布尔值的 `verify_token` 方法：

```python
    @staticmethod
    def verify_token(token: str) -> bool:
        try:
            jwt.decode(token, settings.SECRET_KEY, algorithms=['HS256'])
            return True
        except Exception as e:
            return False
```

在实际业务接口中，建议先调用 `CustomerUtils.verify_token(token)` 判断真伪和有效性；确认返回 `True` 后，再调用 `CustomerUtils.parse_token(token)` 读取载荷数据，避免直接解析非法 Token 导致未捕获异常中断请求。

---

#### 十七、`__main__` 本地自测 Token 生成、篡改校验与载荷提取（03:56 - 11:12）

##### 17.1 生成测试 Token 并拆解三段式输出（03:56 - 06:00）

三个工具方法补全后，我们在 `utils/customer_utils.py` 底部编写 `if __name__ == '__main__':` 测试入口，构造包含 `username` 和 `role` 的测试载荷（密码等敏感字段不放入 Payload）：

```python
if __name__ == '__main__':
    payload = {
        "username": "student",
        "role": "user",
    }
    token = CustomerUtils.create_token(payload)
    print(token)
```

直接运行 `customer_utils.py`，控制台输出如下：

```
D:\anaconda3\envs\django_vue_back\python.exe E:\PycharmProjects\python2617\django_vue_back2617\utils\customer_utils.py
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InN0dWRlbnQiLCJyb2xlIjoidXNlciJ9.1V5FUdXZYdjTMNiL8Nasw9AAWWkUItkO1nGdYcL1Q3Q

Process finished with exit code 0
```

观察输出结果，可以看到由两个 `.` 分隔开的三段字符串：
1. **Header**：`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9`，Base64Url 解码后为 `{"alg":"HS256","typ":"JWT"}`；
2. **Payload**：`eyJ1c2VybmFtZSI6InN0dWRlbnQiLCJyb2xlIjoidXNlciJ9`，Base64Url 解码后为 `{"username":"student","role":"user"}`；
3. **Signature**：`1V5FUdXZYdjTMNiL8Nasw9AAWWkUItkO1nGdYcL1Q3Q`，由前两段编码串拼接 `settings.SECRET_KEY` 计算 `HS256` 摘要得到。

##### 17.2 篡改 Signature 与 Payload 校验、异常打印与字段提取（06:01 - 11:12）

接下来我们将生成的 Token 固定下来，依次测试正常校验、篡改校验以及载荷提取：

**第一步：校验原始未篡改的 Token**

将刚才控制台输出的 Token 复制到代码中作为测试常量，调用 `verify_token`：

```python
    token = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InN0dWRlbnQiLCJyb2xlIjoidXNlciJ9.1V5FUdXZYdjTMNiL8Nasw9AAWWkUItkO1nGdYcL1Q3Q'

    # 校验token
    bol = CustomerUtils.verify_token(token)
    print(bol)
```

运行输出：

```
True
```

**第二步：篡改 Signature 末尾字符并恢复**

将 `token` 签名段末尾的 `Q` 改为 `A`（即 `...YcL1Q3Q` → `...YcL1Q3A`），再次运行：

```
False
```

将 `A` 改回 `Q` 后重新运行，恢复输出 `True`。

**第三步：调用 `parse_token` 提取载荷字典及具体字段**

校验通过后，继续在 `__main__` 中追加解析逻辑：

```python
    # 解析token
    result = CustomerUtils.parse_token(token)
    print(result)
```

运行输出：

```
True
{'username': 'student', 'role': 'user'}
```

拿到字典后，即可通过 `.get(...)` 按键读取业务字段：

```python
    # 解析token
    result = CustomerUtils.parse_token(token)
    print(result.get("username"))
    print(result.get("role"))
```

运行输出：

```
True
student
user
```

**第四步：打印捕获到的具体异常信息并对比两种篡改位置**

为了看清校验失败时 PyJWT 抛出的错误原因，我们先注释掉 `parse_token` 测试代码，并在 `verify_token` 的 `except` 分支中加入 `print(e)`：

```python
    @staticmethod
    def verify_token(token: str) -> bool:
        try:
            jwt.decode(token, settings.SECRET_KEY, algorithms=['HS256'])
            return True
        except Exception as e:
            print(e)
            return False
```

接着分别做两次篡改实验：
1. **篡改 Signature 末尾字符**：将 `...YcL1Q3Q` 改为 `...YcL1Q3A` 后运行；
2. **还原 Signature，改为篡改 Payload 末尾字符**：将第二段载荷结尾 `...oidXNlciJ9` 中的 `9` 改为 `7`（即实测将 `...oidXNlciJ9.` 改为 `...oidXNlciJ7.`）后运行。

两次测试在控制台均输出完全一致的结果：

```
Signature verification failed
False
```

这说明无论是修改第三段 Signature 本身，还是修改第二段 Payload 里的任意字符，都会导致服务端用 `settings.SECRET_KEY` 重新计算出的摘要与 Token 第三段不匹配，从而触发 PyJWT 的 `InvalidSignatureError`（其异常字符串输出为 `Signature verification failed`），并被 `verify_token` 捕获后返回 `False`。

---

#### 十八、JWT `exp` 过期时间设置探索与 `datetime` 序列化踩坑实录（11:13 - 19:01）

##### 18.1 现场排查全记录：`"exp"` 未生效、`"expr"` 抛 `TypeError` 与 `seconds=1` 仍为 `True`（11:13 - 19:01）

前面生成的 Token 只要不被篡改就永久有效；在实际登录认证中，我们通常需要为 Token 设置生命周期（如 1 天、7 天或测试时的几秒钟）。本文件顶部第 9 行已预先导入了时间工具（此处仅查看顶部导入）：

```
import json
import jwt
from datetime import datetime, timedelta
```

在尝试配置过期时间时，我们经历了一次极具代表性的排查过程，以下按时间线忠实记录每一步代码与运行结果：

**1. 加入 `"exp": datetime.now() + timedelta(seconds=10)` 并生成 Token（12:42 - 14:42）**

先在 `payload` 中试写 `"exp": datetime.now() + timedelta(days=1)`，随后为方便短时间验证过期效果，改为 `seconds=10`：

```python
    payload = {
        "username": "student",
        "role": "user",
        "exp": datetime.now() + timedelta(seconds=10),
    }
    token = CustomerUtils.create_token(payload)
    print(token)
```

在本地系统时间 `2026/12/15 11:30` 运行后，控制台成功打印出新 Token（签名段末端超出当时控制台视窗宽度而截断显示）并校验通过：

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InN0dWRlbnQiLCJyb2xlIjoidXNlciIsImV4cCI6MTc5NzMzNDIxNH0.RG18SfifEURrDHCFXrrBuNuuwQGqQNzC8jgy20T
True
```

**2. 等待超过 10 秒后固定该 Token 再次校验，结果依然为 `True`（14:42 - 15:54）**

随后注释掉 `create_token(payload)`，将刚才生成的 Token 粘贴到 `token = '...'` 中，等待远超 10 秒后再次运行 `verify_token(token)`，控制台输出仍然为：

```
True
```

`timedelta(seconds=10)` 在等待超过 10 秒后并没有像预期那样失效。

**3. 怀疑字段名记错，改为 `"expr"` 后立即触发 `TypeError`（15:54 - 17:10）**

当时怀疑是不是字段名记成了 `expr` 而不是 `exp`，于是把键名修改为 `"expr"` 并重新开启 `create_token(payload)`：

```python
    payload = {
        "username": "student",
        "role": "user",
        "expr": datetime.now() + timedelta(seconds=10),
    }
    token = CustomerUtils.create_token(payload)
```

运行后程序直接崩溃，抛出完整堆栈如下：

```
Traceback (most recent call last):
  File "E:\PycharmProjects\python2617\django_vue_back2617\utils\customer_utils.py", line 82, in <module>
    token = CustomerUtils.create_token(payload)
  File "E:\PycharmProjects\python2617\django_vue_back2617\utils\customer_utils.py", line 58, in create_token
    token = jwt.encode(payload, settings.SECRET_KEY, algorithm='HS256')
  File "D:\anaconda3\envs\django_vue_back\lib\site-packages\jwt\api_jwt.py", line 143, in encode
    json_payload = self._encode_payload(
  File "D:\anaconda3\envs\django_vue_back\lib\site-packages\jwt\api_jwt.py", line 170, in _encode_payload
    return json.dumps(
  File "D:\anaconda3\envs\django_vue_back\lib\json\__init__.py", line 238, in dumps
    **kw).encode(obj)
  File "D:\anaconda3\envs\django_vue_back\lib\json\encoder.py", line 199, in encode
    chunks = self.iterencode(o, _one_shot=True)
  File "D:\anaconda3\envs\django_vue_back\lib\json\encoder.py", line 257, in iterencode
    return _iterencode(o, 0)
  File "D:\anaconda3\envs\django_vue_back\lib\json\encoder.py", line 179, in default
    raise TypeError(f'Object of type {o.__class__.__name__} '
TypeError: Object of type datetime is not JSON serializable

Process finished with exit code 1
```

报错直接证实了 `"expr"` 不是合法的 JWT 标准时间字段，原本的 `"exp"` 才是 PyJWT 能够识别的字段名。

**4. 改回 `"exp"` 并将过期时间缩为 `seconds=1` 再测（17:10 - 19:01）**

于是把字段名改回 `"exp"`，并将参数调成 `timedelta(seconds=1)`：

```python
    payload = {
        "username": "student",
        "role": "user",
        "exp": datetime.now() + timedelta(seconds=1),
    }
    token = CustomerUtils.create_token(payload)
    print(token)
```

在 `2026/12/15 11:33` 运行得到完整 Token 并输出 `True`：

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InN0dWRlbnQiLCJyb2xlIjoidXNlciIsImV4cCI6MTc5NzMzNDQwNX0.e44FU7PNW75Uk548Ci2c0bZG5iTX_Q-4xQZ3k4fhAHE
True
```

紧接着注释掉生成语句、粘贴该 Token 固定校验，等待超过 1 秒后运行，仍然打印 `True`；随后将末尾 `E` 篡改为 `Q`（`...4fhAHE` → `...4fhAHQ`），则立刻打印：

```
Signature verification failed
False
```

最后我们先注释掉 `# "exp": datetime.now() + timedelta(seconds=1)`，留待核对文档后再补齐正确的 `exp` 写法。

##### 18.2 根因深度剖析与 PyJWT 标准 `exp` 解决方案

把上面两次现象放到一起，其实可以精确锁定两个底层原因：

**问题 1：为什么 `"expr"` 报 `Object of type datetime is not JSON serializable`，而 `"exp"` 不报错？**
- PyJWT 在 `jwt/api_jwt.py` 的 `_encode_payload` 中，**只会对 JWT 规范内置的时间保留字段（`exp`、`iat`、`nbf`）做特殊预处理**，自动把 `datetime` 转成整数 UNIX 时间戳；
- 换成 `"expr"` 后，PyJWT 将其视为普通自定义字段直接交给标准库 `json.dumps()` 序列化，而 `datetime` 对象默认不能被 JSON 序列化，因此立刻抛出 `TypeError`。

**问题 2：为什么 `"exp": datetime.now() + timedelta(seconds=1)` 等了很久还是 `True`？**
- 解码上面控制台真实打印出来的 Payload `eyJ1c2VybmFtZSI6InN0dWRlbnQiLCJyb2xlIjoidXNlciIsImV4cCI6MTc5NzMzNDQwNX0`，里面的内容是：
  ```
  {"username": "student", "role": "user", "exp": 1797334405}
  ```
- 将时间戳 `1797334405` 换算成 UTC 时间，结果是 **`2026-12-15 11:33:25+00:00`** —— 注意当时本机任务栏时间为 **`2026/12/15 11:33`（东八区 UTC+8）**，对应的实际 UTC 时间应当是 `03:33:25`！
- **核心坑点就在这里**：`datetime.now()` 返回的是 **不带时区的本地时间（naive datetime）**。PyJWT 内部通过 `calendar.timegm(value.utctimetuple())` 把 `datetime` 转成时间戳；对于没有时区信息的 naive datetime，`.utctimetuple()` **不会减掉 8 小时**，而是直接把东八区的 `11:33:25` 当作 `11:33:25 UTC`（相当于北京时间 `19:33:25`）。于是写的是 `+1 秒`，实际算出的 `exp` 却在 **8 小时零 1 秒之后**，短时间内调用 `jwt.decode` 自然一直判定未过期！

**可直接落地的标准 `exp` 写法（任选其一）：**

1. **推荐写法：传入带 UTC 时区的 `datetime`**
   ```python
   from datetime import datetime, timedelta, timezone

   payload = {
       "username": "student",
       "role": "user",
       "exp": datetime.now(timezone.utc) + timedelta(seconds=1),
   }
   ```
   此时 `datetime.now(timezone.utc)` 带有明确 UTC 时区，`jwt.encode` 转换出的时间戳精确对应当前 UTC 秒数 + 1；1 秒后调用 `verify_token(token)` 会捕获 `jwt.ExpiredSignatureError`（打印 `Signature has expired`）并返回 `False`。

2. **等价整数时间戳写法：直接使用 UNIX 秒级时间戳**
   ```python
   import time
   from datetime import datetime, timedelta

   # 方式 A：直接使用 time.time()（推荐，简洁无时区歧义）
   payload = {
       "username": "student",
       "role": "user",
       "exp": int(time.time()) + 1,
   }

   # 方式 B：若习惯使用本地 datetime.now()，需显式调用 .timestamp() 转成正确 UTC 时间戳
   payload = {
       "username": "student",
       "role": "user",
       "exp": int((datetime.now() + timedelta(seconds=1)).timestamp()),
   }
   ```

---

#### 十九、认证流程衔接规划：登录签发与 `permission.js` 预习导读（19:02 - 21:09）

##### 19.1 后端签发 Token 与前端 `permission.js`、`login/index.vue` 联动路线

完成了 `create_token`、`parse_token` 和 `verify_token` 这三个核心方法后，接下来我们就可以进入完整的登录认证模块开发，整体前后端衔接脉络如下：

1. **后端登录视图签发**：在用户模块的登录视图（`user/views.py`）中接收前端提交的用户名与密码，校验账号密码通过后，使用 `CustomerUtils.create_token(payload)` 生成 Token 并返回给前端；后续需要鉴权的接口则从请求中取出 Token，依次通过 `verify_token` 验签和 `parse_token` 提取用户信息。
2. **前端路由守卫 `vue_admin_2617/src/permission.js`（当前为注释状态，仅查看预习）**：
   后续启用登录鉴权时，路由跳转都会经过 `src/permission.js` 中的全局前置守卫 `router.beforeEach` 进行拦截判断（文件关键代码片段如下，本节暂未编辑）：

```
const whiteList = ['/login', '/404'] // 不重定向的白名单

// router.beforeEach(async (to, from, next) => { ...
//   // 确定用户是否已登录
//   const hasToken = getToken()
//
//   // 判断是否存在token,没有就重新登陆
//   if (hasToken) {
//     if (to.path === '/login') {
//       // 如果已登录，则重定向到主页
//       next({
//         path: '/'
//       })
//       NProgress.done()
//     } else {
//       // 确定用户是否通过getInfo获得了权限角色
//       const hasRoles = store.getters.roles && store.getters.roles.length > 0
//       // 判断是否已经有roles了
//       if (hasRoles) {
//         next(); //当有用户权限的时候，说明所有可访问路由已生成 如访问没权限的全面会自动进入404页面
//       } else {
//         try {
//           // 1. 获取roles
//           const {
//             roles
//           } = await store.dispatch('user/getInfo') //第一步
//
//           // 2. 根据角色生成可访问路由图
//           const accessRoutes = await store.dispatch('permission/generateRoutes', roles) //第二步
//           // 3. 更新加载路由
//           router.options.routes = store.getters.permission_routes //第三步
//           // 动态添加可访问路由
//           router.addRoutes(accessRoutes)
```

3. **前端登录组件 `vue_admin_2617/src/views/login/index.vue`（当前仅查看预习）**：
   目前登录页之所以输入任意内容就能直接进入首页，是因为 `handleLogin()` 中暂时用 `this.$router.push({ path: '/' })` 直接做了路由跳转，而真正触发请求和保存 Token 的 Vuex 分发代码还处于注释状态：

```
  methods: {
    // ...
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
  }
```

下一阶段着手接入认证流程前，我们可以提前梳理 `src/permission.js`、`src/views/login/index.vue` 以及 `src/router/index.js` 中的动态路由表 `asyncRoutes`，重点理清登录派发 `user/login`、本地持久化保存 Token、以及按角色动态挂载路由的完整调用链。

---

#### 二十、本节常见避坑速查与复习自测

##### 20.1 常见避坑速查表

| 踩坑点 | 典型报错 / 异常现象 | 根因分析 | 正确处理方式 |
| --- | --- | --- | --- |
| `jwt.decode` 算法参数名写错 | 抛出 `TypeError` 或解签失败 | `jwt.encode` 用单数 `algorithm='HS256'`，而 `jwt.decode` 要求复数 `algorithms=['HS256']` | 校验与解析统一传列表 `algorithms=['HS256']` |
| 直接调用 `parse_token` 处理非法 Token | 接口未捕获异常直接 500 崩溃 | PyJWT 无独立布尔校验接口，`jwt.decode` 遇篡改/过期会直接抛异常 | 先调用 `try ... except Exception` 包裹的 `verify_token` 返回 `bool`，为 `True` 再解析 |
| 篡改 Signature 或 Payload 任意字符 | 输出 `Signature verification failed` 并返回 `False` | 签名是对 `Header.Payload` 与 `SECRET_KEY` 计算的摘要，前两者任一变动都会验签失败 | 切勿在前端改动 Token 任意字符；服务端统一以 `verify_token` 拦截 |
| 过期键名误写为 `"expr"` | `TypeError: Object of type datetime is not JSON serializable` | PyJWT 仅自动转换 `exp` / `iat` / `nbf` 等标准时间声明，`"expr"` 会被直接送入 `json.dumps` | 必须使用标准键名 `"exp"` |
| 使用 `"exp": datetime.now() + timedelta(seconds=1)` | 超过 1 秒甚至数小时后校验仍返回 `True` | `datetime.now()` 是无时区 naive 对象，PyJWT 用 `utctimetuple()` 当作 UTC 处理，导致东八区（UTC+8）多出 8 小时 | 改用 `datetime.now(timezone.utc) + timedelta(...)` 或整数时间戳 `int(time.time()) + 1` |
| 前端登录页点击直接跳转但没发请求 | 未向 Django 发登录请求、未保存 Token | `login/index.vue` 中写死了 `this.$router.push({ path: '/' })`，`this.$store.dispatch('user/login', ...)` 处于注释状态 | 后续接入后端登录接口时取消注释，并联动开启 `src/permission.js` 全局路由守卫 |

##### 20.2 复习自测题

1. **为什么 `CustomerUtils.verify_token` 需要用 `try ... except Exception` 包裹 `jwt.decode`，而不是直接调用 PyJWT 的某个内置布尔函数？**
   - 参考答案：PyJWT 没有独立返回 `bool` 的校验函数，签名校验与过期检查全部集成在 `jwt.decode(...)` 中；一旦 Token 被篡改、格式非法或已过期，`jwt.decode` 会直接抛出异常（如 `InvalidSignatureError`、`ExpiredSignatureError`）。通过 `try ... except Exception` 捕获后即可稳定向业务层返回 `True` / `False`。

2. **如果把一个已签发 Token 的第二段 Payload 末尾字符从 `9` 改成 `7`（如本节实测的 `...J9.` → `...J7.`），在开启 `print(e)` 的情况下控制台会打印什么信息？**
   - 参考答案：控制台会打印 `Signature verification failed` 和 `False`。因为 Payload 改动后，服务端用 `settings.SECRET_KEY` 对前两段重新计算出的签名与第三段不一致，触发签名校验失败异常。

3. **为什么在东八区环境下给 `"exp"` 传入 `datetime.now() + timedelta(seconds=1)` 不会在 1 秒后过期？如果想让 Token 精确在 1 秒后过期，代码应如何修改？**
   - 参考答案：`datetime.now()` 生成的是无时区信息（naive）的本地时间，PyJWT 转换时会直接按 UTC 时间处理，导致签出的 `exp` 时间戳比真实 UTC 时间晚 8 小时。应改为 `datetime.now(timezone.utc) + timedelta(seconds=1)`，或直接传入整数 UNIX 时间戳 `int(time.time()) + 1`（或 `int((datetime.now() + timedelta(seconds=1)).timestamp())`）。

4. **后续在前端接入完整登录流程时，`src/views/login/index.vue` 中的 `handleLogin()` 与 `src/permission.js` 各自承担什么职责？**
   - 参考答案：`login/index.vue` 的 `handleLogin()` 负责表单校验通过后通过 `this.$store.dispatch('user/login', this.loginForm)` 调用后端登录接口获取并保存 Token；`src/permission.js` 的 `router.beforeEach` 守卫负责在每次路由切换时检查 Token（`getToken()`）及用户角色（`store.getters.roles`），必要时拉取用户信息并动态生成挂载可访问路由（`router.addRoutes`）。
