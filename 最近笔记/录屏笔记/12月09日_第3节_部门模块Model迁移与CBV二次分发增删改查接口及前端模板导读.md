# 12月09日 第3节：部门模块 Model 迁移、CBV 二次分发增删改查接口及前端模板导读

> **课程日期**：2026年12月09日（第 3 节）  
> **对应录屏**：`20261209_153139.mp4`（时长 `51分14秒`，分辨率 `1920×1080`）  
> **后端项目**：`django_vue_back2617`（Django 5.2.20） | **前端模板项目**：`vue_admin_2617`（基于 `vue-admin-template`）  
> **阅读说明**：本笔记严格**按照课堂时间线从上到下**推进，每个模块将**原理剖析、课堂源码、实时踩坑报错与解决方案**融合呈现，顺着读即可完整复现从模型建表到全套 CRUD 联调及前端模板启动的完整过程。

### 课堂从上到下推进脉络

| 视频时段 | 课堂模块 | 核心主线 |
| :--- | :--- | :--- |
| `00:00 – 05:20` | **一、`Department` 模型定义、迁移与测试数据** | 编写 `dept/models.py`，注册 `"dept"`，`makemigrations`/`migrate`，Navicat 录入初始数据 |
| `05:20 – 15:40` | **二、`View.dispatch()` 剖析与 `action` 二次分发** | 解决同用 `GET` 查单条与查列表冲突，查看 `dispatch()` 源码并编写 `action=one/list` 初版查询 |
| `15:40 – 28:45` | **三、Apifox 实测连踩 4 大经典报错逐一攻克** | 现场排查 `QuerySet`、`date`、`None`、`Department` 四大异常，彻底打通 `GET` 查列表与查单条 |
| `28:45 – 40:15` | **四、`POST` 字典解包、抽 `get_params` 与 `PUT`/`DELETE`** | 封装 `CustomerUtils.get_params(request)` 解析 JSON 请求体，配合 `**` 解包完成增删改全代码 |
| `40:15 – 45:10` | **五、Apifox 全流程 CRUD 测试闭环与解耦总结** | 完成增→查列表→改→查单条→删→查列表 6 步闭环，总结纯 JSON 前后端彻底解耦 |
| `45:10 – 51:14` | **六、前端开源后台模板选型与启动导读** | 对比花裤衩 `vue-element-admin` 与 `vue-admin-template`，查 `package.json` 用 `npm run dev` 启动 |
| 课后复盘 | **七、课后复习自测清单** | 5 道核心复习题与对应参考要点 |

---

## 一、部门模型 `Department` 定义、应用注册与数据库迁移（`00:00 - 05:20`）

### 1.1 前情回顾与编写 `dept/models.py`（`00:00 - 03:25`）

课堂开篇先用 1 分钟回顾第 2 节抽离的全局 `utils` 工具类：`ResponseStatus`（维护状态码）、`ResponseResult`（统一 `{code, message, data}` 字典格式）以及 `utils/customer_utils.py` 中的 `CustomerUtils.response_json_data(data)`。有了响应封装和 MySQL 持久层环境后，现在正式设计部门表模型 `Department`：

```python
# dept/models.py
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

> **设计细节提醒**：由于前后端分离不再使用 Django 后端自动表单验证渲染，字段里的 `verbose_name` 可按需省略以保持精简；但后面测试列表中如果查出 `created_time` 和 `updated_time`（`DateField` 类型），会触发 JSON 序列化踩坑——在第三部分会重点遇到并解决。

### 1.2 注册 `"dept"` 应用、执行迁移与初始化测试数据（`03:25 - 05:20`）

1. **在全局 `django_vue_back2617/settings.py` 中注册 `"dept"`**：第 1 节“瘦身”时注释掉了自带的 6 个应用，现在要把业务模块 `"dept"` 加进去，否则 `makemigrations` 找不到它：

```python
# django_vue_back2617/settings.py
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

2. **在终端执行指定模块迁移命令**：

