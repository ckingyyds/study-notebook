# 12月09日 第2节：CBV 接口测试与全局统一 JSON 响应工具类封装详解

> **课程日期**：2026年12月09日（第 2 节）  
> **对应录屏**：`20261209_142608.mp4`（时长 `44分21秒`，分辨率 `1920×1080`）  
> **所属项目**：`django_vue_back2617`（运行环境：Conda `django_vue_back` / Python 3.10.20 / Django 5.2.20 / PyMySQL 1.2.4）  
> **阅读说明**：本笔记严格**按照课堂时间线从上到下**推进，每个模块将**原理讲解、代码演进、建库排错与紧邻避坑要点**融为一体，顺着读即可完整复现整堂课的思路与代码结构。

### 课堂从上到下推进脉络

| 视频时段 | 课堂模块 | 核心主线 |
| :--- | :--- | :--- |
| `00:00 – 07:05` | **一、CBV 测试响应、建库排错与 Apifox 联调** | 编写四方法测试响应、解决 `Unknown database 'kgc2617'`、Apifox 联调并剖析未报 403 CSRF 的原因 |
| `07:05 – 14:35` | **二、确立统一 JSON 响应契约与 `ResponseStatus`** | 定义 `{code, message, data}` 规范，新建 `utils` 包及状态码常量类 `response_status.py` |
| `14:35 – 25:33` | **三、Python 四种方法辨析与 `ResponseResult`** | 对比实例/类/静态/抽象方法并选用 `@staticmethod`，完成 `response_result.py` 四大静态方法 |
| `25:33 – 32:10` | **四、`DeptView` 接入 `ResponseResult` 联调** | 模拟单对象与 3 条列表数据 + `json.dumps`，让 Apifox 响应格式校验通过并引出二次封装需求 |
| `32:10 – 38:45` | **五、抽离 `CustomerUtils` 并精简视图终版** | 编写 `utils/customer_utils.py` 收口序列化与响应头，精简 `DeptView` 并定型全目录与调用流 |
| `38:45 – 44:21` | **六、架构升华：高内聚、低耦合与一处修改全局生效** | 演示修改 `SUCCESS_CODE` 同步全局效果，提炼 AI 编程时代的工程架构竞争力 |
| 课后复盘 | **七、实操避坑速查与复习自测清单** | 汇总全节常见报错与 5 道带参考要点的自测题 |

---

## 一、CBV 四种请求方式初始实现、建库排错与 Apifox 联调（`00:00 - 07:05`）

### 1.1 承接单路径路由并编写 `DeptView` 四方法测试响应（`00:00 - 03:15`）

第 1 节已经在全局路由 `django_vue_back2617/urls.py` 中配置了单路径挂载（不再使用 `dept/urls.py` + `include`）：

```python
# django_vue_back2617/urls.py
from django.urls import path
from dept.views import DeptView

urlpatterns = [
    # CBV 类视图必须通过 .as_view() 转为可调用视图函数，路由匹配后按请求方式自动分发
    path("dept/", DeptView.as_view())
]
```

当客户端请求到达 `/dept/` 时，Django 父类 `View` 会根据 HTTP 请求方式（Method），自动调用 `DeptView` 中对应小写名的方法：
- `GET` → `get(self, request)`（对应查询业务）
- `POST` → `post(self, request)`（对应新增业务）
- `PUT` → `put(self, request)`（对应修改业务）
- `DELETE` → `delete(self, request)`（对应删除业务）

> **课堂留白思考**：一个 `DeptView` 中只有一个 `get` 方法，如果日后既要“查询部门列表”，又要“按 ID 查询单个部门详情（用于编辑回显）”，只靠无参 `GET /dept/` 就无法区分了——这个冲突问题会在第 3 节重点通过参数二次分发解决。

为了先验证路由分发是否畅通，老师把第 1 节的 `pass` 占位骨架改写为返回纯文本测试响应的 **阶段一（初始 CBV 测试版）** 代码（注意 `"invoke GET method"` 中 `GET` 为大写，其余 `post`、`put`、`delete` 为小写）：

