### 第4节：Promise 异常捕获机制修复 Switch 失败回弹与认证模块收官总结

#### 本节推进脉络总览

本节紧接前文“管理员账户禁止删除、禁止禁用”的后端业务约束，聚焦前端状态开关（`<el-switch>`）在请求被拒绝后未恢复原状的问题展开排查与收官：

1. **现象复现与无效尝试定位（00:00 - 01:41）**：点击 `admin` 行的状态开关尝试禁用时，页面弹出“管理员账户无法禁用”错误提示，说明后端并未修改数据，但前端开关停留在禁用状态未回弹；在 `changeState` 的 `.then()` 中先后尝试补充 `else` 分支以及将 `this.tableDataPage()` 移至 `if` 块之后，均未能触发表格重载。
2. **源码深挖与 `Promise.reject` 根因（01:41 - 03:10）**：回到全局响应拦截器 `src/utils/request.js`，定位到只要后端返回 `res.code !== 20000`，拦截器在统一弹出 `Message` 错误提示后直接执行 `return Promise.reject(new Error(res.message || 'Error'))`。被拒绝（rejected）的 Promise 根本不会进入 `.then()` 回调，因此写在 `.then()` 内部的任何兜底逻辑都不会执行。
3. **`.catch()` / `.finally()` 修复与模块收官（03:11 - 07:04）**：在 `src/views/user/index.vue` 的 `changeState` 中链式追加 `.catch()` 捕获异常并调用 `this.tableDataPage()`（同时对比 `.finally()` 的统一收口写法），刷新页面验证点击 `admin` 开关失败后立即回弹为绿色“正常”状态；最后结合整个用户认证、动态路由加载与管理员保护优化，总结“从单纯 CRUD 转向业务关联与场景严谨性”的工程开发思维。

---

#### 十六、根因定位：为何 `changeState` 的 `else` 无法重载表格（`Promise.reject` 机制）（00:00 - 03:10）

##### 16.1 问题现象与两次在 `.then()` 中失效的重载尝试

在用户管理页面（`http://localhost:9528/#/system/user`）中，表格当前展示 `teacher`（角色：教师）与 `admin`（角色：管理员）两条记录。此前我们已经在后端加入校验：管理员账号既不能被删除，也不能被禁用。

然而点击 `admin` 行的状态开关时，虽然页面顶部正常弹出红色错误提示“管理员账户无法禁用”（数据库中的 `is_active` 保持为 `1` 未变），但界面上的 `<el-switch>` 却切换到了左侧禁用态而没有自动回弹。原因在于 `src/views/user/index.vue` 模板中绑定了 `v-model`（以下为排查时查看的现有模板绑定，只看不改）：

```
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
```

当鼠标点击开关时，`v-model="scope.row.is_active"` 会**先在前端把当前行对象的 `is_active` 由 `1` 改为 `0`**，随后才触发 `@change="changeState(scope.row)"` 向后端发请求。如果后端拒绝修改且前端没有重新拉取表格数据，视图就会一直停留在错误的“禁用”状态。

为了修复这一现象，我们最初在 `src/views/user/index.vue` 的 `changeState(row)` 中做了两种尝试（以下均为排错过程回顾，只看不改）：

1. **尝试一：在 `.then()` 内补充 `else` 分支**：认为 `res.code !== 20000` 时会进入 `else`，在里面调用 `this.tableDataPage()` 重载表格；实际运行后并未生效。
2. **尝试二：把 `this.tableDataPage()` 提到 `if` 块外侧**：想着既然成功与失败都要重载表格，不如直接删除 `else`，把 `this.tableDataPage()` 放在 `if (res.code === 20000) { ... }` 之后、`.then(res => { ... })` 末尾；实际测试仍然无法在失败时重载。

```
// 尝试一：在 .then() 内写 else（无效）
userState({'id': id, 'is_active': is_active}).then(res => {
  if (res.code === 20000) {
    this.$message.success(res.message)
    this.tableDataPage()
  } else {
    this.tableDataPage()
  }
})

// 尝试二：提到 if 外但仍在 .then() 内（同样无效）
userState({'id': id, 'is_active': is_active}).then(res => {
  if (res.code === 20000) {
    this.$message.success(res.message)
  }
  this.tableDataPage()
})
```

