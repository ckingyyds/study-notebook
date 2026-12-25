### 第2节：外键 ProtectedError 占用拦截与 Pandas 批量导入文件解析前置实现

#### 本节推进脉络总览

本节紧接前序学生管理增删改查基线，沿 `00:00 → 38:02` 实操主线推进两项核心能力建设：先通过捕获 Django 外键删除保护异常解决关联数据删课、删班直接报 `500` 的问题；再打通前端 `el-upload` 拖拽上传链路，完成后端文件接收、`pandas` 解析 Excel 学生表与单条数据映射字典的前置搭建。

| 时段 | 核心任务 | 涉及文件 / 组件 | 关键排错与里程碑 |
| :--- | :--- | :--- | :--- |
| `00:00 - 06:58` | 外键 `ProtectedError` 捕获与 `# TODO` 实践 | `course/views.py`、`clazz/views.py` | 纠正 `django.db` 误导包，使用 `django.db.models.ProtectedError` 拦截外键占用并演示 `TODO` 面板 |
| `07:00 - 20:45` | `el-upload` 拖拽上传配置与链路排错 | `src/settings.js`、`src/views/student/index.vue`、`student/views.py` | 排查 `settings.js` 误配 `8080` 端口及 `action == 'import'` 错放 `ClazzView`/`StudentView.get` |
| `20:45 - 31:20` | 后端接收文件与 `pandas` 解析 Excel 行 | `student/views.py`、`students.xlsx` | 纠正 `pip install panda` 拼写误输入，用 `request.FILES.get('file')` 与 `pd.read_excel` 解析 3 条测试数据 |
| `31:20 - 38:02` | `student_dict` 映射清洗与外键名称前置梳理 | `student/views.py`（`student_import`） | 组装 `students` 与单行 `student` 映射字典，三目转换性别并提取 `clazz_name`、`course_name` 待查库 |

---

#### 五、删课删班外键保护 `ProtectedError` 捕获与 `# TODO` 工程实践

##### 5.1 业务动因与删除 500 报错复现

在模型设计中，学生表 `Student` 通过受保护外键关联了班级与课程。当某条班级或课程记录已被学生引用时，直接在前端点击删除并确认后，页面会直接弹出 `Request failed with status code 500` 的红色错误提示，而不会返回友好的业务提示。

我们在浏览器中分别对已关联学生的班级 `clazz03` 与课程 `AI应用开发` 执行删除操作，后端 PyCharm 终端抛出如下异常堆栈：

```
raise ProtectedError(
django.db.models.deletion.ProtectedError: ("Cannot delete some instances of model 'Course' because they are referenced through protected foreign keys: 'Student.course'.", {<Student: Student object (2)>})
[18/Dec/2026 09:32:57] "DELETE /course/?id=1 HTTP/1.1" 500 90876
```

从堆栈末尾可以确认，底层抛出的异常类型为 `django.db.models.deletion.ProtectedError`，且直接触发了 HTTP `500` 响应。

##### 5.2 `ProtectedError` 导包排查与异常捕获实现

定位到异常名称后，我们回到 `course/views.py` 准备在 `CourseView.delete` 中补充 `try ... except` 捕获逻辑，过程中依次排查并修正了两个现场问题：

1. **导包路径误判**：最初尝试从 `from django.db import IntegrityError, ...` 中直接补全 `ProtectedError`，但 IDE 自动补全列表中只出现 `ProgrammingError`、`OperationalError`、`NotSupportedError` 等数据库异常，并不包含 `ProtectedError`。
2. **未闭合语法报错**：编辑器中先写了不完整的 `except` 语句导致 Django 自动重载报 `SyntaxError: invalid syntax` / `SyntaxError: expected ':'`；我们暂时移除 `try ... except` 结构恢复运行，再次在前端点击删除 `AI应用开发` 复现终端堆栈（`[18/Dec/2026 09:34:44] "DELETE /course/?id=1 HTTP/1.1" 500 90741`），确认其完整归属模块为 `django.db.models.deletion.ProtectedError`（Django 在 `django.db.models` 中统一导出 `ProtectedError`）。

