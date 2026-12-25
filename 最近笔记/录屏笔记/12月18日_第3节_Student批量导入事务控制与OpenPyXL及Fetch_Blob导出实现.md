
---

### 十三、导入行数据的班级与课程存在性及开停课状态前置校验

#### 13.1 `Clazz` 存在性校验：放弃 `.get()` 而改用 `.filter().first()`

在 `StudentView.student_import` 中，我们已经通过 `request.FILES.get('file')` 接收上传的 Excel 文件，并用 `pd.read_excel(file)` 解析出 `DataFrame` 逐行遍历：

1. **直接可用字段**：`学号`（`student_no`）、`姓名`（`student_name`）、`年龄`（`student_age`）、`入学时间`（`school_time`）和 `性别`（`1 if row["性别"] == "男" else 2`）已直接写入字典 `student`。
2. **外键关联字段**：Excel 中填写的是直观的名称文本（`row["班级"]`、`row["课程"]`），而数据库 `student` 表存储的是外键 ID（`clazz_id`、`course_id`），且班级和课程可能处于被禁用状态，因此入库前必须依次校验「是否存在」与「是否可用」。

编写班级查询逻辑时，最初在第 101 行写下了 `clazz = Clazz.objects.get(clazz_name=clazz_name)`；但紧接着我们在写 `if not clazz:` 时意识到，如果表格里填了一个不存在的班级名，`.get()` 会直接抛出 `DoesNotExist` 异常导致接口崩溃，根本走不到 `if not clazz:` 分支。

因此我们将查询改写为 `.filter(clazz_name=clazz_name).first()`——查不到时安全返回 `None`，方便在 `if not clazz:` 中通过格式化字符串明确提示具体哪个班级不存在：

```python
        # 根据班级名称查询班级信息
        clazz_name = row["班级"]
        clazz = Clazz.objects.filter(clazz_name=clazz_name).first()
        if not clazz:
            return CustomerUtils.response_json_data(ResponseResult.failure(message=f"{clazz_name}班级不存在"))
```

#### 13.2 核查数据库状态字段并补全班级/课程状态与外键 ID 校验

确认班级存在后，接下来需要判断该班级是否已经结课（以及后续课程是否已经停课）。我们先在 PyCharm 中查看模型字段名（`Clazz` 的状态字段为 `state`），随后打开 Navicat Premium 查看 `kgc2617` 库中 `clazz` 与 `course` 两张表的实际记录格式：

```
-- clazz 表
id | clazz_name | student_number | clazz_room | headmaster | state | clazz_time | created_time        | updated_time
2  | clazz02    | 20             | 第二教室   | 李老师     | 0     | 2026-12-17 | 2026-12-17 00:00... | 2026-12-17 00:00...
3  | clazz03    | 17             | 第一教室   | 李老师     | 1     | 2026-12-08 | 2026-12-17 01:46... | 2026-12-17 01:46...
8  | clazz01    | 20             | 第三教室   | 王         | 1     | 2026-12-16 | 2026-12-17 00:00... | 2026-12-17 00:00...

-- course 表
id | course_name | course_no | course_time | course_state | created_at          | updated_at
1  | AI应用开发  | AI001     | 5           | 1            | 2026-12-17 10:...   | 2026-12-17 10:...
2  | Web应用开发 | WEB001    | 4           | 1            | 2026-12-17 10:...   | 2026-12-17 10:...
3  | UI设计      | UI001     | 3           | 0            | 2026-12-17 10:...   | 2026-12-17 10:...
```

可以看到两张表都使用 `0` / `1` 标识状态（`1` 为可用，`0` 为结课/停课，恰好能直接对应 Python 布尔判定），但字段命名不同：`clazz` 表叫 `state`，`course` 表叫 `course_state`。

回到 `student/views.py`，我们依次补全班级结课校验、`clazz_id` 写入、课程存在性校验、课程停课校验、`course_id` 写入，并在循环末尾将清洗好的字典 `student` 追加进 `students` 列表（第 85–120 行）：

