### 第4节：OpenPyXL 二进制 Excel 导出闭环与考勤实战及七牛云前置规划

#### 本节推进脉络总览

本节（录屏时长 `15m43s`）承接前序学生信息条件查询与工作簿初始化逻辑，完成 **学生数据导出闭环**、**异常排查修复** 以及 **后续模块规划**：

| 时间段 | 核心推进内容 | 对应模块 / 文件 | 关键产物或现象 |
| --- | --- | --- | --- |
| `00:01–03:13` | 组装 `students` 每行导出数据（性别转换、关联外键、入学时间初稿） | `student/views.py` (`StudentView.student_export`) | 完成 `ws.append([...])` 行写入逻辑 |
| `03:14–07:38` | 构造 `HttpResponse` 二进制 Excel 响应并保存工作簿，梳理完整导出链路 | `student/views.py` (`HttpResponse` + `wb.save`) | `content_type="application/vnd.ms-excel"` |
| `07:39–09:58` | 联调首次点击导出触发 `ValueError: Invalid format string`，定位并移除 `.strftime` 异常 | `student/views.py` 第 168 行与 WPS/终端日志 | 下载 `83 KB` 错误页 → 修正为 `student.school_time` |
| `09:59–11:46` | 重测全量 7 条导出与按 `AI应用开发` 条件筛选导出（4 条），核验表格数据与列宽显示 | `students.xlsx` (`学生信息表`) | 全量 7 条与课程筛选 4 条均精准导出 |
| `11:38–15:32` | 复盘导入导出全技术栈闭环，布置`考勤管理`独立实战并预告`资源中心`与七牛云 | `基础管理/考勤管理`、`资源中心`、`qiniu.com` | 明确模型关联作业与七牛云账号准备 |

---

#### 十三、学生数据行组装与 `HttpResponse` 二进制工作簿响应实现

在上一阶段，我们已经完成了 `openpyxl`（环境版本 `openpyxl==3.1.5`、`et-xmlfile==2.0.0`）的确认、动态查询条件 `q = Q()` 的构建、`wb = Workbook()` 工作簿创建、`ws = wb.active` 获取活动工作表、设置工作表名称 `ws.title = "学生信息表"`，以及表头 `header = ["学号", "姓名", "年龄", "性别", "班级", "课程", "入学时间"]` 的写入。本节从写入每一行真实学生数据开始推进。

##### 13.1 学生数据行组装与外键/字段格式转换（00:46–03:13）

**业务动因**：数据库模型 `Student` 中保存的数据并不完全适合直接展示给业务人员阅读——例如性别字段 `student_gender` 在库里存储的是数值 `1` / `2`，班级和课程在表里存的是关联外键关系。因此我们在遍历 `students` 写入工作表 `ws` 之前，必须完成三类转换与取值：

1. **枚举数值转可读文本**：数据库中 `student.student_gender` 存 `1` 代表男、`2` 代表女，我们在循环体顶部先通过三元表达式 `gender = "男" if student.student_gender == 1 else "女"` 转成中文，再放入列表。
2. **标量字段直接读取**：直接取 `student.student_no`（学号）、`student.student_name`（姓名）、`student.student_age`（年龄）。
3. **ORM 外键关联属性点取**：由于 `student` 是 Django 模型实例，可以直接通过外键属性 `student.clazz.clazz_name` 获取班级名称、通过 `student.course.course_name` 获取课程名称。
4. **入学时间字段处理（初稿）**：直接取 `student.school_time` 后，最初打算显式用 `strftime` 格式化为“年-月-日”字符串，写出了 `student.school_time.strftime("Y%-m%-d%")`（注意这里埋下了一个百分号位置颠倒的笔误，将在 `14.1` 与 `14.2` 中暴露并修复）。

`student/views.py` 第 159–169 行增量编写的数据行组装代码如下：

```python
        # 写出数据行
        for student in students:
            gender = "男" if student.student_gender == 1 else "女"
            ws.append([
                student.student_no,
                student.student_name,
                student.student_age,
                gender,
                student.clazz.clazz_name,
                student.course.course_name,
                student.school_time.strftime("Y%-m%-d%")
            ])
```

##### 13.2 `HttpResponse` 二进制响应头配置与 `wb.save(response)` 输出（03:14–06:18）

