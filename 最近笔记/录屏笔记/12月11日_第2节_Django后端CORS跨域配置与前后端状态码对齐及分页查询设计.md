### 第2节：Django 后端 CORS 跨域配置、前后端状态码对齐与分页查询设计

> **本节核心摘要**：面对前端请求后端接口触发浏览器同源策略拦截的问题，我们在 Django 后端接入 `django-cors-headers` 并完善源、方法与自定义请求头（`X-token`）三项跨域核心参数；随后针对跨域打通但界面弹出错误提示的异常，排查前端 `request.js` 响应拦截器，将后端 `ResponseStatus.SUCCESS_CODE` 从 `200` 对齐为 `20000` 打通部门列表首屏渲染；在此基础上设计前后端分页双向数据契约，封装 `deptPage` 接口与可复用的 `tableDataPage()` 方法，完成 `POST /dept/?action=page` 传参联调，并在后端 `DeptView.post()` 中按 `action` 二次分发，初步接入 Django 内置 `Paginator` 分页器。

| 阶段时间 | 核心模块 | 关键改动文件 | 解决的核心问题 |
| :--- | :--- | :--- | :--- |
| `00:00 - 07:20` | Django `django-cors-headers` 跨域三项核心参数配置 | `django_vue_back2617/settings.py`、`src/utils/request.js` | 放行所有源、常用 HTTP 方法与自定义请求头 `X-token`，消除浏览器 CORS 拦截 |
| `07:21 - 14:10` | 前后端业务状态码对齐与部门列表首屏渲染 | `utils/response_status.py`、`src/utils/request.js`、`src/views/dept/index.vue` | 对齐成功码 `200 → 20000`，消除误报弹窗并动态渲染部门表格 |
| `14:11 - 37:56` | 前后端分页契约设计与 `tableDataPage` 复用封装 | `dept/views.py`、`src/api/dept/index.js`、`src/views/dept/index.vue` | 明确分页双向契约，抽离可复用方法，联调验证 `page`/`size` 实时回传 |
| `37:57 - 44:52` | 后端 `POST` 二次分发与 `Paginator` 初步接入 | `dept/views.py` | 按 `action` 路由至 `dept_page`，实现参数兜底取值与 `Paginator` 实例化计数 |

---

#### 一、完善 Django `django-cors-headers` 跨域三项核心参数配置（00:00 - 07:20）

##### 1.1 需求背景与中间件选型原理

上一步我们在前端页面尝试向后端 `http://localhost:8000/dept/?action=list` 发起异步请求时，浏览器抛出了跨域错误（CORS policy 拦截）。只要协议、IP 地址或端口号三者之一不同，就会触发浏览器的同源策略保护。

由于项目后续的所有业务接口都需要支持前后端跨域访问，我们不可能在每个视图方法里手动拼接跨域响应头。因此，我们在后端引入第三方模块 `django-cors-headers`，通过全局中间件统一拦截请求与预检请求（`OPTIONS`），并自动附带允许跨域的响应头。

安装完第三方模块 `django-cors-headers` 后，整个接入分为两步：
1. 在 `INSTALLED_APPS` 中注册 `"corsheaders"`，在 `MIDDLEWARE` 中注册 `"corsheaders.middleware.CorsMiddleware"`；
2. 在 `settings.py` 末尾追加精细化跨域放行参数（允许的源、允许的请求方法、允许携带的请求头）。

##### 1.2 `settings.py` 完整跨域原版配置

