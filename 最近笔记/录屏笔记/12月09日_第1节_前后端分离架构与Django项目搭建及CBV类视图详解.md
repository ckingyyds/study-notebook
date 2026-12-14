# 12月09日 第1节：前后端分离架构与 Django 项目搭建及 CBV 类视图详解

> **课程日期**：2026年12月09日  
> **对应录屏**：`20261209_133117.mp4`（时长：`44分40秒`，分辨率：`1920×1080`）  
> **核心主题**：从传统 Django MVT 单体架构向“Vue + Element UI + Axios 前端”与“Django 纯接口后端”前后端分离架构演进，完成纯净 Conda 环境下的 `django_vue_back2617` 项目搭建、`settings.py` 纯后端瘦身与 MySQL 持久化集成，并掌握基于 RESTful 思想的 CBV（`Class-Based Views`）类视图路由分发模式。

---

## 一、课堂核心知识脉络概览

### 1.1 课堂时间轴导学目录

| 视频时段            | 核心模块                    | 课堂讲解与实操内容                                                                                                    |
| :-------------- | :---------------------- | :----------------------------------------------------------------------------------------------------------- |
| `00:00 - 09:35` | **架构演进：单体 vs 分离**       | 结合旧单体项目 `django_web_2617`，剖析 MVT 耦合、单端局限、串行等待及独立部署运维成本权衡                                                     |
| `09:35 - 15:30` | **分离通信与认证机制**           | Axios 异步请求、JSON vs XML 格式对比、统一响应标准 `{code, msg, data}`、Cookie/Session 局限与 JWT Token                          |
| `15:30 - 18:50` | **新后端项目初始化**            | 明确后端重构思路（用户/部门/角色权限对比），执行 `django-admin startproject django_vue_back2617` 并在 PyCharm 打开                      |
| `18:50 - 27:30` | **纯净虚拟环境搭建**            | `conda env list` / `conda create` 讲解隔离意义，切换至 `django_vue_back`（Python 3.10.20）并 `pip install django`（5.2.20） |
| `27:30 - 31:50` | **纯后端环境“瘦身”**           | 先 `runserver` 冒烟验证，再注释 `INSTALLED_APPS`、`MIDDLEWARE`、`TEMPLATES` 中冗余默认项                                      |
| `31:50 - 33:40` | **MySQL 持久化环境集成**       | 安装 `PyMySQL 1.2.4`，配置 `DATABASES` 连接本地 `kgc2617` 库，在全局 `__init__.py` 注入 `pymysql.install_as_MySQLdb()`       |
| `33:40 - 35:30` | **部门模块初始化与清理**          | 执行 `python manage.py startapp dept`，安全删除无用的 `admin.py` 与 `tests.py`                                          |
| `35:30 - 44:40` | **CBV 类视图与 RESTful 分发** | 对比 FBV 与 CBV，查看 `django.views.generic.base.View` 源码，实现单路径 `dept/` + `DeptView` 四种请求方法分发                      |

---

### 1.2 架构演进对比图（课堂板书还原）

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

---

## 二、完整课堂代码与配置原版提取

### 2.1 本节完成后的工程目录树

```text
E:\PycharmProjects\python2617\django_vue_back2617\
├── manage.py                       # Django 命令行管理入口
├── db.sqlite3                        # 首次 runserver 自动生成的默认 sqlite 文件（后续切 MySQL 后可清理）
├── dept\                             # 部门业务模块（startapp dept 生成并清理冗余文件后）
│   ├── migrations\                   # 数据库迁移记录目录
│   │   └── __init__.py
│   ├── __init__.py
│   ├── apps.py                       # 应用配置类
│   ├── models.py                     # 模型层（本节保持默认，下节设计表结构）
│   └── views.py                      # 视图层（已改写为 DeptView 类视图）
│   # 注：已通过 PyCharm Safe delete 删除默认生成的 admin.py 和 tests.py
└── django_vue_back2617\              # 全局项目配置包
    ├── __init__.py                   # 注入 pymysql.install_as_MySQLdb()
    ├── asgi.py                       # ASGI 异步服务器入口（部署用，暂不改动）
    ├── settings.py                   # 全局配置（已完成纯后端瘦身与 MySQL 配置）
    ├── urls.py                       # 全局主路由（已删除 admin 路由，绑定 DeptView.as_view()）
    └── wsgi.py                       # WSGI 同步服务器入口（部署用，暂不改动）
```