**技术选型分析**：前端已经安装了 `file-saver` 库来接收二进制流并触发浏览器保存为 `.xlsx` 文件，因此后端在 `student_export` 中**不能**像普通接口那样返回 `JsonResponse`（`application/json`），也不能使用 `HttpResponse` 默认的 HTML 响应格式，而必须构造一个声明 Excel 二进制 MIME 类型的 `HttpResponse` 对象：

1. **声明响应类型**：创建 `response = HttpResponse(content_type="application/vnd.ms-excel")`，告知前端与浏览器响应体为 Excel 二进制文件流。
2. **工作簿写入响应对象**：调用 `wb.save(response)`。因为 Django 的 `HttpResponse` 实现了类文件对象的写入接口，而 `openpyxl` 的 `Workbook.save()` 支持直接写入文件流对象，这样可以避免在服务端生成临时 `.xlsx` 磁盘文件，直接把内存中的工作簿序列化进 HTTP 响应体。
3. **返回响应**：执行 `return response`，将二进制表格数据发回前端。

`student/views.py` 第 170–173 行新增响应代码：

```python
        # 获取响应对象 application/json  application/vnd.ms-excel  excel的二进制文件
        response = HttpResponse(content_type="application/vnd.ms-excel")
        wb.save(response)
        return response
```

##### 13.3 `student_export` 完整初版逻辑与条件查询链路梳理（06:19–07:38）

在运行测试前，我们先从头到尾完整核对一遍 `django_vue_back2617\student\views.py` 中 `StudentView.student_export`（第 130–173 行）的整条业务链路：

1. **GET 参数提取**：前端点击导出时会以 `GET` 请求携带 `student_name`、`clazz`、`course` 三个查询参数（即使未输入条件也会传空字符串）。
2. **动态 `Q()` 组合过滤**：
   - 若 `student_name.strip()` 非空，执行 `q &= Q(student_name__icontains=student_name)`（不区分大小写模糊匹配）。
   - 若 `clazz_name.strip()` 非空，先查询 `Clazz.objects.filter(clazz_name=clazz_name).first()`，命中后通过 `q &= Q(clazz_id=clazz.id)` 关联过滤。
   - 若 `course_name.strip()` 非空，先查询 `Course.objects.filter(course_name=course_name).first()`，命中后通过 `q &= Q(course_id=course.id)` 关联过滤。
3. **查询与封装**：通过 `Student.objects.filter(q).all()` 取出全部符合条件的学生，写入 `Workbook` 并以二进制 `HttpResponse` 返回。

> [!NOTE]
> 在本节源码中，第 136、139、144 行直接对 `student_name`、`clazz_name`、`course_name` 调用了 `.strip()`。因为前端 `exportExcel()` 拼接 URL 时固定带上了 `&student_name=&clazz=&course=`（空值时为空字符串 `""`），所以不会触发 `NoneType` 异常；若后续要兼容直接手工调用接口且省略参数的情况，建议改为 `request.GET.get("student_name", "")`。

完整初版 `student_export` 代码（第 130–173 行）：

```python
    def student_export(self, request):
        # 查询所有需要导出的数据
        student_name = request.GET.get("student_name")
        clazz_name = request.GET.get("clazz")
        course_name = request.GET.get("course")
        q = Q()
        if student_name.strip():
            q &= Q(student_name__icontains=student_name)

        if clazz_name.strip():
            # 根据班级名字查询班级id
            clazz = Clazz.objects.filter(clazz_name=clazz_name).first()
            if clazz:
                q &= Q(clazz_id=clazz.id)
        if course_name.strip():
            course = Course.objects.filter(course_name=course_name).first()
            if course:
                q &= Q(course_id=course.id)
        # 需要导出的数据  excel  openpyxl
        students = Student.objects.filter(q).all()
        # 创建工作簿
        wb = Workbook()
        # 获取工作表
        ws = wb.active
        ws.title = "学生信息表"
        # 设置表格的表头
        header = ["学号", "姓名", "年龄", "性别", "班级", "课程", "入学时间"]
        ws.append(header)
        # 写出数据行
        for student in students:
            gender = "男" if student.student_gender == 1 else "女"
            ws.append([
                student.student_no,
                student.student_name,
                student.student_age,
                gender,
                student.clazz.clazz_name,
                student.course.course_name,
                student.school_time.strftime("Y%-m%-d%")
            ])
        # 获取响应对象 application/json  application/vnd.ms-excel  excel的二进制文件
        response = HttpResponse(content_type="application/vnd.ms-excel")
        wb.save(response)
        return response
```

