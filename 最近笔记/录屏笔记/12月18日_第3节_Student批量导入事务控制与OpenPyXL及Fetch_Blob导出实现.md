### 第3节：Student 批量导入事务控制与 OpenPyXL 及 Fetch/Blob 导出实现

#### 本节推进脉络总览

本节（约 `44m44s`）围绕学生模块 `StudentView` 的“批量导入落地”与“条件导出启步”两条主线展开，前后端联动打通导入校验、事务回滚与二进制文件流下载基础：

| 时间段 | 核心环节 | 涉及文件 / 模块 | 关键产出与结论 |
| :--- | :--- | :--- | :--- |
| `00:00–07:35` | 导入行数据前置校验 | `student/views.py` (`student_import`) | 使用 `.filter().first()` 替代 `.get()`，依次校验 `Clazz`/`Course` 存在性及开停课状态 |
| `07:35–15:07` | 批量写入与事务源码解析 | `student/views.py`、`django/db/models/query.py` | 选用 `Student.objects.bulk_create(...)`，剖析底层 `with transaction.atomic(...)` 自动事务控制 |
| `15:07–20:03` | 前端导入回调与首次排错 | `src/views/student/index.vue`、`student/views.py` | 解开 `uploadSuccess`/`uploadError`；排查 `'dict' object has no attribute '_is_pk_set'`，封装为 `Student(**student)` 并补充 `batch_size=10` |
| `20:03–27:48` | 异常捕获与多场景全测 | `student/views.py`、`students.xlsx` | `try...except IntegrityError` 捕获学号唯一键冲突；实测重复学号回滚、不存在课程、已结课班级 3 类拦截 |
| `27:49–35:25` | 前端 `fetch` 二进制流导出 | `src/views/student/index.vue` | 绕开 `axios` 拦截器，使用 `fetch` + `await response.blob()`，安装并引入 `file-saver` (`saveAs`) |
| `35:25–44:32` | 后端条件查询与 `openpyxl` 初始化 | `student/views.py` (`get`、`student_export`) | 分发 `action == 'export'`，改用 `request.GET.get(...)` 构建 `Q` 查询；安装 `openpyxl` 并创建 `Workbook` 与表头 |

---

#### 九、导入行数据的班级/课程存在性与开停课状态前置校验

##### 9.1 `Clazz` 存在性校验：为什么不用 `.get()` 而改用 `.filter().first()`（`00:00–03:38`）

在 `StudentView.student_import` 中，我们通过 `request.FILES.get('file')` 接收上传的 Excel 文件，并用 `pd.read_excel(file)` 解析出 `DataFrame` 后逐行遍历：

1. **直接映射字段**：`学号`（`student_no`）、`姓名`（`student_name`）、`年龄`（`student_age`）、`入学时间`（`school_time`）以及 `性别`（`1 if row["性别"] == "男" else 2`）可以直接写入字典 `student`。
2. **外键关联字段**：Excel 中填的是直观的中文/名称（`班级`、`课程`），而学生表里存的是外键 ID（`clazz_id`、`course_id`），因此必须先反查对应记录。

如果图省事写成 `Clazz.objects.get(clazz_name=clazz_name)`，当表格里出现不存在的班级名时，`.get()` 会直接抛出 `DoesNotExist` 异常导致接口崩溃，后续 `if not clazz:` 根本没有机会执行。改用 `.filter(clazz_name=clazz_name).first()` 后，未查到会安全返回 `None`，方便我们主动返回友好的 JSON 错误提示：

```python
        # 根据班级名称查询班级信息
        clazz_name = row["班级"]
        clazz = Clazz.objects.filter(clazz_name=clazz_name).first()
        if not clazz:
            return CustomerUtils.response_json_data(ResponseResult.failure(message=f"{clazz_name}班级不存在"))
```

##### 9.2 结合数据库状态设计检查班级结课与课程停课（`03:40–07:35`）

班级或课程即使在数据库中存在，也有可能已经结课或停课（业务上不允许再向已停用对象导入新生）。打开 Navicat 查看 `kgc2617` 库中的 `clazz` 与 `course` 表，两张表都采用 `0` / `1` 标识状态（`1` 为可用，`0` 为停用/结课），例如 `course` 表数据如下：

