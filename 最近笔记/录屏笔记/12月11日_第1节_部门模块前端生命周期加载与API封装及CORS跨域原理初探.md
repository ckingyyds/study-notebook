### 第1节：部门模块前端生命周期加载、API 封装与 CORS 跨域原理初探

> **本节核心摘要**：本节我们围绕前后端分离架构下的**部门管理模块首屏数据联调**展开实践。我们首先恢复侧边栏 Logo 并在开发期将系统管理路由临时挂载至静态路由 `constantRoutes`，同时把表格字段与后端接口对齐为 `dept_name`、`leader`、`address`；接着基于 Vue 2 八大生命周期钩子选定最早可安全访问 `data` 的 `created()` 自动发请求；随后封装 `src/api/dept/index.js` 并厘清 ES6 默认导出与分别导出的差异；最后通过浏览器联调依次定位了 `ERR_CONNECTION_REFUSED` 与 `CORS policy` 跨域拦截，深入剖析同源策略三要素与 `OPTIONS` 预检流程，并在后端虚拟环境中完成 `django-cors-headers` 的安装与模块注册。

| 阶段 | 时间范围 | 核心推进任务 | 涉及关键文件 / 工具 / 概念 |
| :--- | :--- | :--- | :--- |
| 一 | 00:00 - 08:36 | 恢复侧边栏 Logo、临时挂载开发期静态菜单、对齐部门表格字段与分页状态 | `src/settings.js`、`src/permission.js`、`src/router/index.js`、`src/views/dept/index.vue` |
| 二 | 08:37 - 15:29 | 对比 Vue 8 大生命周期钩子，选定 `created()` 并完成控制台自动触发验证 | Vue 生命周期钩子、`created()` vs `beforeCreate()` |
| 三 | 15:30 - 26:40 | 封装部门 API 模块，对比 `export default` 与 `export const` 并在组件中调用 | `src/utils/request.js`、`src/api/dept/index.js`、Promise 对象 |
| 四 | 26:41 - 44:14 | 前后端联调排错、剖析同源策略与 `OPTIONS` 预检、安装配置 `django-cors-headers` | `ERR_CONNECTION_REFUSED`、CORS、`django_vue_back2617/settings.py` |
| 五 | 总结复盘 | 本节高频避坑速查与知识点自测 | 避坑对照表、5 道自测题及参考要点 |

---

#### 一、恢复侧边栏 Logo、开发期静态菜单挂载与部门页面字段适配（00:00 - 08:36）

##### 1.1 恢复全局侧边栏 Logo 与标题显示

启动前端项目并访问 `http://localhost:9528/#/dashboard` 时，页面初始只显示占位内容 `name:`，左侧边栏顶部的 Logo 与系统名称处于隐藏状态。我们打开全局配置 `src/settings.js`，将 `sidebarLogo` 重新改为 `true`：

```js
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
  //  第三方服务器的地址
}
```

保存后刷新浏览器，左侧边栏顶部即显示出系统 Logo 与标题 `合肥一元数智`。首页（`dashboard`）后续会进一步改造为折线图、柱状图、饼图等数据可视化面板，本节我们暂保留占位内容，优先打通系统管理中的**部门管理**模块。

##### 1.2 开发期静态菜单挂载：`constantRoutes` 与 `asyncRoutes` 的临时切换

在当前前端工程中，左侧菜单栏是根据路由表**动态渲染**的：路由表中配置了哪些可访问路由，左侧菜单就会生成对应的导航项。完整的权限路由控制逻辑位于 `src/permission.js` 的全局路由守卫中，但目前尚未开发用户登录认证接口，因此 `src/permission.js` 中的全局守卫处于注释关闭状态：

```js
const whiteList = ['/login', '/404'] // 不重定向的白名单

// router.beforeEach(async (to, from, next) => { ...
```

在 `src/router/index.js` 中，路由分为两类：
- **`asyncRoutes`**：动态路由，需要结合用户角色（如 `roles: ['admin']`）通过登录鉴权后动态加载；
- **`constantRoutes`**：静态路由，无需登录认证即可直接渲染在左侧菜单中。

为了让开发阶段的**系统管理**（用户管理、角色管理、部门管理）能够在无登录态时直接显示并调试，我们先将 `/system` 路由块临时放入 `constantRoutes` 中：

