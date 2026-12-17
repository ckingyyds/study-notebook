### 第3节：Axios 拦截器统一解包、API 接口层模块化抽离与模板全局配置详解

> **课程日期**：2026年12月10日（第3节）  
> **对应录屏**：`20261210_102114.mp4`（时长 `44分18秒`，1920×1080）  
> **涉及工程**：练习工程 `python2617/vue_2617`（本地演示 `http://localhost:8080/`）与开源后台模板 `vue_admin_2617`（本地演示 `http://localhost:9528/`）  
> **本节核心目标**：掌握 Axios 请求拦截器对请求头（如 JWT Token）的统一注入机制与响应拦截器 `return response.data` 全局解包技巧；读懂生产级后台模板的全局异常/Token 过期拦截写法；学会将分散在组件内部的异步请求抽离到 `src/api/` 进行模块化管理，并理清开源模板剩余目录与 `src/settings.js` 全局配置的维护理念。

#### 课程推进脉络总览

| 时间区间 | 核心模块 | 关键操作与文件 | 核心解决的问题 |
| :--- | :--- | :--- | :--- |
| `00:00 - 06:04` | 一、请求拦截器验证与 JWT Token 结构 | `vue_2617/src/utils/request.js`<br>`vue_2617/src/views/AxiosView.vue` | 验证请求在真正发出前必经请求拦截器；理解前后端分离下统一携带 Token 的意义 |
| `06:05 - 14:15` | 二、响应拦截器链路与 `return response.data` 全局解包 | `vue_2617/src/utils/request.js`<br>`vue_2617/src/views/AxiosView.vue` | 剥离 Axios 外层响应包装，使业务组件 `.then(response)` 直接拿到后端 JSON `{code, msg, data}` |
| `14:16 - 18:22` | 三、回归模板：生产级 `utils/request.js` 逐段拆解 | `vue_admin_2617/src/utils/request.js` | 看懂动态携带 `X-Token`、非 `20000` 统一弹错及 `50008/50012/50014` Token 失效重登处理 |
| `18:23 - 38:53` | 四、前端 API 接口层抽离与模块化管理 | `vue_2617/src/views/UserView.vue`<br>`vue_2617/src/api/user/index.js`<br>`vue_admin_2617/src/api/user.js` | 解决请求代码散落嵌入业务回调的维护痛点；利用 ES6 箭头函数返回 Promise 统一管理接口 |
| `38:54 - 44:18` | 五、模板剩余目录拼图与全局配置 `settings.js` | `vue_admin_2617/src/settings.js` 及 `src/` 全目录 | 掌握 `store`/`layout`/`views`/`settings.js` 职责分工，演示 `sidebarLogo` 开关控制 |

---

#### 一、请求拦截器执行验证与 JWT Token 三段式结构（00:00 - 06:04）

##### 1.1 为什么封装了 `instance` 之后还需要拦截器

在上一节中，我们已经在 `vue_2617/src/utils/request.js` 中通过 `axios.create(...)` 创建并导出了自定义实例 `instance`，集中配置了 `baseURL: 'http://localhost:9000/'` 和 `timeout: 5000`。这样后续所有请求只需写相对路径（如 `/user?action=edit`），IP 或端口变更时也只需修改这一处配置。

但在真实的前后端分离项目中，除了地址前缀和超时时间，我们还有一个高频痛点：**身份凭证（Token）的统一携带**。

- 用户登录认证通过后，后端会返回一个 `token` 作为用户身份识别标识。
- 后续前端每次发送 HTTP 请求访问受保护接口时，都必须携带该 `token`；一旦漏带，后端校验不通过就会判定为非法请求并直接拦截。
- 如果没有拦截器，项目里几十个接口每次请求都要手动拼接或添加 `token`，不仅繁琐，而且只要忘写一处请求就会失败。

`axios` 实例自带两个拦截器——**请求拦截器（`interceptors.request`）**与**响应拦截器（`interceptors.response`）**。凡是通过 `instance` 发出的请求，在真正发送给后端之前，**必定先经过请求拦截器**，我们刚好可以在这里对请求参数、请求头做统一注入。

##### 1.2 JWT Token 三段式结构解析

我们在 `src/utils/request.js` 第 14 行记下了 Token 的典型三段式结构注释：`xxxx.yyyy.zzzz`。一个标准的 JWT Token 由两个点 `.` 分隔为三个部分：

| 组成部分 | 英文名称 | 典型承载内容 | 说明 |
| :--- | :--- | :--- | :--- |
| 第一段（`xxxx`） | Header（头部） | 令牌类型与签名算法 | 声明令牌元数据（如签名使用的算法） |
| 第二段（`yyyy`） | Payload（载荷） | 用户 ID、角色、用户名等用户信息 | 存放业务层面需要识别的用户身份信息 |
| 第三段（`zzzz`） | Signature（签名） | 对前两段结合密钥生成的签名 | 用于后端验证 Token 是否被伪造或篡改 |

##### 1.3 添加打印标识验证请求拦截器执行