```powershell
# 为 dept 应用生成迁移文件（生成 dept\migrations\0001_initial.py，+ Create model Department）
python manage.py makemigrations dept

# 执行 dept 应用的数据库迁移（Applying dept.0001_initial... OK）
python manage.py migrate dept
```

3. **在 Navicat Premium 录入两条测试数据**（`kgc2617` 库 `department` 表）：
   - 第 1 条：`id = 1`，`dept_name = '市场部'`，`address = '安徽合肥'`，`leader = '李经理'`，`created_time = '2026-12-09'`，`updated_time = '2026-12-09'`
   - 第 2 条：`id = 2`，`dept_name = '研发部'`，`address = '安徽合肥'`，`leader = '王经理'`，`created_time = '2026-12-09'`，`updated_time = '2026-12-09'`

---

## 二、探查 Django `View.dispatch()` 源码，设计基于 `action` 的二次分发（`05:20 - 15:40`）

### 2.1 业务冲突引出（`05:20 - 08:00`）

回到 `dept/views.py` 准备对接真实数据库时，老师立即提出一个 CBV 必遇的业务冲突：
- 同一个 `GET /dept/` 请求，在业务中却至少有两个场景：
  1. **按 ID 查询单条部门**（点击“编辑”按钮时需要做表单数据回显）；
  2. **查询全部部门列表**（渲染表格或供用户管理页面“部门下拉选择框”动态加载）。
- 同样地，日后 `POST` 既要承担“新增部门”，为了方便传递筛选/分页参数，也可能用 `POST` 做“分页条件查询”。一个 `get()` 方法怎么同时干两件事？

### 2.2 查看 `django/views/generic/base.py` 中的 `View.dispatch()` 源码（`08:00 - 09:50`）

为了寻找灵感，老师点开 `View` 基类源码（`django/views/generic/base.py`），定位到核心的 **`dispatch` 分发方法**：

```python
# Django 内置源码：django/views/generic/base.py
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

**底层机制拆解**：请求进入 `as_view()` 包装函数后，最先执行的就是 `dispatch()`：它先将 `request.method` 转为小写（`'get'`、`'post'` 等），判断是否在 `self.http_method_names` 白名单内；若存在，就用反射 `getattr` 找到当前类上的同名方法并 **`return handler(request, *args, **kwargs)`** 交由它处理！

### 2.3 受 `dispatch()` 启发：设计 `?action=...` 二次分发与初版查询逻辑（`09:50 - 15:40`）

既然 `View` 能根据 `request.method` 做一次分发，我们完全可以在 `DeptView.get()` 内部**根据查询参数 `action` 做二次分发**：
- 查单条部门：`GET http://localhost:8000/dept/?action=one&id=1` → 转发给 `self.dept_one(request)`
- 查全部列表：`GET http://localhost:8000/dept/?action=list` → 转发给 `self.dept_list(request)`

课堂上先写出了如下**初版排查前的草稿逻辑**（故意留有接下来实测时会依次暴露的几个典型问题，便于实战排错教学）：

```python
# dept/views.py（15:40 实测报错前的初版查询写法——含待排查隐患，勿直接抄用！）
from .models import Department

class DeptView(View):
    # dept/?action=one   dept/?action=list
    def get(self, request):
        action = request.GET.get('action')
        if action == 'one':
            self.dept_one(request)     # 隐患 3：只调用未 return！
        elif action == 'list':
            self.dept_list(request)    # 隐患 3：只调用未 return！

    def dept_one(self, request):
        id = request.GET.get('id')
        dept = Department.objects.get(id=id)   # 隐患 4：返回模型实例，无法 JSON 序列化
        return CustomerUtils.response_json_data(ResponseResult.success_data(dept))

    def dept_list(self, request):
        depts = Department.objects.all()       # 隐患 1 & 2：返回 QuerySet，且含 DateField 日期字段
        return CustomerUtils.response_json_data(ResponseResult.success_data(depts))
```

---

## 三、Apifox 实测与连环踩坑 4 大经典报错逐一攻克（`15:40 - 28:45`）

写完初版查询代码后，老师打开 Apifox 发起测试，现场演示了后端开发中最经典的一连串 JSON 序列化与返回值报错。按课堂排错的先后顺序记录如下：

