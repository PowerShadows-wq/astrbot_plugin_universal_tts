# Universal TTS 插件 - 项目分析报告

## 1. 项目概览

**项目名称**: `astrbot_plugin_universal_tts` (通用 TTS 插件)

**核心定位**: AstrBot 机器人平台的通用语音合成插件，通过钩子（Hook）机制拦截 LLM 回复并接管 TTS 流程。

**架构风格**: Hook-based 代理架构 + 多引擎抽象层 + WebUI 可视化控制台

**主要依赖**:
- `astrbot.api`: AstrBot 核心 API
- `httpx`: HTTP 客户端
- `pyyaml`: YAML 配置解析
- Vue.js (前端): 纯 JS DOM 操作 + i18n

---

## 2. 核心架构设计

### 2.1 Hook 优先级调度机制

插件使用 AstrBot 的 `on_decorating_result` 钩子，通过 **priority** 控制执行顺序：

```python
# priority=1 (最高): 音乐/图片引擎优先判断
@filter.on_decorating_result(priority=1)
async def music_hook(...): ...

@filter.on_decorating_result(priority=1)
async def image_hook(...): ...

# priority=0 (默认): TTS 引擎处理剩余文本
@filter.on_decorating_result(priority=0)
async def tts_hook(...): ...
```

**执行流程**:
1. `music_hook` / `image_hook` 先判断用户消息是否命中音乐/图片需求
2. 若命中 → 使用对应特殊引擎，绕过 TTS 常规限制
3. 若未命中 → `tts_hook` 接管普通文本 TTS

**关键特性**:
- 两个钩子独立判定，不依赖相对优先级
- 一次回复只走一种模式：music / image / tts
- 音乐/图片引擎绕过触发概率、字数上限、智能跳过、用户意图跳过
- 仅受插件总开关 (`enable`) 和 `/tts_off` 控制

### 2.2 多引擎抽象层

**基类**: `engines/base.py` 中的 `TTSEngine` 抽象基类

```python
class TTSEngine(ABC):
    @abstractmethod
    async def synthesize(self, text: str) -> tuple[bytes, str]:
        """合成语音，返回 (audio_bytes, format)"""
```

**支持引擎列表** (共 13 种模板):

| 分类 | 引擎模板 | 典型用途 |
|------|----------|----------|
| **MiMo** | `mimo_v2_5` | 精品音色 + 自然语言控制 + 唱歌模式 |
| | `mimo_v2_5_voicedesign` | 文本描述设计音色 |
| | `mimo_v2_5_voiceclone` | 音频样本克隆 |
| **OpenAI** | `openai_compat` | 标准 `/v1/audio/speech` |
| | `openai_clone` | 两步式：上传样本 → 保存音色 → 合成 |
| **云厂商** | `volcengine` | 火山引擎 SAMI API |
| | `aliyun` | 阿里云 CosyVoice (DashScope) |
| | `azure` | Azure Cognitive Services |
| | `elevenlabs` | ElevenLabs 多语言 TTS |
| **本地** | `unsloth_image` | FLUX 文生图 |
| | `unsloth_music` | Stable-Audio 音乐生成 |
| **通用** | `custom_http` | HTTP 模板化接入 |

### 2.3 会话级引擎绑定

支持为不同群聊/私聊设置独立引擎：

```python
# 存储结构: session_id -> instance_name
self._session_bindings: dict[str, str] = {}

# 使用指令
/tts_bind <序号或实例名>   # 绑定专属引擎
/tts_unbind                # 解除绑定，回退全局
/tts_switch <序号>         # 管理员：切换全局默认
```

**优先级**: 会话绑定 > 全局默认 > 第一个配置引擎

---

## 3. 关键技术实现

### 3.1 OpenAI 兼容音色克隆 (两步式 API)

适用于 Unsloth Studio / audio.cpp 等服务，支持 `inputs` → `voices` → `speech` 流程。

**注册流程** (保存引擎时自动执行):
```python
# 阶段进度: 5% → 35% → 75%
1. POST /audio/inputs?name=<filename>   # 上传样本
2. POST /audio/voices                   # 创建保存音色
3. POST /audio/speech                   # 正式合成
```

**四种克隆模式**:

