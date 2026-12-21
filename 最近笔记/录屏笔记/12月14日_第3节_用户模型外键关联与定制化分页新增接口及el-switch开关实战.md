 第3节：用户模型外键关联、定制化分页新增接口与 el-switch 开关剖析

### 十一、创建 user 应用与外键关联模型设计及迁移造数（00:00 - 13:27）

#### 补充:前端页面代码
```
<template>  
  <div class="container">  
    <!--    搜索区域-->  
    <div class="search">  
      <el-form :inline="true" :model="searchForm" class="demo-form-inline" ref="ruleForm">  
        <el-form-item label="用户名" prop="username">  
          <el-input v-model="searchForm.username" placeholder="用户名"></el-input>  
        </el-form-item>        <el-form-item label="邮箱" prop="email">  
          <el-input v-model="searchForm.email" placeholder="邮箱"></el-input>  
        </el-form-item>        <el-form-item label="状态" prop="is_active">  
          <el-select v-model="searchForm.is_active" placeholder="状态">  
            <el-option label="正常" value="1"></el-option>  
            <el-option label="禁用" value="0"></el-option>  
          </el-select>        </el-form-item>        <el-form-item>          <el-button type="primary" @click="onSubmit">查询</el-button>  
          <el-button type="primary" @click="resetForm('ruleForm')">重置</el-button>  
        </el-form-item>      </el-form>    </div>    <div class="header">  
      <el-button type="primary" plain size="small" @click="showAddForm">新增</el-button>  
      <el-button type="danger" plain size="small" @click="batchDelete">批量删除</el-button>  
    </div>    <div class="table">  
      <el-table        :data="tableData"  
        @selection-change="handleSelectionChange"  
        style="width: 100%"  
      >  
        <el-table-column          type="selection"  
          width="55"  
        >  
        </el-table-column>        <el-table-column          prop="username"  
          label="用户名"  
        >  
        </el-table-column>        <el-table-column          prop="nickname"  
          label="昵称"  
        >  
        </el-table-column>        <el-table-column          prop="age"  
          label="年龄"  
        >  
        </el-table-column>        <el-table-column          prop="email"  
          label="邮箱"  
        >  
        </el-table-column>        <el-table-column          prop="role_name"  
          label="角色"  
        >  
        </el-table-column>        <el-table-column          prop="dept_name"  
          label="部门"  
        >  
        </el-table-column>        <el-table-column          prop="is_active"  
          label="状态"  
        >  
          <template slot-scope="scope">  
            <el-switch              v-model="scope.row.is_active"  
              :active-value="1"  
              :inactive-value="0"  
              @change="changeState(scope.row)"  
              active-text="正常"  
              inactive-text="禁用"  
              active-color="#13ce66"  
              inactive-color="#ff4949"  
            >  
            </el-switch>          </template>        </el-table-column>        <el-table-column label="操作" width="240">  
          <template slot-scope="scope">  
            <el-button              size="mini"  
              @click="handleEdit(scope.$index, scope.row)"  
            >编辑  
            </el-button>  
            <el-button              size="mini"  
              type="danger"  
              @click="handleDelete(scope.$index, scope.row)"  
            >删除  
            </el-button>  
            <el-button              size="mini"  
              type="warning"  
              @click="handleResetPassword(scope.$index, scope.row)"  
            >密码重置  
            </el-button>  
          </template>        </el-table-column>      </el-table>    </div>    <div class="paginator">  
      <el-pagination        @size-change="handleSizeChange"  
        @current-change="handleCurrentChange"  
        :current-page="currentPage"  
        :page-sizes="[5,10, 20, 30, 40]"  
        :page-size=size  
        layout="total, sizes, prev, pager, next, jumper"  
        :total=total  
      >  
      </el-pagination>    </div>    <!--    弹窗-->  
    <div>  
      <el-dialog :title="title" :visible.sync="dialogFormVisible" @close="clearInfo">  
        <el-form :model="form" :rules="rules" ref="formData">  
          <el-form-item label="用户名" :label-width="formLabelWidth" prop="username">  
            <el-input v-model="form.username" autocomplete="off"></el-input>  
          </el-form-item>          <el-form-item label="昵称" :label-width="formLabelWidth" prop="nickname">  
            <el-input v-model="form.nickname" autocomplete="off"></el-input>  
          </el-form-item>  
          <el-form-item label="状态" :label-width="formLabelWidth" prop="is_active">  
            <el-select v-model="form.is_active" placeholder="请选择" style="width: 100%">  
              <el-option selected label="正常" :value="1"></el-option>  
              <el-option label="禁用" :value="0"></el-option>  
            </el-select>          </el-form-item>  
          <el-form-item label="邮箱" :label-width="formLabelWidth" prop="email">  
            <el-input v-model="form.email" autocomplete="off"></el-input>  
          </el-form-item>  
          <el-form-item label="年龄" :label-width="formLabelWidth" prop="age">  
            <el-input v-model="form.age" autocomplete="off"></el-input>  
          </el-form-item>          <el-form-item label="部门" :label-width="formLabelWidth" prop="dept_id">  
            <el-select v-model="form.dept_id" placeholder="请选择" style="width: 100%">  
              <el-option                v-for="dept in depts"  
                :key="dept.id"  
                :label="dept.name"  
                :value="dept.id"  
              >  
              </el-option>            </el-select>          </el-form-item>  
          <el-form-item label="角色" :label-width="formLabelWidth" prop="role_id">  
            <el-select v-model="form.role_id" placeholder="请选择" style="width: 100%">  
              <el-option                v-for="role in roles"  
                :key="role.id"  
                :label="role.role_zh"  
                :value="role.id"  
              >  
              </el-option>            </el-select>          </el-form-item>        </el-form>        <div slot="footer" class="dialog-footer">  
          <el-button @click="dialogFormVisible = false">取 消</el-button>  
          <el-button type="primary" @click="submitForm">确 定</el-button>  
        </div>      </el-dialog>    </div>  </div></template>  
  
<script>  
export default {  
  name: 'index',  
  data() {  
    return {  
      multipleSelection: [],  
      roles: [],  
      depts: [],  
      title: '新增',  
      dialogFormVisible: false,  
      formLabelWidth: '80px',  
      currentPage: 1,  
      size: 5,  
      total: 0,  
      tableData: [],  
      searchForm: {  
        'username': '',  
        'is_active': '',  
        'email': ''  
      },  
      form: {  
        'username': '',  
        'nickname': '',  
        'is_active': 1,  
        'age': '',  
        'email': '',  
        'role_id': '',  
        'dept_id': ''  
      },  
      rules: {  
        username: [  
          {required: true, message: '请输入用户名', trigger: 'blur'}  
        ],  
        nickname: [  
          {required: true, message: '请输入昵称', trigger: 'blur'}  
        ],  
        is_active: [  
          {required: true, message: '请选择用户状态', trigger: 'blur'}  
        ],  
        age: [  
          {required: true, message: '请输入年龄', trigger: 'blur'}  
        ],  
        email: [  
          {required: true, message: '请输入邮箱', trigger: 'blur'}  
        ],  
        role: [  
          {required: true, message: '请选择角色', trigger: 'blur'}  
        ],  
        dept: [  
          {required: true, message: '请选择部门', trigger: 'blur'}  
        ]  
      }  
    }  
  },  
  methods: {  
    // 改变用户状态  
    changeState(row) {  
      // 改变用户状态  {'id':id,'is_active':is_active}  
    },  
    // 重置 搜索表单数据  
    resetForm(formName) {  
      this.$refs[formName].resetFields()  
      this.currentPage = 1  
      this.tableDataPage()  
    },  
    // 搜索  
    onSubmit() {  
      this.currentPage = 1  
      this.tableDataPage()  
    },  
    // 批量删除  
    batchDelete() {  
      if (this.multipleSelection.length == 0) {  
        this.$notify.warning('请至少选择一条数据')  
        return  
      }  
      this.$confirm('此操作将永久删除数据, 是否继续?', '提示', {  
        confirmButtonText: '确定',  
        cancelButtonText: '取消',  
        type: 'warning'  
      }).then(() => {  
        // 发送异步请求  
  
      }).catch(() => {  
        this.$notify({  
          type: 'info',  
          message: '已取消删除'  
        })  
      })  
    },  
    handleSelectionChange(val) {  
      // 将选中行id 存储在multipleSelection [1,2,3]  
      this.multipleSelection = val.map(item => item.id)  
    },  
    showAddForm() {  
      //获取部门列表数据  
  
      // 获取角色列表数据  
  
      this.dialogFormVisible = true  
    },  
    clearInfo() {  
      this.form = {  
        'username': '',  
        'nickname': '',  
        'is_active': 1,  
        'age': '',  
        'email': '',  
        'role_id': '',  
        'dept_id': ''  
      }  
      this.depts = []  
      this.roles = []  
      // 清空校验规则  
      this.$refs.formData.clearValidate()  
      this.title = '新增'  
    },  
    submitForm() {  
      this.$refs.formData.validate(val => {  
        if (val) {  
          if (this.form.id) {  
            //编辑  
  
          } else {  
            // 新增  
  
          }  
        } else {  
          this.$notify.warning('请填写完整的表单数据')  
        }  
      })  
    },  
    handleSizeChange(val) {  
      this.size = val  
      this.tableDataPage()  
    },  
    handleCurrentChange(val) {  
      this.currentPage = val  
      this.tableDataPage()  
    },  
    handleEdit(index, row) {  
      this.title = '编辑'  
      this.dialogFormVisible = true  
      //获取部门列表数据  
  
      // 获取角色列表数据  
  
      // 发送异步请求 获取用户信息  
  
    },  
    handleDelete(index, row) {  
      this.$confirm('此操作将永久删除数据, 是否继续?', '提示', {  
        confirmButtonText: '确定',  
        cancelButtonText: '取消',  
        type: 'warning'  
      }).then(() => {  
        // 发送异步请求删除数据  
        let ids = [row.id]  
  
      }).catch(() => {  
        this.$notify({  
          type: 'info',  
          message: '已取消删除'  
        })  
      })  
  
    },  
  
    handleResetPassword(index, row) {  
      this.$confirm('此操作将永久重置用户密码, 是否继续?', '提示', {  
        confirmButtonText: '确定',  
        cancelButtonText: '取消',  
        type: 'warning'  
      }).then(() => {  
        // 发送异步请求重置用户密码  
  
      }).catch(() => {  
        this.$notify({  
          type: 'info',  
          message: '已取消重置'  
        })  
      })  
    },  
    tableDataPage() {  
  
    }  
  },  
  created() {  
    this.tableDataPage()  
  }  
}  
</script>  
  
  
<style scoped lang="scss">  
.container {  
  padding: 20px;  
  box-sizing: border-box;  
}  
  
.header {  
  margin-top: 20px;  
  margin-bottom: 20px;  
}  
  
.paginator {  
  margin-top: 15px;  
}  
  
.search {  
  border-bottom: 1px solid #cccccc;  
  margin-top: 10px;  
}  
</style>
```

