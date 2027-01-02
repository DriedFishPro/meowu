# Meowu

本地运行的音视频转写与 AI 处理工具：所有转录内容沉淀为本地知识库，支持视频内容知识问答。转写与文件处理均在本机完成，数据不出本机。

<figure style="margin:0; text-align:center;">
   <img src="images/home.png" alt="Meowu 主界面">
   <figcaption>Meowu 主界面</figcaption>
 </figure>

## 功能概览

### 核心功能

- **在线转录**：粘贴视频链接，自动解析分 P 合集，可勾选分集批量转录，无需逐集重复操作，最终汇成一份完整笔记
- **实时转录**：支持麦克风与声卡内录（WASAPI loopback），可选流式识别模型实现边说边出字
- **文件转录**：直接处理本地音视频文件
- **AI笔记**：结合语音与画面内容生成结构化学习笔记，可高保真还原编程教学视频中的示例代码；画面信息密度低的内容可关闭视觉识别以加快速度
- **AI知识问答**：所有转录项目的语音内容与笔记内容共同构成知识库，可跨项目提问；回答附带引用出处，点击可跳转到目标位置

### 辅助功能

- **内容简介**：转录完成后自动生成内容简介
- **AI 翻译**：基于大模型对转录文本进行翻译，可通过任务分配选用不同模型
- **AI 润色（纠错）**：结合上下文校正 ASR 识别文本，提高转写准确度
- **文本查找 / 替换**：可在项目内批量的对 ASR 识别结果做人工修正
- **全局搜索**：根据关键词检索所有项目中的内容，包括项目简介、语音文本、笔记文本（语义提问请使用 AI知识问答）
- **ASR 模型下载**：预设 ASR 模型一键下载，提供「快速 / 平衡 / 高质量」三档预设套装，流式识别模型可选
- **LLM 服务接入**：走的是 OpenAI 兼容端点，本地模型和云端模型只要支持 OpenAI 兼容端点均可接入，可测试连通性
- **任务模型分配**：6 个任务槽位（文本润色、文本翻译、视觉识别、AI笔记、知识问答、内容简介）可分别绑定不同模型，支持跨服务商混用
- **笔记风格**：内置笔记风格只读，支持新增、编辑自定义风格并设为默认
- **导出**：侧栏提供导出按钮，可将转录文本与笔记导出为md文档

## 下载与安装

1. 在本仓库 [Releases](../../releases) 下载最新版本的 `Meowu-x.x.x-Setup.exe`安装包后，双击安装（当前仅支持 Windows x64）
2. 首次安装若弹出 Windows SmartScreen 提示「Windows 已保护你的电脑」，点击 **更多信息 → 仍要运行**。这是软件尚未做代码签名的信誉提示，**不是报毒**；随着下载量积累，提示会逐渐减少

<div style="display:flex; gap:8px;">
	<figure style="margin:0; text-align:center;">
		<img src="images/smart_screen_1.png" alt="第一步：点击更多信息"> 
		<figcaption>第一步：点击更多信息</figcaption>
	</figure>
	<figure style="margin:0; text-align:center;">
		<img src="images/smart_screen_2.png" alt="第二步：点击仍要运行">
		<figcaption>第二步：点击仍要运行</figcaption>
	</figure>
</div>

## 使用前提

- **软件本身完全免费**，无订阅、无付费墙
- **AI 相关功能需要调用大模型**：可接本地部署模型，也可自备云端 API Key，云端模型的费用那是模型服务商的事，与本产品无关；使用本地模型或带免费额度的 Key 才能实现真正零成本

## 使用手册

### 1. 首次配置

顶栏的状态胶囊中可以看到所有就绪项，需要先去设置页下载ASR模型和添加LLM模型

<figure style="margin:0; text-align:center;">
   <img src="images/home_status_pill_1.png" alt="顶栏状态胶囊">
   <figcaption>顶栏状态胶囊</figcaption>
 </figure>

#### 1.1 下载 ASR 模型

进入 **设置 → ASR 模型**，语音识别通常需要多个模型配合工作（端点检测、语音识别、标点恢复），其中非流式识别模型必选、流式识别模型可选。预设了 3 档规格套装，可选一种一次装齐，也可展开下方列表自行组装：

- **流式识别模型**不是必选的，如果选上了流式识别模型，在实时转录场景中可以实现边说边出字，使用体验更好，不选则是检测到一句话结束后再输出；
- **端点检测**模型与**标点恢复**模型各只有1个，是3个预设套装共用的；
- **qwen3-asr** 属于自回归模型，速度上天然就会比非自回归的模型来的慢，不过它准确率很高；
- **whisper 系列**同样是自回归模型，但实测中文场景下会出现频繁丢词以及识别成繁体字的问题（可能是推理后端的问题），暂不推荐使用；

