
### 八、资源上传链路验证、删除业务拆解与前端 sourceDelete 接口对接（00:00 - 10:39）

#### 8.1 双步上传链路复盘与“桌面图片”实测及三模块联动关系

在正式编写资源删除与文件下载功能前，我们先对“资源中心 -> 文件上传”模块已经打通的**双步解耦上传架构**进行复盘与回归测试：

1. **云端直传存文件本体**：在上传弹窗中选择本地文件时，前端先请求后台获取七牛云上传凭证 `token`，再利用时 间戳生成唯一文件名 `fileKey`，直接将二进制文件上传至七牛云对象存储空间 `ai2617`，同时把计算好的文件大小 `size`（单位 KB）与云端文件名 `key`（视频资源还包含封面文件名 `cover_key`）动态挂载到 `this.form` 中。
2. **后台接口存元数据记录**：点击弹窗“确定”按钮后，前端将标题 `title`、文件类型 `file_type`、文件大小 `size`、云端键名 `key`（及 `cover_key`）提交至 Django 后台，结合请求头 `X-Token` 解析出的当前登录用户名写入 `publisher`，持久化到本地 MySQL 的 `source` 表。

为了验证现有链路运行正常，我们登录七牛云控制台进入“对象存储 -> 空间管理 -> `ai2617` -> 文件管理”（此时空间内共有 `1797648526032.txt`、`1797648877030.png`、`1797648888881.mp4` 三个历史文件），随后在前端页面 `http://localhost:9528/#/source/upload` 执行一次图片上传测试：

- 先截取一张蓝色壁纸图片保存到桌面（命名为 `1.png`）；
- 点击页面左上角“上传”按钮，填写标题为 `桌面图片`，选择资源类型为“图片”（对应值 `picture`），点击上传并选中桌面的 `1.png`；
- 待蓝色进度条推进至 `100%` 后点击“确定”，列表顶部随即新增 `桌面图片` 记录（类型 `picture`、大小 `575` KB、发布人 `admin`、发布时间 `2026-12-21`），七牛云 `ai2617` 空间中也同步出现了第 4 个文件 `1797831267320.png`（实际体积 `574.36 KB`，前端通过 `Math.ceil` 向上取整记录为 `575`）。

结合左侧导航栏，我们需要从全局视角理清三个关联模块的职责划分与数据流向：

| 模块路由与菜单                             | 核心职责与权限边界                                       | 底层数据源关系                                                                       |
| :---------------------------------- | :---------------------------------------------- | :---------------------------------------------------------------------------- |
| `资源中心 -> 文件上传`（`#/source/upload`）   | 面向管理员或具备上传管理权限的角色，负责上传新资源（视频需额外上传封面）及删除失效资源     | 读写 `source` 表全量类型资源（`text` / `picture` / `video`），同步操作七牛云 `ai2617` 空间         |
| `资源中心 -> 文件下载`（`#/source/download`） | 与上传页拆分为两个独立菜单以便于精细化权限控制；面向普通用户展示资源分页列表并提供本地下载入口 | 共用 `source` 表全量资源分页接口（`source/?action=page`），前端直连七牛云外链拉取文件                    |
| `在线学习`（`#/online/study`）            | 以图文卡片网格形式展示课程视频封面、标题与浏览量，点击播放按钮在线播放视频           | 同样读取 `source` 表，但仅筛选 `file_type = 'video'` 的视频记录，依赖上传阶段保存的 `cover_key` 渲染卡片封面 |

#### 8.2 资源删除业务拆解：为什么删库记录必须同步清理七牛云双文件

在以往编写用户、角色、班级等常规 CRUD 模块时，“删除”操作只需把当前行的主键 `id` 传给后台，从 MySQL 数据库表中删掉对应记录即可。但在对接了第三方对象存储的资源模块中，**绝不能只删数据库记录而不删云端文件**：

- **避免云存储孤儿文件堆积**：用户在系统内检索、下载或在线观看资源的唯一入口都依赖于 MySQL `source` 表中的元数据记录（其中保存了七牛云文件名 `key` 与 `cover_key`）。一旦数据库记录被删除，前端任何页面都不可能再访问到这份云端文件；若文件仍滞留在七牛云存储空间中，就会变成永久占用存储配额与计费容量的垃圾文件。
- **区分普通资源与视频资源的双文件清理：
  - 若待删除记录是**普通资源**（如文本 `text`、图片 `picture`），其 `cover_key` 字段为空，只需根据 `key` 删除七牛云上的主资源文件（1 个云端文件）；
  - 若待删除记录是**视频资源**（`video`），上传时向七牛云存储了视频本体 `key` 与视频封面 `cover_key` 两个独立对象，删除时必须同时判断并把主视频与封面图一并从七牛云移除（2 个云端文件），最后再删除数据库行记录。

#### 8.3 封装前端 sourceDelete 接口与 upload.vue 删除确认回调对接

理清删除链路后，我们先从前端入手完成接口定义与事件绑定。查看 `src/api/source/index.js` 当前已有的三个接口（只读基线参考）：

```
import instance from '@/utils/request'

//资源列表查询 Promise
export const sourcePage = (formdata) => instance.post('source/?action=page',formdata)
export  const  getQiNiuToken = () =>instance.get('source/?action=token')
export  const  sourceAdd = (formData) =>instance.post('source/?action=add',formData)
```