##### 11.1 需求拆解与创建 user 应用、路由注册

在浏览器打开 `http://localhost:9528/#/system/user` 的“用户管理”页面，当前列表暂无数据（共 `0` 条），表格表头包含复选框、`用户名`、`昵称`、`年龄`、`邮箱`、`角色`、`部门`、`状态`与`操作`。在着手设计后端表结构之前，我们先明确两项业务边界与字段对齐原则：

1. **密码字段（`password`）的展示与录入边界**：用户模块后续会对接登录认证，因此数据库必须存储 `password`；但在后台用户管理列表中**绝不向前端返回密码**（即便作为管理员也不应看到他人密码），新增用户表单中也无需管理员手动设置密码，后台后续只需统一初始化默认密码即可。
2. **字段命名与前端零改动对齐**：为了在后续联调时无需修改前端表单结构，我们在 WebStorm 中查看 `src/views/user/index.vue` 的 `data().form` 与校验规则 `rules`，直接按前端已约定好的字段名设计后端模型：

```
    'username': '',
    'nickname': '',
    'is_active': 1,
    'age': '',
    'email': '',
    'role_id': '',
    'dept_id': ''
```

回到后端 PyCharm 项目根目录 `django_vue_back2617`，先停掉正在运行的开发服务，在终端执行命令创建 `user` 应用：