```js
export const constantRoutes = [
  // ... 省略首页等基础静态路由
  {
    path: '/system',
    component: Layout,
    redirect: '/system/user',
    name: 'system',
    meta: {title: '系统管理', icon: 'el-icon-setting', roles: ['admin']},
    children: [
      {
        path: 'user',
        name: 'user',
        component: () => import('@/views/user/index'),
        meta: {title: '用户管理', roles: ['admin']}
      },
      {
        path: 'role',
        name: 'role',
        component: () => import('@/views/role/index'),
        meta: {title: '角色管理', roles: ['admin']}
      }
      // 部门管理子路由（dept -> @/views/dept/index）位于其后，共同挂载在 /system 下
    ]
  }
]
```

> **开发期避坑提示**：系统管理模块并非所有登录用户都能查看。后续一旦开发完用户登录认证并重新开启 `src/permission.js` 路由守卫，**必须将 `/system` 从 `constantRoutes` 中移除**，回归 `asyncRoutes` 按角色权限动态加载，否则未授权角色也能直接看到系统管理菜单。

##### 1.3 部门管理页面字段适配与分页、表单初始结构

点击左侧菜单中的**部门管理**，路由跳转到 `http://localhost:9528/#/system/dept`，对应组件为 `src/views/dept/index.vue`。

该组件模板中已基于 Element UI 的 `<el-table>` 与 `<el-pagination>` 搭建了基础布局，但表格列绑定字段必须与后端数据库及接口返回的 JSON 属性名**完全一致**，否则表格列将无法渲染数据。此前模板中部门经理列的 `prop` 写的是 `"manage"`，而后端部门字段为 `dept_name`、`leader`、`address`，因此我们将 `prop="manage"` 修正为 `prop="leader"`：

```html
<template>
  <div class="container">
    <div class="table">
      <el-table
        :data="tableData"
        style="..."
      >
        <el-table-column
          prop="dept_name"
          label="部门名称"
        >
        </el-table-column>
        <el-table-column
          prop="leader"
          label="部门经理"
        >
        </el-table-column>
        <el-table-column
          prop="address"
          label="部门地址"
        >
        </el-table-column>
        <el-table-column label="操作">
          <template slot-scope="scope">
            <el-button
              size="mini"
              @click="handleEdit(scope.$index, scope.row)"
            >编辑</el-button>
            <el-button
              size="mini"
              type="danger"
              @click="handleDelete(scope.$index, scope.row)"
            >删除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>
    <div class="paginator">
      <el-pagination
        @size-change="handleSizeChange"
        @current-change="handleCurrentChange"
        :current-page="currentPage"
        :page-sizes="[5, 10, 20, 30, 40]"
        :page-size="size"
        layout="total, sizes, prev, pager, next, jumper"
        :total="total"
      >
      </el-pagination>
    </div>
    <!-- 弹窗 -->
    <div>...</div>
  </div>
</template>
```

对应的 `<script>` 中，`data()` 与 `methods` 维护了分页参数、表格数据源、表单校验规则及事件回调。需要注意的是，分页组件 `:page-sizes="[5, 10, 20, 30, 40]"` 的第一项是 `5`，因此 `data()` 中的默认 `size` 也必须设置为 `5`，`currentPage` 默认 `1`，`total` 默认 `0`：

```js
export default {
  name: 'index',
  data() {
    return {
      title: '新增',
      dialogFormVisible: false,
      formLabelWidth: '80px',
      currentPage: 1,
      size: 5,
      total: 0,
      tableData: [],
      form: {'name': ''...},
      rules: {
        name: [
          { required: true, message: '请输入部门名称', trigger: 'blur' }
        ],
        address: [
          { required: true, message: '请输入部门地址', trigger: 'blur' }
        ],
        manage: [
          // ...
        ]
      }
    }
  },
  methods: {
    submitForm() {
      this.$refs.formData.validate(val => {
        // ...（录屏中此处校验通过分支处于折叠状态）
        // 校验未通过分支：this.$notify.warning('请填写完整的表单数据')
      })
    },
    handleSizeChange(val) {
      this.size = val
      this.tableDataPage()
    },
    handleCurrentChange(val) {
      this.currentPage = val
      this.tableDataPage()
    },
    handleEdit(index, row) {
      this.title = '编辑'
      this.dialogFormVisible = true
      // 发送异步请求 获取部门信息
    }
  }
}
```