```python
    def student_import(self, request):
        # 接收excel文件
        file = request.FILES.get('file')
        # 解析excel文件中的数据
        df = pd.read_excel(file)
        students = list()
        for index, row in df.iterrows():
            student = dict()
            student["student_no"] = row["学号"]
            student["student_name"] = row["姓名"]
            student['student_age'] = row["年龄"]
            student["school_time"] = row["入学时间"]
            student["student_gender"] = 1 if row["性别"] == "男" else 2

            # 根据班级名称查询班级信息
            clazz_name = row["班级"]
            clazz = Clazz.objects.filter(clazz_name=clazz_name).first()
            if not clazz:
                return CustomerUtils.response_json_data(ResponseResult.failure(message=f"{clazz_name}班级不存在"))

            if not clazz.state:
                return CustomerUtils.response_json_data(ResponseResult.failure(message=f"{clazz_name}班级已结课"))
            # 添加班级id
            student["clazz_id"] = clazz.id

            # 根据课程名字查询课程信息
            course_name = row["课程"]
            course = Course.objects.filter(course_name=course_name).first()
            if not course:
                return CustomerUtils.response_json_data(ResponseResult.failure(message=f"{course_name}课程不存在"))

            if not course.course_state:
                return CustomerUtils.response_json_data(ResponseResult.failure(message=f"{course_name}课程已停课"))
            student["course_id"] = course.id

            students.append(student)
```


---

### 十四、bulk_create 批量新增、实例封装排错与异常回滚全测

#### 14.1 弃用逐条 `.save()` 循环，剖析 `bulk_create` 底层事务源码

当 `for index, row in df.iterrows():` 循环结束后，`students` 列表就收集齐了全部待入库的学生信息。如果按照常规单条保存思路编写如下循环：

```
        # 遍历学生信息列表
        for st in students:
            Student(**st).save()
```

这种方式存在严重的原子性缺陷：每次调用 `.save()` 都会立刻把该条数据持久化进数据库。假如一次导入 10 条数据，前 9 条学号不重复且成功写入，第 10 条却因学号重复保存失败，最终就会出现**部分成功、部分失败**的脏数据局面，后续排查和清理极为麻烦。

我们希望整批数据满足事务语义——**要么全部成功，要么全部失败**。为此我们弃用逐条 `.save()`，改用 Django ORM 提供的批量新增方法 `Student.objects.bulk_create(students)`。点进 Django 源码 `django/db/models/query.py` 的 `QuerySet.bulk_create`（第 747 行定义，核心执行逻辑位于第 801–815 行），可以看到其内部实现：

略源码

从源码中可以清晰确认两点：
1. `bulk_create` 会先调用 `self._prepare_for_bulk_create(objs)` 对传入的对象列表做预处理。
2. 真正的批量插入 `self._batched_insert(...)` 完整包裹在 `with transaction.atomic(using=self.db, savepoint=False):` 事务上下文中。一旦插入过程中抛出异常，上下文自动执行 `rollback` 全部回退；全部 SQL 执行无误才会统一 `commit`，因此我们无需再手动编写开启/提交/回滚事务的代码。

于是在 `student_import` 末尾删掉草稿循环，写出首次联调版本的批量创建与成功响应（第 121–123 行）：

```python
        # 批量新增  默认有事务管理
        Student.objects.bulk_create(students)
        return CustomerUtils.response_json_data(ResponseResult.success(message="批量导入成功"))
```

#### 14.2 解开前端 `src/views/student/index.vue` 的 `uploadSuccess` 回调

准备从前端页面发起测试上传前，此时表格中已有 `4` 条数据（`student5`、`student3`、`student2`、`student1`），而桌面 `students.xlsx` 中准备了 `3` 条新数据。为了在上传完成后能看到提示、关闭弹窗并自动刷新列表，我们先打开 `src/views/student/index.vue`。

在 `<template>` 第 163–173 行的 `<el-upload>` 组件中，已经绑定了 `:on-success="uploadSuccess"`、`:on-error="uploadError"` 和 `:action="uploadServer"`；而 `<script>` 的 `methods`（第 242–254 行）中，`uploadSuccess` 内部逻辑此前仍处于注释状态：

```
    uploadSuccess(response) {
      // 请求时上传组件默认的形式  没有通过axios实例
      // if (response.code == 20000) {
      //   this.$notify.success(response.message)
      // } else {
      //   this.$notify.error(response.message)
      // }
      // this.uploadDialogFormVisible = false
      // this.tableDataPage()
    },
    uploadError(err) {
      this.$notify.error('数据导入失败')
    },
```

取消第 244–250 行的注释，使上传回调逻辑生效：

