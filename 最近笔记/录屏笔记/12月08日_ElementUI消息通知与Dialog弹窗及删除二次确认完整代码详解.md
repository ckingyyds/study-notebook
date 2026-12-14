# 12月08日课堂笔记：Element UI 消息提示、通知、Dialog 弹窗与删除二次确认完整代码及详解

> **对应录屏**：`20261208_153126.mp4`（`00:00` – `40:56`）  
> **技术栈**：Vue 2 + Vue Router + Element UI（`2.15.14`）  
> **涉及项目文件**（位于 `vue_2617/src/`）：`views/MessageView.vue`、`views/NotificationView.vue`、`views/DialogView.vue`、`views/TableView.vue`、`router/index.js`、`App.vue`

---

## 核心知识概览

本节课作为 Element UI 核心组件篇的收官课，专门解决上一节后台列表页（`TableView.vue`）留下的**三大交互闭环需求**：
1. **操作结果轻量反馈（替代原生 `alert`）**：学习 **`Message 消息提示`**（`this.$message`）与 **`Notification 悬浮通知`**（`this.$notify`），在增删改请求完成后不阻塞页面即可提示成功/失败/警告状态，甚至支持关闭后自动重载表格。
2. **新增 / 编辑模态弹窗**：学习 **`Dialog 对话框`**（`<el-dialog>`）内部嵌套 `<el-form>`，配合布尔开关 `:visible.sync="dialogFormVisible"` 控制弹出与关闭，把前面学过的表单与表单验证无缝装进弹窗里。
3. **高危物理删除防误触**：利用 **`MessageBox 弹框`**（`this.$confirm`）改造 `TableView.vue` 中的 `handleDelete`，在发送不可逆的物理删除请求前增加**二次确认弹窗**（点“确定”走 `.then()` 发请求，点“取消”走 `.catch()` 安全中止）。

---

## 一、完整课堂代码提取（原版逐行还原）

### 1. 快速消息提示组件：`src/views/MessageView.vue`

```vue
<template>  
  <div>  
    <el-button type="primary" @click="fn1">成功</el-button>  
    <el-button type="danger" @click="fn2">错误</el-button>  
    <el-button type="primary" @click="fn3">普通消息</el-button>  
    <el-button type="primary" @click="fn4">警告</el-button>  
  </div>  
</template>  
  
<script>  
export default {  
  name: "MessageView",  
  methods: {  
    fn1() {  
      this.$message({  
        type: "success",  
        message: '成功信息提示',  
        // 展示关闭按钮  
        showClose: true,  
        duration: 5000,  
        // 信息提示结束后  回调  
        onClose:()=>{  
          console.log('弹窗关闭')  
        }  
      })  
    },  
    fn2() {  
	  this.$message({  
		type: "error",  
	    message: '错误信息提示',  
	    showClose: true,  
	    duration: 5000,  
	    onClose:()=>{  
	      console.log('弹窗关闭')  
	    }  
	  })  
	}, 
    fn3() {  
      this.$message.info("普通提示信息")  
    },  
    fn4() {  
      this.$message.warning("警告提示信息")  
    }  
  }  
}  
</script>  
  
<style scoped lang="less">  
  
</style>
```

> **补充**：`fn1()` 在仅需简单提示时也可采用快捷写法 `this.$message.success("成功提示信息")`。

---

### 2. 悬浮通知组件：`src/views/NotificationView.vue`

```vue
<script>  
export default {  
  name: "NotificationView",  
  methods: {  
    fn1() {  
      this.$notify.success({  
        title: '成功',  
        message: '这是一条成功消息的提示消息'  
      });  
    },  
    fn2() {  
      this.$notify({  
        title: '错误',  
        message: '这是一条错误的提示消息',  
        position: 'bottom-left',  
        type: 'error'  
      });  
    },  
    fn3() {  
      this.$notify({  
        title: '自定义位置',  
        message: '左上角弹出的消息',  
        // top-right、top-left、bottom-right、bottom-left  
        position: 'top-lef',  
        type:'info'  
      });  
    },  
    fn4() {  
      this.$notify({  
        title: '自定义位置',  
        message: '右下角弹出的消息',  
        // top-right、top-left、bottom-right、bottom-left  
        position: 'bottom-right',  
        type:'warning',  
        showClose: false  
      });  
    }  
  }  
}  
</script>  
  
<template>  
  <div>  
    <div>  
      <el-button type="primary" @click="fn1">成功</el-button>  
      <el-button type="danger" @click="fn2">错误</el-button>  
      <el-button type="primary" @click="fn3">普通消息</el-button>  
      <el-button type="primary" @click="fn4">警告</el-button>  
    </div>  
  </div>  
</template>  
  
<style scoped>  
  
</style>
```