---

#### 十四、Excel 导出日期格式化异常排错与按条件导出实测通过

##### 14.1 前后端联调与首次全量导出报错现象定位（07:39–09:26）

我们在 PyCharm 终端启动后端服务（`python manage.py runserver`，运行在 `http://127.0.0.1:8000/`），在前端项目 `vue_admin_2617` 确认页面运行于 `http://localhost:9528/#/dashboard`，接着进入 `基础管理 -> 学生管理`。在未填写任何筛选条件的默认状态下，点击页面上方的 `导出` 按钮：

1. **下载文件异常偏大**：浏览器下载目录 `C:\用户\mengshun\下载` 中生成了 `students.xlsx`，但文件大小高达 **`83 KB`**（详情栏显示 `82.5 KB`），对于仅 7 条数据的纯文本表格而言明显异常。
2. **WPS 打开后竟显示 Django 报错网页**：双击打开 `students.xlsx`，WPS Office 表格内部并未出现学生表头，而是直接渲染出 Django 500 调试异常页面：

```
A1: ValueError at /student/
Invalid format string
Request Method:     GET
Request URL:        http://localhost:8000/student/?action=export&student_name=&clazz=&course=
Django Version:     5.2.20
Exception Type:     ValueError
Exception Value:    Invalid format string
Exception Location: E:\PycharmProjects\python2617\django_vue_back2617\student\views.py, line 168, in student_export
Raised during:      student.views.StudentView
```

**为什么后端 500 报错页面会被保存成 `students.xlsx`？** 我们切到前端工程 `vue_admin_2617\src\views\student\index.vue` 查看已有的 `exportExcel()` 实现（第 255–265 行，此处仅排查查看未作修改）：

```
async exportExcel() {
  // 发送异步请求导出数据  ajax   fetch
  const response = await fetch(uploadServer + '/student/?action=export&student_name='
    + this.searchForm.student_name + '&clazz='
    + this.searchForm.clazz + '&course='
    + this.searchForm.course)
  // 获取响应的excel的二进制数据
  const blob = await response.blob()
  // 如何将二进制数据保存为 .excel文件  npm install file-saver  参数1  接收的二进制数据  参数2 导出文件的名字
  saveAs(blob, 'students.xlsx')
},
```

可以看到，前端 `fetch()` 拿到响应后没有先判断 `response.ok`（或状态码是否为 `200`），直接把响应体转成 `blob` 并交由 `saveAs(blob, 'students.xlsx')` 落盘，导致后端返回的 84508 字节 500 HTML 错误页被原封不动存进了 `students.xlsx`。

切回 PyCharm 后端终端，完整堆栈清楚地指向了第 168 行：

```
  File "D:\anaconda3\envs\django_vue_back\lib\site-packages\django\views\generic\base.py", line 105, in view
    return self.dispatch(request, *args, **kwargs)
  File "D:\anaconda3\envs\django_vue_back\lib\site-packages\django\views\generic\base.py", line 144, in dispatch
    return handler(request, *args, **kwargs)
  File "E:\PycharmProjects\python2617\django_vue_back2617\student\views.py", line 29, in get
    return self.student_export(request)
  File "E:\PycharmProjects\python2617\django_vue_back2617\student\views.py", line 168, in student_export
    student.school_time.strftime("Y%-m%-d%")
ValueError: Invalid format string
[18/Dec/2026 11:25:06] "GET /student/?action=export&student_name=&clazz=&course= HTTP/1.1" 500 84508
```

##### 14.2 `strftime` 格式串异常剖析、移除修复与 7 条全量验证（09:27–10:37）

**根因定位**：第 168 行初稿误将格式符写成了 `"Y%-m%-d%"`（百分号放到了字母后面，标准格式应为 `"%Y-%m-%d"`），在 Windows 的 Python 3.10 运行时环境下解析尾部非法 `%` 时直接抛出 `ValueError: Invalid format string`。

