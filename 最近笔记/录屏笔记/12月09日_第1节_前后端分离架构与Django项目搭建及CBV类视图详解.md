# 12月09日 第1节：前后端分离架构与 Django 项目搭建及 CBV 类视图详解

> **课程日期**：2026年12月09日  
> **对应录屏**：`20261209_133117.mp4`（时长：`44分40秒`，分辨率：`1920×1080`）  
> **阅读说明**：本笔记严格**按照课堂时间线从上到下**推进，每个模块将**原理讲解、实操命令、原版代码与紧邻避坑要点**融为一体，顺着读即可完整复现整节课的思路与实操步骤。

### 课堂从上到下推进脉络

| 视频时段 | 课堂模块 | 核心主线 |
| :--- | :--- | :--- |
| `00:00 - 15:30` | **一、架构演进：单体 MVT vs 前后端分离** | 从旧项目 `django_web_2617` 痛点出发，拆解分离架构通信、多端、协作与 JWT 认证 |
| `15:30 - 27:30` | **二、创建分离项目与纯净 Conda 虚拟环境** | 确定重构模块，新建 `django_vue_back2617`，切换 `django_vue_back` 并安装 Django |
| `27:30 - 33:40` | **三、`settings.py` 瘦身与 MySQL 集成** | 先 `runserver` 冒烟，再裁剪内置应用/中间件/模板并集成 `PyMySQL` 连接 `kgc2617` |
| `33:40 - 35:30` | **四、创建 `dept` 模块与工程目录清理** | `startapp dept` 并安全清理 `admin.py`、`tests.py`，定型纯后端目录结构 |
| `35:30 - 44:40` | **五、CBV 类视图与 RESTful 单路径分发** | 剖析 `View` 源码，编写 `DeptView` 类骨架并挂载 `path("dept/", DeptView.as_view())` |
| 课后复盘 | **六、实操避坑汇总与自测清单** | 浓缩全节高频报错与 5 道复习自测要点 |

---

## 一、架构演进：为什么从单体 MVT 转向“前后端分离”（`00:00 - 15:30`）

### 1.1 课堂切入：回顾旧单体项目 `django_web_2617` 的耦合现状

课堂开篇先打开之前开发的传统单体项目 `django_web_2617`（位于 `E:\PycharmProjects\python2617\python_web_2617\django_web_2617`），查看 `web_app/views.py` 中部门列表与新增视图的写法：

```python
# 原单体项目 django_web_2617/web_app/views.py（课堂开篇展示的 FBV + 模板强耦合写法）
def dept_list(request):
    # [dict....]  查询部门列表数据
    departments = Department.objects.all().values()
    # 转发数据到 部门列表主页面
    return render(request, template_name="dept/index.html", context={"departments": departments})


def dept_add(request):
    # 判定请求方式 GET POST
    method = request.method
    if method == 'POST':
        # 新增数据
        dept_name = request.POST.get('dept_name')
        address = request.POST.get('address')
        leader = request.POST.get('leader')
        try:
            # 持久化
            dept = Department(name=dept_name, address=address, leader=leader)
            dept.save()
            # 响应结果给前端浏览器 主页
            return redirect(reverse("dept_list"))
        except IntegrityError as e:
            print(e)
            return render(request, template_name="dept/add.html", context={"error": "部门名称重复", ...})
```

可以看到：在传统 MVT 单体项目里，视图末尾返回的是 `render(...)` 或 `redirect(reverse(...))`，后端必须直接把数据库结果拼装进 `templates/` 下的 HTML 页面返回给浏览器，业务逻辑与页面渲染死死绑在一起。

### 1.2 课堂架构对比图（板书还原）