```python
# dept/views.py（阶段一：初始 CBV 测试版）
from django.views import View
from django.http import HttpResponse

# Create your views here.  部门业务处理  列表  新增  删除 修改


class DeptView(View):
    """当前视图一旦被匹配，会根据请求方式，自动调用对应的方法"""

    def get(self, request):
        return HttpResponse("invoke GET method", content_type="application/json;charset=utf-8")

    def post(self, request):
        return HttpResponse("invoke post method", content_type="application/json;charset=utf-8")

    def put(self, request):
        return HttpResponse("invoke put method", content_type="application/json;charset=utf-8")

    def delete(self, request):
        return HttpResponse("invoke delete method", content_type="application/json;charset=utf-8")
```

### 1.2 启动报 `Unknown database 'kgc2617'` 与 Navicat 建库排错（`03:15 - 05:05`）

写好测试视图后，在 PyCharm 终端执行 `python manage.py runserver` 启动服务，控制台立即报错：

```text
django.db.utils.OperationalError: (1049, "Unknown database 'kgc2617'")
```

- **原因分析**：第 1 节虽然在 `settings.py` 配置了 MySQL 引擎与库名 `kgc2617`、并在 `__init__.py` 注入了 `pymysql.install_as_MySQLdb()`，但 MySQL 服务器中还没有真正建立 `kgc2617` 这个库。**切记：Django ORM 只负责在库里迁移建表，不会自动执行 `CREATE DATABASE` 建库。**
- **解决步骤**：打开桌面工具 **Navicat Premium** → 展开连接 **`Ai2617`** → 右键“新建数据库...” → 数据库名填入 **`kgc2617`** → 字符集选择 UTF-8 系列（输入 `utf` 选定）点击确定 → 回到终端重启 `python manage.py runserver`，顺利启动在 `8000` 端口。

### 1.3 Apifox 四种 HTTP 请求测试与未报 403 CSRF 解析（`05:05 - 07:05`）

服务跑通后，老师打开接口测试工具 **Apifox**（项目标签 **`django_web_api`**，环境前置 URL 设为 `http://localhost:8000`），向路径 `/dept/` 依次发送 `GET`、`POST`、`PUT`、`DELETE` 四种请求：

- **分发展示验证**：Response Body `Preview` 面板依次返回 `invoke GET method`、`invoke post method`、`invoke put method`、`invoke delete method`，HTTP 状态码全部为 `200`，说明 CBV 按请求方式分发完全跑通。
- **细节观察（为什么 Apifox 右侧校验报错？）**：虽然 `HttpResponse` 声明了 `content_type="application/json;charset=utf-8"`，但返回的 `"invoke GET method"` 只是普通文本而非合法 JSON，因此 Apifox 右侧“校验响应”亮起红叉提示：`返回的数据格式应当是 JSON`。
- **关键疑问解答：为何 `POST` / `PUT` / `DELETE` 没有触发 Django 403 CSRF 拦截？**
  - Django 默认开启 `django.middleware.csrf.CsrfViewMiddleware`，当外部工具或前端发来 `POST`/`PUT`/`DELETE` 请求但未携带 CSRF Token 时，通常会直接返回 `403 Forbidden`。
  - 这里一次通过的**直接原因**，是第 1 节对 `django_vue_back2617/settings.py` 进行纯后端“瘦身”时，**已经将 `MIDDLEWARE` 列表（含 `"django.middleware.csrf.CsrfViewMiddleware"`）整体注释**。前后端分离项目本就不再依赖服务端 Cookie/Session 的 CSRF 防护，而是改用 Token / JWT 中间件完成鉴权。

---

## 二、确立全局统一 JSON 响应契约与状态码常量类 `ResponseStatus`（`07:05 - 14:35`）

### 2.1 统一 JSON 响应格式约定

为了消除上面“返回非 JSON 字符串”的问题，同时满足前端表格/组件库（如 MUI Table / Element UI）对稳定数据结构的期待，前后端必须预先约定全局统一的 JSON 响应体契约：

```json
{
    "code": 200,  #业务状态码
    "message": "操作成功",   #提示信息
    "data": [      #返回数据
        {"id": 1, "username": "user1", "email": "user1@139.com"}
    ]
}
```

如果直接在每个视图函数里手写数字（如 `code: 200`、`code: 110`）和字典拼接，一旦日后联调状态码修改或键名，修改成本会成倍暴涨。