### 错误 1：`Object of type QuerySet is not JSON serializable`
- **触发测试**：Apifox 发送 `GET http://localhost:8000/dept/?action=list`。
- **屏幕报错原文**：`TypeError: Object of type QuerySet is not JSON serializable`
- **原因剖析**：Django ORM 的 `Department.objects.all()` 和紧接着尝试改写的 `Department.objects.all().values()` 返回值都是 Django 特有的 **`QuerySet`** 查询集对象，Python 内置的 `json.dumps()` 无法直接对其序列化。
- **修复步骤**：先用 `.values()` 将内部元素转为字典，再在外层用 Python 原生 **`list(...)`** 强转为原生列表：`list(Department.objects.all().values())`。

### 错误 2：`Object of type date is not JSON serializable`
- **触发测试**：转为 `list(Department.objects.all().values())` 后再次请求 `?action=list`。
- **屏幕报错原文**：`TypeError: Object of type date is not JSON serializable`
- **原因剖析**：不传参的 `.values()` 会把整张表所有列都查出来，其中包括模型中 `DateField` 类型的 `created_time` 和 `updated_time`（Python 中的 `datetime.date` 对象），`json.dumps()` 默认编码器不支持直接序列化日期时间对象。
- **课堂修复方案**：前端表格暂不展示这两个时间字段时，直接在 `.values(...)` 中**显式指定需要序列化的字段**，避开时间字段即可；若将来确实要返回日期给前端，可采用自定义 JSON 序列化器处理。
  ```python
  depts = list(Department.objects.all().values("id", "dept_name", "address", "leader"))
  ```

### 错误 3：`The view dept.views.view didn't return an HttpResponse object. It returned None instead.`
- **触发测试**：排除日期字段后再次请求 `?action=list`。
- **屏幕报错原文**：`ValueError: The view dept.views.view didn't return an HttpResponse object. It returned None instead.`
- **原因剖析**：报错里的 `dept.views.view` 指的就是 `DeptView.as_view()` 内部生成的闭包视图函数。在 `DeptView.get()` 分发分支里虽然调用了 `self.dept_list(request)`，但**漏写了 `return`**——子方法把 `HttpResponse` 返回给了 `get()` 的内部却无人接收，`get()` 默认返回了 `None`！
- **课堂修复方案**：在 `get()` 的两个分发分支补全 `return`：
  ```python
  if action == 'one':
      return self.dept_one(request)
  elif action == 'list':
      return self.dept_list(request)
  ```
- **验证结果**：再次发送 `GET http://localhost:8000/dept/?action=list`，Apifox `Pretty` 面板成功返回标准 JSON，查出 `id=2` 研发部与 `id=1` 市场部两条记录！

### 错误 4：`Object of type Department is not JSON serializable`
- **触发测试**：列表查通后，测试单条查询 `GET http://localhost:8000/dept/?action=one&id=1`。
- **屏幕报错原文**：`TypeError: Object of type Department is not JSON serializable`
- **原因剖析**：`dept_one` 里写的 `Department.objects.get(id=id)` 返回的是单个 **`Department` 模型实例对象**（同样既不是字典，又包含 `date` 字段），`json.dumps()` 同样无法序列化。
- **课堂修复方案**：改用 `.filter(id=id)` 配合 `.values(...)` 只拿指定字段的字典集合，再用 `.first()` 直接取出第一条字典（`dict`，不存在时为 `None`）：
  ```python
  dept = Department.objects.filter(id=id).values("id", "dept_name", "address", "leader").first()
  ```
- **验证结果**：重新点击发送，成功拿到 `id=1` 市场部的单条 JSON 数据。

### 课堂实测 4 大报错原委与修复对照表

