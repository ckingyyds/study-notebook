### 第1节：Vue 后台开源模板核心架构解析与 Axios 演示组件准备

> **学习信息**：2026年12月10日 · 第1节｜对应录屏：`20261210_085326.mp4`（时长 `22分15秒`）  
> **使用说明**：本节笔记基于实际开发录屏逐行核对整理，可直接嵌入个人主笔记。我们先从开源后台管理模板的工程骨架、全局入口、路由守卫与动/静态路由权限划分、统一 Axios 请求封装入手建立全局架构认知，随后切回基础脚手架准备 `AxiosView.vue` 演示组件，为后续系统掌握异步请求打好基础。

| 时间段             | 核心模块                                         | 关键文件 / 命令                                            | 核心收获                                                 |
| :-------------- | :------------------------------------------- | :--------------------------------------------------- | :--------------------------------------------------- |
| `00:00 - 03:25` | 一、开源后台模板整体目录与入口文件解析                          | `package.json`、`public/`、`src/App.vue`、`src/main.js` | 摸清 `vue_admin_2617` 工程结构，明确已完成全局集成的组件库与配置入口          |
| `03:26 - 13:16` | 二、路由守卫 `permission.js` 与静/动态路由权限拆分设计         | `src/permission.js`、`src/router/index.js`            | 理解开发初期注释路由守卫的原因，掌握按角色过滤挂载动态菜单的核心机制                   |
| `13:17 - 17:12` | 三、视图目录 `views` 与全局请求工具 `utils/request.js` 初探 | `src/views/`、`src/utils/request.js`                  | 了解业务占位视图结构、Axios 实例请求/响应拦截器及 `20000` / `500xx` 状态码规范 |
| `17:13 - 22:15` | 四、切换基础脚手架项目，准备 Axios 异步请求演示组件                | `vue_2617`、`npm run serve`、`AxiosView.vue`           | 搭建 `GET` / `POST` 按钮与方法骨架，打通导航与 `/axios` 路由映射        |

---

#### 一、开源后台模板整体目录与入口文件解析（00:00 - 03:25）

##### 1.1 模板工程目录树与核心文件定位

拿到基于开源后台框架改造的模板工程 `vue_admin_2617`（位于 `E:\webstorm\vue_admin_2617`）后，我们先从整体上梳理它的目录结构。该工程依然遵循 Vue CLI 脚手架的经典分层方式，同时针对中后台管理系统补充了权限、布局与状态管理等专项目录：

```text
vue_admin_2617/
├── node_modules/              # 项目依赖包目录
├── public/                    # 静态公共资源目录（不参与打包编译）
│   ├── favicon.ico            # 浏览器标签页图标
│   └── index.html             # 单页面应用（SPA）唯一 HTML 入口模板
├── src/                       # 核心业务源码目录（日常开发主要关注此目录）
│   ├── api/                   # 后端接口请求函数封装目录
│   ├── assets/                # 静态资源目录（图片、字体等）
│   ├── components/            # 全局或跨页面复用的公共组件
│   ├── icons/                 # SVG 图标与 iconfont 矢量图标资源
│   ├── layout/                # 后台管理界面整体布局组件（侧边栏、导航栏、主体容器）
│   ├── router/                # 路由管理目录（index.js）
│   ├── store/                 # Vuex 全局状态管理目录
│   ├── styles/                # 全局 SCSS 样式目录
│   ├── utils/                 # 通用工具模块（auth.js、get-page-title.js、index.js、request.js、validate.js）
│   ├── views/                 # 业务页面视图组件目录
│   ├── App.vue                # 根组件,通过动态路由匹配组件渲染页面
│   ├── main.js                # 应用主入口文件脚本
│   ├── permission.js          # 全局路由守卫与动态权限控制文件
│   └── settings.js            # 系统全局标题、布局开关等设置
├── .editorconfig              # 编辑器代码风格统一配置
├── .env.development           # 开发环境配置变量
├── .env.production            # 生产环境配置变量
├── .env.staging               # 预发布/测试环境配置变量
├── .eslintignore              # ESLint 校验忽略清单
├── .eslintrc.js               # ESLint 语法检查规则配置
├── .travis.yml                # 持续集成配置
├── babel.config.js            # Babel 转译配置
├── jest.config.js             # Jest 单元测试配置
├── jsconfig.json              # JS 路径别名与编辑器智能提示配置
├── package.json               # 项目元信息、脚本命令与依赖清单（重点关注）
├── package-lock.json          # 精确锁定依赖版本号的文件
├── postcss.config.js          # CSS 后处理器配置
└── vue.config.js              # Vue CLI 扩展构建与代理配置文件
```