```mermaid
flowchart LR
    subgraph MVT["传统单体架构 (如 django_web_2617)"]
        direction TB
        B1["仅 PC 端浏览器"] -->|"表单/页面请求 + Cookie"| D1["Django 后端 (Views)"]
        D1 -->|"Session 校验 + ORM 查询"| DB1[("数据库")]
        D1 -->|"render/redirect 耦合模板"| T1["templates/*.html + static/"]
        T1 -->|"返回完整渲染后的 HTML 页面"| B1
    end

    subgraph SEP["前后端分离架构 (本节新建 django_vue_back2617)"]
        direction TB
        C1["PC 端 (Vue + Element UI + Axios)"]
        C2["小程序 / 移动端 App"]
        C1 -->|"HTTP 异步请求 + JWT Token (Header)"| D2["Django 纯后端接口 (CBV)"]
        C2 -->|"HTTP 请求 + JWT Token"| D2
        D2 -->|"PyMySQL + ORM 操作"| DB2[("MySQL (kgc2617)")]
        D2 -->|"仅返回 JSON: {code, msg, data}"| C1
        D2 -->|"仅返回 JSON: {code, msg, data}"| C2
    end
```

### 1.3 四大核心维度深入拆解

老师围绕“Vue + Element UI + Axios 前端”与“Django 纯接口后端”的分离模式，从以下四个工程维度展开剖析：

1. **耦合性与数据交互格式（模板耦合 → 纯 JSON 数据接口）**
   - **单体 MVT**：前端 `static/` 静态资源、`templates/` 页面与后端 `views.py` 全部混在一个工程中，后端拿到静态页面后还必须深入修改 HTML 嵌套模板语法（如 `{% if departments ... %}`）。
   - **前后端分离**：后端彻底剥离页面，既不写 HTML，也不用 `render` / `redirect`。前端通过 **Axios** 发起异步 HTTP 请求，后端仅专注业务逻辑与持久层操作，通过 `HttpResponse(..., content_type="application/json")` 统一返回 **JSON** 数据。
   - **为什么选 JSON 而不是 XML**：早期跨语言数据交换曾用 XML，但标签嵌套繁琐且体积臃肿；JSON 作为轻量级文本数据交换格式，天然独立于编程语言（JavaScript、Python、Java 等都能直接解析），已成为行业标准。
   - **接口响应契约的重要性**：前端 Element UI 表格（如 `tableData`）能否顺利展示，依赖前后端事先严格约定的响应格式（如 `{code, msg, data}`）及业务状态码 `code`（例如约定成功返回 `1` 还是 `2`，全组必须统一，不可前后矛盾）。

2. **终端适配能力（仅限 PC 端 → 多端通用一套后端）**
   - 单体项目中一旦写出 `return render(request, "dept/index.html", ...)`，就将服务死锁在了“PC 浏览器 HTML 页面”这一单一终端上。
   - 分离后，同一套 Django 接口输出标准化 JSON 数据，可以同时适配 **PC 端 Vue 网页、微信小程序和移动端原生 App**，真正实现“一套后端支撑多端”。

3. **团队协作与开发周期（串行等待 → 基于文档并行开发）**
   - 单体模式下存在严重串行等待：前端画好静态页面交给后端改造；或者后端写好了部门查询，但前端页面没写完时后端就无法完成 `render` 联调与展示。
   - 分离模式下，前后端先联合敲定接口文档（URL、参数、JSON 返回格式）：前端可用静态/Mock 数据独立开发界面并提前打包，后端独立写好并测试接口，最后联调即可，大幅缩短周期。

4. **部署架构权衡与会话认证演进（同服 + Cookie/Session → 独立部署 + JWT Token）**
   - **独立部署与运维代价**：单体前后端必须部署在同一台服务器；分离后前端构建为纯静态产物，可独立部署在 **Nginx / Tomcat / Docker** 中，后端只需准备 Python 运行环境独立部署。**代价**：拆分后需要维护多台服务器或容器，运维复杂度与团队协作规范成本相对上升。
   - **为什么放弃 Cookie/Session 改用 JWT Token**：`Cookie` 本质上是**浏览器端**为了实现会话保持提供的机制，传统 `Cookie + Session` 认证一旦遇到微信小程序、原生 App 等无浏览器 Cookie 机制的客户端就会失效。因此前后端分离普遍引入无状态的 **JWT（JSON Web Token）**：用户登录成功后由后端签发 Token，客户端后续每次请求主动携带 Token，后端统一解析验证身份。

### 1.4 本部分小结：单体应用（MVT） vs 前后端分离对比表