### 2.2 在根目录新建 `utils` 包并编写 `utils/response_status.py`

老师在项目根目录下新建全局通用工具包 **`utils`**，首先创建状态码管理文件 `utils/response_status.py`：

- **常量命名规范**：Python 没有 `const` 关键字修饰不可变常量，行业通用规范是定义在类内、使用**全大写字母 + 下划线**命名的类属性（如 `SUCCESS_CODE`、`FAILURE_CODE`）来表示常量。

```python
# utils/response_status.py
"""
@Author : 合肥一元数智科技有限公司
@Date : 2026/12/9 14:38
@Description : 响应业务状态码
"""


class ResponseStatus:
    # 成功状态码
    SUCCESS_CODE = 200
    # 失败状态码
    FAILURE_CODE = 110
```

> **像素核对备注**：状态码类名确认为 `ResponseStatus`，成功常量 `SUCCESS_CODE = 200`、失败常量 `FAILURE_CODE = 110`（注：课堂 `40:02` 演示全局同步修改时曾临时改为 `1`，`43:46` 已恢复为 `200`）。

---

## 三、Python 类中四种方法辨析与统一响应结果类 `ResponseResult`（`14:35 - 25:33`）

### 3.1 为什么工具方法必须加 `@staticmethod`？（Python 四种方法对比）

在紧接着创建 `utils/response_result.py` 编写 `ResponseResult.success` 方法时（`18:10 – 20:10`），老师停下来重点剖析了一个高频基础问题：**为什么不能直接把类方法括号里的 `self` 删掉，而必须加上 `@staticmethod`？**

1. **不能用普通实例方法的原因**：普通方法默认绑定实例对象 `self`。但响应格式组装既不读取实例属性 `self.xxx`，也不读取类属性 `cls.xxx`。如果保留 `self`，每次使用都要多此一举先创建对象 `ResponseResult().success()`，浪费内存；如果直接删去 `self` 却不加装饰器，不仅触发 PyCharm 警告（`Usually first parameter of a method is named 'self'`），而且一旦实例化调用也会因 Python 自动传入 `self` 报错 `TypeError`。
2. **为什么选 `@staticmethod` 而不是 `@classmethod`**：`@classmethod` 必须接收第一个参数 `cls`（类本身），适合用于操作类属性或做工厂构造器；而纯函数式工具完全独立于类和实例状态，用 `@staticmethod` 既无需传 `self`/`cls`，也能直接通过 `类名.方法名(...)` 调用，语义最纯粹。
3. **关于 `@abstractmethod` 的特别提醒**：抽象方法使用 `abc` 模块的 `@abstractmethod` 装饰器修饰，**必须在继承了抽象基类（`ABC`）的抽象类中才具备强制子类重写的约束作用**；若在普通 Python 类中加上 `@abstractmethod`，运行时没有任何意义，也起不到约束作用。

| 方法类型     | 装饰器               | 首参约定         | 是否依赖实例/类     | 常见调用方式         | 典型适用场景                                                                       |
| :------- | :---------------- | :----------- | :----------- | :------------- | :--------------------------------------------------------------------------- |
| **实例方法** | 无（默认）             | `self`（实例对象） | 依赖实例状态       | `obj.method()` | 需读取或修改对象自身属性（如视图 `get(self, request)`）                                       |
| **类方法**  | `@classmethod`    | `cls`（类对象）   | 依赖类本身        | `Cls.method()` | 操作类属性、多态工厂方法（如 `from_dict` 构造器）                                              |
| **静态方法** | `@staticmethod`   | 无强制首参        | 均不依赖         | `Cls.method()` | **工具类封装**（如 `ResponseResult.success()`、`CustomerUtils.response_json_data()`） |
| **抽象方法** | `@abstractmethod` | 通常为 `self`   | 依赖抽象基类 `ABC` | 子类重写后调用        | 规范接口契约；**仅在继承 `ABC` 的抽象类中生效，普通类中无效**                                         |

### 3.2 编写 `utils/response_result.py` 四个核心静态方法

理清方法类型后，老师导入 `ResponseStatus`，在 `ResponseResult` 中设计了覆盖全场景的 4 个静态方法（注意 `success_data` 的第一个参数 `data` 刻意不限类型注解，以同时兼容单条 `dict` 和列表 `list`）：

