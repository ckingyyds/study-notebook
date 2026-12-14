# 12月08日课堂笔记：Element UI 表格、批量删除、分页器与后台经典布局完整代码及详解

> **对应录屏**：`20261208_142621.mp4`（`00:00` – `44:35`）  
> **技术栈**：Vue 2 + Vue Router + Element UI（`2.15.14`）  
> **涉及项目文件**（位于 `vue_2617/src/`）：`views/TableView.vue`、`router/index.js`、`App.vue`

---

## 核心知识概览

本节课紧接上一节的“表单与表单验证”，完整演示了如何用 Element UI 的组件像**“拼积木”**一样，组装出一个标准的**企业级后台管理系统列表页（CRUD 经典布局）**：
1. **顶部搜索栏**：使用 `<el-form :inline="true" :model="searchForm">` 打造横向行内查询区；
2. **工具操作按钮区**：使用 `<el-button size="mini" plain>` 布置“新增”与“批量删除”按钮；
3. **数据表格核心区**：使用 `<el-table>` + `<el-table-column>` 完成动态列渲染、多选复选框（`type="selection"`）提取选中行 ID，以及作用域插槽（`slot-scope="scope"`）实现单行“编辑/删除”操作列；
4. **底部分页器区**：整合完整功能版 `<el-pagination>`，由 `data()` 动态托管分页参数，并绑定 `@size-change`（每页条数切换）与 `@current-change`（页码切换）事件，串联起前后端分离架构的数据交互闭环。

---

## 一、完整代码提取（课堂原版逐行还原）

### 1. 核心列表组件：`src/views/TableView.vue`

以下为老师编辑器最终定稿的完整源码（完整保留了课堂中的真实命名、演示数据与中文注释）：

```vue
<script>  
export default {  
  data() {  
    return {  
      searchForm: {  
        username: '',  
        address: ''  
      },  
      // 数组变量，专门用来存当前被勾选中的表格行。  
      multipleSelection: [],  
      pageSizes:[5, 10, 15, 20],  
      pageSize:10,  
      total:200,  
      currentPage1: 5,  
      currentPage2: 5,  
      currentPage3: 5,  
      currentPage4: 4,  
      tableData: [{  
        id: 1,  
        date: '2016-05-02',  
        name: '王小虎',  
        address: '上海市普陀区金沙江路 1518 弄'  
      }, {  
        id: 2,  
        date: '2016-05-04',  
        name: '王小虎',  
        address: '上海市普陀区金沙江路 1517 弄'  
      }, {  
        id: 3,  
        date: '2016-05-01',  
        name: '王小虎',  
        address: '上海市普陀区金沙江路 1519 弄'  
      }, {  
        id: 4,  
        date: '2016-05-03',  
        name: '王小虎',  
        address: '上海市普陀区金沙江路 1516 弄'  
      }]  
    }  
  },  
  methods: {  
    handleEdit(index, row) {  
      console.log(index, "已编辑", JSON.stringify(row));  
    },  
    handleDelete(index, row) {  
      console.log(index, "已删除", JSON.stringify(row));  
    },  
  
    // 复选框改变时回调函数  
    handleSelectionChange(val) {  
      this.multipleSelection = val.map(v => v.id);  
      console.log(JSON.stringify(this.multipleSelection));  
    },  
    batchDel() {  
      if (this.multipleSelection.length > 0) {  
        console.log("批量删除数据:", JSON.stringify(this.multipleSelection));  
      } else {  
        console.log('请至少选择一条数据')  
      }  
    },  
    batchAdd(){  
      console.log('弹出新增表单');  
    },  
    handleSizeChange(val) {  
      console.log(`每页 ${val} 条`);  
      //发送请求,获取当前页数据   axios    },  
    handleCurrentChange(val) {  
      console.log(`当前页: ${val}`);  
      //发送请求,获取当前页数据  
    }  
  }  
}  
</script>  
  
<!--:data="tableData"是绑定的数据,想展示数据就想办法从后端获得数据放到TableData里面-->  
<!--TableData里面是什么字段,下面就写什么字段-->  
<!--prop是声明要展示的字段-->  
<!--label是展示给用户看的字段名-->  
<!--width是宽度,不设置就是剩下的均分-->  
<template>  
  <div>  
    <el-form :inline="true" :model="searchForm" class="demo-form-inline">  
      <el-form-item label="姓名">  
        <el-input v-model="searchForm.username" placeholder="用户名"></el-input>  
      </el-form-item>  
      <el-form-item label="地址">  
        <el-input v-model="searchForm.address" placeholder="地址"></el-input>  
      </el-form-item>  
      <el-form-item>  
        <el-button type="primary" size="mini">查询</el-button>  
      </el-form-item>  
    </el-form>  
    <hr>  
    <el-button type="primary" size="mini" plain @click="batchAdd">新增</el-button>  
    <el-button type="danger" size="mini" plain @click="batchDel">批量删除</el-button>  
    <el-table  
        @selection-change="handleSelectionChange"  
        :data="tableData"  
        style="width: 100%">  
      <el-table-column  
          type="selection"  
          width="55">  
      </el-table-column>  
      <el-table-column  
          prop="id"  
          label="用户ID"  
          width="80">  
      </el-table-column>  
      <el-table-column  
          prop="date"  
          label="日期"  
          width="180">  
      </el-table-column>  
      <el-table-column  
          prop="name"  
          label="姓名"  
          width="180">  
      </el-table-column>  
      <el-table-column  
          prop="address"  
          label="地址">  
      </el-table-column>  
      <el-table-column label="操作">  
        <template slot-scope="scope">  
          <el-button  
              size="mini"  
              @click="handleEdit(scope.$index, scope.row)">编辑  
          </el-button>  
          <el-button  
              size="mini"  
              type="danger"  
              @click="handleDelete(scope.$index, scope.row)">删除  
          </el-button>  
        </template>  
      </el-table-column>  
    </el-table>  
<!--    :page-sizes配置下拉选条数选择  
        :page-size默认条数  
        layout设置分页器布局顺序,其中位置调换页面分页器效果就不一样  
        :total数据总条数  
        用变量来托管,这里绑定变量,便于修改-->  
    <el-pagination  
        @size-change="handleSizeChange"  
        @current-change="handleCurrentChange"  
        :current-page="currentPage4"  
        :page-sizes="pageSizes"  
        :page-size="pageSize"  
        layout="total, sizes, prev, pager, next, jumper"  
        :total="total">  
    </el-pagination>  
  </div>  
</template>  
  
  
<style scoped lang="less">  
</style>
```

