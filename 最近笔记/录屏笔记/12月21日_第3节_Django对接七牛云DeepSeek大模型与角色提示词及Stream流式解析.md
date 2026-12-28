### 第3节：Django 对接七牛云 DeepSeek 大模型、角色提示词与 Stream 流式解析

#### 本节推进脉络总览

在完成前序“资源中心”与“在线学习”模块的文件上传、下载及视频播放业务后，本节正式切入后台管理系统的 **AI 智能问答**模块（`00:00` → `46:08`）。我们先明确企业业务系统嵌入大模型的技术路线，随后依托七牛云 AI 大模型平台提供的 OpenAI 兼容接口，走通从前端原生 `fetch` 请求改造、Django `ai` 应用搭建、API Key 凭证签发、四类对话角色（`system` / `user` / `assistant` / `tool`）设定，到阻塞式响应结构拆解与双端 `stream` 流式 SSE 数据帧逐行解码的完整链路，为下一节通过 `StreamingHttpResponse` 将流式分块实时回推前端做好准备。

```
[前端 src/views/ai/index.vue]
  │  导入 uploadServer ('http://localhost:8000')
  │  原生 fetch POST '/ai/'  ──► JSON 请求体: { prompt: q, stream: true }
  │  (绕过 Axios JSON 响应拦截器，预留 reader.read() + while(true) 解析 SSE 帧直至 [DONE])
  ▼
[Django 后端 django_vue_back2617]
  ├─ 应用与路由初始化: startapp ai ─► INSTALLED_APPS 注册 "ai" ─► path("ai/", AiView.as_view())
  ├─ 参数提取: q = CustomerUtils.get_params(request).get("prompt")
  ├─ 阶段一（阻塞式联调）: payload["stream"] = False
  │    └─ requests.post("https://api.qnaigc.com/v1/chat/completions", json=payload, headers=headers)
  │    └─ 逐层解构 response.json()["choices"][0]["message"]["content"]，对比 system 角色提示词效果
  └─ 阶段二（双端流式解析）: payload["stream"] = True + requests.post(..., stream=True)
       └─ 排错 iter_row / iter_rows ─► 修正为 for chunk in response.iter_lines(): chunk.decode("utf-8")
       └─ 剖析三段 SSE 帧: reasoning_content（思考链）─► content（正式回答）─► data: [DONE]
       └─ 引入 from django.http import StreamingHttpResponse，衔接下节生成器流式回推
```

| 阶段划分 | 时间区间 | 核心技术动作与交付成果 |
| :--- | :--- | :--- |
| **九、模型广场选型与 `ai` 应用初始化** | `00:00 - 06:42` | 对比云端 API 与本地部署优劣；在七牛云模型广场选定 `deepseek/deepseek-v4-flash-20260731` 并解读示例代码；创建 Django `ai` 应用、精简无用文件、注册 `"ai"` 与挂载 `path("ai/", AiView.as_view())`。 |
| **十、前端 `fetch` 改造与流式交互原理** | `06:43 - 15:45` | 解析 `src/views/ai/index.vue` 采用原生 `fetch` 的原因；导入 `uploadServer` 并放开 `/ai/` 请求代码；排查误触历史命令重复执行 `startapp ai` 的冲突报错；辨析流式（打字机效果）与阻塞式响应；在 `AiView.post` 中提取 `prompt`。 |
| **十一、API Key、对话角色与阻塞式实测** | `15:46 - 33:20` | 迁入官方 `requests.post` 代码；在七牛云控制台创建 `ai2617` API Key 并掌握限额、掩码与禁用删除规则；拆解 `messages` 四类角色与 `system` 收窄知识域机制；实测阻塞式返回结构并对比定制身份（“大聪明”）与通用助手的回复差异。 |
| **十二、双端 `stream` 开启与 SSE 帧剖析** | `33:21 - 46:08` | 同步开启 `payload["stream"] = True` 与 `requests.post(..., stream=True)`；排查 `AttributeError: 'Response' object has no attribute 'iter_rows'` 并修正为 `iter_lines()` + `.decode("utf-8")`；拆解 `reasoning_content`、`content` 与 `[DONE]` 帧结构，导入 `StreamingHttpResponse`。 |

---

#### 九、七牛云 AI 模型广场接入示例解读与 Django ai 应用路由初始化（00:00 - 06:42）

##### 9.1 企业级业务嵌入 AI 问答的架构定位与云端 vs 本地模型选型

在实际企业项目（如教务管理、考勤与成绩管理平台）中嵌入 AI 问答模块，最终目标并非仅仅放一个脱离业务的通用聊天框，而是让大模型能够围绕**当前系统的业务上下文**回答问题、执行统计任务。例如在考勤或成绩管理场景下，用户只需用自然语言输入“帮我统计某班级某学生本月的出勤情况”，AI 模块就能调用系统内部的数据查询工具完成检索与汇总。

这一完整愿景在工程落地时分为两个递进阶段：
1. **模型快速对接阶段（本节核心）**：先打通前后端与大模型的标准对话链路，支持灵活切换不同厂商的大语言模型并完成流式问答交互。
2. **业务知识与工具调用阶段（后续深化）**：结合提示词工程与工具调用（Tool Calling），赋予模型查询当前项目业务数据库的能力。

在对大语言模型进行工程接入时，通常存在两种部署与调用方案：

| 接入方案 | 实现方式 | 优势与局限性 | 企业常规选型结论 |
| :--- | :--- | :--- | :--- |
| **本地私有化部署** | 在自有服务器本地部署开源模型权重并自行推理 | 若部署小参数量模型，逻辑推理与指令遵循能力较弱；若部署大参数量满血模型，对高端显卡算力与运维硬件投入要求极高。 | 除极高涉密隔离环境外，常规中小型业务系统较少直接采用。 |
| **第三方云平台在线 API** | 直接按量购买云厂商托管的在线大模型算力服务 | 无需承担显卡硬件投入，开箱即用，可按需无缝切换 DeepSeek、GLM、Kimi、豆包、通义千问等主流满血模型。 | **主流首选方案**，开发成本低、响应速度快且模型迭代切换灵活。 |