> [!TIP]
> **配置文件取舍原则**：根目录下的 `.eslintrc.js`、`.eslintignore`、`.env.*`、`.editorconfig`、`babel.config.js`、`jest.config.js`、`postcss.config.js` 等多属于环境变量与工程化辅助配置，前期开发无需手动改动；我们重点关注 `package.json` 以及 `src/` 目录即可。

##### 1.2 `package.json` 核心脚本与依赖版本清单

打开 `package.json`，可以看到当前模板已经预先集成好了 Vue 2、Vue Router、Vuex、Element UI 以及 Axios 等核心库（原文件第 4–27 行如下）：

```json
  "description": "A vue admin template with Element UI & axios & iconfont & permission control & lint",
  "author": "Pan <panfree23@gmail.com>",
  "scripts": {
    "dev": "vue-cli-service serve",
    "build:prod": "vue-cli-service build",
    "build:stage": "vue-cli-service build --mode staging",
    "preview": "node build/index.js --preview",
    "svgo": "svgo -f src/icons/svg --config=src/icons/svgo.yml",
    "lint": "eslint --ext .js,.vue src",
    "test:unit": "jest --clearCache && vue-cli-service test:unit",
    "test:ci": "npm run lint && npm run test:unit"
  },
  "dependencies": {
    "axios": "0.18.1",
    "core-js": "3.6.5",
    "element-ui": "2.13.2",
    "js-cookie": "2.2.0",
    "normalize.css": "7.0.0",
    "nprogress": "0.2.0",
    "path-to-regexp": "2.4.0",
    "vue": "2.6.10",
    "vue-router": "3.0.6",
    "vuex": "3.1.0"
  }
```

> [!NOTE]
> **启动脚本命令差异提示**：在基础 Vue CLI 脚手架中启动开发服务器通常使用 `npm run serve`，而在当前模板 `vue_admin_2617` 的 `scripts` 中，开发启动脚本被定义为 `"dev": "vue-cli-service serve"`，因此运行该模板时应使用 `npm run dev`（具体以对应工程 `package.json` 中的 `scripts` 键名为准）。

##### 1.3 静态入口 `public` 与根组件 `src/App.vue`

1. **`public/` 目录**：包含 `favicon.ico`（网站标签页图标）与 `index.html`（单页应用唯一的 HTML 出口页面）。
2. **根组件 `src/App.vue`**：由于后台页面完全采用动态路由切换视图，根组件内部非常简洁，仅保留挂载点容器与路由视图出口 `<router-view />`，后续所有被路由匹配到的组件都会渲染在这个位置：

```vue
<template>
  <div id="app">
    <router-view />
  </div>
</template>

<script>
export default {
  name: 'App'
}
</script>
```

##### 1.4 主入口 `src/main.js` 全局生态集成解析

在空白脚手架中，如果我们要使用 Element UI，通常需要自己去官网查阅文档、手动安装并在 `main.js` 中导入组件库及其 CSS 样式。而在 `vue_admin_2617` 的 `src/main.js` 中，这些基础设施已经全部预先装配完毕（第 1–43 行完整源码）：

```javascript
import Vue from 'vue'

import 'normalize.css/normalize.css' // A modern alternative to CSS resets

import ElementUI from 'element-ui'
import 'element-ui/lib/theme-chalk/index.css'
import locale from 'element-ui/lib/locale/lang/en' // lang i18n

import '@/styles/index.scss' // global css

import App from './App'
import store from './store'
import router from './router'

import '@/icons' // icon
import '@/permission' // permission control

/**
 * If you don't want to use mock-server
 * you want to use MockJs for mock api
 * you can execute: mockXHR()
 *
 * Currently MockJs will be used in the production environment,
 * please remove it before going online ! ! !
 */
// if (process.env.NODE_ENV === 'production') {
//   const { mockXHR } = require('../mock')
//   mockXHR()
// }

// set ElementUI lang to EN
// Vue.use(ElementUI, { locale })
// 如果想要中文版 element-ui，按如下方式声明
Vue.use(ElementUI)

Vue.config.productionTip = false

new Vue({
  el: '#app',
  router,
  store,
  render: h => h(App)
})
```