我们在 `src/api/source/index.js` 末尾新增 `sourceDelete` 方法，采用 `instance.delete` 发送 HTTP `DELETE` 请求，并通过 `{ params: { id: id } }` 将待删除记录的主键 `id` 作为 URL 查询参数传给后端（虽然 `source/` 下只有一个 `DELETE` 动作，不带 `action` 也能在 `SourceView.delete` 中接收，但保留 `?action=delete` 能与同模块其他接口风格保持统一）：

```javascript
export const  sourceDelete = (id)=>instance.delete('source/?action=delete',{params:{id:id}})
```

随后打开 `src/views/template/upload.vue`，查看表格操作列与 `methods` 中预留的 `handleDelete(row)` 骨架（只读基线参考）：

```
// 删除
handleDelete(row) {
  this.$confirm('此操作将永久删除该数据, 是否继续?', '删除', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {   // 确定
    let {id} = row
    // 发送异步请求

  })
},
```

我们在 `<script>` 顶部从 `@/api/source` 补充导入 `sourceDelete`，并在 `this.$confirm` 的 `.then()` 确认回调中直接复用已解构出的局部变量 `id` 调用 `sourceDelete(id)`。由于删除操作不涉及弹窗关闭，只需在删除成功后通过 `this.$message.success(res.message)` 弹出提示，并调用 `this.sourcePageData()` 重新加载当前页表格数据即可：

```javascript
import * as qiniu from 'qiniu-js'
import {getQiNiuToken, sourceAdd, sourceDelete, sourcePage} from '@/api/source'
```

补全后的 `handleDelete(row)` 方法如下：

```javascript
// 删除
handleDelete(row) {
  this.$confirm('此操作将永久删除该数据, 是否继续?', '删除', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {   // 确定
    let {id} = row
    // 发送异步请求
    sourceDelete(id).then(res => {
      this.$message.success(res.message)
      this.sourcePageData()
    })
  })
},
```

---

### 九、后端 SourceView.delete 双文件联动删除实现与三端核验造数

#### 9.1 先查后删时序设计与 SourceView.delete 双字段分支清理实现

前端 `DELETE` 请求发出后，我们切换到后端 PyCharm 中的 `source/views.py`，在类视图 `SourceView(View)` 内补充 `delete(self, request)` 方法来承接请求。

这里最核心的工程约束是**必须严格遵守“先查元数据 -> 再删七牛云文件 -> 最后删数据库记录”的执行顺序**：

1. **为什么不能直接 `Source.objects.filter(id=id).delete()`**：前端传过来的参数只有数据库自增主键 `id`（例如 `id = 8`），而七牛云对象存储并不知道本地数据库的 `id`，它只认存储空间里的文件名（即 `source.key` 与 `source.cover_key`，如 `1797648888881.mp4` 和 `1797648877030.png`）。如果一上来就把数据库记录删了，我们将彻底丢失这两个云端文件名，再也无法通知七牛云清理对应文件。
2. **健壮的空值与双字段校验**：
   - 先通过 `id = request.GET.get('id')` 提取查询字符串中的主键，并执行 `source = Source.objects.filter(id=id).first()` 获取模型实例；
   - 外层先判断 `if source:`，防止记录不存在时访问属性抛出 `AttributeError`；
   - 内层依次独立判断 `if source.key:` 与 `if source.cover_key:`：普通文件（如 `测试文本`、`桌面图片`）只有 `key` 为真值、`cover_key` 为空字符串，只会触发一次七牛云删除；视频文件（如 `小米工厂测试`）两个字段均为非空字符串，会先后删除主视频与封面图片；
   - 云端资源清理完毕后，再执行 `Source.objects.filter(id=id).delete()` 删除本地 MySQL 记录，并返回统一成功响应 `ResponseResult.success()`。

在 `source/views.py` 的 `SourceView` 中新增的 `delete` 方法完整代码如下：

```python
    def delete(self, request):
        id = request.GET.get('id')
        # 根据id 查询资源信息  key  cover_key
        source = Source.objects.filter(id=id).first()
        if source:
            # 删除具体资源
            if source.key:
                CustomerUtils.remove_qn_file(source.key)
            if source.cover_key:
                CustomerUtils.remove_qn_file(source.cover_key)
        # 删除数据库中的记录
        Source.objects.filter(id=id).delete()
        return CustomerUtils.response_json_data(ResponseResult.success())
```

#### 9.2 底层工具方法 CustomerUtils.remove_qn_file 回顾与对照

在调用 `CustomerUtils.remove_qn_file(...)` 时，我们可以打开之前在 `utils/customer_utils.py` 中参照七牛云 Python SDK 官方文档封装好的静态方法进行对照确认（只读基线代码）：

```
    @staticmethod
    def remove_qn_file(file_name):
        access_key = settings.QN_ACCESS_KEY
        secret_key = settings.QN_SECRET_KEY

        # 初始化Auth状态
        q = Auth(access_key, secret_key)

        # 初始化BucketManager
        bucket = BucketManager(q)

        # 你要测试的空间， 并且这个key在你空间中存在
        bucket_name = 'ai2617'
        # 删除bucket_name 中的文件 key
        bucket.delete(bucket_name, file_name)
        return True
```

可以看到，`remove_qn_file(file_name)` 内部已经读取 `settings` 中的密钥初始化了 `Auth` 与空间管理器 `BucketManager`，并锁定目标存储空间 `bucket_name = 'ai2617'`，底层调用 `bucket.delete(bucket_name, file_name)` 按文件名移除云端对象。因此视图层只需把 `source.key` 或 `source.cover_key` 作为 `file_name` 传入即可，无需重复编写任何鉴权代码。

