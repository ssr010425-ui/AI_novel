# 小说 → 有声漫画视频工作流 实现计划

> **面向 AI 代理的工作者：** 必需子技能：使用 superpowers:subagent-driven-development（推荐）或 superpowers:executing-plans 逐任务实现此计划。步骤使用复选框（`- [ ]`）语法来跟踪进度。

**目标：** 输入小说原文（单章/多章），自动改写成漫画分镜、逐格生成画面（人设参考图锁定角色一致性）、TTS 旁白配音，合成有声漫画视频（mp4）。

**架构：** 扩展现有 `DirectorPipeline` 思路（方案 A），新增 `src/comic/` 模块（models / panelizer / character_designer / pipeline），复用 `tts` / `video` / `imagegen` / `scriptplan.VisualBible`。生图侧给 `ImageGenerator` 加向后兼容的 `generate_with_refs()` 方法，并新增 OpenAI 协议后端 `openai_backend.py`。

**技术栈：** Python 3.10+ / Pydantic / Click / httpx / Pillow / pytest（全 mock 外部依赖）

**关联规格：** `docs/superpowers/specs/2026-07-29-novel-to-comic-design.md`

---

## 文件结构

| 文件 | 职责 | 动作 |
|---|---|---|
| `src/comic/__init__.py` | 包标记 | 创建 |
| `src/comic/models.py` | `NarrationMode` / `ShotType` / `ComicMode` / `CharacterRef` / `ComicPanel` / `ComicProject` | 创建 |
| `src/comic/panelizer.py` | 原文 → 分镜脚本（LLM，三档旁白） | 创建 |
| `src/comic/character_designer.py` | 角色提取 → 人设参考图生成 + 缓存 | 创建 |
| `src/comic/pipeline.py` | `ComicPipeline` 编排（配音/画面/合成） | 创建 |
| `src/imagegen/image_generator.py` | 加 `generate_with_refs()` 默认降级方法 + 注册 `openai` 后端 | 修改 |
| `src/imagegen/openai_backend.py` | OpenAI 协议生图后端（generations + edits） | 创建 |
| `main.py` | 新增 `comic` 命令组（adapt / hook） | 修改 |
| `tests/comic/*` | 6 个测试文件（全 mock） | 创建 |

**任务顺序：** 数据模型 → 生图后端（基类改动 + openai 后端）→ panelizer → character_designer → pipeline → CLI。底层先行，上层依赖已就绪的下层。

---

## 任务 1：数据模型

**文件：**
- 创建：`src/comic/__init__.py`
- 创建：`src/comic/models.py`
- 测试：`tests/comic/__init__.py`、`tests/comic/test_models.py`

- [ ] **步骤 1：编写失败的测试**

创建 `tests/comic/__init__.py`（空文件）。创建 `tests/comic/test_models.py`：

```python
"""comic 数据模型测试。"""
import pytest
from pydantic import ValidationError

from src.comic.models import (
    NarrationMode, ShotType, ComicMode,
    CharacterRef, ComicPanel, ComicProject,
)


def test_narration_mode_values():
    assert NarrationMode.REWRITE == "rewrite"
    assert NarrationMode.CONDENSE == "condense"
    assert NarrationMode.VERBATIM == "verbatim"


def test_shot_type_values():
    assert {s.value for s in ShotType} == {"wide", "medium", "close", "closeup"}


def test_comic_panel_defaults():
    p = ComicPanel(id=1, narration="他推开门", visual="男人推开木门")
    assert p.shot_type == ShotType.MEDIUM
    assert p.characters_in == []
    assert p.source_span == ""
    assert p.image_prompt == ""
    assert p.asset_path == ""


def test_comic_panel_rejects_bad_shot_type():
    with pytest.raises(ValidationError):
        ComicPanel(id=1, narration="x", visual="y", shot_type="panorama")


def test_comic_project_defaults():
    proj = ComicProject(project_id="c1", source_text="正文……")
    assert proj.mode == ComicMode.CHAPTER
    assert proj.narration_mode == NarrationMode.CONDENSE
    assert proj.panels == []
    assert proj.character_bible == []


def test_comic_project_accepts_panels_and_refs():
    proj = ComicProject(
        project_id="c1",
        source_text="正文",
        mode=ComicMode.HOOK,
        narration_mode=NarrationMode.REWRITE,
        character_bible=[CharacterRef(name="张三", prompt_anchor="a young man")],
        panels=[ComicPanel(id=1, narration="n", visual="v", characters_in=["张三"])],
    )
    assert proj.mode == ComicMode.HOOK
    assert proj.character_bible[0].name == "张三"
    assert proj.panels[0].characters_in == ["张三"]


def test_character_ref_defaults():
    ref = CharacterRef(name="李四")
    assert ref.prompt_anchor == ""
    assert ref.ref_image_path == ""
```

- [ ] **步骤 2：运行测试验证失败**

运行：`python -m pytest tests/comic/test_models.py -v`
预期：FAIL，`ModuleNotFoundError: No module named 'src.comic'`

- [ ] **步骤 3：编写最少实现代码**

创建 `src/comic/__init__.py`（空文件）。创建 `src/comic/models.py`：

```python
"""漫画工作流数据模型。"""
from __future__ import annotations

from enum import Enum

from pydantic import BaseModel, Field


class NarrationMode(str, Enum):
    """旁白生成模式。"""
    REWRITE = "rewrite"      # LLM 完全重写解说词（引流 hook 用）
    CONDENSE = "condense"    # 原文精编：只删不改，去水分保金句（正片默认）
    VERBATIM = "verbatim"    # 原文直念，1:1 还原


class ShotType(str, Enum):
    """分镜景别。"""
    WIDE = "wide"            # 远景/全景
    MEDIUM = "medium"        # 中景
    CLOSE = "close"          # 近景
    CLOSEUP = "closeup"      # 特写


class ComicMode(str, Enum):
    """漫画产物模式。"""
    HOOK = "hook"            # 引流片段
    CHAPTER = "chapter"      # 整章改编


class CharacterRef(BaseModel):
    """角色人设锚点 + 参考图。"""
    name: str
    prompt_anchor: str = ""       # 文字锚点
    ref_image_path: str = ""      # 人设参考图缓存路径


class ComicPanel(BaseModel):
    """一格分镜。"""
    id: int
    narration: str                            # 最终旁白
    visual: str                               # 中文画面描述
    source_span: str = ""                     # 对应原文片段（可回溯）
    shot_type: ShotType = ShotType.MEDIUM
    characters_in: list[str] = Field(default_factory=list)  # 本格出场角色名
    # 生成后填充
    image_prompt: str = ""
    asset_path: str = ""
    audio_path: str = ""
    srt_path: str = ""


class ComicProject(BaseModel):
    """一次漫画改编任务。"""
    project_id: str
    source_text: str                          # 原文（单章或多章拼接）
    mode: ComicMode = ComicMode.CHAPTER
    narration_mode: NarrationMode = NarrationMode.CONDENSE
    character_bible: list[CharacterRef] = Field(default_factory=list)
    panels: list[ComicPanel] = Field(default_factory=list)
    style_tags: str = ""                      # 全片风格
    negative_prompt: str = ""
```

- [ ] **步骤 4：运行测试验证通过**

运行：`python -m pytest tests/comic/test_models.py -v`
预期：PASS（7 passed）

- [ ] **步骤 5：Commit**

```bash
git add src/comic/__init__.py src/comic/models.py tests/comic/__init__.py tests/comic/test_models.py
git commit -m "feat(comic): 漫画工作流数据模型（ComicProject/Panel/CharacterRef）"
```