在 `django_vue_back2617/django_vue_back2617/settings.py` 中，应用与中间件注册配置如下（第 35–58 行）：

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
    "corsheaders.middleware.CorsMiddleware",
]
```

> [!IMPORTANT]
> **中间件顺序规范**：本节工程中 `MIDDLEWARE` 上方默认中间件均处于注释状态，因此 `"corsheaders.middleware.CorsMiddleware"` 虽写在列表第 57 行，实际是唯一生效的中间件；但在启用了 `CommonMiddleware` 等内置中间件的常规 Django 项目中，**必须将 `"corsheaders.middleware.CorsMiddleware"` 置于 `MIDDLEWARE` 靠前位置（尤其是 `django.middleware.common.CommonMiddleware` 之前）**，否则遇到重定向或异常提前返回时可能遗漏跨域响应头。

在 `settings.py` 文件末尾（第 132–157 行），我们需要配置三项核心参数，且参数前缀（配置键名）严格固定、不可随意改动，因为 `django-cors-headers` 底层会按固定键名加载这些配置：

```python
# 允许所有的来源跨域  ip
CORS_ALLOW_ALL_ORIGINS = True

# 允许跨域的请求方式
CORS_ALLOW_METHODS = [
    "DELETE",
    "GET",
    "OPTIONS",
    "PATCH",
    "POST",
    "PUT"
]

# 设置请求头跨域信息
CORS_ALLOW_HEADERS = [
    'accept',
    'accept-encoding',
    'authorization',
    'content-type',
    'dnt',
    'origin',
    'user-agent',
    'x-csrftoken',
    'x-requested-with',
    'X-token'  # 新增需允许的自定义请求头  token  jwt
]
```

##### 1.3 为何必须放行自定义请求头 `X-token`

在前端项目 `vue_admin_2617/src/utils/request.js`（第 13–26 行）的请求拦截器中，已经预留了向请求头注入用户身份凭证的逻辑：

```js
// request interceptor  请求拦截器
service.interceptors.request.use(
  config => {
    // if (store.getters.token) {
    //   config.headers['X-Token'] = getToken()
    // }
    return config
  },
  error => {
    // do something with request error
    console.log(error) // for debug
    return Promise.reject(error)
  }
)
```

虽然当前登录鉴权逻辑暂时注释，但后续启用 Token / JWT 身份校验后，前端每次请求都会在 Header 中携带 `X-Token`。如果后端 `CORS_ALLOW_HEADERS` 中没有声明放行该自定义请求头，浏览器在发送 `OPTIONS` 预检请求时仍会报错拦截。由于 HTTP 请求头字段名对大小写不敏感，后端配置 `'X-token'` 即可与前端 `config.headers['X-Token']` 正常匹配。

| 配置项 | 本节设定值 | 作用说明 | 避坑提醒 |
| :--- | :--- | :--- | :--- |
| `CORS_ALLOW_ALL_ORIGINS` | `True` | 不限制前端来源 IP 与端口，允许所有源跨域 | 开发联调放开最省心；生产环境若需收紧，可改为白名单列表 `CORS_ALLOWED_ORIGINS` |
| `CORS_ALLOW_METHODS` | `DELETE / GET / OPTIONS / PATCH / POST / PUT` | 放行常用 REST 请求方法及浏览器预检请求 | 必须包含 `OPTIONS` 以及增删改查对应方法，缺少哪项该方法就会跨域失败 |
| `CORS_ALLOW_HEADERS` | 默认常用头 + `'X-token'` | 允许前端在请求头中携带指定参数 | 前端请求拦截器新增任何自定义头（如 `X-Token`），此处必须同步补充声明 |

---

#### 二、前后端业务状态码对齐（200 → 20000）与部门列表首屏渲染打通（07:21 - 14:10）

##### 2.1 现象排查：HTTP 返回 `200`，前端却弹出错误提示

重启 Django 服务并刷新前端页面 `http://localhost:9528/#/system/dept` 后，打开浏览器开发者工具 **Network** 面板观察请求状态：
- 请求 `dept/?action=list` 的 HTTP Status 已经显示为 `200`，说明 CORS 跨域问题彻底解决；
- 切换到 **Response** 标签页查看响应体，已经成功返回部门数据：

