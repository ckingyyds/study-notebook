#### 第1节：角色模块后端模型接口设计与 datetime 自定义序列化器实战

本节推进脉络总览

本节紧接部门管理模块（`dept`）的开发进度，从整体架构与通用工具类的封装思路切入，正式开启**角色管理模块（`role`）**的后端全流程开发与前端骨架搭建。推进主线严格按开发顺序展开：

1. **架构与工具回顾（00:00 - 08:30）**：梳理前后端分离交互规范、`utils` 目录下的三大基础组件与 `dept` 视图逻辑，明确“部门 -> 角色 -> 用户 -> JWT 认证与动态菜单”的模块依赖链路。
2. **模型设计与数据准备（08:31 - 15:10）**：新建 `role` 应用、注册全局配置与路由、编写 `Role` 模型（排查 `Meta.ordering` 元组语法陷阱 `models.E014`）、执行迁移并录入 3 条测试数据。
3. **视图接口开发（15:11 - 26:40）**：对照 `DeptView` 改造出 `RolesView`，完整实现单条查询、全量列表、分页查询、新增、编辑与删除，并针对唯一字段做 `IntegrityError` 拦截。
4. **接口联调与自定义序列化器（26:41 - 42:40）**：在 Apifox 中联调 `/role/` 接口，复现 `datetime` 无法被 `json.dumps` 序列化的 `TypeError`，在 `utils/customer_utils.py` 中编写 `customer_default` 自定义序列化器，并补齐 `response_page_data` 的 `default` 参数完成全部验证。
5. **前端骨架起步（42:41 - 44:14）**：将部门管理页模板 `src/views/dept/index.vue` 复用拷贝至 `src/views/role/index.vue`，完成角色页的初始组件结构搭建。

---

#### 一、前后端分离架构回顾与角色权限模块整体规划（00:00 - 08:30）

##### 1.1 前后端分离与通用工具类封装回顾（ResponseStatus / ResponseResult / CustomerUtils）

在早期的 Django 单体应用写法中，后端代码往往掺杂了 HTML 模板渲染、页面跳转和重定向逻辑，导致前后端强耦合，后续扩展功能或做多端适配时维护成本很高。切换到当前**前后端分离架构**（前端使用 `Vue` + `Element UI` 运行在 `localhost:9528`，后端使用 `Django` 提供接口服务运行在 `localhost:8000`）后，后端只负责纯粹的数据处理：

- 后端接口统一只返回 **JSON 格式**的数据，不再执行页面渲染或跳转；
- 无论是新增、编辑、删除等操作结果，还是列表与分页查询数据，都按统一结构响应给前端，便于后续多端复用。

为了减少重复字典拼接、统一业务状态码并解耦分页与请求体解析逻辑，我们在前面已经将公共能力封装进了 `django_vue_back2617/utils/` 目录下的三个核心文件中。我们先来回顾它们的现有实现（只读回顾，暂不修改）：

1. **`utils/response_status.py`——统一业务状态码**

前端模板约定操作成功的状态码为 `20000`（而不是 HTTP 默认的 `200`）。将其抽离成常量后，一旦全局状态码需要调整，只需修改这一处即可：

```
class ResponseStatus:
    # 成功状态码
    SUCCESS_CODE = 20000
    # 失败状态码
    FAILURE_CODE = 110
```

2. **`utils/response_result.py`——统一响应结构体**

将每次接口返回的 `{"code": ..., "message": ..., "data": ...}` 结构封装为静态方法，避免在每个视图函数中手动编写字典。其中 `ResponseResult` 提供了 `success`、`success_data`、`failure` 与 `failure_code` 四个静态方法（以携带数据的 `success_data` 为例）：

```python
from utils.response_status import ResponseStatus

class ResponseResult:
    @staticmethod
    def success(message: str = "操作成功"):...

    @staticmethod
    def success_data(data,message: str = "操作成功"):
        return {
            "code": ResponseStatus.SUCCESS_CODE,
            "message": message,
            "data":data
        }

    @staticmethod
    def failure(message: str = "操作失败"):...

    @staticmethod
    def failure_code(message: str = "操作失败", code: int = ResponseStatus.FAILURE_CODE):...
```

**代码通俗拆解：**
- **核心定位**：它只做一件事——**帮视图拼装统一格式的 Python 字典（`dict`）**，保证所有接口返回给前端的字段名都叫 `code`、`message`、`data`（注意：它返回的还是普通字典，还没转成 JSON 字符串）。
- **`@staticmethod`（静态方法）**：表示这些方法不依赖类的实例属性，调用时无需先 `ResponseResult()` 创建对象，直接写 `ResponseResult.success()` 即可，非常适合这种纯粹的工具类。
- **4 个方法的分工（代码中 `...` 为编辑器折叠部分）**：
  - `success(message="操作成功")`：返回 `{"code": 20000, "message": message}`（不带 `data`），用于**新增、修改、删除**成功时给前端一个操作提示；
  - `success_data(data, message="操作成功")`：比 `success` 多带一个 `"data": data`（可传单条字典或列表），用于**单条详情、全量列表、分页查询**等需要回传业务数据的场景；
  - `failure(message="操作失败")`：返回 `{"code": 110, "message": message}`，用于**常规业务失败**提示（例如名称重复）；
  - `failure_code(message="操作失败", code=110)`：允许**自定义错误状态码**（例如后续登录过期传 `401`、权限不足传 `403`），不传 `code` 时默认用 `110`。