```bash
python manage.py startapp user
```

应用生成后，依次完成两步基础注册与清理：

1. **注册应用与清理冗余文件**：删除 `user/admin.py`（以及用不到的 `tests.py`），在 `django_vue_back2617/settings.py` 的 `INSTALLED_APPS` 中注册 `"user"`：

```python
INSTALLED_APPS = [
    # "django.contrib.admin",
    # "django.contrib.auth",
    # "django.contrib.contenttypes",
    # "django.contrib.sessions",
    # "django.contrib.messages",
    # "django.contrib.staticfiles",
    "dept",
    # 注册跨域模块
    "corsheaders",
    "role",
    "user"
]
```

2. **搭建视图占位与配置根路由**：在 `user/views.py` 先定义空类 `UserView(View)`，随后在 `django_vue_back2617/urls.py` 中导入并绑定 `user/` 路径，后续所有与用户相关的请求均交由 `UserView` 统一分发：

```python
from django.urls import path
from dept.views import DeptView
from role.views import RolesView
from user.views import UserView

urlpatterns = [
    path("dept/", DeptView.as_view()),
    path("role/", RolesView.as_view()),
    path("user/", UserView.as_view())
]
```

---

##### 11.2 设计 User 模型：基础字段、默认头像与 PROTECT/CASCADE 外键

在 `user/models.py` 中编写 `User` 模型时，注意类继承直接使用 `models.Model`（不采纳 IDE 自动提示的 `AbstractUser`）。结合前端表格字段与后续扩展需求，我们在模型中重点考量以下设计：

