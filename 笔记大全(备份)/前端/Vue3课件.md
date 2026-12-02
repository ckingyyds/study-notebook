# Vue 3 学习课件

> 本课件基于课堂练习代码（ 37 个示例）整理，覆盖 Vue 3 组合式 API（Composition API）的核心知识点。每节均配有可运行的真实代码示例，代码中的注释为原课堂讲解，保留以供对照学习。
>
> 环境：Vue `^3.5.13`、Vite `^6.0.1`、pnpm 包管理。

---

## 目录

- [第 0 章 环境搭建（pnpm + Vite）](#第-0-章-环境搭建pnpm--vite)
- [第 1 章 setup 语法](#第-1-章-setup-语法)
- [第 2 章 响应式基础：ref 与 reactive](#第-2-章-响应式基础ref-与-reactive)
- [第 3 章 组件通信](#第-3-章-组件通信)
- [第 4 章 计算属性与侦听器](#第-4-章-计算属性与侦听器)
- [第 5 章 生命周期](#第-5-章-生命周期)
- [第 6 章 Hooks 与响应式进阶 API](#第-6-章-hooks-与响应式进阶-api)
- [第 7 章 其他新特性](#第-7-章-其他新特性)
- [第 8 章 路由 vue-router 4](#第-8-章-路由-vue-router-4)
- [第 9 章 Pinia 状态管理](#第-9-章-pinia-状态管理)
- [第 10 章 动画 Transition](#第-10-章-动画-transition)
- [附录 常用命令速查](#附录-常用命令速查)

---

## 第 0 章 环境搭建（pnpm + Vite）

### 0.1 为什么用 Vite + pnpm

- **Vite** 是新一代前端构建工具，开发阶段利用浏览器原生 ES Module，冷启动极快、热更新（HMR）即时。
- **pnpm** 是速度快、节省磁盘空间的包管理器，采用硬链接 + 内容寻址存储。
- Vue 官方推荐通过 Vite 脚手架创建项目。

### 0.2 安装 pnpm

前提：已安装 Node.js（建议 18+，Vite 6 需要 Node 18+）。

```bash
# 方式一：通过 npm 全局安装
npm install -g pnpm

# 方式二：Node 16.13+ 自带 corepack，启用后即可使用（推荐）
corepack enable
corepack prepare pnpm@latest --activate

# 验证
pnpm -v
```

### 0.3 用 pnpm 创建 Vite + Vue 项目（Vite 官方命令）

> 命令来源：[Vite 官方中文文档](https://cn.vite.dev/guide/) —— 搭建第一个 Vite 项目。

**交互式创建（推荐初学）：**

```bash
pnpm create vite
```

执行后按提示选择：
1. 输入项目名，如 `AIvue3`
2. 选择框架：`Vue`
3. 选择变体：`JavaScript` 或 `TypeScript`

**一步到位创建（指定项目名 + 模板）：**

```bash
pnpm create vite my-vue-app --template vue
```

### 0.4 安装依赖并启动

```bash
cd my-vue-app          # 进入项目目录
pnpm install           # 安装依赖
pnpm dev               # 启动开发服务器（默认 http://localhost:5173）
```

其他常用命令（来自 `package.json` 的 scripts）：

```bash
pnpm dev       # 开发（本例配置了 --host，可局域网访问）
pnpm build     # 生产构建，产物在 dist/
pnpm preview   # 本地预览构建产物
```

### 0.5 项目目录结构

```
my-vue-app/
├── index.html              # 入口 HTML（挂载点 #app）
├── package.json            # 依赖与脚本
├── vite.config.js          # Vite 配置
├── pnpm-lock.yaml          # pnpm 依赖锁定文件
├── public/                 # 静态资源（不参与构建，直接复制）
│   └── vite.svg
└── src/
    ├── main.js             # 应用入口：createApp、挂载插件
    ├── App.vue             # 根组件
    ├── style.css           # 全局样式
    ├── assets/             # 静态资源（会被构建处理）
    ├── components/         # 通用组件
    ├── hooks/              # 自定义组合式函数
    ├── router/             # 路由配置
    ├── store/              # Pinia 状态
    └── views/              # 路由页面组件
```

### 0.6 本课件示例项目的依赖（package.json）

```json
{
  "name": "AIvue3",
  "type": "module",
  "scripts": {
    "dev": "vite --host",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "axios": "^1.7.9",
    "element-plus": "^2.9.0",
    "pinia": "^2.3.0",
    "stylus": "^0.64.0",
    "vue": "^3.5.13",
    "vue-router": "4"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^5.2.1",
    "unplugin-auto-import": "^0.18.6",
    "unplugin-vue-components": "^0.27.5",
    "vite": "^6.0.1"
  }
}
```

安装额外依赖（路由、状态管理等）：

```bash
pnpm add vue-router@4 pinia axios
pnpm add -D @vitejs/plugin-vue
```

---

## 第 1 章 setup 语法

Vue 3 组合式 API 的核心是 `setup`。它是组件中使用组合式 API 的“舞台 / 画布”。推荐使用 `<script setup>` 语法糖，代码更简洁。

### 1.1 setup 非语法糖写法（了解，不推荐）

> 对应文件：`App 01 setup非语法糖（不要用这种写法，麻烦）.vue`

```vue
<template>
  <div>
    {{ msg }}
    {{ aaa }}
  </div>
  <HelloWorld msg="Vite + Vue" />
</template>
<script>
import HelloWorld from './components/HelloWorld.vue'
export default {
  setup() {
    let msg = 'AI';
    let aaa = '我咋学习'
    return { msg, aaa }   // 必须 return 才能在模板中使用
  },
  components: {
    HelloWorld
  }
}
</script>
```

**要点：**
- `setup()` 函数中定义的数据/方法必须 `return` 出去，模板才能用。
- 组件需要手动在 `components` 中注册。
- 写法繁琐，仅作了解，实际开发用语法糖。

### 1.2 setup 语法糖写法（推荐）

> 对应文件：`App 02 setup语法糖.vue`

```vue
<template>
  <div>
    {{ msg }}
  </div>
  <HelloWorld msg="Vite + Vue" />
</template>
<script setup>
import HelloWorld from './components/HelloWorld.vue'
let msg = 'AI';   // 直接定义，无需 return
</script>
```

**要点：**
- 在 `<script>` 上加 `setup` 属性，顶层变量和函数自动暴露给模板，**无需 return**。
- 导入的组件**自动注册**，直接在模板使用。
- `setup` 中**没有 `this`**（它在 `beforeCreate` 之前执行）。

---

## 第 2 章 响应式基础：ref 与 reactive

### 2.1 ref —— 基本类型响应式 + 获取 DOM 节点

> 对应文件：`App 03 ref的使用基本类型产生响应性以及dom节点的获取.vue`

```vue
<template>
  <div>
    <h1>博主的信息</h1>
    <h2>姓名：{{ name }}</h2>
    <h2>年龄：{{ age }}</h2>
    <h2 id="gen" ref="refGen">性别：{{ gender }}</h2>
    <button @click="sayInfo">获取信息</button>
    <button @click="changeAge">改变年龄</button>
    <button @click="changeName">改变姓名</button>
    <button @click="getDom">获取dom节点</button>
  </div>
</template>
<script setup>
import {ref} from 'vue'
let name = ref("青阳子")
let age = ref(28)
let gender = "男"
let refGen = ref(null)
const sayInfo = () => {
  console.log('你真帅');
}
const changeAge = () => {
  age.value++   // ref 包裹的数据，JS 中使用要加 .value
  console.log(age);
}
const changeName=()=>{
    name.value+='@'
}
// 1.ref可以使数据产生响应性，注意ref包裹的数据，使用时后面要加.value
// 2.基本类型的数据：响应式依靠的是类上的getter与setter完成的
const getDom = ()=>{
  // 方法一：原生
  // let den = document.getElementById('gen')
  // 方法二：ref 引用模板元素
  console.log(refGen.value);
}
</script>
```

**要点：**
- `ref(初始值)` 让数据具备响应性，**模板中直接用变量名，JS 中用 `.value`**。
- 获取 DOM：在模板元素上写 `ref="refGen"`，在 `setup` 中 `let refGen = ref(null)`，通过 `refGen.value` 拿到真实 DOM。
- 基本类型的响应式底层靠类的 `getter/setter`（`Object.defineProperty` 思想）实现。

### 2.2 ref —— 引用数据类型（深层次响应式）

> 对应文件：`App 04 ref引用数据类型产生响应性.vue`

```vue
<template>
  <div>
    {{ job }}
  </div>
  <h3>{{ arr }}</h3>
  <button @click="changeData">改变</button>
  <button @click="changeArr">改变数组</button>
</template>
<script setup>
import { ref } from 'vue'
let job = ref({
  type: "前端工程师",
  money: 30,
  a:{ b:{ c:40 } }
});
let arr = ref(['111','222','333'])
const changeData =()=>{
    console.log(job);
    // job.money.value+=1  错误写法
    job.value.a.b.c++    // 深层属性修改也能触发响应式
}
const changeArr = ()=>{
     arr.value[0] = '555'
}
// 1.ref既可以使基本类型，也可以使引用类型(obj/array)产生响应性，且是深层次的
// 2.对象类型：内部“求助”了 reactive 函数，即外面包了一层 proxy
</script>
```

**要点：**
- `ref` 包裹对象时，深层属性修改（`job.value.a.b.c++`）依然响应式。
- `ref` 的对象底层会转成 `reactive`（Proxy），所以是深响应式。

### 2.3 reactive —— 对象类型响应式

> 对应文件：`App 05 reactive响应性.vue`

```vue
<template>
  <div>
    <h2>姓名：{{ lee.name }}</h2>
    <h2>年龄：{{ lee.age }}</h2>
    <h2>工资：{{ lee.job.salary }}</h2>
    <h3>测试数据：{{ lee.job.a.b.c }}</h3>
    <button @click="changeInfo">修改信息</button>
  </div>
</template>
<script setup>
import {reactive} from 'vue'
let lee = reactive({
  name: "青阳子",
  age: 28,
  hobby: ["写博客", "研究前端", "看电影"],
  job: {
    type: "前端工程师",
    salary: "30K",
    a: { b: { c: 111 } },
  },
});
const changeInfo = ()=>{
   lee.job.a.b.c++   // 深层响应式
}
// 1.定义对象类型的响应式数据（基本类型不要用它，要用 ref）
// 2.const 代理对象 = reactive(源对象)，返回 Proxy 实例，不需要加 .value
// 3.reactive 定义的响应式数据是“深层次的”
// 4.内部基于 ES6 的 Proxy 实现
</script>
```

**ref 与 reactive 对比：**

| 特性 | ref | reactive |
|------|-----|----------|
| 适用类型 | 基本类型 + 引用类型 | 仅引用类型（对象/数组） |
| JS 中取值 | 需要 `.value` | 直接用，不需 `.value` |
| 响应式深度 | 深（对象转 reactive） | 深 |
| 底层实现 | 基本类型用 getter/setter；对象用 Proxy | ES6 Proxy |

### 2.4 reactive 丢失响应性的问题

> 对应文件：`App 06 reactive丢失响应性.vue`

**问题复现：** 给 `reactive` 变量整体重新赋值，会丢失响应性。

```js
import { ref, reactive } from 'vue'

// ❌ 错误：直接给 reactive 变量重新赋值，产生新内存地址，丢失响应性
let arr = reactive([])
const changeArr = ()=>{
  let res = ['1','2','3']
  arr = res          // 新地址，不再是原来的 proxy
}

// ❌ 解构 reactive 对象会丢失响应性
let arr = reactive({ name: '青阳子', age: 33 })
let { name, age } = arr;   // 解构后变成普通值，非响应式
const changeArr = () => { age++ }   // 不更新视图
```

**原因：** 引用类型的指针在栈内存，指向堆内存地址；`reactive` 包裹的是代理对象，整体重新赋值会指向一个**新的内存地址**，原代理被替换，响应性丢失。

**解决办法：**

```js
// ✅ 办法1：用对象包一层，修改属性（不简洁）
let arr = reactive({ data:[] })
const changeArr = ()=>{
  let res = ['1','2','3']
  arr.data = res
}

// ✅ 办法2（推荐）：用 ref 包裹，通过 .value 整体替换
let arr = ref([])
const changeArr = ()=>{
  let res = ['1','2','3']
  arr.value = res
}
```

> 提示：解构 reactive 导致的响应性丢失，可用 `toRefs` 解决，见 [第 6.3 节](#63-torefs)。

---

## 第 3 章 组件通信

### 3.1 父传子：defineProps

> 对应文件：父 `App 07 父传子, 对应HelloWorld01.vue`，子 `components/HelloWorld01.vue`

**父组件：**

```vue
<template>
  <HelloWorld :msg="msg" />
</template>
<script setup>
import { ref } from 'vue'
import HelloWorld from './components/HelloWorld.vue'
let msg = ref('AI')
</script>
```

**子组件：**

```vue
<template>
  <h1>{{ a }}</h1>
  <h1>{{ b }}</h1>
  <button @click="change">改变</button>
</template>
<script setup>
import { ref } from 'vue'
let a = defineProps(['msg'])      // 接收父组件传入的 msg
let b = ref(a.msg)                // 想在子组件内部修改，需用 ref 拷贝一份
const change = ()=>{
      b.value+='@'                // props 是只读的，不能直接改 a.msg
}
</script>
```

**要点：**
- 子组件用 `defineProps` 声明接收的 props，无需 import，编译器宏。
- **props 是只读的**，子组件不能直接修改父传下来的值；如需内部修改，用 `ref` 拷贝。
- 类型校验写法：`defineProps({ msg: String })`。

### 3.2 子传父：defineEmits

> 对应文件：父 `App 08 子传父，对应HelloWorld02.vue`，子 `components/HelloWorld02.vue`

**父组件（监听自定义事件）：**

```vue
<template>
  <HelloWorld @hello="test" />
</template>
<script setup>
import HelloWorld from './components/HelloWorld.vue'
const test = (val, val2) => {
  console.log('val=>', val, val2);
}
// 多参数可用剩余参数：
// const test = (...val) => { console.log('val=>', val); }
</script>
```

**子组件（触发事件）：**

```vue
<template>
  <button @click="change">改变</button>
</template>
<script setup>
const emit = defineEmits(['hello'])   // 声明要触发的事件
const change = ()=>{
      emit('hello','我是AI的学生','哈哈哈，这个很有意思')
}
</script>
```

**要点：**
- 子组件用 `defineEmits` 声明事件，返回 `emit` 函数。
- `emit('事件名', 参数1, 参数2, ...)` 向父组件传值。
- 父组件用 `@事件名="处理函数"` 接收。

### 3.3 父组件直接获取子组件数据：defineExpose

> 对应文件：父 `App 09 defineExpose,对应HelloWorld03.vue`，子 `components/HelloWorld03.vue`

**父组件：**

```vue
<template>
  <div>
    <HelloWorld ref="hello"/>
    <button @click="getChildData">获取子组件数据</button>
  </div>
</template>
<script setup>
import {ref} from 'vue';
import HelloWorld from './components/HelloWorld.vue';
const hello = ref()
const getChildData = ()=>{
  console.log('hello=>',hello.value.info);   // 通过 ref 拿到子组件暴露的数据
}
</script>
```

**子组件：**

```vue
<script setup>
import { ref,reactive } from 'vue'
let msg = ref('我是子组件数据');
let info = reactive({ like: '喜欢李', age: 27 })
let name = ref('我是子组件的名字')
defineExpose({msg, info})   // 只暴露指定的数据/方法给父组件
</script>
```

**要点：**
- `<script setup>` 默认是**闭包**的，父组件拿不到子组件内部数据。
- 子组件用 `defineExpose({...})` 显式暴露，父组件用模板 `ref` 获取。

### 3.4 插槽 slot

> 对应文件：父 `App 10 插槽，对应HelloWorld04.vue`，子 `components/HelloWorld04.vue`

**默认插槽：**

子组件 `<slot></slot>` 是内容分发出口：

```vue
<!-- 子组件 HelloWorld04.vue -->
<template>
  <div>
    <h1>我是子组件</h1>
    <slot></slot>          <!-- 默认插槽出口 -->
  </div>
</template>
```

```vue
<!-- 父组件 -->
<HelloWorld>
  <h3>哈哈哈</h3>          <!-- 这段内容会被插到 <slot> 位置 -->
</HelloWorld>
```

**具名插槽：**

```vue
<!-- 子组件 -->
<slot name="left">11</slot>
<slot name="center">22</slot>
<slot name="right">33</slot>
```

```vue
<!-- 父组件：v-slot:xxx 可简写为 #xxx -->
<HelloWorld>
  <template #left>  <h3>我是左边</h3> </template>
  <template #center><h3>我是中间</h3> </template>
  <template #right> <h3>我是右边</h3> </template>
</HelloWorld>
```

> ⚠️ Vue 3 移除了 `slot="xxx"` 这种旧写法（`<span slot="left">`），必须用 `template v-slot` / `#`。

**作用域插槽：** 父组件通过插槽拿到子组件的数据。

```vue
<!-- 子组件 HelloWorld04.vue -->
<template>
  <div>
    <slot :info="info"></slot>     <!-- 把子组件数据 info 传给插槽 -->
  </div>
</template>
<script setup>
import { reactive } from 'vue'
let info = reactive({ like: '喜欢李', age: 27 })
</script>
```

```vue
<!-- 父组件：#default="getslot" 接收子组件传出的数据 -->
<HelloWorld #default="getslot">
    <h2>{{ getslot }}</h2>          <!-- { info: {like, age} } -->
</HelloWorld>
```

### 3.5 跨层级通信：provide / inject

> 对应文件：父 `App 19 provide和inject，对应HelloWorld05.vue`，子 `components/HelloWorld05.vue`

适用于**祖孙/多层**组件传值，避免逐层 props 传递。

**根组件（提供数据）：**

```vue
<script setup>
import { provide,reactive } from 'vue';
import HelloWorld from './components/HelloWorld.vue'
let lee = reactive({ name: '青阳子', age: 30 })
const handelClick = ()=>{ console.log('我是父组件方法'); }
provide('Evan', lee)              // 提供响应式数据
provide('handelclick', handelClick) // 提供方法
</script>
```

**后代组件（注入数据）：**

```vue
<template>
   <h1>{{ evanmsg }}</h1>
  <button @click="change">改变</button>
</template>
<script setup>
import { inject } from 'vue'
const evanmsg = inject('Evan')       // 注入数据
const change = inject('handelclick') // 注入方法
</script>
```

**要点：**
- `provide('key', value)` 在上层提供，`inject('key')` 在任意后代注入。
- 提供响应式数据时用 `ref`/`reactive` 包裹，后代修改会同步。

---

## 第 4 章 计算属性与侦听器

### 4.1 计算属性 computed

> 对应文件：`App 11 计算属性的使用.vue`

```vue
<template>
  <div>
    <input type="text" v-model="firstName">
    <input type="text" v-model="lastName">
    <input type="text" v-model="fullName">
  </div>
</template>
<script setup>
import { ref,computed } from 'vue';
const firstName = ref('张')
const lastName = ref('三')

// 简写：只有 getter
// let fullName = computed(()=> `${firstName.value}-${lastName.value}`)

// 完整写法：getter + setter
let fullName = computed({
  get:()=> `${firstName.value}-${lastName.value}`,
  set:(val)=>{
    let names = val.split('-')
    firstName.value = names[0]
    lastName.value = names[1]
  }
})
</script>
```

**要点：**
- `computed` 有**缓存**，依赖不变时直接返回缓存结果；方法调用则每次都执行。
- 默认只读；需要修改时用 `get`/`set` 完整写法。

### 4.2 watch —— 监视 ref 定义的基本类型

> 对应文件：`App 12 监视ref定义基本数据类型.vue`

```vue
<script setup>
import { ref, watch } from 'vue';
let sum = ref(0)
const addSum = ()=>{ sum.value++ }

watch(sum, (newval, oldval)=>{
   console.log('newval=>',newval);
   console.log('oldval=>',oldval);
}, { immediate:true })
// 注意：监听的源是 sum 本身，不是 sum.value
</script>
```

**要点：**
- `watch(源, 回调, 配置)`，回调参数 `(新值, 旧值)`。
- `immediate: true` 表示初始化时立即执行一次。
- 监视 **ref 基本类型**直接写 `sum`（不要写 `sum.value`）。

### 4.3 watch —— 监视 ref 定义的多个基本类型

> 对应文件：`App 13 监视ref定义的多个基本数据类型 .vue`

```vue
<script setup>
import { ref, watch } from 'vue';
let sum = ref(0)
let msg = ref('张三')
const add = ()=>{ sum.value++; msg.value+='@' }

// 方法一：分开监听（各自独立回调）
// watch(sum, (newval,oldval)=>{...}, {immediate:true})
// watch(msg, (newval,oldval)=>{...}, {immediate:true})

// 方法二：合并监听（数组形式，任一变化都触发）
watch([sum, msg], ([newsum, oldsum], [newmsg, oldmsg])=>{
   console.log('sum=>', newsum, oldsum);
   console.log('msg=>', newmsg, oldmsg);
}, { immediate:true })
</script>
```

### 4.4 watch —— 监视 ref 定义的对象类型

> 对应文件：`App 14 监视ref定义的一个或多个对象数据类型.vue`

```vue
<script setup>
import { ref, watch } from 'vue';
let person2 = ref({ name: '青阳子', age: 30 })
const add = ()=>{
  person2.value.age++
  person2.value.name+='@'
}

// 直接监听整个对象：必须开启 deep，且拿不到正确的 oldval
// watch(person2, (newval,oldval)=>{...}, { immediate:true, deep:true })

// ✅ 推荐：直接监听具体属性，新老值都能拿到，不需要 deep
watch(()=>person2.value.age, (newval,oldval)=>{
   console.log('newval=>',newval, 'oldval=>',oldval);
}, { immediate:true })

// 合并监听多个属性（数组）
watch([()=>person2.value.age, ()=>person2.value.name], (newval,oldval)=>{
   console.log('newval=>',newval, 'oldval=>',oldval);
}, { immediate:true })
</script>
```

### 4.5 watch —— 监视 reactive 定义的对象类型

> 对应文件：`App 15 监视reactive定义的一个或多个对象数据类型.vue`

```vue
<script setup>
import { reactive, watch } from 'vue';
let person2 = reactive({ name: '青阳子', age: 30 })
const add = ()=>{ person2.age++; person2.name+='@' }

// 直接监听 reactive 对象：默认就是深度的，不必须开 deep，但拿不到正确 oldval
// watch(person2, (newval,oldval)=>{...}, { immediate:true })

// ✅ 推荐：监听具体属性（注意 reactive 不需要 .value）
watch(()=>person2.age, (newval,oldval)=>{
   console.log('newval=>',newval, 'oldval=>',oldval);
}, { immediate:true })

// 合并监听
watch([()=>person2.age, ()=>person2.name], (newval,oldval)=>{
   console.log('newval=>',newval, 'oldval=>',oldval);
}, { immediate:true })
</script>
```

**watch 监视 reactive 的注意点：**
- `watch` 监视 reactive 定义的响应式对象时，**默认强制开启深度监听**（`deep` 失效）。
- 监视 reactive 对象的**某个属性**时，必须写成函数 `() => person2.age`，且此时**需要手动开启 `deep`**（如果属性是对象）。
- 直接监视整个 reactive 对象，**oldval 无法正确获取**（新旧值引用相同）；要拿 oldval 请监视具体属性。

### 4.6 watchEffect —— 立即执行的侦听

> 对应文件：`App 16 watchEffect的基本使用.vue`

```vue
<script setup>
import {reactive, watchEffect} from 'vue'
let person = reactive({
	name: "青阳子", age: 18,
	job: { work: { year: 11 } },
});
const add = () => { person.age++; person.name += '@'; person.job.work.year++ }

watchEffect(()=>{
  let a = person.age
  console.log('a=>',a);
  let b = person.name
  console.log('b=>',b);
})
// watchEffect 是立即监听，用到了谁就自动监听谁（隐式依赖收集）
</script>
```

**要点：**
- `watchEffect` 初始化时**立即执行一次**，并自动收集回调中用到的响应式数据作为依赖。
- 不需要手动指定监听源，用到什么就监听什么。

### 4.7 nextTick 与 watchEffect 的 flush 时机

> 对应文件：`App 17 nextTick和watchEffect等的区别.vue`

```vue
<template>
  <div>
    <button ref="qyz" @click="change">{{ content }}</button>
  </div>
</template>
<script setup>
import { nextTick, ref, watchEffect, watchPostEffect, watchSyncEffect } from 'vue';
const content = ref(111111)
const qyz = ref()
const change = () => {
  content.value = "改变后的值"
  // 此时 DOM 还没更新，qyz.value.innerHTML 还是旧值
  nextTick(()=>{
    console.log('DOM 更新后=>', qyz.value.innerHTML);  // 拿到最新 DOM
  })
}
// flush 选项控制回调执行时机：
// 'pre'  (默认)  DOM 更新前
// 'post'        DOM 更新后（此时能拿到最新 DOM）
// 'sync'        同步执行
watchEffect(()=>{
	content.value
	console.log('qyz.value', qyz.value);
}, { flush: 'post' })   // 等价于 watchPostEffect
</script>
```

**要点：**
- `nextTick`：在**下次 DOM 更新后**执行回调，用于获取更新后的 DOM。
- `watchEffect` 的 `flush`：`'pre'` 默认（DOM 更新前）、`'post'`（DOM 更新后，别名为 `watchPostEffect`）、`'sync'`（同步，别名为 `watchSyncEffect`）。

### 4.8 watch 与 watchEffect 的区别

> 对应文件：`App 18 watch和watchEffect的区别.vue`

```vue
<script setup>
import { ref, watch, watchEffect, watchPostEffect } from 'vue'
let sum = ref(0)
let qyz = ref(null)
const sumadd = () => { sum.value++ }

// watch：明确指定监听源，初始化不执行（除非 immediate）
watch(sum, (newval, oldval, onInvalidate)=>{
	console.log('newval', newval, 'oldval', oldval);
	onInvalidate(()=>{ console.log('副作用已清理'); })
}, { flush:'post' })

// watchEffect：隐式收集依赖，初始化立即执行
watchEffect(onInvalidate => {
	console.log(sum.value);
	onInvalidate(() => { console.log('副作用已清理'); })
}, { flush: 'post' })

// watchPostEffect 是 watchEffect({ flush:'post' }) 的别名
watchPostEffect(onInvalidate => {
	console.log(sum.value);
	onInvalidate(() => { console.log('副作用已清理'); })
})
</script>
```

**区别总结：**

| 对比项 | watch | watchEffect |
|--------|-------|-------------|
| 监听方式 | 显式指定监听源 | 隐式收集回调中用到的依赖 |
| 初始执行 | 默认不执行（`immediate` 才执行） | 初始化立即执行 |
| 能否拿旧值 | 能（监视具体属性时） | 不能 |
| 副作用清理 | 支持 `onInvalidate` | 支持 `onInvalidate` |

---

## 第 5 章 生命周期

### 5.1 选项式（非语法糖）下的生命周期

> 对应文件：`App 20-1 setup非语法糖情况下生命周期，一共14个.vue`

```vue
<script>
export default {
  beforeCreate() { console.log('beforeCreate'); },
  created()      { console.log('created'); },
  beforeMount()  { console.log('beforeMount'); },
  mounted()      { console.log('mounted'); },
  beforeUpdate() { console.log('beforeUpdate'); },
  updated()      { console.log('updated'); },
  beforeUnmount(){ console.log('beforeUnmount'); },
  unmounted()    { console.log('unmounted'); },
  activated()    {},
  deactivated()  {},
  errorCaptured(){},
  setup() { console.log('setup'); }
}
// setup 没有 this，因为它在 beforeCreate 之前执行
</script>
```

**Vue 2 → Vue 3 生命周期对照表：**

| Vue 2 | Vue 3（组合式 API） | 说明 |
|-------|---------------------|------|
| beforeCreate | `setup` | 组件创建前 |
| created | `setup` | 组件创建后 |
| beforeMount | `onBeforeMount` | 挂载前 |
| mounted | `onMounted` | 挂载后 |
| beforeUpdate | `onBeforeUpdate` | 更新前 |
| updated | `onUpdated` | 更新后 |
| beforeDestroy | `onBeforeUnmount` | 卸载前 |
| destroyed | `onUnmounted` | 卸载后 |
| activated | `onActivated` | keep-alive 激活 |
| deactivated | `onDeactivated` | keep-alive 停用 |
| errorCaptured | `onErrorCaptured` | 捕获子孙错误 |

> `setup` 的存在**取代了 `beforeCreate` 和 `created`**。

### 5.2 语法糖下的生命周期 + 父子执行顺序 + KeepAlive

> 对应文件：`App 20-2 语法糖生命周期 对应HelloWorld06.vue`，子组件 `HelloWorld06.vue`、`TypeA.vue`、`TypeB.vue`

```vue
<script setup>
import { ref, shallowRef, onBeforeMount, onMounted, onBeforeUpdate, onUpdated,
  onBeforeUnmount, onUnmounted, onActivated, onDeactivated } from 'vue';
import HelloWorld from './components/HelloWorld.vue'
import TypeA from './components/TypeA.vue';
import TypeB from './components/TypeB.vue';

let isShow = ref(true)
let type = shallowRef(TypeA)
const typeA = ()=>{ type.value = TypeA }
const typeB = ()=>{ type.value = TypeB }

onBeforeMount(() => console.log('父 onBeforeMount'))
onMounted(()     => console.log('父 onMounted'))
onBeforeUpdate(()=> console.log('父 onBeforeUpdate'))
onUpdated(()     => console.log('父 onUpdated'))
onBeforeUnmount(()=> console.log('父 onBeforeUnmount'))
onUnmounted(()   => console.log('父 onUnmounted'))
onActivated(()   => console.log('父 onActivated'))
onDeactivated(() => console.log('父 onDeactivated'))
</script>
```

```vue
<!-- 模板：动态组件 + KeepAlive -->
<KeepAlive>
  <component :is="type"></component>
</KeepAlive>
```

**父子组件生命周期执行顺序（挂载阶段）：**

```
父 onBeforeMount
  → 子 onBeforeMount
  → 子 onMounted
父 onMounted
```

即：**先父后子（beforeMount），先子后父（mounted）**——父亲先准备，儿子先完成挂载，最后父亲完成。

**KeepAlive：** 被 `<KeepAlive>` 包裹的组件切换时**不会被销毁**，而是触发 `onActivated` / `onDeactivated`，可用于缓存组件状态（如表单输入、滚动位置）。

---

## 第 6 章 Hooks 与响应式进阶 API

### 6.1 自定义 Hooks（组合式函数）的封装

> 对应文件：`App 21 hooks函数的封装.vue`，`hooks/onResize.js`

Hooks 本质是**把可复用的逻辑抽离成函数**，命名通常以 `use` 开头。

**封装 `useOnResize`（`src/hooks/onResize.js`）：**

```js
import { ref, onMounted } from 'vue'
export default function useOnResize() {
    let width = ref(0);
    let height = ref(0);
    const onResize = () => {
        width.value = window.innerWidth;
        height.value = window.innerHeight;
    }
    onMounted(() => { onResize() })
    window.addEventListener('resize', onResize)
    return { width, height }
}
```

**在组件中使用：**

```vue
<script setup lang="ts">
import { ref, reactive, toRefs, onMounted} from 'vue'
import useOnResize from './hooks/onResize'
let { width, height } = useOnResize()   // 解构出响应式数据
</script>
```

**要点：**
- Hooks 把状态和操作状态的逻辑封装在一起，组件只负责调用。
- 内部可以使用 Vue 的响应式 API（`ref`、`onMounted` 等），返回响应式数据。
- 相比 Vue 2 的 mixins，Hooks 数据来源清晰、不会命名冲突。

### 6.2 toRef —— 为源对象的某个属性创建 ref

> 对应文件：`App 22 toRef的使用.vue`

```vue
<script setup lang="ts">
import { reactive, toRef } from 'vue'
let person = reactive({
	name: '青阳子',
	job: { j1: { sex: 20 } }
})
let nameRef = toRef(person, 'name')           // 为 person.name 创建 ref
let sexRef  = toRef(person.job.j1, 'sex')     // 为深层属性创建 ref
const change = ()=>{
    nameRef.value += '@'   // 修改 ref 会同步影响源对象（同源）
}
</script>
```

**要点：**
- `toRef(对象, '属性名')` 把对象的某个属性转成 ref，且与源对象**保持引用同源**——修改 `nameRef.value`，`person.name` 也跟着变，反之亦然。
- 常用于：要把 reactive 对象的某个属性单独传给别处，又想保持响应式联动。

### 6.3 toRefs —— 批量解构 reactive 且保持响应式

> 对应文件：`App 23 toRefs的使用.vue`

```vue
<script setup lang="ts">
import { reactive, toRefs } from 'vue'
let person = reactive({
	name: '青阳子', age: 28,
	job: { j1: { sex: 20 } }
})
let { name, age } = toRefs(person)     // ✅ 解构后仍是响应式 ref
let { sex } = toRefs(person.job.j1)    // 深层对象也可以 toRefs

// ❌ 反例：直接解构丢失响应式
let stateperson = person.age   // 只是普通值，不再与 person.age 联动
</script>
```

**要点：**
- `toRefs(reactive对象)` 把对象的**每个属性都转成 ref**，这样解构出来的变量仍是响应式的。
- 解决了「reactive 解构丢失响应性」的问题（见 [2.4 节](#24-reactive-丢失响应性的问题)）。
- 模板中使用解构出的变量时不需要 `.value`（模板自动解包），JS 中需要 `.value`。

### 6.4 shallowRef —— 浅层次 ref

> 对应文件：`App 24 shallowRef的使用.vue`

```vue
<script setup>
import {shallowRef} from 'vue'
let person = shallowRef({ age: 28 })
let height = shallowRef(178)
const addAge = ()=>{
  person.value.age++   // ❌ 修改深层属性不触发更新（浅响应式）
}
const addAge2 = ()=>{
  height.value++       // ✅ 基本类型正常响应
}
// 只处理基本数据类型的响应式，不处理对象内部的响应式；
// 若要让对象响应，只能整体替换 person.value = {...}
</script>
```

**要点：**
- `shallowRef` 只对 `.value` 的**整体替换**敏感，对象内部属性变化不触发更新。
- 适用：大型对象、不需要深层响应的数据，可提升性能。

### 6.5 shallowReactive —— 浅层次 reactive

> 对应文件：`App 25 shallowReactive的使用.vue`

```vue
<script setup>
import {shallowReactive} from 'vue'
let person = shallowReactive({
	name: '青阳子', age: 28,
	job: { j1: { sex: 20 } }
})
const addAge = ()=>{
  // person.age++        // ✅ 根属性响应
  person.job.j1.sex++    // ❌ 孙属性不响应（浅响应式）
}
// shallowReactive 只对根层级属性产生响应性，孙级及更深层不响应
</script>
```

### 6.6 readonly 与 shallowReadonly —— 只读代理

> 对应文件：`App 26  readyonly和shallowReadyonly的使用.vue`

```vue
<script setup>
import {readonly, shallowReadonly} from 'vue'
// readonly：全部层级只读，修改会报警告且不生效
let person = readonly({
	name: '青阳子', age: 28,
	job: { j1: { sex: 20 } }
})
// shallowReadonly：只有根层级只读，深层可改但深层不具备响应性
let person2 = shallowReadonly({
	name: '青阳子', age: 28,
	job: { j1: { sex: 20 } }
})
</script>
```

**区别：**
- `readonly`：对象所有层级属性都只读（深只读）。
- `shallowReadonly`：只有根层级属性只读，深层属性可修改但**不具备响应性**。
- 用途：把数据传给子组件时保护其不被修改。

### 6.7 toRaw —— 获取响应式对象的原始对象

> 对应文件：`App 27 toRaw.vue`

```vue
<script setup>
import { reactive, toRaw } from 'vue'
let person = reactive({
	name: '青阳子', age: 28,
	job: { j1: { sex: 20 } }
})
let p = toRaw(person)   // 拿到原始对象（非代理）
const handelClick = ()=>{
  p.age++   // 修改原始对象不会触发视图更新
}
// 返回由 reactive / readonly / shallowReactive / shallowReadonly 创建的代理对应的原始对象
// 注意：ref 不在此列（ref 要拿原始值用 xxx.value 或 toRaw(xxx.value)）
</script>
```

**用途：** 读取数据但不想触发响应式追踪（如把数据传给第三方库、打印调试），用 `toRaw` 可避免不必要的依赖收集。

### 6.8 markRaw —— 标记一个对象永远不成为响应式

> 对应文件：`App 28 markRaw.vue`

```vue
<script setup>
import { markRaw, reactive } from 'vue'
let person = reactive({ name: '青阳子', age: 28, job: { j1: { sex: 20 } } })
let p = markRaw(person)   // ⚠️ markRaw 包裹已 reactive 的对象是无效的
// 正确用法：先标记普通对象，再使用
let obj = { a: 1 }
let rawObj = markRaw(obj)
let state = reactive({ data: rawObj })  // state.data 永远不会被转成响应式
</script>
```

**要点：**
- `markRaw` 把一个普通对象标记为「永远不能转为响应式」。
- 使用场景：复杂第三方类实例、Vue 组件对象、大型不可变列表——跳过代理转换以提升性能。
- ⚠️ **不能直接包裹一个已经是 reactive 的对象**，那样无效；应先标记普通对象再使用。

### 6.9 customRef —— 自定义 ref

> 对应文件：`App 29 customRef.vue`，`hooks/useDebouncedRef.js`

`customRef` 用于自定义 ref 的依赖追踪（`track`）和触发更新（`trigger`）行为，常用于实现防抖 ref。

**封装防抖 ref（`src/hooks/useDebouncedRef.js`）：**

```js
import { customRef } from 'vue'
export default function useDebouncedRef(value, delay = 1000) {
    // track 跟踪, trigger 触发
    let timout = null;
    return customRef((track, trigger) => {
        return {
            get() {
                track()            // 读取时收集依赖
                return value;
            },
            set(newval) {
                clearTimeout(timout)
                timout = setTimeout(() => {
                    value = newval
                    console.log('发送模糊查询请求');
                    trigger()      // 延迟后触发更新
                }, delay)
            }
        }
    })
}
```

**组件中使用：**

```vue
<template>
  <input type="text" v-model="value">
  <div>{{ value }}</div>
</template>
<script setup>
import useDebounceRef from './hooks/useDebouncedRef'
let value = useDebounceRef('hello')   // 输入停止 1 秒后才更新
</script>
```

---

## 第 7 章 其他新特性

### 7.1 Teleport —— 把组件 DOM 传送到指定位置

> 对应文件：`App 30 teleport的使用.vue`，`components/Dialog.vue`，`Child.vue`，`Son.vue`

`Teleport` 可以将组件的 HTML 结构渲染到指定的 DOM 位置（如 `body`），脱离父组件的层级限制，常用于弹窗、遮罩、通知。

**弹窗组件（`Dialog.vue`）：**

```vue
<template>
	<div>
		<button @click="isShow = true">点击弹窗</button>
		<Teleport defer to="body">       <!-- 渲染到 body 下 -->
            <div v-if="isShow" class="mask">
				<div class="dialog">
					<h3>Teleport</h3>
					<h4>Teleport 能将组件 html 结构移动到指定位置</h4>
					<button @click="isShow = false">关闭弹窗</button>
				</div>
			</div>
        </Teleport>
	</div>
</template>
<script setup>
	import { ref } from "vue";
    let isShow = ref(false)
</script>
```

**要点：**
- `<Teleport to="body">`：把内容渲染到 `body` 末尾。`to` 可以是任意合法 CSS 选择器。
- `defer`：延迟挂载，等目标容器就绪后再传送（Vue 3.5+）。
- 逻辑仍属于原组件（数据、事件照常），只是 DOM 位置变了，解决弹窗被父元素 `overflow: hidden` 或层级遮挡的问题。

### 7.2 全局组件与自定义指令

> 对应文件：`App 31 全局组件和自定义指令.vue`，入口 `main.js`

在 `main.js` 中通过 `app` 实例全局注册：

```js
import { createApp } from 'vue'
import App from './App.vue'
import divider from './components/Divider.vue'
import axios from 'axios'
import { createPinia } from 'pinia';
const pinia = createPinia()
const app = createApp(App)

// 1. 全局注册组件：任意组件无需 import 即可使用 <divider>
app.component('divider', divider)

// 2. 全局属性：组件内通过 getCurrentInstance().proxy.$axios 访问
app.config.globalProperties.$axios = axios

// 3. 自定义指令（全写）
app.directive('has', {
    mounted: (el, binding) => {
        el.innerHTML = binding.value.text
        el.style.backgroundColor = binding.value.color
    }
})
// 自定义指令（简写：mounted + updated 相同逻辑）
// app.directive('has', function (el, binding) {
//     el.innerHTML = binding.value.text
//     el.style.backgroundColor = binding.value.color
// })

app.use(router).use(pinia).mount('#app')
```

**组件中使用全局指令：**

```vue
<template>
  <button v-has="{ color: 'red', text: 'vue3教程!' }"></button>
  <divider></divider>
</template>
```

**自定义指令生命周期钩子（全写）：** `created` / `beforeMount` / `mounted` / `beforeUpdate` / `updated` / `beforeUnmount` / `unmounted`，每个钩子接收 `(el, binding, vnode)`。

### 7.3 移除了 .native 修饰符（useAttrs）

> 对应文件：`App 32 取消了native.vue`，`components/NativeChild.vue`，`components/Children.vue`

Vue 2 中，给组件绑定原生事件需要加 `.native`：`<my-comp @click.native="fn">`。Vue 3 **移除了 `.native`**，默认会把**非 props 的属性（包括事件监听器）自动透传到组件根元素**（Attribute 继承）。

**父组件：**

```vue
<template>
  <NativeChild v-for="(item,index) in list" :key="index"
    :item="item"
    :class="currentIndex==index?'active':''"
    @click="change(index)"></NativeChild>
</template>
```

**子组件 `NativeChild.vue`（只有单根元素，attrs 自动落到根元素）：**

```vue
<template>
  <div>
    <div>{{ item }}</div>
  </div>
</template>
<script setup>
defineProps(['item'])
</script>
```

**useAttrs —— 手动接收透传属性（`Children.vue`）：**

```vue
<script setup>
import { useAttrs } from 'vue'
defineProps(['name'])            // name 被 props 接收
const attrs = useAttrs()         // 其余未被 props 接收的属性都在 attrs 里
console.log(attrs)               // { age: "18", hobby: "篮球" }
</script>
```

**要点：**
- Vue 3 中父组件给子组件传的属性，若子组件未用 `defineProps` 声明，会自动成为根元素的 attribute（`class`、`style`、事件监听器等会合并）。
- 多根节点组件（Fragment）不会自动继承，需用 `v-bind="$attrs"` 手动指定落到哪个元素。
- `useAttrs()` 在 `<script setup>` 中获取透传属性。

### 7.4 v-bind 合并行为

> 对应文件：`App 34 v-bind.vue`

```vue
<template>
  <div>
    <!-- 同名属性：后面的覆盖前面的 -->
    <div id="red" v-bind="{ id: 'blue' }">合并绑定</div>          <!-- 最终 id=blue -->
    <div v-bind="{ id: 'blue' }" id="red">合并绑定2</div>         <!-- 最终 id=red  -->

    <!-- class / style 会合并而非覆盖 -->
    <div class="red" v-bind="{ class: 'blue' }">合并绑定class</div>     <!-- class="red blue" -->
    <div class="bule" v-bind="{ class: 'red' }">合并绑定class</div>     <!-- class="bule red" -->
  </div>
</template>
```

**要点：**
- 普通属性（如 `id`）：**后者覆盖前者**，取决于书写顺序。
- `class` 和 `style`：会**合并**，不会覆盖。

### 7.5 v-model 及其底层机制

> 对应文件：`App 34-1 v-model以及底层机制 结合ChildModel.vue`，`components/ChildModel.vue`

**基本使用（表单元素）：**

```vue
<input v-model="msg" type="text"/>
<!-- 修饰符 -->
<input v-model.trim="msg"/>     <!-- 去除首尾空格 -->
<input v-model.lazy="msg"/>     <!-- change 时才同步（而非 input） -->
<input v-model.number="msg"/>   <!-- 转为数字 -->
```

**组件上使用 v-model（Vue 3 简洁写法，`defineModel`，Vue 3.4+）：**

```vue
<!-- 父组件 -->
<ChildModel v-model="msg"></ChildModel>
```

```vue
<!-- 子组件 ChildModel.vue：defineModel 返回一个 ref -->
<template>
  <div>
    <input v-model="msg" />
  </div>
</template>
<script setup>
const msg = defineModel()   // 等价于 props.modelValue + emit('update:modelValue')
</script>
```

**v-model 的底层机制（展开写法）：**

`v-model="msg"` 本质是 `:modelValue` + `@update:modelValue` 的语法糖：

```vue
<!-- 父组件：展开等价写法 -->
<h1>{{ msg }}</h1>
<ChildModel :modelValue="msg" @update:modelValue="handelClick"></ChildModel>
```

```vue
<!-- 子组件：手动实现 -->
<template>
  <div>
    <input :value="modelValue" @input="change"/>
  </div>
</template>
<script setup>
const props = defineProps(['modelValue'])
const emit = defineEmits(['update:modelValue'])
const change = (e)=>{
  emit('update:modelValue', e.target.value)
}
</script>
```

**v-model 带参数（多个双向绑定）：**

```vue
<!-- 父组件 -->
<ChildModel v-model:title="msg" />
<!-- 等价于 -->
<ChildModel :title="msg" @update:title="handelClick2"></ChildModel>
```

```vue
<!-- 子组件 -->
<script setup>
// 简洁：const title = defineModel('title')
// 展开：
const props = defineProps(['title'])
const emit = defineEmits(['update:title'])
const change = (e)=>{ emit('update:title', e.target.value) }
</script>
```

> Vue 2 的 `v-model` 默认用 `value`/`input`，且只能有一个；Vue 3 默认用 `modelValue`/`update:modelValue`，且支持 `v-model:xxx` 多个参数。

### 7.6 getCurrentInstance 解构 proxy（获取全局属性）

> 对应文件：`App 35 解构proxy.vue`，入口 `main.js`（挂载了 `$axios`）

```vue
<script setup>
import { onMounted, getCurrentInstance } from 'vue';
const { proxy } = getCurrentInstance();   // proxy 相当于 Vue2 的 this
console.log('proxy', proxy);

onMounted(()=>{
	console.log('axios', proxy.$axios);   // 访问 main.js 中挂的全局属性
	proxy.$axios.get('http://127.0.0.1:4523/...').then(res=>{
		console.log('res', res);
	})
})
</script>
```

**要点：**
- `getCurrentInstance()` 获取当前组件实例，`proxy` 是其公共代理，类似 Vue 2 的 `this`。
- 可访问 `app.config.globalProperties` 上挂载的全局属性（如 `$axios`）。
- ⚠️ 只在 `setup` 同步执行期间或生命周期钩子内调用有效，不要在回调/异步中调用（会拿不到实例）。生产环境中更推荐 `provide/inject` 传递全局对象。

---

## 第 8 章 路由 vue-router 4

> 对应文件：`App 33 路由.vue`，`router/index.js`，`views/HomeView.vue`、`views/AboutView.vue`

### 8.1 安装与配置

```bash
pnpm add vue-router@4
```

**路由配置（`src/router/index.js`）：**

```js
import { createWebHashHistory, createWebHistory, createRouter } from "vue-router";
import HomeView from '../views/HomeView.vue'

const routes = [
  {
    path: '/',
    name: 'HomeView',
    component: HomeView,            // 静态导入
  },
  {
    path: '/about',
    name: 'AboutView',
    component: () => import('../views/AboutView.vue')  // 路由懒加载
  }
]
const router = createRouter({
  history: createWebHistory(),      // history 模式；createWebHashHistory() 为 hash 模式
  linkExactActiveClass: 'active',   // 自定义激活类名
  routes
})
export default router;
```

**入口挂载（`main.js`）：**

```js
import router from './router';
app.use(router).mount('#app')
```

### 8.2 组件中使用路由

**模板：** `<router-link>` 导航 + `<router-view>` 出口

```vue
<template>
  <div>
    <router-link to="/">homeview</router-link>
    <router-link to="/about">aboutview</router-link>
    <router-view></router-view>
  </div>
</template>
```

**JS 编程式导航（`App 33`）：**

```vue
<script setup>
import { useRoute, useRouter } from 'vue-router'
const route = useRoute()    // 当前活跃路由（读取参数用）
const router = useRouter()  // 整个路由实例（跳转用）

const goHome = ()=>{
    router.push('/')
}
const goAbout = ()=>{
    // 1. query 传参（path + query，参数在 URL ? 后，刷新不丢）
    // router.push({ path:'/about', query: {name:'lee', age:30} })

    // 2. params 传参（name + params，参数不在 URL，刷新丢失）
    // router.push({ name:'AboutView', params:{ name:'lee', age:30 } })

    // 3. 新窗口打开
    // let { href } = router.resolve({ path:'/about' })
    // window.open(href, '_blank')

    // 4. replace 不留下历史记录
    router.replace({ path:'/about' })
}
</script>
```

**要点：**
- `useRoute` = 当前路由信息（`route.query` / `route.params`）；`useRouter` = 路由实例（`push` / `replace` / `go` / `back`）。
- `query` 用 `path`，参数显示在地址栏，刷新保留；`params` 用 `name`，参数不显示，刷新丢失（需配合动态路由 `/about/:name` 才持久）。

---

## 第 9 章 Pinia 状态管理

> 对应文件：`App 36 pinia.vue`，`store/home.js`，`views/HomeView.vue`，入口 `main.js`

Pinia 是 Vue 3 官方推荐的状态管理库，替代 Vuex。相比 Vuex：更简洁、TypeScript 友好、去掉了 mutations。

### 9.1 安装与挂载

```bash
pnpm add pinia
```

```js
// main.js
import { createPinia } from 'pinia';
const pinia = createPinia()
app.use(router).use(pinia).mount('#app')
```

### 9.2 定义 Store（`src/store/home.js`）

```js
import { defineStore } from "pinia";
export const useHomeData = defineStore('homes', {
  state: () => ({
    name: "小猪课堂",
    age: 25,
    sex: "男",
    books: [
      { id:1, name:'数学', status:false },
      { id:2, name:'语文', status:false },
      { id:4, name:'化学', status:true },
    ]
  }),
  getters: {
    // 普通 getter（推荐用普通函数，this 指向 store）
    activeData(state){
      return state.age + 100
    },
    // getter 中调用其他 getter：用 this
    addActiveData(state){
      return this.activeData + 100
    },
    // 带参数的 getter：返回一个函数
    activeNum(state){
      return (num) => state.age + num
    }
    // ⚠️ 若需要用 this，不要用箭头函数（this 指向会错）
  },
  actions: {
    // 同步：直接用 this 改 state（推荐普通函数，不要箭头函数）
    // changeAge(num){ this.age = num }

    // 异步：支持 async/await 或定时器
    asyncAddAge(num){
      setInterval(()=>{
        this.age += num
      }, 1000)
    }
  }
})
```

### 9.3 组件中使用 Store（`views/HomeView.vue`）

```vue
<template>
  <div>
    <h4>{{ store.name }}</h4>
    <h4>{{ age }}</h4>
    <h4>getters简单使用：{{ activeData }}</h4>
    <h4>getters带参：{{ store.activeNum(320) }}</h4>
    <button @click="changeName">更改姓名</button>
    <button @click="reset">重置store</button>
    <button @click="patchStore">批量修改数据</button>
    <button @click="saveAge">修改数据</button>
  </div>
</template>
<script setup lang="ts">
import { useHomeData } from '../store/home'
import { storeToRefs } from 'pinia';
const store = useHomeData()

// storeToRefs：解构出响应式的 state / getters（保持响应式）
const { name, age, sex, activeData, activeNum } = storeToRefs(store);

const changeName = ()=>{ name.value = '张三' }
const reset = ()=>{ store.$reset() }   // 重置回初始 state
const patchStore = ()=>{
  // 方式1：对象批量修改
  // store.$patch({ name:'李四', age:40 })
  // 方式2：函数式批量修改（适合数组等复杂操作）
  store.$patch((state) => { state.age = 60 })
  // 方式3：整体替换
  // store.$state = { age: 6, name: '张三', sex:'女' }
}
const saveAge = ()=>{ store.asyncAddAge(2) }  // 调用 action
</script>
```

**要点：**
- 直接修改 state 合法（`store.name = 'xx'` 或解构后的 `name.value = 'xx'`），不像 Vuex 必须走 mutation。
- `storeToRefs(store)` 解构 state/getters 保持响应式（类似 `toRefs`）；**actions 直接从 store 解构即可，不需要 storeToRefs**。
- `$patch` 批量修改，性能更好且是一次提交；`$reset` 重置；`$state` 整体替换；`$subscribe` 监听 state 变化。
- `getters` / `actions` 中要用 `this` 时，必须用**普通函数**，不能用箭头函数。

---

## 第 10 章 动画 Transition

> 对应文件：`App 37 vue动画1.vue`、`App 37-1动画2 小球滚动.vue`、`App 37-2动画3 小球滚动的另外写法.vue`

Vue 用内置 `<Transition>` 组件为**单个元素/组件**的进入与离开添加过渡动画（条件渲染 `v-if`、`v-show` 或动态组件切换时触发）。

### 10.1 过渡类名（6 个）

`<Transition name="fade">` 会在合适时机给元素加上以下类名：

| 类名 | 时机 |
|------|------|
| `fade-enter-from` | 进入开始状态（插入前） |
| `fade-enter-active` | 进入过程中（定义过渡曲线） |
| `fade-enter-to` | 进入结束状态 |
| `fade-leave-from` | 离开开始状态 |
| `fade-leave-active` | 离开过程中 |
| `fade-leave-to` | 离开结束状态 |

### 10.2 基础淡入淡出

```vue
<template>
  <button @click="show=!show">点击</button>
  <Transition name="fade">
    <p v-if="show">点击就变化</p>
  </Transition>
</template>
<script setup>
import { ref } from 'vue';
let show = ref(true)
</script>
<style scoped>
.fade-leave-active, .fade-enter-active {
  transition: all 1s linear;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
  color: #f00;
}
</style>
```

### 10.3 用 CSS animation 动画（bounce）

```vue
<Transition name="bounce">
  <p v-if="show">Hello here is some bouncy text!</p>
</Transition>
```

```css
.bounce-leave-active { animation: bounce-in 1s linear reverse; }
.bounce-enter-active { animation: bounce-in 1s linear; }
@keyframes bounce-in {
  0%   { transform: scale(0); }
  50%  { transform: scale(1.25); }
  100% { transform: scale(1); }
}
```

> `appear` 属性：让元素**初次渲染**也执行进入动画：`<Transition name="bounce" appear>`。
> ⚠️ `<Transition>` 是为「切换动画」设计的，不是为循环动画；持续循环动画请直接用 CSS `animation: ... infinite`。

### 10.4 元素间过渡（状态切换按钮）

```vue
<Transition name="slide" mode="out-in">
  <button v-if="docState === 'saved'"   @click="docState='edited'">Edit</button>
  <button v-else-if="docState === 'edited'" @click="docState='editing'">Save</button>
  <button v-else-if="docState === 'editing'" @click="docState='saved'">Cancel</button>
</Transition>
```

```css
.slide-leave-active, .slide-enter-active { transition: all 0.2s linear; }
.slide-enter-from { opacity: 0; transform: translateY(30px); }
.slide-leave-to   { opacity: 0; transform: translateY(-30px); }
```

> `mode="out-in"`：旧元素先离开，新元素再进入（避免同时重叠）；`in-out` 反之。

### 10.5 列表过渡（购物车小球滚动示例）

> 对应 `App 37-1` / `App 37-2`：用 `<Transition>` 包裹数量控件，加减时 `-` 按钮滑入滑出。

```vue
<template>
  <div class="cartcontrol">
    <transition name="move">
      <div class="cart-decrease" v-show="food.count > 0" @click.stop.prevent="decreaseCart">
        <span class="inner">-</span>
      </div>
    </transition>
    <div class="cart-count" v-show="food.count > 0">{{ food.count }}</div>
    <div class="cart-add" @click="addCart">+</div>
  </div>
</template>
<script setup>
import { ref } from 'vue'
let food = ref({ count: 2 })
const addCart = () => {
  if (!food.value.count) food.value.count = 1
  else food.value.count++
}
const decreaseCart = () => {
  if (food.value.count) food.value.count--
}
</script>
<style>
.move-enter-active, .move-leave-active { transition: all 0.4s linear; }
.move-enter-from, .move-leave-to {
  opacity: 0;
  transform: translate3d(24px, 0, 0) rotate(180deg);
}
</style>
```

> 多元素列表的整体动画（带位移）请用 `<TransitionGroup>`，并为每个子项提供唯一 `key`。

---

## 附录 常用命令速查

### 项目创建与运行

```bash
corepack enable                    # 启用 pnpm（Node 16.13+）
pnpm create vite                   # 交互式创建 Vite 项目
pnpm create vite my-app --template vue   # 一步创建 Vue 项目
cd my-app
pnpm install                       # 安装依赖
pnpm dev                           # 启动开发服务器
pnpm build                         # 生产构建
pnpm preview                       # 预览构建产物
```

### 依赖管理

```bash
pnpm add vue-router@4 pinia axios        # 安装生产依赖
pnpm add -D @vitejs/plugin-vue           # 安装开发依赖
pnpm remove <pkg>                        # 移除依赖
pnpm update                              # 更新依赖
```

### 组合式 API 速查

| API | 作用 |
|-----|------|
| `ref` | 基本/引用类型响应式（JS 中 `.value`） |
| `reactive` | 对象类型深响应式（不需 `.value`） |
| `computed` | 计算属性（带缓存） |
| `watch` | 侦听指定数据源 |
| `watchEffect` | 立即执行，自动收集依赖 |
| `watchPostEffect` | `watchEffect` 的 `flush:'post'` 别名 |
| `nextTick` | DOM 更新后执行回调 |
| `toRef` / `toRefs` | 保持引用同源地解构 reactive |
| `shallowRef` / `shallowReactive` | 浅响应式 |
| `readonly` / `shallowReadonly` | 只读代理 |
| `toRaw` | 取响应式对象的原始对象 |
| `markRaw` | 标记对象永不响应式 |
| `customRef` | 自定义 ref 的 track/trigger |
| `defineProps` / `defineEmits` | 父子通信（编译器宏，无需 import） |
| `defineExpose` | 暴露组件内部给父组件 |
| `defineModel` | 组件 v-model 简写（3.4+） |
| `provide` / `inject` | 跨层级通信 |
| `useAttrs` | 获取透传属性 |
| `getCurrentInstance` | 获取当前组件实例 |
| `onMounted` 等 | 生命周期钩子 |

### 路由（vue-router 4）

```js
router.push('/path')              // 跳转（留历史）
router.replace('/path')           // 跳转（不留历史）
router.go(-1)                     // 后退/前进
route.query / route.params        // 读取参数
```

### Pinia

```js
const store = useXxxStore()
store.name = 'xx'                 // 直接改
store.$patch({...})               // 批量改
store.$patch(state => {...})      // 函数式批量改
store.$reset()                    // 重置
storeToRefs(store)                // 解构保持响应式
```