3. **`utils/customer_utils.py`——JSON 请求解析与响应封装工具**

前端在新增、编辑、分页查询时，都会把参数以 JSON 字符串的形式放在请求体中发往后端；后端则需要将字典转成 JSON 响应或对 QuerySet 分页。`CustomerUtils` 目前封装了三个静态方法：

```python
import json
from django.http import HttpResponse
from django.core.paginator import Paginator
from utils.response_result import ResponseResult

class CustomerUtils:
    @staticmethod
    def response_json_data(data):
        json_data = json.dumps(data)
        return HttpResponse(json_data, content_type="application/json;charset=utf-8")

    @staticmethod
    def response_page_data(request, data):
        dict_param = CustomerUtils.get_params(request)
        size = dict_param.get('size', 5)
        page = dict_param.get('page', 1)

        paginator = Paginator(data, size)
        # 获取数据总条数
        total = paginator.count
        # 获取当前页数据  获取当前页对象
        current_page_obj = paginator.page(page)
        page_data = list(current_page_obj.object_list)

        page_result = ResponseResult.success_data({'total': total, 'table_data': page_data})

        return HttpResponse(json.dumps(page_result), content_type="application/json;charset=utf-8")

    @staticmethod
    def get_params(request):
        json_param = request.body.decode('utf-8')
        return json.loads(json_param)
```

**代码通俗拆解：**
- **核心定位**：专门负责前后端之间的**“JSON 转换”与“通用分页”**——把前端发来的 JSON 请求体拆成 Python 字典，或把后端的字典转成 JSON 响应发回给前端。
- **3 个方法逐个看**：
  - `get_params(request)`（**收数据：JSON 请求体 → Python 字典**）：
    前端发 `POST` / `PUT` 请求时，传过来的 JSON 存放在 `request.body` 中，类型是二进制字节（`bytes`）。这里先用 `.decode('utf-8')` 解码成普通字符串，再用 `json.loads(...)` 反序列化成 **Python 字典**，后续视图里就能直接用 `dict_param['id']` 取值了。
  - `response_json_data(data)`（**发数据：Python 字典 → JSON 响应**）：
    接收 `ResponseResult` 拼好的字典 `data`，先用 `json.dumps(data)` 转成 **JSON 格式字符串**，再包装进 Django 的 `HttpResponse` 中返回，同时通过 `content_type="application/json;charset=utf-8"` 告诉前端：“我返回的是 UTF-8 编码的 JSON 数据”。
  - `response_page_data(request, data)`（**通用分页一条龙**）：
    把所有模块都会用到的分页步骤浓缩到一起：
    1. **取分页参数**：调用上面的 `get_params(request)` 从请求体里拿到每页条数 `size`（没传默认 `5`）和页码 `page`（没传默认 `1`）；
    2. **执行分页切片**：用 Django 自带的 `Paginator(data, size)` 对查询集 `data` 分页——`paginator.count` 算出总条数 `total`，`paginator.page(page)` 取出当前这一页的对象，再用 `list(current_page_obj.object_list)` 把当前页数据转成普通列表（因为 Django 的 `QuerySet` 不能直接被 `json.dumps` 序列化）；
    3. **包装并返回**：用 `ResponseResult.success_data({'total': total, 'table_data': page_data})` 拼成前端表格和分页器约定的格式，最后 `json.dumps` 转成 JSON 响应返回。
- **两个工具类的配合关系**：在视图中通常会连起来写，例如 `CustomerUtils.response_json_data(ResponseResult.success_data(roles))`——**里层的 `ResponseResult` 负责搭好标准字典骨架，外层的 `CustomerUtils` 负责把它打包成 JSON HTTP 响应发给前端**。

> [!NOTE]
> 留意 `CustomerUtils` 中**有两处**调用了 `json.dumps(...)`：一处在 `response_json_data`，另一处在 `response_page_data`。这个细节会在后文处理 `datetime` 序列化报错时起到关键作用。

##### 1.2 部门接口设计回顾与系统管理（部门、角色、用户、JWT）后续路线

打开已经跑通前后端联调的 `dept/views.py`，可以看到借助 `CustomerUtils` 和 `ResponseResult`，原本冗长的分页和参数解析代码被大幅精简，比如 `dept_list` 和 `dept_page` 都只需两三行即可完成（同样先只读回顾）：