1. **基础账号字段与唯一约束**：
   - `username`：登录账号，`max_length=255`，设置 `unique=True` 保证用户名全局唯一。
   - `password`：用户密码，`max_length=255`，不需要唯一约束。
   - `nickname`：登录成功后页面展示的昵称，`max_length=255`，允许不同用户同名。
   - `is_active`：账号启用状态，使用 `IntegerField(default=1)`；初始注释暂写为 `"状态 1 可用  2 不可用"`（后续在核对前端 `<el-switch>` 组件规范后统一调整为 `1` 与 `0`）。
   - `age`：年龄，使用 `IntegerField(default=18)`。
   - `email`：邮箱，`max_length=255`。
2. **预留默认头像（`avatar`）以便对接第三方存储**：
   - 登录后右上角需要加载用户头像，且后续课程会接入第三方文件存储服务来管理图片、视频等资源，因此数据库中只需保存头像的资源访问地址（URL）。
   - 我们参考已有项目库中的 `avatar` 字段设计，通过 `default` 指定一个默认头像 GIF 地址，保证新增用户未显式传头像时也能正常填充与渲染。
3. **跨表外键关联与 `on_delete` 删除保护策略**：
   - 从 `role.models` 导入 `Role`，从 `dept.models` 导入 `Department`，使用 `models.ForeignKey` 建立用户与角色、用户与部门的**多对一（一对多）**关联。
   - **角色外键采用 `models.PROTECT`**：当某个角色已经被用户占用时，受保护约束阻止直接删除该角色，防止用户权限指向悬空。
   - **部门外键采用 `models.CASCADE`**：采用级联策略，当部门被删除时，关联的用户记录随部门一并级联删除。
   - **列名的自动映射**：模型属性命名为 `role` 与 `dept` 时，Django ORM 会在底层数据表中自动生成 `role_id` 与 `dept_id` 两个外键列，正好与前端 `form` 里的 `'role_id'` 和 `'dept_id'` 保持一致。
4. **元数据配置（`class Meta`）**：指定表名 `db_table = 'user'`，并设置默认按主键倒序 `ordering = ['-id']`，使最新添加的用户在列表查询时排在最前面。

完整写入 `user/models.py` 的代码如下：

```python
from django.db import models
from role.models import Role
from dept.models import Department
"""
    'username': '',
    'nickname': '',
    'is_active': 1,
    'age': '',
    'email': '',
    'role_id': '',
    'dept_id': ''
"""


# Create your models here.
class User(models.Model):
    username = models.CharField(max_length=255, unique=True, verbose_name="用户名")
    password = models.CharField(max_length=255, verbose_name="密码")
    nickname = models.CharField(max_length=255, verbose_name="昵称")
    avatar = models.CharField(max_length=255, verbose_name="头像",
                              default="https://wpimg.wallstcn.com/f778738c-e4f8-4870-b634-56703b4acafe.gif")
    is_active = models.IntegerField(default=1, verbose_name="状态 1 可用  2 不可用")
    age = models.IntegerField(default=18, verbose_name="年龄")
    email = models.CharField(max_length=255, verbose_name="邮箱")

    role = models.ForeignKey(Role, on_delete=models.PROTECT)
    dept = models.ForeignKey(Department, on_delete=models.CASCADE)

    class Meta:
        db_table = 'user'
        ordering = ['-id']
```

---

##### 11.3 执行数据库迁移、Navicat 验表与造测试数据

模型编写完成后，在终端依次执行 `user` 应用的迁移脚本生成与迁移应用：

```bash
python manage.py makemigrations user
python manage.py migrate user
```

终端输出的迁移结果如下（确认生成 `0001_initial.py` 并成功创建 `User` 表）：

```
(django_vue_back) E:\PycharmProjects\python2617\django_vue_back2617>python manage.py makemigrations user
Migrations for 'user':
  user\migrations\0001_initial.py
    + Create model User

(django_vue_back) E:\PycharmProjects\python2617\django_vue_back2617>python manage.py migrate user
Operations to perform:
  Apply all migrations: user
Running migrations:
  Applying user.0001_initial... OK
```

打开 Navicat 刷新 `kgc2617` 数据库，右键 `user` 表查看“设计表”结构，可见共生成 10 个非空字段（`id` 为 `bigint(20)` 自增主键，外键自动命名为 `dept_id` 与 `role_id`，其余字段类型及长度与模型一一对应）：