| 对比维度 | 传统单体应用（MVT） | 前后端分离架构 |
| :--- | :--- | :--- |
| **响应载体与视图返回值** | `render()` / `redirect()`，返回渲染后的完整 HTML 页面 | 统一异步 HTTP 响应 **JSON**（规范如 `{code, msg, data}`） |
| **多端适配能力** | 强绑定 PC 端浏览器模板，难以直接复用给移动端 | 后端纯数据接口天然支持 PC Web、微信小程序、App 多端 |
| **团队协作与开发效率** | 前后端强耦合，存在等待静态页面或联调改造的串行耗时 | 制定接口文档与状态码标准后并行开发，联调即可上线 |
| **部署与运维成本** | 前后端同处一个工程、同一台服务器部署，运维简单 | 前端静态文件（Nginx/Tomcat/Docker）与后端独立部署，运维成本上升 |
| **身份认证方式** | 浏览器依赖 `Cookie + Session` 会话保持机制 | 引入无状态 **JWT Token** 机制，兼容浏览器及移动端 |

---

## 二、新建分离后端项目与纯净 Conda 虚拟环境搭建（`15:30 - 27:30`）

### 2.1 确定重构范围并初始化后端工程（`15:30 - 18:50`）

老师明确以大家已熟悉的用户、部门、角色权限后台体系作为重构载体（便于把重心放在分离架构本身），随后退回上级目录创建全新的纯后端 Django 项目：

```bat
:: 1. 从原单体项目目录退回上级工作区目录 E:\PycharmProjects\python2617
cd ..
cd ..

:: 2. 创建前后端分离的纯后端 Django 项目
django-admin startproject django_vue_back2617
```

> **名称细节避坑**：新建项目名精准拼写为 **`django_vue_back2617`**（注意 `back` 和 `2617` 之间**没有下划线**，区别于旧项目的 `django_web_2617`），避免路径与配置核对时出错。创建完成后在 PyCharm 中作为新项目根目录打开。

### 2.2 为什么要单独创建纯净 Conda 虚拟环境并安装 Django（`18:50 - 27:30`）

1. **核心工程原则：环境隔离与精简上线打包**
   - 老师用 `conda env list` 查看了本机十余个已有环境（`base`、`ai`、`python310`、`flask310` 等），强调新项目**绝不能混用**平时做练习的旧环境。
   - **原因与后果**：旧环境长期混装了大量无关第三方库以及它们的**传递依赖（关联库）**。等到项目上线打包部署时，你根本无法剥离哪些库属于当前项目、哪些属于别的项目；如果一股脑全部打包上服务器，别人只装 2 个必要库 2 分钟部署完，你装几十个包 10 分钟还可能因版本冲突失败。
   - **正确做法**：类比前端区分“运行时依赖”和“开发时依赖”，坚持“项目用到什么就装什么”。

2. **创建与切换虚拟环境实操步骤**

```bat
:: 1. 查看本机所有 Conda 虚拟环境
conda env list

:: 2. （课堂演示命令语法）新建指定 Python 版本的纯净虚拟环境
conda create -n name1 python=3.10
```

- **PyCharm 中切换解释器路径**：老师将新项目切换至预先准备好的纯净环境 **`django_vue_back`**（路径 `D:\anaconda3\envs\django_vue_back`）。操作步骤：点击 PyCharm 右下角解释器 → `Add New Interpreter` → `Add Local Interpreter...` → 左侧选择 `Conda Environment` → 选中 `django_vue_back`。

切换完虚拟环境后，在终端依次执行环境核对与框架安装：

```bat
:: 3. 核对刚建好的纯净环境初始包（极度精简，仅 4 个基础工具包）
pip list
:: 初始仅含: packaging 26.0, pip 26.1.2, setuptools 83.0.0, wheel 0.47.0

:: 4. 仅安装当前后端所需的核心框架 Django（实装版本 Django 5.2.20）
pip install django

:: 5. 验证环境中的 Python 版本（输出 Python 3.10.20）
python --version
```

---

## 三、`settings.py` 纯后端接口“瘦身”与 MySQL 持久化集成（`27:30 - 33:40`）

### 3.1 冒烟验证：“先跑通，再注释瘦身”（`27:30 - 28:55`）

在修改任何默认配置之前，老师先做了一次初始化冒烟测试：