我们先查看并修改练习项目 `vue_2617/src/utils/request.js`，在请求拦截器的成功回调第 17 行添加一条 `console.log` 验证信息，确认每次发请求都会经过此处。

**`vue_2617/src/utils/request.js`（添加请求拦截器日志版，第 1–35 行完整还原）：**

```javascript
import axios from 'axios'

//创建一个axios实例  对象
const instance = axios.create({
  // 基础请求路径 http://localhost:8000/user?action=one  http://localhost:8000/user?action=list   /user?action=one
  baseURL: 'http://localhost:9000/',
  // 请求超时时间
  timeout: 5000,
  // 设置请求头参数
  // headers: {'X-Custom-Header': 'foobar'}
});

// 添加请求拦截器  token  识别用户身份的标识    xxxx.yyyy.zzzz
instance.interceptors.request.use(function (config) {
  // 在发送请求之前做些什么
  console.log('---------------请求拦截器---------------')
  return config;
}, function (error) {
  // 对请求错误做些什么
  return Promise.reject(error);
});

// 添加响应拦截器
instance.interceptors.response.use(function (response) {
  // 2xx 范围内的状态码都会触发该函数。
  // 对响应数据做点什么
  return response;
}, function (error) {
  // 超出 2xx 范围内的状态码都会触发该函数。
  // 对响应错误做点什么
  return Promise.reject(error);
});

export default instance;
```

接着，我们在 `vue_2617/src/views/AxiosView.vue` 中用 `instance` 发送请求做两次对比验证：

1. **点击 `PUT` 按钮（`putMethod` 使用 `instance.put('/user?action=edit', user)`）**：
   虽然本地 `9000` 端口尚未启动后端服务，但观察浏览器 `http://localhost:8080/#/axios` 的 Console 面板，顺序如下：
   ```text
   ---------------请求拦截器---------------                             request.js:17
   AxiosError: Network Error
   PUT http://localhost:9000/user?action=edit net::ERR_CONNECTION_REFUSED
   ```
   这说明请求在发出前**确实先执行了请求拦截器**，同时 `baseURL` 已经自动拼接到了 `/user?action=edit` 前面。

2. **将 `getMethod()` 中的 `axios.get(...)` 替换为 `instance.get(...)` 测试通畅接口**：
   修改 `AxiosView.vue` 第 28 行后，`getMethod()` 通过 `instance` 请求外部天气接口（由于传入了完整 `https://...` 绝对路径，本次请求直接发往目标地址）。

**`vue_2617/src/views/AxiosView.vue`（`getMethod` 与 `putMethod` 关键源码）：**

```javascript
import axios from "axios";
import instance from "@/utils/request";

export default {
  name: "AxiosView",
  methods: {
    getMethod() {
      let that = this;
      // axios.get('https://api.shanhe.kim/API/天气.php?city=...')
      instance.get('https://api.shanhe.kim/API/天气.php', {
        params: {
          city: "合肥"
        }
      }).then(function (response) {
        // 处理成功情况  {code,message,data}
        let resp_data = response.data;
        if (resp_data.code == 200) {
          that.$message.success(resp_data.msg)
        } else {
          that.$message.error(resp_data.msg)
        }
      })
        .catch(function (error) {
          // 处理错误情况
          console.log(error);
        })
        .finally(function () {
          // 总是会执行
          console.log('-----finally-------')
        });
    },
    // ... postMethod() 略
    putMethod() {
      let user = {
        id: 1,
        username: "user1",
        password: "123456"
      }
      //
      instance.put('/user?action=edit', user).then(response => {
        console.log('--------------then', response)
      })
    }
  }
}
```

刷新页面点击 `GET` 按钮后，页面顶部弹出绿色提示 `"获取成功"`，Console 按顺序打印：
```text
---------------请求拦截器---------------                             request.js:17
-----finally-------
```
由此证实：只要是通过 `instance` 发出的每一次请求，都会在真正发送之前先经过请求拦截器。

> [!TIP]
> **请求拦截器易错点**：拦截器成功回调函数末尾**必须保留 `return config;`**。如果忘记 `return config`，Axios 拿不到请求配置对象，后续请求会直接报错或无法发出。

---

#### 二、响应拦截器工作链路与 `return response.data` 全局解包（06:05 - 14:15）

##### 2.1 双拦截器全链路工作流程

弄清请求拦截器后，我们再看另一半——**响应拦截器（`instance.interceptors.response.use`）**。当后端接口处理完业务并返回结果时，数据并不会直接跳进组件里的 `.then(response => ...)`，而是会**先经过前端的响应拦截器**，由拦截器处理完毕并 `return` 之后，返回值才真正传递到组件调用处的 `.then()` 参数里。

完整的数据流转链路如下图所示：

```mermaid
flowchart LR
    A["业务组件调用<br/>instance.get(...)"] --> B["请求拦截器<br/>interceptors.request"]
    B -->|"注入请求头 / Token<br/>return config"| C["发送 HTTP 请求至后端"]
    C -->|"后端返回完整响应"| D["响应拦截器<br/>interceptors.response"]
    D -->|"全局解包 return response.data<br/>与状态码/错误统一拦截"| E["组件 .then(response)<br/>直接接收业务数据"]
```