```json
{
  "code": 200,
  "message": "操作成功",
  "data": [
    {"id": 2, "dept_name": "\u7814\u53d1\u90e8", "address": "\u5b89\u5fbd\u5408\u80a5", "leader": "\u738b\u7ecf\u7406"},
    {"id": 1, "dept_name": "\u5e02\u573a\u90e8", "address": "\u5b89\u5fbd\u5408\u80a5", "leader": "\u674e\u7ecf\u7406"}
  ]
}
```

但页面上方却依然弹出红色错误提示，且表格没有任何数据。这说明**网络传输层（HTTP 200）已经成功，问题出在前后端约定的业务状态码不一致**。

我们定位到前端 `vue_admin_2617/src/utils/request.js`（第 28–56 行）的全局响应拦截器：

```js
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
  ...
)
```

从拦截器代码可以清晰看到两件关键事情：
1. **业务成功码判定标准为 `20000`**：只要 `res.code !== 20000`，拦截器就会认为业务失败并统一弹窗报错（于是出现提示文本为 `"操作成功"` 却标红报错的滑稽现象）；
2. **全局自动解包 `response.data`**：在 `else` 分支中返回的是 `res`（即 `response.data`），而非原始 Axios 的 `response` 对象，因此后续组件内调用 `.then(res => ...)` 拿到的直接就是后端返回的 `{code, message, data}` JSON 对象，无需再多写一层 `res.data.data`。

##### 2.2 后端全局状态码常量同步修改

由于我们在后端设计了统一状态码类 `django_vue_back2617/utils/response_status.py`，此时解耦设计的优势立刻体现出来——无需逐个修改视图函数，只需把第 10 行的 `SUCCESS_CODE` 由 `200` 改为 `20000`，全局所有依赖 `ResponseResult.success()` 与 `ResponseResult.success_data()` 的接口便会同步生效：

```python
"""
@Author : 合肥一元数智科技有限公司
@Date : 2026/12/9 14:38
@Description : 响应业务状态码
"""


class ResponseStatus:
    # 成功状态码
    SUCCESS_CODE = 20000
    # 失败状态码
    FAILURE_CODE = 110
```

修改后重新刷新前端页面，Console 控制台成功打印出未报任何错误的响应 JSON：

```text
{"code":20000,"message":"操作成功","data":[{"id":2,"dept_name":"研发部","address":"安徽合肥","leader":"王经理"},{"id":1,"dept_name":"市场部","address":"安徽合肥","leader":"李经理"}]}
```

##### 2.3 部门列表首屏动态渲染与拦截器协同

确认 `res.data` 已经是标准的「数组套对象」结构，且对象键名 `dept_name`、`leader`、`address` 与前端 `src/views/dept/index.vue` 中 `<el-table-column>` 的 `prop` 属性完全匹配后，我们修改 `src/views/dept/index.vue` 第 177–183 行的 `created()` 钩子：

```js
created() {
  deptList().then(res => {
    if (res.code === 20000) {
      this.tableData = res.data
    }
  })
}
```

> [!TIP]
> **为什么这里不需要写 `else` 分支弹窗？**
> 因为前端全局响应拦截器 `request.js` 在 `res.code !== 20000` 时已经统一调用 `Message(...)` 完成了错误提示并返回 `Promise.reject(...)`。如果在每个业务组件里再写一遍 `else` 提示（如再调用 `this.$message`），不仅冗余，还会导致同一错误连续弹出两次提示框。给 `this.tableData` 赋值后，Vue 的响应式更新机制会自动触发视图重新渲染，部门列表随即完整呈现。

---

#### 三、前后端分离分页交互模型设计与前端 `tableDataPage` 复用封装（14:11 - 37:56）

##### 3.1 前后端分页双向数据契约与交互流程

虽然部门列表 `dept/?action=list` 已经渲染出来（且后续在用户管理模块新增用户时，仍需要用 `deptList` 获取全量部门渲染下拉选），但随着业务表数据量增长（例如部门达到几十条、用户达到上百甚至上千条），表格主视图绝对不能每次把所有数据一次性查出来返回给前端，必须配合分页组件实现按页查询。