由于前序资源中心模块已经接入了七牛云平台，而七牛云控制台内同样集成了 **AI 大模型平台**（聚合了多家主流厂商模型并提供统一的接入网关），我们可以直接复用七牛云账号体系完成大模型对接。

##### 9.2 七牛云 AI 模型广场检索 DeepSeek-V4-Flash 与 OpenAI 兼容示例代码解读

进入七牛云控制台的 **AI 大模型平台 -> 模型服务 -> 模型广场**（`https://portal.qiniu.com/ai-inference/model`），可以看到平台内提供了丰富的在线模型卡片，包括 `DeepSeek-V4.1-Flash-1214`、`DeepSeek-V4-Flash-20260731`、`GLM-5.2`、`Kimi-K2.7-Code`、`Doubao` 等系列。

本节我们选定带有“热门”、“工具调用”、“深度思考”标签的 **`DeepSeek-V4-Flash-20260731`** 模型点开详情抽屉，首先核对“API 接入”与“示例代码”页签中的关键接入元数据：
- **模型全称 ID（`model` 参数值）**：`deepseek/deepseek-v4-flash-20260731`（模型别名为 `deepseek-v4-flash-20260731`，上下文窗口支持 `1000000` Tokens）。
- **兼容协议类型**：同时提供 **OPENAI** 兼容模式（BaseURL 为 `https://api.qnaigc.com/v1`）与 **ANTHROPIC** 兼容模式（BaseURL 为 `https://api.qnaigc.com`）。

切换到 **示例代码** 页签，选择 API 类型为 `OPENAI`：当语言选为 `Shell` 时，平台给出了标准的 `curl` 请求结构，清晰展示了目标接口地址、请求方式、认证请求头与 JSON 请求体：

```
curl https://api.qnaigc.com/v1/chat/completions \
--request POST \
--header 'Authorization: Bearer <API_KEY>' \
--header 'Content-Type: application/json' \
--data '{
  "stream": false,
  "model": "deepseek/deepseek-v4-flash-20260731",
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful assistant."
    },
    {
      "role": "user",
      "content": "Hello!"
    }
  ]
}'
```

再将语言切换为 **`Python`**（右侧同时支持 `Shell`、`JavaScript`、`Python` 三种语言模板），可以看到基于 Python `requests` 库的标准调用示例：

```
import requests

url = "https://api.qnaigc.com/v1/chat/completions"
headers = {
    "Authorization": "Bearer <API_KEY>",
    "Content-Type": "application/json"
}
payload = {
    "stream": False,
    "model": "deepseek/deepseek-v4-flash-20260731",
    "messages": [
        {
            "role": "system",
            "content": "You are a helpful assistant."
        },
        {
            "role": "user",
            "content": "Hello!"
        }
    ]
}

response = requests.post(url, json=payload, headers=headers)

print(response.json())
```

与前序七牛云对象存储上传、删除文件直接参考官方 SDK 示例代码的思路一致，这里官方已经给出了完整的 Python HTTP 调用模板，我们只需在 Django 后端新建专门的 `ai` 业务模块承载并改造这段请求逻辑即可。

##### 9.3 创建 Django ai 应用、精简目录、注册 INSTALLED_APPS 与挂载路由

前端工程中已经预置了“AI问答 -> DeepSeek”视图页面（`src/views/ai/index.vue`），为了在后端与之呼应，我们先回到 PyCharm 中的 `django_vue_back2617` 项目创建 `ai` 子应用。

在当前阶段，AI 对话接口仅负责接收前端发来的用户问题并转发至云端大模型交互，暂不涉及数据库表持久化存储，因此无需在 `models.py` 中编写任何 ORM 模型类，也不需要执行数据库迁移命令。

**第一步：在 PyCharm 终端创建 `ai` 应用**

```bash
python manage.py startapp ai
```

生成 `ai` 目录后，删除当前用不到的 `tests.py` 与 `admin.py` 文件，仅保留精简的 `migrations/`、`__init__.py`、`apps.py`、`models.py`（留空不写模型）与核心业务视图 `views.py`。

**第二步：在全局 `django_vue_back2617/settings.py` 中注册 `"ai"` 应用**

打开 `django_vue_back2617/settings.py`，在 `INSTALLED_APPS` 列表末尾追加 `"ai"`：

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
    "user",
    "clazz",
    "course",
    "student",
    "source",
    "ai"
]
```

**第三步：在 `ai/views.py` 中声明类视图 `AiView` 骨架**

打开 `ai/views.py`，导入 Django 的 `View` 基类并创建 `AiView` 占位：

```python
from django.shortcuts import render
from django.views import View


# Create your views here.
class AiView(View):
    pass
```

**第四步：在根路由 `django_vue_back2617/urls.py` 中挂载 `ai/` 路径**

打开 `django_vue_back2617/urls.py`，导入 `AiView` 并将所有以 `ai/` 开头的请求交由 `AiView.as_view()` 分发：

```python
from django.urls import path
from dept.views import DeptView
from role.views import RolesView
from user.views import UserView
from clazz.views import ClazzView
from course.views import CourseView
from student.views import StudentView
from source.views import SourceView
from ai.views import AiView