| 字段名 | 类型 | 长度 | 非空 | 键 / 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `bigint` | `20` | 是 | 主键（PK），自增 |
| `username` | `varchar` | `255` | 是 | 用户名（唯一约束） |
| `password` | `varchar` | `255` | 是 | 密码 |
| `nickname` | `varchar` | `255` | 是 | 昵称 |
| `avatar` | `varchar` | `255` | 是 | 头像资源地址 |
| `is_active` | `int` | `11` | 是 | 账号状态（默认 `1`） |
| `age` | `int` | `11` | 是 | 年龄（默认 `18`） |
| `email` | `varchar` | `255` | 是 | 邮箱 |
| `dept_id` | `bigint` | `20` | 是 | 关联 `department` 表外键 |
| `role_id` | `bigint` | `20` | 是 | 关联 `role` 表外键 |

> **扩展说明**：实际业务中也可根据需要补充 `created_time` 与 `update_time` 字段，但当前前端用户列表无需展示时间戳，本节暂保持上述 10 个核心字段不改动表结构。

为了方便紧接着调试分页查询接口，我们在 Navicat 中手动录入两条初始测试数据（密码暂用明文 `123456`，`avatar` 直接粘贴默认头像 URL）：

| `id` | `username` | `password` | `nickname` | `avatar` | `is_active` | `age` | `email` | `dept_id` | `role_id` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `user1` | `123456` | `user1` | `https://wpimg.wallstcn.com/f778738c-e4f8-4870-b634-56703b4acafe.gif` | `1` | `20` | `user1@139.com` | `1` | `1` |
| `2` | `user2` | `123456` | `user2` | `https://wpimg.wallstcn.com/f778738c-e4f8-4870-b634-56703b4acafe.gif` | `1` | `21` | `user2@139.com` | `2` | `2` |

---

#### 十二、UserView 架构搭建、跨表关联字段组装与新增异常防护（13:28 - 29:45）

##### 12.1 UserView CBV 骨架与为什么不能直接返回 .values()

回到 `user/views.py`，我们继续采用继承自 `django.views.View` 的类视图（CBV）模式，在 `UserView` 中预置 `get`、`post`、`put`、`delete` 四个请求方法。

- **为什么选择 CBV 而非纯函数视图（FBV）？**：如果使用 FBV，每增加一个操作（分页、新增、修改、删除）就得在 `urls.py` 中配置一条路由，配置非常繁琐；而使用 CBV 只需在 `urls.py` 映射一条 `path("user/", UserView.as_view())`，再在 `post` 中通过 URL 查询参数 `action = request.GET.get('action')` 区分不同业务分支（如 `'page'`、`'add'`）即可。

在编写 `action == 'page'` 的初始逻辑时，如果沿用单表查询的习惯，我们可能会先写出下面这种两行代码式的写法：

```python
from django.views import View
from utils.customer_utils import CustomerUtils
from .models import User


# Create your views here.
class UserView(View):
    def get(self, request):
        pass

    def post(self, request):
        action = request.GET.get('action')
        if action == 'page':
            users = list(User.objects.all().values())
            return CustomerUtils.response_page_data(request, users)
        elif action == 'add':
            pass

    def put(self, request):
        pass

    def delete(self, request):
        pass
```

但仔细分析后会发现，**直接返回 `User.objects.all().values()` 在用户模块中行不通**，原因有两点：

1. **前后端分离下无法靠模板点语法解析外键名**：`.values()` 查出来的字典里只包含外键 ID（`role_id` 和 `dept_id`），并没有角色名称和部门名称。在传统不分离的 Django 模板中，前端可以直接通过 `user.role.role_zh` 点语法跨表取值；但在前后端分离架构中，后端只向 Vue 返回 JSON 数据，前端拿到的纯 JSON 无法执行 ORM 关联查询。因此后端必须在返回前将 `role_name` 和 `dept_name` 预先提取组装好。
2. **敏感字段 `password` 必须剔除**：`.values()` 会把表中所有字段（包括 `password`）一并序列化返回，不符合管理员也不可查看他人密码的安全要求。

---

##### 12.2 user_page 关联字段提取与字典列表组装

基于上述原因，我们将分页逻辑抽离到实例方法 `self.user_page(self, request)` 中。实现步骤如下：

1. 调用 `users = User.objects.all()` 获取 `User` 模型实例集合（保留模型对象形态，不要转 `.values()`，这样才能继续通过对象属性进行跨表点访问）。
2. 初始化空列表 `user_lst = list()`，遍历 `for user in users:`：
   - 新建空字典 `user_dict = {}`；
   - 利用外键正向关联查询分别拿到中文角色名与部门名：`role_name = user.role.role_zh`、`dept_name = user.dept.dept_name`；
   - 依次将 `role_name`、`dept_name`、`id`、`username`、`nickname`、`age`、`avatar`、`email`、`is_active` 组装入 `user_dict`（刻意跳过 `password`），再追加进 `user_lst`。