得益于前后端分离架构，前端的分页条样式、总页数计算与多余页码折叠隐藏（如 10 页时自动折叠中间页码 `7、8、9`）全部由 Element UI 的 `<el-pagination>` 组件自动完成。我们在 `dept/views.py` 第 21–28 行梳理并记录了前后端分页交互的**双向数据契约**（后续编码中实际请求键名精简为 `page` 和 `size`）：

```python
"""
部门数据分页处理
    前端  -> 后端
        current_page  当前页
        limit         每页展示的条目数
    后端  -> 前端
        数据总条数  total
        table_data  当前页数据
"""
```

完整的前后端分页交互数据流如下所示：

```mermaid
sequenceDiagram
    participant View as "前端页面 (index.vue)"
    participant API as "接口封装 (api/dept/index.js)"
    participant Back as "后端视图 (DeptView.post -> dept_page)"
    participant Pager as "Django Paginator"

    View->>API: "调用 deptPage({page: this.currentPage, size: this.size})"
    API->>Back: "POST /dept/?action=page (JSON 请求体)"
    Back->>Pager: "传入全部门查询集与 size 构建分页器"
    Pager-->>Back: "返回 total (总条数) 与当前页数据列表"
    Back-->>View: "返回 {code: 20000, message, data: {total, tableData}}"
    View->>View: "更新 tableData 渲染表格，更新 total 自动计算总页数"
```

在前端 `src/views/dept/index.vue`（第 43–53 行与第 88–91 行）中，分页组件已绑定好对应的状态字段与变更回调：

```html
<div class="paginator">
  <el-pagination
    @size-change="handleSizeChange"
    @current-change="handleCurrentChange"
    :current-page="currentPage"
    :page-sizes="[5,10, 20, 30, 40]"
    :page-size=size
    layout="total, sizes, prev, pager, next, jumper"
    :total=total
  >
  </el-pagination>
</div>
```

##### 3.2 新增分页请求封装 `deptPage`（`POST` JSON 传参）

在 `vue_admin_2617/src/api/dept/index.js` 中，保留原本的全量列表查询 `deptList`，新增带参分页查询函数 `deptPage`（第 1–6 行）：

```js
import instance from '@/utils/request'

// 部门列表查询 Promise
export const deptList = () => instance.get('dept/?action=list')
export const deptOne = (id) => instance.get('dept/?action=list', {params: {id: id}})
export const deptPage = (formData) => instance.post('dept/?action=page', formData)
```

这里有两个设计细节需要特别留意：
1. **选用 `POST` 而非 `GET`**：后续分页接口往往还要叠加名称、地区等条件筛选参数，若全部拼接在 `GET` 查询字符串中会导致 URL 臃肿；改用 `instance.post('dept/?action=page', formData)` 后，URL 仅保留 `?action=page` 路由动作标识，参数对象 `formData` 会被 Axios 自动转为 JSON 请求体发往后端；
2. **联调避坑——切勿遗漏修改 `?action=page`**：复制 `deptList` 行改写时，如果忘了把 URL 里的 `action=list` 改为 `action=page`，发送 `POST http://localhost:8000/dept/?action=list` 会因后端 `post()` 尚未匹配到处理逻辑而直接返回 `500 (Internal Server Error)`。

##### 3.3 抽离 `methods` 中的 `tableDataPage()` 实现多场景复用

一开始我们将分页请求写在 `created()` 生命周期函数里，但在梳理交互时立刻发现一个架构问题：
- `created()` 只在组件首次创建渲染时自动触发一次，**外部无法主动复用它**；
- 用户切换每页条数下拉框（`handleSizeChange`）、点击页码切换页数（`handleCurrentChange`），以及后续完成新增、编辑、删除操作后，**全部需要带着最新的 `this.currentPage` 和 `this.size` 重新向后端请求分页数据**。如果每次都把 `deptPage(...).then(...)` 复制粘贴一遍，代码会严重冗余。