```python
# utils/response_result.py
"""
@Author : 合肥一元数智科技有限公司
@Date : 2026/12/9 14:41
@Description : 统一响应结果
"""
from utils.response_status import ResponseStatus


class ResponseResult:
    @staticmethod
    def success(message: str = "操作成功"):
        # 仅返回状态码与提示信息，适合新增/修改/删除等不需要回传数据的成功操作
        return {
            "code": ResponseStatus.SUCCESS_CODE,
            "message": message
        }

    @staticmethod
    def success_data(data,message: str = "操作成功"):
        # 携带业务数据返回（data 可为单条字典或列表），适合列表/详情查询场景
        return {
            "code": ResponseStatus.SUCCESS_CODE,
            "message": message,
            "data":data
        }

    @staticmethod
    def failure(message: str = "操作失败"):
        # 常规业务失败提示，状态码固定引用全局 FAILURE_CODE（110）
        return {
            "code": ResponseStatus.FAILURE_CODE,
            "message": message
        }

    @staticmethod
    def failure_code(message: str = "操作失败", code: int = ResponseStatus.FAILURE_CODE):
        # 支持自定义错误状态码（如 401 未认证、403 无权限），未传 code 时默认回退到 110
        return {
            "code": code,
            "message": message
        }
```

> **四个方法选型速查**：
> - `success(message="操作成功")` → 新增、修改、删除成功响应（无需 `data`）；
> - `success_data(data, message="操作成功")` → 单条详情（传字典）或表格列表（传列表）查询成功响应；
> - `failure(message="操作失败")` → 常规业务执行失败响应（固定码 `110`）；
> - `failure_code(message="操作失败", code=110)` → 登录失效 `401`、无权限 `403` 等需前端拦截跳转的特殊错误码响应。

---

## 四、`DeptView` 接入 `ResponseResult` 与模拟列表数据联调（`25:33 - 32:10`）

工具类写完后，立刻回到 `dept/views.py` 进行接入联调（**阶段二：接入 `ResponseResult` 与手动 `json.dumps` 过渡版**）：
1. 顶部先写了一段 JSON 响应格式规范注释；
2. `get` 方法中先模拟单条字典 `user = {"id": 1, "username": "user1", "email": "user1@139.com"}` 测试，随后扩写为 **3 条用户对象的列表**（贴合前端表格所需的数组格式）；
3. 通过 `ResponseResult.success_data(user)` 生成标准字典，再调用 Python 内置 `json.dumps(result)` 转为 JSON 字符串传给 `HttpResponse`。

```python
# dept/views.py（阶段二：接入 ResponseResult 与手动 json.dumps 过渡版）
from django.views import View
from django.http import HttpResponse

# Create your views here.  部门业务处理  列表  新增  删除 修改
"""
json
{
    "code":"3", 业务状态码   1   2  3  200
    "message":"",  提示信息
    "data":[] 返回数据
}
"""
from utils.response_result import ResponseResult
import json


class DeptView(View):
    """当前视图一旦被匹配，会根据请求方式，自动调用对应的方法"""

    def get(self, request):
        user = [
            {
                "id": 1,
                "username": "user1",
                "email": "user1@139.com",
            },
            {
                "id": 2,
                "username": "user1",
                "email": "user1@139.com",
            }, {
                "id": 3,
                "username": "user1",
                "email": "user1@139.com",
            }

        ]
        # 获取统一响应结果
        result = ResponseResult.success_data(user)
        json_res = json.dumps(result)

        return HttpResponse(json_res, content_type="application/json;charset=utf-8")

    def post(self, request):
        return HttpResponse("invoke post method", content_type="application/json;charset=utf-8")

    def put(self, request):
        return HttpResponse("invoke put method", content_type="application/json;charset=utf-8")

    def delete(self, request):
        return HttpResponse("invoke delete method", content_type="application/json;charset=utf-8")
```

- **联调结果与新痛点发现**：在 Apifox 再次发送 `GET http://localhost:8000/dept/`，不仅返回了标准的 `{code: 200, message: "操作成功", data: [...]}` JSON，右侧响应校验也从红叉变成了绿色的 `✓ 通过`！但老师随即指出：**如果每个视图接口末尾都要手写 `import json`、`json.dumps(result)` 和 `HttpResponse(..., content_type="application/json;charset=utf-8")`，依然存在大量重复样板代码**——于是马上进行下一步抽取！