核心集成要点如下：
- **样式与 UI 库**：已引入 `normalize.css` 重置浏览器默认样式、全局样式 `@/styles/index.scss`，并默认以中文方式注册了 `ElementUI`（`Vue.use(ElementUI)`）及其 `theme-chalk/index.css`。
- **全局核心对象**：引入并向根实例注入了路由对象 `router` 和 Vuex 状态仓库 `store`，同时加载了矢量图标模块 `@/icons` 与全局权限控制脚本 `@/permission`。
- **开发方式转变**：基础环境、UI 组件库和路由全局管理都已就绪，我们后续可以直接站在框架肩膀上专注于具体业务模块开发。

---


>[!笔记]
>这样就可以记笔记了吗
>
>







#### 二、路由守卫 `permission.js` 与静/动态路由权限拆分设计（03:26 - 13:16）

##### 2.1 `permission.js` 全局路由守卫与动态挂载链路

在 `src/main.js` 第 16 行通过 `import '@/permission'` 引入的 `src/permission.js`，是整个后台系统实现**登录鉴权与动态权限菜单渲染**的核心调度脚本。

###### 为什么开发初期要先注释掉 `router.beforeEach`？
在刚刚拿到模板、还未编写登录页面和后端 Token 鉴权接口的阶段，`src/permission.js` 中的 `router.beforeEach` 路由守卫逻辑是**全部注释掉**的。原因很简单：路由守卫会在每次路由跳转前拦截并校验登录态（`getToken()`），一旦打开注释且当前没有合法 Token 和用户信息接口，后续在开发测试普通业务组件时就会不断被拦截重定向，影响业务页面的推进。等后续写到登录与鉴权业务时，我们再放开注释。

###### `src/permission.js` 原版源码核对（第 1–68 行）

```javascript
import router from './router'
import store from './store'
import {
  Message
} from 'element-ui'
// 页面进度条组件
import NProgress from 'nprogress' // progress bar
import 'nprogress/nprogress.css' // progress bar style
// 注：此处引入了从 Cookie 读取 Token 的方法（如 getToken）
import getPageTitle from '@/utils/get-page-title'

NProgress.configure({
  showSpinner: false
}) // NProgress 配置

const whiteList = ['/login', '/404'] // 不重定向的白名单

// router.beforeEach(async (to, from, next) => {
//   // start progress bar
//   NProgress.start()
//
//   // 设置页面标题
//   document.title = getPageTitle(to.meta.title)
//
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
//       const hasRoles = store.getters.roles && store.getters.roles.length > 0 //这里指的是src/store/getters
//       // console.log(hasRoles)
//       //判断是否已经有roles了
//       if (hasRoles) {
//         next(); //当有用户权限的时候，说明所有可访问路由已生成 如访问没权限的全面会自动进入404页面
//       } else {
//         try {
//           // get user info
//           // 注意：roles 角色必须是对象数组！例如：['admin'] 或 ,['developer','editor']
//           // 1. 获取roles
//           const {
//             roles
//           } = await store.dispatch('user/getInfo') //第一步
//
//           // 2. 根据角色生成可访问路由图
//           // 获取通过权限验证的路由
//           const accessRoutes = await store.dispatch('permission/generateRoutes', roles) //第二步
//           // 3. 更新加载路由
//           router.options.routes = store.getters.permission_routes //第三步
//           // 动态添加可访问路由
//           router.addRoutes(accessRoutes)
//           // console.log(store)
//           // console.log(accessRoutes);
//
//           // hack方法 确保addRoutes已完成，以确保地址是完整的
//           // 设置replace: true，这样导航就不会留下历史记录
//           next({
//             ...to,
//             replace: true
//           })
//         ...（后续异常捕获及无 Token 处理分支延续至第 92 行，待联调鉴权时启用）
```

###### 解开注释后的核心三步动态路由挂载链路
当用户成功登录并携带 Token 访问业务页面、且 Vuex 中尚未拉取过 `roles`（`hasRoles` 为假）时，`router.beforeEach` 会按顺序执行以下三步核心动作：

1. **第一步（获取角色信息）**：执行 `const { roles } = await store.dispatch('user/getInfo')`，向后端发起异步请求获取当前登录用户的身份信息，解构出权限角色数组 `roles`（注意注释要求：`roles` 必须是数组形式，例如 `['admin']` 或 `['developer', 'editor']`）。
2. **第二步（生成动态路由）**：执行 `const accessRoutes = await store.dispatch('permission/generateRoutes', roles)`，把拿到的 `roles` 传入 Vuex 的权限模块，根据路由配置中的角色限制过滤并生成当前角色专属的可访问路由表 `accessRoutes`。
3. **第三步（更新并挂载路由）**：先同步 `router.options.routes = store.getters.permission_routes` 用于侧边栏菜单渲染，再调用 `router.addRoutes(accessRoutes)` 将动态生成的路由正式注册到 Vue Router 实例中；最后通过 `next({ ...to, replace: true })` 确保动态路由挂载完成后重新进入目标地址且不留下冗余历史记录。