因此，我们在 `src/views/dept/index.vue` 中导入 `deptPage` 并将分页请求抽离进 `methods` 的 `tableDataPage()` 中，然后在各回调与 `created()` 中统一调用：

```js
import {deptPage} from '@/api/dept'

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
      ...
    }
  },
  methods: {
    handleSizeChange(val) {
      // 改变每页展示的条目数
      this.size = val
      this.tableDataPage()
    },
    handleCurrentChange(val) {
      // 改变当前页码
      this.currentPage = val
      this.tableDataPage()
    },
    ...
    tableDataPage() {
      // 异步请求 获取分页数据 currentPage size {code,message,data:{total,tableData}}
      deptPage({page: this.currentPage, size: this.size}).then(res => {
        if (res.code === 20000) {
          console.log(JSON.stringify(res))
        }
      })
    },
  },
  created() {
    this.tableDataPage()
  }
}
```

##### 3.4 临时设定 `total: 50` 联调验证分页传参链路

在后端分页逻辑尚未完全返回真实总条数前，如果 `total` 保持默认 `0`，页面底部的 `<el-pagination>` 只会显示 1 页，无法点击翻页验证交互。因此我们先在 `data()` 中临时设置 `total: 50`（对应第 90 行）：
1. 页面随即渲染出 `共 50 条`，默认 `5条/页` 时自动生成 10 页并折叠中间页码；
2. 依次进行**首屏刷新 → 下拉框切换 `10条/页` → 点击第 `2` 页**三步操作，观察 Django 终端打印出的请求日志与参数字典：

```text
[11/Dec/2026 15:01:59] "POST /dept/?action=page HTTP/1.1" 200 54
{'page': 1, 'size': 5}
[11/Dec/2026 15:02:22] "POST /dept/?action=page HTTP/1.1" 200 54
{'page': 1, 'size': 10}
[11/Dec/2026 15:02:55] "POST /dept/?action=page HTTP/1.1" 200 54
{'page': 2, 'size': 10}
```

从 `{'page': 1, 'size': 5}` → `{'page': 1, 'size': 10}` → `{'page': 2, 'size': 10}`，证明前端分页状态更新与 `tableDataPage()` 复用传参链路已 100% 跑通。验证完毕后，我们将 `data()` 中的 `total` 恢复为 `0`。

---

#### 四、后端 `POST` 二次分发与 Django `Paginator` 分页器初步接入（37:57 - 44:52）

##### 4.1 `DeptView.post()` 按 `action` 做二次分发

在 `django_vue_back2617/dept/views.py` 中，此前 `DeptView.post()` 仅用于处理部门新增操作。为了同时承接分页查询的 `POST /dept/?action=page` 请求，我们模仿 `get()` 方法的模式，在 `post()` 中读取 URL 查询参数 `action` 做二次分发：

```python
    def post(self, request):
        action = request.GET.get('action')
        if action == 'add':
            # 新增数据  json
            dict_dept = CustomerUtils.get_params(request)
            # Department(dept_name=dept_name,address=address,leader=leader).save()
            Department(**dict_dept).save()
            return CustomerUtils.response_json_data(ResponseResult.success())
        elif action == 'page':
            return self.dept_page(request)
```

由于分页逻辑需要依次处理取参、构建分页器、统计总数和提取当前页数据，代码行数较多，若直接堆在 `post()` 里会使视图分发函数变得臃肿；因此单独抽离为 `self.dept_page(request)` 成员方法，保持路由分发与业务逻辑解耦。

##### 4.2 初步验证链路与 `Paginator` 分页器核心接入

在正式写分页逻辑前，我们先在 `dept_page` 中编写了最小验证桩代码（调用 `CustomerUtils.get_params(request)` 并 `print(dict_param)`，直接返回 `ResponseResult.success()`），配合上一节的前端联调确认后端能正确解析出 `{'page': ..., 'size': ...}`。

