# 12月09日 第3节：部门模块 Model 迁移、CBV 二次分发增删改查接口及前端模板导读

- **课程日期**：2026年12月09日（第3节）
- **对应录屏**：`20261209_153139.mp4`（时长 51分14秒，分辨率 1920×1080）
- **后端项目**：`django_vue_back2617`（Django 5.2.20）
- **前端模板项目**：`vue_admin_2617`（基于 `vue-admin-template`）
- **核心主题定位**：完成部门模块 `Department` 模型定义、数据库迁移与测试数据初始化；借鉴 Django `View.dispatch()` 源码机制设计基于 `action` 参数的 CBV 二次请求分发模式；在踩坑并解决 4 个经典 JSON 序列化与视图返回值报错的过程中，配合 `CustomerUtils.get_params` 封装与 `**` 字典解包完成全套 JSON 版增删改查（CRUD）接口及 Apifox 测试闭环，并导读花裤衩（PanJiaChen）开源 Vue 后台模板的选型与启动方式。

---

## 一、课堂核心知识脉络概览

### 1.1 课程时间轴导学目录

| 视频时段 | 核心教学内容 | 关键产物 / 现象 |
| --- | --- | --- |
| `00:00 – 01:02` | 回顾前情：全局统一状态码与响应封装 | `ResponseStatus`、`ResponseResult`、`utils/customer_utils.py` 中的 `CustomerUtils.response_json_data` |
| `01:02 – 03:25` | 编写部门模块模型类 `Department` | `dept/models.py` 定义字段及 `Meta` 倒序排列与表名 |
| `03:25 – 05:20` | 应用注册、数据库迁移与初始数据录入 | `settings.py` 注册 `"dept"`；`makemigrations`/`migrate`；Navicat 录入 `市场部`、`研发部` |
| `05:20 – 09:50` | 业务冲突引出与 `View.dispatch()` 底层剖析 | 同一 `GET` 既要查单条又要查列表；查看 `django/views/generic/base.py` 的 `dispatch()` 源码 |
| `09:50 – 15:40` | 设计 `action` 二次分发并编写查询逻辑 | `get()` 按 `action=one / list` 分发给 `dept_one` 与 `dept_list` |
| `15:40 – 28:45` | Apifox 实测与连环踩坑 4 大报错排查 | 依次排查并修复 `QuerySet`、`date`、`None`、`Department` 四大异常，打通 `GET` 列表与单条查询 |
| `28:45 – 35:05` | 实现 `POST` 新增与 `**dict_dept` 字典解包 | `json.loads(request.body.decode('utf-8'))` + `Department(**dict_dept).save()` |
| `35:05 – 40:15` | 抽取 `CustomerUtils.get_params` 并完成 `PUT` / `DELETE` | 封装 JSON 请求体解析工具方法，补全修改与删除接口 |
| `40:15 – 45:10` | Apifox 全流程 CRUD 测试闭环与架构总结 | `POST` -> `GET list` -> `PUT` -> `GET one` -> `DELETE` -> `GET list` 验证前后端彻底解耦 |
| `45:10 – 51:14` | 前端开源后台模板导读与运行演示 | Gitee `@panjiachen` 对比 `vue-element-admin` 与 `vue-admin-template`，核对 `package.json` 用 `npm run dev` 启动 |

### 1.2 CBV 二次分发与部门 CRUD 请求处理流程

```mermaid
flowchart TD
    Req["客户端 / Apifox 发送 HTTP 请求到 /dept/"] --> Dispatch["Django View.dispatch() 读取 request.method.lower()"]
    Dispatch -->|GET| Get["DeptView.get() 读取 request.GET.get('action')"]
    Dispatch -->|POST| Post["DeptView.post() 调用 CustomerUtils.get_params(request)"]
    Dispatch -->|PUT| Put["DeptView.put() 调用 CustomerUtils.get_params(request)"]
    Dispatch -->|DELETE| Del["DeptView.delete() 读取 request.GET.get('id')"]

    Get -->|"action == 'one'"| One["return self.dept_one(request)"]
    Get -->|"action == 'list'"| List["return self.dept_list(request)"]

    One --> QOne["filter(id=id).values(...).first() 返回 dict"]
    List --> QList["list(all().values(...)) 返回 list[dict]"]
    Post --> DBPost["Department(**dict_dept).save() 新增入库"]
    Put --> DBPut["filter(id=dict_param['id']).update(**dict_param) 更新"]
    Del --> DBDel["filter(id=id).delete() 删除"]

    QOne --> RespData["CustomerUtils.response_json_data(ResponseResult.success_data(...))"]
    QList --> RespData
    DBPost --> RespOk["CustomerUtils.response_json_data(ResponseResult.success())"]
    DBPut --> RespOk
    DBDel --> RespOk
```