| 报错序号 | HTTP 状态与类型 | 屏幕报错原文（逐字核对） | 触发代码 | 根本原因 | 课堂修复方案 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **错误 1** | `500` `TypeError` | `Object of type QuerySet is not JSON serializable` | `.all()` 及仅加 `.values()` | 返回值是 `QuerySet` 对象，`json.dumps()` 不支持 | 链式 `.values(...)` 后套 `list(...)` 转原生列表 |
| **错误 2** | `500` `TypeError` | `Object of type date is not JSON serializable` | `.values()` 未传字段名 | 查出了 `DateField` 对应的 `datetime.date` 对象 | `.values("id", "dept_name", "address", "leader")` 按需排除日期字段（或自定义序列化器） |
| **错误 3** | `500` `ValueError` | `The view dept.views.view didn't return an HttpResponse object. It returned None instead.` | `get()` 中只调子方法漏写 `return` | 外层 `get()` 未将子方法的 `HttpResponse` 继续 `return` 出去，默认返回 `None` | 补全 `return self.dept_one(request)` 与 `return self.dept_list(request)` |
| **错误 4** | `500` `TypeError` | `Object of type Department is not JSON serializable` | `Department.objects.get(id=id)` | `.get()` 返回 `Department` 模型实例对象 | 改用 `Department.objects.filter(id=id).values("id", "dept_name", "address", "leader").first()` 直接拿字典 |

---

## 四、实现 `POST` 新增、抽取 `CustomerUtils.get_params` 与补全 `PUT` / `DELETE`（`28:45 - 40:15`）

### 4.1 解析 JSON 请求体与 `**dict_dept` 字典解包实现 `POST` 新增（`28:45 - 35:05`）

1. **为什么不用 `request.POST.get(...)` 接参？**
   - 前端 `axios` 发送 `POST` / `PUT` 请求时，默认会把 JS 对象序列化成 `application/json` 放到 HTTP 请求体（Body）中，而不是传统 HTML 表单的 `form-data`。
   - 因此后端必须先用 `request.body` 读取原始二进制请求体，通过 `.decode('utf-8')` 解码为 JSON 字符串，再用 `json.loads(...)` 反序列化为 Python 字典 `dict_dept`。
2. **课堂测试通后再简化入库：`**` 字典解包对比**：
   - 先在 Apifox Body (JSON) 传入部门字段确认后端 `print(dict_dept)` 收到字典后，老师重点对比了两种写入数据库写法（二者完全等价）：
   - **传统逐字段取值与传递**：
     ```python
     dept_name = dict_dept['dept_name']
     address = dict_dept['address']
     leader = dict_dept['leader']
     Department(dept_name=dept_name, address=address, leader=leader).save()
     ```
   - **`**` 字典关键字解包写法（课堂采用）**：
     ```python
     Department(**dict_dept).save()
     ```
   - **前提与注意点**：`**dict_dept` 会自动把字典的 Key 和 Value 展开为 `dept_name=..., address=..., leader=...` 传给模型构造函数，前提是**前端传来的 JSON Key 名称必须与 `Department` 模型字段名严格一致**（当前演示暂未额外做重复名称校验与冗余字段过滤）。

### 4.2 抽离 `CustomerUtils.get_params(request)` 工具方法（`35:05 - 37:55`）

写完 `post()` 紧接着要写 `put()` 修改时，发现同样需要写一遍 `json.loads(request.body.decode('utf-8'))`。秉持第 2 节的高内聚低耦合原则，老师立刻将这三步抽离到 `utils/customer_utils.py` 新增静态方法 `get_params(request)`，供全项目所有需要接收 JSON 请求体的模块复用：

```python
# utils/customer_utils.py（本节更新完整版）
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

### 4.3 完成 `PUT` 修改、`DELETE` 删除与 `dept/views.py` 最终完整版（`37:55 - 40:15`）

- **`put(self, request)`**：调用 `CustomerUtils.get_params(request)` 拿到含 `id` 与待修改字段的字典 `dict_param`，通过 `Department.objects.filter(id=dict_param['id']).update(**dict_param)` 完成更新并返回 `ResponseResult.success()`；
- **`delete(self, request)`**：删除只需主键值，直接从查询参数读取 `id = request.GET.get('id')`，调用 `Department.objects.filter(id=id).delete()` 删除并返回 `ResponseResult.success()`。

至此，**`dept/views.py` 最终完整版原版代码**成型如下：

```python
# dept/views.py（本节最终完整版）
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