| 模式 | 界面展示 | 请求体特点 |
|------|----------|------------|
| **Same language** (默认) | 显示「样本转写文本」 | 发送 `reference_text`；不带 `audio_options` |
| **Cross-lingual** | 隐藏转写文本 | 空 `reference_text` + `audio_options: {"template_name": "cross_lingual"}` |
| **Instruct** | 显示转写 +「Instruction 指令」 | `audio_options: {"template_name": "instruct"}` + 可选 `instructions` |
| **None** | 隐藏转写/指令 | 仅发送 `voice`，不送模板/转写/指令参数 |

**音色缓存**:
- 落盘位置：`data/plugin_data/astrbot_plugin_universal_tts/openai_clone_voices.json`
- 重启后优先复用已有音色
- 样本内容或服务地址变化时自动重建

### 3.2 音乐/图片自动路由

**音乐引擎触发**:
- `[[MUSIC]]` 标记检测
- 用户消息命中正则 (`music_route_patterns`)
- 内置 Chat 模型：`HauhauCS/Qwen3.5-9B-Uncensored-HauhauCS-Aggressive:Q6_K`

**图片引擎触发**:
- `[[IMAGE]]` 标记检测
- 用户消息命中正则 (`image_route_patterns`)
- 默认尺寸：`1024x1024` (用户可覆盖)

### 3.3 智能跳过规则

**两层跳过机制**:

| 配置项 | 匹配对象 | 典型场景 |
|--------|----------|----------|
| `tts_skip_patterns` | 机器人回复文本 | 代码块、纯链接、JSON 输出 |
| `tts_skip_user_intent_patterns` | **用户消息** | 介绍/解释/名称/定义/步骤/价格等知识型提问 |

**默认意图规则示例**:
```regex
(?:请问|介绍一下|解释一下|什么是|是什么|是谁|叫什么|名字|名称|全称|简称)
```

### 3.4 核心 TTS 抑制 (`_suppress_core_tts`)

**问题背景**: AstrBot 核心的 `result_decorate` 阶段会重新合成 LLM 回复的语音，即使插件已判定跳过，导致：
- 超长文本被核心合成数分钟语音
- 忽略插件的触发概率/字数上限/会话禁音

**解决方案**:
```python
# 标记为 GENERAL_RESULT → 核心 is_llm_result() 返回 False → 跳过核心 TTS
result.set_result_content_type(ResultContentType.GENERAL_RESULT)
```

**例外**: 内容安全 - 回复检查启用时保留 LLM 标记，避免绕过安全检查。

---

## 4. 数据持久化设计

### 4.1 会话绑定
- 文件：`data/plugin_data/astrbot_plugin_universal_tts/session_bindings.json`
- 格式：`{ "session_id": "instance_name" }`

### 4.2 会话活跃记录
- 文件：`data/plugin_data/astrbot_plugin_universal_tts/session_activity.json`
- 字段: `last_at`, `engine`, `count`
- 上限：200 条，按 `last_at` 倒序保留

### 4.3 运行时开关状态
- 文件：`data/plugin_data/astrbot_plugin_universal_tts/runtime_state.json`
- 字段: `runtime_enabled` (对应 `/tts_off`)

### 4.4 OpenAI Clone 音色缓存
- 文件：`data/plugin_data/astrbot_plugin_universal_tts/openai_clone_voices.json`
- 包含：`inputs`, `voices`, `voice_samples`

---

## 5. WebUI 控制台架构

### 5.1 技术栈
- **框架**: Vue.js (轻量级，纯 DOM 操作)
- **通信**: REST API + AJAX (`fetch`)
- **样式**: CSS (`style.css`)
- **i18n**: JSON 文件驱动 (`zh-CN` / `en-US`)

### 5.2 后端 API (AstrBot Web 层)

**核心接口**:
```python
# views/engines/app.js 暴露的 API
GET  /api/web_list_engine_voices   # 获取引擎列表 + 音色样本
POST /api/web_save_engine          # 保存/编辑引擎配置
POST /api/web_delete_engine        # 删除引擎
POST /api/web_upload_sample        # 上传音色样本
POST /api/web_download_sample      # 下载样本
POST /api/web_rename_sample        # 重命名样本
POST /api/web_list_bindings        # 会话绑定列表
POST /api/web_save_binding         # 修改/解绑会话
POST /api/web_export_secrets       # 导出配置 (可选含密钥)
POST /api/web_import_secrets       # 导入配置
GET  /api/web_activity             # 活跃记录
```

### 5.3 前端页面结构 (`index.html`)