---

## 任务 2：ImageGenerator 基类扩展（向后兼容）

**文件：**
- 修改：`src/imagegen/image_generator.py`
- 测试：`tests/comic/test_generate_with_refs.py`

- [ ] **步骤 1：编写失败的测试**

创建 `tests/comic/test_generate_with_refs.py`：

```python
"""generate_with_refs 向后兼容回归测试。"""
from pathlib import Path

from PIL import Image

from src.imagegen.image_generator import ImageGenerator


class _DummyBackend(ImageGenerator):
    """只实现 generate() 的老式后端，不覆盖 generate_with_refs。"""
    def __init__(self):
        self.calls = []

    def generate(self, prompt: str) -> Image.Image:
        self.calls.append(prompt)
        return Image.new("RGB", (8, 8))


def test_generate_with_refs_defaults_to_generate_when_no_refs():
    backend = _DummyBackend()
    img = backend.generate_with_refs("a cat", reference_images=None)
    assert isinstance(img, Image.Image)
    assert backend.calls == ["a cat"]


def test_generate_with_refs_ignores_refs_on_legacy_backend():
    """老后端不支持参考图时，应降级为纯文生图（忽略 refs），不报错。"""
    backend = _DummyBackend()
    img = backend.generate_with_refs("a dog", reference_images=[Path("x.png")])
    assert isinstance(img, Image.Image)
    assert backend.calls == ["a dog"]
```

- [ ] **步骤 2：运行测试验证失败**

运行：`python -m pytest tests/comic/test_generate_with_refs.py -v`
预期：FAIL，`AttributeError: '_DummyBackend' object has no attribute 'generate_with_refs'`

- [ ] **步骤 3：编写最少实现代码**

修改 `src/imagegen/image_generator.py`，在 `ImageGenerator` 类的 `generate` 抽象方法后新增方法（保持 `from pathlib import Path` 导入，文件顶部加 `from pathlib import Path`）：

```python
from abc import ABC, abstractmethod
from pathlib import Path

from PIL import Image


class ImageGenerator(ABC):
    """图片生成器抽象基类。"""

    @abstractmethod
    def generate(self, prompt: str) -> Image.Image:
        """根据文本提示词生成一张图片。

        Args:
            prompt: 用于图片生成的文本提示词。

        Returns:
            生成的 PIL Image 对象。
        """
        ...

    def generate_with_refs(
        self,
        prompt: str,
        reference_images: list[Path] | None = None,
    ) -> Image.Image:
        """带参考图生成。默认忽略参考图降级为纯文生图。

        支持参考图的后端（如 OpenAIImageBackend）应覆盖此方法。
        老后端无需改动，自动降级。

        Args:
            prompt: 文本提示词。
            reference_images: 人设参考图路径列表，None/空则等同 generate()。

        Returns:
            生成的 PIL Image 对象。
        """
        return self.generate(prompt)
```

- [ ] **步骤 4：运行测试验证通过**

运行：`python -m pytest tests/comic/test_generate_with_refs.py -v`
预期：PASS（2 passed）

回归：`python -m pytest tests/test_media_defensive.py -v`
预期：现有生图测试不受影响（PASS）

- [ ] **步骤 5：Commit**

```bash
git add src/imagegen/image_generator.py tests/comic/test_generate_with_refs.py
git commit -m "feat(imagegen): ImageGenerator 加向后兼容 generate_with_refs 方法"
```

---

## 任务 3：OpenAI 协议生图后端

**文件：**
- 创建：`src/imagegen/openai_backend.py`
- 修改：`src/imagegen/image_generator.py`（工厂注册 `openai` 分支）
- 测试：`tests/comic/test_openai_backend.py`

- [ ] **步骤 1：编写失败的测试**

创建 `tests/comic/test_openai_backend.py`：

```python
"""OpenAIImageBackend 测试（mock httpx，不发真实请求）。"""
import base64
import io
from pathlib import Path
from unittest.mock import MagicMock

import pytest
from PIL import Image

from src.imagegen.openai_backend import OpenAIImageBackend


def _png_b64() -> str:
    buf = io.BytesIO()
    Image.new("RGB", (8, 8), (10, 20, 30)).save(buf, format="PNG")
    return base64.b64encode(buf.getvalue()).decode()


def _make_backend():
    return OpenAIImageBackend({
        "base_url": "https://fake/v1",
        "api_key": "sk-test",
        "model": "gpt-image-1",
    })


def test_requires_api_key():
    with pytest.raises(RuntimeError, match="API Key"):
        OpenAIImageBackend({"base_url": "https://fake/v1", "model": "m"})


def test_generate_parses_b64_json(monkeypatch):
    backend = _make_backend()
    resp = MagicMock()
    resp.status_code = 200
    resp.json.return_value = {"data": [{"b64_json": _png_b64()}]}
    client = MagicMock()
    client.post.return_value = resp
    monkeypatch.setattr(backend, "_get_client", lambda: client)

    img = backend.generate("a red apple")
    assert isinstance(img, Image.Image)
    # 命中 generations 端点
    called_url = client.post.call_args[0][0]
    assert called_url.endswith("/images/generations")


def test_generate_with_refs_hits_edits_endpoint(monkeypatch, tmp_path):
    backend = _make_backend()
    ref = tmp_path / "zhang.png"
    Image.new("RGB", (8, 8)).save(ref)

    resp = MagicMock()
    resp.status_code = 200
    resp.json.return_value = {"data": [{"b64_json": _png_b64()}]}
    client = MagicMock()
    client.post.return_value = resp
    monkeypatch.setattr(backend, "_get_client", lambda: client)

    img = backend.generate_with_refs("张三站在门口", [ref])
    assert isinstance(img, Image.Image)
    called_url = client.post.call_args[0][0]
    assert called_url.endswith("/images/edits")


def test_generate_with_refs_no_refs_falls_back_to_generate(monkeypatch):
    backend = _make_backend()
    resp = MagicMock()
    resp.status_code = 200
    resp.json.return_value = {"data": [{"b64_json": _png_b64()}]}
    client = MagicMock()
    client.post.return_value = resp
    monkeypatch.setattr(backend, "_get_client", lambda: client)

    backend.generate_with_refs("no refs", reference_images=None)
    called_url = client.post.call_args[0][0]
    assert called_url.endswith("/images/generations")


def test_generate_raises_on_http_500(monkeypatch):
    backend = _make_backend()
    resp = MagicMock()
    resp.status_code = 500
    resp.raise_for_status.side_effect = RuntimeError("500 Server Error")
    client = MagicMock()
    client.post.return_value = resp
    monkeypatch.setattr(backend, "_get_client", lambda: client)

    with pytest.raises(RuntimeError):
        backend.generate("boom")


def test_generate_raises_on_empty_data(monkeypatch):
    backend = _make_backend()
    resp = MagicMock()
    resp.status_code = 200
    resp.json.return_value = {"data": []}
    client = MagicMock()
    client.post.return_value = resp
    monkeypatch.setattr(backend, "_get_client", lambda: client)

    with pytest.raises(RuntimeError, match="返回空"):
        backend.generate("empty")


def test_generate_with_refs_skips_missing_ref_files(monkeypatch, tmp_path):
    """参考图路径不存在时跳过，若无有效参考图则降级 generations。"""
    backend = _make_backend()
    resp = MagicMock()
    resp.status_code = 200
    resp.json.return_value = {"data": [{"b64_json": _png_b64()}]}
    client = MagicMock()
    client.post.return_value = resp
    monkeypatch.setattr(backend, "_get_client", lambda: client)

    backend.generate_with_refs("x", [tmp_path / "nope.png"])
    called_url = client.post.call_args[0][0]
    assert called_url.endswith("/images/generations")
```