```javascript
    uploadSuccess(response) {
      // 请求时上传组件默认的形式  没有通过axios实例
      if (response.code == 20000) {
        this.$notify.success(response.message)
      } else {
        this.$notify.error(response.message)
      }
      this.uploadDialogFormVisible = false
      this.tableDataPage()
    },
    uploadError(err) {
      this.$notify.error('数据导入失败')
    },
```

需要特别注意这里的设计原因：`<el-upload>` 是通过 `:action="uploadServer"` 以组件默认表单形式发请求的，**没有经过项目封装的 `axios` 请求/响应拦截器**。因此我们在 `uploadSuccess` 中必须自己判断 `response.code == 20000` 来分别调用 `this.$notify.success` 或 `this.$notify.error`，再关闭弹窗 `this.uploadDialogFormVisible = false` 并调用 `this.tableDataPage()` 重载表格；当后端抛出未捕获异常返回 HTTP 500 等错误状态码时，则会触发 `uploadError` 弹出 `'数据导入失败'`。

#### 14.3 首次上传踩坑：`AttributeError` 报错、`Student(**student)` 封装与 `batch_size=10`

回到前端点击「导入」并选择 `students.xlsx` 上传，右上角直接弹出红色错误通知 `数据导入失败`，同时弹窗没有关闭。切回 PyCharm 终端查看完整堆栈：

```
  File "E:\PycharmProjects\python2617\django_vue_back2617\student\views.py", line 36, in post
    return self.student_import(request)
  File "E:\PycharmProjects\python2617\django_vue_back2617\student\views.py", line 122, in student_import
    Student.objects.bulk_create(students)
  File "D:\anaconda3\envs\django_vue_back\lib\site-packages\django\db\models\manager.py", line 87, in manager_method
    return getattr(self.get_queryset(), name)(*args, **kwargs)
  File "D:\anaconda3\envs\django_vue_back\lib\site-packages\django\db\models\query.py", line 804, in bulk_create
    self._prepare_for_bulk_create(objs)
  File "D:\anaconda3\envs\django_vue_back\lib\site-packages\django\db\models\query.py", line 680, in _prepare_for_bulk_create
    if not obj._is_pk_set():
AttributeError: 'dict' object has no attribute '_is_pk_set'
[18/Dec/2026 10:38:03] "POST /student/?action=import HTTP/1.1" 500 102421
```

**根因定位**：`bulk_create` 底层第 680 行和第 806 行都会调用模型实例的方法 `obj._is_pk_set()` 来检查主键字段是否已赋值，而我们往 `students` 列表里追加的还是普通字典 `student`。

我们将第 120 行的 `students.append(student)` 改为 `students.append(Student(**student))`，把字典解包封装为 `Student` 模型实例，重启后重新上传 `students.xlsx`：前端右上角成功弹出绿色通知 `批量导入成功`，列表数据由 `共4条` 变为 `共7条`，新增的 `student20`（`20260020`）、`student21`（`20260021`）、`student22`（`20260022`）全部正确入库。

随后，我们又进一步为 `bulk_create` 补充了批次大小参数 `batch_size`（操作时先输入了 `100`，随后调整为 `10`），用于控制单次向数据库批量 `INSERT` 的条数——当一次性导入上千条数据时，分批插入可以避免单条 SQL 数据量过大导致超时或阻塞（第 120–123 行）：

```python
            students.append(Student(**student))
        # 批量新增  默认有事务管理   batch_size  每次新增的数据量
        Student.objects.bulk_create(students, batch_size=10)
        return CustomerUtils.response_json_data(ResponseResult.success(message="批量导入成功"))
```

#### 14.4 学号重复 `IntegrityError` 捕获与 3 类异常拦截全场景验证

为了检验边界异常与事务回滚是否生效，我们依次进行了 3 组破坏性测试：

1. **场景一：重复学号触发 `IntegrityError` 与捕获改造**
   保持 `students.xlsx` 中 `20260020`～`20260022` 不变再次上传，前端弹出 `数据导入失败`，PyCharm 终端打印 MySQL 唯一索引冲突异常：

```
django.db.utils.IntegrityError: (1062, "Duplicate entry '20260020' for key 'student_no'")
[18/Dec/2026 10:41:43] "POST /student/?action=import HTTP/1.1" 500 229747
```

   为了让前端用户明确看到具体是哪条学号重复，我们准备捕获 `IntegrityError`。切回 `student/views.py` 顶部第 12 行查看导包区，确认此前学生模块已经导入了 `IntegrityError`（第 12 行）：