urlpatterns = [
    path("dept/", DeptView.as_view()),
    path("role/", RolesView.as_view()),
    path("user/", UserView.as_view()),
    path("clazz/", ClazzView.as_view()),
    path("course/", CourseView.as_view()),
    path("student/", StudentView.as_view()),
    path("source/", SourceView.as_view()),
    path("ai/", AiView.as_view())
]
```

至此，后端 `ai/` 路由入口已经就绪。接下来究竟应当在 `AiView` 中编写 `get` 还是 `post` 方法、接收什么字段名，我们需要先到前端 `src/views/ai/index.vue` 中核对既有的请求契约。

---

#### 十、前端 ai/index.vue 原生 fetch 请求改造与流式 vs 阻塞式交互原理（06:43 - 15:45）

##### 10.1 剖析前端 ai/index.vue 为何放弃封装的 Axios 改用原生 fetch

切换到前端工程 `src/views/ai/index.vue`，查看 `methods` 中的 `async send()` 方法。在初始模板中，`try { ... }` 块内的请求与流式读取代码处于整体注释状态：

```
      /* ---------- 流式拉取 ---------- */
      try {
        // 这里用 fetch 举例，如需 axios 可改用 axios.post(url,{prompt:q,stream:true}, {responseType:'stream'})
        // const resp = await fetch(uploadServer + '/ai/chat/stream', {
        //   method: 'POST',
        //   headers: {'Content-Type': 'application/json'},
        //   // 提示词   prompt  提示词工程
        //   body: JSON.stringify({prompt: q, stream: true})
        // });
        // const reader = resp.body.getReader();
        // const decoder = new TextDecoder('utf-8');
        // let full = '';
        // while (true) {
        //   const {done, value} = await reader.read();
        //   if (done) break;
        //   // 逐块解码
        //   const chunk = decoder.decode(value, {stream: true});
        //   // 简单处理 SSE 格式：去掉 data: 前缀
        //   chunk.split('\n').filter(l => l.startsWith('data: ')).forEach(l => {
        //     console.log(">>>>>", JSON.stringify(l))
        //     const txt = l.slice(6);
        //     if (txt === '[DONE]') return;
        //     try {
        //       const obj = JSON.parse(txt);
        //       const delta = obj.choices[0]?.delta?.content || '';
        //       full += delta;
        //       // 打字机效果
        //       this.$set(this.talkList, aiIdx, {
        //         role: 'robot',
        //         content: full,
        //         html: this.formatContent(full)
        //       });
        //     } catch (error) {
        //       console.log(error)
        //     }
        //   });
        // }
      } catch (e) {
```

为什么这里没有沿用项目 `src/utils/request.js` 中统一封装的 Axios 实例（`instance`），而是直接使用浏览器原生的 **`fetch` API**？原因主要有两点：
1. **绕过 Axios 统一拦截器的固定 JSON 校验**：项目中封装的 Axios 请求/响应拦截器是针对常规 CRUD 业务设计的（默认等待一次完整的 JSON 对象 `{ code: 200, data: ... }` 返回并执行状态码拦截）。而大模型问答走的是持续推送文本分块的 SSE（Server-Sent Events）数据流，并不是单个常规业务 JSON 响应包，无需也不宜经过原有的响应拦截器处理。
2. **原生支持 `ReadableStream` 逐块读取**：浏览器环境下原生 `fetch` 返回的 `resp.body` 天然是 `ReadableStream` 流对象，可以直接调用 `resp.body.getReader()` 配合 `TextDecoder('utf-8')` 在 `while (true)` 循环中边接收边解码渲染。

##### 10.2 导入 uploadServer、放开 fetch 请求代码与接口路径改造

将 `try` 块中被注释的 `fetch` 与流式解析代码全部取消注释后，我们只需重点调整两处核心配置（后续的 SSE 分块解码拼接逻辑模板已经完备，无需手写改动）：

1. **从全局配置 `@/settings` 导入后端服务地址 `uploadServer`**：在 `src/settings.js` 中，我们已经配置了 `uploadServer: 'http://localhost:8000'`。仿照 `src/views/online/index.vue` 的导入路径写法，在 `src/views/ai/index.vue` 的 `<script>` 顶部按需导入 `{uploadServer}`。
2. **对齐后端路由路径与确认请求参数**：原模板拼接的路径是 `uploadServer + '/ai/chat/stream'`，而我们在 Django `urls.py` 中注册的路由路径为 `ai/`，因此将请求地址修改为 `uploadServer + '/ai/'`。

修改后的 `src/views/ai/index.vue` `<script>` 关键代码如下：

```javascript
import {uploadServer} from '@/settings'
export default {
  name: 'AiChat',
  // ... data 定义省略 ...
  methods: {
    async send() {
      // ... 前置输入校验与 talkList 占位推入逻辑 ...
      /* ---------- 流式拉取 ---------- */
      try {
        // 这里用 fetch 举例，如需 axios 可改用 axios.post(url,{prompt:q,stream:true}, {responseType:'stream'})
        const resp = await fetch(uploadServer + '/ai/', {
          method: 'POST',
          headers: {'Content-Type': 'application/json'},
          // 提示词
          body: JSON.stringify({prompt: q, stream: true})
        });
        const reader = resp.body.getReader();
        const decoder = new TextDecoder('utf-8');
        let full = '';
        while (true) {
          const {done, value} = await reader.read();
          if (done) break;
          // 逐块解码
          const chunk = decoder.decode(value, {stream: true});
          // 简单处理 SSE 格式：去掉 data: 前缀
          chunk.split('\n').filter(l => l.startsWith('data: ')).forEach(l => {
            console.log(">>>>>", JSON.stringify(l))
            const txt = l.slice(6);
            if (txt === '[DONE]') return;
            try {
              const obj = JSON.parse(txt);
              const delta = obj.choices[0]?.delta?.content || '';
              full += delta;
              // 打字机效果
              this.$set(this.talkList, aiIdx, {
                role: 'robot',
                content: full,
                html: this.formatContent(full)
              });
            } catch (error) {
              console.log(error)
            }
          });
        }
      } catch (e) {
        // ... 异常兜底提示 ...
      }
    }
  }
}
```

核对 `fetch` 调用的四个核心要素：
- **请求地址**：`uploadServer + '/ai/'`（即 `http://localhost:8000/ai/`）。
- **请求方法**：`method: 'POST'`，这决定了后端 `AiView` 中必须定义 `def post(self, request):` 来接收请求。
- **请求头声明**：`headers: {'Content-Type': 'application/json'}`，声明前端携带的参数格式为 JSON。
- **请求体序列化**：`body: JSON.stringify({prompt: q, stream: true})`。原生 `fetch` 不会像 Axios 那样自动把 JavaScript 对象序列化为 JSON 字符串，因此必须显式调用 `JSON.stringify(...)` 转换。其中 `q` 来自页面输入框双向绑定的 `this.contentVal`（即用户输入的提问文本），挂载在键名 `prompt`（提示词，键名本身只是前后端约定的字段标识，后端按同名键提取即可）下；`stream: true` 表示期望流式返回（我们后端后续固定按流式实现，因此前端该布尔标记带不带均不影响主逻辑）。

##### 10.3 启动后端排错实录：误触历史命令重复执行 startapp ai 引发冲突

前端页面登录准备查看 AI 问答界面时，发现后端服务尚未运行。切回 PyCharm 终端准备启动服务时，若直接按方向键“上”调取上一条历史命令回车，会误将刚才执行过的 `python manage.py startapp ai` 再次运行一遍，终端随即抛出如下错误（`10:50 - 11:41`）：

```
(django_vue_back) E:\PycharmProjects\python2617\django_vue_back2617>python manage.py startapp ai
CommandError: 'ai' conflicts with the name of an existing Python module and cannot be used as an app name. Please try another name.
```

- **报错原因还原**：第一眼看到 `'ai' conflicts with the name of an existing Python module and cannot be used as an app name` 时，容易误以为 `ai` 是 Python 内置保留模块名不能使用。但检查项目目录与终端命令历史即可发现，报错的真正原因是当前项目根目录下**刚刚已经创建过 `ai` 应用包**，而终端误操作又执行了一次 `startapp ai`（并非 `runserver`），Django 检测到同名模块 `ai` 已存在，故拒绝覆盖创建。
- **修正启动命令**：无需修改应用名 `ai`，直接在终端输入正确的开发服务器启动命令即可正常拉起后端：

```bash
python manage.py runserver
```

服务输出 `System check identified no issues (0 silenced).` 并监听 `http://127.0.0.1:8000/`，前端即可正常登录进入“AI问答 -> DeepSeek”聊天界面。

##### 10.4 流式响应（打字机效果）vs 阻塞式响应的交互体验对比与 SSE 循环读取机制

在大模型问答应用中，后端向前端返回生成内容有两种截然不同的传输模式：

| 对比维度 | 非流式 / 阻塞式（Blocking，`stream: false`） | 流式输出（Streaming，`stream: true`） |
| :--- | :--- | :--- |
| **后端与模型返回时机** | 必须等待大模型将整道问题的全部思考与回答 Token 完全生成完毕后，一次性打包成单个完整 JSON 返回。 | 大模型在生成回答的过程中，每产出一小段增量词元（Token），就立即通过长连接推送一帧数据。 |
| **前端页面表现** | 在结果彻底生成完之前，页面长时间处于空白等待、无任何文字反馈状态；等几十秒甚至一分钟后整段文字突然一次性弹出。 | 类似 DeepSeek 官网或豆包的**打字机效果**，用户提问后几乎立刻看到文字逐字逐句动态浮现。 |
| **用户体验评价** | 面对复杂推理问题时等待焦虑感强，甚至让用户误以为页面卡死，交互体验较差。 | 首字响应极快，用户可以边看边读，是现代 AI 对话产品的标准交互形态。 |

回看 `src/views/ai/index.vue` 第 `64 ~ 87` 行的流式读取代码，其核心配合机制如下：
1. **`while (true)` 持续拉取流分块**：由于流式响应会源源不断地输出多帧数据，前端开启 `while (true)` 循环反复调用 `await reader.read()` 读取字节流，直到流彻底关闭（`if (done) break;`）。
2. **识别 `[DONE]` 结束哨兵**：按 OpenAI 兼容的 SSE 协议规范，每一行有效数据均以 `'data: '` 开头（`l.startsWith('data: ')`），截取掉前 6 个字符（`const txt = l.slice(6)`）后，当模型回答彻底结束时，服务端会发送最后一帧 `data: [DONE]`。前端判断 `if (txt === '[DONE]') return;` 即跳过 JSON 解析；否则执行 `JSON.parse(txt)` 取出增量文本 `obj.choices[0]?.delta?.content || ''`，累加到 `full` 字符串并通过 `this.$set(this.talkList, aiIdx, ...)` 实时刷新聊天气泡，从而呈现平滑的打字机效果。

##### 10.5 后端 AiView.post 提取前端 JSON 请求体中的 prompt 用户问题

确认前端发送的是 `POST` 请求且 JSON 请求体携带 `{prompt: q, stream: true}` 后，我们回到后端 `ai/views.py` 编写 `post` 方法。

项目在 `utils/customer_utils.py` 中已经封装好了通用的请求参数解析工具 `CustomerUtils.get_params(request)`（能够统一将 `request.body` 中的 JSON 字符串反序列化为 Python 字典）。我们直接导入 `CustomerUtils`，调用 `.get("prompt")` 即可拿到用户提问文本 `q`：

```python
from django.shortcuts import render
from django.views import View
from utils.customer_utils import CustomerUtils


# Create your views here.
class AiView(View):
    def post(self, request):
        q = CustomerUtils.get_params(request).get("prompt")
```

拿到用户问题 `q` 后，下一步核心工作就是在 `AiView.post` 中把 `q` 提交给七牛云托管的 DeepSeek 大模型。

---

#### 十一、API Key 凭证创建、messages 四类对话角色与阻塞式接口联调实测（15:46 - 33:20）

##### 11.1 迁入官方 requests.post 调用骨架与请求地址、请求头解析

切换到七牛云模型广场的 `DeepSeek-V4-Flash-20260731` 详情抽屉，点击 Python 示例代码右上角的“复制代码”，将其粘贴到 `ai/views.py` 的 `AiView.post` 方法中，并将 `import requests` 移至文件顶部统一管理。我们先逐项梳理请求地址与请求头的作用：

1. **服务器接口地址 `url`**：
   `url = "https://api.qnaigc.com/v1/chat/completions"`。这是七牛云 AI 推理网关对外暴露的固定接口地址。线上云平台网关地址一旦发布，为了保障海量已上线客户应用的稳定性，通常不会随意变更；在实际工程中既可以直接定义在视图或常量中，若后续需要灵活切换多家第三方模型供应商（如同时对接七牛云、阿里云百炼或 DeepSeek 官方直连网关），也可以将其抽离到全局 `settings.py` 中统一维护。
2. **请求头 `headers`**：
   - `"Content-Type": "application/json"`：声明向大模型网关发送的请求载荷 `payload` 为 JSON 格式（配合 `requests.post(url, json=payload, ...)` 自动完成序列化）。
   - `"Authorization": "Bearer <API_KEY>"`：**用户身份识别与计费凭证**。正如调用七牛云对象存储上传文件必须携带签名 Token 一样，在线大模型 API 属于按 Token 消耗计费的商业服务，网关必须通过 `Authorization` 请求头校验调用者身份并从对应账户扣费。

##### 11.2 七牛云控制台创建 API Key（ai2617）及限额、掩码与禁用删除生命周期

为了获取 `<API_KEY>` 凭证，在模型详情抽屉切回 **API 接入** 页签，点击 **前往 API Key 管理**（或从左侧导航栏进入 **接入管理 -> API Key**，地址为 `https://portal.qiniu.com/ai-inference/api-key`）：

1. **新建 API Key 与消费限额防护**：
   点击右上角 **`+ 创建 API Key`** 按钮，在弹窗中填写：
   - **名称**：输入 `ai2617`。
   - **消费限额（选填）**：支持 **`不限额`**、**`日限额`**、**`月限额`**、**`总限额`** 四档策略。例如为某个测试 Key 设置总限额 5 元，即便后续开发调试时不慎发生凭证泄露，攻击者最多也只能消耗 5 元额度即被自动熔断，不会造成账户资金的无限损失。此处演示保持默认的 `不限额`，点击 **`创建 API Key`**。
2. **单次明文展示与自动遮盖机制**：
   创建成功的瞬间，控制台会完整展示一次 `sk-...` 开头的明文密钥，我们立即点击复制并填入后端代码的 `Authorization` 字段中。一旦关闭弹窗刷新列表，控制台页面上的 Key 列会自动打码遮盖（仅保留首尾极少字符，中间全部替换为 `******`），无法再次查看完整明文；若遗失明文，只能新建 Key 并废弃旧 Key。
3. **禁用与删除的先后约束**：
   在 API Key 管理列表右侧的操作栏中，新建的 `ai2617` 状态为 **`启用中`**。若后续发现密钥疑似泄露或项目下线不再使用，可以随时点击 **`禁用`** 令该凭证立即失效；展开 **`更多`** 菜单（包含模型范围、IP 白名单、标签、重命名、IP 信息、删除）可以看到，处于“启用中”状态的 Key 其 **`删除`** 按钮呈置灰不可点状态并标注 **`需先禁用`**——即必须先执行“禁用”切断线上调用，随后才允许彻底“删除”。

> [!IMPORTANT]
> **API Key 安全脱敏与工程规范**：API Key 直接关联云账户计费额度，严禁写入前端 Vue/JS 代码，也严禁将真实明文密钥提交至公开 Git 仓库。下文所有后端代码块中的密钥统一脱敏表示为 `"Bearer sk-xxxxxxxxxxxxxxxxxxxxxxxx"`（七牛云网关对标准 `"Bearer sk-..."` 及省略 `Bearer ` 前缀的写法均兼容，工程中推荐保留符合 OpenAI 规范的 `"Bearer "` 前缀，生产环境建议从环境变量或独立的私密配置中读取）。

##### 11.3 拆解 payload 载荷与 messages 上下文中的四类对话角色（system / user / assistant / tool）

拿到身份凭证后，我们重点拆解发送给大模型的请求体载荷 `payload` 中的三大核心键：

- **`"stream"`**：布尔值，控制大模型是否以流式分块方式输出。为了先直观查看模型返回的完整 JSON 数据字典结构，我们在首次联调时先保持 `"stream": False`（非流式/阻塞式）。
- **`"model"`**：指定本次调用的目标模型唯一标识，此处为 `"deepseek/deepseek-v4-flash-20260731"`。
- **`"messages"`**：**模型对话上下文列表**。列表中的每一个元素都是一个包含 `"role"`（对话角色）与 `"content"`（具体文本内容）的字典。

在主流大模型（OpenAI 兼容规范）的对话交互体系中，`"role"` 常用角色共有以下四类：

| `role` 角色值 | 角色名称 | 核心职责与使用场景 |
| :--- | :--- | :--- |
| **`"system"`** | 系统角色（系统提示词） | **给大模型做角色定位与行为边界约束**。通用大模型原本横跨全领域知识，通过 `system` 提示词赋予模型明确身份（例如设定为“医疗专家”、“软件开发工程师”、“心理咨询师”或特定企业的专属客服），能够有效**收窄（收敛）模型的知识域**，使其聚焦在该专业身份的知识范围内检索与组织语言，回答更加精准贴合业务，并覆盖默认的通用模型自我介绍。 |
| **`"user"`** | 用户角色 | **承载终端用户发出的具体提问或指令**。即用户在网页输入框中输入并传到后端的变量 `q`（不能写死为示例中的 `"Hello!"`）。 |
| **`"assistant"`** | 助手角色 | **大模型自身回复内容的身份标识**。每当模型针对用户提问生成回答时，其返回消息体中的 `role` 即为 `"assistant"`；在多轮对话中也会把历史 `"assistant"` 回复拼回 `messages` 以维持上下文记忆。 |
| **`"tool"`** | 工具角色（Tool Message） | **外部工具/函数调用结果的回传身份**。当后续为模型扩展查询数据库、查天气等外部工具能力时，工具执行返回的数据会以 `"tool"` 角色装载进 `content` 交还给模型继续总结。 |

理解四类角色后，我们将官方示例中的英文通用系统提示词 `"You are a helpful assistant."` 定制为当前项目的企业专属身份——**`"你是合肥一元数智科技有限公司的智能助手,你的名字叫大聪明"`**，并将 `"user"` 角色的 `"content"` 动态绑定为前端传入的问题变量 `q`，同时在请求前后加上控制台打印标记以便观察：

```python
from django.shortcuts import render
from django.views import View
from utils.customer_utils import CustomerUtils
import requests


# Create your views here.
class AiView(View):
    def post(self, request):
        q = CustomerUtils.get_params(request).get("prompt")
        print("前端请求已接收,用户的问题是:", q)
        # 将用户问题 提交给大模型
        # 服务器地址
        url = "https://api.qnaigc.com/v1/chat/completions"
        headers = {
            # 用户身份凭证
            "Authorization": "Bearer sk-xxxxxxxxxxxxxxxxxxxxxxxx",
            "Content-Type": "application/json"
        }
        # 载荷
        payload = {
            # 是否开启流式输出
            "stream": False,
            # 模型名字
            "model": "deepseek/deepseek-v4-flash-20260731",
            # 上下文  role 角色: system / user / assistant / tool    content: 具体内容
            "messages": [
                # 角色定位   系统提示词  收窄知识域
                {
                    "role": "system",
                    "content": "你是合肥一元数智科技有限公司的智能助手,你的名字叫大聪明"
                },
                # 用户问题
                {
                    "role": "user",
                    "content": q
                }
            ]
        }

        response = requests.post(url, json=payload, headers=headers)

        print(">>>>", response.json())
```

##### 11.4 阻塞式请求联调、逐层解构 choices[0]['message']['content'] 与角色提示词对比实测

确认 Django 服务正在运行，切到浏览器前端 `http://localhost:9528/#/ai/deepseek` 页面刷新，在底部输入框输入 **`你好`** 并点击发送。

> [!NOTE]
> 此时前端聊天窗口不会渲染出模型的回答，且后端控制台末尾会伴随一条 `ValueError: The view ai.views.view didn't return an HttpResponse object. It returned None instead.` 报错——这是因为前端预期接收 SSE 流式响应，而我们当前在 `AiView.post` 中仅用阻塞式打印了模型结果、尚未编写 `return` 响应语句。本阶段我们只需观察 PyCharm 后端控制台打印的大模型原始返回数据。

查看 PyCharm 终端输出，已经成功接收前端提问并拿到七牛云 DeepSeek 模型的完整 JSON 字典响应：

```
前端请求已接收,用户的问题是: 你好
>>>> {'id': 'chatcmpl-a23b92f0a17f4c728e7ac527ea939c45', 'object': 'chat.completion', 'created': 1797840284, 'model': 'deepseek/deepseek-v4-flash-20260731', 'choices': [{'index': 0, 'message': {'role': 'assistant', 'content': '你好呀！我是大聪明，合肥一元数智科技有限公司的智能助手。很高兴见到你！有什么我可以帮你的吗？无论是问题解答、创意讨论还是其他需求，尽管跟我说哦！😊', 'reasoning_content': '嗯，用户发来一个简单的问候“你好”。这是一个非常基础的社交开场。需要保持友好亲切的回应，同时明确自己的身份和功能定位。\n\n想到应该先回以同等热情的问候，然后简洁说明自己是智能助手“大聪明”，并主动询问用户需求。这样既能建立轻松的氛围，又能引导对话走向具体问题。\n\n可以用感叹号和表情符号传递积极情绪，但要注意保持专业感。不需要展开过多细节，重点是把话题主动权交还给用户。'}, 'finish_reason': 'stop'}], 'usage': {'prompt_tokens': 46, 'completion_tokens': 141, 'total_tokens': 187, 'prompt_tokens_details': {}, 'completion_tokens_details': {'reasoning_tokens': 98}}}
```

观察上述返回字典的层级结构：
- 顶层包含会话 `id`、对象类型 `'chat.completion'`、模型名 `'deepseek/deepseek-v4-flash-20260731'`、候选回复列表 `'choices'` 以及 Token 用量统计 `'usage'`（其中还细分了深度思考消耗的 `'reasoning_tokens': 98`）。
- 核心回复位于 `'choices'` 列表中：`'choices'` 是一个列表，取第 `0` 个元素 `['choices'][0]` 得到字典；再取其中的 `'message'` 字典（可以看到其 `'role'` 正是前文介绍的 `'assistant'`，同时包含正式回复 `'content'` 与思考过程 `'reasoning_content'`）；最后取 `['content']` 即可精准提取模型的正文回答。

我们将 `ai/views.py` 最后一行的打印语句精确解构到 `content` 字段：

```python
        print(">>>>", response.json()["choices"][0]["message"]["content"])
```

为了直观验证 `system` 角色提示词的作用，我们在代码中做一组对比实验——先将“大聪明”的定制提示词注释掉，改回通用描述 `"你是一个有用的助手"`（即 `"You are a helpful assistant."` 的中文等价表述）：

```python
            "messages": [
                # 角色定位   系统提示词  收窄知识域
                {
                    "role": "system",
                    # "content": "你是合肥一元数智科技有限公司的智能助手,你的名字叫大聪明",
                    "content": "你是一个有用的助手"
                },
                # 用户问题
                {
                    "role": "user",
                    "content": q
                }
            ]
```

依次在前端发送三次提问并对比终端打印结果：
1. **通用提示词下发送 `你好` 与 `你是谁`**：

```
前端请求已接收,用户的问题是: 你好
>>>> 你好！有什么可以帮你的吗？😊

前端请求已接收,用户的问题是: 你是谁
>>>> 我是你的 AI 助手，可以帮你回答问题、写作、翻译、分析信息、提供建议等。有什么需要我帮忙的吗？
```

可以看到，模型完全不会提及“大聪明”或“合肥一元数智科技有限公司”，仅以宽泛的通用 AI 助手自居（若完全不设定角色直接裸调基座模型，模型通常会回答自己是某某团队研发的 DeepSeek 大模型）。

2. **恢复定制 `system` 提示词（`"你是合肥一元数智科技有限公司的智能助手,你的名字叫大聪明"`）后发送 `介绍一下你自己`**：

```
前端请求已接收,用户的问题是: 介绍一下你自己
>>>> 你好，我是**大聪明**，合肥一元数智科技有限公司的智能助手。

我可以陪你聊天、解答问题，也能帮你处理不少日常任务，比如：
- 信息查询与知识科普
- 文案写作、润色与翻译
- 办公文档、表格和数据处理建议
- 编程与代码问题辅助
- 学习辅导、思路整理和方案建议

你可以直接把需求告诉我，我会尽量用清晰、实用的方式帮你完成。
```

对比可见，`system` 系统提示词成功重塑了大模型的自我认知与回复立场。不过，在刚才的测试中也能明显感受到：每点击一次发送，后端都要停顿数秒等待整段思考和全文彻底生成完，才一次性打印出结果——这就是典型的**阻塞式调用**。接下来我们将其改造为真正的流式输出。

---

#### 十二、开启双端 stream 流式请求、iter_lines 排错与 SSE 思考回答帧剖析（33:21 - 46:08）

##### 12.1 双端同步开启流式开关：payload['stream'] = True 与 requests.post(..., stream=True)

要让 Django 后端以流式方式从七牛云大模型网关逐块接收生成结果，**必须在两个层面同步开启 `stream` 开关**，缺一不可：

1. **大模型协议层（`payload` 载荷）**：将 `payload` 中的 `"stream": False` 改为 **`"stream": True`**，告知远端 DeepSeek 模型推理引擎采用 SSE 流式协议边生成边推送，而非等待全文生成后打包成单个 JSON。
2. **HTTP 客户端层（Python `requests.post`）**：在 `requests.post(...)` 调用中显式增加参数 **`stream=True`**。若不开启该参数，`requests` 模块默认仍会阻塞等待服务端把整个 HTTP 响应流全部传输关闭后才返回 `response` 对象；开启 `stream=True` 后，一旦远端大模型产生首帧响应头，客户端立即拿到一个**可遍历（Iterable）的流式 `response` 连接对象**，并可持续读取后续到达的数据块直至输出结束，原有的 `response.json()["choices"]...` 一次性解析写法随之注释停用。

##### 12.2 流式遍历排错实录：从误写 iter_row / iter_rows 报错定位到 iter_lines()

将 `response` 切换为流式对象后，我们需要使用 `for` 循环逐行遍历大模型推回的数据块。在实际编写时，如果凭记忆联想到按“行”遍历而误写为 `response.iter_row()` 或 `response.iter_rows()`（`34:55 - 40:35`）：

```python
        # 开启请求流式输出
        response = requests.post(url, json=payload, headers=headers, stream=True)
        # print(">>>>", response.json()["choices"][0]["message"]["content"])
        for chunk in response.iter_rows():
            print(chunk)
```

重启后端并在前端发送 `你好` 触发接口时，PyCharm 终端会立即抛出 `AttributeError` 异常：

```
  File "E:\PycharmProjects\python2617\django_vue_back2617\ai\views.py", line 44, in post
    for chunk in response.iter_rows():
AttributeError: 'Response' object has no attribute 'iter_rows'
[21/Dec/2026 16:15:21] "POST /ai/ HTTP/1.1" 500 77916
```

- **排错与方法辨析**：`iter_rows()` 是 `openpyxl` 等表格处理库中按行遍历工作表的方法，Python `requests.Response` 对象并没有该属性。借助 PyCharm 对 `response.iter` 的代码补全提示可以看到，`requests.Response` 提供的标准流式迭代器有两个：
  - `response.iter_content(chunk_size=...)`：按固定字节块大小读取原始二进制流（可能把一行 JSON 从中间截断）。
  - **`response.iter_lines()`**：**按换行符逐行迭代读取流式响应**，天然契合每帧占一行的 SSE（`data: {...}\n\n`）文本流协议。

将第 44 行修正为 `for chunk in response.iter_lines():` 后保存，再次从前端发送 **`介绍一下你自己`**，终端立刻像流水一样逐行滚动打印出二进制字节串（`bytes`）：

```
前端请求已接收,用户的问题是: 介绍一下你自己
b'data: {"id":"chatcmpl-e046c7efc293469db4826a670a739d4f","object":"chat.completion.chunk","created":1797840964,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}'
b''
b'data: {"id":"chatcmpl-e046c7efc293469db4826a670a739d4f","object":"chat.completion.chunk","created":1797840964,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"","reasoning_content":"\\xe6\\x88\\x91\\xe4\\xbb\\xac\\xe9\\x9c\\x80\\xe8\\xa6\\x81"},"finish_reason":null}]}'
b''
b'data: {"id":"chatcmpl-e046c7efc293469db4826a670a739d4f","object":"chat.completion.chunk","created":1797840964,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"","reasoning_content":"\\xe5\\x9b\\x9e\\xe7\\xad\\x94\\xe4\\xb8\\xad\\xe6\\x96\\x87\\xe3\\x80\\x82\\xe7\\x94\\xa8\\xe6\\x88\\xb7\\xe9\\x97\\xae"},"finish_reason":null}]}'
b''
```

可以看到：
1. 每收到一点增量生成结果，`iter_lines()` 就会立刻产出一帧并打印，无需等到整段回答结束。
2. 由于 `chunk` 默认是 `b'...'` 形式的原始二进制 `bytes` 对象，其中的中文字符均显示为 `\xe6\x88\x91...` 形式的 UTF-8 十六进制字节转义序列，直观可读性较差；同时由于 SSE 标准帧与帧之间以双换行 `\n\n` 分隔，`iter_lines()` 每读完一行 `data: ...` 后还会交替读出一行空字节串 `b''`。

##### 12.3 UTF-8 解码与 SSE 数据帧三阶段剖析（reasoning_content 思考链 → content 正式回答 → [DONE]）

为了看清每一帧携带的真实中文文本，我们对遍历出的 `chunk` 调用 **`.decode("utf-8")`** 进行 UTF-8 解码：

```python
        # 开启请求流式输出
        response = requests.post(url, json=payload, headers=headers, stream=True)
        # print(">>>>", response.json()["choices"][0]["message"]["content"])
        for chunk in response.iter_lines():
            print(chunk.decode("utf-8"))
```

再次在前端发送 **`介绍一下你自己`**，观察终端滚动输出的完整 UTF-8 明文帧序列，可以清晰地将 `deepseek/deepseek-v4-flash-20260731` 的单次流式响应划分为**四个标志性阶段**（注意流式模式下 `object` 变为 `"chat.completion.chunk"`，且 `choices[0]` 内承载增量的字段由阻塞式的 `"message"` 变为了 **`"delta"`**）：

```
前端请求已接收,用户的问题是: 介绍一下你自己
data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"","reasoning_content":"我们需要"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"","reasoning_content":"回答中文介绍"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"","reasoning_content":"自己"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"","reasoning_content":"。用户问"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"","reasoning_content":"“介绍一下你自己”。"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"","reasoning_content":"需要结合"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"","reasoning_content":"身份：合肥"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"","reasoning_content":"一元数智科技有限公司"},"finish_reason":null}]}

...（中间省略若干思考过程分块：如“智能助手，名字大聪明”、“要简洁礼貌”、“不要泄露未给出的信息”等）...

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"你好"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"，"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"我是大聪明，"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"合肥"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"一元数智科技有限公司的智能"},"finish_reason":null}]}

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"role":"assistant","content":"助手。\n\n"},"finish_reason":null}]}

...（中间省略正文后续分块）...

data: {"id":"chatcmpl-b5a3f33b60074b328529217dd4663309","object":"chat.completion.chunk","created":1797841055,"model":"deepseek/deepseek-v4-flash-20260731","choices":[{"index":0,"delta":{"content":""},"finish_reason":"stop"}],"usage":{"prompt_tokens":47,"completion_tokens":184,"total_tokens":231,"prompt_tokens_details":{},"completion_tokens_details":{"reasoning_tokens":111}}}

data: [DONE]
```

将上述 SSE 帧序列与前端 `src/views/ai/index.vue` 的解析逻辑逐一印证：

| 帧阶段 | `delta` / 行内容特征 | 含义与前后端衔接机制 |
| :--- | :--- | :--- |
| **1. 角色握手首帧** | `{"role": "assistant", "content": ""}` | 宣告助手开始回复，此时尚未产出正文，`content` 为空字符串。 |
| **2. 深度思考阶段** | `"content": ""`，且携带 **`"reasoning_content"`** 增量词元 | 模型内部思维链（CoT）推理过程（如审题、核对 `system` 角色身份与回复语气）。前端 `obj.choices[0]?.delta?.content \|\| ''` 在此阶段取到 `""`，不会把内部思考草稿混入最终正文气泡。 |
| **3. 正式回答阶段** | **`"content"`** 开始携带非空词元（`"你好"` → `"，"` → `"我是大聪明，"`...） | 思考完毕后进入正式作答，每次推送一个词或标点，前端累加 `full += delta` 并通过 `this.$set` 实时触发打字机渲染。 |
| **4. 统计收尾与结束哨兵** | `"finish_reason": "stop"` 统计帧 + 末尾 **`data: [DONE]`** | 倒数第二帧给出 `"finish_reason": "stop"` 及本次 `usage` Token 账单；最后一帧固定输出纯文本 `data: [DONE]`，正好匹配前端 `l.slice(6) === '[DONE]'` 的结束判断！ |

##### 12.4 为何常规 HttpResponse 无法承载流式推送及引入 StreamingHttpResponse 铺垫

至此，我们已经实现了“**大模型网关 ──(流式)──► Django 后端**”这一半链路；但整个链路还有最后一步尚未闭合——“**Django 后端 ──(流式)──► Vue 前端**”。

观察当前 `AiView.post` 的末尾：
1. 由于方法执行完毕后没有 `return` 任何响应对象，Python 默认返回 `None`，导致 Django 每次打印完 `[DONE]` 后都会报错：`ValueError: The view ai.views.view didn't return an HttpResponse object. It returned None instead.`。
2. 为什么不能像以前编写常规接口那样使用 `HttpResponse` 或 `JsonResponse` 返回？因为标准 `HttpResponse` / `JsonResponse` 属于**一次性完整响应对象**，只适合一次性返回完整的 HTML 网页或组装完毕的 JSON 数据包，无法保持 HTTP 连接打开并分批次源源不断地向浏览器推送数据块。

为了支持服务端向客户端持续流式回推数据，Django 在 `django.http` 模块中专门提供了 **`StreamingHttpResponse`** 类。在本节收尾时，我们先在 `ai/views.py` 顶部导入 `StreamingHttpResponse`，并在 `AiView.post` 末尾写好返回骨架：

```python
from django.shortcuts import render
from django.views import View
from utils.customer_utils import CustomerUtils
import requests
from django.http import StreamingHttpResponse


# Create your views here.
class AiView(View):
    def post(self, request):
        q = CustomerUtils.get_params(request).get("prompt")
        print("前端请求已接收,用户的问题是:", q)
        # 将用户问题 提交给大模型
        # 服务器地址
        url = "https://api.qnaigc.com/v1/chat/completions"
        headers = {
            # 用户身份凭证
            "Authorization": "Bearer sk-xxxxxxxxxxxxxxxxxxxxxxxx",
            "Content-Type": "application/json"
        }
        # 载荷
        payload = {
            # 是否开启流式输出
            "stream": True,
            # 模型名字
            "model": "deepseek/deepseek-v4-flash-20260731",
            # 上下文  role 角色: system / user / assistant / tool    content: 具体内容
            "messages": [
                # 角色定位   系统提示词  收窄知识域
                {
                    "role": "system",
                    "content": "你是合肥一元数智科技有限公司的智能助手,你的名字叫大聪明"
                },
                # 用户问题
                {
                    "role": "user",
                    "content": q
                }
            ]
        }

        # 开启请求流式输出
        response = requests.post(url, json=payload, headers=headers, stream=True)
        # print(">>>>", response.json()["choices"][0]["message"]["content"])
        for chunk in response.iter_lines():
            print(chunk.decode("utf-8"))

        return StreamingHttpResponse()
```

至于 `StreamingHttpResponse(...)` 构造函数需要接收什么类型的可迭代生成器参数、如何将 `response.iter_lines()` 解码后的每一行按标准 SSE 格式 `yield` 实时转发给前端页面呈现打字机效果，我们将在下一节紧接着完成闭环联调。