---

### 2.2 课堂终端命令全流程汇总

```bat
:: 1. 从原单体项目目录退回上级工作区目录 E:\PycharmProjects\python2617
cd ..
cd ..

:: 2. 创建前后端分离的纯后端 Django 项目（注意项目名拼写：django_vue_back2617）
django-admin startproject django_vue_back2617

:: 3. 查看本机已有的 Conda 虚拟环境
conda env list

:: 4. （课堂演示）创建纯净虚拟环境命令语法示例（老师实际切换至提前建好的 django_vue_back）
conda create -n name1 python=3.10

:: 5. 切换 PyCharm 解释器为 D:\anaconda3\envs\django_vue_back 后，核对纯净环境初始包
pip list
:: 初始仅含: packaging 26.0, pip 26.1.2, setuptools 83.0.0, wheel 0.47.0

:: 6. 安装 Django 框架（当前纯净环境实装版本：Django 5.2.20）
pip install django

:: 7. 验证当前虚拟环境中的 Python 版本
python --version
:: 输出: Python 3.10.20

:: 8. 启动开发服务器做初始化冒烟测试（访问 http://127.0.0.1:8000/ 返回 200 后停止）
python manage.py runserver

:: 9. 安装 MySQL 驱动（实装版本：PyMySQL 1.2.4）
pip install pymysql
pip list

:: 10. 创建部门应用模块 dept
python manage.py startapp dept
```

> **课堂实操环境依赖核对（`pip list` 最终结果）**：  
> `asgiref==3.12.1`、`Django==5.2.20`、`packaging==26.0`、`pip==26.1.2`、`PyMySQL==1.2.4`、`setuptools==83.0.0`、`sqlparse==0.6.1`、`typing_extensions==4.16.0`、`tzdata==2026.6`、`wheel==0.47.0`。

---

### 2.3 核心源码与配置文件原版逐文件呈现

#### (1) `django_vue_back2617/settings.py`（修改与核对核心段落）

老师在 `runserver` 验证项目骨架可正常启动后，对 `settings.py` 进行了“纯后端接口瘦身”与 MySQL 数据库配置（未修改的 `BASE_DIR`、`SECRET_KEY`、`DEBUG`、`ALLOWED_HOSTS`、`ROOT_URLCONF`、`WSGI_APPLICATION`、`AUTH_PASSWORD_VALIDATORS`、国际化及 `STATIC_URL`、`DEFAULT_AUTO_FIELD` 均保持 Django 默认值）：

```python
# 1. INSTALLED_APPS：纯后端分离项目中，暂不需要自带后台、认证、会话、消息和静态文件托管，全部注释
INSTALLED_APPS = [
    # "django.contrib.admin",
    # "django.contrib.auth",
    # "django.contrib.contenttypes",
    # "django.contrib.sessions",
    # "django.contrib.messages",
    # "django.contrib.staticfiles",
]

# 2. MIDDLEWARE：后续登录校验等中间件将由后端自定义实现，默认内置中间件全部注释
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

# 3. TEMPLATES：DIRS 保持空列表（不再配置前端模板路径）；
#    context_processors 中注释掉已停用的 auth 与 messages 处理器，仅保留 request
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

# 4. DATABASES：从默认 sqlite3 切换为本地 MySQL 数据库 kgc2617
#    注意：老师在课堂敲写时先保留了 BASE_DIR / "kgc2617"，随后立即删除了 BASE_DIR /，改为纯字符串库名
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

#### (2) `django_vue_back2617/__init__.py`

```python
import pymysql

# 将 PyMySQL 伪装注册为 MySQLdb，使 Django MySQL 后端引擎在纯 Python 环境下正常运行
pymysql.install_as_MySQLdb()
```

#### (3) `django_vue_back2617/urls.py`

> 说明：老师保留了文件顶部的默认文档注释，并在第 10 行手动补充了 `RESTFUL   GET   POST  PUT  DELETE` 笔记；在编辑路由时先示范写了 `name="dept"`，随后因前后端分离不再使用后端模板反向解析而删去了 `name` 参数，同时移除了不再使用的 `admin` 导入与路径。

```python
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

#### (4) `dept/views.py`