#### 9.3 视频资源备份、三端联动删除核验与历史伪数据清理

在启动测试前，我们先打开 Navicat 查看 `kgc2617` 库下的 `source` 表数据现状（只读表结构与记录快照）：

```
id | title        | file_type | cover_key         | key               | size  | publisher | views | create_time
---+--------------+-----------+-------------------+-------------------+-------+-----------+-------+------------
1  | 小米工厂     | video     | 1792390111650.png | 1792390116696.mp4 | 88068 | admin     | 3     | 2026-10-19
2  | 小米工厂2    | video     | 1792390111650.png | 1792390116696.mp4 | 88068 | admin     | 3     | 2026-10-19
...（id 3~6 为小米工厂3 ~ 小米工厂6，系早期测试分页用的历史模拟数据，对应文件不在当前 ai2617 空间中）
7  | 测试文本     | text      | (Empty)           | 1797648526032.txt | 0     | admin     | 0     | 2026-12-19
8  | 小米工厂测试 | video     | 1797648877030.png | 1797648888881.mp4 | 88069 | admin     | 0     | 2026-12-19
9  | 桌面图片     | picture   | (Empty)           | 1797831267320.png | 575   | admin     | 0     | 2026-12-21
```

其中 `id = 8` 的 `小米工厂测试` 同时拥有真实的云端主视频 `1797648888881.mp4`（`86 MB`）和封面图 `1797648877030.png`（`1.55 MB`），用它来测试能够一次性覆盖“删主资源 + 删视频封面 + 删数据库行”三条分支：

1. **提前备份测试素材**：考虑到后续编写“在线学习”模块还需要重新上传视频素材，我们先在七牛云 `ai2617 / 文件管理` 列表中分别点击 `1797648888881.mp4` 与 `1797648877030.png` 右侧的“更多 -> 下载”，将两个文件下载到本地并剪切到桌面上备用。
2. **触发前端删除**：回到浏览器 `资源中心 -> 文件上传` 页面，点击 `小米工厂测试` 右侧的红色“删除”按钮，在确认弹窗中点击“确定”，页面顶部弹出绿色提示 `操作成功`。
3. **三端同步核验**：
   - **前端表格**：列表自动刷新，总条数由 `共 9 条` 变为 `共 8 条`，`小米工厂测试` 从表格中消失；
   - **MySQL 数据库**：在 Navicat 中刷新 `source` 表，`id = 8` 的记录已被物理删除；
   - **七牛云控制台**：回到七牛云 `ai2617 / 文件管理` 点击“刷新”，存储统计从 `共 4 个文件 共 88.11 MB 存储量` 立即变为 `共 2 个文件 共 574.36 KB 存储量`——`1797648888881.mp4` 与 `1797648877030.png` 两个对象已双双被精准移除，空间内仅剩 `1797648526032.txt`（`测试文本`）与 `1797831267320.png`（`桌面图片`）。
4. **清理早期分页伪数据**：接着我们在前端页面依次点击删除按钮，把 `id = 1 ~ 6` 的历史模拟数据（`小米工厂6` 至 `小米工厂`）全部删除清理，使本地数据库与七牛云空间严格保持一一对应（仅保留真实存在的 `桌面图片` 与 `测试文本` 两条记录）。

#### 9.4 重新上传真实视频与 Navicat 批量克隆 9 条视频数据

为了让紧接着要开发的“文件下载”分页列表与下节课的“在线学习”视频卡片列表拥有充足且链接真实可用的测试数据，我们执行“1 次真实上传 + 9 条 SQL 克隆”的数据准备流程：

1. **重新上传 1 条真实视频资源**：在 `文件上传` 页面点击“上传”，填写标题为 `小米工厂宣传片`，资源类型选择“视频”，视频封面选中桌面备份的 `1797648877030.png`（上传至 `100%`，生成新封面键名 `1797832454474.png`），视频资源选中桌面备份的 `1797648888881.mp4`（上传至 `100%`，生成新视频键名 `1797832459062.mp4`，大小 `88069` KB），点击“确定”完成入库（在 `source` 表中生成 `id = 10` 记录）。
2. **通过 Navicat 批量插入 9 条复用同一云端文件的视频记录**：在 Navicat 中右键 `id = 10` 的 `小米工厂宣传片` 记录，选择“复制为 -> Insert 语句”，打开“新建查询”窗口，去掉自增主键列 `'id'` 及其值 `10`，将 `VALUES` 复制扩展为 `小米工厂宣传片2` 至 `小米工厂宣传片10` 共 9 行（共享同一个真实有效的 `cover_key` 与 `key`，省去重复上传 9 次 86 MB 视频的耗时）：