```
id | course_name | course_no | course_time | course_state
1  | AI应用开发  | AI001     | 5           | 1
2  | Web应用开发 | WEB001    | 4           | 1
3  | UI设计      | UI001     | 3           | 0
```

注意字段命名差异：`Clazz` 模型的状态字段是 `state`，而 `Course` 模型的状态字段是 `course_state`。据此，我们在 `student_import` 中依次完成班级状态、课程存在性及课程状态校验，并在校验通过后写入外键 ID（第 85–120 行）：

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
                return CustomerUtils.response_json_data(ResponseResult.failure(message=f"{clazz_name}课程已停课"))
            student["course_id"] = course.id

            students.append(student)
```

> [!WARNING]
> 实录代码细节提示：在 `if not course.course_state:` 分支中，屏幕第 117 行复用第 106 行代码时仍保留了 `{clazz_name}`（写成了 `f"{clazz_name}课程已停课"`）。为了和提示语义保持一致，实际维护时应将其修正为 `f"{course_name}课程已停课"`。

---

#### 十、`bulk_create` 事务机制解析、实例封装排错与异常回滚全测

##### 10.1 弃用逐条 `save()`，引入 `bulk_create` 与底层事务源码剖析（`07:35–15:07`）

解析完所有学生数据后，如果按常规方式写一个 `for st in students:` 循环并逐条调用 `Student(**st).save()`，每次 `save()` 都会立即向数据库提交持久化。假设一次导入 10 条数据，前 9 条成功而第 10 条因学号重复报错，结果就是**部分成功、部分失败**，排查和清理脏数据会非常麻烦。

我们的目标是让整批导入具备原子性：**要么全部成功，要么全部失败**。为此我们选用 Django ORM 提供的 `Student.objects.bulk_create(students)`。点进 Django 源码 `django/db/models/query.py` 中的 `QuerySet.bulk_create`（第 747 行起，核心提交片段位于第 801–822 行），可以清晰看到它的底层事务控制机制：

```
        self._for_write = True
        fields = [f for f in opts.concrete_fields if not f.generated]
        objs = list(objs)
        self._prepare_for_bulk_create(objs)
        with transaction.atomic(using=self.db, savepoint=False):
            objs_without_pk, objs_with_pk = partition(lambda o: o._is_pk_set(), objs)
            if objs_with_pk:
                returned_columns = self._batched_insert(
                    objs_with_pk,
                    fields,
                    batch_size,
                    on_conflict=on_conflict,
                    update_fields=update_fields,
                    unique_fields=unique_fields,
                )
```

从源码可以看出：

1. `bulk_create` 在执行插入前先调用 `self._prepare_for_bulk_create(objs)` 做对象预处理。
2. 整个批量插入过程被包裹在 `with transaction.atomic(using=self.db, savepoint=False):` 事务上下文管理器中，内部通过 `self._batched_insert(...)` 分批执行 SQL 插入。
3. 只要插入过程中抛出任何异常，事务上下文就会自动执行 `rollback` 全部回退；全部无误才自动 `commit`。因此我们无需自己手写繁琐的开启/提交/回滚事务逻辑。

于是我们在 `student_import` 末尾先写出批量创建与成功响应（第 121–123 行）：

```python
        # 批量新增  默认有事务管理
        Student.objects.bulk_create(students)
        return CustomerUtils.response_json_data(ResponseResult.success(message="批量导入成功"))
```

##### 10.2 前端 `uploadSuccess` / `uploadError` 回调联动（`15:07–17:05`）

打开前端 `src/views/student/index.vue`（第 242–254 行），与课前基线版本相比，我们移除了 `uploadError` 中误留的 `nom` 字符并取消了 `uploadSuccess` 内部逻辑注释：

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

这里有一个很关键的机制需要留意：`<el-upload>` 是通过 `:action="uploadServer"` 直接发起表单上传请求的，**没有经过项目封装的 `axios` 请求/响应拦截器**。因此我们在 `uploadSuccess` 中必须自己手动判断 `response.code == 20000`，再决定调用 `this.$notify.success` 还是 `this.$notify.error`，随后关闭上传弹窗并调用 `this.tableDataPage()` 刷新列表；只有当后端直接抛出未捕获异常返回 HTTP 500 等错误状态码时，才会触发 `uploadError` 弹出 `'数据导入失败'`。

##### 10.3 首次导入踩坑：`AttributeError` 报错与 `Student(**student)` 封装修复（`17:05–20:03`）

在前端表格当前已有 `4` 条数据（`student1`、`student2`、`student3`、`student5`）的情况下，我们尝试首次上传包含 `3` 条新数据的 Excel 文件。

1. **报错现场**：前端右上角弹出红色错误通知 `数据导入失败`（说明触发了 `uploadError`，后端返回了 500），PyCharm 终端打印如下堆栈：

```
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