| 表格/分页/表单关键属性 | 调整前 / 易错写法 | 核对后取值 / 说明 | 原因剖析 |
| :--- | :--- | :--- | :--- |
| 部门名称列 `prop` | `name` | `dept_name` | 需与后端序列化返回的部门名称字段名一致 |
| 部门经理列 `prop` | `manage` | `leader` | 不修改会导致后端返回的 `leader` 数据无法填充单元格 |
| 部门地址列 `prop` | `address` | `address` | 与后端字段保持一致，无需改动 |
| 操作列作用域传参 | — | `handleEdit(scope.$index, scope.row)` / `handleDelete(scope.$index, scope.row)` | 传递当前行索引与整行数据对象，供后续编辑回显与删除使用 |
| 分页默认值 | `size` 与下拉选项不一致 | `currentPage: 1`、`size: 5`、`total: 0` | `size: 5` 需与 `:page-sizes="[5, 10, 20, 30, 40]"` 首项保持一致 |
| 表单校验提醒 | — | `this.$refs.formData.validate(...)` 与 `this.$notify.warning(...)` | 提交前校验规则，未通过时给出右上角通知提示 |

---

#### 二、Vue 8 大生命周期钩子选型：为什么在 `created` 中自动请求首屏数据（08:37 - 15:29）

##### 2.1 首屏请求的“自动触发”诉求

当我们在左侧菜单点击**部门管理**切换到 `src/views/dept/index.vue` 时，页面应该**自动加载并渲染**部门列表，而不能要求用户进入空白表格后再手动点击“获取列表”按钮。由于后端目前先实现了“查询所有部门”接口，我们要在组件被路由匹配并创建的那一刻自动向后端发请求，并将拿到的数据赋值给 `this.tableData`。

##### 2.2 Vue 2 八大生命周期函数对比与选型逻辑

在 Vue 2 组件的完整生命周期中，共有 8 个核心钩子函数。我们可以按执行阶段与触发条件将它们划分为“初始化自动执行阶段（前 4 个）”和“条件触发阶段（后 4 个）”：

| 生命周期钩子 | 所属阶段 | 是否需要条件触发 | `data` 与 `methods` 是否可用 | 真实 DOM 是否已挂载 | 是否适合作为首屏数据请求时机 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `beforeCreate` | 创建前 | 否（创建自动执行） | **不可用**（数据代理未完成，拿不到 `this.tableData`） | 否 | **不适合**：仅完成了事件与生命周期初始化，无法给 `data` 属性赋值 |
| **`created`** | **创建后** | **否（创建自动执行）** | **可用**（已完成 `data` 数据代理与 `methods` 注入） | 否 | **推荐（首选）**：最早可安全访问 `this.tableData` 并发起异步请求 |
| `beforeMount` | 挂载前 | 否（挂载自动执行） | 可用 | 否（仅完成虚拟 DOM 编译） | 可用，但晚于 `created` |
| `mounted` | 挂载后 | 否（挂载自动执行） | 可用 | **是**（已渲染到真实 DOM） | **可用**：适合需要同时操作 DOM 的请求；纯数据请求比 `created` 略晚 |
| `beforeUpdate` | 更新前 | **是**（依赖响应式数据变更） | 可用 | 是（旧 DOM 尚未更新） | **排除**：首屏加载时数据尚未变更，不会自动执行 |
| `updated` | 更新后 | **是**（依赖响应式数据变更） | 可用 | 是（DOM 已更新） | **排除**：条件触发，且在此请求并改写数据极易导致死循环 |
| `beforeDestroy` | 销毁前 | **是**（切离路由/销毁组件时） | 可用 | 是 | **排除**：组件即将销毁，仅用于清理定时器或解绑事件 |
| `destroyed` | 销毁后 | **是**（组件已完全销毁） | 已解绑 | 否 | **排除**：收尾阶段，组件已失效 |

总结选型逻辑，其实就两步排除法：
1. **排除后 4 个钩子（`beforeUpdate`、`updated`、`beforeDestroy`、`destroyed`）**：它们都依赖特定触发条件（数据变化或路由切走销毁组件），无法满足“一进入组件就自动加载”的需求；
2. **在自动执行的前 4 个中排除 `beforeCreate`**：在 `beforeCreate()` 执行时，Vue 实例仅仅刚完成生命周期与事件监听的初始化，`data()` 中的数据代理尚未建立。由于我们请求拿到数据后需要通过 `this.tableData = ...` 完成赋值，如果在 `beforeCreate()` 中访问 `this.tableData` 是找不到的。因此**最早且最安全**的发请求时机就是 `created()`（当然在实际项目中也有放在 `mounted()` 的写法，二者皆可完成赋值，而 `created()` 能更早发出网络请求）。