```bat
:: 启动开发服务器，确认默认骨架正常
python manage.py runserver
```

浏览器访问 `http://127.0.0.1:8000/` 确认返回 `200` 欢迎页后才停止服务。

> **排错思维习惯**：
> 1. **先跑通再改配置**：确保初始骨架本身无问题，这样后面一旦报错，就能立刻锁定是自己裁剪配置引起的；
> 2. **先 `#` 注释，不急着删**：对于不确定是否影响运行的内置应用或中间件，先注释保留，待项目全部联调通过后再彻底删除。

### 3.2 `settings.py` 冗余内置模块逐项瘦身（`28:55 - 31:50`）

纯后端分离项目不再需要 Django 自带后台管理、服务端 Session 认证、静态模板渲染等功能，老师在 `django_vue_back2617/settings.py` 中对以下三块配置做了精准裁剪（其余 `BASE_DIR`、`SECRET_KEY`、`DEBUG`、`ALLOWED_HOSTS`、`ROOT_URLCONF`、`WSGI_APPLICATION` 等均保持默认值）：

- **`INSTALLED_APPS`**：自带 `admin`、`auth`、`contenttypes`、`sessions`、`messages`、`staticfiles` 全部 6 项均由前端或自定义接口接管，全部注释；
- **`MIDDLEWARE`**：默认 7 项中间件（含 `SessionMiddleware`、`CsrfViewMiddleware`、`AuthenticationMiddleware` 等）全部注释，后续的登录校验等拦截器将由后端自定义编写；
- **`TEMPLATES`**：`"DIRS": []` 保持为空列表（不再读取服务端模板目录）；因为已停用 `auth` 和 `messages` 应用，在 `OPTIONS["context_processors"]` 中把它们对应的两项处理器也注释掉，仅保留 `"django.template.context_processors.request"`。

```python
# django_vue_back2617/settings.py（纯后端瘦身后的核心配置片段）

# 1. INSTALLED_APPS：纯后端分离项目中，6 项自带内置应用全部注释
INSTALLED_APPS = [
    # "django.contrib.admin",
    # "django.contrib.auth",
    # "django.contrib.contenttypes",
    # "django.contrib.sessions",
    # "django.contrib.messages",
    # "django.contrib.staticfiles",
]

# 2. MIDDLEWARE：后续登录校验等中间件将由后端自定义实现，7 项内置中间件全部注释
MIDDLEWARE = [
    # "django.middleware.security.SecurityMiddleware",
    # "django.contrib.sessions.middleware.SessionMiddleware",
    # "django.middleware.common.CommonMiddleware",
    # "django.middleware.csrf.CsrfViewMiddleware",
    # "django.contrib.auth.middleware.AuthenticationMiddleware",
    # "django.contrib.messages.middleware.MessageMiddleware",
    # "django.middleware.clickjacking.XFrameOptionsMiddleware",
]

ROOT_URLCONF = "django_vue_back2617.urls"

# 3. TEMPLATES：DIRS 保持空列表；context_processors 注释 auth 与 messages，仅保留 request
TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [],
        "APP_DIRS": True,
        "OPTIONS": {
            "context_processors": [
                "django.template.context_processors.request",
                # "django.contrib.auth.context_processors.auth",
                # "django.contrib.messages.context_processors.messages",
            ],
        },
    },
]

WSGI_APPLICATION = "django_vue_back2617.wsgi.application"
```

### 3.3 安装 `PyMySQL` 并完成 MySQL 数据库配置（`31:50 - 33:40`）

接下来在终端安装纯 Python 版 MySQL 驱动 `PyMySQL`（同时核对此时纯净环境一共只有 10 个包）：

```bat
:: 安装 MySQL 驱动（实装版本 PyMySQL 1.2.4）
pip install pymysql
pip list
```

> **此时纯净环境 `pip list` 全部依赖核对**：  
> `asgiref==3.12.1`、`Django==5.2.20`、`packaging==26.0`、`pip==26.1.2`、`PyMySQL==1.2.4`、`setuptools==83.0.0`、`sqlparse==0.6.1`、`typing_extensions==4.16.0`、`tzdata==2026.6`、`wheel==0.47.0`。