**标签页**:
- **引擎**: 增删改查/排序/试听
- **音色样本**: 上传/下载/重命名
- **会话绑定**: 按群聊/私聊筛选
- **全局设置**: 导入导出 + 运行时配置
- **指令与帮助**: `/tts_help` 内容源

**编辑器对话框**:
- 进度条显示：`checking` → `uploading` → `creating` → `done`
- 试听硬超时：60s (音乐/图片放宽至 300s)

---

## 6. 测试架构

### 6.1 后端单元测试 (`tests/test_webui.py`)

**覆盖范围**:
- MiMo v2→v2.5 迁移逻辑
- OpenAI Clone 三种模式请求体构造
- Unsloth Music/Image 路由和提示词
- WebUI API 调用流程 (`web_list_engine_voices`, `web_save_engine`)

### 6.2 前端一致性检查 (`tests/test_frontend.py`)

**验证点**:
- DOM 元素存在性
- i18n 标签映射
- HTML/CSS 结构一致性

---

## 7. CI/CD 流程 (`.github/workflows/ci.yml`)

```yaml
on:
  push:
    branches: [main]
  pull_request:
jobs:
  tests:
    matrix:
      python-version: ["3.10", "3.12"]
    steps:
      - 安装测试依赖 (pyyaml, httpx)
      - 语法检查 (Python + Node.js)
      - 后端用例 (test_webui.py)
      - 前端一致性检查 (test_frontend.py)
```

---

## 8. 指令系统 (`COMMAND_SPECS`)

**设计原则**: `main.py` 中的 `COMMAND_SPECS` 是 **唯一数据源**，WebUI `/tts_help` 和 metadata.yaml 的 help 字段都从这里生成。

**指令列表** (14 条):
- `/tts_help`: 查看帮助与状态
- `/tts_test [文本]`: 测试当前会话引擎
- `/tts_status`: 全局 + 会话状态
- `/tts_engines`: 列出所有引擎实例
- `/tts_bind <序号>`: 会话级绑定
- `/tts_unbind`: 解除会话绑定
- `/tts_switch <序号>`: 管理员切换全局引擎
- `/tts_bindings`: 管理员查看所有绑定
- `/tts_unbind_all`: 管理员清空全部绑定
- `/tts_off` / `/tts_on`: 管理员暂停/恢复全部 TTS
- `/tts_limit_on/off`: 字数上限开关
- `/tts_limit_set <数字>`: 设置字数上限

---

## 9. 配置文件结构 (`_conf_schema.json`)

**模板列表** (13 种):
```json
{
  "engines": {
    "type": "template_list",
    "templates": {
      "mimo_v2_5": {...},
      "openai_clone": {...},
      "unsloth_music": {...},
      "unsloth_image": {...},
      "custom_http": {...}
      // ... 其他 8 种
    }
  }
}
```

**敏感字段脱敏**: `_SENSITIVE_FIELD_RE` 正则匹配 `api_key`, `access_token`, `secret` 等，WebUI 列表显示时自动隐藏。

---

## 10. 代码组织

### 目录结构
```
astrbot_plugin_universal_tts/
├── main.py                 # 核心插件逻辑 (3374 行)
├── engines/
│   ├── base.py             # TTS 引擎抽象基类
│   ├── __init__.py         # 工厂函数 get_engine()
│   ├── openai/
│   │   ├── compat.py       # 标准 OpenAI 兼容
│   │   └── clone.py        # 两步式音色克隆
│   ├── mimo/
│   │   ├── v2_5.py         # MiMo V2.5-TTS
│   │   ├── v2_5_clone.py   # V2.5-VoiceClone
│   │   └── v2_5_design.py  # V2.5-VoiceDesign
│   ├── music/engine.py     # Unsloth 音乐生成
│   ├── image/engine.py     # Unsloth 图片生成
│   ├── aliyun/engine.py    # CosyVoice
│   ├── azure/engine.py     # Azure TTS
│   ├── elevenlabs/engine.py# ElevenLabs TTS
│   ├── volcengine/engine.py# SAMI API
│   └── custom_http/engine.py# HTTP 模板
├── views/engines/          # WebUI 前端
│   ├── index.html
│   ├── app.js
│   └── style.css
├── tests/
│   ├── test_webui.py       # 后端单元测试
│   └── test_frontend.py    # 前端一致性检查
├── _conf_schema.json       # 配置 Schema
└── .github/workflows/
    └── ci.yml              # CI/CD 流程
```