确认导入 `from django.db.models import ProtectedError` 后，我们在 `course/views.py` 的 `CourseView.delete` 中实现外键占用拦截：

```python
    def delete(self, request):
        id = request.GET.get('id')
        try:
            Course.objects.filter(id=id).delete()
            return CustomerUtils.response_json_data(ResponseResult.success())
        except ProtectedError as e:
            return CustomerUtils.response_json_data(ResponseResult.failure(message="课程被占用"))
```

随后打开 `clazz/views.py`，删除此前预留的 `# TODO` 注释并导入 `ProtectedError`，在 `ClazzView.delete` 中补全同样的拦截逻辑：

```python
    def delete(self, request):
        id = request.GET.get('id')
        try:
            Clazz.objects.filter(id=id).delete()
            return CustomerUtils.response_json_data(ResponseResult.success())
        except ProtectedError as e:
            return CustomerUtils.response_json_data(ResponseResult.failure(message="班级被占用"))
```

##### 5.3 `# TODO` 标记工程规范与联调验证

在编写业务代码时，如果某处边界条件（例如本次删课、删班时的外键占用校验）暂未完善，建议在对应方法上方写上 `# TODO 说明文本` 作为待办标记：

- 打开 PyCharm 底部工具栏的 `TODO` 视图，IDE 会自动扫描当前项目下的所有待办项（例如演示中在 `course/views.py` 第 46 行第 7 列识别出 `# TODO 没有考虑业务关联`）。
- 相比普通注释，点击 `TODO` 列表条目可以直接跳转定位到需要补全或优化的精确代码行，避免遗忘技术债；待逻辑补全后再及时移除 `# TODO` 注释。

最后回到前端页面验证删除效果：
- 在课程管理页删除 `AI应用开发`，前端正确弹出错误提示 `"课程被占用"`。
- 在班级管理页删除 `clazz03`，前端正确弹出错误提示 `"班级被占用"`，不再出现 `500` 崩溃。

---

#### 六、`el-upload` 拖拽上传配置与 `uploadServer` 导入链路排错

##### 6.1 Element UI `Upload` 上传组件文档要点解析

完成班级、课程与学生的基础增删改查后，我们开始实现学生页面的 Excel 批量导入功能。前端点击「导入」按钮后会弹出上传对话框，其底层采用 Element UI 的 `el-upload` 组件。

先查看 Element UI `2.15.14` 官方文档中「拖拽上传」示例（只读参考模板）：

```
<el-upload
  class="upload-demo"
  drag
  action="https://jsonplaceholder.typicode.com/posts/"
  multiple>
  <i class="el-icon-upload"></i>
  <div class="el-upload__text">将文件拖到此处，或<em>点击上传</em></div>
  <div class="el-upload__tip" slot="tip">只能上传jpg/png文件，且不超过500kb</div>
</el-upload>
```

结合文档 `Attribute` 参数表，本节重点关注如下核心属性与回调钩子：

| 属性 / 钩子 | 类型 | 默认值 | 作用说明 |
| :--- | :--- | :--- | :--- |
| `action` | `string` | `—` | 必选参数，文件拖拽或选择后自动提交的后端上传接口地址 |
| `drag` | `boolean` | `false` | 是否启用拖拽上传 |
| `multiple` | `boolean` | `—` | 是否支持多选文件 |
| `name` | `string` | `file` | 上传请求中附带的文件字段名（决定后端接收参数键名） |
| `on-success` | `function(response, file, fileList)` | `—` | 文件上传成功时的回调钩子 |
| `on-error` | `function(err, file, fileList)` | `—` | 文件上传失败时的回调钩子 |
| `on-progress` | `function(event, file, fileList)` | `—` | 文件上传过程中的进度回调钩子 |

##### 6.2 现有 `el-upload` 对话框骨架与 `uploadServer` 拼接剖析

查看开课前项目中已预置的 `src/views/student/index.vue` 导入弹窗骨架（此处仅作只读结构解析，未作修改）：