> **代码小清理提示**：文件顶部的 `from django.http import HttpResponse`、`import json`、`from utils import customer_utils` 是课堂前半段逐步调试留下的历史导入，重构走 `CustomerUtils` 后已无直接引用，平时整理自己代码时可根据 PyCharm 灰显提示删除。

#### CBV 二次分发与部门 CRUD 请求处理全流程图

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

## 五、Apifox 全流程 CRUD 测试闭环与前后端彻底解耦总结（`40:15 - 45:10`）

1. **课堂完整 6 步实测验证闭环**：
   - **Step 1（POST 新增）**：`POST http://localhost:8000/dept/`，Body (JSON) 提交 `{"dept_name": "市场2部", "address": "安徽合肥", "leader": "李经理"}` → 返回 `{"code": 200, "message": "操作成功"}`；
   - **Step 2（GET 列表检查）**：`GET http://localhost:8000/dept/?action=list` → 返回 `id` 为 `3、2、1` 的 3 条数据，验证模型 `ordering = ['-id']` 倒序排列生效；
   - **Step 3（PUT 修改）**：`PUT http://localhost:8000/dept/`，Body (JSON) 提交 `{"id": 3, "dept_name": "市场3部", "address": "安徽合肥", "leader": "王经理"}` → 返回 `200` 成功；
   - **Step 4（GET 单条检查）**：`GET http://localhost:8000/dept/?action=one&id=3` → 返回更新后的 `"市场3部"` 与 `"王经理"`；
   - **Step 5（DELETE 删除）**：`DELETE http://localhost:8000/dept/?id=3`（删除只按 `id` 处理，无需传 `action`）→ 返回 `200` 成功；
   - **Step 6（GET 列表复查）**：再次请求 `GET http://localhost:8000/dept/?action=list` → `id=3` 已被删除，恢复为 `id=2` 研发部与 `id=1` 市场部。

2. **前后端彻底解耦的核心总结**：
   - 回看最终版 `DeptView`，里面已经**彻底找不到 `render()`、`redirect()`、HTML 模板和 `session` 耦合逻辑**；
   - 后端只专心监听 HTTP 请求、操作 MySQL 并返回标准化 JSON；前端是渲染成表格还是图表、新增成功后怎么刷新或跳转页面，全部交给前端自治；
   - 无论客户端是 PC 浏览器 Vue、微信小程序还是移动端 App，只要能发 HTTP 请求并解析 JSON，都能无缝复用这一套后端接口，真正实现**多端适配**。

---

## 六、前端开源后台模板选型与启动导读（`45:10 - 51:14`）

后端部门模块基础接口写完后，接下来准备对接前端后台界面。课堂没有从零搭建全局框架，而是引入了业内非常经典的开源 Vue + Element UI 模板：

1. **开源作者与文档资料**：
   - 在 Gitee / GitHub 搜索博主 **花裤衩（`@panjiachen`）**（`https://gitee.com/panjiachen`、`https://github.com/PanJiaChen`）；
   - 作者配套了详尽的 **“手摸手，带你用 vue 撸后台”** 系列博客（系列一 基础篇、系列二 登录权限篇、系列三 实战篇、系列四 `vueAdmin` 极简后台基础模板篇、`vue component` 封装篇），是看懂项目目录与权限路由的最佳一手参考资料。

2. **两个推荐仓库对比与本项目选型**：

| 对比维度 | `vue-element-admin` | `vue-admin-template`（本项目选用） |
| :--- | :--- | :--- |
| **项目定位** | 企业级完整后台前端解决方案（大而全） | 极简的 Vue Admin 管理后台基础骨架 |
| **内置特性** | 基于 Vue + Element UI，含 i18n 国际化、动态路由、大量复杂图表/富文本示例等 | 仅保留 Element UI、axios、iconfont、permission control、lint 等必要基础架构 |
| **Gitee 热度**（录屏时截图） | Star 6828 / Fork 2406 | Star 2833 / Fork 1237 |
| **适用场景** | 需要直接参考重度复杂后台示例的大型项目 | 教学实战与中小型前后端分离项目二次开发（按需填充业务菜单与页面） |