```
    # 查询部门列表
    def dept_list(self, request):
        depts = list(Department.objects.all().values("id", "dept_name", "address", "leader"))
        return CustomerUtils.response_json_data(ResponseResult.success_data(depts))

    # 部门分页查询
    def dept_page(self, request):
        depts = Department.objects.all().values("id", "dept_name", "address", "leader")
        return CustomerUtils.response_page_data(request, depts)
```

这里有一个此前留下的设计细节：在 `dept` 模块中，前端页面暂不需要展示 `create_time` 和 `update_time`，因此我们在 `.values("id", "dept_name", "address", "leader")` 里显式指定了只查非时间字段，以此**绕开**了时间字段无法被默认 `json.dumps` 序列化的问题。

回到前端系统管理菜单（`localhost:9528/#/system/...`）来看整体研发规划：

- **部门管理（`/#/system/dept`）**：已经完成列表分页、新增弹窗、编辑、删除与操作提示；
- **角色管理（`/#/system/role`）**：当前仅显示 `角色管理` 占位标题；
- **用户管理（`/#/system/user`）**：当前仅显示 `hello user` 占位文本。

为什么必须先把**部门管理**和**角色管理**都做好，再去开发**用户管理**与权限认证？

1. 在后续“用户管理”模块新增或编辑用户时，界面上需要通过下拉框绑定用户的**所属部门**和**所属角色**（分别依赖 `dept` 的 `list` 接口与 `role` 的 `list` 接口）；
2. 用户管理模块除了常规增删改查外，还会涉及**密码修改**（个人右上角菜单修改自己密码）与**密码重置**（管理员帮忘记密码的用户重置）、**账号状态停用/启用**（暂时禁止某用户登录）；
3. 当部门、角色、用户三张基础表与模块全部打通后，我们才能引入 **JWT** 完成登录认证，并把当前静态写死的左侧菜单改造成结合前端 `permission.js` 的**按角色动态路由菜单渲染**。

由于角色管理的业务结构（分页、列表、单条回显、新增、编辑、删除）与部门管理高度相似，我们先从**角色模块后端**写起，用 Apifox 测通接口后，再拷贝改造前端部门页面。

---

#### 二、创建 role 应用、配置路由与设计 Role 模型迁移实战（08:31 - 15:10）

##### 2.1 创建 role 应用并在 settings.py 与 urls.py 中注册路由

首先在 PyCharm 终端中进入后端项目根目录 `E:\PycharmProjects\python2617\django_vue_back2617`（激活虚拟环境 `(django_vue_back)`），使用 `startapp` 创建 `role` 应用：

```bash
python manage.py startapp role
```

应用创建完成后，打开全局配置文件 `django_vue_back2617/settings.py`，在 `INSTALLED_APPS` 中将 `"role"` 注册进去：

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
    "corsheaders",
    "role"
]
```

接着配置全局路由。为了方便 `urls.py` 导入视图类，我们先在 `role/views.py` 中建好空的视图类占位 `RolesView(View)`（先删掉无用的默认导入 `render`，继承 Django 的类视图 `View`）：

```python
from django.views import View

# Create your views here.
class RolesView(View):
    pass
```

然后打开 `django_vue_back2617/urls.py`，导入 `RolesView` 并新增 `"role/"` 路由映射：

```python
from django.urls import path
from dept.views import DeptView
from role.views import RolesView

urlpatterns = [
    path("dept/", DeptView.as_view()),
    path("role/", RolesView.as_view())
]
```

> [!WARNING]
> 在复制 `path("dept/", DeptView.as_view())` 这一行做修改时，千万别只改了路径 `"role/"` 却忘了把后面的 `DeptView` 改成 `RolesView`——否则请求 `/role/` 会直接路由到部门视图里，导致表字段不匹配报错。

##### 2.2 设计 Role 数据模型与踩坑排查（models.E014）

接下来打开 `role/models.py` 设计 `Role` 模型。字段规划如下：

- `role_zh`：角色中文名，使用 `CharField(max_length=255)`，因为 `VARCHAR` 属于可变长度存储，按实际字符占用空间，设大一点更稳妥；同时设置 `unique=True` 保证角色名唯一；
- `role_en`：角色英文标识（如 `user1`、`admin`、`super`），同样使用 `CharField(max_length=255, unique=True)`，用于后续权限标识判断；
- `mark`：角色备注说明，不需要唯一性约束，`CharField(max_length=255)`；
- `create_time`、`update_time`：创建时间（`auto_now_add=True`）与更新时间（`auto_now=True`）；
- `Meta` 元数据：指定数据表名 `db_table = 'role'`，并配置按主键倒序 `ordering`（新插入的角色排在最前面）。

我们在最初写 `ordering` 时，顺手写成了 `ordering = ("-id")`，结果在随后执行迁移命令时立刻触发了 Django 系统检查报错：

```
SystemCheckError: System check identified some issues:

ERRORS:
role.Role: (models.E014) 'ordering' must be a tuple or list (even if you want to order by only one field).
```

**原因解析与修复**：在 Python 中，圆括号内只有一个元素且**没有加逗号**时（`("-id")`），它并不是元组（`tuple`），而是一个普通的字符串（`str`）！如果要用单元素元组必须写成 `("-id",)`，或者直接写成更不易出错的列表形式 `["-id"]`。

把 `ordering` 改为 `["-id"]` 后，完整的 `role/models.py` 代码如下：

```python
from django.db import models

# Create your models here.
class Role(models.Model):
    role_zh = models.CharField(max_length=255, unique=True, verbose_name="角色名")
    role_en = models.CharField(max_length=255, unique=True, verbose_name="角色标识")
    mark = models.CharField(max_length=255, verbose_name="备注")

    create_time = models.DateTimeField(auto_now_add=True)
    update_time = models.DateTimeField(auto_now=True)

    class Meta:
        db_table = 'role'
        ordering = ["-id"]
```

##### 2.3 执行迁移并在 Navicat 中录入初始角色测试数据

修正 `ordering = ["-id"]` 后，在终端依次执行生成迁移文件与执行迁移命令：

```bash
python manage.py makemigrations role
python manage.py migrate role
```

终端正常输出如下（成功创建 `role` 表）：

```
(django_vue_back) E:\PycharmProjects\python2617\django_vue_back2617>python manage.py makemigrations role
Migrations for 'role':
  role\migrations\0001_initial.py
    + Create model Role

(django_vue_back) E:\PycharmProjects\python2617\django_vue_back2617>python manage.py migrate role
Operations to perform:
  Apply all migrations: role
Running migrations:
  Applying role.0001_initial... OK
```

打开 Navicat Premium，连接到 `kgc2617` 数据库下的 `role` 表，先手工录入 3 条模拟角色数据（同时补上 `create_time` 和 `update_time`），方便接下来的后端接口查询与分页测试：

| id | role_zh | role_en | mark | create_time | update_time |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 普通用户 | user1 | 普通权限 | 2026-12-14 08:45:19 | 2026-12-14 08:45:... |
| 2 | 管理员 | admin | 普通管理员 | 2026-12-14 08:45:42 | 2026-12-14 08:45:... |
| 3 | 超级管理员 | super | 超级管理员 | 2026-12-14 08:46:02 | 2026-12-14 08:46:... |

---

#### 三、编写 RolesView 角色全套 CRUD 与分页接口（15:11 - 26:40）

##### 3.1 基于 Django View 分发机制构建 RolesView 骨架与辅助查询方法

由于 `role` 模块和 `dept` 模块都要提供“单条查询（用于编辑回显）、全量列表（用于用户模块的下拉框渲染）、分页查询（用于管理表格展示）、新增、编辑、删除”这几个标准接口，因此我们直接参考 `dept/views.py` 的结构来改写 `role/views.py`。

1. **Class-Based View（CBV）分发原理**

`RolesView` 继承自 Django 的 `django.views.View`。当请求打到 `/role/` 时，`View.dispatch()` 会根据 HTTP 请求方法自动分发到对应的成员方法：
- `GET` 请求进入 `get(self, request)`，再通过 URL 查询参数 `action`（`one` / `list`）分发给 `role_one` 或 `role_list`；
- `POST` 请求进入 `post(self, request)`，通过 `action`（`add` / `page`）分发给新增逻辑或 `role_page`；
- `PUT` 请求进入 `put(self, request)` 执行修改；
- `DELETE` 请求进入 `delete(self, request)` 执行删除。

2. **与 `DeptView` 的核心区别：`.values()` 不再隐藏时间字段**

在 `dept/views.py` 里，我们用 `.values("id", "dept_name", "address", "leader")` 刻意排除了创建时间与更新时间；而在本节编写 `role_one`、`role_list` 与 `role_page` 时，我们直接使用无参的 `.values()` 查询全部字段（把 `create_time` 和 `update_time` 一并查出，供前端展示）。也正因为如此，稍后测试会暴露出时间序列化问题，促使我们在第 4 节彻底解决它。

另外注意 `role_list` 与 `role_page` 的类型差异：
- `role_list` 需要直接放进 `ResponseResult.success_data(roles)` 交给 `json.dumps`，而 `.values()` 返回的是 Django `QuerySet`，`json.dumps` 无法直接序列化 `QuerySet`，因此必须套一层 `list(...)`；
- `role_page` 把 `roles = Role.objects.all().values()` 直接传给 `CustomerUtils.response_page_data(request, roles)`，由工具内部先用 `Paginator` 切片当前页，再执行 `list(current_page_obj.object_list)`，这样能避免全表提前转成列表加载到内存。

##### 3.2 实现角色新增、编辑、删除与唯一约束重复拦截

在新增（`post` 中的 `action == 'add'`）和编辑（`put`）时，因为模型中 `role_zh` 和 `role_en` 都设置了 `unique=True`，如果提交重复的角色名或角色标识，数据库会抛出 `django.db.IntegrityError`。我们将其捕获后，通过 `ResponseResult.failure(message=...)` 返回清晰的业务提示给前端。

改写完成后的 `role/views.py` 完整代码如下：

```python
from django.db import IntegrityError
from django.views import View