<figure style="margin:0; text-align:center;">
   <img src="images/settings_asr_1.png" alt="ASR 模型下载">
   <figcaption>ASR 模型下载</figcaption>
 </figure>

#### 1.2 添加LLM模型服务

进入 **设置 → 模型服务**，所有大模型均通过 OpenAI 兼容端点接入，本地模型与云端模型只要提供兼容端点均可使用。依次添加提供商、添加模型并测试连通性，最后到任务分配中绑定模型：

<figure style="margin:0; text-align:center;">
   <img src="images/settings_llm_1.png" alt="模型服务">
   <figcaption>模型服务</figcaption>
 </figure>
 
**step1 添加提供商**：填入 openai 的兼容端点 URL 与 API Key；本地部署模型无需填写 Key；

<figure style="margin:0; text-align:center;">
   <img src="images/settings_llm_2.png" alt="step1：添加模型提供商">
   <figcaption>step1：添加模型提供商</figcaption>
 </figure>
 
**step2 添加模型**：填入模型 ID，系统会自动带出支持的输入类型与上下文窗口，未识别到时默认按纯文本（text）处理；

<figure style="margin:0; text-align:center;">
   <img src="images/settings_llm_3.png" alt="step2：添加模型">
   <figcaption>step2：添加模型</figcaption>
</figure>

**step2.5 测试连通性**：保存后先测试一下，确认端点与模型可用，避免转录中途失败；

<figure style="margin:0; text-align:center;">
   <img src="images/settings_llm_4.png" alt="step2.5：测试连通性">
   <figcaption>step2.5：测试连通性</figcaption>
</figure>

**step3 任务分配**：为 6 个任务槽位绑定模型，其中 **「视觉识别」必须绑定支持 image 输入的模型**，否则画面理解不可用；也可按任务复杂度混用不同模型，例如用本地小模型做纠错与翻译以节省 token。

<figure style="margin:0; text-align:center;">
   <img src="images/settings_llm_5.png" alt="step3：给模型分配任务">
   <figcaption>step3：给模型分配任务</figcaption>
</figure>

>关于token 用量统计：token用量的数据已记录，但是前端的页面还未实现（后续会更新）；**添加模型**表单中的 token 价格，各厂商计费规则不同（阶梯价、峰谷价等），很难做到精确的费用统计；统计功能将以 token 用量为主（不涉及计费规则，可准确统计），费用只能作为大概；

### 2. 在线转录

#### 2.1 解析

粘贴视频链接，等待解析完成；若为分 P 合集，会列出全部分集，默认全选，可只勾选需要的分集；点击「开始转录」就进入到「转录中」页面，转录完成后进入「详情页」

- **添加 cookie**：如果遇到解析失败或者没有1080p画质，可以尝试添加 cookie（在首页的「开始转录」按钮下方），以 b 站为例，可以通过 Cookie Editor 这个浏览器插件来导出 cookie，具体的操作我这里就不展开讲了，可以去问大豆包、大肥鱼；

<figure style="margin:0; text-align:center;">
	<img src="images/home_online.png" alt="多 P 解析">
	<figcaption>多 P 解析</figcaption>
</figure>

#### 2.2 转录中

一个在线转录项目需要经历「解析」→「下载」→「识别」三个流程，实际耗时取决于视频长度与 ASR 的识别速度；

- **后台运行**：点击左上角的 “Meowu” 可以退出该页面，任务会在后台继续跑，你可以先去看其它已完成的项目，但是不建议同时跑多个任务，以免cpu和内存占用过高；
- **断点续跑**：如果任务没跑完中断了，比如网络断开、强制关闭了应用，那么下次可以从首页的项目列表中重新进入该页面，此时任务将会继续跑（已完成的分p不会重复跑），如果不进入该页面，任务是不会自动恢复的；
- **单p任务**：如果是单p的项目，左侧将不会显示分p列表；

<figure style="margin:0; text-align:center;">
	<img src="images/online_process.png" alt="多 P 转录中">
	<figcaption>多 P 转录中</figcaption>
</figure>

#### 2.3 转录完成

任务跑完之后会进入详情页，你可以在这里去观看原视频、修正语音文本、翻译语音文本、生成 AI 笔记等；**简介和章节速览**是转录完成后自动生成的，点击章节速览可跳转到对应位置，如果内容不准确，可以点击「重新生成」；

<figure style="margin:0; text-align:center;">
	<img src="images/detail_1.png" alt="多p项目详情页">
	<figcaption>多p项目详情页</figcaption>
</figure>

**查找替换**：对识别不准的专有名词，可用查找 / 替换来修正，也可以点击文本区域来手动编辑，或通过 AI 润色（包含了纠错功能）来处理；

