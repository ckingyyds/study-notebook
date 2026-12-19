# 考前 25 分速刷笔记（前端 + Linux 15 分 & Django 单体 10 分）

> **分值定位**：**前端（CSS + JS + Vue + Axios）+ Linux = 15 分** ｜ **Django 单体应用 = 10 分**（合计 25 分）
> **复习策略**：本部分题型以**基础选择、填空 + 最多 1～2 道经典概念简答**为主，不考重型手写长代码。考前花 **15～20 分钟**重点记牢下方 `🔥` 标粗结论、**3 道必背简答话术**和文末**一页秒杀表**，即可稳稳拿下这部分分数。

---

## 第一部分：前端核心与 Linux（共 15 分）

### 一、CSS 高频秒杀考点

1. **引入方式与选择器权重**：
   - 引入方式优先级（低 → 高）：外部样式表（`<link rel="stylesheet" href="...">`，开发首选） < 内部样式 `<style>` < 行内样式 `style="..."`。
   - **权重排序**：通配符 `*`(0) < 标签 `div` / 伪元素 `::before`(1) < **类 `.cls` / 伪类 `:hover` / 属性 `[type="text"]`(10)** < **ID `#id`(100)** < 行内 `style`(1000) < **`!important`**（最高）。
   - 超链接伪类顺序（**LVHA**）：`:link` → `:visited` → `:hover` → `:active`。
   - **样式继承**：`font-*`、`color`、`line-height`、`text-align` **可继承**；宽高、边距、边框、背景、定位**不可继承**。
2. **显示模式（`display`）与居中**：
   - `block`（独占一行，可设宽高：`div/p/h1`）、`inline`（同行共存，**不能直接设宽高**：`span/a`）、`inline-block`（同行共存且可设宽高：`img/input/button`）。
   - `display: none`（隐藏且**不占位置**） vs `visibility: hidden`（隐藏但**保留占位**）。
   - 单行文字垂直居中：`line-height` 等于 `height`；水平居中：`text-align: center`；块级盒子水平居中：`margin: 0 auto;`（需有宽度）。
3. **🔥 盒模型与 `box-sizing`**：
   - 四层结构（由内到外）：`Content（内容）` → `Padding（内边距）` → `Border（边框）` → `Margin（外边距，不计入盒子宽高）`。
   - **`box-sizing: content-box`**（默认标准盒模型）：`width` **仅指内容区**宽度，加 `padding` 和 `border` 会撑大盒子。
   - **🔥 `box-sizing: border-box`**（怪异盒模型）：`width: 200px` 表示 **内容区 + 内边距（`padding`）+ 边框（`border`）的总宽度**（不含 `margin`），内容区会自动压缩。
   - `margin` 塌陷（兄弟上下合并取大值 / 父子带偏）：父盒加 `overflow: hidden`、`border` 或 `padding` 解决。
4. **🔥 浮动、定位与 Flex 布局**：
   - **浮动 `float`**：会**脱离标准文档流**；子全浮动导致父级高度塌陷，需清浮动（父加 `overflow: hidden` 或伪元素 `clear: both`）。
   - **定位 `position`（口诀：“子绝父相”）**：
     - `relative`（相对定位）：相对自身原位偏移，**不脱离文档流（保留原占位）**；
     - `absolute`（绝对定位）：**脱离文档流**，相对最近非 `static` 祖先定位；
     - `fixed`（固定定位）：脱离文档流，相对浏览器窗口固定。
   - **🔥 Flex 布局（`display: flex`）**：
     - `flex-direction`：主轴方向，默认 `row`（水平从左到右），`column`（垂直从上到下）；
     - **`justify-content`**（主轴排列方式）：
       - **`space-between`**：**均匀分布且首尾贴边**（首尾无外间距，中间间隔均等）；
       - `space-around`：每个子元素两侧间距相等（首尾间距是中间的一半）；
       - `space-evenly`：所有间隙（含首尾）完全均等；
       - `center` / `flex-start` / `flex-end`（居中 / 靠起边 / 靠终边）。
     - `align-items`：交叉轴对齐（单行垂直居中用 `align-items: center`）；`flex-wrap: wrap`（允许换行）。