2. **根因与修复**：`bulk_create` 源码第 680 行和第 806 行都会调用模型实例的方法 `obj._is_pk_set()` 来区分是否已设置主键，而我们往 `students` 列表里追加的还是普通 Python 字典 `student`。把第 120 行的字典封装成 `Student` 模型实例即可解决：

```python
            students.append(Student(**student))
        # 批量新增  默认有事务管理   batch_size  每次新增的数据量
        Student.objects.bulk_create(students, batch_size=10)
```

3. **参数补充与验证**：同时我们给 `bulk_create` 传入了 `batch_size=10`（控制每次向数据库批量插入的条数，避免数据量上千时单条 SQL 过大导致超时或性能下降）。保存重启后再次上传，前端右上角弹出绿色提示 `批量导入成功`，页面数据条数由 `共4条` 变为 `共7条`，新增了 `student20`（`20260020`）、`student21`（`20260021`）、`student22`（`20260022`）。

##### 10.4 学号重复 `IntegrityError` 捕获与事务回滚/异常分支全场景验证（`20:03–27:48`）

为了验证异常情况下的处理与事务回滚效果，我们继续做了一系列破坏性测试：

1. **场景一：学号重复触发 `IntegrityError`（未捕获前 → 捕获后）**
   保持 Excel 中 `20260020`～`20260022` 不变再次导入，前端弹出 `数据导入失败`，后端抛出数据库唯一约束异常：

```
django.db.utils.IntegrityError: (1062, "Duplicate entry '20260020' for key 'student_no'")
[18/Dec/2026 10:41:43] "POST /student/?action=import HTTP/1.1" 500 229747
```

   为了让前端明确知道具体是哪个学号重复，我们确认文件顶部已导入 `from django.db import IntegrityError`（第 12 行），并在 `student_import` 中将 `bulk_create` 包入 `try...except`（第 122–126 行）：

```python
        try:
            Student.objects.bulk_create(students, batch_size=10)
            return CustomerUtils.response_json_data(ResponseResult.success(message="批量导入成功"))
        except IntegrityError as e:
            return CustomerUtils.response_json_data(ResponseResult.failure(message=str(e)))
```

   再次导入重复文件，前端不再报笼统的 500 错误，而是进入 `uploadSuccess` 的 `else` 分支精准提示：

```
(1062, "Duplicate entry '20260020' for key 'student_no'")
```

   且列表总数维持 `共7条`，事务回滚生效。

2. **场景二：课程不存在拦截**
   在 WPS 中打开 `students.xlsx`，将 3 个学生的学号改为不重复的 `20260030`、`20260031`、`20260032`，并把其中一行的课程改成系统中不存在的 `Java应用开发`。保存后上传，前端直接弹出错误提示：

```
Java应用开发课程不存在
```

   列表总数仍为 `共7条`，整批数据均未入库。

3. **场景三：已结课班级拦截**
   把课程改回正常的 `AI应用开发`，再将其中一行的班级改成已结课的 `clazz02`（`state=0`）。保存后上传，前端弹出错误提示：

```
clazz02班级已结课
```

   列表总数依然停留在 `共7条`。至此，批量导入的所有前置业务校验与事务异常回滚全部验证闭环。

---

#### 十一、前端 `fetch` + `file-saver` 接收二进制流与条件导出设计

##### 11.1 为什么导出改用原生 `fetch` + `response.blob()` 而非 `axios`（`27:49–32:20`）

完成导入后，我们开始实现学生管理页面查询栏的“导出”功能：当用户在搜索框输入姓名、班级或课程时，按条件导出对应学生；条件全空时，导出全部学生（与查询表单复用同一份检索条件）。