```
    <div class="upload">
      <el-dialog title="导入数据" :visible.sync="uploadDialogFormVisible" @close="clearInfo" width="30%">
        <!--
        action:文件上传的后台接口   http://localhost:8000/students/import   post
        -->
        <el-upload
          class="upload-demo"
          drag
          :on-success="uploadSuccess"
          :on-error="uploadError"
          :action="uploadServer"
        >
          <i class="el-icon-upload"></i>
          <div class="el-upload__text">将文件拖到此处，或<em>点击上传</em></div>
          <div class="el-upload__tip" slot="tip">只能上传excel文件，且不超过500kb</div>
        </el-upload>
      </el-dialog>

    </div>
```

在同文件的 `<script>` 部分，`uploadServer` 从全局配置导入并拼接具体业务路径：

```
import {uploadServer} from '@/settings'
...
  data() {
    return {
      uploadServer: uploadServer + '/student/?action=import',
```

由于 `el-upload` 内部自带上传请求机制、并未复用封装好的 Axios 实例，后续部署环境切换时服务器地址可能变化。把基础地址抽离到全局配置文件 `src/settings.js` 中，与业务接口前缀解耦，可以避免日后修改时逐个组件翻找硬编码地址。

查看开课前 `src/settings.js` 中的原占位配置（只读对比）：

```
//  第三方服务器的地址
  uploadServer:''
```

##### 6.3 导入链路现场两连踩坑排查实录

为了确认 `el-upload` 实际发出的请求方法并打通前后端联通，我们在桌面新建空白工作表并重命名为 `students.xlsx`，随后开始联调，现场依次遇到并解决了两个典型配置错误：

1. **踩坑一：`src/settings.js` 端口误写成 `8080`**
   - **现象**：配置 `src/settings.js` 时不小心将端口写为 `8080`，重启前后端并在前端拖入 `students.xlsx` 后，页面右上角通过 `uploadError` 钩子中的 `this.$notify.error('数据导入失败')` 弹出 `"数据导入失败"`，后端终端无任何请求日志。
   - **排查**：打开 Chrome DevTools 的 `Network` 面板查看失败条目，发现 `Request URL` 显示为 `http://localhost:8080/student/?action=import`，而 Django 后端实际监听在 `8000` 端口。
   - **修复**：修改 `src/settings.js`，将 `uploadServer` 修正为 `'http://localhost:8000'`：

```javascript
//  第三方服务器的地址
  uploadServer:'http://localhost:8000',
```

2. **踩坑二：后端 `action == 'import'` 分支错放位置与错用请求方法**
   - **现象 1**：修正端口后再次上传，`Network` 中已能看到 `OPTIONS` 预检请求及 `Request URL: http://localhost:8000/student/?action=import`、`Request Method: POST`，但状态码返回 `500 Internal Server Error`，后端终端依旧未打印预期日志。
   - **排查 1**：检查 PyCharm 编辑区发现，刚才误将 `elif action == 'import':` 写进了 `clazz/views.py` 的 `ClazzView.post` 中，而前端请求的是 `/student/` 路由。
   - **现象 2**：删掉 `clazz/views.py` 中的误写代码，切回 `student/views.py` 后，又顺手把 `elif action == 'import':` 贴到了 `StudentView.get` 方法里；由于 `el-upload` 默认发起 `POST` 请求，请求依然无法命中分支。
   - **修复**：将 `action == 'import'` 分支移入 `student/views.py` 的 `StudentView.post` 中并先返回成功响应验证联通：

```python
    def post(self, request):
        action = request.GET.get('action')
        if action == 'save':
            return self.student_save(request)
        elif action == 'page':
            return self.student_page(request)
        elif action == 'import':
            print("文件上传请求已接收")
            return CustomerUtils.response_json_data(ResponseResult.success())
```

重新上传后，前端 `Network` 中 `student/?action=import` 返回 `200 OK`，后端终端成功输出 `"文件上传请求已接收"`。确认链路畅通后，我们在 `StudentView.post` 中把该分支抽离为独立成员方法 `self.student_import(request)`：