---

### 二、JavaScript 核心语法、存储与异步

1. **变量声明与作用域**：
   - `var`：函数作用域，存在**变量提升**，可重复声明；
   - `let`：块级作用域 `{}`，无变量提升，不可重复声明；
   - `const`：块级常量，声明必须赋值且**引用地址不可改**（对象/数组内部属性仍可修改）。
2. **🔥 数据类型、`typeof` 与布尔假值陷阱**：
   - **基本类型（值传递）**：`number`（含 `NaN`）、`string`、`boolean`、`undefined`、`null`、`bigint`、`symbol`；**引用类型（地址传递）**：`Object`、`Array`、`Function`、`Date`。
   - **🔥 `typeof` 必记结果**：**`typeof null === 'object'`**（不是 `'null'`！）、`typeof NaN === 'number'`、`typeof [] === 'object'`（判断数组用 `Array.isArray(arr)`）、`typeof undefined === 'undefined'`、`typeof fn === 'function'`。
   - **JS 6 大假值**：`0`、`NaN`、`''`、`false`、`null`、`undefined`；**空数组 `[]` 和空对象 `{}` 转布尔均为 `true`**（与 Python 相反！）。
3. **🔥 `==` vs `===` 与遍历对比**：
   - **`==`（相等）**：**先做隐式类型转换，再比较值**（如 `1 == '1'` 为 `true`、`null == undefined` 为 `true`）；
   - **`===`（严格相等）**：**同时比较值和数据类型**，不做类型转换（`1 === '1'` 为 `false`，`switch` 也是严格匹配）。
   - `for (let k in obj)` 遍历对象**键名**；`for (let item of arr)` 遍历数组**元素值**。
4. **数组、深浅拷贝、箭头函数与内置对象**：
   - 数组：`push`/`pop`（尾增删）、`unshift`/`shift`（头增删）、**`splice`（原地修改原数组）** vs **`slice`（截取返回新数组，不改原数组）**、`map`/`filter`/`forEach`；**数字排序必须写 `arr.sort((a, b) => a - b)`**（不传比较函数按字符串编码排）。
   - 浅拷贝（`[...arr]`、`Object.assign({}, obj)`）只复制第一层；深拷贝 `JSON.parse(JSON.stringify(obj))` 全层独立。
   - **箭头函数**：**没有独立的 `this`**，直接继承定义时外层作用域的 `this`（常用于 Axios/定时器回调）。
   - **`Date` 坑点**：**`date.getMonth()` 返回 `0 ~ 11`**（`0` 代表 1 月，实际月份需 `+ 1`）。
5. **🔥 DOM、本地存储与 `async / await`**：
   - **DOM**：`document.querySelector()`；`innerText`（纯文本）vs `innerHTML`（解析 HTML）；**`e.preventDefault()` 阻止默认行为**、**`e.stopPropagation()` 阻止事件冒泡**；事件委托把事件绑在父元素上，利用冒泡通过 **`e.target`** 识别点击的子元素。
   - **🔥 `localStorage` vs `sessionStorage`**：`localStorage` **永久保存**（同浏览器跨标签共享，需手动删）；`sessionStorage` **仅当前标签页有效**（关闭页面即销毁）。存对象需先 `JSON.stringify()`、取出后 `JSON.parse()`。
   - **🔥 `async` 与 `await` 核心结论**：
     - **`async` 函数执行后总是返回一个 `Promise` 对象**（函数内可正常写 `return 值`，等价于 `Promise.resolve(值)`）；
     - **`await` 只能用在 `async` 函数内部**（普通函数中报错）；它只暂停当前 `async` 函数内后续代码等待结果，**不会阻塞浏览器主线程**。

---

### 三、Vue 核心（Vue 2 主线 + Vue 3 响应式 + Axios）