确认通路后，我们在 `dept/views.py` 第 6 行导入 Django 内置分页组件 `Paginator`：

```python
from django.core.paginator import Paginator
```

相比自己手写原生 SQL 的 `LIMIT / OFFSET` 计算，Django 内置的 `Paginator` 封装好了总条数统计、总页数计算与切片取值等常规逻辑。本节结尾我们在 `dept_page(self, request)` 中完成了参数兜底取值、`Paginator` 实例化及总条数获取的编码：

```python
    # 部门分页查询
    def dept_page(self, request):
        # 获取请求参数
        dict_param = CustomerUtils.get_params(request)
        size = dict_param.get('size', 5)
        page = dict_param.get('page', 1)

        depts = Department.objects.all().values("id", "dept_name", "address", "leader")
        # 如何实现分页查询
        paginator = Paginator(depts, size)
        # 获取数据总条数
        total = paginator.count
        # 获取当前页数据  获取当前页对象


        return CustomerUtils.response_json_data(ResponseResult.success())
```

关键源码解析如下：
1. **参数默认值兜底**：`dict_param.get('size', 5)` 与 `dict_param.get('page', 1)` 分别指定默认值 `5` 和 `1`。即使前端或接口调试工具未传 `page` / `size`，后端也不会取到 `None` 进而导致 `Paginator` 报错，保证了接口健壮性。
2. **构建分页器对象**：`Paginator(object_list, per_page)` 的前两个核心参数分别对应待分页的查询集 `depts` 与每页展示条数 `size`（其余可选参数为 `orphans=0`、`allow_empty_first_page=True`、`error_messages=None`）。
3. **获取数据总条数**：通过 `paginator.count` 属性即可直接拿到待分页数据集的总记录数 `total`。
4. **后续待补全步骤（本节结尾口述预告）**：要获取当前页的数据列表，**不能直接从 `paginator` 上读取**，必须先调用 `paginator.page(page)` 拿到当前页对应的 `Page` 对象，再通过该 `Page` 对象的 `.object_list`（转为列表）提取出当前页数据，最终组装 `{total, tableData}` 随 `ResponseResult.success_data(...)` 返回前端（具体编码与联调将于下一节继续完成）。

---

#### 五、本节常见避坑速查与复习自测

##### 5.1 常见避坑速查表

| 踩坑现象 | 根本原因 | 正确排查与解决方式 |
| :--- | :--- | :--- |
| 配了 `django-cors-headers` 后常规请求可通，但携带 Token 后仍报跨域错误 | `CORS_ALLOW_HEADERS` 未放行前端请求拦截器附加的自定义头 `X-Token` | 在 `settings.py` 的 `CORS_ALLOW_HEADERS` 列表中追加 `'X-token'` |
| 其他项目照搬 `MIDDLEWARE` 后部分请求仍报错或未带跨域头 | `CorsMiddleware` 位于 `CommonMiddleware` 等中间件之后，请求提前返回 | 确保 `"corsheaders.middleware.CorsMiddleware"` 尽量靠前放置（置于 `CommonMiddleware` 之前） |
| 后端 HTTP 状态码已是 `200` 且返回了数据，前端却弹窗提示 `"操作成功"` 报错 | 前端 `request.js` 校验 `res.code !== 20000`，而后端 `ResponseStatus.SUCCESS_CODE` 仍为 `200` | 将后端 `utils/response_status.py` 中 `SUCCESS_CODE` 统一改为 `20000` |
| 分页请求刚一刷新控制台就报 `POST .../dept/?action=list 500` | 在 `src/api/dept/index.js` 复制 `deptList` 新增 `deptPage` 时忘记将 `action=list` 改为 `action=page` | 将 `deptPage` 的请求路径改为 `'dept/?action=page'`，并在后端 `DeptView.post()` 中增加 `elif action == 'page':` 分发 |
| 点击页码或切换每页条数后页面数据不刷新 | 在 `handleSizeChange` / `handleCurrentChange` 中只更新了 `this.size` / `this.currentPage`，或把请求锁死在 `created()` 中 | 将分页请求抽离为 `methods` 中的 `tableDataPage()`，在 `created()`、切换回调以及增删改成功后统一调用 `this.tableDataPage()` |
| 试图直接从 `paginator` 实例读取当前页记录报错 | `Paginator` 是分页管理器本身，不直接存储单页切片结果 | 需先调用 `paginator.page(page)` 获取当前页 `Page` 对象，再访问其 `.object_list` |