```python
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

#### (5) 课堂对比参照源码片段（仅作对照理解）

- **原单体项目 `django_web_2617/web_app/views.py`（课堂开篇展示的 FBV + 模板强耦合写法）**：
  ```python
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
- **Django 内置 `View` 基类源码（课堂定位至 `D:\anaconda3\envs\django_vue_back\Lib\site-packages\django\views\generic\base.py` 查看）**：
  ```python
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

---

## 三、核心知识点与架构思想深度讲解

### 3.1 单体架构（MVT）与前后端分离架构的四大核心维度

课堂开篇以之前开发的 `django_web_2617` 为切入点，从架构工程化的四个维度解释了为什么要转向“Vue + Element UI + Axios + Django”的前后端分离模式：

1. **耦合性与数据交互方式（模板强耦合 vs 纯数据接口）**：
   - **单体 MVT**：前端静态资源（`static/`）与模板页面（`templates/`）和后端业务逻辑（`views.py`）全部揉在一个项目中；视图函数返回 `render(...)` 或 `redirect(reverse(...))`，后端直接把数据库查询结果拼装进 HTML 页面返回，后端工程师必须深入前端页面结构去改造成动态模板渲染（如 `{% if departments ... %}`）。
   - **前后端分离**：后端彻底剥离页面，不关心前端如何布局渲染，也不再做 `render` / `redirect`。前端通过 **Axios** 发送异步 HTTP 请求，后端仅负责业务逻辑处理与持久层交互，并通过 `HttpResponse(..., content_type="application/json")`（或后续 JSON 封装）统一返回 **JSON** 数据。
   - **为什么用 JSON 而不用 XML**：早期跨语言交互曾使用 XML 标签嵌套传输数据，但前端/后端解析繁琐且体积臃肿；JSON 作为轻量级文本数据交换格式，独立于编程语言（JavaScript、Python、Java 等均原生或极易解析），已成为分离架构的通用标准。
   - **接口响应标准的重要性**：前端 Element UI 表格（`tableData`）等组件能否正确渲染，依赖后端稳定一致的返回体结构（如 `{code, msg, data}`）以及严格约定的业务状态码 `code`（例如统一约定成功是 `1` 还是 `2`，不可前后不一）。

2. **终端适配能力（单 PC 端局限 vs 多端复用）**：
   - 单体项目中一旦出现 `return render(request, "dept/index.html", ...)`，就将后端业务死锁在了“PC 浏览器 HTML 页面”这一单一终端上，无法服务微信小程序、原生 App 等客户端。
   - 分离后，同一套 Django 后端 API 输出标准化 JSON 数据，可以同时支撑 PC 端 Vue 页面、微信小程序和移动端 App。

3. **团队协作与开发周期（串行等待 vs 并行开发）**：
   - 在单体模式下，前端写好静态页面（`index.html` + CSS）交付后端，后端再将其改造为动态模板；若后端写好部门查询逻辑但前端页面尚未写完，后端就无法完成 `render` 联调和渲染，存在明显的**串行等待时间**。
   - 分离模式下，双方提前制定接口文档并约定请求参数与 JSON 响应格式后，即可彻底**并行开发**：前端可以用静态/Mock 数据先跑通页面并提前构建，后端无需等待前端页面，专注编写并测试接口，最终统一联调，显著缩短开发周期。

4. **部署架构与会话认证机制（同服 + Cookie/Session vs 独立部署 + JWT Token）**：
   - **部署差异与成本权衡**：单体应用前后端代码必须在同一台服务器上运行；前后端分离后，前端打包为纯静态资源，可独立部署在 **Nginx / Tomcat / Docker** 容器中，后端只需准备 Python 运行环境独立部署。**代价**：前后端拆分后需要维护多台服务器或容器，运维与规范约定成本相对增加。
   - **身份认证演进**：`Cookie` 本质上是**浏览器端**为了实现会话保持提供的机制，传统 `Cookie + Session` 方案在小程序、App 等无浏览器 Cookie 机制的客户端上会失效。因此，分离项目通常引入 **JWT（JSON Web Token）** 认证：用户登录校验通过后由后端签发包含用户声明信息的 Token，后续每次请求由客户端携带 Token，后端统一解析验证身份。

---

### 3.2 为什么要单独创建纯净 Conda 虚拟环境

老师演示通过 `conda env list` 查看了本机已有的十余个环境（如 `base`、`ai`、`python310`、`flask310` 等），并重点解释了为什么新项目不能直接混用旧的 `python310` 或 Anaconda `base` 环境：

- **直接原因（依赖隔离与精简打包）**：旧学习环境长期安装过各种第三方库，不仅数量庞杂，而且很多包之间存在**传递依赖（关联库）**。到项目上线打包部署时，如果使用混杂环境，你很难分辨哪些库是当前项目真正用到的，哪些是别的项目留下的。
- **后果对比**：若将所有冗余依赖一股脑打包迁移到生产服务器，别人只装 2 个必要库 2 分钟部署完成，你装几十个无用库 10 分钟都未必装完，还极易因版本冲突报错。
- **工程类比**：如同前端 Vue 脚手架区分**运行时依赖**与**开发时依赖**，后端也应坚持“项目需要什么装什么”的最小化原则。新建纯净虚拟环境 `django_vue_back`（`Python 3.10.20`），只安装 `Django` 和 `PyMySQL`，上线时直接导出当前环境的依赖列表即可精准打包。
- **PyCharm 切换路径**：点击右下角解释器名称 → `Add New Interpreter` → `Add Local Interpreter...` → 左侧选择 `Conda Environment` → 选中新环境 `django_vue_back` 即可。

---

### 3.3 `settings.py` 纯后端接口“瘦身”与 MySQL 集成要点

1. **排错习惯：“先跑通，再瘦身”**：
   - 在删除或注释 `settings.py` 默认配置前，老师先执行 `python manage.py runserver` 并访问 `http://127.0.0.1:8000/` 看到成功欢迎页，再动手修改配置。这样一旦后续报错，就能立刻定位是裁剪配置导致的问题，而不是初始环境本身有故障。
   - **“先注释，不急删”原则**：对于不确定是否影响运行的内置 App 和中间件，先使用 `#` 注释保留，待整个项目联调完毕确认无影响后再考虑彻底删除。