```mermaid
flowchart TD
    A["路由跳转触发 router.beforeEach"] --> B["NProgress.start() 并设置页面标题"]
    B --> C{"判断是否存在 Token: getToken()"}
    C -- "有 Token 且前往 /login" --> D["next 重定向至首页 '/' 并关闭进度条"]
    C -- "有 Token 且前往业务页" --> E{"Vuex 中是否已有 roles"}
    E -- "hasRoles 为 true" --> F["next() 直接放行"]
    E -- "hasRoles 为 false" --> G["第一步: dispatch('user/getInfo') 获取 roles 数组"]
    G --> H["第二步: dispatch('permission/generateRoutes', roles) 计算 accessRoutes"]
    H --> I["第三步: 更新 router.options.routes 并执行 router.addRoutes(accessRoutes)"]
    I --> J["next({ ...to, replace: true }) 确保挂载完成后进入目标路由"]
```

##### 2.2 `src/router/index.js` 静态路由与动态路由拆分源码

此前我们在学习基础 Vue Router 时，只需要维护一个平铺的 `routes` 数组并传入 `new Router` 即可；但在真实的企业后台项目中，不同身份的用户登录后看到的菜单和可访问页面是不同的（例如管理员能看到系统管理，普通教师或学生只能看到资源中心等模块）。因此，开源模板将路由配置明确拆分为 **`constantRoutes`（静态路由）** 与 **`asyncRoutes`（动态路由）** 两大部分。

###### 1. 动态路由 `asyncRoutes`（需按用户角色动态挂载，第 27–148 行）

每个受控路由项都会在 `meta` 元数据对象中配置 `roles: [...]` 字段。在 `asyncRoutes` 中，只要当前登录用户的角色不在该路由的 `roles` 列表中，Vuex 过滤时就不会生成这条路由——既不会在侧边栏渲染对应菜单项，用户也无法通过地址栏直接跳转到对应组件。

以下是 `src/router/index.js` 中 `asyncRoutes` 的核对源码：

```javascript
import Vue from 'vue'
import Router from 'vue-router'

Vue.use(Router)

/* Layout */
import Layout from '@/layout'

/**
 * Note: sub-menu only appear when route children.length >= 1
 * Detail see: https://panjiachen.github.io/vue-element-admin-site/guide/essentials/router-and-nav.html
 *
 * hidden: true                   if set true, item will not show in the sidebar(default is false)
 * alwaysShow: true               if set true, will always show the root menu
 *                                if not set alwaysShow, when item has more than one children route,
 *                                it will becomes nested mode, otherwise not show the root menu
 * redirect: noRedirect           if set noRedirect will no redirect in the breadcrumb
 * name:'router-name'             the name is used by <keep-alive> (must set!!!)
 * meta : {
    roles: ['admin','editor']    control the page roles (you can set multiple roles)
    title: 'title'               the name show in sidebar and breadcrumb (recommend set)
    icon: 'svg-name'/'el-icon-x' the icon show in the sidebar
    breadcrumb: false            if set false, the item will hidden in breadcrumb(default is true)
    activeMenu: '/example/list'  if set path, the sidebar will highlight the path you set
  }
 */

/**
 * asyncRoutes
 * the routes that need to be dynamically loaded based on user roles
 */
export const asyncRoutes = [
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
      },
      {
        path: 'dept',
        name: 'dept',
        component: () => import('@/views/dept/index'),
        meta: {title: '部门管理', roles: ['admin']}
      }
    ]
  },
  {
    path: '/base',
    component: Layout,
    redirect: '/base/student',
    name: 'base',
    meta: {title: '基础管理', icon: 'el-icon-monitor', roles: ['admin']},

    children: [
      {
        path: 'student',
        name: 'student',
        component: () => import('@/views/student/index'),
        meta: {title: '学生管理', roles: ['admin']}
      },
      {
        path: 'course',
        name: 'course',
        component: () => import('@/views/course/index'),
        // ... 该子路由 meta 与其余字段按同级结构配置
      },
      {
        path: 'clazz',
        name: 'clazz',
        component: () => import('@/views/clazz/index'),
        meta: {title: '班级管理', roles: ['admin']}
      },
      {
        path: 'attendance',
        name: 'attendance',
        component: () => import('@/views/attendance/index'),
        meta: {title: '考勤管理', roles: ['admin']}
      }
    ]
  },
  {
    path: '/source',
    component: Layout,
    redirect: '/source/upload',
    alwaysShow: true,
    name: 'source',
    meta: {title: '资源中心', icon: 'el-icon-document', roles: ['admin', 'teacher', 'student']},
    children: [
      {
        path: 'upload',
        name: 'upload',
        component: () => import('@/views/template/upload'),
        meta: {title: '文件上传', roles: ['admin', 'teacher']}
      },
      {
        path: 'download',
        // ... 文件下载子路由配置（第 110-116 行）
      }
    ]
  },
  // { name: 'online'... }, // 在线学习模块（admin、teacher、student 可访问）
  {
    path: '/ai',
    component: Layout,
    redirect: '/ai/deepseek',
    alwaysShow: true,
    name: 'ai',
    meta: {title: 'Ai问答', icon: 'el-icon-chat-dot-round', roles: ['admin', 'teacher', 'student']},
    children: [
      {
        path: 'deepseek',
        name: 'deepseek',
        component: () => import('@/views/ai/index.vue'),
        meta: {title: 'DeepSeek', roles: ['admin', 'teacher', 'student']}
      }
    ]
  }
]
```