```python
from django.db import IntegrityError
```

   于是我们在 `student_import` 中用 `try...except IntegrityError as e:` 包裹批量创建与成功响应（第 122–126 行）：

```python
        try:
        # 批量新增  默认有事务管理   batch_size  每次新增的数据量
            Student.objects.bulk_create(students, batch_size=10)
            return CustomerUtils.response_json_data(ResponseResult.success(message="批量导入成功"))
        except IntegrityError as e:
            return CustomerUtils.response_json_data(ResponseResult.failure(message=str(e)))
```

   保存后再次上传重复的 `students.xlsx`，前端不再返回 500 笼统报错，而是进入 `uploadSuccess` 的 `else` 分支弹出精准提示：

```
(1062, "Duplicate entry '20260020' for key 'student_no'")
```

   刷新列表后总数仍保持 `共7条`，证实异常回滚生效、无任何脏数据写入。

报错可读性不高,我这里用字符串截取把学号取出来放到报错信息上
```python
try:  
    # 批量新增  默认有事务管理   batch_size  每次新增的数据量  
    Student.objects.bulk_create(students, batch_size=10)  
    return CustomerUtils.response_json_data(ResponseResult.success(message="批量导入成功"))  
except IntegrityError as e:  
    dup_no = str(e).split("'")[1]  
    print(dup_no)  # 输出：20260020  
    return CustomerUtils.response_json_data(ResponseResult.failure(message=f"学号{dup_no}有重复,导入失败"))
```


2. **场景二：课程不存在拦截**
   在 WPS 中打开 `students.xlsx`，将 3 名学生的学号改为不重复的 `20260030`、`20260031`、`20260032`，并将其中一行的课程修改为数据库中不存在的 `Java应用开发`。保存并关闭文件后上传，前端弹出错误提示：

```
Java应用开发课程不存在
```

   列表总数依然为 `共7条`，整批数据均未写入。

3. **场景三：已结课班级拦截**
   在 `students.xlsx` 中把课程改回正常的 `AI应用开发`，再把其中一行的班级改为已结课的 `clazz02`（`state=0`）。保存后再次上传，前端弹出错误提示：

```
clazz02班级已结课
```

   列表总数仍停留在 `共7条`。至此，批量导入的业务前置校验与事务异常回滚全部验证闭环。

---

### 十五、前端 fetch + file-saver 接收二进制流与条件导出设计（27:49 - 35:25）

#### 15.1 为什么导出改用原生 `fetch` + `response.blob()` 而非 `axios`

完成导入后，我们开始开发查询栏的「导出」功能：支持带条件导出（复用搜索表单的姓名、班级、课程条件）与无条件全量导出（条件全空时导出全部学生）。

先查看 `src/views/student/index.vue` 第 255–265 行中预置的 `exportExcel()` 注释骨架：

```
    async exportExcel() {
      // 发送异步请求导出数据
      // const response = await fetch(uploadServer + '/student/?action=export&student_name='
      //   + this.searchForm.student_name + '&clazz='
      //   + this.searchForm.clazz + '&course='
      //   + this.searchForm.course)
      // 获取响应的excel的二进制数据
      // const blob = await response.blob()
      // 如何将二进制数据保存为 .excel文件  npm install file-saver  参数1  接收的二进制数据  参数2 导出文件的名字
      // saveAs(blob, 'students.xlsx')
    },
```

这里有一个核心响应格式差异：此前的接口返回的都是 JSON 数据，而文件导出接口**后端返回的是 Excel 文件的二进制流**。由于项目中全局封装的 `axios` 实例配置了专门解包 JSON 结构的请求与响应拦截器，直接用它接收二进制下载流非常不便。因此这里采用 ES6 原生提供的异步请求函数 `fetch` 独立发起 GET 请求，并在拿到 `response` 后通过 `await response.blob()` 将响应体读取为二进制 `Blob` 对象。

#### 15.2 安装并引入 `file-saver` 完成文件保存

拿到二进制 `Blob` 数据后，直接看它是一堆不可读的字节流，需要将其保存为浏览器下载的 `.xlsx` 文件。我们在 WebStorm 终端按下 `Ctrl+C` 中断开发服务器，执行安装命令：

```bash
npm install file-saver
```

终端返回依赖确认信息（当前项目 `node_modules` 中已存在可用依赖）：