3. 调用统一分页工具 `CustomerUtils.response_page_data(request, user_lst)` 完成切片并返回标准分页 JSON。

重构后的 `post` 分发与 `user_page` 实现如下：

```python
    def post(self, request):
        action = request.GET.get('action')
        if action == 'page':
            return self.user_page(request)
        elif action == 'add':
            pass

    def put(self, request):
        pass

    def delete(self, request):
        pass

    def user_page(self, request):
        users = User.objects.all()
        user_lst = list()
        for user in users:
            user_dict = {}
            role_name = user.role.role_zh
            dept_name = user.dept.dept_name
            user_dict['role_name'] = role_name
            user_dict['dept_name'] = dept_name
            user_dict['id'] = user.id
            user_dict['username'] = user.username
            user_dict['nickname'] = user.nickname
            user_dict['age'] = user.age
            user_dict['avatar'] = user.avatar
            user_dict['email'] = user.email
            user_dict['is_active'] = user.is_active
            user_lst.append(user_dict)
        return CustomerUtils.response_page_data(request, user_lst)
```

---

##### 12.3 新增用户接口（action == 'add'）与 IntegrityError 唯一性防护

与查询列表时需要反向拼接名称不同，**新增用户（`action == 'add'`）**的数据流向正好相反：前端新增弹窗中通过部门下拉框、角色下拉框选中的本身就是外键 ID（`dept_id` 与 `role_id`），加上 `username`、`nickname`、`is_active`、`age`、`email` 等，所有键名都可以直接映射到 `User` 模型字段上。

因此，在 `elif action == 'add':` 分支中：

1. 使用 `user_dict = CustomerUtils.get_params(request)` 解析请求体 JSON 参数字典。
2. 通过字典解包 `User(**user_dict).save()` 直接写入数据库，成功后返回 `CustomerUtils.response_json_data(ResponseResult.success())`。
3. **唯一键冲突捕获**：因为 `User.username` 设置了 `unique=True`，若传入已存在的用户名，底层数据库驱动会抛出 `django.db.IntegrityError`。我们从 `django.db` 导入 `IntegrityError`，使用 `try ... except IntegrityError as e:` 拦截该异常，并返回友好错误提示 `ResponseResult.failure(message="用户名重复")`。

至此，`user/views.py` 的完整代码定型如下：

```python
from django.views import View
from utils.customer_utils import CustomerUtils
from .models import User
from utils.response_result import ResponseResult
from django.db import IntegrityError


# Create your views here.
class UserView(View):
    def get(self, request):
        pass

    def post(self, request):
        action = request.GET.get('action')
        if action == 'page':
            return self.user_page(request)
        elif action == 'add':
            user_dict = CustomerUtils.get_params(request)
            try:
                User(**user_dict).save()
                return CustomerUtils.response_json_data(ResponseResult.success())
            except IntegrityError as e:
                return CustomerUtils.response_json_data(ResponseResult.failure(message="用户名重复"))

    def put(self, request):
        pass

    def delete(self, request):
        pass

    def user_page(self, request):
        users = User.objects.all()
        user_lst = list()
        for user in users:
            user_dict = {}
            role_name = user.role.role_zh
            dept_name = user.dept.dept_name
            user_dict['role_name'] = role_name
            user_dict['dept_name'] = dept_name
            user_dict['id'] = user.id
            user_dict['username'] = user.username
            user_dict['nickname'] = user.nickname
            user_dict['age'] = user.age
            user_dict['avatar'] = user.avatar
            user_dict['email'] = user.email
            user_dict['is_active'] = user.is_active
            user_lst.append(user_dict)
        return CustomerUtils.response_page_data(request, user_lst)
```

---

#### 十三、Apifox 联调用户分页、新增测试与邮箱唯一扩展设计（29:46 - 37:24）

##### 13.1 Apifox 测试分页查询接口（第 1 页与第 2 页）

启动 Django 开发服务器，打开 Apifox 新建接口调试 `POST http://localhost:8000/user/`：

1. **Query 参数设置**：在 `Params` 选项卡添加 `action = page`。
2. **第 1 页查询测试**：在 `Body` 选择 `JSON`，先测试每页 1 条、第 1 页的数据：

```
{
    "page":1,
    "size":1
}
```

点击发送后接口返回 HTTP `200`，响应结果如下：