```sql
INSERT INTO `kgc2617`.`source`(`title`, `file_type`, `cover_key`, `key`, `size`, `publisher`, `views`, `create_time`, `update_time`)
VALUES ('小米工厂宣传片2', 'video', '1797832454474.png', '1797832459062.mp4', 88069, 'admin', 0, '2026-12-21', '2026-12-21'),
('小米工厂宣传片3', 'video', '1797832454474.png', '1797832459062.mp4', 88069, 'admin', 0, '2026-12-21', '2026-12-21'),
('小米工厂宣传片4', 'video', '1797832454474.png', '1797832459062.mp4', 88069, 'admin', 0, '2026-12-21', '2026-12-21'),
('小米工厂宣传片5', 'video', '1797832454474.png', '1797832459062.mp4', 88069, 'admin', 0, '2026-12-21', '2026-12-21'),
('小米工厂宣传片6', 'video', '1797832454474.png', '1797832459062.mp4', 88069, 'admin', 0, '2026-12-21', '2026-12-21'),
('小米工厂宣传片7', 'video', '1797832454474.png', '1797832459062.mp4', 88069, 'admin', 0, '2026-12-21', '2026-12-21'),
('小米工厂宣传片8', 'video', '1797832454474.png', '1797832459062.mp4', 88069, 'admin', 0, '2026-12-21', '2026-12-21'),
('小米工厂宣传片9', 'video', '1797832454474.png', '1797832459062.mp4', 88069, 'admin', 0, '2026-12-21', '2026-12-21'),
('小米工厂宣传片10', 'video', '1797832454474.png', '1797832459062.mp4', 88069, 'admin', 0, '2026-12-21', '2026-12-21')
```

点击运行后，Navicat 输出 `Affected rows: 9`（耗时 `0.014s`）。刷新 `source` 表可见当前共有 `12` 条有效记录（`id = 7` 测试文本、`id = 9` 桌面图片，以及 `id = 10 ~ 19` 的 10 条小米工厂宣传片视频），每一条记录在七牛云 `ai2617` 空间中都对应着真实可访问的对象文件。

---

### 十、复用上传列表结构改造 download.vue 文件下载页面骨架

#### 10.1 从占位页到完整列表：整体迁移 upload.vue 并剥离上传冗余逻辑

“文件上传”模块闭环后，我们转向第二个子模块 `资源中心 -> 文件下载`，对应前端组件文件为 `src/views/template/download.vue`。打开该文件可见初始状态仅有一个静态占位标题（只读基线代码）：

```
<script>
export default {
  name: 'download'
}
</script>

<template>
  <h1>文件下载</h1>
</template>

<style scoped lang="scss">

</style>
```

从页面呈现上看，“文件下载”与“文件上传”展示的是完全相同的资源数据表（包含名称 `title`、文件类型 `file_type`、大小 `size`、发布人 `publisher`、发布时间 `create_time` 以及底部分页器 `<el-pagination>`），两者的差异仅仅是：

- “文件下载”页不需要左上角的“上传”按钮，也不需要上传表单弹窗 `<el-dialog>`；
- 表格最后一列“操作”中的红色“删除”按钮需要替换为蓝色朴素样式的“下载”按钮。

因此最高效的做法是将 `src/views/template/upload.vue` 全选复制覆盖到 `src/views/template/download.vue` 中，随后按“视图层 -> 依赖导入 -> 响应式状态 -> 方法集合”四步做减法瘦身：

1. **`<template>` 视图瘦身**：删去顶部的 `<div class="btn">...上传按钮...</div>` 以及底部的整个 `<el-dialog>...</el-dialog>` 上传弹窗，仅保留 `<el-table>` 与 `<el-pagination>`。
2. **`<script>` 导入瘦身**：移除不再需要的七牛云直传 SDK `import * as qiniu from 'qiniu-js'`，并将 `@/api/source` 的导入精简为仅保留分页查询接口 ***`import {sourcePage} from '@/api/source'`***（剔除 `getQiNiuToken`、`sourceAdd`、`sourceDelete`）。
3. **`data()` 状态瘦身**：删去上传凭证 `uptoken`、进度条 `percentage` / `coverPercentage`、文件类型过滤 `accept`、弹窗标题与开关 `title` / `dialogFormVisible`、表单宽度 `formLabelWidth`、校验规则 `rules`、多选数组 `multipleSelection` 及表单对象 `form`，只保留表格与分页必需的 5 个核心字段（`tableData`、`currentPage`、`pageSizes`、`pageSize`、`total`）。
4. **`methods` 方法瘦身**：删去弹窗打开与重置方法 `add()` / `clearInfo()`、表单入库方法 `upload()`、七牛云直传方法 `customUpload(data)` / `coverUpload(data)`，保留分页切换与列表加载方法 `handleSizeChange(val)`、`handleCurrentChange(val)`、`sourcePageData()` 以及 `created()` 生命周期钩子。

#### 10.2 改造操作列“下载”按钮、复用 sourcePage 分页接口与页面联调

在保留下来的 `<el-table>` 操作列中，我们将原本的 `type="danger"` 红色“删除”按钮改为带有 `plain` 朴素属性的 `type="primary"` 主色按钮，文字改为 `下载`，并将点击事件改为 `@click="download(scope.row)"`（把当前行完整数据对象 `scope.row` 传入 `download` 方法）：

```html
      <el-table-column label="操作">
        <template slot-scope="scope">
          <el-button
            size="mini"
            plain
            type="primary"
            @click="download(scope.row)"
          >下载
          </el-button>
        </template>
      </el-table-column>
```

同时在 `methods` 中定义好 `download(row)` 方法入口，其余分页查询逻辑完全复用 `sourcePage` 接口：