```
npm warn EBADENGINE }

up to date in 4s

167 packages are looking for funding
  run `npm fund` for details
```

接着在 `src/views/student/index.vue` 的 `<script>` 顶部（第 181 行）显式导入 `saveAs`，与原有 `uploadServer` 等导入语句并列：

```javascript
import {saveAs} from 'file-saver'
import {uploadServer} from '@/settings'
import {studentOne, studentPage, studentRemove, studentSave} from '@/api/student'
import {courseList} from '@/api/course'
import {clazzList} from '@/api/clazz'
```

最后取消 `exportExcel()`（第 255–265 行）中的代码注释，调用 `saveAs(blob, 'students.xlsx')` 完成二进制流到导出文件的保存闭环：

```javascript
    async exportExcel() {
      // 发送异步请求导出数据  ajax    fetch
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

---

### 十六、后端 student_export 条件检索与 openpyxl 工作簿初始化（35:26 - 44:44）

#### 16.1 在 `StudentView.get` 中分发 `action == 'export'`

前端 `fetch` 发起的是携带 URL 查询参数的 GET 请求（`?action=export&student_name=...`）。因此我们先在 `student/views.py` 的 `StudentView.get` 方法（第 23–29 行）中添加 `export` 分支，转发给独立的成员方法 `self.student_export(request)`：

```python
    def get(self, request):
        action = request.GET.get('action')
        if action == 'one':
            student = Student.objects.filter(pk=request.GET.get('id')).values().first()
            return CustomerUtils.response_json_data(ResponseResult.success_data(student))
        elif action == 'export':
            return self.student_export(request)
```

#### 16.2 核对 `Q` 对象导包并改用 `request.GET.get(...)` 构建条件查询

随后定义 `student_export(self, request)` 方法（第 130 行起）。因为导出的筛选条件与分页列表完全一致，我们直接复用了 `student_page` 中基于 Django `Q` 对象的动态条件拼接代码，并确认 `student/views.py` 顶部第 1 行已正确导入 `Q`：

```python
from django.db.models import Q
```

粘贴过来后，必须修正一个关键差异：`student_page` 处理的是前端传来的请求体参数，使用的是 `CustomerUtils.get_params(request)`；而本次导出请求是通过 `fetch` 在 URL 后直接拼接的 GET 查询参数，所以第 132–134 行必须改回 `request.GET.get(...)` 取参（同时删去多余的 `print(user_search)`），最终查出待导出的 `students` 查询集（第 130–149 行）：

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

        # 需要导出的数据  excel   openpyxl
        students = Student.objects.filter(q).all()
```

#### 16.3 安装 `openpyxl` 并初始化 `Workbook`、工作表名与表头

查出 `students` 后，接下来需要将数据写入 Excel 文件。由于数据库里的 `clazz_id`、`course_id` 和性别数值在导出时都要反向映射回可读的中文名称，我们先在 PyCharm 虚拟环境 `(django_vue_back)` 终端安装/检查开源 Excel 处理库 `openpyxl`,这个依赖库可以写数据进excel：

```bash
pip install openpyxl
```

终端输出显示当前环境中已经安装好 `openpyxl (3.1.5)` 及依赖 `et-xmlfile (2.0.0)`：

```
(django_vue_back) E:\PycharmProjects\python2617\django_vue_back2617>pip  install openpyxl
Looking in indexes: https://pypi.tuna.tsinghua.edu.cn/simple
Requirement already satisfied: openpyxl in d:\anaconda3\envs\django_vue_back\lib\site-packages (3.1.5)
Requirement already satisfied: et-xmlfile in d:\anaconda3\envs\django_vue_back\lib\site-packages (from openpyxl) (2.0.0)
```

确认 `student/views.py` 顶部第 11 行已导入工作簿类 `Workbook`：

```python
from openpyxl.workbook import Workbook
```

接着在 `student_export` 中依次完成：创建工作簿 `Workbook()`、通过 `wb.active` 获取当前激活的工作表 `ws`、设置工作表名称 `ws.title = "学生信息表"`、参照 `students.xlsx` 定义表头列表并通过 `ws.append(header)` 写入首行，最后开始编写 `for student in students:` 遍历写出数据行（第 150–164 行）：