##### 2.3 路由切换自动触发测试

我们在 `src/views/dept/index.vue` 的 `methods` 下方添加 `created()` 钩子，先用 `console.log` 验证它是否随路由切换自动触发：

```js
  // 自动发送部门数据请求
  created() {
    console.log('------------部门列表请求已发送--------------')
  }
```

接着在 Chrome 开发者工具的 `Console` 面板中清空日志，先停留在`角色管理`（`localhost:9528/#/system/role`），再点击左侧菜单的`部门管理`（`localhost:9528/#/system/dept`）。路由一旦匹配到 `dept/index.vue`，组件实例随即创建，控制台立刻打印出：

```text
------------部门列表请求已发送--------------
```

这证明组件创建时 `created()` 确实会自动执行（而在切到其他路由时该组件即被销毁，下次再切回部门管理时又会重新创建并触发 `created()`）。

---

#### 三、封装 `src/api/dept/index.js` 与 ES6 默认导出 vs 分别导出详解（15:30 - 26:40）

##### 3.1 `src/utils/request.js` 全局 Axios 实例与默认导出

为了便于后期统一维护接口地址、超时时间与拦截器，我们不直接在组件里硬编码 `axios.get(...)`，而是先利用模板内置的全局请求封装文件 `src/utils/request.js`。查看其核心结构：

```js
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

// request interceptor 请求拦截器
service.interceptors.request.use(
  // ...
)

// response interceptor 响应拦截器
service.interceptors.response.use(
  // ...
  onRejected: error => {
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

可以看到两处关键配置：
1. `baseURL: "http://localhost:8000"`：后续发起请求时无需重复写协议和域名端口，只需传入相对资源路径（如 `'dept/?action=list'`），Axios 会自动将其拼接为 `http://localhost:8000/dept/?action=list`；
2. 文件末尾使用了 `export default service` 将封装好的 Axios 实例作为该模块的**默认导出**。

##### 3.2 新建 `src/api/dept/index.js` 并封装部门请求函数

按照模块划分，我们在 `src/api/` 下新建目录 `dept`，并在其中创建 `index.js`（即 `src/api/dept/index.js`），专门统一维护部门模块的所有后端 API：

```js
import instance from '@/utils/request'

//部门列表查询 Promise
export const deptList = ()=>instance.get('dept/?action=list')
export const deptOne = (id)=>instance.get('dept/?action=list', {params:{id:id}})
```

编写这段代码时，有四个核心细节需要重点掌握：
1. **为什么 `request.js` 导出的是 `service`，这里却可以写 `import instance from '@/utils/request'`**：因为 `request.js` 采用的是 `export default service`（默认导出），导入方可以自由指定任意本地变量名（例如 `request`、`instance` 甚至 `abc`），且路径末尾的 `.js` 后缀可以省略；
2. **为什么这里直接返回 `instance.get(...)` 而不写 `.then()`**：`instance.get(...)` 的返回值是一个 **`Promise` 对象**，它本身自带 `.then()` 和 `.catch()` 方法。在 API 层只负责定义请求并返回 `Promise`，把具体的数据解析与页面赋值逻辑交给调用方组件去 `.then()` 处理，这样接口复用性与解耦性最好；
3. **带参 `GET` 请求的 `params` 写法**：如 `deptOne` 所示，当 `GET` 请求需要携带查询参数（如 `id`）时，可通过第二个参数配置对象 `{params:{id:id}}` 传入。（注：此处录屏演示 `deptOne` 传参结构时临时沿用了 `'dept/?action=list'` 字符串，实际与后端 `DeptView.get` 的 `if action == 'one'` 分支对接时应改为 `'dept/?action=one'`。）
4. **`index.js` 目录简写规则**：当目录下文件命名为 `index.js` 时，外部导入只需写到目录层级 `@/api/dept`，打包工具会自动查找该目录下的 `index.js`；若命名为其他文件名（如 `dept.js`），则必须写全文件路径。

##### 3.3 ES6 默认导出 `export default` vs 分别导出 `export const` 对比

随着 `src/api/dept/index.js` 中接口越来越多（列表查询、单条查询、新增、修改、删除），一个文件内需要暴露多个方法，此时必须从**默认导出**切换为**分别导出**。两者的语法与差异如下表所示：