### 核心文件行数统计
- `main.py`: ~3400 行 (含注释)
- `_conf_schema.json`: ~870 行
- `engines/base.py`: ~70 行
- `tests/test_webui.py`: ~1200+ 行

---

## 11. 演进历史与兼容性

### 11.1 MiMo v2→v2.5 迁移 (2026-06-30)

**背景**: 官方下线 `mimo-v2-tts`，静默映射到 `mimo-v2.5-tts` (音色重映射：`mimo_default` → 「冰糖」)。

**迁移逻辑** (`_migrate_mimo_v2_instances`):
- `__template_key`: `mimo_v2` → `mimo_v2_5`
- `seed_text` → `style_prompt` (同语义字段)
- `default_zh` / `default_en` → `mimo_default`

**自动触发**: 插件启动时检查存量实例，自动完成迁移并持久化配置。

### 11.2 Core TTS 抑制优化 (2026-11-10)

**问题**: 用户实测发现超长文本被核心合成数分钟语音，忽略插件限制。

**修复**: 引入 `_suppress_core_tts`，通过 `ResultContentType.GENERAL_RESULT` 标记跳过核心 TTS。

### 11.3 OpenAI Clone 音色失效自愈

**场景**: 服务端重启或音色被删除时，缓存的 `voice_id` 会失效。

**修复**: 合成阶段检测到 `_VoiceRejected` 异常（错误含 "voice" / "clone" / "speaker" / "音色" 等关键词）→ 自动清空内存/磁盘缓存 → 重新上传样本创建音色 → 再次尝试合成。

### 11.4 音乐/图片引擎提示词工程

**Music 引擎**:
- Chat Prompt: 200+ 字符的专业音乐制作助手系统指令
- 输出结构：`{"style": "...", "lyrics": "..."}`
- Style 维度：流派、情绪、时代美学、核心乐器、人声风格、制作质感、节奏速度、调性音阶、动态走向
- Lyrics 结构：`[intro]` / `[verse]` / `[chorus]` / `[bridge]` / `[hook]` / `[outro]`

**Image 引擎**:
- 尺寸解析：兼容 `1024x1024`、`16:9`、`竖图`、`横屏` 等中英文表达
- 比例映射：`_RATIO_SIZES = {"16:9": "1024x576", "9:16": "576x1024", ...}`
- 默认尺寸：`1024x1024`（FLUX.2-klein-4B-GGUF 模型）

---

## 12. 深入技术细节

---

## 12. 运行时状态管理

### 内存态 (重启清零)
- `_engine_stats`: 合成统计 (成功/失败/耗时)
- `_cached_engines`: 引擎实例缓存 (同名复用)
- `_session_activity`: 活跃记录 (节流持久化)

### 磁盘态 (持久化)
- `session_bindings.json`: 会话绑定
- `session_activity.json`: 活跃记录
- `runtime_state.json`: 运行时开关
- `openai_clone_voices.json`: OpenAI Clone 音色缓存

---

## 13. OpenAI Clone 引擎实现深度解析

**核心设计**: `OpenAICloneEngine` 实现了 **2 步注册 + 持久化缓存** 模式。

### 13.1 音色注册流程 (`_ensure_voice`)

```
首次合成请求
    ↓
检查内存 voice_id (配置指定 → 优先返回)
    ↓
检查磁盘缓存 (_load_cache)
    ↓
读取样本文件 (_read_sample)
    ↓
计算缓存键 (_cache_key_for: SHA256 + api_base)
    ↓
上传样本 POST /audio/inputs → input_id
    ↓
创建音色 POST /audio/voices → voice_id
    ↓
持久化缓存 _save_cache_entry
    ↓
返回 voice_id 用于合成
```

**关键特性**:
- **Content-based caching**: 同一份样本内容（SHA256）+ 同一服务复用 voice，与文件名无关
- **双重锁保护**: `asyncio.Lock` + `if self._voice_id:` 双重检查避免重复创建
- **进度回调**: `progress("uploading" | "creating" | "done")` 推动前端进度条
- **自动重试**: 合成阶段检测到 `_VoiceRejected` → 清空缓存 → 重新上传

### 13.2 CosyVoice3 4 种 Clone 模式