---

### 2. 配套路由与导航：`src/router/index.js` & `src/App.vue`

- **`src/router/index.js`**（`routes` 数组中添加表格页路由）：
  ```javascript
  {
    path: '/table',
    name: 'table',
    component: () => import('@/views/TableView.vue')
  }
  ```
- **`src/App.vue`**（`<nav>` 中添加导航链接）：
  ```html
  <router-link to="/table">表格</router-link> |
  ```

---

## 二、五大核心知识点与代码深度拆解

### 知识点 1：`el-table` 数据渲染与 Vue 响应式更新原理（`00:00` – `06:28`）

1. **数据源绑定 `:data="tableData"`**  
   `<el-table :data="tableData">` 将表格直接绑定到 `data()` 返回的 `tableData` 数组。数组中每一个对象对应表格的**一行**数据。
2. **列映射三要素（`prop`、`label`、`width`）**
   - **`label`**：表头显示给用户看的文字（如 `"日期"`、`"名字"`、`"地址"`）。
   - **`prop`**：声明这一列展示数据对象里的哪个字段（如 `prop="date"`）。**必须与后端/数据源返回对象的属性名（包括大小写）严格一一对应**；如果数据叫 `date` 而你写成了 `dt`，该列会整列空白。
   - **`width`**：列宽控制。
     - **全都不写 `width`**：所有普通列**平均平分**总宽度（如 100% 宽度平分给各个列）。
     - **部分列指定固定 `width`**（如复选框列设 `width="55"`，或名字列临时演示 `width="100"`）：指定了宽度的列先占去对应像素，**剩余宽度由其余未设宽度的列平分**。一般仅当某列内容过少（如 ID、复选框）或某列内容特别多时才单独设 `width`。
3. **结合 Vue 生命周期理解动态渲染**  
   Vue 组件挂载完成后会停留在监听状态，一旦通过异步请求拿到后端新数据并重新赋值给 `this.tableData`，Vue 会自动触发 `beforeUpdate` → `updated` 生命周期钩子，**页面表格内容自动重渲染，无需手写原生 `<table>/<tr>/<td>` 的 `for` 循环或 DOM 操作**。

---

### 知识点 2：自定义操作列与作用域插槽 `slot-scope="scope"`（`06:29` – `10:40`）