---

## 二、完整课堂代码与配置原版提取

### 2.1 部门模型定义：`dept/models.py`

```python
from django.db import models


# Create your models here.
class Department(models.Model):
    # 部门名称，最大长度100，数据库层保证唯一约束
    dept_name = models.CharField(max_length=100, unique=True)
    # 部门所在地址
    address = models.CharField(max_length=100)
    # 部门负责人
    leader = models.CharField(max_length=100)

    # 创建日期：仅在首次插入记录时自动写入当前日期（注意是 DateField，非 DateTimeField）
    created_time = models.DateField(auto_now_add=True)
    # 更新日期：每次保存修改时自动刷新为当前日期
    updated_time = models.DateField(auto_now=True)

    class Meta:
        # 默认按主键 id 降序排列，保证最新新增的部门展示在列表最前面
        ordering = ['-id']
        # 显式指定数据库表名为 Department
        db_table = 'Department'
```

### 2.2 应用注册与数据库迁移配置

1. **在 `django_vue_back2617/settings.py` 的 `INSTALLED_APPS` 中注册 `dept` 应用**：

```python
INSTALLED_APPS = [
    # "django.contrib.admin",
    # "django.contrib.auth",
    # "django.contrib.contenttypes",
    # "django.contrib.sessions",
    # "django.contrib.messages",
    # "django.contrib.staticfiles",
    "dept",
]
```

2. **在终端执行指定模块的迁移命令**：

```powershell
# 为 dept 应用生成迁移文件（生成 dept\migrations\0001_initial.py，+ Create model Department）
python manage.py makemigrations dept

# 执行 dept 应用的数据库迁移（Applying dept.0001_initial... OK）
python manage.py migrate dept
```

3. **在 Navicat Premium 中初始化两条测试数据**（`kgc2617` 库 `department` 表）：
   - 第 1 条：`id = 1`，`dept_name = '市场部'`，`address = '安徽合肥'`，`leader = '李经理'`，`created_time = '2026-12-09'`，`updated_time = '2026-12-09'`
   - 第 2 条：`id = 2`，`dept_name = '研发部'`，`address = '安徽合肥'`，`leader = '王经理'`，`created_time = '2026-12-09'`，`updated_time = '2026-12-09'`

### 2.3 工具类更新：`utils/customer_utils.py`

> [!NOTE]
> 课堂代码中实际文件名与路径为 `utils/customer_utils.py`，工具类名为 `CustomerUtils`。本节在原有的 `response_json_data` 基础上，新增了静态方法 `get_params(request)` 用于统一解析前端提交的 JSON 请求体。

```python
"""
@Author : 合肥一元数智科技有限公司
@Date : 2026/12/9 14:59
@Description : 用户自定义工具类  加密 token  获取请求参数

"""
import json
from django.http import HttpResponse


class CustomerUtils:
    @staticmethod
    def response_json_data(data):
        # 将 Python 原生数据结构序列化为 JSON 字符串
        json_data = json.dumps(data)
        # 构造响应对象并声明内容类型为 JSON + UTF-8 编码
        return HttpResponse(json_data, content_type="application/json;charset=utf-8")

    @staticmethod
    def get_params(request):
        # 从 request.body 读取原始二进制请求体并按 UTF-8 解码为 JSON 字符串
        json_param = request.body.decode('utf-8')
        # 反序列化为 Python 字典（或列表）后直接返回，供 post / put 等方法复用
        return json.loads(json_param)
```

### 2.4 部门视图最终完整版：`dept/views.py`