**修复方案**：考虑到 `student.school_time` 本身已是 `DateField` 对应的标准日期对象，且项目全局配置与 `openpyxl` 本身均能直接处理 `date` 类型单元格，我们在 `student/views.py` 第 168 行直接**移除了 `.strftime("Y%-m%-d%")`**，改为直接传出 `student.school_time`：

```python
        # 写出数据行
        for student in students:
            gender = "男" if student.student_gender == 1 else "女"
            ws.append([
                student.student_no,
                student.student_name,
                student.student_age,
                gender,
                student.clazz.clazz_name,
                student.course.course_name,
                student.school_time
            ])
        # 获取响应对象 application/json  application/vnd.ms-excel  excel的二进制文件
        response = HttpResponse(content_type="application/vnd.ms-excel")
        wb.save(response)
        return response
```

> [!TIP]
> 如果业务上明确需要把日期导出为纯文本字符串而非 Excel 原生日期类型，必须把格式符号放在字母前面，写成 `student.school_time.strftime("%Y-%m-%d")`。

保存后，Django `StatReloader` 自动重载服务（`Watching for file changes with StatReloader` -> `Starting development server at http://127.0.0.1:8000/`）。我们删掉下载目录中之前错误的 `83 KB` `students.xlsx`，回到前端重新点击 `导出`：

- 这次生成的 `students.xlsx` 体积变为正常的 **`6 KB`**（详情栏 `5.34 KB`）。
- 在 WPS Office 中打开工作表 `学生信息表`，数据库全部 7 条学生记录完整导出并正确展示：

```
工作表名称：学生信息表
| 学号     | 姓名      | 年龄 | 性别 | 班级    | 课程        | 入学时间   |
| -------- | --------- | ---- | ---- | ------- | ----------- | ---------- |
| 20260022 | student22 | 23   | 男   | clazz03 | AI应用开发  | 2026-12-12 |
| 20260021 | student21 | 22   | 女   | clazz03 | AI应用开发  | 2026-12-11 |
| 20260020 | student20 | 21   | 男   | clazz03 | AI应用开发  | 2026-12-10 |
| 20260005 | student5  | 21   | 男   | clazz03 | Web应用开发 | 2026-12-16 |
| 20260003 | student3  | 23   | 女   | clazz03 | UI设计      | 2026-12-17 |
| 20260002 | student2  | 22   | 女   | clazz03 | Web应用开发 | 2026-12-17 |
| 20260001 | student1  | 21   | 男   | clazz02 | AI应用开发  | 2026-12-17 |
```

##### 14.3 按课程条件（`AI应用开发`）筛选导出实测与列宽显示细节（10:38–11:46）

验证完无条件全量导出后，我们继续验证带条件筛选导出是否生效：

1. 清空下载目录中的旧 `students.xlsx`，避免重名混淆。
2. 在前端 `学生管理` 页面的 `课程` 输入框填入 `AI应用开发`（此时库内 7 名学生中共有 4 人选修 `AI应用开发`，其余 3 人分别选修 `Web应用开发` 和 `UI设计`），不点击查询列表，直接点击 `导出`。
3. 用 WPS Office 打开新下载的 `students.xlsx`，观察到两个重要现象：
   - **默认列宽下的 `########` 现象**：由于 `openpyxl` 写入的是原生日期对象而非短文本，刚打开时 G 列（`入学时间`）默认列宽较窄，WPS 暂时显示为 `########`；鼠标拉宽 G 列后，立即清晰显示为 `2026-12-12` 等标准日期。
   - **条件过滤精准生效**：`Web应用开发` 与 `UI设计` 的 3 条数据已被后端 `Q(course_id=course.id)` 成功过滤，仅导出以下 4 条目标记录：

```
工作表名称：学生信息表（筛选条件：课程 = AI应用开发）
| 学号     | 姓名      | 年龄 | 性别 | 班级    | 课程       | 入学时间   |
| -------- | --------- | ---- | ---- | ------- | ---------- | ---------- |
| 20260022 | student22 | 23   | 男   | clazz03 | AI应用开发 | 2026-12-12 |
| 20260021 | student21 | 22   | 女   | clazz03 | AI应用开发 | 2026-12-11 |
| 20260020 | student20 | 21   | 男   | clazz03 | AI应用开发 | 2026-12-10 |
| 20260001 | student1  | 21   | 男   | clazz02 | AI应用开发 | 2026-12-17 |
```