表格里并非所有列都是纯文本展示，最后的“操作”列需要放入“编辑”、“删除”按钮，并精确知道用户点的是**哪一行**：
```html
<el-table-column label="操作">
  <template slot-scope="scope">
    <el-button size="mini" @click="handleEdit(scope.$index, scope.row)">编辑</el-button>
    <el-button size="mini" type="danger" @click="handleDelete(scope.$index, scope.row)">删除</el-button>
  </template>
</el-table-column>
```
- **`<template slot-scope="scope">`**（Vue 2 作用域插槽写法）：Element UI 会把当前这一行的上下文信息打包成 `scope` 对象传给插槽内部：
  - **`scope.$index`**：当前行的**行索引**（从 0 开始的第几行，删除/编辑业务通常用不到它）；
  - **`scope.row`**：当前这一行对应的**完整数据对象**（如 `{ id: 1, date: '2016-05-02', ... }`）。
- 在 `handleEdit(index, row)` 和 `handleDelete(index, row)` 中，通过 `row.id` 即可拿到数据库主键，进而向后端发送精准的编辑或删除请求（课堂用 `JSON.stringify(row)` 把 JS 对象转成 JSON 字符串方便在控制台观察）。

---

### 知识点 3：多选复选框列与批量删除全流程（`10:42` – `22:45`）

这是后台表格非常高频的功能，老师演示了完整的 4 步串联：

1. **添加复选框列**：在 `<el-table>` 第一列插入：
   ```html
   <el-table-column type="selection" width="55"></el-table-column>
   ```
   只需设置 `type="selection"`，Element UI 就会自动生成全选框与每行前的复选框。
2. **给数据补充真实主键 `id`**：删除或批量删除依赖数据库唯一主键 `id`（不是行序号），因此在 `tableData` 中为每条数据补上 `id: 1, 2, 3, 4` 并展示 `ID` 列。
3. **监听勾选变化并提取纯 ID 数组（重点技巧）**：
   - 在 `<el-table>` 上绑定 `@selection-change="handleSelectionChange"`；
   - 每次勾选或取消勾选复选框，Element UI 会自动把**当前所有被选中的行对象数组**作为参数 `val` 传进来；
   - 由于发给后端批量删除接口（如 Django 的 `id__in` 查询）只需要 ID 列表而不需要整行文本，课堂使用了 JS 数组的 **`.map()`** 方法对 `val` 做转换提取,先去data里定义一个multipleSelection:[],：
     ```javascript
     handleSelectionChange(val) {
       // val 是 [{id:1, ...}, {id:2, ...}]，通过 map 提取为纯 ID 数组 [1, 2]
       this.multipleSelection = val.map(v => v.id);
       console.log(JSON.stringify(this.multipleSelection))
     }
     ///去浏览器勾选复选框在控制台观察一下,这里只拿ID,删掉map和后面的就是全打印
     ```
4. **批量删除按钮与非空防御校验**：
   ```javascript
   batchDel() {
     if (this.multipleSelection.length > 0) {
       console.log("批量删除数据:", JSON.stringify(this.multipleSelection));
     } else {
       console.log('请至少选择一条数据')
     }
   }
   ```
   - 必须判断 `this.multipleSelection.length > 0`，防止用户一条没选就点击“批量删除”导致向后端发送空请求。
   - 按钮样式使用 `plain`（朴素按钮，淡底色带边框）+ `size="mini"`，并在左侧加入“新增”按钮构成标准工具栏。

---

### 知识点 4：分页展示:`<el-pagination>` 完整分页器与前后端分离思想（`22:46` – `38:05`）

1. **核心配置属性解析**
   ```html
   <div class="block" style="margin-top: 15px">
     <el-pagination
         @size-change="handleSizeChange"
         @current-change="handleCurrentChange"
         :page-sizes="pageSizes"
         :page-size="pageSize"
         layout="total, sizes, prev, pager, next, jumper"
         :total="total">
     </el-pagination>
   </div>
   ```
   - **`:page-sizes="pageSizes"`**：每页显示条数下拉选择器选项，如 `[10, 20, 30, 40]`。
   - **`:page-size="pageSize"`**：当前每页默认展示的条数（如 `10`，**一般应与 `pageSizes` 第一项保持一致**）。
   - **`layout`**：控制分页器内部组件布局及先后顺序，可按需删减或调换顺序：
     - `total`（共 X 条）、`sizes`（每页条数下拉框）、`prev`（上一页）、`pager`（页码列表，过多会自动 `...` 折叠）、`next`（下一页）、`jumper`（前往第 X 页输入框）。
   - **`:total="total"`**：数据总条数（如 `200`，由后端接口查询返回，前端据此自动算出总页数 `200 / 10 = 20` 页）。
   - **动态托管技巧**：把原本写死在标签上的数组和数字抽离到 `data()` 中，并用 `v-bind`（冒号 `:`）绑定，后续接口返回新 `total` 时直接赋值 `this.total = res.total` 即可动态生效。