##### 2.2 在响应拦截器中全局解包 `return response.data`

回顾上面 `AxiosView.vue` 的 `getMethod()` 可以发现，原本拦截器直接 `return response;` 时，组件拿到的是 Axios 包装后的完整响应对象（内部包含 `status`、`headers`、以及包在 `data` 属性里的后端业务返回值），因此组件里每次都要多写一行：

```javascript
let resp_data = response.data;
```

而实际上，业务组件几乎每次都不关心 `status`、`headers` 等 HTTP 壳子，真正关心的是后端返回的业务 JSON 数据（即 `response.data`）。如果我们把这层解包操作直接提到全局响应拦截器里统一做掉，所有组件调用处就能省去重复编写 `.data` 的麻烦。

**`vue_2617/src/utils/request.js`（响应拦截器全局解包版，第 14–35 行）：**
将数据从响应拦截器处处理好了返回
```javascript
// 添加请求拦截器  token  识别用户身份的标识    xxxx.yyyy.zzzz
instance.interceptors.request.use(function (config) {
  // 在发送请求之前做些什么
  console.log('---------------请求拦截器---------------')
  return config;
}, function (error) {
  // 对请求错误做些什么
  return Promise.reject(error);
});

// 添加响应拦截器  后端响应结果之后 先经过响应拦截器
instance.interceptors.response.use(function (response) {
  // 2xx 范围内的状态码都会触发该函数。
  console.log('------------响应拦截器----------------')
  // 对响应数据做点什么
  return response.data;
}, function (error) {
  // 超出 2xx 范围内的状态码都会触发该函数。
  // 对响应错误做点什么
  return Promise.reject(error);
});

export default instance;
```

##### 2.3 组件 `.then(response)` 解包前后对比验证

我们先注释掉 `AxiosView.vue` 中 `getMethod()` 原有的 `if/else` 判断，把 `console.log(JSON.stringify(response))` 放进去测试打印结果：

- 刷新点击 `GET` 后，Console 依次输出：
  ```text
  ---------------请求拦截器---------------                             request.js:17
  ------------响应拦截器----------------                             request.js:27
  {"code":200,"msg":"获取成功","data":{"city":"合肥","cityEnglish":"hefei","temp":"2",...}}
  -----finally-------
  ```
- 对比之前：外层冗余的 `status`、`headers` 等字段已经完全消失，组件 `.then(response)` 拿到的**直接就是后端返回的业务 JSON**（含 `code`、`msg`、`data`）。

随后我们解开 `if/else` 注释，把判断语句也改造为直接使用 `response.code` 和 `response.msg`：

**解包前 vs 解包后组件调用代码对比：**

| 对比维度              | 解包前（拦截器 `return response`）                                                                                | 解包后（拦截器 `return response.data`）                                     |
| :---------------- | :-------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------ |
| 组件接收到的 `response` | Axios 完整响应对象（数据包裹在 `response.data` 内）                                                                     | 后端返回的业务 JSON 本体（如 `{ code, msg, data }`）                            |
| 组件取值写法            | `let resp_data = response.data;`<br>`if (resp_data.code == 200) { that.$message.success(resp_data.msg) }` | `if (response.code == 200) { that.$message.success(response.msg) }` |

**`vue_2617/src/views/AxiosView.vue`（改造后 `getMethod` 完整源码）：**

```javascript
    getMethod() {  
  let that = this;  
  // axios.get('https://api.shanhe.kim/API/天气.php?city=...')  
  instance.get('https://api.shanhe.kim/API/天气.php', {  
    params: {  
      city: "合肥"  
    }  
  }).then(function (response) {  
    // 处理成功情况  data  {code,message,data}    console.log(JSON.stringify(response))  
    if (response.code == 200) {  
      that.$message.success(response.msg)  
    } else {  
      that.$message.error(response.msg)  
    }  
  })  
    .catch(function (error) {  
      // 处理错误情况  
      console.log(error);  
    })  
    .finally(function () {  
      // 总是会执行  
      console.log('-----finally-------')  
    });  
},
```

> [!WARNING]
> **解包一致性避坑**：如果全局响应拦截器里**没有**做 `return response.data;` 的解包处理，千万不要在业务组件里直接写 `response.code`！因为此时拿到的仍是未拆封的 Axios 响应对象，必须通过 `response.data.code` 才能取到业务状态码。

---

#### 三、回归前后端后端开源模板：逐段拆解生产级 `utils/request.js`（14:16 - 18:22）

打通了拦截器和全局解包原理后，我们切回开源后台模板工程 `vue_admin_2617`，打开 `src/utils/request.js`，逐段查看真实生产级项目是如何基于拦截器做统一处理的。

**`vue_admin_2617/src/utils/request.js`（完整 69 行源码还原）：**