from utils.customer_utils import CustomerUtils
from utils.response_result import ResponseResult
from .models import Role

# Create your views here.
class RolesView(View):
    def get(self, request):
        action = request.GET.get('action')
        if action == 'one':
            return self.role_one(request)
        elif action == 'list':
            return self.role_list(request)

    def post(self, request):
        action = request.GET.get('action')
        if action == 'add':
            # 新增数据   json
            dict_role = CustomerUtils.get_params(request)
            try:
                Role(**dict_role).save()
                return CustomerUtils.response_json_data(ResponseResult.success())
            except IntegrityError as e:
                return CustomerUtils.response_json_data(ResponseResult.failure(message="角色名或标识重复"))
        elif action == 'page':
            return self.role_page(request)

    def put(self, request):
        dict_param = CustomerUtils.get_params(request)
        try:
            Role.objects.filter(id=dict_param['id']).update(**dict_param)
            return CustomerUtils.response_json_data(ResponseResult.success())
        except IntegrityError as e:
            return CustomerUtils.response_json_data(ResponseResult.failure(message="角色名或标识重复"))

    def delete(self, request):
        id = request.GET.get('id')
        Role.objects.filter(id=id).delete()
        return CustomerUtils.response_json_data(ResponseResult.success())

    def role_one(self, request):
        id = request.GET.get('id')
        role = Role.objects.filter(id=id).values().first()
        return CustomerUtils.response_json_data(ResponseResult.success_data(role))

    def role_list(self, request):
        roles = list(Role.objects.all().values())
        return CustomerUtils.response_json_data(ResponseResult.success_data(roles))

    def role_page(self, request):
        roles = Role.objects.all().values()
        return CustomerUtils.response_page_data(request, roles)
```

> [!NOTE]
> 在实操演示中，`post` 方法的错误提示由于输入法手误敲成了 `"角色名会标识重复"`，而 `put` 方法写成了 `"角色名或标识重复"`。上面代码已按语义统一整理为 `"角色名或标识重复"`。

---

#### 四、Apifox 接口调试、datetime 序列化报错与 customizer 改造（26:41 - 42:40）

##### 4.1 Apifox 调试单条/列表查询触发 datetime JSON 序列化 TypeError

后端接口写完后，先不急着改前端页面，我们在终端启动 Django 开发服务器，直接用 **Apifox** 把接口测通：

```bash
python manage.py runserver
```

1. **测试单条查询**：在 Apifox 新建 HTTP 接口，方法选 `GET`，URL 为 `http://localhost:8000/role/`，在 Query Params 中勾选两个参数：`action = one`、`id = 1`。点击“发送”，返回 HTTP `500` 状态码，Preview 面板显示如下报错：

```
TypeError at /role/
Object of type datetime is not JSON serializable
Request Method: GET
Request URL: http://localhost:8000/role/?action=one&id=1
Django Version: 5.2.20
Exception Type: TypeError
Exception Value: Object of type datetime is not JSON serializable
```

2. **测试列表查询**：将 Query Params 改为 `action = list`（取消勾选 `id`），再次发送 `GET http://localhost:8000/role/?action=list`，同样触发 HTTP `500`：

```
TypeError at /role/
Object of type datetime is not JSON serializable
Request Method: GET
Request URL: http://localhost:8000/role/?action=list
Django Version: 5.2.20
Exception Type: TypeError
Exception Value: Object of type datetime is not JSON serializable
```

**原因深入分析**：Python 内置的 `json` 模块默认只能序列化 `dict`、`list`、`tuple`、`str`、`int`、`float`、`bool`、`None` 等基础数据类型。回顾我们之前遇到过的序列化报错演进：
- 直接返回 `QuerySet` 时：报错 `QuerySet` 不可序列化；
- 转成 `list(Model.objects.all())` 时：报错模型对象（如 `Department`）不可序列化；
- 调用 `.values()` 转成字典后，虽然外层容器和字典本身都能序列化，但因为这次查出了 `create_time` 和 `update_time`，它们的值在 Python 中是 `datetime` 对象，导致 `CustomerUtils.response_json_data` 内部的 `json.dumps(data)` 抛出 `TypeError`。

##### 4.2 在 utils/customer_utils.py 中实现 customer_default 自定义序列化器并复测