##### 5.2 复习自测题

1. **为什么我们在 `settings.py` 配置 `CORS_ALLOW_HEADERS` 时要特意追加 `'X-token'`？它与前端哪个文件相呼应？**
   - **参考要点**：前端 `src/utils/request.js` 的请求拦截器预留了 `config.headers['X-Token'] = getToken()` 逻辑，后续携带用户凭证时会发送自定义请求头 `X-Token`；若后端不在 `CORS_ALLOW_HEADERS` 中显式放行，浏览器的预检请求（`OPTIONS`）就会拦截该请求。

2. **跨域配置通了以后，为什么接口已经返回 HTTP `200` 和部门 JSON 数据，前端页面依然提示错误且不渲染表格？我们是如何一处修改解决全局的？**
   - **参考要点**：前端 `src/utils/request.js` 的响应拦截器判定 `if (res.code !== 20000)` 即视为业务失败并弹窗报错；由于后端状态码集中维护在 `utils/response_status.py` 的 `ResponseStatus` 类中，只需将 `SUCCESS_CODE` 从 `200` 改为 `20000`，所有通过 `ResponseResult` 构造的接口即可全局对齐生效。

3. **在 `src/views/dept/index.vue` 中，为什么我们在 `deptList().then(res => { if (res.code === 20000) { ... } })` 之后不写 `else` 弹窗提示？**
   - **参考要点**：`src/utils/request.js` 的响应拦截器已统一完成了两件事：非 `20000` 时自动调用 `Message` 弹窗报错并拒绝 Promise，为 `20000` 时自动解包返回 `response.data`。因此业务组件里拿到 `res` 即可直接判断与赋值 `this.tableData = res.data`，写 `else` 弹窗反而会重复报错。

4. **为什么要把分页请求从 `created()` 抽离到 `methods` 的 `tableDataPage()` 中？在本节联调阶段我们用什么技巧验证了翻页与改条数传参？**
   - **参考要点**：`created()` 仅在组件首次初始化时执行一次，无法被复用；抽离为 `tableDataPage()` 后，可以在 `created()`、改变每页条数 `handleSizeChange(val)`、改变页码 `handleCurrentChange(val)` 以及后续增删改回调中统一调用。联调阶段先在 `data()` 中临时将 `total` 设为 `50` 让页脚生成多页按钮，分别点击切换 `10条/页` 和第 `2` 页，观察后端终端依次收到 `{'page': 1, 'size': 5}`、`{'page': 1, 'size': 10}`、`{'page': 2, 'size': 10}` 后再把 `total` 改回 `0`。

5. **在 Django 后端使用 `Paginator` 时，`dict_param.get('size', 5)` 的第二个参数起什么作用？获取总条数和当前页数据分别要访问什么属性或方法？**
   - **参考要点**：`get(..., 默认值)` 用于在前端未传参时做兜底（默认每页 `5` 条、第 `1` 页），避免传 `None` 给 `Paginator` 引发异常；实例化 `paginator = Paginator(depts, size)` 后，通过 `paginator.count` 获取数据总条数，获取当前页数据则必须先通过 `paginator.page(page)` 获取当前页对象，再读取其 `.object_list`。