```python
from django.views import View
from django.http import HttpResponse
import json
from utils import customer_utils

# Create your views here.  部门业务处理  列表  新增  删除  修改
"""
json
{
    "code":"3", 业务状态码    1   2   3   200
    "message":"", 提示信息
    "data":[] 返回数据
}
"""
from utils.response_result import ResponseResult
from utils.customer_utils import CustomerUtils

from .models import Department


class DeptView(View):
    """当前视图一旦被匹配，会根据请求方式，自动调用对应的方法"""
    # 获取一个部门信息  部门列表  dept/?action=one    dept/?action=list
    def get(self, request):
        # 从 URL 查询参数中获取 action，实现 GET 请求的二次分发
        action = request.GET.get('action')
        if action == 'one':
            # 必须加上 return，否则外层视图将默认返回 None 导致 ValueError
            return self.dept_one(request)
        elif action == 'list':
            return self.dept_list(request)

    def post(self, request):
        # 新增数据  json
        # 调用封装工具方法，直接将前端 JSON 请求体解析为字典 dict_dept
        dict_dept = CustomerUtils.get_params(request)
        # 传统逐字段取值赋值写法（与下方 **dict_dept 解包写法完全等价）：
        # dept_name = dict_dept['dept_name']
        # address = dict_dept['address']
        # leader = dict_dept['leader']
        # Department(dept_name=dept_name,address=address,leader=leader).save()
        # 使用 ** 关键字参数解包将字典键值对直接映射到模型字段并入库
        Department(**dict_dept).save()
        return CustomerUtils.response_json_data(ResponseResult.success())

    def put(self, request):
        # 解析 JSON 请求体得到包含 id 及待修改字段的字典
        dict_param = CustomerUtils.get_params(request)
        # 根据 id 过滤目标记录，并通过 **dict_param 解包批量更新字段
        Department.objects.filter(id=dict_param['id']).update(**dict_param)
        return CustomerUtils.response_json_data(ResponseResult.success())

    def delete(self, request):
        # 从 URL 查询参数中获取待删除部门的 id
        id = request.GET.get('id')
        # 执行条件删除并统一返回操作成功 JSON
        Department.objects.filter(id=id).delete()
        return CustomerUtils.response_json_data(ResponseResult.success())

    # 查询一个部门信息
    def dept_one(self, request):
        id = request.GET.get('id')
        # 使用 filter().values(...).first() 排除 date 字段并直接获得单个字典（dict）
        dept = Department.objects.filter(id=id).values("id", "dept_name", "address", "leader").first()
        return CustomerUtils.response_json_data(ResponseResult.success_data(dept))

    # 查询部门列表
    def dept_list(self, request):
        # 使用 .values(...) 筛选可序列化的 4 个字段，再用 list() 将 QuerySet 转为原生列表
        depts = list(Department.objects.all().values("id", "dept_name", "address", "leader"))
        return CustomerUtils.response_json_data(ResponseResult.success_data(depts))
```

> [!TIP]
> 文件顶部的 `from django.http import HttpResponse`、`import json`、`from utils import customer_utils` 是课堂前半段调试时留下的导入（后续重构为全部走 `CustomerUtils.response_json_data` 和 `CustomerUtils.get_params` 后已不再直接使用）。实际工程整理代码时可按 IDE 提示清理未使用的导入。

### 2.5 前端项目脚本配置与启动命令：`vue_admin_2617/package.json`

```json
  "description": "A vue admin template with Element UI & axios & iconfont & permission control & lint",
  "author": "Pan <panfree23@gmail.com>",
  "scripts": {
    "dev": "vue-cli-service serve",
    "build:prod": "vue-cli-service build",
    "build:stage": "vue-cli-service build --mode staging",
    "preview": "node build/index.js --preview",
    "svgo": "svgo -f src/icons/svg --config=src/icons/svg.yml",
    "lint": "eslint --ext .js,.vue src",
    "test:unit": "jest --clearCache && vue-cli-service test:unit",
    "test:ci": "npm run lint && npm run test:unit"
  },
```

前端开发服务器启动命令（由 `"scripts"` 中的 `"dev"` 键决定）：

```powershell
npm run dev
```

---

## 三、核心知识点与架构思想深度讲解

### 3.1 Django `View.dispatch()` 底层源码与二次分发思想

在 Django CBV（Class-Based View）中，继承 `django.views.generic.base.View` 后，为什么发送 `GET` 请求就会自动进入 `get()`、发送 `POST` 请求就会自动进入 `post()`？课堂中直接定位到 Django 源码 `django/views/generic/base.py` 中的 `View.dispatch()` 方法进行剖析：

```python
class View:
    ...
    def dispatch(self, request, *args, **kwargs):
        # Try to dispatch to the right method; if a method doesn't exist,
        # defer to the error handler. Also defer to the error handler if the
        # request method isn't on the approved list.
        if request.method.lower() in self.http_method_names:
            handler = getattr(
                self, request.method.lower(), self.http_method_not_allowed
            )
        else:
            handler = self.http_method_not_allowed
        return handler(request, *args, **kwargs)
```