```javascript
import axios from 'axios'
import { MessageBox, Message } from 'element-ui'
import store from '@/store'
import { getToken } from '@/utils/auth'

// create an axios instance
const service = axios.create({
  baseURL: "http://localhost:8000", // url = base url + request url
  // withCredentials: true, // send cookies when cross-domain requests
  timeout: 5000 // request timeout
})

// request interceptor  请求拦截器
service.interceptors.request.use(
  config => {
    if (store.getters.token) {
      config.headers['X-Token'] = getToken()
    }
    return config
  },
  error => {
    // do something with request error
    console.log(error) // for debug
    return Promise.reject(error)
  }
)

// response interceptor  响应拦截器
service.interceptors.response.use(
  response => {
    const res = response.data
    // if the custom code is not 20000, it is judged as an error.
    if (res.code !== 20000) {
      Message({
        message: res.message || 'Error',
        type: 'error',
        duration: 5 * 1000
      })

      // 50008: Illegal token; 50012: Other clients logged in; 50014: Token expired;
      if (res.code === 50008 || res.code === 50012 || res.code === 50014) {
        // to re-login
        MessageBox.confirm('You have been logged out, you can cancel to stay on this page, or log in again', 'Confirm logout', {
          confirmButtonText: 'Re-Login',
          cancelButtonText: 'Cancel',
          type: 'warning'
        }).then(() => {
          store.dispatch('user/resetToken').then(() => {
            location.reload()
          })
        })
      }
      return Promise.reject(new Error(res.message || 'Error'))
    } else {
      return res
    }
  },
  error => {
    console.log('err' + error) // for debug
    Message({
      message: error.message,
      type: 'error',
      duration: 5 * 1000
    })
    return Promise.reject(error)
  }
)

export default service
```

*(注：第 43 行在录屏窗口右边缘截取至 `'Confirm logo`，结合开源后台模板代码结构推知完整标题字符串为 `'Confirm logout'` 及后续配置对象参数 `{`。)*

##### 3.1 生产级源码逐段解析

1. **实例命名与基础配置（第 7–11 行）**：
   模板把 Axios 实例命名为 `service`（与我们练习项目里的 `instance` 只是变量名不同，本质完全一样），配置了后端基础接口地址 `baseURL: "http://localhost:8000"` 与超时时间 `timeout: 5000`。
2. **请求拦截器动态携带 Token（第 14–26 行）**：
   每次发请求前，判断全局状态 `store.getters.token` 是否存在；若存在，则动态向请求头添加属性 `config.headers['X-Token'] = getToken()`，最后 `return config`。
3. **响应拦截器全局解包与业务状态码拦截（第 29–57 行）**：
   - 先通过 `const res = response.data` 拆出一层业务数据；若校验通过（`res.code === 20000`），走到 `else` 分支直接 `return res` 返回给调用方。
   - **非 `20000` 统一弹错**：只要业务状态码不等于 `20000`，即判定为业务失败，直接调用 Element UI 的 `Message` 弹窗提示 `res.message || 'Error'`（`type: 'error'`，持续 `5 * 1000` 即 5 秒）。
   - **Token 异常专门拦截与重登跳转**：若状态码属于 `50008`（非法 Token）、`50012`（其他客户端登录）或 `50014`（Token 已过期），则弹出 `MessageBox.confirm` 确认框提示重新登录，确认后派发 `store.dispatch('user/resetToken')` 清空凭证并 `location.reload()` 刷新跳转。
4. **HTTP 请求失败兜底处理（第 58–66 行）**：
   若服务端响应超时或状态码超出 `2xx` 范围，进入第二个参数 `error => { ... }` 回调，同样使用 `Message` 弹出错误提示。

> [!IMPORTANT]
> **全局拦截带来的调用简化**：由于开源模板已经在响应拦截器里把**业务错误状态码**与 **HTTP 层响应错误**统一做了全局弹窗提示，我们在具体业务组件中发送请求时，只需链式编写 `.then(...)` 处理正常业务分支即可，连 `.catch(...)` 都不必在每个请求里重复编写。

---

#### 四、前端 API 接口层抽离：从组件散落调用到 `src/api` 模块化管理（18:23 - 38:53）

理解了 `src/utils/request.js` 对异步请求的底层封装后，我们接下来看开源模板里与请求紧密配合的另一个核心目录——`src/api/`（**API = Application Interface，应用接口层**）。为了把为什么需要这一层彻底讲透，我们先切回练习项目 `vue_2617` 走一遍演进过程。

##### 4.1 过渡演示：在 `UserView.vue` 中直接调用 `instance`

我们先在 `vue_2617/src/views/` 下新建 `UserView.vue`，并在 `vue_2617/src/router/index.js` 中注册路由：

**`vue_2617/src/router/index.js`（新增 `/user` 路由片段，第 59–63 行）：**

```javascript
    {
      path: '/user',
      name: 'user',
      component: () => import('@/views/UserView.vue')
    }
```

同时在 `App.vue` 顶部导航栏加入对应的 `<router-link>` 入口（页面展示为 `... | Axios | user |`）。接着我们在 `UserView.vue` 中模拟“查询”“新增”“修改”三个用户操作按钮，直接导入 `instance` 编写请求方法：