从配置中可以看到清晰的粒度控制：
- **模块级控制**：例如 `/system`（系统管理）和 `/base`（基础管理）设置 `roles: ['admin']`，仅管理员角色可见；而 `/source`（资源中心）和 `/ai`（Ai问答）配置了 `roles: ['admin', 'teacher', 'student']`，三类身份均可访问。
- **子菜单级精细控制**：在 `/source` 下，父级允许学生进入资源中心，但子菜单 `upload`（文件上传）仅设置 `roles: ['admin', 'teacher']`，从而把上传权限进一步限定给管理员和教师。

###### 2. 静态路由 `constantRoutes` 与路由器初始化（第 150–229 行）

静态路由配置在 `constantRoutes` 中，注释明确指出：`a base page that does not have permission requirements / all roles can be accessed`（无权限要求、所有角色均可直接访问的基础页面），包括登录页 `/login`、异常页 `/404` 以及首页 `/`（Dashboard）：

```javascript
/**
 * constantRoutes
 * a base page that does not have permission requirements
 * all roles can be accessed
 */
export const constantRoutes = [
  {
    path: '/login',
    component: () => import('@/views/login/index'),
    hidden: true
  },
  {
    path: '/404',
    component: () => import('@/views/404'),
    hidden: true
  },
  {
    path: '/',
    component: Layout,
    redirect: '/dashboard',
    children: [
      {
        path: 'dashboard',
        name: 'Dashboard',
        component: () => import('@/views/dashboard/index'),
        meta: {
          title: '首页',
          icon: 'el-icon-house',
          /* 固定不能关闭 */
          affix: true
        }
      }
    ]
  }
  // 注：开发初期若尚未开启 permission.js 动态注入，需临时调试的模块可暂留此处，正式联调权限时统一由 asyncRoutes 接管
]

const createRouter = () => new Router({
  // mode: 'history', // require service support
  scrollBehavior: () => ({y: 0}),
  routes: constantRoutes
})

const router = createRouter()

// Detail see: https://github.com/vuejs/vue-router/issues/1234#issuecomment-357941465
export function resetRouter() {
  // 重置路由器实例，防止切换账号后残留上一用户的动态路由
}

export default router
```

> [!IMPORTANT]
> 留意 `createRouter` 中的 `routes: constantRoutes`：应用初始创建路由器时**只加载静态路由**，动态路由 `asyncRoutes` 并不会在初始化时直接挂载，而是留到登录后由 `permission.js` 通过 `router.addRoutes(accessRoutes)` 按角色动态追加。

##### 2.3 `constantRoutes` 与 `asyncRoutes` 核心设计对比

| 对比维度 | `constantRoutes`（静态路由） | `asyncRoutes`（动态路由） |
| :--- | :--- | :--- |
| **定位说明** | 无权限限制、所有用户/角色均能访问的基础路由 | 需要根据登录用户的角色动态过滤并加载的业务路由 |
| **典型路由示例** | `/login`（登录页）、`/404`（404 页面）、`/`（`Dashboard` 首页） | `/system`（系统管理）、`/base`（基础管理）、`/source`（资源中心）、`/online`、`/ai` |
| **权限标识要求** | 无需配置 `meta.roles` | 通过 `meta: { roles: [...] }` 声明允许访问的角色数组 |
| **挂载时机** | 执行 `createRouter()` 初始化路由器时直接默认挂载 | 登录后在 `permission.js` 守卫中先由 `permission/generateRoutes` 过滤，再调用 `router.addRoutes` 追加 |