---

#### 十五、导入导出全技术栈复盘、考勤管理独立实践与七牛云资源中心预告

##### 15.1 学生模块批量导入导出全栈闭环复盘（11:38–13:29）

至此，`基础管理` 下的 `课程管理`、`班级管理` 与 `学生管理`（增删改查、批量导入、按条件二进制导出）核心业务已全部贯通。我们对本模块横跨前后端的导入导出技术栈做一次系统复盘：

```
[ 批量导入闭环 ]
前端上传 .xlsx ──> Django 接收文件 ──> pandas 解析表格并校验 ──> 封装 Student 模型
                                                                      │
                                      Student.objects.bulk_create(...) ◄┘
                                      (内部自带事务控制，无需手工开事务)

[ 条件导出闭环 ]
前端搜索框填条件 ──> fetch("/student/?action=export&...")
                         │
                         ▼
后端 Q() 拼接过滤条件 ─> Student.objects.filter(q).all() ─> openpyxl 写入 Workbook
                                                                      │
前端 file-saver: saveAs(blob, "students.xlsx") ◄── HttpResponse(vnd.ms-excel)
     │
     └─ 可扩展：将固定文件名 'students.xlsx' 替换为结合系统 datetime 生成的动态文件名
```

- **导入侧要点**：后端依赖 `pandas` 解析 Excel，封装为模型实例列表；事务一致性在手动验证后进一步收口为 ORM 的批量创建方法 `bulk_create`，该方法内部已囊括事务控制，不必再显式手动管理事务。
- **导出侧要点**：后端通过 `openpyxl` 构建工作簿并将 `HttpResponse` 的 `content_type` 设为 `"application/vnd.ms-excel"`，执行 `wb.save(response)` 以二进制形式响应；前端利用 `fetch` 的 `response.blob()` 获取二进制数据，再调用 `file-saver` 的 `saveAs(blob, 'students.xlsx')` 保存为本地 Excel（后续优化时可结合系统当前 `datetime` 动态拼接文件名）。

##### 15.2 `考勤管理`独立实战设计与关联建模要点（13:30–14:42）

点击左侧菜单 `基础管理 -> 考勤管理`（前端路由 `http://localhost:9528/#/base/attendance`），可以看到该子模块留作我们独立完成实战训练：

1. **参照前端组件逆推后端模型**：后续会把`考勤管理`对应的前端页面与表单组件补充进工程。我们需要根据前端页面所需的数据结构、表单字段格式与字段命名来设计 Django 后端模型（`models.py`）和数据库表结构，确保前后端字段名与数据格式保持高度统一。
2. **核心考察点——多表业务关联**：前面我们已经实操了`课程管理`、`班级管理`与`学生管理`之间的外键关联设计。设计`考勤管理`时，要重点思考它与学生、班级、课程等已有模块之间的业务关联关系，独立完成模型关联、数据校验与接口处理。

##### 15.3 `资源中心`架构区分与七牛云（`qiniu.com`）前置注册规划（14:43–15:32）

展开左侧菜单 `资源中心`（包含 `文件上传` `http://localhost:9528/#/source/upload` 与 `文件下载`），我们先明确下一阶段的技术架构边界与前置准备工作：

| 对比维度 | 学生信息导入 / 导出（本节已完成） | 资源中心文件上传 / 下载（下阶段核心） |
| --- | --- | --- |
| **文件是否留存服务端** | **不保存文件**：导入仅内存解析后入库；导出由内存流直接下发 | **持久化存储**：需要长期保存文档、视频等资源文件 |
| **存储载体方案** | 仅依托业务数据库保存结构化记录 | 引入**第三方对象存储服务器**托管资源，避免占用应用服务器磁盘与带宽 |

下一阶段我们将接入第三方云存储平台 **七牛云**（官网 `https://www.qiniu.com`，一站式中立音视频云）来存储文档与视频文件。我们需要提前注册好一个**七牛云平台账号**，为后续实现`资源中心`的文件上传与下载做好环境准备。