---

## 五、二次抽离自定义工具类 `CustomerUtils` 并精简视图（`32:10 - 38:45`）

### 5.1 新建 `utils/customer_utils.py` 封装 JSON 响应输出

为了把“序列化 + 包装 `HttpResponse` + 声明编码响应头”彻底收口，老师在 `utils/` 下新建 `customer_utils.py`（注意看注释里的未来规划：后续加密、Token、统一获取请求参数也会陆续放进这个类）：

```python
# utils/customer_utils.py
"""
@Author : 合肥一元数智科技有限公司
@Date : 2026/12/9 14:59
@Description : 用户自定义工具类   加密  token  获取请求参数

"""
import json
from django.http import HttpResponse


class CustomerUtils:
    @staticmethod
    def response_json_data(data):
        # 将 Python 字典/列表序列化为 JSON 字符串（此处使用默认 ensure_ascii=True）
        json_data = json.dumps(data)
        # 包装为 HttpResponse，显式声明响应类型为 JSON 及 UTF-8 编码
        return HttpResponse(json_data, content_type="application/json;charset=utf-8")
```

> **两个核对与编码细节**：
> 1. **命名像素核对**：实际文件名是 **`utils/customer_utils.py`**，类名是 **`CustomerUtils`**（非语音误听的 `CustomUtils`）；
> 2. **关于 `ensure_ascii`**：课堂原版代码中调用的是 `json.dumps(data)`，未传 `ensure_ascii=False`，因此 HTTP 原始报文里的 `"操作成功"` 会以 `\u64cd\u4f5c\u6210\u529f` Unicode 转义形式传输，Apifox Pretty 视图与前端 `JSON.parse()` 均可正常显示中文；若希望调试 Raw 报文也直接可读中文，工程上可按需补充 `ensure_ascii=False`。

### 5.2 `dept/views.py` 终版精简与工程全貌

引入 `CustomerUtils` 后，`dept/views.py` 删掉不再需要的 `import json`，将 `get` 方法结尾压缩为极其干净的两行（**阶段三：本节终版**，`post`/`put`/`delete` 暂保留测试字符串待下节接真实数据库）：

```python
# dept/views.py（阶段三：使用 CustomerUtils 简化终版）
from django.views import View
from django.http import HttpResponse

# Create your views here.  部门业务处理  列表  新增  删除 修改
"""
json
{
    "code":"3", 业务状态码   1   2  3  200
    "message":"",  提示信息
    "data":[] 返回数据
}
"""
from utils.response_result import ResponseResult
from utils.customer_utils import CustomerUtils


class DeptView(View):
    """当前视图一旦被匹配，会根据请求方式，自动调用对应的方法"""

    def get(self, request):
        user = [
            {
                "id": 1,
                "username": "user1",
                "email": "user1@139.com",
            },
            {
                "id": 2,
                "username": "user1",
                "email": "user1@139.com",
            }, {
                "id": 3,
                "username": "user1",
                "email": "user1@139.com",
            }

        ]
        result = ResponseResult.success_data(user)
        return CustomerUtils.response_json_data(result)

    def post(self, request):
        return HttpResponse("invoke post method", content_type="application/json;charset=utf-8")

    def put(self, request):
        return HttpResponse("invoke put method", content_type="application/json;charset=utf-8")

    def delete(self, request):
        return HttpResponse("invoke delete method", content_type="application/json;charset=utf-8")
```

#### `DeptView.get` 三阶段演进对比与当前目录/调用全貌

| 演进阶段 | 核心实现方式 | 优点 | 缺点 / 局限 |
| :--- | :--- | :--- | :--- |
| **V1 测试版** | `HttpResponse("invoke GET method", content_type=...)` | 快速验证 CBV 路由分发是否打通 | 返回纯文本非合法 JSON，Apifox 校验报错 |
| **V2 过渡版** | `ResponseResult.success_data(user)` + `json.dumps` + `HttpResponse` | 返回合法且格式统一的 JSON 数据 | 每个视图都要重复导入 `json` 并手写序列化 |
| **V3 终版** | `CustomerUtils.response_json_data(ResponseResult.success_data(user))` | 视图极度精简，序列化与响应头全局一处维护 | 需提前搭建并规范团队共用 `utils` 工具包 |