3. **拉取模板后如何确定启动命令（关键习惯）**：
   - 老师展示了改造微调后的本地前端模板工程 **`vue_admin_2617`**，特别提醒：**拿到陌生的前端项目不要凭记忆盲敲 `npm run serve`**，一定要打开根目录的 **`package.json`** 查看 **`"scripts"`** 字段！

```json
// vue_admin_2617/package.json 核心脚本片段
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

   - 因为 `"scripts"` 中启动脚本的键名是 **`"dev"`**，所以必须执行：
     ```powershell
     npm run dev
     ```
   - 启动后浏览器访问 `http://localhost:9528/#/login`（标题“合肥一元数智”，点击登录跳转 `http://localhost:9528/#/dashboard` 首页，左侧“系统管理”菜单下已预置“用户管理”、“角色管理”、“部门管理”基础路由），后续课程将在此模板上进行前后端真正对接与分页开发。

---

## 七、课后复习自测清单（5 问）

1. **Django CBV 分发原理与二次分发**：请口述 `View.dispatch()` 如何将一条 HTTP 请求分发给 `get()`、`post()` 等方法；当 `GET` 请求需要同时承担“查单条详情”和“查全部列表”两个职责时，本节是如何借鉴 `dispatch()` 思想解决的？
   - *参考要点*：`dispatch()` 将 `request.method` 转小写并与 `http_method_names` 校验，再通过 `getattr(self, ...)` 反射定位同名处理器并 `return` 其结果；同理，我们在 `get()` 中读取查询参数 `request.GET.get('action')`，按 `one` 与 `list` 分别转发并 `return` 给 `self.dept_one(request)` 和 `self.dept_list(request)`。
2. **ORM 查询结果的数据类型与 JSON 序列化**：请分别说出 `Department.objects.all()`、`Department.objects.all().values()`、`Department.objects.get(id=id)`、`Department.objects.filter(id=id).values(...).first()` 各自返回的数据类型，并说明前三种为什么在传入 `json.dumps()` 时会报错。
   - *参考要点*：前两者返回 `QuerySet`（需用 `list()` 强转，且不传参的 `.values()` 会带上不支持序列化的 `DateField` 日期字段），`.get()` 返回 `Department` 模型实例；第四种先按字段筛选排除日期再用 `.first()` 直接拿到原生 `dict`（或 `None`），可直接序列化。
3. **视图函数返回值链条**：为什么在 `DeptView.get()` 中漏写 `return` 会导致 Django 报错 `The view dept.views.view didn't return an HttpResponse object. It returned None instead.`？其中的 `view` 指的是什么？
   - *参考要点*：`dept.views.view` 是 `DeptView.as_view()` 内部构造并返回给路由的包装函数名；在 `get()` 中只调用子方法而未加 `return`，会导致 `get()` 默认返回 `None`，进而不满足 Django 视图必须返回 `HttpResponse` 对象的校验要求。
4. **JSON 请求体接参与解包技巧**：为什么前端 `axios` 发送的 `POST`/`PUT` 数据要封装 `CustomerUtils.get_params(request)` 来读取？使用 `Department(**dict_dept).save()` 与 `.update(**dict_param)` 时必须满足什么约定？
   - *参考要点*：`axios` 默认发送 `application/json` 请求体，需通过 `request.body.decode('utf-8')` + `json.loads(...)` 解析为字典；`**` 关键字解包要求前端提交的 JSON Key 名称必须与 `Department` 模型字段名严格一致。
5. **前端工程启动习惯**：拉取基于 `vue-admin-template` 改造的 `vue_admin_2617` 后，应查看哪个文件的哪个字段来确定本地启动命令？为什么不能盲敲 `npm run serve`？
   - *参考要点*：查看根目录 `package.json` 中的 `"scripts"` 配置块；因为每个项目定义的脚本别名可能不同（本项目为 `"dev": "vue-cli-service serve"`），故应执行 `npm run dev`。