| 对比维度 | 默认导出（`export default`） | 分别导出 / 按需导出（`export const`） |
| :--- | :--- | :--- |
| **导出写法** | `export default service` | `export const deptList = () => ...`<br>`export const deptOne = (id) => ...` |
| **单文件数量限制** | **只能有 1 个**（若出现多个 `export default` 会直接报错） | **可以有多个**（一个模块导出多个 API 函数） |
| **导入写法** | `import instance from '@/utils/request'`（**不加 `{}`**） | `import {deptList} from '@/api/dept'`（**必须加 `{}`**） |
| **导入命名自由度** | 可随意自定义接收变量名（如 `instance`） | 必须与导出名称严格一致（改名需用 `as`） |
| **常见踩坑** | 误给默认导出加 `{}` 会导致解构失败拿到 `undefined` | 忘记加 `{}`（如 `import deptList from '@/api/dept'`），模块无默认导出会报错或取不到函数 |

正如我们在演示中所验证的：如果在 `dept/index.vue` 中写成 `import deptList from '@/api/dept'`，由于 `api/dept/index.js` 采用的是分别导出（没有 `export default`），必须加上花括号写成 `import {deptList} from '@/api/dept'` 才能正确引入 `deptList` 函数。

##### 3.4 在 `src/views/dept/index.vue` 的 `created()` 中发起真实请求

完成 API 封装与导入后，我们在 `src/views/dept/index.vue` 的 `created()` 生命周期钩子中调用 `deptList()`，通过 `.then(res => ...)` 接收返回的 `Promise` 结果：

```js
import {deptList} from '@/api/dept'

export default {
  name: 'index',
  data() {
    // ...
  },
  methods: {
    // ...
  },
  // 自动发送部门数据请求 生命周期函数 8  this.tableData = []
  created() {
    deptList().then(res => {
      console.log(JSON.stringify(res))
    })
  }
}
```

后续只要后端成功返回数据，我们就可以从 `res` 中提取出部门列表并赋值给 `this.tableData`，从而自动驱动 `<el-table>` 渲染出表格行。

---

#### 四、联调排错：从 `Connection Refused` 到浏览器同源策略与 `django-cors-headers` 安装（26:41 - 44:14）

##### 4.1 阶段一报错：`ERR_CONNECTION_REFUSED`（后端服务尚未启动）

重新运行前端开发服务（`npm run dev` 启动在 `http://localhost:9528/`）并切换到`部门管理`页面时，浏览器顶部弹出红色 `Network Error` 提示，同时在 Chrome `Network` 与 `Console` 面板中观测到如下报错：

- **Network 面板**：请求 `dept/?action=list` 状态为 `(failed) net::ERR_CONNECTION_REFUSED`，耗时 `53 ms`，发起方为 `index.js:4`；
- **Console 面板**：
  ```text
  errError: Network Error                                                    request.js:59
  GET http://localhost:8000/dept/?action=list net::ERR_CONNECTION_REFUSED    index.js:4
  Uncaught (in promise) Error: Network Error                                 createError.js:16
  ```

其中 `errError: Network Error` 正是 `src/utils/request.js` 第 59 行响应拦截器 `onRejected` 中 `console.log('err' + error)` 打印的调试信息，页面上方的红色提示框则由第 60–64 行的 `Message(...)` 触发。出现 `ERR_CONNECTION_REFUSED`（连接被拒绝）的原因非常直接：前端向 `http://localhost:8000` 发起请求，但 `8000` 端口上的 Django 后端服务此时尚未启动。

于是我们切换到 PyCharm 后端工程（`django_vue_back2617`），在已激活的 Conda 虚拟环境 `(django_vue_back)` 中执行启动命令：

```powershell
(django_vue_back) E:\PycharmProjects\python2617\django_vue_back2617>python manage.py runserver
```

终端显示 Django 5.2.20 已在 `http://127.0.0.1:8000/`（与 `localhost:8000` 等价）启动成功：

```text
System check identified no issues (0 silenced).
December 11, 2026 - 14:00:02
Django version 5.2.20, using settings 'django_vue_back2617.settings'
Starting development server at http://127.0.0.1:8000/
```

核对 `dept/views.py` 中的 `DeptView` 类，后端已经具备处理 `GET /dept/?action=list` 的完整路由与逻辑：