| Mode | template_name | reference_text | audio_options | 典型场景 |
|------|---------------|----------------|---------------|----------|
| Same language | `same_language` | 可选（从样本自动转写） | 默认 | 同语种复刻 |
| Cross-lingual | `cross_lingual` | **必须清空** (`""`) | `{"template_name": "cross_lingual"}` | 跨语种合成 |
| Instruct | `instruct` | 可选（transcript） | `{"template_name": "instruct"}` + instructions | 带指令的风格控制 |
| None | `none` | 可选 | 默认 | 普通参考音色 |

**Payload 构建逻辑** (`_build_speech_payload`):
```python
if mode == "cross_lingual":
    payload["reference_text"] = ""  # 清空，否则回退到样本转写
    payload["audio_options"] = {"template_name": "cross_lingual"}
elif mode == "instruct":
    payload["audio_options"] = {"template_name": "instruct"}
    if transcript: payload["reference_text"] = transcript
    if instructions: payload["instructions"] = instructions
elif mode == "none":
    # 普通模式：只带 voice，不发送额外参数
    pass
else:
    # same_language: 可选 reference_text
    if transcript: payload["reference_text"] = transcript
```

### 13.3 错误自愈机制

**触发条件** (`_VOICE_ERROR_HINTS`):
- HTTP 404 / 400
- 错误文本包含："voice" / "clone" / "speaker" / "音色" / "复刻"

**自愈流程**:
```python
try:
    return await _request_speech(text, voice_id)
except _VoiceRejected:
    logger.warning("保存音色似乎已失效，重新上传样本创建")
    await _recreate_voice()  # 清空内存 + 磁盘缓存
    voice_id = await _ensure_voice()  # 重新走注册流程
    return await _request_speech(text, voice_id)
```

---

## 14. Music & Image 引擎实现深度解析

### 14.1 Unsloth Music Engine (歌曲生成)

**架构**: `Chat 模型 → 歌词/风格生成` + `Music 模型 → 音频合成`

**Prompt 工程** (`DEFAULT_CHAT_PROMPT`, ~200 字符):
- **Style 维度**: 流派、情绪、时代美学、核心乐器、人声风格、制作质感、节奏速度、调性音阶、动态走向
- **Lyrics 结构**: `[intro]` / `[verse]` / `[pre-chorus]` / `[chorus]` / `[bridge]` / `[hook]` / `[outro]`

**固定工作流**:
```python
# 1. Chat 模型生成 style/lyrics (HauhauCS/Qwen3.5-9B-Uncensored)
style, lyrics = await _generate_with_chat(user_text)

# 2. Music 模型合成
return await _run_music(style, lyrics, duration)
```

**API**: `POST /v1/audio/run` (`workflow=music`, `mode=song`)

**Preview 优化**: 写死 `PREVIEW_STYLE = "short ambient instrumental test"`，避免冷启动延迟

### 14.2 Unsloth Image Engine (图片生成)

**尺寸解析智能降级**:
```python
# 显式尺寸：1024x1024, 16:9 → 1024x576
explicit = re.search(r"(\d{3,4})\s*[x×]\s*(\d{3,4})", source)
if explicit: return f"{explicit.group(1)}x{explicit.group(2)}"

# 比例映射：_RATIO_SIZES
ratio = re.search(r"(?i)\b(1:1|16:9|9:16|4:3|3:4|3:2|2:3|21:9)\b")
if ratio and ratio.group(1) in _RATIO_SIZES:
    return _RATIO_SIZES[ratio.group(1)]

# 中文语义：横图→16:9, 竖图→9:16, 方图→1:1
if "横图" in lowered: return _RATIO_SIZES["16:9"]
if "竖图" in lowered: return _RATIO_SIZES["9:16"]
```

**API**: `POST /v1/images/generations` (`response_format=b64_json`)

### 14.3 路由标记识别

```python
_MARKER_RE = re.compile(r"\[\[\s*MUSIC\s*\]\]", re.IGNORECASE)
def has_marker(text: str) -> bool:
    return bool(_MARKER_RE.search(text or ""))
```

---

## 15. Vue.js 前端深度解析 (`views/engines/app.js`)

### 15.1 沙箱架构

**iframe sandbox**: `allow-scripts allow-forms allow-downloads`（无 `allow-modals`）