2. **两个核心交互事件回调**
   - **`@size-change="handleSizeChange"`**：当用户修改“每页显示条数”下拉框时触发，参数 `val` 为新选的条数（如 `20`），应在回调里向后端发请求重新获取数据。
   - **`@current-change="handleCurrentChange"`**：当用户点击某页码或输入页码回车跳转时触发，参数 `val` 为目标页码（如 `3`），应在回调里向后端请求该页数据。
   - 课堂使用 ES6 **模板字符串**打印：``console.log(`每页 ${val} 条`);`` 和 ``console.log(`当前页: ${val}`);``。

3. **前后端分离开发模式总结（`27:05` – `28:05`）**
   - **传统模板渲染（Django Template）**：后端要写分页切片，还要负责用 `{% for %}` 把 HTML 表格和页码拼出来。
   - **前后端分离（Vue + Element UI）**：**后端只负责提供纯 JSON 数据（当前页的 `tableData` 列表 + 总条数 `total`）**；至于分成多少页、页码怎么折叠、表格和分页怎么画，全部由前端组件自动完成，后端工作量大幅减轻。

---

### 知识点 5：顶部行内横向搜索栏 `<el-form :inline="true">` 整合（`38:10` – `44:28`）

- 在按钮工具栏上方增加 `<hr>` 分隔线与行内表单：
  ```html
  <el-form :inline="true" :model="searchForm" class="demo-form-inline">
    <el-form-item label="名字">
      <el-input v-model="searchForm.username" placeholder="用户名"></el-input>
    </el-form-item>
    <el-form-item label="地址">
      <el-input v-model="searchForm.address" placeholder="地址"></el-input>
    </el-form-item>
    <el-form-item>
      <el-button type="primary" size="mini">查询</el-button>
    </el-form-item>
  </el-form>
  ```
- 关键点：`:inline="true"` 让所有表单项水平排在一行，在 `data()` 中声明 `searchForm: { username: '', address: '' }` 收集筛选条件，并将“查询”按钮的 `size` 设为 `"mini"` 与下方的“新增”、“批量删除”保持视觉规格统一。

---

## 三、高频易错踩坑速查表 & 课后复习自测

### 常见踩坑速查表

| 现象 | 原因 | 解决方案 |
| :--- | :--- | :--- |
| 表格行数是正确的，但某一列整列空白没数据 | `<el-table-column prop="xxx">` 中的字段名拼写或大小写与 `tableData` 里的对象属性不匹配 | 确保 `prop` 与数据字段名逐字符完全一致（如 `date` 不能写成 `dt`） |
| 勾选多选框后拿不到数据，或点批量删除没反应 | 忘了在 `<el-table>` 上绑定 `@selection-change="handleSelectionChange"` | 在 `<el-table>` 上添加事件绑定，并在方法里赋值 `this.multipleSelection` |
| 分页器上写 `page-size="10"` 或 `total="200"` 报数据类型警告 | 没加冒号 `:` 时传过去的是字符串 `"10"`/`"200"`，组件期望数字/数组类型 | 必须使用动态绑定 `:page-sizes`、`:page-size`、`:total` |
| 分页器默认每页条数与下拉框显示的条数不对应 | `pageSize` 初始值与 `pageSizes` 数组第一项不一致 | 保证 `pageSize` 初始值等于 `pageSizes[0]`（如都是 `10`） |

### 课后复习自测要点
1. `<el-table-column>` 上的 `label` 和 `prop` 分别起什么作用？`width` 不设置和部分设置有什么区别？
2. 操作列 `<template slot-scope="scope">` 中的 `scope.$index` 和 `scope.row` 分别代表什么？发删除请求时一般用哪个？
3. 在 `handleSelectionChange(val)` 中，老师为什么要写 `val.map(v => v.id)` 而不是直接用 `val`？
4. 分页器 `layout="total, sizes, prev, pager, next, jumper"` 中每个单词各自控制哪块区域？`@size-change` 和 `@current-change` 分别在什么操作下触发？
5. 在前后端分离项目中，实现一个表格分页功能，后端接口最少只需要给前端返回哪两样数据？