```python
class DeptView(View):
    """当前视图一旦被匹配，会根据请求方式，自动调用对应的方法"""
    # 获取一个部门信息   部门列表  dept/?action=one     dept/?action=list
    def get(self, request):
        action = request.GET.get('action')
        if action == 'one':
            return self.dept_one(request)
        elif action == 'list':
            return self.dept_list(request)
```

##### 4.2 阶段二报错：`has been blocked by CORS policy` 与后端返回 200 的反差

后端启动后，我们再次在前端从`角色管理`切换回`部门管理`。这一次不再是 `ERR_CONNECTION_REFUSED`，但页面依然弹出 `Network Error`，`Network` 面板状态显示 `CORS error`，`Console` 面板输出完整错误：

```text
Access to XMLHttpRequest at 'http://localhost:8000/dept/?action=list' from origin 'http://localhost:9528' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.
errError: Network Error                                                    request.js:59
GET http://localhost:8000/dept/?action=list net::ERR_FAILED 200 (OK)       index.js:4
Uncaught (in promise) Error: Network Error                                 createError.js:16
```

值得注意的是，查看此时 PyCharm 后端终端的运行日志，请求其实**已经到达了 Django 并且成功响应了 HTTP 200**：

```text
[11/Dec/2026 14:10:24] "GET /dept/?action=list HTTP/1.1" 200 296
```

这揭示了一个非常关键的现象：**不是后端没响应，而是浏览器拦截了响应结果**！原因在于前端页面运行在 Webpack/Vue CLI 启动的本地 Web 容器 `http://localhost:9528` 上，而后端接口运行在 `http://localhost:8000` 上。由于响应头中缺少 `Access-Control-Allow-Origin`，浏览器出于安全策略将该跨域响应拦截了。

##### 4.3 浏览器同源策略三要素与 `OPTIONS` 预检请求原理

为了彻底厘清这一机制，我们在 `src/views/dept/index.vue` 中记录了同源策略与解决思路的核心笔记：

```js
/*
 * 发送请求时 浏览器抛出错误信息 has been blocked by CORS policy:
 * No 'Access-Control-Allow-Origin' header is present on the requested resource.
 * 请求跨域   违背了浏览器的安全策略
 * 同源策略   http://ip:port     http://192.168.1.23:9090
 * 1.请求协议  https://192.168.1.23:9090
 * 2.IP地址   http://192.168.1.24:9090
 * 3.端口号   http://192.168.1.23:8000
 * 以上三点只要有其中之一不同  测违背浏览器的同源策略
 * 前端  设置代理服务器
 * 后端  设置允许跨域请求  options请求 预检请求  200 get  post
 */
```
*(注：上述原注释中第 173 行“测违背”为输入法笔误，实际含义为“**则违背**浏览器的同源策略”。)*

1. **同源策略判定三要素**：浏览器通过对比发起页面与目标接口 URL 的**请求协议**（如 `http` vs `https`）、**IP 地址/域名**（如 `192.168.1.23` vs `192.168.1.24`）和**端口号**（如 `9528` vs `8000`）来判断是否同源。**三者只要有任意一项不同，即构成跨域请求**，默认会被浏览器的同源策略拦截。本次联调中，协议均为 `http`、主机均为 `localhost`，但端口号 `9528 ≠ 8000`，因此触发跨域。
2. **两条解决路径**：
   - **前端层面**：配置开发代理服务器（Proxy），将浏览器请求先发往同源前端服务器再由服务端转发至后端；
   - **后端层面**：在后端服务端配置 CORS（跨域资源共享）策略，显式在响应头中声明允许跨域访问的源。
3. **`OPTIONS` 预检请求与两次通信流程**：在跨域场景下，浏览器往往不会直接放行正式请求，而是先发送一次 **`OPTIONS` 预检请求**向服务器“探路”，询问该接口是否允许当前源跨域访问；只有预检请求获得 `200` 成功响应并包含允许跨域的响应头后，浏览器才会正式发送 `GET`、`POST` 等业务请求。

在 Django 后端，如果我们在每个视图函数（如部门列表、新增、修改、删除等）里逐一编写允许跨域的响应头逻辑，代码会高度冗余；而 Django 的**中间件（`MIDDLEWARE`）**恰好位于所有请求进入视图之前、响应返回前端之后，是拦截处理 `OPTIONS` 预检并统一追加 CORS 响应头的最佳位置：