<div style="display:flex; gap:8px;">
	<figure style="margin:0; text-align:center;">
		<img src="images/detail_replace_1.png" alt="本集内查找替换"> 
		<figcaption>本集内查找替换</figcaption>
	</figure>
	<figure style="margin:0; text-align:center;">
		<img src="images/detail_replace_2.png" alt="本项目内（合集）查找替换">
		<figcaption>本项目内（合集）查找替换</figcaption>
	</figure>
</div>

**AI 笔记**：笔记是需要点击才会生成，预设了几种不同的笔记风格；「视觉理解」对于画面信息密度高的视频才有价值，开启后会增加token消耗；笔记列表中的内容同样可以搜索；

<div style="display:flex; gap:8px;">
	<figure style="margin:0; text-align:center;">
		<img src="images/detail_note_1.png" alt="生成笔记">
		<figcaption>生成笔记</figcaption>
	</figure>
	<figure style="margin:0; text-align:center;">
		<img src="images/detail_note_2.png" alt="笔记内容搜索">
		<figcaption>笔记内容搜索</figcaption>
	</figure>
</div>

**知识问答**：项目的语音、笔记内容都将作为问答的参考资料，回答会基于原文并附带引用出处，点击可跳转到目标位置；如果是在项目内进入问答，则默认的问答范围就是本项目，如果是在其它地方进入问答，则默认范围是全部知识库，你也可以指定问答范围（可以是某个分类下的所有项目、某个具体项目、某个项目下的部分集）

<div style="display:flex; gap:8px;">
	<figure style="margin:0; text-align:center;">
		<img src="images/chat.png" alt="知识问答（本项目范围）">
		<figcaption>知识问答（本项目范围）</figcaption>
	</figure>
	<figure style="margin:0; text-align:center;">
		<img src="images/chat_range_choose.png" alt="选择问答范围">
		<figcaption>选择问答范围</figcaption>
	</figure>
</div>

### 3. 实时转录与文件转录

**实时转录**：选择麦克风或声卡内录，适合会议、直播或系统播放音频；勾选流式识别模型可边说边出字

<div style="display:flex; gap:8px;">
	<figure style="margin:0; text-align:center;">
		<img src="images/home_realitme.png" alt="实时转录-麦克风录制">
		<figcaption>实时转录-麦克风录制</figcaption>
	</figure>
	<figure style="margin:0; text-align:center;">
		<img src="images/realtime_process.png" alt="实时转录中">
		<figcaption>实时转录中</figcaption>
	</figure>
</div>

**文件转录**：直接选择本地音视频文件处理（可多选），暂只支持wav（音频）、mp4（视频）这两种格式；

<div style="display:flex; gap:8px;">
	<figure style="margin:0; text-align:center;">
		<img src="images/home_file.png" alt="文件转录">
		<figcaption>文件转录</figcaption>
	</figure>
	<figure style="margin:0; text-align:center;">
		<img src="images/file_process.png" alt="文件转录中">
		<figcaption>文件转录中</figcaption>
	</figure>
</div>

### 4. 其它辅助功能

- **AI 润色（纠错）**：结合上下文校正 ASR 识别文本，提高转写准确度
- **AI 翻译**：基于大模型对转录文本进行翻译，可通过任务分配选用不同模型
- **全局搜索**：侧栏输入关键词，跨笔记、简介与转录文本检索，结果按分集分组并按相关度排序（语义提问请使用 AI知识问答）
- **笔记风格**：内置笔记风格只读，支持新增、编辑自定义风格并设为默认
- **模型连通性测试**：添加模型后先测试再分配任务，避免转录中途失败

## 注意事项

- **数据目录**：语音模型与转录数据存放在**安装目录下的 `data`**（因为模型文件和视频文件都比较大，如果放在`C:\Users\user\AppData`下，c盘的占用空间将非常”可观“）；升级时请**直接覆盖安装到原目录**，若更换安装目录，需手动把旧 `data` 迁移过去；卸载时会提示该目录是否需要保留
- **更新方式**：暂不提供应用内自动更新，新版本发布在本仓库 Releases，届时手动下载重装即可；（得有用户才有更新的动力🙄）
- **系统要求**：暂只支持 Windows，后期如果有用户量了会考虑去适配 Mac
- AI 功能依赖本地模型或自备云端 API Key

## 计划中但未实现

- **语音合成（TTS）**：功能仍在打磨中，暂未开放
- **GPU 加速（ASR）**：涉及 CUDA 相关适配，复杂度高、设备差异性大，暂缓推进
- **发言人识别（ASR）**：实测识别速度较慢、准确率不够理想，待模型与方案成熟后再考虑

## 反馈

使用中遇到任何问题，欢迎在 [GitHub Issues](../../issues) 或 B 站（私信、评论）反馈；如果你有什么 idea 也可以来与我交流，我将感激不尽；