- [ ] **步骤 2：运行测试验证失败**

运行：`python -m pytest tests/comic/test_openai_backend.py -v`
预期：FAIL，`ModuleNotFoundError: No module named 'src.imagegen.openai_backend'`

- [ ] **步骤 3：编写最少实现代码**

创建 `src/imagegen/openai_backend.py`：

```python
"""OpenAI 协议图片生成后端。

统一对接 gpt-image / Gemini nano-banana / 豆包 / 本地私有模型
（换 base_url + model 即可）。
- 纯文生图：POST {base_url}/images/generations
- 参考图生图：POST {base_url}/images/edits (multipart)
"""
from __future__ import annotations

import base64
import io
import logging
import os
from pathlib import Path

from PIL import Image

from src.imagegen.image_generator import ImageGenerator

log = logging.getLogger("comic")


class OpenAIImageBackend(ImageGenerator):
    """OpenAI 协议生图后端。"""

    def __init__(self, config: dict) -> None:
        self._client = None
        base_url = config.get("base_url", "https://api.openai.com/v1")
        self._base_url = base_url.rstrip("/")
        self._model = config.get("model", "gpt-image-1")
        self._size = config.get("image_size") or (
            f"{config.get('width', 1024)}x{config.get('height', 1792)}"
        )
        self._timeout = config.get("timeout", 180)
        self._api_key = config.get("api_key") or os.environ.get("OPENAI_API_KEY")
        if not self._api_key:
            raise RuntimeError(
                "OpenAI 协议生图需要 API Key。请设置 config.imagegen.api_key "
                "或环境变量 OPENAI_API_KEY。"
            )

    def _get_client(self):
        if self._client is None:
            import httpx
            self._client = httpx.Client(timeout=self._timeout)
        return self._client

    def close(self):
        if self._client is not None:
            self._client.close()
            self._client = None

    def __enter__(self):
        return self

    def __exit__(self, *exc):
        self.close()

    def _headers(self) -> dict:
        return {"Authorization": f"Bearer {self._api_key}"}

    @staticmethod
    def _decode_first_image(data: dict) -> Image.Image:
        items = data.get("data") or []
        if not items:
            raise RuntimeError("OpenAI 生图返回空 data")
        item = items[0]
        if item.get("b64_json"):
            raw = base64.b64decode(item["b64_json"])
            return Image.open(io.BytesIO(raw))
        raise RuntimeError("OpenAI 生图返回缺少 b64_json 字段")

    def generate(self, prompt: str) -> Image.Image:
        """纯文生图。"""
        client = self._get_client()
        resp = client.post(
            f"{self._base_url}/images/generations",
            headers={**self._headers(), "Content-Type": "application/json"},
            json={
                "model": self._model,
                "prompt": prompt,
                "size": self._size,
                "response_format": "b64_json",
                "n": 1,
            },
        )
        resp.raise_for_status()
        return self._decode_first_image(resp.json())

    def generate_with_refs(
        self,
        prompt: str,
        reference_images: list[Path] | None = None,
    ) -> Image.Image:
        """参考图生图。无有效参考图时降级 generate()。"""
        valid_refs = [Path(p) for p in (reference_images or []) if Path(p).exists()]
        if not valid_refs:
            return self.generate(prompt)

        client = self._get_client()
        files = []
        open_handles = []
        try:
            for ref in valid_refs:
                fh = open(ref, "rb")
                open_handles.append(fh)
                files.append(("image[]", (ref.name, fh, "image/png")))
            data = {
                "model": self._model,
                "prompt": prompt,
                "size": self._size,
                "response_format": "b64_json",
                "n": "1",
            }
            resp = client.post(
                f"{self._base_url}/images/edits",
                headers=self._headers(),
                data=data,
                files=files,
            )
            resp.raise_for_status()
            return self._decode_first_image(resp.json())
        finally:
            for fh in open_handles:
                try:
                    fh.close()
                except Exception:
                    pass
```

修改 `src/imagegen/image_generator.py` 的 `create_image_generator()`，在 `dashscope` 分支后、`else` 前新增：

```python
    elif backend == "openai":
        from src.imagegen.openai_backend import OpenAIImageBackend

        return OpenAIImageBackend(config)
```

- [ ] **步骤 4：运行测试验证通过**

运行：`python -m pytest tests/comic/test_openai_backend.py -v`
预期：PASS（7 passed）

- [ ] **步骤 5：Commit**

```bash
git add src/imagegen/openai_backend.py src/imagegen/image_generator.py tests/comic/test_openai_backend.py
git commit -m "feat(imagegen): 新增 OpenAI 协议生图后端（generations + edits 参考图）"
```

---

## 任务 4：Panelizer（原文 → 分镜）

**文件：**
- 创建：`src/comic/panelizer.py`
- 测试：`tests/comic/test_panelizer.py`

**说明：** 使用 `src/novel/utils/json_extract.py::extract_json_array` 做稳健解析。LLM 通过 `llm.chat(messages, temperature, json_mode)` 调用，返回 `LLMResponse.content`。

- [ ] **步骤 1：编写失败的测试**

创建 `tests/comic/test_panelizer.py`：

```python
"""Panelizer 测试（mock LLM）。"""
import json
from unittest.mock import MagicMock

import pytest

from src.comic.models import NarrationMode, ShotType
from src.comic.panelizer import Panelizer


def _fake_llm(content: str):
    llm = MagicMock()
    resp = MagicMock()
    resp.content = content
    llm.chat.return_value = resp
    return llm


_GOOD_JSON = json.dumps([
    {"narration": "他推开门", "visual": "男人推开木门",
     "shot_type": "medium", "characters_in": ["张三"], "source_span": "张三推开了门"},
    {"narration": "屋里空无一人", "visual": "空荡的房间",
     "shot_type": "wide", "characters_in": [], "source_span": "屋里没有人"},
], ensure_ascii=False)


def test_panelize_parses_panels():
    llm = _fake_llm(_GOOD_JSON)
    panelizer = Panelizer(llm)
    panels = panelizer.panelize("张三推开了门。屋里没有人。", NarrationMode.CONDENSE)
    assert len(panels) == 2
    assert panels[0].id == 1
    assert panels[0].narration == "他推开门"
    assert panels[0].shot_type == ShotType.MEDIUM
    assert panels[0].characters_in == ["张三"]
    assert panels[1].id == 2
    assert panels[1].shot_type == ShotType.WIDE


def test_panelize_empty_source_returns_empty():
    llm = _fake_llm(_GOOD_JSON)
    panelizer = Panelizer(llm)
    assert panelizer.panelize("", NarrationMode.CONDENSE) == []
    assert panelizer.panelize("   ", NarrationMode.CONDENSE) == []
    llm.chat.assert_not_called()


def test_panelize_bad_json_retries_then_raises():
    llm = _fake_llm("这不是JSON，模型胡言乱语")
    panelizer = Panelizer(llm)
    with pytest.raises(ValueError, match="分镜解析失败"):
        panelizer.panelize("正文内容", NarrationMode.CONDENSE)
    # 一次重试 → 共 2 次调用
    assert llm.chat.call_count == 2


def test_panelize_recovers_on_second_try():
    llm = MagicMock()
    bad, good = MagicMock(), MagicMock()
    bad.content = "垃圾"
    good.content = _GOOD_JSON
    llm.chat.side_effect = [bad, good]
    panelizer = Panelizer(llm)
    panels = panelizer.panelize("正文", NarrationMode.CONDENSE)
    assert len(panels) == 2
    assert llm.chat.call_count == 2


def test_panelize_invalid_shot_type_defaults_medium():
    bad_shot = json.dumps([
        {"narration": "n", "visual": "v", "shot_type": "panorama",
         "characters_in": [], "source_span": "s"},
    ], ensure_ascii=False)
    llm = _fake_llm(bad_shot)
    panelizer = Panelizer(llm)
    panels = panelizer.panelize("正文", NarrationMode.CONDENSE)
    assert panels[0].shot_type == ShotType.MEDIUM


def test_panelize_missing_optional_fields():
    minimal = json.dumps([{"narration": "n", "visual": "v"}], ensure_ascii=False)
    llm = _fake_llm(minimal)
    panelizer = Panelizer(llm)
    panels = panelizer.panelize("正文", NarrationMode.CONDENSE)
    assert panels[0].characters_in == []
    assert panels[0].source_span == ""
    assert panels[0].shot_type == ShotType.MEDIUM


def test_narration_mode_changes_system_prompt():
    llm = _fake_llm(_GOOD_JSON)
    panelizer = Panelizer(llm)
    panelizer.panelize("正文", NarrationMode.REWRITE)
    sys_msg = llm.chat.call_args.kwargs["messages"][0]["content"]
    assert "重写" in sys_msg
```