同时还可以观察到一个细节：我们在 `changeState` 中并没有写任何失败提示代码，但每次点击禁用或删除管理员时页面都能自动弹出错误提示（且在删除测试时控制台直接报出 `Uncaught (in promise) Error`）。这说明失败拦截和错误弹窗是在全局 Axios 拦截器里统一完成的。

##### 16.2 深入 `src/utils/request.js` 响应拦截器定位 `Promise.reject` 根因

打开 `src/utils/request.js` 查看 `service.interceptors.response.use(...)` 响应拦截器（此处仅为诊断阅读，不作修改）：

```
service.interceptors.response.use(
  response => {
    const res = response.data
    // if the custom code is not 20000, it is judged as an error.
    if (res.code !== 20000) {
      Message({
        message: res.message || 'Error',
        type: 'error',
        duration: 5 * 1000
      })

      // 50008: Illegal token; 50012: Other clients logged in; 50014: Token expired;
      if (res.code === 50008 || res.code === 50012 || res.code === 50014) {
        // to re-login
        MessageBox.confirm('You have been logged out, you can cancel to stay on this page, or log in again', 'Confirm logout', {
          confirmButtonText: 'Re-Login',
          cancelButtonText: 'Cancel',
          type: 'warning'
        }).then(() => {
          store.dispatch('user/resetToken').then(() => {
            location.reload()
          })
        })
      }
      return Promise.reject(new Error(res.message || 'Error'))
    } else {
      return res
    }
  },
  error => {
    console.log('err' + error) // for debug
    Message({
      message: error.message,
      type: 'error',
      duration: 5 * 1000
    })
    return Promise.reject(error)
  }
)
```

把拦截器流向与 `userState` 的调用链路对照起来，根因就非常清晰了：

```
userState(...) [src/api/user.js -> instance.put('user/?action=state', formData)]
   │
   ├── 1. 业务状态码 res.code === 20000
   │      └─> 走 else { return res }
   │      └─> Promise 状态：fulfilled（成功）──> 进入 .then(res => { ... })
   │
   └── 2. 业务状态码 res.code !== 20000（如后端返回 ResponseResult.failure(message='管理员账户无法禁用')）
          └─> 拦截器先自动弹出 Message({ type: 'error', message: res.message || 'Error' })
          └─> 接着执行 return Promise.reject(new Error(res.message || 'Error'))
          └─> Promise 状态：rejected（拒绝）──> 直接跳过 .then(...)，转入 .catch(...) / .finally(...)
```

与此同时，在响应拦截器的第二个回调（HTTP/网络级异常 `error => { ... }`）末尾同样是 `return Promise.reject(error)`。而在浏览器控制台中，删除管理员账号时出现的未捕获报错也印证了精确的抛出位置（行号对应 `request.js` 第 53 行）：

```
Uncaught (in promise) Error: 删除的用户包含管理员账号，不能删除
    at __webpack_exports__.default (request.js:53:1)
```

因此，**只要后端返回的自定义状态码不是 `20000`，`userState(...)` 返回的 Promise 在拦截器这一层就已经被直接置为拒绝态并抛出 `Error` 对象，执行流根本不会再回到 `.then(res => ...)` 的回调函数中**。这就是把 `else` 或 `this.tableDataPage()` 写在 `.then()` 内部始终失效的根本原因。

---

#### 十七、用 `.catch()` 捕获非 `20000` 拒绝状态修复开关回弹与业务工程思维收官（03:11 - 07:04）

##### 17.1 使用 `.catch()` 与 `.finally()` 修复禁用管理员开关失败回弹

既然非 `20000` 响应在 `src/utils/request.js` 中已经通过 `Promise.reject(...)` 抛出异常，前端业务代码只需要按照 Promise 链式调用规则（`.then()` 处理成功、`.catch()` 捕获拒绝、`.finally()` 处理无论成败都执行的收尾）来接收即可。

我们回到 `src/views/user/index.vue`，移除 `.then()` 中无效的 `else` 判断，并在 `.then(...)` 之后链式添加 `.catch(e => { ... })`（以下为实际修改后的代码）：

