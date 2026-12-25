
### 十七、Excel 导出日期格式化异常排错与按条件导出实测通过（07:39 - 11:46）

#### 17.1 前后端联调与首次全量导出报错现象定位

我们在 PyCharm 终端启动后端服务（运行在 `http://127.0.0.1:8000/`），在 WebStorm 终端执行 `npm run dev` 启动前端工程 `vue_admin_2617`，接着打开浏览器进入 `基础管理 -> 学生管理`（`http://localhost:9528/#/base/student`）。在未填写任何筛选条件的默认状态下，点击页面上方的 `导出` 按钮：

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

#### 17.2 `strftime` 格式串异常剖析、移除修复与 7 条全量验证

**根因定位**：第 168 行将格式符误写成了 `"Y%-m%-d%"`（百分号放到了字母后面，标准格式应为 `"%Y-%m-%d"`），在 Windows 的 Python 3.10 运行时环境下解析尾部非法 `%` 时直接抛出 `ValueError: Invalid format string`。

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

保存后，Django 自动检测到文件变更并重载服务（`student\views.py changed, reloading.` -> `Starting development server at http://127.0.0.1:8000/`）。我们删掉下载目录中之前错误的 `83 KB` `students.xlsx`，回到前端重新点击 `导出`：

- 这次浏览器下载记录显示生成的 `students.xlsx` 体积变为正常的 **`5.3 KB`**。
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

#### 17.3 按课程条件（`AI应用开发`）筛选导出实测与列宽显示细节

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

#### 十五、导入导出全技术栈复盘、考勤管理独立实践与七牛云资源中心预告（11:47 - 15:43）

##### 15.1 学生模块批量导入导出全栈闭环复盘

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

##### 15.2 `考勤管理`独立实战设计与关联建模要点

点击左侧菜单 `基础管理 -> 考勤管理`（前端路由 `http://localhost:9528/#/base/attendance`），可以看到该子模块留作我们独立完成实战训练：

1. **参照前端组件逆推后端模型**：后续会把`考勤管理`对应的前端页面与表单组件补充进工程。我们需要根据前端页面所需的数据结构、表单字段格式与字段命名来设计 Django 后端模型（`models.py`）和数据库表结构，确保前后端字段名与数据格式保持高度统一。
2. **核心考察点——多表业务关联**：前面我们已经实操了`课程管理`、`班级管理`与`学生管理`之间的外键关联设计。设计`考勤管理`时，要重点思考它与学生、班级、课程等已有模块之间的业务关联关系，独立完成模型关联、数据校验与接口处理。

##### 15.3 `资源中心`架构区分与七牛云（`qiniu.com`）前置注册规划

展开左侧菜单 `资源中心`（包含 `文件上传` `http://localhost:9528/#/source/upload` 与 `文件下载`），我们先明确下一阶段的技术架构边界与前置准备工作：

| 对比维度 | 学生信息导入 / 导出（本节已完成） | 资源中心文件上传 / 下载（下阶段核心） |
| --- | --- | --- |
| **文件是否留存服务端** | **不保存文件**：导入仅内存解析后入库；导出由内存流直接下发 | **持久化存储**：需要长期保存文档、视频等资源文件 |
| **存储载体方案** | 仅依托业务数据库保存结构化记录 | 引入**第三方对象存储服务器**托管资源，避免占用应用服务器磁盘与带宽 |

下一阶段我们将接入第三方云存储平台 **七牛云**（官网 `https://www.qiniu.com`，一站式中立音视频云）来存储文档与视频文件。我们需要提前注册好一个**七牛云平台账号**，为后续实现`资源中心`的文件上传与下载做好环境准备。