1. **🔥 模板插值与核心指令**：
   - **🔥 `{{ message }}`**：称为 **插值表达式**（又称文本插值 / Mustache 语法）；`v-text` 渲染纯文本，`v-html` 解析 HTML 标签。
   - `v-bind`（简写 `:`）绑定属性/动态类；`v-on`（简写 `@`）绑定事件（修饰符 `.stop` 阻冒泡、`.prevent` 阻默认提交、`.enter` 回车）；`v-for="(item, index) in list" :key="item.id"`。
   - **🔥 `v-if` vs `v-show` 本质区别**：
     - **`v-if`**：条件切换时**真正销毁并重建 DOM 元素（及子组件）**（适合**不频繁**切换的权限控制）；
     - **`v-show`**：元素始终保留在 DOM 中，**仅通过切换 CSS `display: none` 控制显隐**（适合**频繁**切换如 Tab 栏）。
   - **🔥 `v-model`**：实现**表单元素（`<input>`/`<select>`/`<textarea>`）或组件与响应式数据之间的双向绑定**（原理为 `:value` + `@input` 语法糖；修饰符 `.lazy` / `.number` / `.trim`）。
2. **🔥 `computed`、`methods` 与 `watch` 对比**：

| 属性 | 核心作用 | 有无缓存 | 能否异步 | 高频补充 |
| :--- | :--- | :--- | :--- | :--- |
| **`computed`** | 依赖响应式数据**派生计算新值** | **有缓存**（依赖不变不重算） | **不能**（必须同步 `return`） | 完整写法含 `get/set` |
| **`methods`** | 绑定事件、主动执行逻辑 | **无缓存**（调用一次执行一次） | 可以 | — |
| **`watch`** | **监听数据变化后执行异步请求或副作用** | 无缓存（值变才触发） | **可以**（如监听搜索词） | 监听对象加 `deep: true`、首次执行加 `immediate: true` |

3. **🔥 生命周期、Router、Vuex、Axios 与 Vue 3**：
   - **生命周期**：**`created`**（`data/methods` 已就绪，**最早发异步请求**，此时无真实 DOM） → **`mounted`**（真实 DOM 已挂载，可操作 DOM/初始化图表/读 `$refs`） → **`beforeDestroy`**（清除定时器 `clearInterval`、解绑事件）；`<keep-alive>` 缓存组件多出 `activated` / `deactivated`。
   - **Vue Router**：导航 `<router-link>`、出口 `<router-view>`；**`$route` 是当前路由信息对象**（取 `params` / `query`），**`$router` 是全局路由器实例**（调 `push` 跳转）；全局前置守卫 `router.beforeEach((to, from, next) => ...)`（放行必调 `next()`）。
   - **Vuex 五大核心**：`state`（全局状态）、`getters`（全局计算属性）、**`mutations`（唯一同步修改 `state`，用 `commit` 触发）**、**`actions`（处理异步任务，用 `dispatch` 触发）**、`modules`（模块拆分）。
   - **🔥 Axios 请求规范**：**`axios.post('/api/login/', { username: 'a' })` 传 JS 对象时默认 `Content-Type` 是 `application/json`**；`axios.get` 传参写 `{ params: {...} }`；拦截器中请求拦截末尾必 `return config`。
   - **🔥 Vue 3 `setup` 响应式 API**：
     - **`ref(0)`**：让**基本类型（如数字、字符串、布尔）**具备响应式（也可传对象），**JS 代码中读写必须通过 `.value` 访问**（模板中自动解包）；
     - **`reactive({...})`**：**只能用于对象、数组等引用类型**（不能用 `reactive(0)` 定义单个数字），直接通过属性读写。