**Modal 替代方案**:
```javascript
function askConfirm(message, okLabel) {
    return new Promise((resolve) => {
        confirmResolve = resolve;
        els.confirmMessage.textContent = message;
        els.confirmOk.textContent = okLabel || t("confirm", "确定");
        els.confirmCancel.textContent = t("cancel", "取消");
        els.confirm.showModal();  // 页面内 dialog
    });
}
```

### 15.2 后端 API 轮询优化

**Preview 轮询**:
```javascript
const PREVIEW_POLL_INTERVAL = 800;
const PREVIEW_POLL_MAX = 90;

async function waitForPreview(jobId, maxAttempts = PREVIEW_POLL_MAX) {
    let lastError = null;
    for (let attempt = 0; attempt < maxAttempts; attempt += 1) {
        await sleep(attempt === 0 ? 300 : PREVIEW_POLL_INTERVAL);
        let data = null;
        try {
            data = await bridge.apiGet("engines/test/result", { job_id: jobId });
        } catch (error) {
            lastError = error;  // 单次抖动不判失败
            continue;
        }
        if (!data || data.status === "error") throw new Error(data.error);
        if (data.status === "done") return data;
    }
    if (lastError) throw lastError;
    throw new Error(t("preview_timeout", "试听超时"));
}
```

**音乐/图片冷启动放宽**: 450 次轮询（~360 秒）vs 普通引擎 90 次（~72 秒）

### 15.3 状态同步与指纹校验

**配置指纹机制**:
```javascript
const STALE_HINTS = ["配置已被其他方式修改", "请刷新页面后重试"];

function isStaleError(message) {
    return STALE_HINTS.some((hint) => message.includes(hint));
}

async function saveEditor() {
    const payload = withToken({ engine: collectDraft(), index });
    try {
        const data = await bridge.apiPost("engines/save", withToken(payload));
        if (data.job_id) {
            const result = await waitForSaveJob(data.job_id);
            applyPayload(result.data);
        } else {
            applyPayload(data);
        }
    } catch (error) {
        await reportError(error, "inline");  // inline 模式下显示行内错误
    }
}
```

**Token 防并发**: `body.token = config_token()` 确保写操作原子性

---

## 16. 测试架构深度解析 (`tests/test_webui.py`)

### 16.1 Stub 环境设计

**最小化依赖**:
```python
# astrbot API stubs
class _Logger:
    def __getattr__(self, _name):
        return lambda *a, **k: None

class _Config(dict):
    async def save_config_async(self):
        self.saved += 1

class _DummyFilter:
    def on_decorating_result(self, *_a, **_k):
        return lambda fn: fn

# Web stubs
class _Request:
    payload = {}
    query = {}
    
def _json_response(data):
    return {"__ok__": True, "data": data}
```

### 16.2 测试覆盖 (37 组用例)

| 编号 | 模块 | 核心验证点 |
|------|------|-----------|
| [1] | Web API 注册 | 25 条路由，插件名前缀 `/astrbot_plugin_universal_tts/` |
| [2] | 列表脱敏 | `api_key` 清空，`_secrets` 标记正确 |
| [3-9] | 字段转换 | int/float/bool/string 类型转换，重名校验 |
| [10-12] | 引擎 CRUD | 复制（重名递增）、删除（默认顺延）、设为默认 |
| [13-15] | 试听 | 提交 + 轮询、草稿试听、参数与失败处理 |
| [16-23] | 样本管理 | 列表/上传/下载/重命名/删除，路径穿越防御 |
| [24-25] | 全局设置 | 16 个字段透出，int/bool/list 类型转换 |
| [26] | Token 指纹 | 引擎负载带 token，过期指纹被拒绝 |
| [27] | 会话绑定 | 显式绑定、跟随全局、悬空标记 `exists=False` |
| [28] | 引擎排序 | 顺序反转、重复/越界校验 |
| [29] | 配置导出导入 | 默认脱敏、带版本与时间、含密钥标志位 |
| [30] | 变更历史 | 动作分类、时间戳排序（新在前） |
| [31] | 状态总览 | 引擎数/绑定数/样本数统计，默认引擎存在性标记 |
| [32] | 指令帮助 | 14 条指令规格表与实际注册一致 |
| [33] | 合成统计 | `success`/`fail`/`avg_ms`/`last_success_at` |
| [34] | 智能跳过 | 代码块、长 URL、自定义正则、用户意图 |
| [35] | 绑定导出导入 | 会话绑定序列化/反序列化 |
| [36] | 近期活跃 | 累计计数、引擎记录、落盘恢复 |
| [37] | Core TTS 抑制 | `LLM_RESULT` → `GENERAL_RESULT` 标记 |