```python
    def post(self, request):
        action = request.GET.get('action')
        if action == 'save':
            return self.student_save(request)
        elif action == 'page':
            return self.student_page(request)
        elif action == 'import':
            return self.student_import(request)
```

---

#### 七、后端接收上传文件与 `pandas` 解析 Excel 学生表行数据

##### 7.1 通过 `request.FILES.get('file')` 接收上传文件

创建 `student_import(self, request)` 方法后，先梳理批量导入的 3 个核心步骤注释：
1. `# 接收excel文件`
2. `# 解析excel文件中的数据`
3. `# 添加数据到数据库`

因为 Element UI `<el-upload>` 的 `name` 属性默认值为 `file`，Django 后端可直接通过 `request.FILES.get('file')` 拿到上传的文件对象。

##### 7.2 安装并导入 `pandas` 与 `pd.read_excel` 初步解析

读取 Excel 表格我们引入数据分析库 `pandas`。在 PyCharm 终端执行安装时遇到一个小插曲：

1. **包名漏写 `s` 误输入**：最初执行了 `pip install panda`，终端尝试拉取 `panda-0.3.1.tar.gz (5.8 kB)`，发现拼写错误后立即按下中断，终端输出如下：

```
(django_vue_back) E:\PycharmProjects\python2617\django_vue_back2617>pip install panda
Looking in indexes: https://pypi.tuna.tsinghua.edu.cn/simple
Collecting panda
  Downloading panda-0.3.1.tar.gz (5.8 kB)
  Installing build dependencies ... canceled
ERROR: Operation cancelled by user
```

2. **执行正确安装命令**：补全包名执行安装命令：

```bash
pip install pandas
```

终端显示当前 Conda 环境 `django_vue_back` 中已预装 `pandas (2.3.3)` 及其依赖包：

```
Requirement already satisfied: pandas in d:\anaconda3\envs\django_vue_back\lib\site-packages (2.3.3)
Requirement already satisfied: numpy>=1.22.4 in d:\anaconda3\envs\django_vue_back\lib\site-packages (from pandas) (2.2.6)
Requirement already satisfied: python-dateutil>=2.8.2 in d:\anaconda3\envs\django_vue_back\lib\site-packages (from pandas) (3.0.0)
Requirement already satisfied: pytz>=2020.1 in d:\anaconda3\envs\django_vue_back\lib\site-packages (from pandas) (2026.6)
Requirement already satisfied: tzdata>=2022.7 in d:\anaconda3\envs\django_vue_back\lib\site-packages (from pandas) (2026.6)
Requirement already satisfied: six>=1.6 in d:\anaconda3\envs\django_vue_back\lib\site-packages (from python-dateutil>=2.8.2->pandas) (1.17.0)
```

> [!TIP]
> 在 `pip install` 时务必核对完整包名 `pandas`；若误装错包或出现依赖拉取异常，第一时间中止安装并改用正确包名重新确认环境即可。

在 `student/views.py` 顶部导入 `import pandas as pd` 后，于 `student_import` 中先通过 `pd.read_excel(file)` 读取为 `DataFrame` 对象 `df`，再使用 `df.iterrows()` 逐行遍历打印索引与行数据验证读取效果：

```python
    def student_import(self, request):
        # 接收excel文件
        file = request.FILES.get('file')
        # 解析excel文件中的数据
        df = pd.read_excel(file)
        for index, row in df.iterrows():
            print(index, row)
        # 添加数据到数据库  Student
        print("文件上传请求已接收")
        return CustomerUtils.response_json_data(ResponseResult.success())
```

##### 7.3 构造 `students.xlsx` 测试表与逐行字段提取验证

为了测试解析效果并覆盖后续入库所需全部字段，我们打开桌面 `students.xlsx` 编写表头与 3 条测试数据。填写过程中一度关闭过后端服务、又重启登录系统核对了当前数据库中已存在的班级名（`clazz03`）与课程名（`AI应用开发`），最终保存的测试表内容如下：