1. **核心机制拆解**：
   - 请求命中路由进入 `as_view()` 包装函数后，实际最先执行的是 `dispatch(self, request, *args, **kwargs)`。
   - `request.method.lower()` 将 HTTP 请求方法转为小写字符串（如 `'get'`、`'post'`、`'put'`、`'delete'`）。
   - 检查该方法名是否存在于允许的 HTTP 方法白名单 `self.http_method_names` 中；若存在，则通过反射 `getattr(self, ...)` 获取当前视图类上的同名方法，找不到时回退到 `self.http_method_not_allowed`。
   - 最后执行 `return handler(request, *args, **kwargs)` 并把处理函数的返回值直接 `return` 出去。
2. **业务冲突与 `action` 二次分发设计**：
   - 实际业务中，同一 HTTP 请求方式往往对应多种业务动作。例如同样是 `GET /dept/`：
     - 场景 A：点击“编辑”做表单回显时，需要**按 `id` 查询单条部门**；
     - 场景 B：进入部门页面或新增用户时渲染部门下拉框，需要**查询全部部门列表**。
   - 同样，后续分页查询为了便于传递复杂筛选参数，也可能和“新增”一样使用 `POST` 请求。
   - **解决方案**：受 `dispatch()` 启发，让客户端通过查询参数 `?action=...` 声明具体动作：
     - 查单条：`GET http://localhost:8000/dept/?action=one&id=1`
     - 查列表：`GET http://localhost:8000/dept/?action=list`
   - `DeptView.get()` 不再写具体查询逻辑，而是专门担任“二级分发器”，根据 `action` 的值调用 `self.dept_one(request)` 或 `self.dept_list(request)`，并将结果 `return` 回去，从而在不增加多余 URL 路由配置的前提下实现清晰的多业务扩展。

### 3.2 `CustomerUtils.get_params(request)` 封装思想

- **为什么不能用 `request.POST.get(...)` 接参？**
  - 前端工程常用 `axios` 发送 `POST` / `PUT` 请求，默认会将 JS 对象序列化为 `application/json` 格式放入 HTTP 请求体（Body），而不是传统 HTML 表单的 `form-data` / `x-www-form-urlencoded`。
  - 因此在 Django 后端必须通过 `request.body` 获取原始字节流，再 `.decode('utf-8')` 转为字符串，最后用 `json.loads(...)` 转成 Python 字典。
- **为什么要抽离到 `CustomerUtils.get_params(request)`？**
  - 起初在 `post()` 中直接写了 `dict_dept = json.loads(request.body.decode('utf-8'))`。写到 `put()` 时发现仍需要执行完全相同的三步解码与反序列化操作。
  - 将其封装为 `@staticmethod def get_params(request)` 后，无论部门、角色还是用户模块，只要接收 JSON 请求体都只需一行 `CustomerUtils.get_params(request)`，大幅消除重复代码并保证解析方式全项目统一。

### 3.3 `**dict` 字典解包入库与修改对比

课堂在 `post()` 中重点对比了两种入库方式：

1. **传统逐字段取值与传递**：
   ```python
   dept_name = dict_dept['dept_name']
   address = dict_dept['address']
   leader = dict_dept['leader']
   Department(dept_name=dept_name, address=address, leader=leader).save()
   ```
2. **`**` 字典关键字解包写法**：
   ```python
   Department(**dict_dept).save()
   ```
   - **原理**：`**dict_dept` 会将字典中的键值对自动展开为关键字参数 `dept_name='市场2部', address='安徽合肥', leader='李经理'`，前提是前端传入 JSON 的 Key 名称必须与模型类 `Department` 的字段名严格一致。
   - **同理应用于 `put()` 修改**：`Department.objects.filter(id=dict_param['id']).update(**dict_param)` 先用 `dict_param['id']` 定位记录，再直接将字典解包传入 `.update(...)` 完成字段更新。
   - **工程注意**：课堂当前演示阶段暂未处理“部门名称重复校验”或“前端多传非模型字段”的情况；在生产环境中如果前端 JSON 可能附带多余字段，需先过滤合法键或做异常捕获，否则 `**` 解包会触发 `TypeError` 或 `IntegrityError`。