- [ ] **步骤 2：运行测试验证失败**

运行：`python -m pytest tests/comic/test_panelizer.py -v`
预期：FAIL，`ModuleNotFoundError: No module named 'src.comic.panelizer'`

- [ ] **步骤 3：编写最少实现代码**

创建 `src/comic/panelizer.py`：

```python
"""小说原文 → 漫画分镜脚本。"""
from __future__ import annotations

import logging

from src.comic.models import ComicPanel, NarrationMode, ShotType
from src.novel.utils.json_extract import extract_json_array

log = logging.getLogger("comic")

_NARRATION_RULES = {
    NarrationMode.REWRITE: (
        "【旁白模式：解说重写】将原文重写为凝练的解说词，信息密度高、"
        "口语化、适合短视频引流。可自由改写措辞。"
    ),
    NarrationMode.CONDENSE: (
        "【旁白模式：原文精编】只做删减合并，保留原文字句和金句，"
        "删掉冗余的环境/心理描写和『他说道』这类叙述标签。不要改写措辞，"
        "输出的仍是原文的字句，只是去掉水分。"
    ),
    NarrationMode.VERBATIM: (
        "【旁白模式：原文直念】narration 必须是原文的连续片段，一字不改。"
    ),
}

_SYSTEM_TMPL = """\
你是漫画分镜师。把下面的小说原文切分成若干"分镜格"，输出 JSON 数组。

切分原则：
1. 每格对应一个画面能承载的信息量，避免一格塞太多动作
2. 景别要有变化（远景交代场景、特写给情绪），不要全用中景

{narration_rule}

每格输出字段：
- narration: 该格旁白（按上面的旁白模式处理）
- visual: 中文画面描述（含角色性别/外观/动作/场景，用于生图）
- shot_type: 景别，取值 wide/medium/close/closeup 之一
- characters_in: 本格出场的角色名数组（无则空数组）
- source_span: 该格对应的原文片段（用于回溯）

只输出 JSON 数组，不要任何解释、不要 markdown 代码块。
"""


class Panelizer:
    """原文 → 分镜列表。"""

    def __init__(self, llm) -> None:
        self._llm = llm

    def panelize(
        self, source_text: str, narration_mode: NarrationMode,
    ) -> list[ComicPanel]:
        """把原文切分为分镜列表。空原文返回空列表。"""
        if not source_text or not source_text.strip():
            return []

        system = _SYSTEM_TMPL.format(
            narration_rule=_NARRATION_RULES[narration_mode],
        )
        messages = [
            {"role": "system", "content": system},
            {"role": "user", "content": source_text},
        ]

        last_err: Exception | None = None
        for attempt in range(2):  # 首次 + 一次重试
            resp = self._llm.chat(
                messages=messages, temperature=0.6, json_mode=True,
            )
            arr = extract_json_array(resp.content)
            if arr:
                try:
                    return self._build_panels(arr)
                except Exception as exc:  # noqa: BLE001
                    last_err = exc
                    log.warning("分镜构建失败（第%d次）：%s", attempt + 1, exc)
            else:
                log.warning("分镜 JSON 解析失败（第%d次）", attempt + 1)

        raise ValueError(f"分镜解析失败：LLM 未返回有效 JSON 数组。{last_err or ''}")

    @staticmethod
    def _build_panels(arr: list) -> list[ComicPanel]:
        panels: list[ComicPanel] = []
        valid_shots = {s.value for s in ShotType}
        for i, item in enumerate(arr, start=1):
            if not isinstance(item, dict):
                continue
            shot = item.get("shot_type", "medium")
            if shot not in valid_shots:
                shot = ShotType.MEDIUM.value
            chars = item.get("characters_in") or []
            if not isinstance(chars, list):
                chars = []
            panels.append(ComicPanel(
                id=i,
                narration=str(item.get("narration", "")),
                visual=str(item.get("visual", "")),
                source_span=str(item.get("source_span", "")),
                shot_type=ShotType(shot),
                characters_in=[str(c) for c in chars],
            ))
        if not panels:
            raise ValueError("解析出的分镜列表为空")
        return panels
```

- [ ] **步骤 4：运行测试验证通过**

运行：`python -m pytest tests/comic/test_panelizer.py -v`
预期：PASS（7 passed）

- [ ] **步骤 5：Commit**

```bash
git add src/comic/panelizer.py tests/comic/test_panelizer.py
git commit -m "feat(comic): Panelizer 原文→分镜（三档旁白 + 稳健JSON解析）"
```

---

## 任务 5：CharacterDesigner（人设参考图）

**文件：**
- 创建：`src/comic/character_designer.py`
- 测试：`tests/comic/test_character_designer.py`

**说明：** 复用 `src/promptgen/character_tracker.py::CharacterTracker`（`extract_characters(text) -> list[str]`、`get_character_prompt(chars) -> str`）。参考图落盘到 `<refs_dir>/<name>.png`。生成失败该角色降级为纯文字锚点（`ref_image_path=""`），不阻断。

- [ ] **步骤 1：编写失败的测试**

创建 `tests/comic/test_character_designer.py`：