**`vue_2617/src/views/UserView.vue`（过渡直调版完整源码）：**

```vue
<script>
import instance from "@/utils/request";

export default {
  name: "UserView",
  methods: {
    selectUser() {
      instance.get('/user?action=list').then((response) => {
        console.log('--------userSelect----------',response)
      })
    },
    addUser() {
      instance.post('/user?action=add').then((response) => {
        console.log('--------userSelect----------',response)
      })
    },
    editUser() {
      instance.put('/user?action=edit').then((response) => {
        console.log('--------userSelect----------',response)
      })
    }
  }
}
</script>

<template>
  <div>
    <el-button type="primary" plain @click="selectUser">查询</el-button>
    <el-button type="primary" plain @click="addUser">新增</el-button>
    <el-button type="primary" plain @click="editUser">修改</el-button>
  </div>
</template>

<style scoped>

</style>
```

*(注：演示中通过复制 `selectUser` 编写 `addUser` 与 `editUser`，因此三处 `console.log` 字符串均保留为 `'--------userSelect----------'`。)*  
在浏览器 `http://localhost:8080/#/user` 打开 F12 Network 面板分别点击“查询”“新增”“修改”按钮，可以看到 `user?action=list`、`user?action=add`、`user?action=edit` 均已正常发出（因本地 `9000` 端口未启动后端，请求状态显示 `net::ERR_CONNECTION_REFUSED`）。

##### 4.2 痛点剖析：对照 `TableView.vue` 看清接口散落嵌套的弊端

在上面只有三个测试按钮的 `UserView.vue` 里，三个请求方法摆在一起似乎一目了然。但实际业务开发中的组件不可能这么简单——我们打开之前写过的 `vue_2617/src/views/TableView.vue` 对照查看：

**`vue_2617/src/views/TableView.vue`（方法结构片段，第 37–87 行）：**

```javascript
  methods: {
    handleEdit(index, row) {
      // 发送编辑请求
      console.log(index, JSON.stringify(row));
    },
    handleDelete(index, row) {
      // ... 前置确认弹框调用
      }).then(() => {
        // 发送删除请求
        console.log(index, JSON.stringify(row));
      }).catch(() => {
        this.$message({
          type: 'info',
          message: '已取消删除'
        });
      });
    },
    // 复选框改变时回调  val  所有选中行数据
    handleSelectionChange(val) {
      this.multipleSelection = val.map(v => v.id);
      console.log(JSON.stringify(this.multipleSelection))
    },
    // 批量删除
    batchDel() {...},

    handleSizeChange(val) {...},
    handleCurrentChange(val) {
      console.log(`当前页：${val}`);
      // 发送请求 获取当前页数据
    }

  }
```

可以看到，真实表格组件里不仅方法众多（`handleEdit`、`handleDelete`、`handleSelectionChange`、`batchDel`、`handleSizeChange`、`handleCurrentChange`），而且请求逻辑往往**深嵌在业务逻辑内部**（比如 `handleDelete` 的删除请求必须嵌在二次确认框的 `.then()` 回调里面）。

如果把每个接口的 URL 和请求方法直接硬编码在各自组件的业务方法里：
- 一旦模块代码膨胀，各个请求就会散落嵌套在组件的各个角落；
- 后期如果后端修改了某个接口路径或参数名，我们不得不在冗长的组件代码里逐行翻找“编辑请求在哪发的”“删除请求嵌在哪一层回调里”，项目规模越大越难以维护。

##### 4.3 抽离接口层：新建 `src/api/user/index.js` 与 ES6 箭头函数原理

为了避免请求散落到业务组件中，我们在 `vue_2617/src/` 下新建目录 `api/user/`，并在其下创建 `index.js`，将用户模块的所有后端接口统一集中维护在此文件内。

**`vue_2617/src/api/user/index.js`（抽离后完整源码）：**

```javascript
import instance from "@/utils/request";

// Promise  ()=>{}  匿名函数 findUser()
export const findUser = () => instance.get('/user?action=list')
export const saveUser = (user) => instance.post('/user?action=add', user)
export const updateUser = (user) => instance.put('/user?action=list',user)
```

> [!NOTE]
> **像素核对与实操提醒**：在录屏第 `35:19` 处，`updateUser` 行复制自第 4 行改写 `.put` 后，URL 参数字符串仍保留着 `'/user?action=list'`；在实际项目对接后端时，需注意将其对应修改为更新接口路径（如 `'/user?action=edit'`）。

这段看似短短几行的接口层封装，包含了两个核心 JavaScript/ES6 原理：

