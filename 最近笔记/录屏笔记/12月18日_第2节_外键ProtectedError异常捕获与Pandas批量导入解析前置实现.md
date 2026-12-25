### 第2节：外键 ProtectedError 占用拦截与 Pandas 批量导入文件解析前置实现

#### 本节推进脉络总览

本节紧接前序学生管理增删改查基线，沿 `00:00 → 38:02` 实操主线推进两项核心能力建设：先通过捕获 Django 外键删除保护异常解决关联数据删课、删班直接报 `500` 的问题；再打通前端 `el-upload` 拖拽上传链路，完成后端文件接收、`pandas` 解析 Excel 学生表与单条数据映射字典的前置搭建。

| 时段 | 核心任务 | 涉及文件 / 组件 | 关键排错与里程碑 |
| :--- | :--- | :--- | :--- |
| `00:00 - 06:58` | 外键 `ProtectedError` 捕获与 `# TODO` 实践 | `course/views.py`、`clazz/views.py` | 纠正 `django.db` 误导包，使用 `django.db.models.ProtectedError` 拦截外键占用并演示 `TODO` 面板 |
| `06:59 - 20:45` | `el-upload` 拖拽上传配置与链路排错 | `src/settings.js`、`src/views/student/index.vue`、`clazz/views.py`、`student/views.py` | 排查 `settings.js` 误配 `8080` 端口及 `action == 'import'` 错放 `ClazzView`/`StudentView.get` |
| `20:46 - 31:20` | 后端接收文件与 `pandas` 解析 Excel 行 | `student/views.py`、`students.xlsx` | 纠正 `pip install panda` 拼写误输入，导入 `pandas as pd` 解析 3 条测试数据并按列名提取字段 |
| `31:21 - 38:02` | `student_dict` 映射清洗与外键名称前置梳理 | `student/views.py`（`student_import`） | 组装 `students` 与单行 `student` 映射字典，三目转换性别并提取 `clazz_name`、`course_name` 待查库 |

---

#### 五、删课删班外键保护 ProtectedError 捕获与 # TODO 工程实践（00:00 - 06:58）

##### 5.1 业务动因与删除 500 报错复现

在学生表 `Student` 的模型设计中，`clazz` 与 `course` 外键均配置了删除保护策略。当某条班级或课程记录已经被学生关联引用时，直接在前端页面点击删除并确认，前端会直接弹出红色的 `Request failed with status code 500` 错误提示，无法返回友好的业务提示信息。

我们在浏览器中分别进入班级管理页（`localhost:9528/#/base/clazz`）与课程管理页（`localhost:9528/#/base/course`），对已关联学生的班级 `clazz03` 和课程 `AI应用开发` 执行删除确认操作，观察页面均弹出 `500` 报错，同时 PyCharm 后端终端抛出如下异常堆栈：

```
  File "E:\PycharmProjects\python2617\django_vue_back2617\course\views.py", line 48, in delete
    Course.objects.filter(id=id).delete()
  File "D:\anaconda3\envs\django_vue_back\lib\site-packages\django\db\models\query.py", line 1200, in delete
    collector.collect(del_query)
  File "D:\anaconda3\envs\django_vue_back\lib\site-packages\django\db\models\deletion.py", line 350, in collect
    raise ProtectedError(
django.db.models.deletion.ProtectedError: ("Cannot delete some instances of model 'Course' because they are referenced through protected foreign keys: 'Student.course'.", {<Student: Student object (2)>})
[18/Dec/2026 09:32:57] "DELETE /course/?id=1 HTTP/1.1" 500 90876
```

从堆栈末尾可以确认，Django 底层抛出的异常类型为 `django.db.models.deletion.ProtectedError`，且直接触发了 HTTP `500` 响应。

##### 5.2 `ProtectedError` 导包排查与异常捕获实现

定位到异常名称后，我们打开 `course/views.py` 准备在 `CourseView.delete` 中补充 `try ... except` 捕获逻辑，过程中依次遇到并排查了如下两个现场问题：

1. **未闭合 `except` 语法报错与导包路径误判**：我们先将删除代码放入 `try:` 块并写到一半的 `except pro`（随后尝试补全未果、暂留不完整的 `except`），导致 Django 自动重载时终端立即抛出语法错误：

```
  File "E:\PycharmProjects\python2617\django_vue_back2617\django_vue_back2617\urls.py", line 23, in <module>
    from course.views import CourseView
  File "E:\PycharmProjects\python2617\django_vue_back2617\course\views.py", line 51
    except
          ^
SyntaxError: expected ':'
```

   接着我们尝试在文件顶部 `from django.db import IntegrityError,` 后继续输入补全 `ProtectedError`，但补全列表中并不包含该异常。

