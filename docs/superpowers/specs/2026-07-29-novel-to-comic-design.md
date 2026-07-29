# 小说 → 有声漫画视频工作流 设计文档

- 日期：2026-07-29
- 状态：已批准（brainstorming 完成，待 writing-plans）
- 作者：Claude + 用户协作
- 关联模块：`src/comic/`（新增）、`src/imagegen/`、`src/scriptplan/`、`src/tts/`、`src/video/`

## 1. 背景与目标

用户需要一条**推书短视频**制作流水线：输入小说原文（单章或多章），自动改写成漫画分镜，逐格生成画面，用 TTS 对旁白配音，最终合成**有声漫画视频**。

核心诉求：
- 支持两种产物：**引流片段（hook）** 放视频开头吸引观众，**整章改编** 作为正片
- 同一角色跨分镜**长相一致**（人设参考图锁定）
- 保留原著文风的同时不拖沓（旁白三档模式）

### 成品形态（brainstorming 已确认）

| 决策点 | 选择 |
|---|---|
| 最终产物 | 有声漫画视频（mp4） |
| 输入规模 | 单章 / 多章，先出引流片段 + 整章改编两种 |
| 角色一致性 | 人设参考图锁定（最强方案） |
| 生图资源 | gpt-image / Gemini nano-banana / 豆包 / 本地私有模型，**均走 OpenAI 协议** |
| 每格画面形态 | 静态分镜 + Ken Burns 运镜（成本最低、一致性最好） |
| 漫画排版 | 全屏单格轮播 |
| 旁白内容 | 三档：解说改写 / 原文精编（默认）/ 原文直念 |
| 本轮入口 | 仅 CLI（MCP/Web UI 后续再加） |

## 2. 架构方案

**方案 A：扩展 DirectorPipeline**（已选定）。

复用现有 `DirectorPipeline` 的 stage 4/5/6（配音 / 画面 / 合成）与底层工具
（`imagegen` / `tts` / `video` / `scriptplan.VisualBible`），仅新增小说→分镜改写、
人设参考图管理、OpenAI-compatible 生图后端三块增量。不重写编排逻辑，不污染现有
短视频 / 小说流程。

### 复用清单

| 现有资产 | 用途 |
|---|---|
| `src/scriptplan/models.py::VisualBible` | 全片风格 + 角色锚点，comic 扩展参考图路径 |
| `DirectorPipeline._generate_voices` | stage 4 配音 + SRT（旁白直接喂入） |
| `DirectorPipeline._assemble_video` | stage 6 全屏轮播 + Ken Burns |
| `src/imagegen/` 工厂 + 抽象基类 | 生图，新增 openai 后端 |
| `src/promptgen/character_tracker.py` | 角色锚点提取逻辑 |
| `src/novel/` 稳健 JSON 提取 `extract_json_obj/array` | panelizer 解析兜底 |

## 3. 数据模型（`src/comic/models.py`）

```python
class NarrationMode(str, Enum):
    REWRITE = "rewrite"      # LLM 完全重写解说词（引流 hook 用）
    CONDENSE = "condense"    # 原文精编：只删不改，去水分保金句（正片默认）
    VERBATIM = "verbatim"    # 原文直念，1:1 还原

class ShotType(str, Enum):
    WIDE = "wide"            # 远景/全景（交代场景）
    MEDIUM = "medium"        # 中景
    CLOSE = "close"          # 近景
    CLOSEUP = "closeup"      # 特写（怼脸给情绪）

class ComicMode(str, Enum):
    HOOK = "hook"            # 引流片段
    CHAPTER = "chapter"      # 整章改编

class CharacterRef(BaseModel):
    name: str
    prompt_anchor: str = ""              # 文字锚点（复用现有）
    ref_image_path: str = ""             # 人设参考图缓存路径（新增）

class ComicPanel(BaseModel):
    id: int
    narration: str                       # 最终旁白（按 narration_mode 处理后）
    source_span: str = ""                # 对应原文片段（可回溯）
    visual: str                          # 中文画面描述
    shot_type: ShotType = ShotType.MEDIUM
    characters_in: list[str] = []        # 本格出场角色名 → 决定注入哪些参考图
    # 生成后填充
    image_prompt: str = ""
    asset_path: str = ""
    audio_path: str = ""
    srt_path: str = ""

class ComicProject(BaseModel):
    project_id: str
    source_text: str                     # 原文（单章或多章拼接）
    mode: ComicMode = ComicMode.CHAPTER
    narration_mode: NarrationMode = NarrationMode.CONDENSE
    character_bible: list[CharacterRef] = []
    panels: list[ComicPanel] = []
    style_tags: str = ""                 # 全片风格（anime 等）
    negative_prompt: str = ""
```