```python
"""CharacterDesigner 测试（mock imagegen + character_tracker）。"""
from pathlib import Path
from unittest.mock import MagicMock

from PIL import Image

from src.comic.character_designer import CharacterDesigner


def _img_gen_ok():
    gen = MagicMock()
    gen.generate.return_value = Image.new("RGB", (8, 8))
    return gen


def test_design_creates_ref_images(tmp_path):
    tracker = MagicMock()
    tracker.extract_characters.return_value = ["张三", "李四"]
    tracker.get_character_prompt.side_effect = lambda chars: f"anchor:{chars[0]}"
    gen = _img_gen_ok()

    designer = CharacterDesigner(image_gen=gen, tracker=tracker)
    refs = designer.design("原文……", tmp_path)

    assert len(refs) == 2
    names = {r.name for r in refs}
    assert names == {"张三", "李四"}
    for r in refs:
        assert Path(r.ref_image_path).exists()
        assert r.prompt_anchor.startswith("anchor:")
    assert gen.generate.call_count == 2


def test_design_cache_hit_skips_regeneration(tmp_path):
    tracker = MagicMock()
    tracker.extract_characters.return_value = ["张三"]
    tracker.get_character_prompt.side_effect = lambda chars: "anchor"
    gen = _img_gen_ok()

    # 预置缓存文件
    (tmp_path).mkdir(exist_ok=True)
    Image.new("RGB", (8, 8)).save(tmp_path / "张三.png")

    designer = CharacterDesigner(image_gen=gen, tracker=tracker)
    refs = designer.design("原文", tmp_path)

    assert len(refs) == 1
    assert refs[0].ref_image_path == str(tmp_path / "张三.png")
    gen.generate.assert_not_called()  # 缓存命中不重新生成


def test_design_generation_failure_degrades_to_anchor(tmp_path):
    tracker = MagicMock()
    tracker.extract_characters.return_value = ["张三"]
    tracker.get_character_prompt.side_effect = lambda chars: "anchor"
    gen = MagicMock()
    gen.generate.side_effect = RuntimeError("API down")

    designer = CharacterDesigner(image_gen=gen, tracker=tracker)
    refs = designer.design("原文", tmp_path)

    assert len(refs) == 1
    assert refs[0].name == "张三"
    assert refs[0].prompt_anchor == "anchor"
    assert refs[0].ref_image_path == ""  # 生成失败 → 无参考图


def test_design_no_characters_returns_empty(tmp_path):
    tracker = MagicMock()
    tracker.extract_characters.return_value = []
    gen = _img_gen_ok()

    designer = CharacterDesigner(image_gen=gen, tracker=tracker)
    refs = designer.design("原文", tmp_path)

    assert refs == []
    gen.generate.assert_not_called()
```

- [ ] **步骤 2：运行测试验证失败**

运行：`python -m pytest tests/comic/test_character_designer.py -v`
预期：FAIL，`ModuleNotFoundError: No module named 'src.comic.character_designer'`

- [ ] **步骤 3：编写最少实现代码**

创建 `src/comic/character_designer.py`：

```python
"""角色人设参考图生成与缓存。"""
from __future__ import annotations

import logging
from pathlib import Path

from src.comic.models import CharacterRef

log = logging.getLogger("comic")

_REF_PROMPT_TMPL = (
    "character reference sheet, full body, front view, neutral pose, "
    "clean simple background, {anchor}, highly detailed, consistent design"
)


class CharacterDesigner:
    """从原文提取角色并生成人设参考图（带缓存）。"""

    def __init__(self, image_gen, tracker=None) -> None:
        """
        Args:
            image_gen: ImageGenerator 实例。
            tracker: CharacterTracker 实例；None 时自动创建。
        """
        self._image_gen = image_gen
        if tracker is None:
            from src.promptgen.character_tracker import CharacterTracker
            tracker = CharacterTracker()
        self._tracker = tracker

    def design(self, source_text: str, refs_dir: Path) -> list[CharacterRef]:
        """提取角色 → 生成/复用参考图。返回 CharacterRef 列表。"""
        refs_dir = Path(refs_dir)
        refs_dir.mkdir(parents=True, exist_ok=True)

        names = self._tracker.extract_characters(source_text)
        if not names:
            return []

        results: list[CharacterRef] = []
        for name in names:
            anchor = self._tracker.get_character_prompt([name])
            ref_path = refs_dir / f"{name}.png"

            # 缓存命中
            if ref_path.exists():
                results.append(CharacterRef(
                    name=name, prompt_anchor=anchor,
                    ref_image_path=str(ref_path),
                ))
                continue

            # 生成人设立绘
            try:
                prompt = _REF_PROMPT_TMPL.format(anchor=anchor or f"{name}")
                image = self._image_gen.generate(prompt)
                image.save(str(ref_path))
                results.append(CharacterRef(
                    name=name, prompt_anchor=anchor,
                    ref_image_path=str(ref_path),
                ))
            except Exception as exc:  # noqa: BLE001
                log.warning("角色 %s 参考图生成失败，降级文字锚点：%s", name, exc)
                results.append(CharacterRef(
                    name=name, prompt_anchor=anchor, ref_image_path="",
                ))

        return results
```

- [ ] **步骤 4：运行测试验证通过**

运行：`python -m pytest tests/comic/test_character_designer.py -v`
预期：PASS（4 passed）

- [ ] **步骤 5：Commit**

```bash
git add src/comic/character_designer.py tests/comic/test_character_designer.py
git commit -m "feat(comic): CharacterDesigner 人设参考图生成 + 缓存 + 失败降级"
```

---

## 任务 6：ComicPipeline（编排）

**文件：**
- 创建：`src/comic/pipeline.py`
- 测试：`tests/comic/test_pipeline.py`

**说明：** 编排 panelizer → character_designer → 配音 → 画面（注入参考图）→ 合成。配音用 `TTSEngine(config).synthesize(text, path)` + `SubtitleGenerator().generate_srt(boundaries, text, path)`；合成用 `VideoAssembler(config, run_dir).assemble(images, audio_srt, output_path)`。画面用 `image_gen.generate_with_refs(prompt, refs)`。`dry_run=True` 只出分镜脚本不生图/配音/合成。

- [ ] **步骤 1：编写失败的测试**

创建 `tests/comic/test_pipeline.py`：