2. **逐项瘦身逻辑**：
   - **`INSTALLED_APPS` 全注释**：`admin`（自带后台管理）、`auth`（内置用户权限系统）、`contenttypes`、`sessions`、`messages`、`staticfiles`（后端托管静态文件）在前后端分离架构下均由前端或自研后端逻辑接管，因此全部注释。
   - **`MIDDLEWARE` 全注释**：如 `SessionMiddleware`、`CsrfViewMiddleware`、`AuthenticationMiddleware` 等均为传统服务端渲染/Session 体系服务；后续需要的登录校验中间件（类似旧项目中的 `login_middleware.py`）将自行编写。
   - **`TEMPLATES` 保留骨架、置空路径、精简处理器**：`"DIRS": []` 保持为空（不再加载任何服务端 HTML 模板）；`context_processors` 中因 `auth` 和 `messages` 应用已被注释停用，顺手将对应的 `"django.contrib.auth.context_processors.auth"` 和 `"django.contrib.messages.context_processors.messages"` 也一并注释。

3. **MySQL 驱动与配置陷阱**：
   - 在 Django 中使用 `PyMySQL` 连接 MySQL 时，必须同时完成三步：① `pip install pymysql`；② 在 `settings.py` 的 `DATABASES["default"]` 中配置 `ENGINE` 为 `"django.db.backends.mysql"`；③ 在项目同名配置包的 `__init__.py`（本节为 `django_vue_back2617/__init__.py`）中调用 `pymysql.install_as_MySQLdb()`，欺骗 Django 底层让其把 `PyMySQL` 当作 `MySQLdb` 使用。
   - **千万注意 `NAME` 的格式**：默认 SQLite 配置写成 `"NAME": BASE_DIR / "db.sqlite3"`（拼接本地磁盘文件路径）；切换为 MySQL 时，`"NAME"` 代表的是 MySQL 服务内的**数据库名**，必须把 `BASE_DIR / ` 删掉，直接写成字符串 `"NAME": "kgc2617"`！

---

### 3.4 CBV 类视图（Class-Based Views）与 RESTful 路由分发原理

1. **为什么放弃原来的多路由 FBV 写法**：
   - 过去写部门模块时（FBV，Function-Based Views），需要为每个动作定义独立函数，并在子 `urls.py` 中配置多条路径再通过 `include()` 挂载到主路由，例如：
     - `dept/list/` → `def dept_list(request):`
     - `dept/add/` → `def dept_add(request):`
     - `dept/delete/` → `def dept_delete(request):`
     - `dept/edit/` → `def dept_edit(request):`
   - 在前后端分离项目中，前端不再使用 `<a href="{% url 'dept_add' %}">` 进行服务端页面跳转，后端也无需再维护繁琐的子路由和 `name` 别名。