---

#### 三、视图目录 `views` 与全局请求工具 `utils/request.js` 初探（13:17 - 17:12）

##### 3.1 `src/views/` 业务占位目录与模板组件结构

展开模板工程的 `src/views/` 目录，可以看到里面已经预先搭建好了各个业务模块对应的子目录与基础文件：

- `ai/`、`attendance/`、`clazz/`、`course/`、`dashboard/`、`dept/`、`login/`、`online/`、`role/`、`student/`、`template/`、`user/`，以及根目录下的 `404.vue`。

打开其中的 `src/views/user/index.vue` 可以确认，这些目录当前只是用于匹配路由结构的**占位骨架文件**，内部还没有编写具体业务逻辑，后续需要我们按模块逐一填充实现：

```vue
<template>
  <h1>hello user</h1>
</template>

<script>
export default {
  data() {
    return {}
  }
}
</script>

<style scoped lang="scss">

</style>
```

##### 3.2 `src/utils/request.js` 实例创建与拦截器源码解析

在 `src/utils/` 目录下包含 `auth.js`、`get-page-title.js`、`index.js`、`request.js` 和 `validate.js` 五个工具文件。其中，前后端分离模式下所有发往后端的异步 HTTP 请求，都会统一通过 `src/utils/request.js` 封装的 Axios 实例来发送和预处理,我们主要关注这个文件。

以下是 `src/utils/request.js` 的核心源码（第 1–53 行）：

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

// request interceptor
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