---

### 3. 模态对话框组件：`src/views/DialogView.vue`
单机新增之后弹出窗口

```vue
<script>
export default {
  name: "DialogView",
  data() {
    return {
      form: {
        name: '',
        address: ''
      },
      formLabelWidth: '100px',
      dialogFormVisible: false
    }
  },
  methods: {
    fn1() {
      this.dialogFormVisible = true
    }
  }
}
</script>

<template>
  <div>
    <el-button type="primary" @click="fn1" size="small">新增</el-button>
    <el-dialog title="新增" :visible.sync="dialogFormVisible">
      <el-form :model="form">
        <el-form-item label="用户名" :label-width="formLabelWidth">
          <el-input v-model="form.name" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item label="地址" :label-width="formLabelWidth">
          <el-input v-model="form.address" autocomplete="off"></el-input>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogFormVisible = false">取 消</el-button>
        <el-button type="primary" @click="dialogFormVisible = false">确 定</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<style scoped>

</style>
```

---

### 4. 列表删除二次确认改造：`src/views/TableView.vue`（替换原 `handleDelete` 方法）

在上一节的 `TableView.vue` `methods` 中，将 `handleDelete(index, row)` 改造为如下带 `this.$confirm` 二次确认的写法：

```javascript
    handleDelete(index, row) {
      this.$confirm('此操作将永久删除行数据, 是否继续?', '警告', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        // this.$message({
        //   type: 'success',
        //   message: '删除成功!'
        // });
        // 发送删除请求
        console.log(index, JSON.stringify(row));
      }).catch(() => {
        this.$message({
          type: 'info',
          message: '已取消删除'
        });
      });
    },
```

---

### 5. 配套路由与导航：`src/router/index.js` & `src/App.vue`

- **`src/router/index.js`**（`routes` 数组中新增 3 个路由）：
  ```javascript
  {
    path: '/message',
    name: 'message',
    component: () => import('@/views/MessageView.vue')
  },
  {
    path: '/notification',
    name: 'notification',
    component: () => import('@/views/NotificationView.vue')
  },
  {
    path: '/dialog',
    name: 'dialog',
    component: () => import('@/views/DialogView.vue')
  }
  ```
- **`src/App.vue`**（`<nav>` 中新增 3 个导航链接）：
  ```html
  <router-link to="/message">Message消息提示</router-link> |
  <router-link to="/notification">Notification 通知</router-link> |
  <router-link to="/dialog">Dialog 对话框</router-link> |
  ```

---

## 二、四大交互组件核心原理与实战详解

### 1. `Message` 消息提示（`this.$message`）
在项目中引入 Element UI 后，Vue 组件实例上会自动挂载 `$message` 全局方法，用来**非阻塞地取代原生 `alert()`**（原生 `alert` 样式丑且会阻塞后续 JS 执行）。

- **两种调用方式对比**：
  1. **快捷写法**（仅需简单提示文字时使用，最简洁）：
     - `this.$message.success("...")`（成功）
     - `this.$message.error("...")`（错误）
     - `this.$message.info("...")`（普通信息）
     - `this.$message.warning("...")`（警告）
  2. **配置对象写法**（需要额外控制按钮、时长或回调时使用）：
     - `type`：提示类型（`'success'` / `'error'` / `'info'` / `'warning'`）。
     - `message`：提示文本内容。
     - `showClose: true`：显示右侧手动关闭 `×` 按钮（默认 `false` 不显示）。
     - `duration: 5000`：显示时长（单位**毫秒**，默认 `3000` ms 即 3 秒；**设为 `0` 则不会自动关闭**）。
     - **`onClose: () => { ... }`（重点实战技巧）**：提示框关闭（自动消失或手动点关闭）时触发的回调函数。例如**新增/修改/删除成功提示消失后，在 `onClose` 里重新发请求刷新表格数据**。

---

### 2. `Notification` 悬浮通知（`this.$notify`）
和 `$message` 同属反馈提示，但卡片更大、自带标题，常用于系统级/醒目通知，可通过 `this.$notify` 触发：
- **带标题**：必须配置 `title` 和 `message` 字段；同样支持快捷写法 `this.$notify.success({ title, message })` 与对象写法 `this.$notify({ type, title, message })`。
- **自定义弹出角落 `position`**：支持 4 个固定位置（`$message` 固定顶部居中，`$notify` 更灵活）：
  - `'top-right'`（右上角，默认）
  - `'bottom-right'`（右下角）
  - `'bottom-left'`（左下角）
  - `'top-left'`（左上角）