```javascript
  data() {
    return {
      tableData: [],
      currentPage: 1,
      pageSizes: [5, 10, 15, 20],
      pageSize: 5,
      total: 0
    }
  },
  methods: {
    download(row) {
      // 待实现直连下载逻辑
    },
    handleSizeChange(val) {
      this.pageSize = val
      this.sourcePageData()
    },
    handleCurrentChange(val) {
      this.currentPage = val
      this.sourcePageData()
    },
    sourcePageData() {
      sourcePage({page: this.currentPage, size: this.pageSize}).then(res => {
        let {total, table_data} = res.data
        this.total = total
        this.tableData = table_data
      })
    }
  },
  created() {
    this.sourcePageData()
  }
```

保存文件后回到浏览器访问 `http://localhost:9528/#/source/download`（`首页 / 资源中心 / 文件下载`）：页面清晰渲染出 `共 12 条` 数据的 3 页分页列表（第 1、2 页为 `小米工厂宣传片10` 至 `小米工厂宣传片`，第 3 页为 `桌面图片` 与 `测试文本`），每行右侧均显示蓝白朴素风格的“下载”按钮，页码切换与每页条数切换均正常工作。

---

### 十一、全局抽离 qnServer 域名与 fetch + file-saver 直连下载联调排错

#### 11.1 七牛云外链浏览器直连实测与前端直连下载方案选型

点击“下载”按钮时，文件究竟应该从哪里获取？我们需要注意：**真实的物理文件并不存储在我们本地的 Django 后台服务器上，而是存储在七牛云 `ai2617` 空间中**。因此文件下载根本不需要绕道 Django 后台中转，直接由前端向七牛云外链地址发起 HTTP `GET` 请求拉取二进制流并保存到本地即可。

我们先到七牛云控制台 `ai2617 / 文件管理` 中点击文件右侧的“详情”，观察七牛云提供的公开访问外链格式与行为表现：

- **外链结构**：由**七牛云分配的 30 天测试域名**（`http://tq9r83voo.hd-bkt.clouddn.com/`）拼接上**云端资源文件名 `key`** 组成。七牛云详情面板中也明确提示：“使用 CDN 测试域名访问文件链接会触发浏览器默认强制下载”。
- **浏览器地址栏直连对比测试**：
  1. 先复制 `0 B` 空文本文件外链 `http://tq9r83voo.hd-bkt.clouddn.com/1797648526032.txt` 到浏览器新标签页访问，由于空文本及测试域名响应限制，浏览器直接打开会报 `ERR_INVALID_RESPONSE` 无法在线预览；
  2. 再点击图片 `1797831267320.png`（`574.36 KB`）的“详情”，复制其文件链接 `http://tq9r83voo.hd-bkt.clouddn.com/1797831267320.png` 到浏览器地址栏回车访问，浏览器立即识别响应流并将 `1797831267320.png`（`574 KB`）直接下载到了本地“下载”目录。

这验证了一个关键事实：只要向 `七牛云域名 + '/' + row.key` 发送一次异步 `GET` 请求，就能直接拿到该文件的二进制响应体；接下来只需像之前在“学生管理”模块实现**批量导出 Excel**（`exportExcel`）那样，把响应体解析为 `Blob` 二进制对象，并交由 `file-saver` 库的 `saveAs` 方法触发浏览器本地保存即可。

#### 11.2 全局抽离 settings.js 中的 qnServer 域名配置

在拼接七牛云外链域名时，我们既可以在 `download.vue` 组件里把 `'http://tq9r83voo.hd-bkt.clouddn.com/'` 写死，也可以将其抽离到项目全局配置文件 `src/settings.js` 中。从工程可维护性角度出发，**抽离到 `src/settings.js` 具有明显优势**：

- 七牛云免费分配的 CDN 测试域名只有 **30 天有效期**（后续在“在线学习”模块加载视频封面与播放视频时也同样要用到该域名）；
- 一旦 30 天测试域名过期或项目上线切换为正式备案的自定义域名，如果把域名散落在各个 `.vue` 组件内部，就得逐个组件检索替换；而统一提取到 `src/settings.js` 后，日后只需修改这一处配置即可全局生效。

打开 `src/settings.js`，仿照原有的后台服务器地址 `uploadServer`，在下方新增 `qnServer` 配置项，并**直接在域名末尾带上斜杠 `'/'`**，省去后续各业务组件拼接时手动补 `'/'` 的麻烦：

```javascript
//  第三方服务器的地址
  uploadServer:'http://localhost:8000',
//   七牛云服务器的地址,注意这里要去自己七牛云去看外链域名
 // qnServer:'http://tq9r83voo.hd-bkt.clouddn.com/'
   qnServer:'http://tqpm2i2cd.hd-bkt.clouddn.com/'
```

#### 11.3 借鉴 Excel 导出编写 async download(row) 二进制流保存逻辑

我们先打开之前编写过的学生管理组件 `src/views/student/index.vue`，回顾其中 `exportExcel()` 方法利用原生 `fetch` 配合 `file-saver` 保存二进制流的成熟写法（只读参考代码）：