```python
"""ComicPipeline 测试（mock 全链外部依赖）。"""
from pathlib import Path
from unittest.mock import MagicMock, patch

import pytest
from PIL import Image

from src.comic.models import ComicMode, ComicPanel, NarrationMode
from src.comic.pipeline import ComicPipeline


def _panels():
    return [
        ComicPanel(id=1, narration="他推开门", visual="男人推门",
                   shot_type="medium", characters_in=["张三"]),
        ComicPanel(id=2, narration="屋里空无一人", visual="空房间",
                   shot_type="wide", characters_in=[]),
    ]


def _make_pipeline(tmp_path, config=None):
    return ComicPipeline(
        config=config or {"llm": {}, "imagegen": {"backend": "openai"},
                          "tts": {}, "video": {}},
        workspace=tmp_path,
    )


def test_dry_run_only_produces_script(tmp_path):
    pipe = _make_pipeline(tmp_path)
    with patch.object(pipe, "_get_llm", return_value=MagicMock()), \
         patch("src.comic.pipeline.Panelizer") as MP:
        MP.return_value.panelize.return_value = _panels()
        result = pipe.run("正文内容", mode=ComicMode.CHAPTER,
                          narration_mode=NarrationMode.CONDENSE, dry_run=True)

    assert result["dry_run"] is True
    assert len(result["panels"]) == 2
    assert "video_path" not in result or result["video_path"] is None
    assert Path(result["script_path"]).exists()


def test_full_run_generates_video(tmp_path):
    pipe = _make_pipeline(tmp_path)
    img_gen = MagicMock()
    img_gen.generate_with_refs.return_value = Image.new("RGB", (8, 8))
    img_gen.generate.return_value = Image.new("RGB", (8, 8))

    with patch.object(pipe, "_get_llm", return_value=MagicMock()), \
         patch("src.comic.pipeline.Panelizer") as MP, \
         patch("src.comic.pipeline.CharacterDesigner") as MCD, \
         patch("src.comic.pipeline.create_image_generator", return_value=img_gen), \
         patch("src.comic.pipeline.TTSEngine") as MT, \
         patch("src.comic.pipeline.SubtitleGenerator") as MS, \
         patch("src.comic.pipeline.VideoAssembler") as MV:
        MP.return_value.panelize.return_value = _panels()
        MCD.return_value.design.return_value = []
        MT.return_value.synthesize.side_effect = \
            lambda text, path: (Path(path), [{"offset": 0, "duration": 1, "text": text}])
        MS.return_value.generate_srt.side_effect = lambda b, t, p, **k: Path(p)
        MV.return_value.assemble.return_value = tmp_path / "out.mp4"

        result = pipe.run("正文", mode=ComicMode.CHAPTER,
                          narration_mode=NarrationMode.CONDENSE, dry_run=False)

    assert result["video_path"] == str(tmp_path / "out.mp4")
    assert len(result["panels"]) == 2
    # 画面走 generate_with_refs
    assert img_gen.generate_with_refs.called


def test_ref_images_injected_by_characters_in(tmp_path):
    """panel.characters_in 里的角色 → 对应参考图喂给 generate_with_refs。"""
    pipe = _make_pipeline(tmp_path)
    img_gen = MagicMock()
    img_gen.generate_with_refs.return_value = Image.new("RGB", (8, 8))
    ref_png = tmp_path / "张三.png"
    Image.new("RGB", (8, 8)).save(ref_png)

    from src.comic.models import CharacterRef
    with patch.object(pipe, "_get_llm", return_value=MagicMock()), \
         patch("src.comic.pipeline.Panelizer") as MP, \
         patch("src.comic.pipeline.CharacterDesigner") as MCD, \
         patch("src.comic.pipeline.create_image_generator", return_value=img_gen), \
         patch("src.comic.pipeline.TTSEngine") as MT, \
         patch("src.comic.pipeline.SubtitleGenerator") as MS, \
         patch("src.comic.pipeline.VideoAssembler") as MV:
        MP.return_value.panelize.return_value = [
            ComicPanel(id=1, narration="n", visual="v", characters_in=["张三"]),
        ]
        MCD.return_value.design.return_value = [
            CharacterRef(name="张三", prompt_anchor="a", ref_image_path=str(ref_png)),
        ]
        MT.return_value.synthesize.side_effect = lambda text, path: (Path(path), [])
        MS.return_value.generate_srt.side_effect = lambda b, t, p, **k: Path(p)
        MV.return_value.assemble.return_value = tmp_path / "out.mp4"

        pipe.run("正文", mode=ComicMode.CHAPTER,
                 narration_mode=NarrationMode.CONDENSE, dry_run=False)

    # 检查 generate_with_refs 收到了张三的参考图
    _, kwargs = img_gen.generate_with_refs.call_args
    refs_arg = kwargs.get("reference_images") or img_gen.generate_with_refs.call_args[0][1]
    assert any(Path(str(r)).name == "张三.png" for r in refs_arg)


def test_empty_panels_raises(tmp_path):
    pipe = _make_pipeline(tmp_path)
    with patch.object(pipe, "_get_llm", return_value=MagicMock()), \
         patch("src.comic.pipeline.Panelizer") as MP:
        MP.return_value.panelize.return_value = []
        with pytest.raises(RuntimeError, match="分镜为空"):
            pipe.run("正文", dry_run=True)


def test_all_visuals_fail_raises_on_assemble(tmp_path):
    """所有格生图失败 → 无素材 → raise RuntimeError。"""
    pipe = _make_pipeline(tmp_path)
    img_gen = MagicMock()
    img_gen.generate_with_refs.side_effect = RuntimeError("gen fail")

    with patch.object(pipe, "_get_llm", return_value=MagicMock()), \
         patch("src.comic.pipeline.Panelizer") as MP, \
         patch("src.comic.pipeline.CharacterDesigner") as MCD, \
         patch("src.comic.pipeline.create_image_generator", return_value=img_gen), \
         patch("src.comic.pipeline.TTSEngine") as MT, \
         patch("src.comic.pipeline.SubtitleGenerator") as MS:
        MP.return_value.panelize.return_value = _panels()
        MCD.return_value.design.return_value = []
        MT.return_value.synthesize.side_effect = lambda text, path: (Path(path), [])
        MS.return_value.generate_srt.side_effect = lambda b, t, p, **k: Path(p)
        with pytest.raises(RuntimeError, match="没有可用素材"):
            pipe.run("正文", dry_run=False)
```

- [ ] **步骤 2：运行测试验证失败**

运行：`python -m pytest tests/comic/test_pipeline.py -v`
预期：FAIL，`ModuleNotFoundError: No module named 'src.comic.pipeline'`

- [ ] **步骤 3：编写最少实现代码**

创建 `src/comic/pipeline.py`：