解决这个问题可以有两种思路：
- **方案 A（不推荐）**：在每个视图函数查询出结果后，自己手动取出 `create_time` 和 `update_time` 并调用 `.strftime(...)` 覆盖回字典——但项目后续有十几个模块，每次查时间都要手动处理，代码既繁琐又难以统一日期格式；
- **方案 B（采用）**：利用 `json.dumps(data, default=...)` 提供的 `default` 参数。当 `json.dumps` 遇到自己无法序列化的对象时，会自动把该对象传给 `default` 指定的回调函数处理。

如果我们在 `customer_default(obj)` 中去判断自定义模型类（比如 `isinstance(obj, Role)`、`isinstance(obj, User)`），每个模型都要写一遍判断规则；而保持视图层继续使用 `.values()` 转字典，只在 `customer_default` 中统一处理 `datetime` 等通用类型，就能一劳永逸解决全项目所有模块的时间字段序列化问题。

打开 `utils/customer_utils.py`：
1. 在顶部导入标准库 `from datetime import datetime`；
2. 定义全局函数 `customer_default(obj)`：判断 `isinstance(obj, datetime)`，将其格式化为 `'%Y-%m-%d'` 字符串；对于其它未定义处理规则的不可序列化类型，显式抛出 `TypeError(f'Type {type(obj)} not serializable')` 进行兜底提示（与 Python 原生 `json.dumps` 保持一致的异常契约）；
3. 在 `CustomerUtils.response_json_data(data)` 中传入 `default=customer_default`。

修改后的 `utils/customer_utils.py` 相关部分如下：

```python
import json
from datetime import datetime

from django.http import HttpResponse
from django.core.paginator import Paginator
from utils.response_result import ResponseResult

# 自定义序列化器
def customer_default(obj):
    if isinstance(obj, datetime):
        return obj.strftime('%Y-%m-%d')
    raise TypeError(f'Type {type(obj)} not serializable')

class CustomerUtils:
    @staticmethod
    def response_json_data(data):
        # 设置序列化方案 json无法实现数据序列化时 会自动调用默认的序列化器
        json_data = json.dumps(data, default=customer_default)
        return HttpResponse(json_data, content_type="application/json;charset=utf-8")
```

保存后回到 Apifox 复测：

1. **重新发送 `one` 查询**：
   - 小插曲：第一次点击发送时 `Params` 里忘了勾选 `id=1`，导致后端 `request.GET.get('id')` 拿到 `None`，`Role.objects.filter(id=None).values().first()` 返回 `None`，Apifox 收到 `"data": null`。
   - 勾选 `id=1` 后再次请求 `GET http://localhost:8000/role/?action=one&id=1`，返回 HTTP `200`：

```
{
    "code": 20000,
    "message": "操作成功",
    "data": {
        "id": 1,
        "role_zh": "普通用户",
        "role_en": "user1",
        "mark": "普通权限",
        "create_time": "2026-12-14",
        "update_time": "2026-12-14"
    }
}
```

2. **重新发送 `list` 查询**：请求 `GET http://localhost:8000/role/?action=list`，返回 HTTP `200`，3 条角色数据按 `Meta.ordering = ["-id"]` 倒序排列，且 `create_time` / `update_time` 均已成功转为 `"2026-12-14"`：

```
{
    "code": 20000,
    "message": "操作成功",
    "data": [
        {
            "id": 3,
            "role_zh": "超级管理员",
            "role_en": "super",
            "mark": "超级管理员",
            "create_time": "2026-12-14",
            "update_time": "2026-12-14"
        },
        ...
    ]
}
```

##### 4.3 分页接口二次触发 TypeError：补全 response_page_data 的 default 参数与分页验证

接下来测试分页查询接口：
- 在 Apifox 的 `Body -> JSON` 中填入 `{"page": 1, "size": 1}`；
- **注意操作细节**：如果此时只填了 Body，却忘了把请求方法从 `GET` 改成 `POST`、忘了把 `action` 从 `list` 改成 `page`，请求仍然会进入 `RolesView.get()` 返回全量列表。
- 将方法切为 `POST`、Query 参数改为 `action = page`，发送 `POST http://localhost:8000/role/?action=page`，结果再次报错 HTTP `500`：

```
TypeError at /role/
Object of type datetime is not JSON serializable
Request Method: POST
Request URL: http://localhost:8000/role/?action=page
Django Version: 5.2.20
Exception Type: TypeError
Exception Value: Object of type datetime is not JSON serializable
```

**原因定位**：查看 `utils/customer_utils.py` 发现，`response_page_data` 并没有复用 `response_json_data`，而是自己在最后单独写了 `HttpResponse(json.dumps(page_result), ...)`，所以刚才只改 `response_json_data` 时遗漏了这里！

我们在 `response_page_data` 的 `json.dumps` 调用中也补上 `default=customer_default`：