### 16.3 边界用例设计

**失败场景覆盖**:
- **越界 index**: `{"index": 99}` → 拒绝
- **超大音频**: `> PREVIEW_MAX_BYTES` → 任务失败
- **损坏 JSON**: `{oops` → 清空 + 降级
- **超期活跃**: `> ACTIVITY_RETENTION_SECONDS` → 丢弃
- **悬空绑定**: `engine="已被删除的引擎"` → `exists=False`

**并发场景**:
- **双入口活跃记录**: `/tts_test` + 自动合成 都调用 `_record_activity`
- **Token 过期**: `web.request.payload = {"token": "deadbeef..."}` → 拒绝并提示刷新

---

## 17. 性能优化设计

### 17.1 线程池隔离 (IO vs CPU)

```python
_thread_pool = ThreadPoolExecutor(max_workers=5)  # IO 密集型：HTTP 请求、文件读写
_media_thread_pool = ThreadPoolExecutor(max_workers=2)  # CPU 密集型：音频解码、图片处理
```

### 17.2 节流保存 (Throttled Saves)

**活跃记录节流**:
```python
ACTIVITY_MAX_ENTRIES = 200
ACTIVITY_RETENTION_SECONDS = 30 * 24 * 3600  # 30 天

def _save_activity(self, force=False):
    if not force and (self._last_activity_save_at + 60 > time.time()):
        return  # 60 秒节流
    self._last_activity_save_at = time.time()
    # ... 落盘逻辑
```

**音色缓存持久化**:
- **内存优先**: `_voice_id` 只在内存缓存
- **磁盘兜底**: `openai_clone_voices.json` (key → {voice_id, input_id, updated_at})
- **并发保护**: `asyncio.Lock` + 双重检查

### 17.3 内存优化

**Preview 大小限制**:
```python
PREVIEW_MAX_BYTES = 5 * 1024 * 1024  # 5MB
```

**Session Activity 限流**:
- 最大条目：200 条
- 过期清理：30 天无活跃自动丢弃
- 坏数据降级：JSON 损坏 → 清空 + 重试

---

## 18. 演进历史 (Evolution History)

| 版本 | 日期 | 核心变更 |
|------|------|----------|
| v0.x | — | MiMo TTS 原生集成，基础会话绑定 |
| v2.0 | — | MiMo v2.5 迁移 (`seed_text` → `style_prompt`)，默认音色重映射 |
| v3.0 | 2026-11-10 | OpenAI Clone 引擎 (2 步注册 + 持久化缓存)，4 种 Clone 模式 |
| v3.1 | 2026-11-10 | Unsloth Music/Image 引擎，智能尺寸/比例解析 |
| v3.2 | 2026-11-10 | Core TTS 抑制 (`GENERAL_RESULT` 标记) |
| v3.3 | 2026-11-10 | 智能跳过规则 (代码块、长 URL、用户意图) |
| v3.4 | 2026-11-10 | Vue.js WebUI 重构 (5 标签页 + 进度条 + 状态同步) |
| v3.5 | 2026-11-10 | Stub 测试环境 (37 组用例，覆盖 37 个模块) |

**关键里程碑**:
1. **MiMo v2 → v2.5**: 兼容过渡 + 默认音色重映射
2. **OpenAI Clone**: 从同步 HTTP → 异步任务 + 轮询
3. **Music/Image**: 从 TTS 概率 → 独立路由 (`is_music`/`is_image`)
4. **WebUI**: 从命令行 → Vue.js 富交互界面
5. **测试体系**: 从无 → 37 组用例覆盖核心路径

---

## 19. 运行时状态管理

**内存状态** (重启丢失):
- `_session_bindings`: 会话绑定映射 `{sid: engine}`
- `_session_activity`: 活跃记录 `{sid: {last_at, engine, count}}`
- `_engine_stats`: 合成统计 `{name: {success, fail, avg_ms, ...}}`
- `OpenAICloneEngine._voice_id`: 音色 ID (内存缓存)

**持久化状态** (重启保留):
- `config.json`: 引擎配置 + 全局设置
- `_conf_schema.json`: 13 个引擎模板定义
- `session_bindings.json`: 会话绑定映射
- `_activity_file`: 活跃记录 (节流保存，60 秒间隔)
- `openai_clone_voices.json`: OpenAI Clone 音色缓存