**业务动因**：数据库模型 `Student` 中保存的数据并不完全适合直接展示给业务人员阅读——例如性别字段 `student_gender` 在库里存储的是数值 `1` / `2`，班级和课程在表里存的是关联外键关系。因此我们在遍历 `students` 写入工作表 `ws` 之前，需要完成以下转换与取值：

1. **枚举数值转可读文本**：数据库中 `student.student_gender` 存 `1` 代表男、`2` 代表女，我们在循环体顶部先通过三元表达式 `gender = "男" if student.student_gender == 1 else "女"` 转成中文，再放入列表。
2. **标量字段直接读取**：直接取 `student.student_no`（学号）、`student.student_name`（姓名）、`student.student_age`（年龄）。
3. **ORM 外键关联属性点取**：由于 `student` 是 Django 模型实例，可以直接通过外键属性 `student.clazz.clazz_name` 获取班级名称、通过 `student.course.course_name` 获取课程名称。
4. **入学时间字段格式化**：从模型中读取 `student.school_time` 后，为了按“年-月-日”格式输出，我们在代码中调用 `.strftime("Y%-m%-d%")` 将日期对象格式化为字符串。

```python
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
```

#### 16.4`HttpResponse` 二进制响应头配置与 `wb.save(response)` 输出

**技术选型分析**：前端已经安装了 `file-saver` 库来接收二进制流并触发浏览器保存为 `.xlsx` 文件，因此后端在 `student_export` 中**不能**像普通接口那样返回 `JsonResponse`（`application/json`），也不能使用 `HttpResponse` 默认的 HTML 响应格式，而必须构造一个声明 Excel 二进制 MIME 类型的 `HttpResponse` 对象：

1. **导入 `HttpResponse`**：在构造响应对象前，先在 `student/views.py` 文件顶部导入 Django 的 `HttpResponse` 类：

```python
from django.http import HttpResponse
```

2. **声明响应类型**：创建 `response = HttpResponse(content_type="application/vnd.ms-excel")`，告知前端与浏览器响应体为 Excel 二进制文件流。
3. **工作簿写入响应对象**：调用 `wb.save(response)`。因为 Django 的 `HttpResponse` 实现了类文件对象的写入接口，而 `openpyxl` 的 `Workbook.save()` 支持直接写入文件流对象，这样可以避免在服务端生成临时 `.xlsx` 磁盘文件，直接把内存中的工作簿序列化进 HTTP 响应体。
4. **返回响应**：执行 `return response`，将二进制表格数据发回前端。

`student/views.py` 第 170–173 行新增响应代码：

```python
        # 获取响应对象 application/json  application/vnd.ms-excel  excel的二进制文件
        response = HttpResponse(content_type="application/vnd.ms-excel")
        wb.save(response)
        return response
```

#### 16.5 `student_export` 完整逻辑与条件查询链路梳理

在运行测试前，我们先从头到尾完整核对一遍 `django_vue_back2617\student\views.py` 中 `StudentView.student_export`（第 130–173 行）的整条业务链路：

1. **GET 参数提取**：前端点击导出时会以 `GET` 请求携带 `student_name`、`clazz`、`course` 三个查询参数（即使未输入条件也会传空字符串）。
2. **动态 `Q()` 组合过滤**：
   - 若 `student_name.strip()` 非空，执行 `q &= Q(student_name__icontains=student_name)`（不区分大小写模糊匹配）。
   - 若 `clazz_name.strip()` 非空，先查询 `Clazz.objects.filter(clazz_name=clazz_name).first()`，命中后通过 `q &= Q(clazz_id=clazz.id)` 关联过滤。
   - 若 `course_name.strip()` 非空，先查询 `Course.objects.filter(course_name=course_name).first()`，命中后通过 `q &= Q(course_id=course.id)` 关联过滤。
3. **查询与封装**：通过 `Student.objects.filter(q).all()` 取出全部符合条件的学生，写入 `Workbook` 并以二进制 `HttpResponse` 返回。

> [!NOTE]
> 在本节源码中，第 136、139、144 行直接对 `student_name`、`clazz_name`、`course_name` 调用了 `.strip()`。因为前端 `exportExcel()` 拼接 URL 时固定带上了 `&student_name=&clazz=&course=`（空值时为空字符串 `""`），所以不会触发 `NoneType` 异常；若后续要兼容直接手工调用接口且省略参数的情况，建议改为 `request.GET.get("student_name", "")`。

完整 `student_export` 代码（第 130–173 行）：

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