2. **再次复现堆栈确认模块归属**：我们临时移除未写完的 `try ... except` 恢复服务运行，再次在前端点击删除 `AI应用开发` 复现后端终端堆栈：

```
  File "D:\anaconda3\envs\django_vue_back\lib\site-packages\django\db\models\deletion.py", line 350, in collect
    raise ProtectedError(
django.db.models.deletion.ProtectedError: ("Cannot delete some instances of model 'Course' because they are referenced through protected foreign keys: 'Student.course'.", {<Student: Student object (2)>})
[18/Dec/2026 09:34:44] "DELETE /course/?id=1 HTTP/1.1" 500 90741
```

   结合堆栈与 PyCharm 快速修复提示，确认其可通过 `from django.db.models import ProtectedError` 导入（底层定义位于 `django.db.models.deletion`）。

确认导包路径后，我们在 `course/views.py` 顶部导入 `ProtectedError`，并在 `CourseView.delete` 中完成异常捕获与业务提示返回（此时方法上方仍保留原有的 `# TODO 没有考虑业务关联` 注释）：

```python
from django.db import IntegrityError
from django.db.models import ProtectedError
...

    # TODO 没有考虑业务关联
    def delete(self, request):
        id = request.GET.get('id')
        try:
            Course.objects.filter(id=id).delete()
            return CustomerUtils.response_json_data(ResponseResult.success())
        except ProtectedError as e:
            return CustomerUtils.response_json_data(ResponseResult.failure(message="课程被占用"))
```

随后切换到 `clazz/views.py`，删掉此前预留的 `# TODO 删除班级信息时 暂未考虑业务关联` 注释，同样导入 `from django.db.models import ProtectedError`，并在 `ClazzView.delete` 中实现外键占用拦截：

```python
from django.db import IntegrityError
from django.db.models import Q, ProtectedError
...

    def delete(self, request):
        id = request.GET.get('id')
        try:
            Clazz.objects.filter(id=id).delete()
            return CustomerUtils.response_json_data(ResponseResult.success())
        except ProtectedError as e:
            return CustomerUtils.response_json_data(ResponseResult.failure(message="班级被占用"))
```

##### 5.3 `# TODO` 标记工程规范与联调验证

在编写业务代码时，如果某些边界校验或关联处理暂未完成（例如此前在删课、删班处暂未处理外键关联），建议在对应方法上方标注 `# TODO 说明文本` 作为待办标记：

- 打开 PyCharm 底部工具栏的 `TODO` 视图，IDE 会自动扫描整个项目中的待办注释。例如此时在 `TODO` 面板中即可看到 `course\views.py` 的 `(46, 7) # TODO 没有考虑业务关联` 条目，点击条目即可直接跳转定位到对应代码行，避免后续遗漏。
- 待相关逻辑补充完成后，再将已解决的 `# TODO` 注释删除；因此我们在演示完 `TODO` 面板后，也将 `course/views.py` 中的 `# TODO 没有考虑业务关联` 清理掉。

最后回到前端浏览器验证删除拦截效果：
- 在课程管理页点击删除 `AI应用开发` 并确认，页面顶部正确弹出错误提示 `"课程被占用"`。
- 在班级管理页点击删除 `clazz03` 并确认，页面顶部正确弹出错误提示 `"班级被占用"`，不再出现 `500` 报错。

---

#### 六、el-upload 拖拽上传配置与 uploadServer 导入链路排错（06:59 - 20:45）

##### 6.1 Element UI `Upload` 上传组件文档要点解析

完成班级、课程与学生的基础增删改查后，我们开始开发学生列表页的 Excel 批量导入功能。前端点击「导入」按钮后会弹出上传对话框，其核心基于 Element UI `2.15.14` 的 `el-upload` 组件实现。

先查阅 Element UI 官方文档中「拖拽上传」的参考写法（只读模板）：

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

结合文档 `Attribute` 参数表，本节重点关注以下属性与钩子：