设计理由：`ComicPanel` 是独立模型而非复用 `ScriptSegment`，因为漫画有独有语义
（景别 `shot_type`、出场角色 `characters_in`、原文回溯 `source_span`）。在进入
stage 4/5/6 前适配为现有 stage 可消费的形态，不改现有短视频模型。

## 4. 模块划分（`src/comic/`）

```
src/comic/
├── models.py             # 上述数据模型
├── panelizer.py          # 核心：小说原文 → 分镜脚本
├── character_designer.py # 核心：角色人设 → 参考图生成 + 缓存
└── pipeline.py           # ComicPipeline 编排（复用 Director stage 4/5/6）
```

### 4.1 panelizer.py — 小说 → 分镜

单次 LLM 调用，输入原文 + `narration_mode`，输出结构化分镜列表：
- 按"一格画面能承载的信息量"切分原文为 N 格
- 每格产出：`narration`（按三档处理）、`visual`（中文画面描述）、`shot_type`、
  `characters_in`、`source_span`
- `condense` 模式：**只删减合并、保留原文字句**（去冗余描写/叙述标签）
- `rewrite` 模式：完全重写解说词
- `verbatim` 模式：原样切分不改字
- 坏 JSON → 复用 `extract_json_obj/array` + 一次重试

### 4.2 character_designer.py — 人设参考图

- 从原文提取主要角色 → 生成人设锚点（复用 `character_tracker`）
- 首次为每角色用**纯文生图 + 强锚点 prompt** 生成"角色立绘"（正面清晰），
  存 `workspace/comics/<proj>/refs/<name>.png` 作 canonical 参考图
- 后续分镜按 `characters_in` 注入对应参考图做 image edits
- 参考图生成失败 → 该角色退化为纯文字锚点（warn，不阻断）

### 4.3 pipeline.py — ComicPipeline 编排

```
原文
  ├─[character_designer] 提取角色 → 生成参考图（缓存）─────┐
  └─[panelizer] 分镜脚本（N 格 ComicPanel）                  │
                    │                          │
       ┌────────────┴──────────────┐                        │
       ▼                            ▼                        │
  [stage4 配音]                [stage5 画面]◄─参考图注入──────┘
  narration→TTS+SRT           visual+景别+参考图→生图
       └──────────────┬──────────────┘
                      ▼
                [stage6 合成]
           全屏单格轮播 + Ken Burns
                      ▼
                漫画视频.mp4
```

**hook 模式依赖关系**：先跑正片（chapter 模式）建立 `character_bible` + 参考图，
再单独调 panelizer(mode=hook) 从多章提炼精华，复用已建参考图保证角色一致。
若无正片可依赖，自动降级为独立现建参考图。

## 5. 生图后端改动（`src/imagegen/`）

### 5.1 抽象基类扩展（向后兼容）

```python
class ImageGenerator(ABC):
    @abstractmethod
    def generate(self, prompt: str) -> Image.Image: ...

    def generate_with_refs(
        self, prompt: str, reference_images: list[Path] | None = None,
    ) -> Image.Image:
        return self.generate(prompt)   # 默认降级，老后端零改动
```