| 学号 | 姓名 | 年龄 | 性别 | 班级 | 课程 | 入学时间 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `20260020` | `student20` | `21` | `男` | `clazz03` | `AI应用开发` | `2026/12/10` |
| `20260021` | `student21` | `22` | `女` | `clazz03` | `AI应用开发` | `2026/12/11` |
| `20260022` | `student22` | `23` | `男` | `clazz03` | `AI应用开发` | `2026/12/12` |

重新从前端上传 `students.xlsx` 后，后端终端打印出 `df.iterrows()` 的完整遍历结果（`index` 与 Pandas `Series` 对象，`入学时间` 自动解析为带时分秒的日期时间格式）：

```
Name: 0, dtype: object
1 学号           20260021
姓名          student21
年龄                 22
性别                  女
班级            clazz03
课程             AI应用开发
入学时间    2026-12-11 00:00:00
Name: 1, dtype: object
2 学号           20260022
姓名          student22
年龄                 23
性别                  男
班级            clazz03
课程             AI应用开发
入学时间    2026-12-12 00:00:00
Name: 2, dtype: object
文件上传请求已接收
[18/Dec/2026 10:00:46] "POST /student/?action=import HTTP/1.1" 200 54
```

接着在 `for index, row in df.iterrows():` 中改用中文列名按字段精准提取并打印：

```python
        for index, row in df.iterrows():
            print(row["学号"], row["姓名"], row["年龄"], row["性别"], row["班级"], row["课程"], row["入学时间"])
```

再次上传 `students.xlsx` 验证，终端清晰输出 3 行拆分后的字段值与 `200` 成功状态码：

```
20260020 student20 21 男 clazz03 AI应用开发 2026-12-10 00:00:00
20260021 student21 22 女 clazz03 AI应用开发 2026-12-11 00:00:00
20260022 student22 23 男 clazz03 AI应用开发 2026-12-12 00:00:00
文件上传请求已接收
[18/Dec/2026 10:03:11] "POST /student/?action=import HTTP/1.1" 200 54
```

---

#### 八、构建 `student_dict` 数据清洗映射与外键名称前置梳理

##### 8.1 批量数据结构设计与直映射字段清洗

拿到每一行的原始中文列值后，还不能直接写入 `Student` 表：
- Excel 中的 `性别` 为 `"男"` / `"女"`，而数据库字段 `student_gender` 存储的是数值 `1` / `2`。
- Excel 中的 `班级`、`课程` 为名称文本，而 `Student` 模型外键入库需要的是关联的 `clazz_id`、`course_id`；并且批量导入前必须校验表格内填写的班级和课程是否真实存在、是否处于停用/停课状态，只要存在任意一条不可用数据，循环就应当及时终止并返回失败提示。

为此，我们在循环外层声明列表 `students = list()` 收集清洗并校验通过的学生数据字典；在每次遍历内部声明单条学生字典 `student = dict()`（即单行 `student_dict` 映射结构），先完成可直接映射的字段赋值，并通过 Python 三目运算符完成性别转换：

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

            # 根据课程名字查询课程信息
            course_name = row["课程"]

            # 添加数据到数据库  Student
        print("文件上传请求已接收")
        return CustomerUtils.response_json_data(ResponseResult.success())
```

##### 8.2 外键名称提取与下阶段入库校验思路

在本节末尾，我们已在循环内提取好外键关联所需的名称变量 `clazz_name = row["班级"]` 与 `course_name = row["课程"]`，并预留好查询注释，为下一节继续完善批量入库梳理出清晰路径：

1. 根据 `clazz_name` 查询 `Clazz` 表、根据 `course_name` 查询 `Course` 表，校验对应记录是否存在以及班级/课程状态是否可用；若存在无效或停课数据则直接中断并返回错误提示。
2. 校验通过后，将查到的 `clazz_id` 与 `course_id` 补写入 `student` 字典，并追加至 `students` 列表。
3. 待全部行校验收集完成后，再统一批量写入 `Student` 数据表，保证导入数据的完整性与一致性。