```
    async exportExcel() {
      // 发送异步请求导出数据  ajax  fetch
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

对照上述模式回到 `src/views/template/download.vue`，我们先从 `@/settings` 导入 `qnServer`，随后将 `download(row)` 改造为 `async` 异步函数（注意内部使用了 `await`，函数声明处必须加 `async` 关键字修饰）：

1. **拼接完整资源 URL**：使用 `qnServer + row.key` 发起 `await fetch(qnServer + row.key)` 请求。这里之所以能直接通过 `row.key` 拿到七牛云存储文件名，是因为尽管前端 `<el-table>` 没有把 `key` 作为展示列渲染到界面上，但后端 `source/?action=page` 查询并返回了每条资源记录的完整字段，当前行数据对象 `row` 内存中天然携带了 `row.key`（这与 `upload.vue` 表格未展示 `id` 列却能通过 `row.id` 删除记录是完全一致的原理）。
2. **提取 `Blob` 并触发本地保存**：通过 `const blob = await response.blob()` 等待响应流转换为二进制 `Blob` 对象，随后调用 `saveAs(blob, row.key)`，直接以云端存储的带后缀文件名 `row.key` 作为下载落地文件名。

此时我们在 `download.vue` 中编写的下载方法如下：

```javascript
import {sourcePage} from '@/api/source'
import {qnServer} from '@/settings'

// ...（中间代码略）
    async download(row) {
      const response = await fetch(qnServer  + row.key)
      // 获取响应的excel的二进制数据
      const blob = await response.blob()
      saveAs(blob, row.key)
    },
```

#### 11.4 联调排错 ReferenceError: saveAs is not defined 与图片下载验收及下节预告

保存代码后，我们切回浏览器 `资源中心 -> 文件下载` 页面，翻到第 3 页找到体积较小的 `桌面图片`（`575` KB），点击右侧“下载”按钮测试——页面没有任何下载反应。右键打开浏览器开发者工具切换到 `Console` 面板，立即定位到如下红色运行时异常：

```
[Vue warn]: Error in v-on handler (Promise/async): "ReferenceError: saveAs is not defined"

found in

---> <ElButton> at packages/button/src/button.vue
       <ElTableBody>
         <ElTable> at packages/table/src/table.vue
           <Index> at src/views/template/download.vue
             <AppMain> at src/layout/components/AppMain.vue
               <Layout> at src/layout/index.vue
                 <App> at src/App.vue
                   <Root>
ReferenceError: saveAs is not defined
```

**根因定位与修复**：报错信息 `ReferenceError: saveAs is not defined` 清晰表明我们在从 `student/index.vue` 迁移 `exportExcel` 方法体时，只复制了 `saveAs(blob, ...)` 调用语句，却忘记在 `download.vue` 顶部导入 `file-saver` 模块中的 `saveAs` 函数。

回到 `src/views/student/index.vue` 核对第 181 行的导入写法后，我们在 `src/views/template/download.vue` 的 `<script>` 顶部补齐 `import {saveAs} from 'file-saver'`。改造完成后的 `src/views/template/download.vue` 完整定稿代码（分块展示 `<template>` / `<style>` 与 `<script>`）如下：

```html
<template>
  <div class="box">
    <el-table
      :data="tableData"
      style="width: 100%"
    >
      <el-table-column
        prop="title"
        label="名称"
      >
      </el-table-column>
      <el-table-column
        prop="file_type"
        label="文件类型"
      >
      </el-table-column>
      <el-table-column
        prop="size"
        label="大小(kb)"
      >
      </el-table-column>
      <el-table-column
        prop="publisher"
        label="发布人"
      >
      </el-table-column>
      <el-table-column
        prop="create_time"
        label="发布时间"
      >
      </el-table-column>
      <el-table-column label="操作">
        <template slot-scope="scope">
          <el-button
            size="mini"
            plain
            type="primary"
            @click="download(scope.row)"
          >下载
          </el-button>
        </template>
      </el-table-column>
    </el-table>
    <el-pagination
      @size-change="handleSizeChange"
      @current-change="handleCurrentChange"
      :current-page="currentPage"
      :page-sizes="pageSizes"
      :page-size="pageSize"
      layout="total, sizes, prev, pager, next, jumper"
      :total="total"
    >
    </el-pagination>
  </div>
</template>
```

对应的 `<script>` 完整逻辑：

```javascript
<script>
import {sourcePage} from '@/api/source'
import {qnServer} from '@/settings'
import {saveAs} from 'file-saver'
export default {
  name: 'index',
  data() {
    return {
      tableData: [],
      currentPage: 1,
      pageSizes: [5, 10, 15, 20],
      pageSize: 5,
      total: 0
    }
  },
  methods: {
    async download(row) {
      const response = await fetch(qnServer  + row.key)
      // 获取响应的excel的二进制数据
      const blob = await response.blob()
      saveAs(blob, row.key)
    },
    handleSizeChange(val) {
      this.pageSize = val
      this.sourcePageData()
    },
    handleCurrentChange(val) {
      this.currentPage = val
      this.sourcePageData()
    },
    sourcePageData() {
      sourcePage({page: this.currentPage, size: this.pageSize}).then(res => {
        let {total, table_data} = res.data
        this.total = total
        this.tableData = table_data
      })
    }
  },
  created() {
    this.sourcePageData()
  }
}
</script>
```

对应的 `<style scoped lang="scss">` 样式代码：

```scss
<style scoped lang="scss">
.box {
  padding: 20px;
  box-sizing: border-box;
  margin-top: 50px;
}

.btn {
  margin-bottom: 10px;
}