**关键**：新增方法而非改 `generate` 签名。SiliconFlow / 万相 / Together /
diffusers 四个现有后端一行不改，comic 流程统一调 `generate_with_refs`，支持参考图
的后端 override，不支持的自动降级。最小侵入，保护现有短视频/小说流程。

### 5.2 新增 `src/imagegen/openai_backend.py`

```python
class OpenAIImageBackend(ImageGenerator):
    # config: base_url / api_key / model
    def generate(self, prompt) -> Image:
        # POST {base_url}/images/generations
    def generate_with_refs(self, prompt, reference_images) -> Image:
        # 有参考图 → POST {base_url}/images/edits (multipart, image[]=refs)
        # 无参考图 → 降级 generate()
```

注册进 `create_image_generator()`：新增 `backend == "openai"` 分支。统一对接
gpt-image / Gemini nano-banana / 豆包 / 本地私有模型（换 base_url + model 即可）。

## 6. 错误处理与降级

| 失败点 | 策略 |
|---|---|
| 参考图生成失败 | 角色退化为纯文字锚点，warn，不阻断 |
| 后端不支持参考图 | `generate_with_refs` 基类默认降级 `generate` |
| 某格生图失败 | 该格 `asset_path=""`，合成时跳过（沿用 Director） |
| panelizer 坏 JSON | `extract_json_obj/array` + 一次重试 |
| 某格配音失败 | warn 跳过该格（沿用 Director） |
| 全部素材失败 | raise `RuntimeError`，不产出空视频 |

## 7. 测试（禁止乐观测试，全 mock 外部依赖）

```
tests/comic/
├── test_models.py             # 空 panels / 坏 mode / 景别枚举越界
├── test_panelizer.py          # mock LLM：三档 narration / 坏JSON / 空原文 / 超长
├── test_character_designer.py # mock imagegen：参考图缓存命中 / 生成失败降级
├── test_openai_backend.py     # mock httpx：generations/edits 双路径 / 500 / 空返回
├── test_pipeline.py           # mock 全链：整章 / hook依赖正片 / 全失败 raise
└── test_generate_with_refs.py # 老后端默认降级不报错（向后兼容回归）
```

全部纯 mock，进默认 pytest 套件（无需真机 marker）。断言具体字段值，覆盖边界与
错误路径。

## 8. CLI 入口（`main.py` 新增 `comic` 命令组）

```bash
python main.py comic adapt input/chapter1.txt --mode chapter          # 整章（默认精编）
python main.py comic adapt input/ch1.txt --narration verbatim         # 指定旁白档
python main.py comic hook input/ch1-5/ --project workspace/comics/xx   # 引流片段
python main.py comic adapt input/ch1.txt --dry-run                    # 只出分镜脚本不生图
python main.py comic adapt input/ch1.txt --resume                     # 断点续传
```

MCP / Web UI 本轮不做（YAGNI）。

## 9. 配置（config.yaml 新增）

```yaml
comic:
  narration_mode: condense       # rewrite / condense / verbatim
  panels_per_chapter: auto        # 或固定数字
  style_tags: "anime"             # 全片风格预设

imagegen:
  backend: openai
  base_url: https://your-endpoint/v1
  model: gpt-image-1              # 或 gemini / 豆包 模型名
  # api_key 走 env
```

## 10. 成本与安全

- OpenAI 协议生图按张计费：整章几十格 + 参考图会产生真实费用。pipeline 开跑前
  打印**预估张数**，`--dry-run` 只出分镜脚本
- API key 走现有 config/env 机制，不硬编码
- 参考图缓存复用，避免重复生成同一角色立绘

## 11. 非目标（YAGNI）

- 本轮不做 MCP / Web UI 入口
- 不做多格拼版排版（仅全屏单格轮播）
- 不做图生视频 / 纯 AI 视频（仅静图 + Ken Burns）
- 不做对话气泡 / 文字叠加渲染（旁白走配音 + 字幕）