### 3.4 Apifox 全流程测试闭环与前后端彻底解耦

1. **课堂完整 6 步实测闭环**：
   - **Step 1（POST 新增）**：`POST http://localhost:8000/dept/`，Body（JSON）提交 `{"dept_name": "市场2部", "address": "安徽合肥", "leader": "李经理"}` -> 返回 `200`，`{"code": 200, "message": "操作成功"}`。
   - **Step 2（GET 列表验证）**：`GET http://localhost:8000/dept/?action=list` -> 返回 `id` 为 `3、2、1` 的三条记录，验证 `ordering = ['-id']` 倒序生效。
   - **Step 3（PUT 修改）**：`PUT http://localhost:8000/dept/`，Body（JSON）提交 `{"id": 3, "dept_name": "市场3部", "address": "安徽合肥", "leader": "王经理"}` -> 返回 `200`，`{"code": 200, "message": "操作成功"}`。
   - **Step 4（GET 单条回显验证）**：`GET http://localhost:8000/dept/?action=one&id=3` -> 返回 `data` 为 `{"id": 3, "dept_name": "市场3部", "address": "安徽合肥", "leader": "王经理"}`。
   - **Step 5（DELETE 删除）**：`DELETE http://localhost:8000/dept/?id=3`（删除仅按 `id` 处理，路径无需带 `action`）-> 返回 `200`，`{"code": 200, "message": "操作成功"}`。
   - **Step 6（GET 列表复查）**：再次请求 `GET http://localhost:8000/dept/?action=list` -> `id=3` 已消失，仅剩 `id=2`（研发部）与 `id=1`（市场部）。
2. **前后端彻底解耦的核心价值**：
   - 回顾整个 `DeptView`，代码中已经彻底看不到 `render()`、`redirect()`、HTML 模板和 `session` 强绑定逻辑。
   - 后端只负责监听 HTTP 请求、操作数据库并以统一 JSON 格式响应；数据在前端是渲染成表格还是图表、操作成功后如何刷新或跳转页面，全部交给前端负责。
   - 只要客户端能够发送 HTTP 请求并解析 JSON（无论是 PC 浏览器 Vue 前端、微信小程序还是原生 APP），均可无缝复用同一套后端接口，真正实现**多端适配**。

### 3.5 前端开源模板导读与启动方式

- **开源作者与仓库**：在 Gitee / GitHub 搜索 **花裤衩（`@panjiachen`）**（`https://gitee.com/panjiachen`、`https://github.com/PanJiaChen`）。
- **核心配套文档**：仓库内附带“手摸手，带你用 vue 撸后台”系列教程（系列一 基础篇、系列二 登录权限篇、系列三 实战篇、系列四 `vueAdmin` 极简后台基础模板篇、以及 `vue component` 封装篇），是理解项目结构与运行机制的一手资料。
- **启动命令看哪里（关键经验）**：
  - 拿到陌生的 Vue 前端项目时，**不要死记 `npm run serve`**，应打开根目录 `package.json` 查看 `"scripts"` 字段。
  - 本项目 `vue_admin_2617/package.json` 中定义的开发脚本键名为 `"dev": "vue-cli-service serve"`，因此必须执行 **`npm run dev`** 启动本地服务。
- **页面演示效果**：
  - 启动后访问 `http://localhost:9528/#/login`（标题“合肥一元数智”，测试账号 `admin`），登录后进入 `http://localhost:9528/#/dashboard`（首页），左侧“系统管理”菜单下已预置“用户管理”（`#/system/user`）、“角色管理”（`#/system/role`）、“部门管理”骨架路由，后续将在此模板基础上填充前后端对接页面与分页功能。

---

## 四、课堂连环报错实录与避坑速查表

### 4.1 课堂实测 4 大报错原委与修复对照表