然后分两步把 Django 数据源从默认的 SQLite 切换到本地 MySQL 数据库 `kgc2617`：

1. **修改 `django_vue_back2617/settings.py` 中的 `DATABASES`**：

```python
# 4. DATABASES：从默认 sqlite3 切换为本地 MySQL 数据库 kgc2617
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "NAME": "kgc2617",
        "USER": "root",
        "PASSWORD": "root",
        "HOST": "127.0.0.1",
        "PORT": "3306"
    }
}
```

> **课堂配置陷阱提醒**：默认 SQLite 写法是 `"NAME": BASE_DIR / "db.sqlite3"`（拼接本地磁盘文件路径）。老师在课堂上先留着 `BASE_DIR / "kgc2617"`，随后立即反应过来并删除了 `BASE_DIR /`。切记：连接 MySQL 时 **`NAME` 必须是纯字符串库名 `"kgc2617"`**！

2. **在全局包 `django_vue_back2617/__init__.py` 中注册 `PyMySQL`**：

```python
# django_vue_back2617/__init__.py
import pymysql

# 将 PyMySQL 伪装注册为 MySQLdb，使 Django MySQL 后端引擎在纯 Python 环境下正常运行
pymysql.install_as_MySQLdb()
```

> **原理解析**：Django 底层默认寻找 `MySQLdb`（即 C 扩展包 `mysqlclient`），如果只 `pip install pymysql` 而不在这处 `__init__.py` 注册 `install_as_MySQLdb()`，启动时就会直接报错 `Did you install mysqlclient?`。

---

## 四、创建部门业务模块 `dept` 与工程目录清理（`33:40 - 35:30`）

配置好基础环境后，按照分模块开发思路创建第一个业务应用——部门模块 `dept`：

```bat
:: 创建部门应用模块 dept
python manage.py startapp dept
```

创建完成后，老师随即使用 PyCharm 的 Safe delete 安全删除了纯后端接口开发中用不到的两个默认文件：
- 删除 `dept/admin.py`（自带 Admin 后台已停用）；
- 删除 `dept/tests.py`（后续统一用接口调试工具测试）。

至此，本节定型的工程目录结构如下：

```text
E:\PycharmProjects\python2617\django_vue_back2617\
├── manage.py                       # Django 命令行管理入口
├── db.sqlite3                        # 首次 runserver 自动生成的默认 sqlite 文件（切 MySQL 后可清理）
├── dept\                             # 部门业务模块（已删掉多余的 admin.py 与 tests.py）
│   ├── migrations\                   # 数据库迁移记录目录
│   │   └── __init__.py
│   ├── __init__.py
│   ├── apps.py                       # 应用配置类
│   ├── models.py                     # 模型层（本节保持默认，第 3 节设计表结构）
│   └── views.py                      # 视图层（下一部分改写为 DeptView 类视图）
└── django_vue_back2617\              # 全局项目配置包
    ├── __init__.py                   # 注入 pymysql.install_as_MySQLdb()
    ├── asgi.py                       # ASGI 异步服务器入口
    ├── settings.py                   # 全局配置（已完成瘦身与 MySQL 配置）
    ├── urls.py                       # 全局主路由
    └── wsgi.py                       # WSGI 同步服务器入口
```

---

## 五、CBV 类视图（Class-Based Views）与 RESTful 单路径分发

就是之前用函数写,现在用类写

### 5.1 为什么告别多路由 FBV，转向单路径 CBV + RESTful

- **过去 FBV（Function-Based Views）的痛点**：在旧单体项目中，一个部门模块需要定义好几个视图函数，并在 `dept/urls.py` 中维护多条子路由，再通过 `include()` 挂载到主路由：
  - `dept/list/` → `def dept_list(request):`
  - `dept/add/` → `def dept_add(request):`
  - `dept/delete/` → `def dept_delete(request):`
  - `dept/edit/` → `def dept_edit(request):`
- **现在的 CBV + RESTful 思路**：前后端分离不再通过 `<a href="{% url ... %}">` 做页面跳转，后端完全可以只对外暴露**一个资源路径 `dept/`**，通过客户端发来的 **HTTP 请求方法**（`GET` 查询 / `POST` 新增 / `PUT` 修改 / `DELETE` 删除）自动分发到类视图中的同名方法，连子 `urls.py` 和 `include()` 都一并省去！