```mermaid
sequenceDiagram
    participant Browser as "前端浏览器 (localhost:9528)"
    participant MW as "Django 跨域中间件 (CorsMiddleware)"
    participant View as "业务视图 (DeptView)"

    Browser->>MW: "1. 发送 OPTIONS 预检请求（询问是否允许跨域）"
    alt "未启用跨域中间件 / 无允许响应头"
        MW-->>Browser: "未返回 Access-Control-Allow-Origin，浏览器拦截并报 CORS error"
    else "已启用跨域中间件"
        MW-->>Browser: "2. 中间件直接处理并放行（返回 200 及跨域允许头）"
        Browser->>MW: "3. 正式发起业务请求（GET / POST 等）"
        MW->>View: "4. 放行转发至对应视图方法"
        View-->>MW: "5. 返回 JSON 业务数据"
        MW-->>Browser: "6. 附加跨域响应头并返回前端"
    end
```

##### 4.4 后端安装 `django-cors-headers` 与 `settings.py` 模块注册

Django 生态中已经提供了成熟的第三方跨域中间件包 `django-cors-headers`，无需我们手动编写底层中间件。我们在 PyCharm 后端项目的虚拟环境 `(django_vue_back)` 终端中执行安装命令：

```powershell
(django_vue_back) E:\PycharmProjects\python2617\django_vue_back2617>pip install django-cors-headers
```

终端输出成功安装信息（版本 `4.9.0`）：

```text
Installing collected packages: django-cors-headers
Successfully installed django-cors-headers-4.9.0
```

安装完成后，我们打开 `django_vue_back2617/settings.py`，先记录下配置步骤与包名备忘注释：

```python
# pip install django-cors-headers
# 注册跨域问题处理模块
# "corsheaders"
# 跨域中间件
# 'corsheaders.middleware.CorsMiddleware',
```

随后我们在 `INSTALLED_APPS` 中注册了 `"corsheaders"` 模块（让 Django 识别该第三方应用），并在 `MIDDLEWARE` 列表末尾预留了 `# 注册跨域中间件` 注释位，以便下节继续填入 `'corsheaders.middleware.CorsMiddleware'` 与跨域白名单配置：

```python
INSTALLED_APPS = [
    # "django.contrib.admin",
    # "django.contrib.auth",
    # "django.contrib.contenttypes",
    # "django.contrib.sessions",
    # "django.contrib.messages",
    # "django.contrib.staticfiles",
    "dept",
    # 注册跨域模块
    "corsheaders"
]

# 设置跨域中间件
MIDDLEWARE = [
    # "django.middleware.security.SecurityMiddleware",
    # "django.contrib.sessions.middleware.SessionMiddleware",
    # "django.middleware.common.CommonMiddleware",
    # "django.middleware.csrf.CsrfViewMiddleware",
    # "django.contrib.auth.middleware.AuthenticationMiddleware",
    # "django.contrib.messages.middleware.MessageMiddleware",
    # "django.middleware.clickjacking.XFrameOptionsMiddleware",
    # 注册跨域中间件
]
```

> **衔接提示**：由于本节在编写 `# 注册跨域中间件` 占位注释后结束，接下来只需在 `MIDDLEWARE` 中取消注释/填入 `'corsheaders.middleware.CorsMiddleware'`（通常置于 `CommonMiddleware` 之前）并配置允许跨域的源参数（如开发期允许全部源或指定 `http://localhost:9528`），重启后端即可彻底解决 `CORS error` 并拿到部门列表 JSON 数据。

---

#### 五、本节常见避坑速查与复习自测

##### 5.1 本节常见避坑速查表