```text
django_vue_back2617/
├── dept/                                # 部门业务应用模块
│   ├── migrations/
│   ├── __init__.py
│   ├── apps.py
│   ├── models.py                        # 部门数据模型（第 3 节设计并迁移）
│   └── views.py                         # 部门业务视图（已完成 V3 统一 JSON 封装）
├── django_vue_back2617/                 # 全局配置目录
│   ├── __init__.py                      # pymysql.install_as_MySQLdb()
│   ├── asgi.py
│   ├── settings.py                      # 已注释自带 APP 与 MIDDLEWARE（含 CsrfViewMiddleware）
│   ├── urls.py                          # path("dept/", DeptView.as_view())
│   └── wsgi.py
├── utils/                               # 【本节新增】全局通用工具包
│   ├── __init__.py
│   ├── customer_utils.py                # CustomerUtils（统一 JSON HttpResponse 封装）
│   ├── response_result.py               # ResponseResult（统一响应结果字典封装）
│   └── response_status.py               # ResponseStatus（业务状态码常量）
├── db.sqlite3
└── manage.py
```

```mermaid
flowchart LR
    A["Apifox / 前端客户端<br/>GET http://localhost:8000/dept/"] --> B["urls.py<br/>path('dept/', DeptView.as_view())"]
    B --> C["DeptView.get(self, request)<br/>组装业务数据 user"]
    C --> D["ResponseResult.success_data(user)"]
    E["ResponseStatus<br/>SUCCESS_CODE = 200<br/>FAILURE_CODE = 110"] -.->|"提供全局状态码"| D
    D -->|"返回 {code, message, data}"| F["CustomerUtils.response_json_data(result)"]
    F --> G["json.dumps(data) +<br/>HttpResponse(..., content_type='application/json;charset=utf-8')"]
    G --> A
```

---

## 六、架构思想升华：高内聚、低耦合与“一处修改、全局生效”（`38:45 - 44:21`）

课堂尾声，老师现场演示了一个效果检验架构抽取的价值：**打开 `utils/response_status.py`，将 `SUCCESS_CODE` 从 `200` 临时改成 `1`**，再回 Apifox 发送请求，所有接口返回的 `code` 瞬间全部同步变成 `1`（演示完在 `43:46` 恢复为 `200`）。

老师由此提炼出比代码本身更重要的三层软件工程架构思想：

1. **消除状态码与结构耦合（一处修改、全局生效）**
   - 如果没有抽取 `ResponseStatus` 与 `ResponseResult`，开发者 A 写 `code: 1`、B 写 `2`、C 写 `3`，一旦前端约定成功码是 `200` 或把键名 `"message"` 改为 `"msg"`，就要全项目逐个视图搜改，极易遗漏扯皮。
   - 完成封装后，改状态码只需改 `ResponseStatus`，改响应字段名只需改 `ResponseResult`，改序列化编码只需改 `CustomerUtils`，所有业务视图一行代码不用动！
2. **高内聚、低耦合的四层职责划分**
   - `dept/views.py` → 内聚**业务数据组装**；
   - `utils/response_result.py` → 内聚**标准响应结构工厂**；
   - `utils/customer_utils.py` → 内聚**JSON 序列化与 HTTP 传输包装**；
   - `utils/response_status.py` → 内聚**全局状态码常量配置**。
3. **AI 编程时代的开发者核心竞争力**：语法和工具类本身都可以由 AI 快速生成，但只有理解“如何分层解耦、消除硬编码与重复代码、保障全局可维护性”的工程架构师，才能看穿 AI 代码里的耦合隐患并做出正确设计决策。

---

## 七、本节实操避坑速查与复习自测清单

### 7.1 常见报错与避坑指南