**状态同步机制**:
```javascript
// 前端轮询 + 后端持久化
async function loadEngines() {
    const data = await bridge.apiGet("engines");
    applyPayload(data);  // 实时更新 UI
}
```

---

## 20. 总结与建议

### 20.1 架构亮点

✅ **多引擎抽象**: `TTSEngine` 基类 + 13 个模板，零代码复用  
✅ **智能路由**: Music/Image 独立钩子 (`is_music`/`is_image`)  
✅ **持久化缓存**: OpenAI Clone 音色跨重启复用  
✅ **自愈机制**: 音色失效自动重建  
✅ **Vue.js WebUI**: 富交互 + 进度条 + 状态同步  
✅ **Stub 测试**: 最小化依赖，37 组用例覆盖核心路径

### 20.2 潜在优化方向

🔧 **并发控制**: `_voice_lock` 可考虑 `asyncio.Semaphore` 限流  
🔧 **内存监控**: 长期运行后检测内存泄漏（特别是 HTTP 客户端复用）  
🔧 **Metrics 导出**: Prometheus + Grafana 实时监控  
🔧 **批量上传**: OpenAI Clone 支持一次上传多个样本  

### 20.3 扩展性分析

**新增引擎类型**:
```python
# 1. 继承 TTSEngine
class NewEngine(TTSEngine):
    is_music = True  # 或 is_image = True
    CACHE_FILE_NAME = "new_engine_voices.json"
    
    async def synthesize(self, text: str) -> tuple[bytes, str]:
        # ...
```

**注册到 WebUI**: 模板定义已在 `_conf_schema.json`，新增后重启插件即可

---

## 附录 A: 快速参考卡

### A.1 核心配置项映射

| 配置字段 | 引擎类型 | 默认值 |
|----------|----------|--------|
| `api_base` | OpenAI Clone | `http://127.0.0.1:8888/v1` |
| `mode` | OpenAI Clone | `"Same language"` → `same_language` |
| `voice_sample_name` | 所有 TTS | 自动使用第一个样本 |
| `timeout` | MiMo v2.5 | 60 秒 |
| `duration` | Unsloth Music | 30 秒 (1-600 范围) |

### A.2 命令速查表

| 命令 | 功能 | 权限 |
|------|------|------|
| `/tts_test` | 试听引擎 | 普通 |
| `/tts_switch <name>` | 切换默认引擎 | 普通 |
| `/tts_bind <sid> <engine>` | 绑定会话引擎 | 管理员 |
| `/tts_clear_bindings` | 清空所有绑定 | 管理员 |
| `/tts_history [limit]` | 查看活跃记录 | 普通 |
| `/tts_settings` | 查看全局设置 | 普通 |
| `/tts_help` | 显示帮助文档 | 普通 |

### A.3 常见故障排查

**问题**: "保存音色似乎已失效"  
**原因**: 服务端重启或音色被删除  
**解决**: 引擎自动重建（无需手动干预）

**问题**: "预览超时，请稍后重试"  
**原因**: 音乐/图片模型冷启动 (~60 秒)  
**解决**: 放宽轮询次数 (450 vs 90)

**问题**: "配置已被其他方式修改"  
**原因**: 其他进程修改 `config.json`  
**解决**: 刷新页面 → 重新加载引擎列表

**项目亮点**:
1. **Hook-first 架构**: 最小侵入性，hook-based 拦截实现 TTS 接管
2. **多引擎抽象层**: 统一 `TTSEngine` 接口，支持 13+ 种模板
3. **会话级绑定**: 细粒度控制，不同群聊/私聊可用独立引擎
4. **智能路由**: 音乐/图片自动识别，绕过 TTS 常规限制
5. **WebUI 可视化**: 纯 JS DOM 操作 + i18n，轻量高效
6. **持久化设计**: 会话绑定、活跃记录、音色缓存三级存储
7. **测试完备**: 后端单元测试 + 前端一致性检查 + CI/CD 自动化

**适用场景**:
- 需要多引擎灵活切换的 LLM 机器人
- 会话级个性化 TTS 需求
- OpenAI Clone / Unsloth Studio 本地部署集成
- 音乐/图片自动生成嵌入对话流

---

*报告生成时间：2026-11-29*