| 属性 / 钩子 | 类型 | 默认值 | 作用说明 |
| :--- | :--- | :--- | :--- |
| `action` | `string` | `—` | 必选参数，文件拖拽或选择后自动提交的上传接口地址 |
| `headers` | `object` | `—` | 设置上传的请求头部 |
| `multiple` | `boolean` | `—` | 是否支持多选文件 |
| `data` | `object` | `—` | 上传时附带的额外参数 |
| `name` | `string` | `file` | 上传的文件字段名（决定后端接收参数键名） |
| `with-credentials` | `boolean` | `false` | 支持发送 cookie 凭证信息 |
| `show-file-list` | `boolean` | `true` | 是否显示已上传文件列表 |
| `drag` | `boolean` | `false` | 是否启用拖拽上传 |
| `on-success` | `function(response, file, fileList)` | `—` | 文件上传成功时的回调钩子 |
| `on-error` | `function(err, file, fileList)` | `—` | 文件上传失败时的回调钩子 |
| `on-progress` | `function(event, file, fileList)` | `—` | 文件上传时的进度回调钩子 |

##### 6.2 现有 `el-upload` 对话框骨架与 `uploadServer` 拼接剖析

查看开课前 `src/views/student/index.vue` 中已预置的导入弹窗模板（只读结构解析，未改动功能代码）：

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

在同文件的 `<script>` 部分，`uploadServer` 从全局配置文件导入并在 `data()` 中拼接具体业务接口路径：

```
import {uploadServer} from '@/settings'
...
  data() {
    return {
      uploadServer: uploadServer + '/student/?action=import',
```

由于 `el-upload` 内部自带异步上传机制、并未复用封装好的 Axios 实例，为了避免把服务器地址硬编码在组件里导致后续部署切换环境时逐一修改，项目将基础服务器地址抽离到了全局配置 `src/settings.js` 中。查看开课前 `src/settings.js` 的原配置（只读对比）：

```
//  第三方服务器的地址
  uploadServer:''
```

##### 6.3 导入链路现场排错实录

为了确认 `el-upload` 实际发起的请求方式并打通前后端联通，我们按实操顺序推进配置与联调，现场依次经历了以下几轮修改与排查：

1. **配置 `src/settings.js` 时端口误写为 `8080`**
   我们先修改 `src/settings.js`，准备填写后端服务地址时误将端口写成了 `8080`（同时顺手把 `src/views/student/index.vue` 第 161 行的提示注释从 `/students/import` 改成了 `http://localhost:8000/student/?action=import`）：

```javascript
//  第三方服务器的地址
  uploadServer:'http://localhost:8080',
```

2. **桌面创建空白 `students.xlsx` 并首次触发上传失败**
   我们在桌面新建空白 Excel 文件并命名为 `students.xlsx`，打开 Chrome DevTools 的 `Network` 面板，在学生管理页点击「导入」并拖入 `students.xlsx`。界面未有预期成功提示，DevTools `Network` 面板显示 `student/?action=import` 状态为 `(failed) net::ERR_CONNECTION_REFUSED`。此时我们首先以为是因为后端还没有编写对应的 `import` 接口，想先在后端补一个临时测试分支来验证它发起的是 `POST` 还是 `GET` 请求。

3. **误将 `action == 'import'` 写进 `clazz/views.py`**
   回到 PyCharm 后，我们误在 `clazz/views.py` 的 `ClazzView.post` 中添加了 `elif action == 'import':` 测试分支：

```python
        elif action == 'import':
            print("文件上传请求已接收")
            return CustomerUtils.response_json_data(ResponseResult.success())
```

   随后返回前端再次拖入 `students.xlsx`，页面右上角通过 `uploadError` 钩子弹出 `"数据导入失败"`；重启后端与前端服务后再次上传，依然提示 `"数据导入失败"`，且后端终端无任何请求打印。

4. **定位 `Network` 中的 `8080` 端口错误并修正 `src/settings.js`**
   再次点开 Chrome DevTools `Network` 中失败的 `student/?action=import` 条目查看 `Headers`，发现 `Request URL` 竟然是 `http://localhost:8080/student/?action=import`，而 Django 后端运行在 `8000` 端口。立即修改 `src/settings.js` 修正端口：

```javascript
//  第三方服务器的地址
  uploadServer:'http://localhost:8000',
```

5. **重新上传触发 `500` 与 `ValueError` 堆栈，发现接口写错视图类**
   修正 `src/settings.js` 后再次上传 `students.xlsx`，`Network` 中已能看到 `OPTIONS` 预检请求返回 `200 OK`，紧随其后的 `POST http://localhost:8000/student/?action=import` 却返回了 `500`；查看后端 PyCharm 终端报错如下：