| 现象 / 报错信息 | 常见原因 | 解决方案与避坑要点 |
| :--- | :--- | :--- |
| `OperationalError: (1049, "Unknown database 'kgc2617'")` | `settings.py` 配好了 MySQL 库名，但数据库服务中未建库 | 在 Navicat 等客户端手动新建同名库 `kgc2617` 并选定 UTF-8 字符集 |
| Apifox 提示 `返回的数据格式应当是 JSON` | 虽设置 `content_type="application/json;charset=utf-8"`，但响应体是普通字符串而非 JSON | 必须先用 `json.dumps()` 将字典/列表序列化后再传入 `HttpResponse` |
| 发送 `POST`/`PUT`/`DELETE` 报 `403 Forbidden (CSRF verification failed)` | 未关闭 `CsrfViewMiddleware` 中间件且未在请求中携带 CSRF Token | 前后端分离使用 Token 鉴权时，在 `settings.py` 注释 `CsrfViewMiddleware` |
| 响应体返回字典导致格式化异常或报错 | 直接把 `ResponseResult` 返回的字典塞给 `HttpResponse`，未做 JSON 序列化 | 统一通过 `CustomerUtils.response_json_data(result)` 完成序列化与返回 |
| `Method Not Allowed (405)` 或路由 404 | `urls.py` 忘记写 `.as_view()`，或类视图中未定义对应的 `get`/`post`/`put`/`delete` 方法 | 路由绑定必须为 `DeptView.as_view()`，并确保实现了客户端发出的对应 HTTP 方法 |
| 自定义类方法不写 `self` 且未加 `@staticmethod` | 工具方法误按普通实例方法定义，PyCharm 警告且实例调用报错 `TypeError` | 不依赖类与实例状态的工具函数统一加上 `@staticmethod` |

### 7.2 课后复习自测（5 问）

1. **【排错基础】为什么配置好 `settings.py` 和 PyMySQL 后运行 `python manage.py runserver` 依然报错 `Unknown database 'kgc2617'`？Django 会自动建库吗？**
   - *参考要点*：Django ORM 只负责迁移建表（`makemigrations`/`migrate`），不会自动创建数据库本身；需要在 MySQL（如通过 Navicat）预先创建名为 `kgc2617` 的数据库并配置 UTF-8 系列字符集。
2. **【调试机制】在 Apifox 测试 `http://localhost:8000/dept/` 的 `POST`、`PUT`、`DELETE` 请求时，为何没有遇到 Django 默认的 403 CSRF 防护拦截？**
   - *参考要点*：因为在第 1 节对 `django_vue_back2617/settings.py` 瘦身时，已将 `MIDDLEWARE` 中的 `"django.middleware.csrf.CsrfViewMiddleware"` 注释；前后端分离项目一般改用自定义 Token 中间件鉴权。
3. **【方法选型】`ResponseResult` 中的四个方法为什么都用 `@staticmethod` 装饰？如果换成 `@classmethod` 或不加任何装饰器并省略 `self` 会怎样？在普通类中加 `@abstractmethod` 有约束效果吗？**
   - *参考要点*：纯工具转换既不访问实例属性也不依赖类状态，用 `@staticmethod` 最简洁；不加装饰器且不写 `self` 会导致实例调用报 `TypeError` 及 IDE 警告；`@abstractmethod` 只有在继承了 `ABC` 的抽象类中才起强制重写约束，普通类中无效。
4. **【接口设计】既然已经有了 `failure` 方法，为什么还要设计 `failure_code` 方法？`success_data` 中的 `data` 参数为什么不写死类型注解（如 `: list`）？**
   - *参考要点*：常规业务失败统一用 `110`，但权限/认证类失败（如 `401`、`403`）需返回特定状态码供前端拦截跳转，因此需要支持传入自定义 `code` 且默认值为 `ResponseStatus.FAILURE_CODE`；而 `data` 既可能返回单个字典（详情）也可能返回列表（表格数据），不限制类型通用性更强。
5. **【架构思维】如果前端联调要求把所有接口的成功状态码由 `200` 改为 `20000`，同时把响应字段 `"message"` 改为 `"msg"`，在本节封装完成的项目里只需改哪里？体现了什么设计思想？**
   - *参考要点*：只需分别修改 `utils/response_status.py` 中的 `SUCCESS_CODE = 20000` 以及 `utils/response_result.py` 中的 `"msg"` 键名即可，所有 `DeptView` 等业务代码零修改，体现**高内聚、低耦合、一处修改全局生效**的可维护架构思想。