```python
    @staticmethod
    def response_page_data(request, data):
        dict_param = CustomerUtils.get_params(request)
        size = dict_param.get('size', 5)
        page = dict_param.get('page', 1)

        paginator = Paginator(data, size)
        # 获取数据总条数
        total = paginator.count
        # 获取当前页数据  获取当前页对象
        current_page_obj = paginator.page(page)
        page_data = list(current_page_obj.object_list)

        page_result = ResponseResult.success_data({'total': total, 'table_data': page_data})

        return HttpResponse(json.dumps(page_result,default=customer_default), content_type="application/json;charset=utf-8")
```

保存后在 Apifox 分 3 组参数依次验证 `POST http://localhost:8000/role/?action=page`：

1. **请求体 `{"page": 1, "size": 1}`**：返回 HTTP `200`，`"total": 3`，`"table_data"` 返回倒序第 1 条（`id: 3`）：

```
{
    "code": 20000,
    "message": "操作成功",
    "data": {
        "total": 3,
        "table_data": [
            {
                "id": 3,
                "role_zh": "超级管理员",
                "role_en": "super",
                "mark": "超级管理员",
                "create_time": "2026-12-14",
                "update_time": "2026-12-14"
            }
        ]
    }
}
```

2. **请求体 `{"page": 1, "size": 2}`**：返回 HTTP `200`，`"total": 3`，`"table_data"` 返回 2 条（`id: 3`、`id: 2`）。
3. **请求体 `{"page": 2, "size": 2}`**：返回 HTTP `200`，`"total": 3`，`"table_data"` 返回剩余的第 3 条（`id: 1`，`"普通用户"`）：

```
{
    "code": 20000,
    "message": "操作成功",
    "data": {
        "total": 3,
        "table_data": [
            {
                "id": 1,
                "role_zh": "普通用户",
                "role_en": "user1",
                "mark": "普通权限",
                "create_time": "2026-12-14",
                "update_time": "2026-12-14"
            }
        ]
    }
}
```

至此，角色模块后端的单条查询、全量列表、分页排序以及 `datetime` 序列化能力全部验证通过。

---

#### 五、角色管理前端骨架搭建、避坑速查与复习自测（42:41 - 44:14）

##### 5.1 复用部门前端模板搭建角色页初始骨架（42:41 - 44:14）

后端接口测通后，我们切换到前端项目 `vue_admin_2617`（WebStorm）。此前访问 `localhost:9528/#/system/role` 时，页面只渲染了一个占位组件 `src/views/role/index.vue`（只读查看原占位代码）：

```
<script>
export default {
  name: 'index'
}
</script>

<template>
  <h1>角色管理</h1>
</template>

<style scoped lang="scss">

</style>
```

由于角色页面的布局结构与部门页面（新增按钮、表格展示、编辑/删除操作列、分页器、弹窗表单）完全一致，我们直接打开 `src/views/dept/index.vue`，将其全部代码复制并覆盖粘贴到 `src/views/role/index.vue` 中，作为角色页的初始开发骨架（以下为粘贴进 `src/views/role/index.vue` 的核心结构片段）：

```html
<template>
  <div class="container">
    <div class="header">
      <el-button type="primary" plain size="small" @click="dialogFormVisible=true">新增</el-button>
    </div>
    <div class="table">
      <el-table
        :data="tableData"
        style="width: 100%"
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
        <!-- 后续还包含操作列、el-pagination 分页器及 el-dialog 弹窗，已随部门模板一并完整拷贝 -->
      </el-table>
    </div>
  </div>
</template>
```

在 `<script>` 部分目前保留着拷贝过来的部门接口导入（后续需要新建 `@/api/role` 并替换）：

```javascript
import {deptPage, deptAdd, deptOne, deptEdit, deptRemove} from '@/api/dept'
```

到本节结束时，我们已经完成了 `role/index.vue` 的骨架拷贝，接下来只需要在下一节将表格列、弹窗表单字段以及请求的 API 函数全部替换为角色模块对应内容即可完成前后端联调。

##### 5.2 本节常见避坑速查表