</style>
```

在 WebStorm 终端中按 `Ctrl + C` 停止并重新执行 `npm run dev` 启动前端开发服务，随后进行完整的下载验收：

1. 进入 `资源中心 -> 文件下载` 第 3 页，先清空本地系统“下载”文件夹中刚才手动测试留下的同名图片文件，确保测试环境干净；
2. 点击 `桌面图片` 右侧的“下载”按钮，浏览器右上角下载列表立即完成 `1797831267320.png`（`574 KB · 完成`）的落盘保存；
3. 打开本地“下载”目录，使用“Windows 照片查看器”打开 `1797831267320.png`，原图清晰完整显示，证明前端 `fetch` 直连七牛云拉取二进制流 + `response.blob()` + `saveAs(blob, row.key)` 全链路彻底打通（前两页 `88069` KB 的 `.mp4` 视频资源走完全相同的下载逻辑，仅因七牛云测试域名带宽限速导致大文件传输耗时较长，无需重复等待）。

至此，“资源中心”下的**文件上传（含云端双文件联动删除）**与**文件下载（前端直连七牛云 Blob 保存）**两大子模块已全部开发完毕。最后我们点开左侧菜单的 `在线学习`（`http://localhost:9528/#/online/study`，当前仍显示 `没有可观看的视频，等待上传...`），明确下一节课的衔接任务：虽然“在线学习”与“资源中心”共用同一张 `source` 表，但**不能直接复用查询全量资源的 `sourcePage` 接口**——因为资源中心包含文本、图片和视频，而“在线学习”页面只需要筛选加载 `file_type = 'video'` 的视频资源渲染成课程卡片并支持在线播放，这将在下一节通过新增专属后台接口实现。










### 自己补充:文件下载页新增双下拉筛选功能（文件类型 + 发布人）

为了与前面“用户管理”“考勤管理”等页面的交互保持统一，我们给 `资源中心 -> 文件下载` 新增顶部筛选栏，支持按**文件类型**和**发布人**两个维度进行下拉筛选（均为 `<el-select>` 下拉选择，支持单条件清空与一键重置）。

整体联调链路如下：

```
页面进入 created()
  ├─▶ getPublishers() ──▶ GET source/?action=publishers ──▶ 渲染“发布人”下拉选项
  └─▶ sourcePageData() ──▶ POST source/?action=page（带 file_type / publisher）──▶ 后端 Q() 过滤分页返回
```

---

#### 一、后端：新增筛选分页逻辑与发布人去重接口

打开后端文件 `django_vue_back/source/views.py`，共改动 3 处：

##### 1.1 导入组合查询对象 `Q`

在文件顶部新增 `Q` 的导入，用于动态拼接可选查询条件：

```python
from .models import Source
from django.db import IntegrityError
from django.db.models import Q
```

##### 1.2 改造 `source_page` 支持按文件类型与发布人过滤

修改 `SourceView.source_page(self, request)` 方法：

```python
    def source_page(self, request):
        search_params = CustomerUtils.get_params(request)
        file_type = (search_params.get('file_type') or '').strip()
        publisher = (search_params.get('publisher') or '').strip()

        q = Q()
        if file_type:
            q &= Q(file_type=file_type)
        if publisher:
            q &= Q(publisher=publisher)

        # 查询资源列表
        sources = Source.objects.filter(q).values()
        return CustomerUtils.response_page_data(request, sources)
```

**核心设计要点**：
- **兼容文件上传页**：`upload.vue` 调用 `sourcePage` 时只传 `{page, size}`，不会传 `file_type` 和 `publisher`。这里用 `(search_params.get('file_type') or '').strip()` 做兜底：没传或为空时 `q` 保持为空条件 `Q()`，`Source.objects.filter(q)` 等价于查询全部数据，不影响上传页。
- **动态组合条件**：只选文件类型时按 `file_type` 查，只选发布人时按 `publisher` 查，两个都选时通过 `q &= ...` 做“且（AND）”交集筛选。

##### 1.3 在 `get` 方法中新增发布人列表接口 `action=publishers`

修改 `SourceView.get(self, request)`，新增 `publishers` 分支，返回资源表中已出现过的所有不重复发布人：

```python
    def get(self, request):
        action = request.GET.get('action')
        if action == 'token':
            token = CustomerUtils.create_qn_token()
            return CustomerUtils.response_json_data(ResponseResult.success_data(token))
        elif action == 'publishers':
            publishers = list(
                Source.objects.exclude(publisher__isnull=True)
                .exclude(publisher='')
                .values_list('publisher', flat=True)
                .distinct()
                .order_by('publisher')
            )
            return CustomerUtils.response_json_data(ResponseResult.success_data(publishers))
```

**两个关键细节**：
1. **为什么单独从 `Source` 表查发布人，而不是查 `User` 表？**
   - 直接从 `source` 表提取，下拉框里只会出现**真正上传过资源**的用户，不会把普通学生账号也混进来；
   - 接口归属在 `source/` 下，后续即使给 `user/` 加上管理员权限拦截，学生账号访问下载页拉取发布人下拉列表时也不会报无权限。
2. **为什么一定要加 `.order_by('publisher')`？**
   - 因为 `Source` 模型的 `Meta` 中配置了默认排序 `ordering = ['-id']`。在 Django + MySQL 里，如果只写 `.values_list('publisher', flat=True).distinct()` 而不覆盖排序，生成的 SQL 会把 `id` 一并带入排序字段导致**去重失效**；加上 `.order_by('publisher')` 后就能正常去重。

---

#### 二、前端接口层：导出 `sourcePublishers`

打开前端文件 `vue_admin_2617/src/api/source/index.js`，在末尾追加一行发布人下拉选项接口：