1. **ES6 箭头函数单行返回值简写规则**：
   - `() => {}` 本质上是一个匿名函数，用 `export const findUser = ...` 为它命名并导出后，外部就能按函数名 `findUser()` 调用。
   - **完整等价写法**：
     ```javascript
     export const findUser = () => { return instance.get('/user?action=list') }
     ```
   - 当箭头函数的方法体中**只有一行 `return` 语句**时，可以同时省略大括号 `{}` 和 `return` 关键字，简写为：
     ```javascript
     export const findUser = () => instance.get('/user?action=list')
     ```
   - 若接口需要传参（如 `saveUser`、`updateUser`），只需在箭头函数参数列表接收 `(user)`，再作为请求体参数透传给 `instance.post(..., user)` 或 `instance.put(..., user)` 即可。

2. **为什么组件调用 `findUser()` 后还能继续写 `.then()`？**
   - `instance.get(...)` / `instance.post(...)` / `instance.put(...)` 的返回值本身就是一个 **Promise 对象**。
   - `findUser` 函数相当于把这个 **Promise 对象**原封不动地 `return` 给了调用方，因此外部组件调用 `findUser()` 拿到返回值后，依然可以直接链式调用 `.then(res => ...)` 来处理异步响应结果。

##### 4.4 重构 `UserView.vue` 并对照开源模板 `src/api/user.js`

接口层抽离完毕后，`UserView.vue` 中再也不需要直接导入 `instance`，而是直接按需导入 API 函数即可。

**`vue_2617/src/views/UserView.vue`（重构终版完整源码）：**

```vue
<script>
import {findUser,saveUser,updateUser} from "@/api/user";

export default {
  name: "UserView",
  methods: {
    selectUser() {
      findUser().then((res) => {

      })
    },
    addUser() {
      saveUser({}).then(res => {

      })
    },
    editUser() {
      updateUser({}).then(res => {

      })
    }
  }
}
</script>

<template>
  <div>
    <el-button type="primary" plain @click="selectUser">查询</el-button>
    <el-button type="primary" plain @click="addUser">新增</el-button>
    <el-button type="primary" plain @click="editUser">修改</el-button>
  </div>
</template>

<style scoped>

</style>
```

*(注：因为我们在 `src/api/user/` 下使用的是默认文件名 `index.js`，所以导入路径简写为 `"@/api/user"` 即可自动定位到 `src/api/user/index.js`。)*

**维护性对比收益**：
- 若某个接口参数或路径变动（例如把 `action=list` 改成 `action=lst`），只需打开 `src/api/user/index.js` 修改这一处，无需钻进组件内部翻找；
- 若后端服务器 IP 或端口变动，只需打开 `src/utils/request.js` 修改 `baseURL` 这一处，所有 API 模块和组件无需任何改动。

紧接着，我们切换回开源模板工程打开 `vue_admin_2617/src/api/user.js`，可以看到完全一致的分层设计：

**`vue_admin_2617/src/api/user.js`（完整 24 行源码）：**

```javascript
import request from '@/utils/request'

export function login(data) {
  return request({
    url: '/users/login',
    method: 'post',
    data
  })
}

export function getInfo(token) {
  return request({
    url: '/users/info',
    method: 'get',
    params: { token }
  })
}

export function logout() {
  return request({
    url: '/users/logout',
    method: 'post'
  })
}
```

模板中只是把导入的实例命名为 `request`，并用标准命名函数 `export function ...` 显式写出 `return request({ url, method, ... })`（与我们练习项目里的箭头函数简写完全等价，同样返回 Promise）。未来开发学生、角色、课程、班级等各业务模块时，也都会按模块统一维护在 `src/api/` 目录下。

**前后端可维护架构思想呼应**：
这其实与我们在后端（如 Django 项目）中把响应状态码抽离为 `ResponseStatus`、把统一响应体封装为 `ResponseResult`、把通用工具沉淀到 `CustomerUtils`，并按业务模块拆分 `urls` 和 `views` 是**完全同一套工程化思想**——小项目时似乎觉得多建一层文件有些繁琐，但随着项目规模不断扩大，结构越清晰、越容易在后期维护中快速定位与修改。

---

#### 五、开源模板剩余核心目录拼图与全局配置 `src/settings.js`（38:54 - 44:18）

搞定了 `utils/request.js` 与 `api/` 后，我们把开源后台模板 `vue_admin_2617/src/` 下剩余的几个核心目录和文件逐一拼齐：

##### 5.1 剩余核心目录职责梳理

1. **`src/store/`（含 `index.js`、`getters.js`、`modules/`）**：
   集成了 Vuex 全局状态管理。例如用户登录成功后后端返回的 `token` 以及当前用户信息，后续多个组件都需要读取和共享，就统一存放在 `store` 中管理。
2. **`src/layout/`（含 `index.vue`、`mixin/`、`components/`）**：
   负责搭建整个后台管理系统的 T 字型页面骨架，并做了细粒度组件拆分。展开 `layout/components/` 可以看到 `Sidebar`（左侧菜单栏）、`Navbar.vue`（顶部导航栏）、`TagsView`（多标签页栏）、`AppMain.vue`（主体内容展示区）以及 `index.js`。
3. **`src/styles/`**：
   模板内置的全局 CSS / SCSS 样式文件，通常直接沿用即可。