| 出现阶段 | 典型错误 / 现象 | 根因分析 | 正确排查与修复方式 |
| :--- | :--- | :--- | :--- |
| 模型定义 (`role/models.py`) | `makemigrations` 报 `SystemCheckError: (models.E014) 'ordering' must be a tuple or list` | 写成了 `ordering = ("-id")`，单元素圆括号缺少逗号，在 Python 中会被解析为 `str` 而非 `tuple` | 改为列表 `ordering = ["-id"]` 或带逗号的元组 `("-id",)` |
| 全局路由 (`urls.py`) | 复制 `dept/` 路由行后，访问 `/role/` 查出来的是部门数据 | 只修改了路径字符串 `"role/"`，忘记把视图类 `DeptView.as_view()` 改为 `RolesView.as_view()` | 确认导入 `from role.views import RolesView` 且路由指向 `RolesView.as_view()` |
| 接口测试 (`role_one` / `role_list`) | Apifox 返回 500，`TypeError: Object of type datetime is not JSON serializable` | `.values()` 未排除 `create_time` / `update_time`，原生 `json.dumps` 不支持 `datetime` 对象 | 在 `utils/customer_utils.py` 中定义 `customer_default(obj)` 并配置 `json.dumps(data, default=customer_default)` |
| 分页测试 (`role_page`) | `one` 与 `list` 已成功，但 `POST /role/?action=page` 依然报 `datetime` 序列化 `TypeError` | `CustomerUtils.response_page_data` 内部单独调用了 `json.dumps(page_result)`，没有复用 `response_json_data` | 在 `response_page_data` 的 `json.dumps(page_result, default=customer_default)` 中同样传入 `default` 参数 |
| Apifox 参数调试 | `action=one` 返回 `"data": null`；或传分页 JSON 却返回全量列表 | 忘记勾选 `id` 参数导致 `id=None`；或改了 JSON Body 却忘了把请求方法从 `GET` 改成 `POST`、把 `action` 改成 `page` | 发送前核对 HTTP 方法、Query Params 勾选状态与 `action` 值是否和视图分发逻辑匹配 |
| 重复数据校验 (`post` / `put`) | 新增或修改重复 `role_zh` / `role_en` 时直接 500 崩溃，或提示文案有别字 | 模型设置了 `unique=True`，未捕获 `django.db.IntegrityError` | 用 `try ... except IntegrityError` 捕获并返回 `ResponseResult.failure(message="角色名或标识重复")` |

##### 5.3 复习自测题

1. **问**：在 Django 模型的 `class Meta` 中，如果想按 `id` 倒序排列，为什么 `ordering = ("-id")` 会报错 `models.E014`，而 `ordering = ["-id"]` 不会？
   <details>
   <summary>点击查看答案</summary>
   因为在 Python 语法中，小括号只表示分组优先级，<code>("-id")</code> 本质上是字符串 <code>str</code>，而不是单元素元组；Django 要求 <code>ordering</code> 必须是列表或元组，因此应写成 <code>["-id"]</code> 或带尾逗号的 <code>("-id",)</code>。
   </details>

2. **问**：为什么在 `dept/views.py` 中同样调用了 `CustomerUtils.response_json_data`，当时没有遇到 `datetime` 序列化报错，而 `role/views.py` 一上来就报错？
   <details>
   <summary>点击查看答案</summary>
   因为 <code>dept/views.py</code> 的 <code>.values("id", "dept_name", "address", "leader")</code> 显式只查了字符串和整型字段，跳过了时间字段；而 <code>role/views.py</code> 使用了无参 <code>.values()</code>，把模型中的 <code>create_time</code> 与 <code>update_time</code>（类型为 <code>datetime</code>）一并查出，触发了原生 <code>json.dumps</code> 的 <code>TypeError</code>。
   </details>

3. **问**：`json.dumps(data, default=customer_default)` 中的 `default` 参数在什么时机触发？为什么要在 `customer_default` 末尾加上 `raise TypeError(...)`？
   <details>
   <summary>点击查看答案</summary>
   只有当 <code>json.dumps</code> 遇到它原生无法序列化的类型时，才会调用 <code>default</code> 函数。末尾保留 <code>raise TypeError(f'Type {type(obj)} not serializable')</code> 可以防止传入除了 <code>datetime</code> 之外的其它不支持类型时函数默认返回 <code>None</code> 而掩盖问题。
   </details>

4. **问**：为什么在 `role_list` 中我们写的是 `list(Role.objects.all().values())`，而在 `role_page` 中却直接把 `Role.objects.all().values()` 传给了 `CustomerUtils.response_page_data`？
   <details>
   <summary>点击查看答案</summary>
   因为 <code>.values()</code> 返回的是惰性的 <code>QuerySet</code>，<code>json.dumps</code> 无法直接序列化它，所以 <code>role_list</code> 需要用 <code>list(...)</code> 转为列表；而 <code>response_page_data</code> 内部会先使用 <code>Paginator(data, size)</code> 对 <code>QuerySet</code> 分页（执行数据库层面的 <code>LIMIT/OFFSET</code> 切片），最后再通过 <code>list(current_page_obj.object_list)</code> 只把当前页数据转为列表，避免一次性把整张表加载进内存。
   </details>

5. **问**：为什么在为 `response_json_data` 添加了 `default=customer_default` 之后，测试分页接口 `POST /role/?action=page` 时依然报同样的 `TypeError`？
   <details>
   <summary>点击查看答案</summary>
   因为 <code>CustomerUtils.response_page_data</code> 内部在构建完 <code>page_result</code> 后，直接调用了 <code>HttpResponse(json.dumps(page_result), ...)</code>，并没有通过 <code>response_json_data</code> 返回，因此也必须同步为这处 <code>json.dumps</code> 传入 <code>default=customer_default</code>。
   </details>