```
  File "D:\anaconda3\envs\django_vue_back\lib\site-packages\django\core\handlers\base.py", line 332, in check_response
    raise ValueError(
ValueError: The view student.views.view didn't return an HttpResponse object. It returned None instead.
[18/Dec/2026 09:50:12] "POST /student/?action=import HTTP/1.1" 500 69763
```

   回到 PyCharm 检查才发现，刚才把 `elif action == 'import':` 错写到了 `clazz/views.py` 的 `ClazzView.post` 中，导致 `StudentView.post` 未匹配到任何分支而返回了 `None`。

6. **从 `StudentView.get` 挪回 `StudentView.post` 并验证 `200 OK`**
   删掉 `clazz/views.py` 中的误写代码后，切换到 `student/views.py` 时一度顺手将 `elif action == 'import':` 贴进了 `StudentView.get`；随即意识到刚刚 `Network` 已明确显示请求方法为 `POST`，于是将其移入 `StudentView.post` 中：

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

   再次从前端上传 `students.xlsx`，`Network` 中 `POST http://localhost:8000/student/?action=import` 返回 `200 OK`，后端终端也成功打印出请求日志：

```
文件上传请求已接收
[18/Dec/2026 09:51:41] "POST /student/?action=import HTTP/1.1" 200 54
```

7. **抽离 `self.student_import(request)` 成员方法**
   确认上传请求链路完全畅通后，我们在 `StudentView.post` 中将 `import` 分支抽离为独立方法 `self.student_import(request)`，并先用 `pass` 占位：

```python
    def post(self, request):
        action = request.GET.get('action')
        if action == 'save':
            return self.student_save(request)
        elif action == 'page':
            return self.student_page(request)
        elif action == 'import':
            return self.student_import(request)
...
    # 批量导入
    def student_import(self, request):
        pass
```

---

#### 七、后端接收上传文件与 pandas 解析 Excel 学生表行数据（20:46 - 31:20）

##### 7.1 通过 `request.FILES.get('file')` 接收上传文件

创建 `student_import(self, request)` 方法后，我们先在方法内写好批量导入的 3 步注释骨架：
1. `# 接收excel文件`
2. `# 解析excel文件中的数据`
3. `# 添加数据到数据库`

由于 Element UI `<el-upload>` 组件的 `name` 属性默认值为 `'file'`，Django 后端可以直接通过 `request.FILES.get('file')` 获取前端上传的文件对象：

```python
    # 批量导入
    def student_import(self, request):
        # 接收excel文件
        file = request.FILES.get('file')
        # 解析excel文件中的数据

        # 添加数据到数据库
        print("文件上传请求已接收")
        return CustomerUtils.response_json_data(ResponseResult.success())
```

##### 7.2 安装并导入 `pandas` 与 `pd.read_excel` 初步解析

接下来需要解析上传的 Excel 文件，我们选择使用 `pandas` 库。在 PyCharm 终端执行安装时发生了一个小插曲：

1. **包名少写字母 `s` 误输入**：最初误输入了 `pip install panda`，看到终端开始下载 `panda-0.3.1.tar.gz (5.8 kB)` 时发现拼写不对，立即手动中断了安装：

```
(django_vue_back) E:\PycharmProjects\python2617\django_vue_back2617>pip install panda
Looking in indexes: https://pypi.tuna.tsinghua.edu.cn/simple
Collecting panda
  Downloading panda-0.3.1.tar.gz (5.8 kB)
  Installing build dependencies ... canceled
ERROR: Operation cancelled by user
```

2. **执行正确的 `pip install pandas`**：补全包名后执行安装命令：

```bash
pip install pandas
```

   终端显示当前虚拟环境 `django_vue_back` 中已安装 `pandas (2.3.3)` 及其依赖：

```
Requirement already satisfied: pandas in d:\anaconda3\envs\django_vue_back\lib\site-packages (2.3.3)
Requirement already satisfied: numpy>=1.22.4 in d:\anaconda3\envs\django_vue_back\lib\site-packages (from pandas) (2.2.6)
Requirement already satisfied: python-dateutil>=2.8.2 in d:\anaconda3\envs\django_vue_back\lib\site-packages (from pandas) (3.0.0)
Requirement already satisfied: pytz>=2020.1 in d:\anaconda3\envs\django_vue_back\lib\site-packages (from pandas) (2026.6)
Requirement already satisfied: tzdata>=2022.7 in d:\anaconda3\envs\django_vue_back\lib\site-packages (from pandas) (2026.6)
Requirement already satisfied: six>=1.6 in d:\anaconda3\envs\django_vue_back\lib\site-packages (from python-dateutil>=2.8.2->pandas) (1.17.0)
```