| 报错序号 | HTTP 状态与错误类型 | 屏幕报错原文（逐字核对） | 触发代码 | 根本原因分析 | 课堂修复方案与避坑要点 |
| --- | --- | --- | --- | --- | --- |
| **错误 1** | `500` `TypeError` | `Object of type QuerySet is not JSON serializable` | `depts = Department.objects.all()`（以及仅加 `.values()` 未转 `list` 时） | Django ORM 的 `.all()` 和 `.values()` 返回值都是 `QuerySet` 对象，Python 内置 `json.dumps()` 无法直接序列化 ORM 查询集对象 | 链式调用 `.values(...)` 后，再使用 Python 原生 `list(...)` 强转为列表：`list(Department.objects.all().values(...))` |
| **错误 2** | `500` `TypeError` | `Object of type date is not JSON serializable` | `depts = list(Department.objects.all().values())` | 不传参的 `.values()` 会查出包含 `created_time` / `updated_time` 在内的全表字段，二者为 `DateField` 对应的 `datetime.date` 对象，`json.dumps()` 默认编码器不支持 | 在 `.values("id", "dept_name", "address", "leader")` 中按需显式指定字段排除时间字段；若确需返回日期，需使用自定义 JSON 序列化器 |
| **错误 3** | `500` `ValueError` | `The view dept.views.view didn't return an HttpResponse object. It returned None instead.` | `get()` 分发分支只写 `self.dept_one(request)` / `self.dept_list(request)`，漏写 `return` | 子方法虽然返回了 `HttpResponse`，但外层 `get()` 未将该结果继续 `return` 出去，导致 CBV 包装函数 `view` 默认返回 `None` 触发 Django 校验报错 | 二次分发调用子方法时必须加 `return`：`return self.dept_one(request)`、`return self.dept_list(request)` |
| **错误 4** | `500` `TypeError` | `Object of type Department is not JSON serializable` | `dept = Department.objects.get(id=id)` | `.get(id=id)` 返回单个 `Department` 模型实例（且内含 `date` 字段），不属于 `json.dumps()` 支持的 Python 原生类型 | 改用 `Department.objects.filter(id=id).values("id", "dept_name", "address", "leader").first()`，直接拿到一条字典（`dict`）或 `None` |

### 4.2 花裤衩前端后台模板选型对比表

| 对比维度 | `vue-element-admin` | `vue-admin-template`（本项目选用） |
| --- | --- | --- |
| **项目定位** | 企业级完整后端前端集成解决方案（大而全） | 极简的 Vue Admin 管理后台基础骨架 |
| **内置特性** | 基于 Vue + Element UI，内置 i18n 国际化、动态路由、丰富图表/富文本/示例组件等 | 只保留 Element UI、axios、iconfont、permission control、lint 等搭建后台必要核心 |
| **Gitee 热度**（录屏时截图） | Star 6828 / Fork 2406 | Star 2833 / Fork 1237 |
| **体积与上手成本** | 组件和业务示例多，结构较重，存在大量本项目用不到的功能 | 仅含基础布局、基础路由与登录页，清爽轻量 |
| **适用场景** | 需要直接参考或重度复用各类现成复杂后台组件的大型项目 | 教学实战与中小型前后端分离项目二次开发（按需填充自己的业务页面） |

---

## 五、课后复习自测清单

1. **Django CBV 分发原理与二次分发**：
   - 请口述 `View.dispatch()` 如何将一条 HTTP 请求分发给 `get()`、`post()` 等方法；当 `GET` 请求需要同时承担“查单条详情”和“查全部列表”两个职责时，本节是如何借鉴 `dispatch()` 思想解决的？如果后续 `POST` 既要负责“新增”又要负责“分页条件查询”，你会如何扩展？
2. **ORM 查询结果的数据类型与 JSON 序列化**：
   - 请分别说出 `Department.objects.all()`、`Department.objects.all().values(...)`、`Department.objects.get(id=id)`、`Department.objects.filter(id=id).values(...).first()` 各自返回的数据类型，并解释为什么前三种写法在直接传入 `json.dumps()` 时会报错。
3. **视图函数返回值链条**：
   - 为什么在 `DeptView.get()` 中漏写 `return` 会导致 Django 报错 `The view dept.views.view didn't return an HttpResponse object. It returned None instead.`？其中的 `view` 指的是什么？
4. **JSON 请求体接参与解包技巧**：
   - 为什么前端 `axios` 发送的 `POST` / `PUT` 数据需要使用 `request.body.decode('utf-8')` + `json.loads(...)` 封装成 `CustomerUtils.get_params(request)` 来读取？使用 `Department(**dict_dept).save()` 与 `filter(...).update(**dict_param)` 时，前端 JSON 的键名与数据库模型字段之间必须满足什么约定？
5. **前端工程启动习惯**：
   - 拉取基于 `vue-admin-template` 改造的前端项目 `vue_admin_2617` 后，应先查看哪个文件的哪个字段来确认本地启动命令？为什么不能凭经验盲敲 `npm run serve`？