```javascript
import instance from '@/utils/request'

//资源列表查询 Promise
export const sourcePage = (formdata) => instance.post('source/?action=page', formdata)
export const getQiNiuToken = () => instance.get('source/?action=token')
export const sourceAdd = (formData) => instance.post('source/?action=add', formData)
export const sourceDelete = (id)=>instance.delete('source/?action=delete',{params:{id:id}})
export const sourceOnline = (formdata) => instance.post('source/?action=online', formdata)
export const sourcePublishers = () => instance.get('source/?action=publishers')
```

---

#### 三、前端下载页：补齐下拉搜索栏、状态与方法

打开前端文件 `vue_admin_2617/src/views/template/download.vue`，按 `<template>` -> `<script>` -> `<style>` 三部分改造。

##### 3.1 `<template>` 顶部新增搜索区域

在 `<div class="box">` 内、`<el-table>` 正上方插入内联搜索表单（样式结构与 `user/index.vue`、`attendance/index.vue` 一致）：

```html
    <!-- 搜索区域 -->
    <div class="search">
      <el-form :inline="true" :model="searchForm" class="demo-form-inline" ref="ruleForm">
        <el-form-item label="文件类型" prop="file_type">
          <el-select v-model="searchForm.file_type" placeholder="请选择文件类型" clearable>
            <el-option
              v-for="item in fileTypeOptions"
              :key="item.value"
              :label="item.label"
              :value="item.value"
            />
          </el-select>
        </el-form-item>
        <el-form-item label="发布人" prop="publisher">
          <el-select v-model="searchForm.publisher" placeholder="请选择发布人" clearable>
            <el-option
              v-for="item in publisherOptions"
              :key="item"
              :label="item"
              :value="item"
            />
          </el-select>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="onSubmit">查询</el-button>
          <el-button type="primary" @click="resetForm('ruleForm')">重置</el-button>
        </el-form-item>
      </el-form>
    </div>
```

**模板细节说明**：
- `prop="file_type"` 和 `prop="publisher"` 必须写上，否则点击“重置”调用 `this.$refs['ruleForm'].resetFields()` 时无法清空对应字段。
- 下拉框加上 `clearable`，鼠标移入后可点击右侧小叉单独清空某一个条件。

##### 3.2 `<script>` 完整逻辑

1. 顶部补充导入 `sourcePublishers`；
2. `data()` 中新增 `searchForm`、固定的 `fileTypeOptions`（与上传页 5 种类型一一对应）以及动态拉取的 `publisherOptions`；
3. `methods` 中新增 `onSubmit()`、`resetForm(formName)`、`getPublishers()`，并在 `sourcePageData()` 中传入筛选参数；
4. `created()` 中同时调用 `this.getPublishers()` 和 `this.sourcePageData()`。

完整 `<script>` 源码如下：

```javascript
<script>
import { sourcePage, sourcePublishers } from '@/api/source'
import {qnServer} from '@/settings'
import {saveAs} from 'file-saver'
export default {
  name: 'index',
  data() {
    return {
      tableData: [],
      currentPage: 1,
      pageSizes: [5, 10, 15, 20],
      pageSize: 5,
      total: 0,
      searchForm: {
        file_type: '',
        publisher: ''
      },
      fileTypeOptions: [
        { label: '视频', value: 'video' },
        { label: '文本', value: 'text' },
        { label: '压缩包', value: 'zip' },
        { label: '图片', value: 'picture' },
        { label: '其它', value: 'other' }
      ],
      publisherOptions: []
    }
  },
  methods: {
    async download(row) {
      const response = await fetch(qnServer + row.key)
      if (!response.ok) {
        this.$message.error('文件不存在或七牛云外链异常')
        return
      }
      const blob = await response.blob()
      saveAs(blob, row.key)
    },
    handleSizeChange(val) {
      this.pageSize = val
      this.sourcePageData()
    },
    handleCurrentChange(val) {
      this.currentPage = val
      this.sourcePageData()
    },

    onSubmit() {
      this.currentPage = 1
      this.sourcePageData()
    },
    resetForm(formName) {
      this.$refs[formName].resetFields()
      this.currentPage = 1
      this.sourcePageData()
    },
    getPublishers() {
      sourcePublishers().then(res => {
        this.publisherOptions = res.data || []
      })
    },
    sourcePageData() {
      sourcePage({
        page: this.currentPage,
        size: this.pageSize,
        file_type: this.searchForm.file_type,
        publisher: this.searchForm.publisher
      }).then(res => {
        let { total, table_data } = res.data
        this.total = total
        this.tableData = table_data
      })
    }
  },
  created() {
    this.getPublishers()
    this.sourcePageData()
  }
}
</script>
```

**为什么要把 `this.currentPage = 1` 写在 `onSubmit()` 和 `resetForm()` 里？**
假设我们原本停留在第 2 页，此时筛选出一个只有 2 条数据的类型（总计只有 1 页）；如果不把页码重置回第 1 页，前端就会拿 `page=2` 去请求后端，页面会显示异常或停在旧页码。每次查询和重置先归回第 1 页是分页筛选的标准写法。

##### 3.3 `<style>` 调整容器边距并添加搜索栏分割线

去掉原先 `.box` 顶部多余的 `margin-top: 50px;`，补充与其它管理页一致的 `.search` 底部灰线：

```scss
<style scoped lang="scss">
.box {
  padding: 20px;
  box-sizing: border-box;
}

.search {
  border-bottom: 1px solid #cccccc;
  margin-bottom: 15px;
}

.btn {
  margin-bottom: 10px;
}
</style>
```