```
{
    "code": 20000,
    "message": "操作成功",
    "data": {
        "total": 2,
        "table_data": [
            {
                "role_name": "管理员",
                "dept_name": "研发部",
                "id": 2,
                "username": "user2",
                "nickname": "user2",
                "age": 21,
                "avatar": "https://wpimg.wallstcn.com/f778738c-e4f8-4870-b634-56703b4acafe.gif",
                "email": "user2@139.com",
                "is_active": 1
            }
        ]
    }
}
```

可以看到三个预期效果均已达成：
- 因为模型 `Meta` 配置了 `ordering = ['-id']`，`id: 2`（`user2`）排在第 1 页首位；
- `role_name`（`"管理员"`）与 `dept_name`（`"研发部"`）成功通过外键关联解析；
- 返回字段中完全不包含 `password`。

3. **第 2 页翻页验证**：将请求体改为 `"page": 2`、`"size": 1` 再次发送，返回 `"total": 2`，`table_data` 准确切出 `id: 1` 的 `user1`（`"role_name": "普通用户"`，`"dept_name": "市场部"`）：

```
{
    "code": 20000,
    "message": "操作成功",
    "data": {
        "total": 2,
        "table_data": [
            {
                "role_name": "普通用户",
                "dept_name": "市场部",
                "id": 1,
                "username": "user1",
                "nickname": "user1",
                "age": 20,
                "avatar": "https://wpimg.wallstcn.com/f778738c-e4f8-4870-b634-56703b4acafe.gif",
                "email": "user1@139.com",
                "is_active": 1
            }
        ]
    }
}
```

---

##### 13.2 Apifox 新增用户 user3、JSON 逗号排错与 email 唯一扩展

验证完分页接口后，我们将 Apifox 的 Query 参数 `action` 改为 `add`，准备写入第三条用户记录 `user3`。直接复用上面返回对象的字段结构作为请求体模板：把 `role_name`/`dept_name` 替换为 `role_id: 1` 和 `dept_id: 1`，删掉自增主键 `id`，补充 `"password": "123456"`，并将邮箱设为 `user3@139.com`。

- **关于 `email` 唯一性约束的业务扩展思考**：在后续设计中，修改密码除了支持“输入原密码改密”之外，还会实现“向绑定邮箱发送验证码改密”的场景；为了保证邮箱可以作为识别用户的有效标识，实际开发中建议给 `email` 字段也加上 `unique=True` 约束，确保账号邮箱不重复。
- **排错实战：遗漏 JSON 逗号引发 `JSONDecodeError`**：首次构造请求体时，我们在 `"password":"123456"` 行尾漏掉了一个英文逗号 `,`：

```
{
    "role_id":1,
    "dept_id": 1,
    "username": "user3",
    "password":"123456"
    "nickname": "user3",
    "age": 30,
    "avatar": "https://wpimg.wallstcn.com/f778738c-e4f8-4870-b634-56703b4acafe.gif",
    "email": "user3@139.com",
    "is_active": 1
}
```

发送请求后后端返回 `500`，Preview 面板直接报出 JSON 解析异常：

```
JSONDecodeError at /user/
Expecting ',' delimiter: line 6 column 5 (char 95)
```

按照报错位置（第 6 行第 5 列前缺少分隔逗号）在 `"password":"123456"` 末尾补上 `,` 后重新发送，接口立刻返回成功响应：

```
{
    "code": 20000,
    "message": "操作成功"
}
```

随后我们把 Query 参数 `action` 切回 `page`，在 Body 中传入 `"page": 1`、`"size": 2` 复查分页列表，返回 `total` 已更新为 `3`，且刚刚新增的 `user3`（`id: 3`）出现在第 1 页第一条：

```
{
    "code": 20000,
    "message": "操作成功",
    "data": {
        "total": 3,
        "table_data": [
            {
                "role_name": "普通用户",
                "dept_name": "市场部",
                "id": 3,
                "username": "user3",
                "nickname": "user3",
                "age": 30,
                "avatar": "https://wpimg.wallstcn.com/f778738c-e4f8-4870-b634-56703b4acafe.gif",
                "email": "user3@139.com",
                "is_active": 1
            },
            {
                "role_name": "管理员",
                "dept_name": "研发部",
                "id": 2,
                "username": "user2",
                "nickname": "user2",
                "age": 21,
                "avatar": "https://wpimg.wallstcn.com/f778738c-e4f8-4870-b634-56703b4acafe.gif",
                "email": "user2@139.com",
                "is_active": 1
            }
        ]
    }
}
```

> **演进提示**：目前我们先把基础的分页查询和新增打通，后续还会继续改造 `user_page` 接口，使其与搜索区域的条件筛选（用户名、邮箱、状态）共用同一接口。

---

#### 十四、用户表格结构导读与 Element UI `<el-switch>` 开关详解（37:25 - 43:56）