```python
"""漫画工作流编排：原文 → 分镜 → 画面 → 配音 → 合成。"""
from __future__ import annotations

import logging
import re
import uuid
from pathlib import Path
from typing import Any

from src.comic.character_designer import CharacterDesigner
from src.comic.models import ComicMode, ComicProject, NarrationMode
from src.comic.panelizer import Panelizer
from src.imagegen.image_generator import create_image_generator
from src.tts.subtitle_generator import SubtitleGenerator
from src.tts.tts_engine import TTSEngine
from src.video.video_assembler import VideoAssembler

log = logging.getLogger("comic")


class ComicPipeline:
    """有声漫画视频流水线。"""

    def __init__(
        self,
        config_path: Path | str | None = None,
        workspace: Path | str | None = None,
        config: dict | None = None,
    ) -> None:
        if config is not None:
            self.config = config
        else:
            from src.config_manager import load_config
            self.config = load_config(config_path)
        self.workspace = Path(workspace or "workspace/comics")
        self.workspace.mkdir(parents=True, exist_ok=True)
        self._llm_cached = None

    def _get_llm(self):
        if self._llm_cached is None:
            from src.llm.llm_client import create_llm_client
            self._llm_cached = create_llm_client(self.config.get("llm", {}))
        return self._llm_cached

    def run(
        self,
        source_text: str,
        mode: ComicMode = ComicMode.CHAPTER,
        narration_mode: NarrationMode = NarrationMode.CONDENSE,
        dry_run: bool = False,
    ) -> dict[str, Any]:
        """完整流程。dry_run=True 时只出分镜脚本。"""
        run_id = uuid.uuid4().hex[:8]
        run_dir = self.workspace / f"comic_{run_id}"
        run_dir.mkdir(parents=True, exist_ok=True)

        llm = self._get_llm()

        # === 分镜 ===
        panels = Panelizer(llm).panelize(source_text, narration_mode)
        if not panels:
            raise RuntimeError("分镜为空：原文无法切分或 LLM 返回空。")

        project = ComicProject(
            project_id=run_id, source_text=source_text,
            mode=mode, narration_mode=narration_mode, panels=panels,
        )

        # 保存分镜脚本
        script_path = run_dir / "comic_script.json"
        script_path.write_text(
            project.model_dump_json(indent=2), encoding="utf-8",
        )

        if dry_run:
            est = len(panels)
            log.info("dry-run：%d 格分镜，预估生图 %d 张", len(panels), est)
            return {
                "dry_run": True,
                "run_dir": str(run_dir),
                "script_path": str(script_path),
                "panels": [p.model_dump() for p in panels],
                "estimated_images": est,
                "video_path": None,
            }

        # === 人设参考图 ===
        refs_dir = run_dir / "refs"
        char_refs = CharacterDesigner(
            create_image_generator(self.config.get("imagegen", {})),
        ).design(source_text, refs_dir)
        project.character_bible = char_refs
        ref_map = {r.name: r.ref_image_path for r in char_refs if r.ref_image_path}

        # === 配音 ===
        self._generate_voices(project, run_dir)

        # === 画面（注入参考图）===
        self._generate_visuals(project, run_dir, ref_map)

        # === 合成 ===
        video_path = self._assemble(project, run_dir, run_id)

        # 更新脚本
        script_path.write_text(
            project.model_dump_json(indent=2), encoding="utf-8",
        )

        return {
            "dry_run": False,
            "run_dir": str(run_dir),
            "script_path": str(script_path),
            "panels": [p.model_dump() for p in project.panels],
            "video_path": str(video_path),
        }

    def _generate_voices(self, project: ComicProject, run_dir: Path) -> None:
        tts_config = self.config.get("tts", {})
        sub_gen = SubtitleGenerator()
        for panel in project.panels:
            if not panel.narration:
                continue
            engine = TTSEngine(dict(tts_config))
            audio_path = run_dir / f"audio_{panel.id:03d}.mp3"
            srt_path = run_dir / f"sub_{panel.id:03d}.srt"
            try:
                audio_file, boundaries = engine.synthesize(
                    panel.narration, audio_path,
                )
                srt_file = sub_gen.generate_srt(
                    boundaries, panel.narration, srt_path,
                )
                panel.audio_path = str(audio_file)
                panel.srt_path = str(srt_file)
            except Exception as exc:  # noqa: BLE001
                log.error("配音失败 panel %d：%s", panel.id, exc)

    def _generate_visuals(
        self, project: ComicProject, run_dir: Path, ref_map: dict[str, str],
    ) -> None:
        image_gen = create_image_generator(self.config.get("imagegen", {}))
        for panel in project.panels:
            prompt = self._build_image_prompt(panel, project.style_tags)
            panel.image_prompt = prompt
            refs = [
                Path(ref_map[name]) for name in panel.characters_in
                if name in ref_map
            ]
            try:
                image = image_gen.generate_with_refs(
                    prompt, reference_images=refs or None,
                )
                image_path = run_dir / f"img_{panel.id:03d}.png"
                image.save(str(image_path))
                panel.asset_path = str(image_path)
            except Exception as exc:  # noqa: BLE001
                log.error("画面失败 panel %d：%s", panel.id, exc)
                panel.asset_path = ""

    @staticmethod
    def _build_image_prompt(panel, style_tags: str) -> str:
        shot_map = {
            "wide": "wide establishing shot",
            "medium": "medium shot",
            "close": "close shot",
            "closeup": "extreme close-up",
        }
        parts = [panel.visual, shot_map.get(panel.shot_type.value, "medium shot")]
        if style_tags:
            parts.append(style_tags)
        parts.append("highly detailed, cinematic lighting, 4K")
        return ", ".join(p for p in parts if p)

    def _assemble(
        self, project: ComicProject, run_dir: Path, run_id: str,
    ) -> Path:
        video_config = self.config.get("video") or {
            "resolution": [1080, 1920], "fps": 30, "codec": "libx265",
        }
        assembler = VideoAssembler(video_config, run_dir)

        images: list[Path] = []
        audio_srt: list[dict] = []
        for panel in project.panels:
            if not panel.asset_path or not panel.audio_path:
                log.warning("panel %d 缺素材或配音，跳过", panel.id)
                continue
            images.append(Path(panel.asset_path))
            audio_srt.append({
                "audio": Path(panel.audio_path),
                "srt": Path(panel.srt_path) if panel.srt_path else None,
            })

        if not images:
            raise RuntimeError("没有可用素材，无法合成视频")

        safe = re.sub(r"[^\w一-鿿-]", "_", f"comic_{run_id}")[:50]
        output_path = run_dir / f"{safe}.mp4"
        return assembler.assemble(
            images=images, audio_srt=audio_srt, output_path=output_path,
        )
```

- [ ] **步骤 4：运行测试验证通过**

运行：`python -m pytest tests/comic/test_pipeline.py -v`
预期：PASS（5 passed）

- [ ] **步骤 5：Commit**

```bash
git add src/comic/pipeline.py tests/comic/test_pipeline.py
git commit -m "feat(comic): ComicPipeline 编排（分镜/参考图/配音/画面/合成 + dry-run）"
```

---

## 任务 7：CLI 入口

**文件：**
- 修改：`main.py`（新增 `comic` 命令组）
- 测试：`tests/comic/test_cli.py`

**说明：** 用 Click `CliRunner` 测试，mock `ComicPipeline.run`。`comic adapt` 读文件走 chapter 模式；`comic hook` 走 hook 模式。参照 `main.py` 现有 `@cli.group()` + `@novel.command()` 模式。

- [ ] **步骤 1：编写失败的测试**

创建 `tests/comic/test_cli.py`：

```python
"""comic CLI 测试（CliRunner + mock pipeline）。"""
from unittest.mock import MagicMock, patch

from click.testing import CliRunner

from main import cli


def test_comic_adapt_invokes_pipeline(tmp_path):
    src = tmp_path / "ch1.txt"
    src.write_text("第一章正文内容", encoding="utf-8")

    with patch("main.ComicPipeline") as MP:
        MP.return_value.run.return_value = {
            "video_path": str(tmp_path / "out.mp4"),
            "panels": [{"id": 1}],
            "run_dir": str(tmp_path),
        }
        runner = CliRunner()
        result = runner.invoke(cli, ["comic", "adapt", str(src)])

    assert result.exit_code == 0, result.output
    MP.return_value.run.assert_called_once()
    kwargs = MP.return_value.run.call_args.kwargs
    assert kwargs["narration_mode"].value == "condense"  # 默认精编


def test_comic_adapt_narration_option(tmp_path):
    src = tmp_path / "ch1.txt"
    src.write_text("正文", encoding="utf-8")
    with patch("main.ComicPipeline") as MP:
        MP.return_value.run.return_value = {
            "video_path": None, "panels": [], "run_dir": str(tmp_path),
        }
        runner = CliRunner()
        result = runner.invoke(
            cli, ["comic", "adapt", str(src), "--narration", "verbatim"],
        )
    assert result.exit_code == 0, result.output
    assert MP.return_value.run.call_args.kwargs["narration_mode"].value == "verbatim"


def test_comic_adapt_dry_run(tmp_path):
    src = tmp_path / "ch1.txt"
    src.write_text("正文", encoding="utf-8")
    with patch("main.ComicPipeline") as MP:
        MP.return_value.run.return_value = {
            "dry_run": True, "panels": [{"id": 1}, {"id": 2}],
            "script_path": str(tmp_path / "s.json"), "video_path": None,
            "run_dir": str(tmp_path),
        }
        runner = CliRunner()
        result = runner.invoke(cli, ["comic", "adapt", str(src), "--dry-run"])
    assert result.exit_code == 0, result.output
    assert MP.return_value.run.call_args.kwargs["dry_run"] is True


def test_comic_hook_mode(tmp_path):
    src = tmp_path / "ch1.txt"
    src.write_text("正文", encoding="utf-8")
    with patch("main.ComicPipeline") as MP:
        MP.return_value.run.return_value = {
            "video_path": str(tmp_path / "hook.mp4"), "panels": [],
            "run_dir": str(tmp_path),
        }
        runner = CliRunner()
        result = runner.invoke(cli, ["comic", "hook", str(src)])
    assert result.exit_code == 0, result.output
    kwargs = MP.return_value.run.call_args.kwargs
    assert kwargs["mode"].value == "hook"
    # hook 默认走解说重写
    assert kwargs["narration_mode"].value == "rewrite"


def test_comic_adapt_missing_file():
    runner = CliRunner()
    result = runner.invoke(cli, ["comic", "adapt", "nonexistent.txt"])
    assert result.exit_code != 0
```