// response interceptor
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
        MessageBox.confirm('You have been logged out, you can cancel to stay on this page, or log in again', 'Confirm log out', {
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
    }
    // 正常响应分支（code === 20000）会返回 res，并在文件末尾通过 export default service 导出实例
```

核心结构拆解如下：
1. **创建 Axios 实例（`axios.create`）**：通过 `baseURL: "http://localhost:8000"` 统一指定后端服务基础地址（后续具体接口只需写相对路径，实际请求路径为 `baseURL + request url`），并设置请求超时时间 `timeout: 5000`（5 秒）。
2. **请求拦截器（`service.interceptors.request.use`）**：在每次请求发出前自动检查 `store.getters.token`，只要存在 Token，就自动通过 `config.headers['X-Token'] = getToken()` 把身份凭证放进请求头携带给后端，省去每个接口重复手动传参。
3. **响应拦截器（`service.interceptors.response.use`）**：对后端返回的数据 `const res = response.data` 做全局统一校验与错误弹窗提示，避免在每个业务组件里重复写异常判断。

##### 3.3 业务状态码与 Token 异常码规范对齐策略

观察响应拦截器可以发现，模板默认并没有沿用 HTTP 常见的 `200` 作为成功状态码，而是定义了一套自定义业务状态码：

| 状态码 | 模板定义含义 | 触发后的全局处理动作 |
| :--- | :--- | :--- |
| **`20000`** | 请求处理成功 | 校验通过（不进入报错分支） |
| **`!== 20000`** | 通用业务错误 | 调用 Element UI `Message` 弹出错误提示（持续 `5000ms`），并返回 `Promise.reject` |
| **`50008`** | `Illegal token`（非法或被篡改的 Token） | 弹出 `MessageBox.confirm` 确认框提示登出，点击 `Re-Login` 后派发 `user/resetToken` 并刷新页面 |
| **`50012`** | `Other clients logged in`（当前账号已在其他客户端登录） | 同上，引导用户重置 Token 并重新登录 |
| **`50014`** | `Token expired`（Token 已过期） | 同上，引导用户重置 Token 并重新登录 |

> [!TIP]
> **前后端状态码规范对齐策略**：由于前端模板中多处逻辑已经固定了 `20000` 与 `50008`/`50012`/`50014` 这套状态码编码约定，在后续对接后端（例如运行在 `http://localhost:8000` 的后端项目）时，我们有两种对齐方案：
> 1. **后端适配前端规范（推荐，改动最集中）**：在后端统一响应封装中，将成功业务码返回为 `20000`，并在 Token 校验拦截处对应返回 `50008` / `50012` / `50014`；
> 2. **前端统一调整**：若后端已定死 `200` 等状态码，则需在 `src/utils/request.js` 等位置统一修改判断条件。

理解了 `request.js` 底层封装原理后，我们接下来就可以参考 Axios 中文文档（`axios-http.cn/docs/example`）的基础语法，先在一个干净的脚手架项目中专门把 Axios 的用法练熟。

---

#### 四、切换基础脚手架项目，准备 Axios 异步请求演示组件（17:13 - 22:15）

##### 4.1 切换至基础脚手架 `vue_2617` 并启动开发服务器

为了不受后台模板复杂权限配置的干扰，我们先通过 `File -> Recent Projects` 切换到之前演练 Element UI 组件语法的基础工程 `python2617`（位于 `E:\webstorm\python2617`），该工程下包含子项目目录 `vue_2617`。

在编辑器底部 Terminal 终端中执行切换目录与启动命令：

```powershell
E:\webstorm\python2617> cd vue_2617
E:\webstorm\python2617\vue_2617> npm run serve
```

命令执行 `vue_2617@0.1.0 serve`（即 `vue-cli-service serve`）启动开发服务器后，打开浏览器访问 `http://localhost:8080/#/`，可以看到顶部已有的组件导航链接（点击 `Dialog 对话框` 可正常跳转至 `http://localhost:8080/#/dialog`）：
- `Layout布局 | 布局容器 | 图标 | 按钮 | 表单 | 表格 | Message消息提示 | Notification 通知 | Dialog 对话框 |`

##### 4.2 新建 `AxiosView.vue` 并配置导航链接与路由映射

1. **创建演示视图组件**：在 `vue_2617/src/views` 目录上右键选择 `New -> Vue Component`，新建文件 `AxiosView.vue`。创建完成时的基础单文件组件结构如下：

```vue
<script>
export default {
  name: "AxiosView"
}
</script>

<template>

</template>

<style scoped>

</style>
```

2. **在根组件 `src/App.vue` 新增导航链接**：在 `<nav>` 标签末尾复制一行 `<router-link>`，修改目标路径为 `/axios`、显示文本为 `Axios`（注意不要遗漏把复制过来的 `to="/dialog"` 同步改为 `to="/axios"`）：

```html
<template>
  <div id="app">
    <nav>
      <!-- 前三项折叠：Layout布局、布局容器、图标 -->
      <router-link to="/button">按钮</router-link> |
      <router-link to="/form">表单</router-link> |
      <router-link to="/table">表格</router-link> |
      <router-link to="/message">Message消息提示</router-link> |
      <router-link to="/notification">Notification 通知</router-link> |
      <router-link to="/dialog">Dialog 对话框</router-link> |
      <router-link to="/axios">Axios</router-link> |
    </nav>
    <router-view/>
  </div>
</template>
```

3. **在 `src/router/index.js` 注册 `/axios` 路由**：向 `routes` 数组追加一条指向 `AxiosView.vue` 的懒加载路由配置（第 44–65 行）：

```javascript
const routes = [
  // ... 前序演示路由省略
  {
    path: '/notification',
    name: 'notification',
    component: () => import('@/views/NotificationView.vue')
  },
  {
    path: '/dialog',
    name: 'dialog',
    component: () => import('@/views/DialogView.vue')
  },
  {
    path: '/axios',
    name: 'axios',
    component: () => import('@/views/AxiosView.vue')
  }
]

const router = new VueRouter({
  routes
})

export default router
```

保存后重新编译刷新浏览器页面，`http://localhost:8080/#/dialog` 顶部导航栏末尾已出现新的 `| Axios |` 入口。

##### 4.3 编写 GET / POST 演示按钮与方法骨架

最后，我们回到 `src/views/AxiosView.vue`，使用 Element UI 的 `<el-button>` 组件放置两个分别用于测试异步 `GET` 请求与 `POST` 请求的朴素主要按钮（`type="primary" plain`），并为它们绑定单击事件 `@click="getMethod"` 与 `@click="postMethod"`，同时在 `<script>` 的 `methods` 中先定义好这两个空方法骨架：

```vue
<script>
export default {
  name: "AxiosView",
  methods: {
    getMethod() {

    },
    postMethod() {

    }
  }
}
</script>

<template>
  <div>
    <el-button type="primary" plain @click="getMethod">GET</el-button>
    <el-button type="primary" plain @click="postMethod">POST</el-button>
  </div>
</template>

<style scoped>

</style>
```

至此，`AxiosView.vue` 的页面按钮、路由跳转与方法触发骨架已经准备就绪，下一步我们就可以在 `vue_2617` 工程中正式集成 `axios` 并实现具体的异步请求调用。

---

#### 五、本节要点避坑速查与复习自测

##### 5.1 高频易错点与避坑速查表

| 序号 | 易错场景 / 问题表现 | 根本原因 | 正确处理方式 |
| :---: | :--- | :--- | :--- |
| 1 | 在 `vue_admin_2617` 中运行 `npm run serve` 启动报错 | 该模板 `package.json` 的 `scripts` 中未定义 `serve`，而是定义了 `"dev": "vue-cli-service serve"` | 开源模板工程运行 `npm run dev`；基础练习项目 `vue_2617` 运行 `npm run serve` |
| 2 | 前期未做登录却打开 `permission.js` 注释，导致页面无法直接访问 | `router.beforeEach` 会调用 `getToken()` 校验登录态，无 Token 时会拦截跳转 | 尚未开发登录与鉴权接口前保持 `router.beforeEach` 注释状态，联调权限时再放开 |
| 3 | 后端返回的 `roles` 设为字符串（如 `'admin'`）导致动态路由生成失败 | 模板及 `permission/generateRoutes` 严格要求 `roles` 为数组 | 后端返回的 `roles` 必须是非空数组格式，如 `['admin']` 或 `['developer', 'editor']` |
| 4 | 后端返回标准 `{ code: 200 }` 后前端反而弹出错误提示 | `src/utils/request.js` 中响应拦截器判断条件为 `if (res.code !== 20000)` | 统一前后端约定：让后端成功返回 `20000`（推荐），或在 `request.js` 中统一修改拦截器判断 |
| 5 | `App.vue` 新增了 `Axios` 导航，但点击仍然停留在旧页面 | 复制 `<router-link>` 时忘记修改 `to="/dialog"` 属性，或 `router/index.js` 未同步修改 `component` 导入路径 | 确保 `App.vue` 写 `to="/axios"`，且 `router/index.js` 导入 `@/views/AxiosView.vue` |

##### 5.2 复习自测题（含参考要点）

1. **我们在 `vue_admin_2617` 的 `src/router/index.js` 中把路由拆分为 `constantRoutes` 和 `asyncRoutes` 的设计意图是什么？`createRouter()` 初始化时传入的是哪一个？**
   > **参考要点**：`constantRoutes` 存放 `/login`、`/404`、`/`（首页）等所有角色都可直接访问的静态基础页面；`asyncRoutes` 存放受角色限制的业务路由（通过 `meta.roles` 标记）。`createRouter()` 初始化时只传入 `constantRoutes`，受权限控制的 `asyncRoutes` 需等到用户登录后再按角色过滤并动态追加，避免无权限用户看到菜单或通过地址直接跳转组件。

2. **解开 `src/permission.js` 中的 `router.beforeEach` 路由守卫注释后，动态生成并挂载权限菜单的核心三步流程是什么？**
   > **参考要点**：当用户已有 Token 但尚未在 Vuex 中获取到 `roles` 时：① 派发 `store.dispatch('user/getInfo')` 异步获取用户 `roles` 数组；② 派发 `store.dispatch('permission/generateRoutes', roles)` 根据角色过滤出可访问路由 `accessRoutes`；③ 同步 `router.options.routes = store.getters.permission_routes` 并执行 `router.addRoutes(accessRoutes)` 完成动态路由挂载，最后通过 `next({ ...to, replace: true })` 继续导航。

3. **`src/utils/request.js` 中的请求拦截器和响应拦截器各自承担了什么职责？`50008`、`50012`、`50014` 分别代表什么含义？**
   > **参考要点**：请求拦截器用于在每次请求发送前自动读取并携带 Token（在请求头设置 `config.headers['X-Token'] = getToken()`）；响应拦截器用于统一校验 `res.code !== 20000` 时的错误弹窗与拒绝处理。其中 `50008` 表示非法/被篡改的 Token、`50012` 表示账号在其他客户端登录、`50014` 表示 Token 已过期，三者都会触发重新登录确认框并重置 Token。

4. **从 `vue_admin_2617` 切换到 `vue_2617` 准备 Axios 演示环境时，新增一个可点击访问的 `AxiosView.vue` 页面需要联动修改哪几个文件？**
   > **参考要点**：共涉及 3 个文件：① 在 `src/views/` 下新建 `AxiosView.vue` 组件（编写按钮与 `getMethod`/`postMethod` 方法骨架）；② 在 `src/App.vue` 的 `<nav>` 中增加 `<router-link to="/axios">Axios</router-link>`；③ 在 `src/router/index.js` 的 `routes` 数组中注册 `path: '/axios'` 映射到 `@/views/AxiosView.vue`。