##### 14.1 核对 views/user/index.vue 表格列与前后端字段对齐

后端分页与新增接口通过 Apifox 验证后，我们回到前端工程 `vue_admin_2617` 的 `src/views/user/index.vue` 中逐列核对表格结构（当前仅做代码导读与字段核对，暂不改动前端文件）：

```
        <el-table-column
          type="selection"
          width="55"
        >
        </el-table-column>
        <el-table-column
          prop="username"
          label="用户名"
        >
        </el-table-column>
        <el-table-column
          prop="nickname"
          label="昵称"
        >
        </el-table-column>
        <el-table-column
          prop="age"
          label="年龄"
        >
        </el-table-column>
        <el-table-column
          prop="email"
          label="邮箱"
        >
        </el-table-column>
        <el-table-column
          prop="role_name"
          label="角色"
        >
        </el-table-column>
        <el-table-column
          prop="dept_name"
          label="部门"
        >
        </el-table-column>
```

对照每一列的 `prop` 可以看到：
- 首列通过 `type="selection"` 渲染多选复选框，用于支撑后续的“批量删除”操作；
- 中间四列依次绑定 `username`、`nickname`、`age`、`email`；
- 角色与部门列绑定 `prop="role_name"` 与 `prop="dept_name"`，与我们在 `UserView.user_page` 中手工组装的字典键名严丝合缝。

---

##### 14.2 `<el-switch>` 开关核心属性拆解与状态值 1/0 统一

表格的“状态”列（`prop="is_active"`）并没有枯燥地打印数字 `1` 或 `0`，而是通过插槽嵌套了 Element UI 的 `<el-switch>` 开关组件：

```
        <el-table-column
          prop="is_active"
          label="状态"
        >
          <template slot-scope="scope">
            <el-switch
              v-model="scope.row.is_active"
              :active-value="1"
              :inactive-value="0"
              @change="changeState(scope.row)"
              active-text="正常"
              inactive-text="禁用"
              active-color="#13ce66"
              inactive-color="#ff4949"
            >
            </el-switch>
          </template>
        </el-table-column>
```

- **为什么在表格中直接放 `<el-switch>`？**：如果仅为了修改用户的“正常/禁用”状态就点击“编辑”按钮，不仅需要弹出表单并回显全部字段，操作路径过长；而在行内嵌入 `<el-switch>` 既能直观展示状态，又提供了单点快捷切换与事件回调，直接触发局部状态更新请求即可。

对照 Element UI 2.15.14 官方文档（`element.eleme.cn/#/zh-CN/component/switch`），该 `<el-switch>` 中各属性与事件的含义如下表：

| 属性 / 事件 | 当前配置 | 核心作用说明 |
| :--- | :--- | :--- |
| `v-model` | `"scope.row.is_active"` | 双向绑定当前行用户的 `is_active` 字段，负责列表初始回显与切换同步 |
| `:active-value` | `"1"` | 开关打开（激活）时对应的数值；加冒号 `:` 以绑定数字 `1` 而非布尔默认值 `true` |
| `:inactive-value` | `"0"` | 开关关闭（禁用）时对应的数值；加冒号 `:` 以绑定数字 `0` 而非布尔默认值 `false` |
| `active-text` | `"正常"` | switch 打开时的文字描述，展示在开关右侧提示用户 |
| `inactive-text` | `"禁用"` | switch 关闭时的文字描述，展示在开关左侧提示用户 |
| `active-color` | `"#13ce66"` | switch 打开时的背景填充色（文档默认值为 `#409EFF`） |
| `inactive-color` | `"#ff4949"` | switch 关闭时的背景填充色（文档默认值为 `#C0CCDA`） |
| `@change` | `"changeState(scope.row)"` | switch 状态发生变化时的回调函数，用户点击开关时立即触发并传入当前行数据 |

- **前后端状态枚举值统一（`1/2` -> `1/0`）**：核对完上述 `:active-value="1"` 与 `:inactive-value="0"` 后，我们发现之前在 `user/models.py` 中 `is_active` 的 `verbose_name` 写成了 `"状态 1 可用  2 不可用"`。为了让后端模型注释说明与前端传值标准保持完全一致，我们回到 PyCharm 修改 `user/models.py` 第 23 行的解释说明（仅修改提示字符串，不影响已有数值逻辑）：

```python
    is_active = models.IntegerField(default=1, verbose_name="状态 1 可用  0 不可用")
```

> **学习方法提示**：使用 Element UI 等前端组件库时，遇到自定义数值映射、文本提示、颜色定制或事件回调，不需要死记硬背或凭空猜测，直接查阅官方文档的 `Attributes` 与 `Events` 参数表即可精准配置。