- [ ] **步骤 2：运行测试验证失败**

运行：`python -m pytest tests/comic/test_cli.py -v`
预期：FAIL，`ImportError: cannot import name 'ComicPipeline' from 'main'` 或 `No such command 'comic'`

- [ ] **步骤 3：编写最少实现代码**

在 `main.py` 顶部（其他 import 处，避免重依赖，用函数内导入更保险，但 `ComicPipeline` 需在 `main` 命名空间供测试 patch）加入模块级导入。在 `main.py` 末尾 `if __name__` 之前新增：

```python
from src.comic.pipeline import ComicPipeline
from src.comic.models import ComicMode, NarrationMode


@cli.group()
def comic():
    """有声漫画视频制作（小说 → 分镜 → 配音 → 合成）。"""
    pass


@comic.command("adapt")
@click.argument("input_file", type=click.Path(exists=True))
@click.option("--config", "-c", type=click.Path(), default=None, help="配置文件路径")
@click.option("--workspace", "-w", type=click.Path(), default=None, help="工作目录")
@click.option("--narration", type=click.Choice(["rewrite", "condense", "verbatim"]),
              default="condense", help="旁白模式（默认精编 condense）")
@click.option("--dry-run", is_flag=True, help="只出分镜脚本，不生图/配音/合成")
def comic_adapt(input_file, config, workspace, narration, dry_run):
    """整章改编为有声漫画视频。"""
    text = Path(input_file).read_text(encoding="utf-8")
    pipe = ComicPipeline(config_path=config, workspace=workspace)
    result = pipe.run(
        text,
        mode=ComicMode.CHAPTER,
        narration_mode=NarrationMode(narration),
        dry_run=dry_run,
    )
    if result.get("dry_run"):
        click.echo(f"✅ 分镜脚本已生成：{result['script_path']}（{len(result['panels'])} 格）")
    else:
        click.echo(f"✅ 漫画视频已生成：{result['video_path']}")


@comic.command("hook")
@click.argument("input_file", type=click.Path(exists=True))
@click.option("--config", "-c", type=click.Path(), default=None, help="配置文件路径")
@click.option("--workspace", "-w", type=click.Path(), default=None, help="工作目录")
@click.option("--narration", type=click.Choice(["rewrite", "condense", "verbatim"]),
              default="rewrite", help="旁白模式（引流默认解说重写 rewrite）")
@click.option("--dry-run", is_flag=True, help="只出分镜脚本")
def comic_hook(input_file, config, workspace, narration, dry_run):
    """从原文提炼引流片段（默认解说重写）。"""
    text = Path(input_file).read_text(encoding="utf-8")
    pipe = ComicPipeline(config_path=config, workspace=workspace)
    result = pipe.run(
        text,
        mode=ComicMode.HOOK,
        narration_mode=NarrationMode(narration),
        dry_run=dry_run,
    )
    if result.get("dry_run"):
        click.echo(f"✅ 引流分镜已生成：{result['script_path']}（{len(result['panels'])} 格）")
    else:
        click.echo(f"✅ 引流片段已生成：{result['video_path']}")
```

确认 `main.py` 顶部已 `import click` 和 `from pathlib import Path`（现有文件应已有；若无则补上）。

- [ ] **步骤 4：运行测试验证通过**

运行：`python -m pytest tests/comic/test_cli.py -v`
预期：PASS（5 passed）

- [ ] **步骤 5：Commit**

```bash
git add main.py tests/comic/test_cli.py
git commit -m "feat(comic): CLI comic adapt/hook 命令组"
```

---

## 任务 8：全量回归 + 配置样例

**文件：**
- 修改：`config.yaml`（新增 comic 段 + openai imagegen 样例，注释形式）
- 测试：运行完整 comic 测试套件 + 相邻回归

- [ ] **步骤 1：运行 comic 全量测试**

运行：`python -m pytest tests/comic/ -v`
预期：全部 PASS（models 7 + refs 2 + openai 7 + panelizer 7 + designer 4 + pipeline 5 + cli 5 = 37 passed）

- [ ] **步骤 2：运行相邻回归确认无破坏**

运行：`python -m pytest tests/test_media_defensive.py tests/test_scriptplan.py -v`
预期：PASS（generate_with_refs 是纯新增方法，现有生图/脚本流程不受影响）

- [ ] **步骤 3：在 config.yaml 补 comic 配置样例**

在 `config.yaml` 末尾追加（注释掉，作为文档）：

```yaml
# ── 有声漫画视频（comic 命令组）──
comic:
  narration_mode: condense       # rewrite（解说重写）/ condense（原文精编，默认）/ verbatim（原文直念）
  style_tags: "anime"            # 全片风格

# 漫画角色一致性需要支持参考图的生图后端（OpenAI 协议）
# imagegen:
#   backend: openai
#   base_url: https://your-endpoint/v1   # gpt-image / gemini / 豆包 / 本地私有模型
#   model: gpt-image-1
#   # api_key 走环境变量 OPENAI_API_KEY
```

- [ ] **步骤 4：Commit**

```bash
git add config.yaml
git commit -m "docs(comic): config.yaml 补 comic 配置样例"
```

---

## 自检记录

**1. 规格覆盖度**
- 数据模型（规格 §3）→ 任务 1 ✅
- 生图基类扩展（§5.1）→ 任务 2 ✅
- OpenAI 后端（§5.2）→ 任务 3 ✅
- panelizer 三档旁白（§4.1）→ 任务 4 ✅
- character_designer 参考图（§4.2）→ 任务 5 ✅
- ComicPipeline 编排 + hook 依赖（§4.3）→ 任务 6（hook 依赖正片：CLI 层 hook 独立跑，正片复用留待后续增强，MVP 先跑通独立 hook）✅
- 错误处理降级（§6）→ 分散在任务 3/4/5/6 的失败路径测试 ✅
- 测试（§7）→ 每任务 TDD ✅
- CLI（§8）→ 任务 7 ✅
- 配置（§9）→ 任务 8 ✅
- 成本/dry-run（§10）→ 任务 6 dry_run + 任务 8 配置 ✅

**2. 占位符扫描**：无 TODO/待定，每个代码步骤含完整代码 ✅

**3. 类型一致性**：
- `ComicPanel.shot_type` 为 `ShotType` 枚举，pipeline `_build_image_prompt` 用 `.value` 访问一致 ✅
- `generate_with_refs(prompt, reference_images)` 签名在任务 2 定义、任务 3 覆盖、任务 6 调用一致 ✅
- `Panelizer(llm).panelize(text, mode)` 定义（任务 4）与调用（任务 6）一致 ✅
- `CharacterDesigner(image_gen, tracker).design(text, refs_dir)` 定义（任务 5）与调用（任务 6，只传 image_gen）一致 ✅
- `ComicPipeline.run(source_text, mode, narration_mode, dry_run)` 定义（任务 6）与 CLI 调用（任务 7）一致 ✅

**已知偏差（记录）**：规格 §4.3 的 "hook 先跑正片复用参考图" 在 MVP 中简化为 hook 独立现建参考图（CharacterDesigner 每次自建）。完整的跨 run 参考图复用留作后续增强，不影响本轮可交付性。