4. **`src/views/`**：
   存放与路由绑定的业务页面组件，目前模板已预先建好了各业务模块目录骨架：`ai/`、`attendance/`、`clazz/`、`course/`、`dashboard/`、`dept/`、`login/`、`online/`、`role/`、`student/`、`template/`、`user/` 以及 `404.vue`。打开 `views/student/index.vue` 可以看到，里面目前只有占位标题代码，后续按业务需求逐个填充即可：
   ```vue
   <script>
   export default {
     name: 'index'
   }
   </script>

   <template>
     <h1>学生管理</h1>
   </template>

   <style scoped lang="scss">

   </style>
   ```
5. **`src/icons/` 与 `src/components/`**：
   分别存放 SVG 图标资源与全项目复用的公共小组件。
6. **`src/permission.js`（呼应前节）**：
   全局权限校验入口，内部引入了 `NProgress` 页面进度条与白名单 `const whiteList = ['/login', '/404']`，通过 `router.beforeEach(...)` 路由守卫实现未登录拦截以及后续动态菜单、动态路由控制。

##### 5.2 全局配置文件 `src/settings.js` 源码与运行效果演示

最后我们重点查看 `vue_admin_2617/src/settings.js`，这是一个专为项目全局易变参数抽离出来的配置文件。

**`vue_admin_2617/src/settings.js`（完整 16 行源码）：**

```javascript
module.exports = {
  title: '合肥一元数智',

  /**
   * @type {boolean} true | false
   * @description Whether fix the header
   */
  fixedHeader: false,

  /**
   * @type {boolean} true | false
   * @description Whether show the logo in sidebar
   * 关闭开启Logo
   */
  sidebarLogo: true
}
```

我们在终端执行 `npm run dev` 启动项目（访问地址 `http://localhost:9528/`），现场修改 `sidebarLogo` 验证配置效果：
- **`sidebarLogo: true` 时**：浏览器页面侧边栏左上角正常显示 Logo 图标与标题 `"合肥一元数智"`。
- **修改为 `sidebarLogo: false` 并保存刷新后**：热更新编译完成，侧边栏左上角 Logo 区域立刻隐藏，只保留下方的 `"首页"` 与 `"系统管理"` 菜单。

**`settings.js` 的工程配置理念**：
像系统标题 `title`、是否固定头部 `fixedHeader`、是否开启侧边栏 Logo `sidebarLogo`，以及我们后续还会用到的**第三方服务器地址**（例如初期对接阿里云服务，后期可能切换为腾讯云，在第 15 行写注释预留 `// 第三方服务器的地址`）等**未来可能会发生动态变更的参数**，全部统一集中配置在 `settings.js` 中，业务代码只需按需导入读取。这样将来环境或服务商更换时，只需改这一个配置文件即可全局生效，无需在代码库里四处搜索替换。

##### 5.3 开源模板 `src/` 全目录职责速查汇总表

| 目录 / 文件 | 核心职责 | 关键子文件 / 典型内容 |
| :--- | :--- | :--- |
| `src/utils/` | 全局底层工具封装 | `request.js`（Axios 实例 + 请求/响应拦截）、`auth.js`、`validate.js`、`get-page-title.js` |
| `src/api/` | 前端应用接口层（按业务模块抽离） | `user.js`（`login`、`getInfo`、`logout`），后续扩展学生、角色、课程等接口模块 |
| `src/store/` | Vuex 全局状态管理 | `index.js`、`getters.js`、`modules/`（全局共享 `token`、用户信息等） |
| `src/router/` | 路由配置中心 | 静态路由与动态路由配置 |
| `src/permission.js` | 全局权限验证与路由守卫 | `NProgress` 进度条、`whiteList`、`router.beforeEach` |
| `src/layout/` | 后台 T 字型主骨架布局 | `index.vue`、`mixin/`、`components/`（`Sidebar`、`Navbar.vue`、`TagsView`、`AppMain.vue`） |
| `src/views/` | 业务视图页面组件（待开发填充） | `student/`、`user/`、`role/`、`course/`、`clazz/`、`dept/`、`login/`、`404.vue` 等 |
| `src/settings.js` | 全局动态配置参数中心 | `title`、`fixedHeader`、`sidebarLogo` 及未来扩展的第三方服务地址 |
| `src/styles/` | 全局样式表 | 预设基础 CSS / SCSS 样式 |
| `src/icons/` & `src/components/` | 图标与公共基础组件 | 图标文件及可复用 UI 小组件 |
| `src/main.js` & `src/App.vue` | 应用入口与根组件 | 挂载 Vue 实例、加载全局插件与权限配置 |

---

#### 六、本节常见避坑速查与复习自测

##### 6.1 本节常见避坑速查表