2. **CBV + RESTful 单路径分发机制**：
   - 打开 `django_vue_back2617/urls.py` 时，可以看到 Django 官方默认注释就已经列出了三种路由模式：**Function views**、**Class-based views**、**Including another URLconf**。
   - 采用 CBV 时，主 `urls.py` 只需导入视图类 `DeptView` 并配置**一条路径**：
     ```python
     path("dept/", DeptView.as_view())
     ```
     注意不再需要 `dept/urls.py`，也不再需要 `include()`。
   - **底层按请求方法自动分发**：老师在 PyCharm 中点开 `from django.views import View` 的源码（`django/views/generic/base.py`），展示 `View` 类中定义的 `http_method_names`：
     `["get", "post", "put", "patch", "delete", "head", "options", "trace"]`，并对照 `RedirectView(View)` 中重写 `get`、`head`、`post`、`options`、`delete` 方法的写法，演示了 CBV 的工作逻辑：
     - 当客户端向 `/dept/` 发送 **GET** 请求 → 自动分发到 `DeptView.get(self, request)`（查列表）；
     - 发送 **POST** 请求 → 自动分发到 `DeptView.post(self, request)`（新增）；
     - 发送 **PUT** 请求 → 自动分发到 `DeptView.put(self, request)`（修改）；
     - 发送 **DELETE** 请求 → 自动分发到 `DeptView.delete(self, request)`（删除）。
   - **为什么去掉 `name="dept"`**：Django 路由 `name` 参数主要用于模板 `{% url %}` 或后端 `reverse()` 反向解析 URL 跳转；前后端分离后路由跳转全部交由前端 Vue Router 管理，后端仅接收接口请求并返回 JSON，因此无需 `name`。

---

## 四、重点对比与避坑速查表

### 4.1 单体应用（MVT） vs 前后端分离架构对比表

| 对比维度 | 传统单体应用（MVT） | 前后端分离架构 |
| :--- | :--- | :--- |
| **响应载体与视图返回值** | `render()` / `redirect()`，返回渲染后的完整 HTML 页面 | 统一异步 HTTP 响应 **JSON**（规范如 `{code, msg, data}`） |
| **多端适配能力** | 强绑定 PC 端浏览器模板，难以直接复用给移动端 | 后端纯数据接口天然支持 PC Web、微信小程序、App 多端 |
| **团队协作与开发效率** | 前后端强耦合，存在等待静态页面或联调改造的串行耗时 | 制定接口文档与状态码标准后并行开发，联调即可上线 |
| **部署与运维成本** | 前后端同处一个工程、同一台服务器部署，运维简单 | 前端静态文件（Nginx/Tomcat/Docker）与后端独立部署，运维成本上升 |
| **身份认证方式** | 浏览器依赖 `Cookie + Session` 会话保持机制 | 引入无状态 **JWT Token** 机制，兼容浏览器及移动端 |

---

### 4.2 FBV（函数视图） vs CBV（类视图）对比表

| 对比项 | FBV（Function-Based Views） | CBV（Class-Based Views） |
| :--- | :--- | :--- |
| **定义方式** | 普通函数 `def dept_list(request):` | 继承 `django.views.View` 的类 `class DeptView(View):` |
| **请求分发依据** | 依靠不同的 URL 路径（如 `/dept/list`、`/dept/add`）或在函数内手写 `if request.method == 'POST':` | 单一资源路径 `/dept/` + 根据 HTTP 方法（`get`/`post`/`put`/`delete`）自动分发 |
| **主路由挂载写法** | `path("dept/", include("dept.urls"))` | `path("dept/", DeptView.as_view())`（注意必须加括号调用 `as_view()`） |
| **模块路由文件** | 通常需在各 App 下新建子 `urls.py` | 本节案例中无需在 `dept/` 下再建子 `urls.py` |

---

### 4.3 本节实操常见报错与避坑速查表