这里有一个核心技术切换：**后端返回给前端的不再是 JSON 字符串，而是 Excel 文件的二进制流**。项目中全局封装的 `axios` 实例配置了请求拦截器与响应拦截器，默认都按 JSON 结构去解包响应，用来处理文件下载流会非常别扭。因此我们在 `exportExcel()` 中采用 ES6 原生提供的异步请求函数 `fetch` 独立发送 GET 请求，并通过 `await response.blob()` 把响应体读取为二进制 `Blob` 对象。

##### 11.2 安装并引入 `file-saver` 保存 `.xlsx` 文件（`32:20–35:25`）

拿到 `Blob` 二进制数据后，为了方便地在浏览器中触发保存为 `students.xlsx` 文件，我们在 WebStorm 终端中断开发服务器后安装第三方依赖 `file-saver`：

```bash
npm install file-saver
```

终端安装提示输出如下：

```
npm warn EBADENGINE }

up to date in 4s

167 packages are looking for funding
  run `npm fund` for details
```

接着回到 `src/views/student/index.vue`：在 `<script>` 顶部导入 `saveAs`，并取消 `exportExcel()` 中原有注释完成拼接参数与保存逻辑（第 181 行及第 255–265 行）：

```javascript
import { saveAs } from 'file-saver'
```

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

#### 十二、后端 `student_export` 条件检索与 `openpyxl` 工作簿初始化

##### 12.1 `StudentView.get` 路由分发与 GET 参数检索复用（`35:25–38:45`）

由于前端 `fetch` 发送的是带 URL 查询参数的 GET 请求（`?action=export&student_name=...`），我们首先在 `StudentView.get` 中新增 `export` 分支进行分发（第 23–29 行）：

```python
    def get(self, request):
        action = request.GET.get('action')
        if action == 'one':
            student = Student.objects.filter(pk=request.GET.get('id')).values().first()
            return CustomerUtils.response_json_data(ResponseResult.success_data(student))
        elif action == 'export':
            return self.student_export(request)
```

随后新建 `student_export(self, request)` 方法。我们先复用了 `student_page` 的多条件 `Q` 对象拼接逻辑，但立刻发现了一个必须修改的点：`student_page` 使用的是 `CustomerUtils.get_params(request)` 来解析前端请求体参数，而本次 `fetch` 走的是标准 URL 查询字符串拼接，因此第 132–134 行必须改回 `request.GET.get(...)` 取参：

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

##### 12.2 安装 `openpyxl` 并初始化工作簿、表名与表头（`38:45–44:32`）

拿到了查询结果 `students` 后，导出时同样需要做一次“反向映射”——数据库里存的是 `clazz_id`、`course_id` 和性别数字，写入 Excel 时要转换成可读的名称与文字。我们先在 PyCharm 虚拟环境 `(django_vue_back)` 终端检查并安装 Excel 读写库 `openpyxl`：

```bash
pip install openpyxl
```

终端输出显示环境中已安装好 `openpyxl`（`3.1.5`）及依赖 `et-xmlfile`（`2.0.0`）：

```
(django_vue_back) E:\PycharmProjects\python2617\django_vue_back2617>pip install openpyxl
Looking in indexes: https://pypi.tuna.tsinghua.edu.cn/simple
Requirement already satisfied: openpyxl in d:\anaconda3\envs\django_vue_back\lib\site-packages (3.1.5)
Requirement already satisfied: et-xmlfile in d:\anaconda3\envs\django_vue_back\lib\site-packages (from openpyxl) (2.0.0)
```

在 `student/views.py` 顶部导入 `from openpyxl.workbook import Workbook`（第 11 行）后，我们在 `student_export` 中依次完成工作簿创建、激活默认工作表、重命名 Sheet 页以及写入首行表头（第 150–163 行）：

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
            ws.append([
                student.student_no,
                student.student_name,
                student.student_gender
```

> [!NOTE]
> 本节在写至 `for student in students:` 内部第 163 行 `student.student_gender` 时下课暂告一段落；后续需要继续补齐年龄、性别文本转换（`1 → "男"` / `2 → "女"`）、班级/课程名称反查与入学时间，并通过 `HttpResponse` 将工作簿写入字节流返回前端完成下载联调。