- **隐藏关闭按钮**：Notification 默认右上角自带关闭 `×`，如果不希望用户手动关掉，设置 `showClose: false` 即可。

---

### 3. `Dialog` 模态对话框嵌套表单（`<el-dialog>`）
后台点击“新增”或“编辑”按钮时，都需要弹出一个带遮罩层的模态弹窗让用户填写数据：
- **布尔值控制显隐**：
  `<el-dialog title="新增" :visible.sync="dialogFormVisible">`
  - 默认在 `data()` 中设置 `dialogFormVisible: false`（弹窗默认隐藏）；
  - 点击“新增”按钮触发 `fn1()`，执行 `this.dialogFormVisible = true`，弹窗立刻显示；
  - `.sync` 修饰符让用户点击弹窗右上角 `×` 或遮罩时，Element UI 能自动同步把 `dialogFormVisible` 改回 `false`。
- **内部无损嵌套表单**：
  弹窗只是外层容器，里面包着的依然是标准的 `<el-form :model="form">`，因此之前学的 **`:rules` 校验规则 + `ref` + `this.$refs[formName].validate(...)`** 可以直接原封不动搬进 `<el-dialog>` 内使用！
- **底部按钮插槽 `slot="footer"`**：
  通过 `<div slot="footer" class="dialog-footer">` 放置“取消”和“确定”按钮。
  > **实战重要提醒（`31:40` – `32:00`）**：课堂演示里“确定”按钮暂时写了 `@click="dialogFormVisible = false"` 直接关闭，但在**真实项目业务**中，点击“确定”应绑定提交方法：先执行表单校验、再向后端发送新增/编辑请求，**只有接口返回成功后才能将 `this.dialogFormVisible = false` 关闭弹窗**；若校验不通过或请求失败，弹窗必须保持打开状态以便展示报错信息并让用户修改！

---

### 4. `MessageBox` 二次确认框（`this.$confirm`）
对于表格中的“删除”按钮，直接点一下就调用接口删库属于不可逆的危险物理操作，极易误触。
- **使用方式**：在 `handleDelete(index, row)` 中用 `this.$confirm(message, title, options)` 包裹原本的删除逻辑：
  - `confirmButtonText: '确定'` / `cancelButtonText: '取消'`：自定义两个按钮文字；
  - `type: 'warning'`：显示黄色感叹号警告图标。
- **基于 Promise 的结果分支**：
  - **`.then(() => { ... })`**：用户点击**“确定”**后执行。在真实业务中，这里放置“发送后端删除请求”的代码，请求成功后再弹出 `$message.success('删除成功!')` 并刷新表格。
  - **`.catch(() => { ... })`**：用户点击**“取消”**（或右上角关闭）后执行。安全中止删除，不发任何后端请求，并通过 `this.$message({ type: 'info', message: '已取消删除' })` 给出友好提示。

---

## 三、四大反馈/弹窗组件选型对比 & 课后自测

### 组件选型速查表

| 组件 / 方法 | 触发方式 | 典型外观与位置 | 适用业务场景 |
| :--- | :--- | :--- | :--- |
| **`this.$message`** | JS 方法调用 | 顶部居中轻量长条，默认 3 秒消失 | 增删改操作后的简短成功/失败反馈（支持 `onClose` 回调） |
| **`this.$notify`** | JS 方法调用 | 带标题的卡片，可自定义四角位置 | 较长文字、带标题的系统通知或右上角提醒 |
| **`<el-dialog>`** | 模板标签 + 布尔值 `:visible.sync` | 屏幕中央带遮罩的模态窗口 | 内部嵌套 `<el-form>` 实现“新增”、“编辑”等复杂录入场景 |
| **`this.$confirm`** | JS 方法调用（Promise） | 居中确认弹窗，含“确定 / 取消”按钮 | 删除、批量删除等不可逆高危操作前的**二次确认防误触** |

### 课后复习自测要点
1. `this.$message` 的快捷写法和配置对象写法有什么区别？`duration: 0` 和 `onClose` 各自起什么作用？
2. `this.$notify` 相比 `this.$message` 多了哪些常用配置能力？（至少说出 `title`、`position` 四个值、`showClose` 默认值差异）
3. `<el-dialog :visible.sync="dialogFormVisible">` 中为什么要加 `.sync`？点击弹窗“确定”按钮时，真实项目中什么时候才能把 `dialogFormVisible` 设为 `false`？
4. 用 `this.$confirm(...).then(...).catch(...)` 改造表格删除按钮时，真正的删除请求应该写在 `.then` 里还是外面？点“取消”会进入哪个分支？