| 常见坑点 / 报错现象 | 根本原因 | 正确解决方案 |
| :--- | :--- | :--- |
| **项目名与虚拟环境名混淆** | 本节后端项目名是 `django_vue_back2617`（`back` 与 `2617` 间无下划线），而 Conda 虚拟环境名是 `django_vue_back` | 检查路径与命令行参数，切勿错拼成 `django_vue_back_2617` |
| **启动报错 `Did you install mysqlclient?`** | Django 默认使用 `mysqlclient`（`MySQLdb`），而本环境仅安装了纯 Python 的 `PyMySQL` | 确保已 `pip install pymysql`，并在全局 `django_vue_back2617/__init__.py` 中加入 `pymysql.install_as_MySQLdb()` |
| **连接 MySQL 报错 `NAME` 类型或库名异常** | 修改 `DATABASES` 时忘了删掉默认 SQLite 配置里的 `BASE_DIR /` | 改为纯字符串：`"NAME": "kgc2617",` |
| **配置裁剪后启动报错难以排查** | 刚创建项目还没确认能跑通就大面积注释配置 | 先执行 `python manage.py runserver` 访问 `127.0.0.1:8000` 看到欢迎页后，再分批注释配置 |
| **挂载 CBV 路由时报错 `TypeError`** | 在 `urls.py` 中直接写 `path("dept/", DeptView)` 或漏写 `.as_view()` 括号 | 必须写成 `DeptView.as_view()` |
| **CBV 中方法未正确触发或参数报错** | 在 `DeptView` 中定义 `get`/`post` 时遗漏了 `self` 或 `request` 参数 | 类方法签名规范写为 `def get(self, request):` |

---

## 五、课后复习自测清单

1. **架构理解**：为什么传统基于 `Cookie + Session` 的用户身份识别机制，在需要适配微信小程序和原生 App 的前后端分离项目中会失效？分离架构通常改用什么技术解决？
   - *参考要点*：`Cookie` 是浏览器端提供的会话保持机制，小程序与 App 等非浏览器端不原生遵循浏览器的 Cookie 机制；分离架构通常引入 **JWT（Token 机制）**，登录成功由后端签发包含用户声明信息的 Token，客户端每次请求主动携带，后端解析验证。

2. **工程规范**：为什么本节不直接复用已有的 `python310` 环境，而要单独创建 `django_vue_back` 纯净虚拟环境？
   - *参考要点*：旧环境混装了大量无关第三方库及传递依赖，会导致上线打包时难以区分项目真实依赖、部署耗时剧增甚至引发版本冲突；独立纯净环境能保证“用到什么装什么”，便于精准打包上线。

3. **配置瘦身与 MySQL 集成**：在 `settings.py` 中将项目改造为纯后端接口服务时，老师对 `INSTALLED_APPS`、`MIDDLEWARE`、`TEMPLATES` 分别做了什么处理？配置 MySQL 持久化需要完成哪三个关键步骤？
   - *参考要点*：`INSTALLED_APPS` 6 项全注释、`MIDDLEWARE` 7 项全注释、`TEMPLATES` 中 `"DIRS": []` 置空并注释 `context_processors` 里的 `auth` 与 `messages` 项（保留 `request`）。MySQL 三步：① `pip install pymysql`；② `DATABASES` 配置 `mysql` 引擎与字符串库名 `"kgc2617"` 等连接参数；③ `django_vue_back2617/__init__.py` 调用 `pymysql.install_as_MySQLdb()`。

4. **CBV 路由原理**：在 `django_vue_back2617/urls.py` 中配置 `path("dept/", DeptView.as_view())` 后，后端是如何区分部门的列表查询、新增、修改和删除业务的？为什么老师最后删掉了 `name="dept"`？
   - *参考要点*：依据 RESTful 思想与 `View` 父类分发机制，当客户端向 `/dept/` 发起 `GET`、`POST`、`PUT`、`DELETE` 不同 HTTP 方法的请求时，会自动路由到 `DeptView` 对应的 `get`、`post`、`put`、`delete` 方法中；因路由跳转完全由前端控制，不再使用后端反向解析，故无需配置 `name`。

5. **实操顺序检查**：新建一个分离模块 `dept` 后，本节执行了哪些目录清理动作？为什么刚建好项目时要先执行一次 `runserver` 再去修改 `settings.py`？
   - *参考要点*：`python manage.py startapp dept` 后安全删除了无用的 `admin.py` 与 `tests.py`；先 `runserver` 验证基础骨架无问题后再“瘦身”配置，有助于精准隔离排查后续可能出现的问题。