4. **🔥 Vue 必背简答题标准答案（2 道）**：
   - **简答 1：简述 Vue 中父子组件通信的常用方式，并说明子组件为什么不建议直接修改父组件传入的 `props`？**
     - **常用方式**：① **父传子（`props`）**：父组件通过动态属性传值，子组件在 `props` 中声明接收；② **子传父（`$emit` 自定义事件）**：子组件通过 `this.$emit('事件名', 数据)` 向父组件发送事件，父组件用 `@事件名` 监听并自行修改数据；③ **父访问子（`ref` / `$refs`）**：给子组件加 `ref` 属性，父组件通过 `this.$refs` 调用子组件方法或读取属性。
     - **不建议直接修改 `props` 的原因**：① Vue 遵循**单向数据流**原则，数据只能由父组件单向流向子组件；② 父组件重新渲染时，子组件的 `props` 会被父级新值覆盖；③ 直接修改会破坏状态可预测性、导致数据变更难以追踪（尤其多子组件共享同一数据时），并在控制台报错警告。**正确做法**是在 `data` 中保存局部副本、用 `computed` 派生展示，或通过 `$emit` 通知父组件修改。
   - **简答 2：为什么 Vue 组件中的 `data` 必须是一个函数，而不能是普通对象？**
     - 因为组件可能会被复用多个实例；如果 `data` 是普通对象，所有组件实例会共享同一块内存引用，修改一个实例的数据会污染所有实例；写成函数后，每次创建组件实例都会调用 `data()` **返回一个全新的独立对象**，使各实例数据互不干扰。

---

### 四、Linux 高频核心命令（稳拿 2～4 分）

1. **🔥 目录与文件操作高频命令**：
   - **🔥 `ls -la`（或 `ls -al`）**：查看当前目录下**全部文件（`-a` 含 `.` 开头隐藏文件）的详细信息（`-l` 长格式）**。（*注意 `ll` = `ls -l`，不含隐藏文件！*）
   - `pwd`（显示当前绝对路径）、`cd ~`（家目录）/ `cd ..`（上级）/ `cd -`（上次目录）、`mkdir -p a/b/c`（递归建目录）、`touch`（新建空文件）、`cp -r`（复制目录必加 `-r`）、`mv`（移动/重命名）、`rm -rf`（递归强制删除，慎用）。
2. **文件查看、过滤、Vim 与压缩**：
   - 查看与搜索：`cat`、`less`、`head -n 10`、**`tail -f 文件`**（实时追踪日志）；`find 路径 -name "*.log"`、`grep -rn "关键词" 路径`；管道 `|`；重定向 **`>`（覆盖）** vs **`>>`（追加）**。
   - Vim 三模式：命令模式按 `i` 进输入模式，`Esc` 回命令模式，**`:wq`**（保存退出）、**`:q!`**（强制不保存退出）。
   - 压缩解压：`tar -zcvf 包名.tar.gz 目录`（打包压缩） vs **`tar -zxvf 包名.tar.gz`**（解压 `.tar.gz`）；软链接 `ln -s 源路径 链接路径`。
3. **🔥 文件权限与提权（易混必考！）**：
   - 数字权重：**`r = 4`（读）、`w = 2`（写）、`x = 1`（执行）**；常见：`755`（`rwxr-xr-x` 含执行权限）、`644`（`rw-r--r--` 无执行权限）。
   - **🔥 三大命令切勿混淆**：**`chmod`** 改权限、**`chown`** 改所有者、**`chgrp`** 改所属组。
   - 给脚本 `test.sh` 增加可执行权限：**`chmod +x test.sh`**（或仅所有者 `chmod u+x test.sh`）✅，绝不能选 `chown +x`、`chgrp +x` 或 `chmod 644` ❌。
   - `sudo 命令`（临时以管理员权限执行）。
4. **进程、端口与服务**：
   - `ps -ef | grep 名称`（查进程）、**`kill -9 PID`**（强制杀进程）、`ss -tunlp` / `netstat -tunlp`（查端口）、`systemctl start/stop/restart/status/enable 服务名`、`top` / `free -h` / `df -h`。

---

## 第二部分：Django Web 框架 —— 单体应用（共 10 分）

### 五、Django 核心客观题考点（选择 + 填空）

1. **🔥 项目核心文件职责**：
   - **🔥 `urls.py`**：URL 路由分发器，**负责将请求的 URL 分派到对应的视图函数或视图类**（注意：`path('home/', views.home, name='home')` 中**视图函数名后不能加括号**；子应用路由用 `include()` 挂载；反向解析视图中用 `redirect(reverse('别名'))`、模板中用 `{% url '别名' %}`）。
   - **🔥 `models.py`**：MVT 中的 M（Model），**负责定义数据表结构（字段与约束）**，并通过 ORM 操作数据库。（*填空时务必看清横线后是否已印好 `.py`，有则只填 `models`！*）
   - `views.py`（业务逻辑视图，接收 `request` 返回响应）、`settings.py`（全局配置，新建 App 后务必加入 `INSTALLED_APPS`）、`templates/`（HTML 模板目录）、`manage.py`（项目管理命令入口）。