| 场景 / 问题现象 | 根本原因 | 正确处理方式 |
| :--- | :--- | :--- |
| 发出请求后一直卡住、未进入后端也报错 | 请求拦截器忘记 `return config;` | 在 `interceptors.request.use` 成功回调结尾必须 `return config;` |
| 组件 `.then(response)` 里取 `response.code` 为 `undefined` | 响应拦截器仍写着 `return response;`，没有全局解包 `response.data` | 确认响应拦截器写为 `return response.data;`；若未解包，组件需按 `response.data.code` 取值 |
| 传入 `https://...` 完整网址时没有拼接 `baseURL` | Axios 遇到以协议开头的绝对 URL 时会自动忽略 `baseURL` | 访问本系统后端接口时只传相对路径（如 `/user?action=list`），由 `baseURL` 统一补全前缀 |
| API 模块函数写上 `{}` 后调用 `.then()` 报 `Cannot read properties of undefined` | 箭头函数加上大括号 `{}` 后变成了普通函数体，忘记写 `return` 导致函数返回 `undefined` | 要么省略 `{}` 写成单行 `() => instance.get(...)`，要么保留 `{}` 并显式 `return instance.get(...)` |
| 从 `findUser` 复制出 `updateUser` 后请求了错误接口 | 复制代码时只改了请求方法 `.put`，漏改了 URL 参数 `action=list` | 抽离 API 函数后逐行核对 HTTP 方法（`get`/`post`/`put`/`delete`）与路径参数（如改为 `action=edit`） |
| 使用开源模板时组件还到处手写 `.catch()` 弹错误框 | 未利用模板在 `src/utils/request.js` 中全局统一处理的机制 | 业务失败（非 `20000`）和 HTTP 错误已由响应拦截器统一弹 `Message` 并返回 rejected Promise，调用处专注 `.then()` 即可 |

##### 6.2 复习自测题

1. **为什么我们在前后端分离项目中要在请求拦截器里统一处理 Token，而不能只在某几个接口里手动携带？JWT Token 的 `xxxx.yyyy.zzzz` 三段式结构分别对应什么？**
   - **参考要点**：用户登录认证后，后续每一次访问受保护接口都要携带 `token` 进行身份验证，否则后端会判定为非法请求并拦截；手动携带极易遗漏且冗余，而通过请求拦截器可在请求真正发送前统一注入请求头（如模板中的 `config.headers['X-Token'] = getToken()`）。`xxxx.yyyy.zzzz` 依次为 Header（头部）、Payload（载荷，存放用户 ID/角色/名称等信息）和 Signature（签名）。

2. **当我们在响应拦截器写下 `return response.data;` 后，组件 `.then(response)` 的数据结构发生了什么变化？如果没写这句解包会怎样？**
   - **参考要点**：解包前组件拿到的是 Axios 完整响应对象（含 `status`、`headers` 等，后端 JSON 包在 `response.data` 内）；全局解包后，组件 `.then(response)` 直接拿到后端返回的业务 JSON 对象，可直接读取 `response.code`、`response.msg`、`response.data`。如果未在拦截器解包而直接按 `response.code` 取值会得到 `undefined`。

3. **对照开源模板 `vue_admin_2617/src/utils/request.js`，当后端返回的业务状态码 `res.code` 不等于 `20000`（特别是 `50008`、`50012`、`50014`）时，拦截器依次做了哪些处理？**
   - **参考要点**：先通过 Element UI `Message` 弹出 5 秒错误提示框；若状态码为 `50008`（非法 Token）、`50012`（其他客户端登录）或 `50014`（Token 过期），进一步弹出 `MessageBox.confirm` 确认重登框，用户确认后派发 `store.dispatch('user/resetToken')` 清理 Token 并执行 `location.reload()` 刷新页面；最后统一返回 `Promise.reject(new Error(...))`。

4. **我们为什么要把请求从 `UserView.vue` / `TableView.vue` 等组件内部抽离到 `src/api/user/index.js`？简写箭头函数 `export const findUser = () => instance.get('/user?action=list')` 为什么能让组件直接链式调用 `.then()`？**
   - **参考要点**：真实业务组件中请求往往深嵌在弹框确认回调、分页切换等复杂逻辑内部，直接散落在组件里会导致后期接口变动时极难查找与维护；抽离到 `src/api/` 后按模块集中管理接口，修改一处即可。该箭头函数省略了 `{}` 和 `return`，等价于 `{ return instance.get(...) }`，而 `instance.get(...)` 返回的本身就是一个 Promise 对象，因此调用 `findUser()` 后可以直接继续 `.then()`。

5. **在开源模板的目录结构中，`src/store/`、`src/layout/`、`src/settings.js` 各自承担什么角色？把类似第三方服务器地址和 `sidebarLogo` 这样的参数放在 `settings.js` 有什么好处？**
   - **参考要点**：`src/store/` 是 Vuex 全局状态管理目录，用于跨组件共享 `token`、用户信息等数据；`src/layout/` 负责后台 T 字型主骨架布局及 `Sidebar`/`Navbar`/`TagsView`/`AppMain` 子组件拆分；`src/settings.js` 用于集中存放全局动态可变参数（如 `title`、`fixedHeader`、`sidebarLogo` 及第三方服务地址）。集中配置后，项目需求或部署环境变更时只需修改这一处，避免在大量业务文件中四处查找改动。