```javascript
    // 改变用户状态
    changeState(row) {
      // 改变用户状态  {'id':id,'is_active':is_active}
      let {id, is_active} = row
      userState({'id': id, 'is_active': is_active}).then(res => {
        if (res.code === 20000) {
          this.$message.success(res.message)
          this.tableDataPage()
        }
      }).catch(e => {
        console.log(JSON.stringify(e))
        this.tableDataPage()
      })
    },
```

> **开发排错细节提示**：在控制台查看 `console.log(JSON.stringify(e))` 的输出时，会发现打印结果为 `{}`（在片头 DevTools 控制台中可以看到这一输出）。这是因为 `src/utils/request.js` 抛出的 `e` 是 `new Error(...)` 实例，JavaScript 原生 `Error` 对象的 `message` 和 `stack` 属于不可枚举属性，`JSON.stringify(e)` 无法序列化它们；若想直接在控制台看到报错文案，打印 `console.log(e)` 或 `console.log(e.message)` 会更直观。

此外，因为“修改成功（`20000`）”与“修改失败（非 `20000`）”最终都要调用 `this.tableDataPage()` 刷新表格数据，也可以将 `this.tableDataPage()` 统一收口到 `.finally()` 中（以下为扩展重构写法，供参考）：

```javascript
    // 改变用户状态（使用 .catch + .finally 统一刷新表格的等价写法）
    changeState(row) {
      let {id, is_active} = row
      userState({'id': id, 'is_active': is_active}).then(res => {
        if (res.code === 20000) {
          this.$message.success(res.message)
        }
      }).catch(e => {
        console.log(e.message)
      }).finally(() => {
        this.tableDataPage()
      })
    },
```

（若省略 `.catch()` 只写 `.finally()`，虽然表格同样会刷新，但控制台仍会出现 `Uncaught (in promise) Error` 未捕获异常警告，因此工程上建议保留 `.catch()` 消费掉已由全局弹窗提示过的业务异常。）

修改保存后回到浏览器刷新 `http://localhost:9528/#/system/user`，再次点击 `admin` 行的状态开关：
- 页面上方弹出红色提示 `管理员账户无法禁用`；
- `.catch()` 捕获拒绝状态并触发 `this.tableDataPage()` 重新请求分页列表，后端返回真实的 `is_active: 1`；
- `<el-switch>` 立即从禁用态**回弹**为绿色“正常”状态，前后端状态保持严格一致。

##### 17.2 认证与用户管理模块收官总结：从 CRUD 到业务驱动的工程思维

至此，整个用户认证流程与用户管理模块优化全部收官。我们串联回顾一下已经闭环的核心能力：
1. **认证与权限主流程**：登录态签发（JWT）、`js-cookie` 本地持久化、`src/utils/request.js` 请求头携带 `X-Token` 与全局响应拦截、`src/permission.js` 路由守卫鉴权以及按角色动态加载权限路由。
2. **核心账号安全加固**：后端禁止删除与禁止禁用管理员账户，前端通过 Promise `.catch()` 捕获非 `20000` 拒绝状态并重载列表，解决 `<el-switch>` 误切换不回弹问题。

结合本次“先做基本功能、再补业务约束、再修界面回弹 Bug”的完整过程，我们在后续项目实战中应当建立三点工程认知：
- **超越纯机械的增删改查（CRUD）**：后端本质上都在和数据库做“增加、查询、修改、删除”交互，如果只做到“表格能增删改就算完成”，不考虑关联关系（如用户关联角色、部门查询）与边界限制，就只是表层 Demo，而不是严谨的业务系统。
- **用业务场景驱动代码设计**：刚写用户管理模块时往往想不到“管理员不能删除、不能禁用”的边界条件；只有置身真实业务场景，才会自然想到这些限制，而学习开发的核心能力就是**把脑海中的业务规则与关联关系准确翻译成可落地的代码逻辑**。
- **项目是在不断暴露与修复 Bug 中打磨成形的**：从管理员保护规则引发开关回弹缺陷，到定位 `Promise.reject` 机制并用 `.catch()` 修复闭环，每一次发现场景漏洞并解决 Bug，都会让系统向生产级严谨性迈进一步。