| 高频问题现象 | 根因定位 | 正确排查与解决方式 |
| :--- | :--- | :--- |
| 表格表头显示正常，但接口有数据时单元格内容为空 | `<el-table-column>` 的 `prop` 与后端返回字段名不一致（例如写了 `manage` 而非 `leader`） | 核对后端模型与序列化字段名，将 `prop` 改为 `dept_name`、`leader`、`address` |
| 将异步请求写在 `beforeCreate()` 中，给 `this.tableData` 赋值失效或报错 | `beforeCreate` 阶段 `data()` 数据代理尚未初始化完成 | 将首屏数据请求迁移至 `created()`（或 `mounted()`）中 |
| 导入 `deptList` 时控制台报错或得到 `undefined` | `src/api/dept/index.js` 使用 `export const` 分别导出，却用了无 `{}` 的默认导入写法 | 改用解构导入 `import {deptList} from '@/api/dept'` |
| 控制台报 `net::ERR_CONNECTION_REFUSED` 且伴随 `Network Error` | `request.js` 配置了 `baseURL: "http://localhost:8000"`，但 Django 后端服务未启动 | 在后端虚拟环境中执行 `python manage.py runserver` 启动 `8000` 端口服务 |
| 后端终端日志已返回 `200`，但浏览器却报 `blocked by CORS policy` / `CORS error` | 前端 `9528` 与后端 `8000` 端口不同触发跨域，响应头缺少 `Access-Control-Allow-Origin` | 后端安装 `django-cors-headers`，在 `INSTALLED_APPS` 注册 `"corsheaders"` 并配置 `CorsMiddleware` |
| 后期开启登录鉴权后，普通用户仍能看到“系统管理”菜单 | 开发期将 `/system` 路由放入了 `constantRoutes` 忘记删除 | 启用 `src/permission.js` 守卫时，务必把 `/system` 从 `constantRoutes` 移除，保留在 `asyncRoutes` 中 |

##### 5.2 复习自测题（含参考要点）

##### 1. 为什么在开发阶段要把 `/system` 路由放入 `constantRoutes`，而在上线或开启用户认证后必须移出？
- **参考要点**：目前 `src/permission.js` 中的全局路由守卫 `router.beforeEach` 被注释关闭，无法通过登录态动态挂载 `asyncRoutes`。将 `/system` 放入静态路由 `constantRoutes` 可保证左侧边栏在无登录态时直接渲染出管理菜单便于调试；开启登录认证后若不移出，所有用户（包括无权限角色）都会无条件看到系统管理菜单，造成越权访问隐患。

##### 2. Vue 2 有 8 个生命周期函数，为什么最终选择 `created()` 而不是 `beforeCreate()` 或 `updated()` 来自动加载部门列表？
- **参考要点**：后 4 个钩子（`beforeUpdate`、`updated`、`beforeDestroy`、`destroyed`）均属条件触发，不会在组件初次进入时自动加载首屏数据（且在 `updated` 中请求并更新数据易导致死循环）；前 4 个虽自动执行，但 `beforeCreate()` 时 `data` 数据代理尚未初始化，无法访问 `this.tableData`。`created()` 是最早可安全读写 `data` 与调用 `methods` 的生命周期钩子。

##### 3. `src/api/dept/index.js` 中 `import instance from '@/utils/request'` 没加花括号，而在 `src/views/dept/index.vue` 中 `import {deptList} from '@/api/dept'` 必须加花括号且可省略 `index.js`，原因分别是什么？
- **参考要点**：
  1. `src/utils/request.js` 使用 `export default service`（默认导出），一个文件只能有一个默认导出，导入时不加 `{}` 且可自定义接收变量名（如 `instance`）；
  2. `src/api/dept/index.js` 使用 `export const deptList = ...`（分别导出），可导出多个命名成员，导入时必须使用 `{}` 按精确名称解构；
  3. 目录下的文件命名为 `index.js` 时，导入路径写到父目录 `@/api/dept` 即可自动索引到 `index.js`。

##### 4. 为什么启动 Django 后端后，后端终端打印了 `"GET /dept/?action=list HTTP/1.1" 200 296`，浏览器前端依然弹出 `Network Error`？
- **参考要点**：前端页面运行在 `http://localhost:9528`，后端运行在 `http://localhost:8000`，二者协议与主机相同但**端口号不同**，违反了浏览器的同源策略。请求虽已到达后端并处理返回 `200`，但因响应头缺少 `Access-Control-Allow-Origin`，浏览器安全机制主动拦截了该响应并抛出 CORS 错误（进而触发 Axios 拦截器弹出 `Network Error`）。

##### 5. 在 Django 中为什么选择使用第三方中间件 `django-cors-headers` 而不是在每个视图方法中单独处理跨域？
- **参考要点**：
  1. 中间件位于所有 HTTP 请求进入视图之前、响应返回之前，能够统一截获浏览器在跨域时先行发送的 `OPTIONS` 预检请求并返回放行头；
  2. 整个后端包含部门、用户、角色等大量业务接口，若在每个视图方法内手动编写跨域响应头会造成严重的代码重复；通过 `settings.py` 注册 `"corsheaders"` 应用及 `CorsMiddleware` 中间件即可全局统一生效。