2. **🔥 数据库迁移两步铁律**：
   - 修改模型字段后同步表结构到数据库，正确命令顺序为：**先 `makemigrations`（生成迁移文件） → 后 `migrate`（执行迁移建表/改表）**，顺序绝不能反！
3. **🔥 请求取参、POST `403` 与响应类型**：
   - **取参**：GET 串 `request.GET.get('k')`、POST 表单 `request.POST.get('k')`、JSON 体 `json.loads(request.body.decode('utf-8'))`、路径 `<int:id>` 传给同名形参、上传文件 `request.FILES.get('file')`（表单需配 `method="POST" enctype="multipart/form-data"`）。
   - **🔥 POST 表单返回 `403 Forbidden` 原因**：Django 默认开启 `CsrfViewMiddleware` 防跨站请求伪造，`<form method="POST">` 中**漏写了 `{% csrf_token %}` 模板标签（未包含 CSRF 令牌）**就会被拦截返回 `403`。
   - **响应对比**：`HttpResponse("文本")` 直接返回文本/HTML；`JsonResponse(data_list, safe=False)` 返回 JSON（传列表必加 `safe=False`）；**`render(request, 'a.html', context)`** 转发渲染模板（**地址栏 URL 不变**）；**`redirect('/index/')`** 302 重定向（**地址栏 URL 改变**，防表单刷新重复提交）。
4. **🔥 ORM 常用操作、关联与模板/会话要点**：
   - **🔥 `filter()` vs `exclude()`**：`filter()` 筛选满足条件的记录（多条件逗号分隔为 `AND`），`exclude()` **排除**满足条件的记录 → 例：`Article.objects.filter(status=1).exclude(author='admin')` 返回 **`status` 为 1 且 `author` 不为 `admin` 的记录**。
   - **高频 CRUD**：`create()`、`get(id=1)`（0 条或多条均抛异常）、`first()`/`last()`、`order_by('-id')`（`-` 为降序）、`.filter(...).update(...)`、`.filter(...).delete()`；双下划线：`__gt/__gte/__lt/__lte`、`__in`、`__contains`、`__icontains`；`OR` 条件用 `Q(...) | Q(...)`。
   - **表关联**：`OneToOneField`（一对一）、`ForeignKey(主表, on_delete=...)`（一对多，**写在“多”的一方**；`models.CASCADE` 级联删、`models.PROTECT` 有子记录禁止删）、`ManyToManyField`（多对多）。
   - **模板/表单/会话/中间件速记**：模板取值全用点（`{{ list.0 }}` 不能用 `[0]`）、模板继承 `{% extends 'base.html' %}` + `{% block %}`、静态资源 `{% load static %}`；`ModelForm` 编辑更新必传 `instance=obj`；Session 安全退出 **`request.session.flush()`**；中间件 `process_request`（正序，返 `None` 放行，返响应短路拦截）与 `process_response`（倒序，必 `return response`）。

---

### 六、Django 必背简答题标准答案（5 分背诵模板）

> **🔥 高频简答：简述 Django 的 MTV 架构，并说明一次 HTTP 请求从进入项目到返回响应的主要过程。**

1. **MTV 架构三层分工**：
   - **M（Model 模型，`models.py`）**：负责定义数据表结构（字段与约束），并通过 ORM 与数据库交互读写数据；
   - **T（Template 模板，`templates/*.html`）**：负责将数据渲染成 HTML 页面展示给用户；
   - **V（View 视图，`views.py`）**：负责处理核心业务逻辑，调用 Model 获取数据后交给 Template 渲染并返回响应（另有 **`urls.py` 路由分发器**负责把请求的 URL 分派到对应的 View）。