---

#### 十八、本节常见避坑速查与复习自测

##### 18.1 常见避坑速查表

| 现象 / 坑点 | 表面误判 | 真实原因与源码依据 | 正确解决方式 |
| :--- | :--- | :--- | :--- |
| `<el-switch>` 点击禁用失败后停留在禁用态不回弹 | 怀疑后端把数据改了，或以为表格组件没响应更新 | `<el-switch>` 的 `v-model="scope.row.is_active"` 在点击瞬间已先把前端行对象改成 `0`，后端拦截失败后未触发列表重载 | 在请求失败分支调用 `this.tableDataPage()` 用后端真实数据覆盖前端行状态 |
| 在 `userState(...).then(res => { ... })` 中写 `else` 或把 `tableDataPage()` 放到 `if` 外仍不执行 | 以为接口没返回数据或条件判断写错了 | `src/utils/request.js` 在 `res.code !== 20000` 时弹窗后直接执行 `return Promise.reject(...)`，不会进入 `.then()` | 在 `.then(...)` 后链式挂载 `.catch(e => { ... })` 捕获拒绝态，或使用 `.finally()` 统一执行刷新 |
| 没在 `changeState` 写错误弹窗，页面却自动弹红字提示 | 以为是 Element UI 组件自带的报错 | 全局响应拦截器 `src/utils/request.js` 在 `res.code !== 20000` 时统一调用了 `Message({ type: 'error', ... })` | 无需在每个组件重复写 `this.$message.error(...)`，`.catch()` 中只需处理业务回滚或表格刷新 |
| 在 `.catch(e => ...)` 里执行 `console.log(JSON.stringify(e))` 打印出 `{}` | 误以为拦截器抛出的 `e` 是空对象 | `request.js` 抛出的是 `new Error(...)`，而 `Error` 实例的 `message`、`stack` 属性默认不可枚举，`JSON.stringify` 会忽略 | 调试时直接打印 `console.log(e)` 或 `console.log(e.message)` |

##### 18.2 复习自测题

1. **为什么在 `src/views/user/index.vue` 的 `changeState` 方法中，把 `this.tableDataPage()` 写在 `.then(res => { ... })` 内的 `else` 分支或 `if` 块之后，均无法在禁用管理员失败时刷新表格？**
   - **参考答案**：因为封装请求实例的 `src/utils/request.js` 响应拦截器中判断 `if (res.code !== 20000)` 后，在弹出全局 `Message` 提示并处理特定登录态码后，直接执行了 `return Promise.reject(new Error(res.message || 'Error'))`。这导致 `userState(...)` 返回的 Promise 处于 rejected（拒绝）状态，执行流会完全跳过 `.then()` 回调，因此写在 `.then()` 内的任何刷新逻辑都不会运行。

2. **如果多个页面都有 `<el-switch>` 状态切换组件，希望“无论修改成功还是失败都刷新表格，且失败时不在控制台报 `Uncaught (in promise) Error`”，Promise 链式调用应如何组织？**
   - **参考答案**：可以使用 `.then(...)` 处理 `res.code === 20000` 的成功提示（如 `this.$message.success(res.message)`），用 `.catch(e => { ... })` 消费掉被 `request.js` 拒绝的 Promise 以消除未捕获异常报错，再在 `.finally(() => { this.tableDataPage() })` 中统一执行表格重载（或直接在 `.then()` 与 `.catch()` 中分别调用 `this.tableDataPage()`）。

3. **为什么在 `.catch(e => { console.log(JSON.stringify(e)) })` 调试时浏览器控制台会输出 `{}`？**
   - **参考答案**：因为 `src/utils/request.js` 中是通过 `new Error(res.message || 'Error')` 构造异常对象的，JavaScript 原生 `Error` 实例的 `message` 与 `stack` 属性都是不可枚举（non-enumerable）的，`JSON.stringify()` 仅序列化对象自身的可枚举属性，因而输出 `{}`；直接打印 `e` 或 `e.message` 即可看到完整的错误文本。