| 对比项         | FBV（Function-Based Views）                  | CBV（Class-Based Views）                            |
| :---------- | :----------------------------------------- | :------------------------------------------------ |
| **定义方式**    | 普通函数 `def dept_list(request):`             | 继承 `django.views.View` 的类 `class DeptView(View):` |
| **请求分发依据**  | 依靠不同的 URL 路径或手写 `if request.method == ...` | 单一资源路径 `/dept/` + 根据 HTTP 方法自动分发                  |
| **主路由挂载写法** | `path("dept/", include("dept.urls"))`      | `path("dept/", DeptView.as_view())`（注意必须加括号）      |
| **模块子路由文件** | 通常需在各 App 下新建子 `urls.py`                   | 本节无需在 `dept/` 下再建子 `urls.py`                      |

### 5.2 查看 Django `View` 基类源码并编写 `dept/views.py`

老师在 PyCharm 中点开 `from django.views import View` 的源码（`D:\anaconda3\envs\django_vue_back\Lib\site-packages\django\views\generic\base.py`），**展示**其内部声明的支持请求方法列表及 `RedirectView(View)` 的示例：

```python
# Django 内置 View 基类源码片段（django/views/generic/base.py）
class View:
    """
    Intentionally simple parent class for all views. Only implements
    dispatch-by-method and simple sanity checking.
    """

    http_method_names = [
        "get",
        "post",
        "put",
        "patch",
        "delete",
        "head",
        "options",
        "trace",
    ]
```

受到这一机制的支撑，只要自定义的 `DeptView` 继承 `View`，并在类里定义小写同名的 `get`、`post`、`put`、`delete` 方法，Django 就会自动根据前端发来的 HTTP 方法路由进去。课堂紧接着写出了 `dept/views.py` 的骨架代码：

```python
# dept/views.py
from django.shortcuts import render
from django.views import View


# Create your views here.  部门业务处理  列表  新增  删除  修改
class DeptView(View):

    def get(self, request):
        pass

    def post(self, request):
        pass

    def put(self, request):
        pass

    def delete(self, request):
        pass
```

> **签名防呆提示**：这是面向对象里的**实例方法**，定义 `get`/`post`/`put`/`delete` 时必须完整写出 `(self, request)` 两个基础参数，漏写 `self` 或 `request` 都会在请求触发时报错。

### 5.3 配置全局主路由 `django_vue_back2617/urls.py`

打开 `django_vue_back2617/urls.py`，文件中自带的官方注释恰好列明了 Function views、Class-based views、Including another URLconf 三种方式。老师在第 10 行手动记下笔记，随后删去不再使用的 `admin` 导入及路径，配置了 `DeptView` 的单路径挂载：

```python
# django_vue_back2617/urls.py
"""
URL configuration for django_vue_back2617 project.

The `urlpatterns` list routes URLs to views. For more information please see:
    https://docs.djangoproject.com/en/5.2/topics/http/urls/
Examples:
Function views
    1. Add an import:  from my_app import views
    2. Add a URL to urlpatterns:  path('', views.home, name='home')
Class-based views   RESTFUL   GET   POST  PUT  DELETE
    1. Add an import:  from other_app.views import Home
    2. Add a URL to urlpatterns:  path('', Home.as_view(), name='home')
Including another URLconf
    1. Import the include() function: from django.urls import include, path
    2. Add a URL to urlpatterns:  path('blog/', include('blog.urls'))
"""

from django.urls import path
from dept.views import DeptView

urlpatterns = [
    # CBV 类视图必须通过 .as_view() 转为可调用的视图函数进行挂载
    path("dept/", DeptView.as_view())
]
```

> **路由配置两大细节**：
> 1. **必须调用 `DeptView.as_view()`**：`path()` 的第二个参数要求是一个可调用的视图函数，如果直接写 `DeptView` 或漏掉 `()` 都会直接引发 `TypeError`；
> 2. **为什么删掉了 `name="dept"`**：老师敲代码时一开始顺手写了 `name="dept"`，随后立刻删掉——因为 `name` 参数只用于服务端模板 `{% url %}` 或后端 `reverse()` 反向解析页面跳转地址；前后端分离后路由跳转全部交由前端 Vue Router 接管，后端无需配置路由别名。