随后我们在 `student/views.py` 文件顶部导入 `import pandas as pd`，并在 `student_import` 中调用 `df = pd.read_excel(file)` 读取 Excel 生成 `DataFrame`，再通过 `df.iterrows()` 遍历打印行索引 `index` 与行对象 `row` 验证解析结果：

```python
import pandas as pd
...

    # 批量导入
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

为了实际测试 Excel 解析效果，我们打开桌面的空白 `students.xlsx` 填写表头与 3 条学生测试数据。在填写班级和课程列时，由于此前关闭了后端服务导致前端列表无数据，我们先重新启动后端并登录系统核对了当前数据库中已有的合法班级名（`clazz03`）和课程名（`AI应用开发`），并将测试过程中临时多填的 `clazz05` 改回 `clazz03`、将第 2 条记录性别改为 `女`，最终保存的 `students.xlsx` 内容如下：

| 学号 | 姓名 | 年龄 | 性别 | 班级 | 课程 | 入学时间 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `20260020` | `student20` | `21` | `男` | `clazz03` | `AI应用开发` | `2026/12/10` |
| `20260021` | `student21` | `22` | `女` | `clazz03` | `AI应用开发` | `2026/12/11` |
| `20260022` | `student22` | `23` | `男` | `clazz03` | `AI应用开发` | `2026/12/12` |

回到前端点击「导入」并选择 `students.xlsx` 上传，PyCharm 后端终端成功打印出 `df.iterrows()` 遍历得到的每一行 `Series` 数据（日期自动解析为 `YYYY-MM-DD 00:00:00` 格式）：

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

接着在 `student/views.py` 中调整遍历打印语句，直接按表头中文列名精确提取每行中的 7 个字段值（不需要使用 `index`）：

```python
        for index, row in df.iterrows():
            print(row["学号"], row["姓名"], row["年龄"], row["性别"], row["班级"], row["课程"], row["入学时间"])
```

再次在前端上传 `students.xlsx` 验证，后端终端清晰输出拆分后的 3 行字段与 `200` 成功响应：

```
20260020 student20 21 男 clazz03 AI应用开发 2026-12-10 00:00:00
20260021 student21 22 女 clazz03 AI应用开发 2026-12-11 00:00:00
20260022 student22 23 男 clazz03 AI应用开发 2026-12-12 00:00:00
文件上传请求已接收
[18/Dec/2026 10:03:11] "POST /student/?action=import HTTP/1.1" 200 54
```

---

#### 八、构建 student_dict 数据清洗映射与外键名称前置梳理（31:21 - 38:02）

##### 8.1 批量数据结构设计与直映射字段清洗

能够按列名逐行读取数据后，这些原始中文列值还不能直接写入 `Student` 数据表：
- Excel 中的 `性别` 是 `"男"` / `"女"` 字符串，而数据库字段 `student_gender` 约定使用数值 `1` / `2` 存储。
- Excel 中的 `班级` 和 `课程` 是名称文本，而 `Student` 模型外键需要存入对应的主键 ID；并且入库前必须判断表格中的班级、课程是否真实存在以及是否处于停课/结课状态——只要任意一行出现不可用数据，就应当终止导入并直接返回失败，确保整批数据的有效性。

为此，我们在 `for` 循环外层定义列表 `students = list()` 用于收集后续校验通过的学生数据字典；在每次循环体内部初始化单条学生字典 `student = dict()`，先将可直接映射的 `student_no`、`student_name`、`student_age`、`school_time` 填入字典，并使用 Python 三目运算符将 `性别` 转换为 `1` 或 `2`：

```python
    # 批量导入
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
```

##### 8.2 外键名称提取与入库校验前置梳理

在完成直映射字段清洗后，我们在 `for` 循环内继续提取出待查库的班级名称变量 `clazz_name = row["班级"]` 与课程名称变量 `course_name = row["课程"]`，并写好对应的查询与入库注释占位，得到本节结束时 `student_import` 的完整代码结构：

```python
    # 批量导入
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

至此，单条 `student` 映射字典与外键名称前置提取已全部搭好框架，明确了接下来的实现思路：
1. 在循环内依据 `clazz_name` 与 `course_name` 查询数据库校验对应班级和课程是否存在且处于可用状态，一旦遇到不存在或不可用的记录即刻结束并返回失败提示。
2. 校验通过后将查到的班级 ID 与课程 ID 补充进 `student` 字典，并加入 `students` 列表。
3. 待全部行数据收集完毕后，再统一写入 `Student` 数据表。