2. **一次 HTTP 请求到返回响应的 5 步主要过程**：
   1. 用户通过浏览器发送 HTTP 请求，到达 Django 的 WSGI/ASGI 服务器；
   2. 请求按注册顺序依次经过 **中间件链（`process_request`）**（如校验、CSRF/登录检查）；
   3. 进入 **URL 路由分发器（`urls.py`）**，匹配路径并分派给对应的 **视图函数（`views.py`）**；
   4. 视图执行业务逻辑：如需读写数据则调用 **Model（ORM）** 操作数据库，随后将数据传入 **Template** 模板渲染生成 HTML（或返回 `HttpResponse` / `redirect` / JSON）；
   5. 生成的响应对象按**倒序**经过中间件链（`process_response`），最终由服务器返回给浏览器展示。

---

## 附录：考前 3 分钟「25 分一句话秒杀清单」

| 高频考点提问 | 秒杀答案 |
| :--- | :--- |
| `box-sizing: border-box` 下 `width: 200px` 含什么？ | **内容区 + `padding`（内边距）+ `border`（边框）**，不含 `margin` |
| `flex` 让主轴元素均匀分布且首尾贴边？ | **`justify-content: space-between`** |
| `typeof null` 返回什么？ | **`'object'`**（不是 `'null'`） |
| JS 中 `==` 与 `===` 的区别？ | **`===` 同时比值和类型**；`==` 先隐式转换类型再比值 |
| `async` 函数返回什么？`await` 放哪？会卡死主线程吗？ | 总返回 **`Promise`**；`await` **只能放 `async` 内**；**不阻塞**主线程 |
| `localStorage` vs `sessionStorage` 区别？ | 前者**永久保存**跨标签共享；后者**仅当前标签页有效** |
| Vue `{{ message }}` 写法叫什么？ | **插值表达式**（或文本插值 / Mustache 语法） |
| `v-if` vs `v-show` 核心区别？ | `v-if` **销毁重建 DOM**；`v-show` **只切换 CSS `display`** |
| `v-model` 实现了什么？ | **表单元素与数据之间的双向绑定** |
| `computed` vs `watch` 区别？ | `computed` 依赖算值并**缓存**（不可异步）；`watch` 监听变化**执行异步/副作用** |
| Vue 3 `setup` 给数字加响应式用什么？怎么读写？ | **`ref(0)`**，JS 中通过 **`.value`** 访问（不可用 `reactive(0)`） |
| `axios.post(url, { ... })` 默认 `Content-Type`？ | **`application/json`** |
| Vue `$route` vs `$router` 区别？ | `$route` 拿当前路由参数；`$router` 执行全局跳转（`.push()`） |
| Vuex 中同步修改 `state` 用什么？异步用什么？ | 同步 **`mutations`（`commit`）**；异步 **`actions`（`dispatch`）** |
| Vue 组件里 `data` 为什么必须是函数？ | 每次实例化返回**全新独立对象**，防止多实例共享同一引用互相污染 |
| Vue 子组件为什么不能直接改 `props`？ | **单向数据流**（父重渲染会覆盖、变更难追踪且报错），应局部拷贝或 `$emit` 通知父改 |
| Linux 查看当前目录全部文件（含隐藏）详细信息？ | **`ls -la`**（或 `ls -al`） |
| Linux 给 `test.sh` 加可执行权限？ | **`chmod +x test.sh`**（`chmod` 改权限，`chown` 改属主，非 `644`） |
| Django 分派 URL 到视图的文件？建表结构的文件？ | 路由 **`urls.py`**；数据表结构 **`models.py`**（看清题干有无 `.py`） |
| Django 修改模型同步数据库的正确命令顺序？ | **`makemigrations` → `migrate`** |
| Django POST 表单提交报 `403` 最常见原因？ | 表单漏写 **`{% csrf_token %}`**（缺 CSRF 令牌） |
| `Article.objects.filter(status=1).exclude(author='admin')`？ | **`status` 为 1 且 `author` 不为 `admin`** 的记录 |
| Django 退出登录安全清空 Session 用什么？ | **`request.session.flush()`** |