---

## 六、本节实操避坑速查与复习自测清单

### 6.1 高频踩坑与排错速查表

| 常见坑点 / 报错现象 | 根本原因 | 正确解决方案 |
| :--- | :--- | :--- |
| **项目名与虚拟环境名混淆** | 本节后端项目名是 `django_vue_back2617`（`back` 与 `2617` 间无下划线），而 Conda 虚拟环境名是 `django_vue_back` | 核对命令行与路径拼写，切勿错拼成 `django_vue_back_2617` |
| **启动报错 `Did you install mysqlclient?`** | Django 默认使用 `mysqlclient`（`MySQLdb`），而本环境仅安装了纯 Python 的 `PyMySQL` | 确保已 `pip install pymysql`，并在全局 `django_vue_back2617/__init__.py` 中加入 `pymysql.install_as_MySQLdb()` |
| **配置 MySQL 后 `NAME` 类型异常** | 修改 `DATABASES` 时忘了删掉默认 SQLite 配置里的 `BASE_DIR /` | 改为纯字符串库名：`"NAME": "kgc2617"` |
| **配置裁剪后启动报错难以定位** | 刚建好项目还没确认能跑通就大面积注释配置 | 先执行 `python manage.py runserver` 访问 `127.0.0.1:8000` 看到欢迎页后，再“先注释不急删” |
| **挂载 CBV 路由报错 `TypeError`** | 在 `urls.py` 中直接写 `DeptView` 或漏掉 `.as_view()` 后的括号 | 必须写成 `DeptView.as_view()` |

### 6.2 课后复习自测（5 问）

1. **架构理解**：为什么传统基于 `Cookie + Session` 的身份识别机制，在需要同时服务微信小程序和原生 App 的分离项目中会失效？分离架构改用什么技术？
   - *参考要点*：`Cookie` 是浏览器端提供的会话保持机制，小程序与 App 不依赖浏览器 Cookie；分离架构通常引入 **JWT（Token 机制）**，登录成功由后端签发 Token，客户端请求主动携带，后端解析验证。
2. **环境隔离**：为什么不直接复用已有的 `python310` 环境，而要单独建立 `django_vue_back` 纯净虚拟环境？
   - *参考要点*：旧环境积累了大量无关库及其传递依赖，上线打包时难以分辨真实依赖，导致部署耗时长且易版本冲突；纯净环境遵循“用到什么装什么”，便于轻量、精准打包上线。
3. **瘦身与 MySQL 集成**：纯后端接口项目中，`settings.py` 对 `INSTALLED_APPS`、`MIDDLEWARE`、`TEMPLATES` 做了哪些修改？启用 `PyMySQL` 连接 `kgc2617` 需要哪三步？
   - *参考要点*：`INSTALLED_APPS` 6 项全注释、`MIDDLEWARE` 7 项全注释、`TEMPLATES` 中 `"DIRS": []` 置空并注释 `context_processors` 里的 `auth` 与 `messages`（保留 `request`）。MySQL 三步：① `pip install pymysql`；② `DATABASES` 配 `mysql` 引擎与字符串库名 `"kgc2617"`；③ 全局 `__init__.py` 调用 `pymysql.install_as_MySQLdb()`。
4. **CBV 与路由设计**：配置 `path("dept/", DeptView.as_view())` 后，后端如何区分部门的查询、新增、修改和删除？为什么最后删掉了 `name="dept"`？
   - *参考要点*：依据 RESTful 与 `View` 分发机制，分别响应 `GET`、`POST`、`PUT`、`DELETE` 请求自动调用对应同名方法；因前后端分离后不再使用后端模板或 `reverse()` 跳转，故无需路由 `name`。
5. **实操规范**：创建 `dept` 应用后删掉了哪两个文件？为什么配置 `settings.py` 前要先跑一次 `runserver`？
   - *参考要点*：安全删除了 `dept/admin.py` 与 `dept/tests.py`；先 `runserver` 验证基础骨架可用再改动配置，可在出错时精准隔离定位问题。
