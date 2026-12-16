> [中文](../../notes/2026-04-22-Obsidian%20Wiki%20%E8%AE%BE%E7%BD%AE%E6%95%99%E7%A8%8B.html) · English

# 2026-04-22 · Obsidian wiki setup

> **Operating notes for Claude**
>
> This document is an install guide you can carry out. You (Claude) walk the user from nothing to a working setup.
> Use it with [Automating the wiki](./2026-04-22-wiki-automation.md). The Chinese original lives beside that English note, at [Wiki自动化处理设置教程](../../notes/2026-04-22-Wiki自动化处理设置教程.md). The two documents together cover every step.
>
> **Before you start, ask the user these three questions:**
> 1. Is the operating system macOS or Windows? (This tutorial is written for macOS. On Windows, some paths change.)
> 2. Where should the Obsidian vault live? (iCloud / local Documents / somewhere else)
> 3. Which Ollama model should be used? (Run `ollama list` to see what is already downloaded.)

---

## 1. How the system fits together

Three pieces:

```
Obsidian (the vault)
  └── Clippings/      ← Web Clipper saves articles here
  └── RAW/            ← processed articles are archived here
  └── Claude/         ← the wiki, a second brain
        ├── 学习日志   ← a timeline index of every article
        ├── 提示词模板库
        ├── Skills库
        └── 知识库-xxx  ← deeper notes, one file per theme

clipping_watcher.py (the processing script)
  └── watches Clippings/ → calls Ollama → writes into the wiki → moves the file to RAW/

Ollama (a local model)
  └── classifies and drafts the notes, entirely on this machine, so nothing is sent out
```

**The workflow:** click Web Clipper in the browser → wait a few minutes → open Obsidian and the article is already filed in the wiki.

---

## 2. Software to install first

| Software | What it is for | Where to get it |
|------|------|---------|
| Obsidian | The vault itself | [obsidian.md](https://obsidian.md) |
| Obsidian Web Clipper | Save an article from the browser | Search "Obsidian Web Clipper" in the Chrome Web Store |
| Ollama | Run a model locally | [ollama.com](https://ollama.com) |
| Python 3.9+ | Run the automation script | Included with macOS, or [python.org](https://python.org) |

---

## 3. Step 1: install the software

### 3.1 Install Obsidian

1. Download and install Obsidian
2. Open it and choose "Create new vault"
3. Suggested vault name: `Obsidian`
4. Location, depending on what the user chose:

**iCloud sync (recommended if more than one device should see the vault):**

- Choose: `iCloud Drive` → create a folder named `Obsidian`
- The path on disk: `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/`

**Local storage:**

- Choose: `~/Documents/Obsidian/`
- The path on disk: `~/Documents/Obsidian/`

> **Have the user confirm the real vault path.** In Terminal, run:
> ```bash
> find ~/Library/Mobile\ Documents -name "*.md" -maxdepth 4 2>/dev/null | head -3
> # If a path begins with iCloud~md~obsidian, the vault is in iCloud
> ```

### 3.2 Install Ollama and download a model

```bash
# Install Ollama (download the installer from ollama.com, or use brew)
brew install ollama

# Start the Ollama service
ollama serve &

# Download one model. Pick by the machine.
ollama pull gemma4:26b    # recommended: best quality, needs 16GB+ of memory
ollama pull qwen2.5:14b   # alternative: stronger Chinese, needs 8GB+ of memory
ollama pull llama3.2:3b   # light: for a low-spec machine; fast, and the quality is ordinary

# Confirm the model is there
ollama list
```

### 3.3 Install the Python dependencies

```bash
pip3 install watchdog requests python-frontmatter
```

### 3.4 Install Web Clipper

1. In the Chrome or Edge web store, search for "Obsidian Web Clipper"
2. After it installs, click the extension icon → open settings
3. Fill in the vault path and the save folder (see step 4)

---

## 4. Step 2: create the wiki folders

> **Claude does this.** Using the vault path the user confirmed, create the directories below in Terminal.

### 4.1 The folders

Replace `VAULT_ROOT` with the user's real vault root:

```bash
# iCloud example (replace the path if the user's vault is somewhere else)
VAULT_ROOT="$HOME/Library/Mobile Documents/iCloud~md~obsidian/Documents"

mkdir -p "$VAULT_ROOT/Clippings"
mkdir -p "$VAULT_ROOT/RAW"
mkdir -p "$VAULT_ROOT/Claude"

echo "Folders created:"
ls "$VAULT_ROOT"
```

### 4.2 The core wiki files

**Claude creates these files in order. The contents are in the appendix.**

Files to create. The names stay in Chinese; they are the real files in the vault:

| Filename | What it is |
|--------|------|
| `Claude/📅 学习日志.md` | Timeline index. Every article gets a line. |
| `Claude/📚 Wiki 主页.md` | The main navigation |
| `Claude/Wiki操作指南.md` | The working rules for Claude (read at the start of each session) |
| `Claude/提示词模板库.md` | Saved prompts |
| `Claude/🛠 Skills库.md` | Skill packs for AI tools |
| `Claude/知识库-AI工具评估.md` | Deep notes on AI tools |
| `Claude/知识库-AI与教育.md` | AI, cognition, and education |
| `Claude/知识库-编程与工具.md` | Programming and development tools |
| `Claude/知识库-设计系统.md` | UI/UX design |
| `Claude/知识库-GitHub×设计师.md` | GitHub and designers |

---

## 5. Step 3: configure Web Clipper

1. Click the Obsidian Web Clipper icon in the browser
2. Open Settings
3. Fill in:

| Setting | Value |
|--------|---------|
| Vault | The vault name (for example `Obsidian`) |
| Default folder | `Clippings` |
| Default template | Leave the default, or choose the Clippings template |
| File name | `{{title}}` is a good default |

4. Save, then test: on any web page, click Web Clipper → save into Clippings

---

## 6. Step 4: turn on automatic processing

> The full steps are in [Automating the wiki](./2026-04-22-wiki-automation.md). The Chinese original lives beside that English note. Only the key steps are repeated here.

### 6.1 Put the script in place

Save `clipping_watcher.py` into the Claude folder (the full script is in the appendix).

### 6.2 Edit the configuration

Open `clipping_watcher.py`, find the configuration block at the top, and set the real paths:

```python
# Change this to match where the vault lives
VAULT_ROOT = Path.home() / "Library" / "Mobile Documents" / "iCloud~md~obsidian" / "Documents"
# For local storage, uncomment this instead:
# VAULT_ROOT = Path.home() / "Documents" / "Obsidian"

MODEL = "gemma4:26b"   # change to a name that `ollama list` actually shows
TIMEOUT = 180          # if the model is slow, use 300
```

### 6.3 Test it

```bash
python3 "$VAULT_ROOT/Claude/clipping_watcher.py"
```

Success is the line `✅ 监控已启动` (monitoring has started). Save an article with Web Clipper and watch the terminal.

### 6.4 Start it at login

**Replace `your-username` in the paths with the real username (`echo $HOME` prints it):**

```bash
cat > ~/Library/LaunchAgents/com.username.clipping-watcher.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.username.clipping-watcher</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/python3</string>
        <string>/Users/your-username/Library/Mobile Documents/iCloud~md~obsidian/Documents/Claude/clipping_watcher.py</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/Users/your-username/clipping_watcher.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/your-username/clipping_watcher.log</string>
    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin:/opt/homebrew/bin</string>
    </dict>
</dict>
</plist>
EOF

launchctl load ~/Library/LaunchAgents/com.username.clipping-watcher.plist
launchctl list | grep clipping
```

---

## 7. Step 5: use the wiki in Cowork

Each time you open Cowork to work with Claude:

1. Send Claude `Wiki操作指南.md` (or have Claude read that file)
2. Claude then knows the wiki structure and can file any clipping, or any summary of a conversation
3. You do not re-explain the rules every session

**Day to day:**

```
Read an article → save it with one click in Web Clipper
    ↓
Automatic processing (2–5 minutes)
    ↓
Open Obsidian and read the learning log and the knowledge base
    ↓
Want to go further on one piece? Open Cowork and have Claude keep going
```

---

## Appendix A: wiki file templates

> **Instruction for Claude:** create each file from the template below. Confirm the vault root before you write anything.
>
> The filenames stay Chinese, because this is the vault `clipping_watcher.py` writes into. Prose inside the templates is English. Two table headers stay Chinese — `日期` on the learning log, and `主题` on each knowledge-base index — because the script finds those tables by those words. A link target keeps the Chinese filename. Only the visible link text is English.

---

### A1: 📅 学习日志.md

```markdown
# 📅 Learning log

One line per entry. The full note lives in the matching knowledge base, or in its own file.

← [Back to the wiki home](./📚%20Wiki%20主页.md)

---

## Quick navigation

| Where | Link |
|------|------|
| Prompts (copy and use) | [Prompt templates](./提示词模板库.md) |
| Skills (tool extensions) | [Skills library](./🛠%20Skills库.md) |
| AI tool reviews | [Open](./知识库-AI工具评估.md) |
| AI and education | [Open](./知识库-AI与教育.md) |
| Programming and tools | [Open](./知识库-编程与工具.md) |
| Design systems | [Open](./知识库-设计系统.md) |

---

## Log (newest first)

| 日期 | 内容 | 标签 | 位置 |
|------|------|------|------|

---

_Add a new entry on the first row of the log table ↑_
```

---

### A2: 📚 Wiki 主页.md

```markdown
# 📚 Wiki home

Navigation for my personal knowledge base.

---

## Knowledge bases

| Theme | File | What it holds |
|------|------|------|
| AI tool reviews | [Open](./知识库-AI工具评估.md) | Deep notes on AI tools and plugins |
| AI and education | [Open](./知识库-AI与教育.md) | How AI affects thinking and learning |
| Programming and tools | [Open](./知识库-编程与工具.md) | Programming, vibe-coding, development tools |
| Design systems | [Open](./知识库-设计系统.md) | UI/UX design systems |
| GitHub × design | [Open](./知识库-GitHub×设计师.md) | GitHub and design |

---

## Tool libraries

| Tool | File |
|------|------|
| Prompt templates | [Open](./提示词模板库.md) |
| Skills library | [Open](./🛠%20Skills库.md) |

---

## Log

[Learning log](./📅%20学习日志.md) · a timeline index, and the front door to every article
```

---

### A3: Wiki操作指南.md

````markdown
# Wiki operating guide (CLAUDE.md)

> This is the system note for Claude. At the start of a new session, send Claude this file. It can then see the structure and start work, without a fresh explanation.

**Wiki owner:** [your name]
**What it is for:** a record of day-to-day learning done with Claude, for both filing and lookup
**Where it runs:** Obsidian (local) and Cowork (Claude's desktop app), side by side

---

## 1. File structure

```
Claude/
├── Wiki操作指南.md        ← this file; read it at the start of every session
├── 📚 Wiki 主页.md        ← the main navigation
├── 📅 学习日志.md         ← timeline index, one line per entry
├── 提示词模板库.md        ← prompts you can copy and use
├── 🛠 Skills库.md         ← skill packs, looked up by "what I want to do"
│
├── 知识库-AI工具评估.md
├── 知识库-AI与教育.md
├── 知识库-编程与工具.md
├── 知识库-设计系统.md
└── 知识库-GitHub×设计师.md
```

**The Obsidian Clippings folder** (outside the Claude folder):

- Raw saves, not yet processed
- After the script runs, the file gains `processed: true` in its frontmatter and moves into RAW/

---

## 2. How to handle a clipping

Each time the user hands you a clipping file, decide in this order.

### Step 1: how much is it worth?

| Level | Standard | What to do |
|------|------|---------|
| A | A distinct insight, worth a proper note | Write it into the matching knowledge base, and add one line to the learning log |
| B | Useful, and it does not need to be expanded | Add one line to the learning log, with the point |
| C | Repeated, or low value | Add one line to the learning log that says it was archived |

### Step 2: where it belongs

| Kind of content | File it in |
|---------|------|
| A prompt, or a technique for using Claude | 提示词模板库 |
| An AI tool, plugin, or skill pack | Skills库, or 知识库-AI工具评估 |
| Design | 知识库-设计系统, or 知识库-GitHub×设计师 |
| AI and education, cognition, reflection | 知识库-AI与教育 |
| Programming, vibe-coding, development tools | 知识库-编程与工具 |
| None of the above | Create a new knowledge-base file |

### Step 3: write the learning log

Whatever the level, A, B, or C, **add one line to the learning log:**

```
| 日期 | one sentence on the content | #tag | a link to where it went, or 「已存档」 |
```

### Step 4: mark the clipping as processed

Add this to the frontmatter of the original clipping:

```yaml
processed: true
processed_date: YYYY-MM-DD
destination: 知识库-XX / 提示词模板库 / 已存档
```

`知识库-XX` is the knowledge-base file it went to, `提示词模板库` is the prompt library, and `已存档` means archived. Keep those words as written. The script and the log look for them.

---

## 3. Learning-log format

**Each row:**

```
| 日期 | one sentence | #tag | link (optional) |
```

The first cell of the header row stays `日期`. The watcher script finds the table by that word.

**The tag set** (use these exact tags; the gloss is only for you):

`#知识学习` (learning) · `#技术编程` (programming) · `#提示词` (prompts) · `#工作效率` (workflow) · `#写作创作` (writing) · `#设计` (design) · `#AI工具` (AI tools)

---

## 4. Format of a knowledge-base entry

Each knowledge-base file has an index table at the top. A new entry does two things.

**Add a row to the index.** The header row starts with `主题`, which the script searches for:

```
| 主题 | 类型 | 链接或说明 |
```

**The entry itself:**

```markdown
## Entry title <a id="anchor-id"></a>

> date · source (optional)

**In one sentence:** what this is / which problem it solves

**The substance:**
(the points, a table, a code block — keep it short)

**My judgment:**
(worth using? in what situation? what is the limit?)
```

---

## 5. Creating a new knowledge-base file

When a note fits none of the existing files, create one.

**Filename pattern:** `知识库-主题名.md` (the characters `知识库-` stay; replace `主题名` with the theme)

**File structure:**

```markdown
# Knowledge base · theme name

← [Back to the wiki home](./📚%20Wiki%20主页.md)

---

## Article index

| 主题 | 类型 | 链接 |
|------|------|------|

---
```

After you create it, add one row to the knowledge-base table in `📚 Wiki 主页.md`.

---

*Last updated: [date created]*
````

---

### A4: the shared template for a knowledge-base file

Use this for every `知识库-xxx.md` file. Replace "theme name" in the heading. Do not rename the file.

```markdown
# Knowledge base · theme name

← [Back to the wiki home](./📚%20Wiki%20主页.md)

---

## Article index

| 主题 | 类型 | 链接 |
|------|------|------|

---
```

Create these files from that template. The filename is fixed; the heading uses the theme name in the right column:

- `知识库-AI工具评估.md` → theme name: AI tool reviews
- `知识库-AI与教育.md` → theme name: AI and education
- `知识库-编程与工具.md` → theme name: programming and tools
- `知识库-设计系统.md` → theme name: design systems
- `知识库-GitHub×设计师.md` → theme name: GitHub × design

---

### A5: 提示词模板库.md

```markdown
# 📋 Prompt templates

Copy and use. Look up by situation, not by where the prompt came from.

← [Back to the wiki home](./📚%20Wiki%20主页.md)

---

## Quick index

| Category | Jump |
|------|------|
| (fills in as entries are added) | |

---
```

---

### A6: 🛠 Skills库.md

```markdown
# 🛠 Skills library

Skill packs you can call directly. Look them up by "what I want to do."

← [Back to the wiki home](./📚%20Wiki%20主页.md)

---

## Quick index

| I want to… | Jump |
|---------|------|
| (fills in as entries are added) | |

---
```

---

## Appendix B: the full `clipping_watcher.py`

> **Instruction for Claude:** save the code below as `Claude/clipping_watcher.py`, edit the configuration block at the top, and it is ready to run.

The script writes into a Chinese-named vault, so its filenames and prompts stay in Chinese.

````python
#!/usr/bin/env python3
"""
Clipping Auto-Processor
=======================
Watches the Clippings folder. When a new file appears, calls a local Ollama model,
writes the wiki, updates the learning log, sets frontmatter, and moves the file into RAW.

Install:
    pip3 install watchdog requests python-frontmatter
"""

import re
import sys
import json
import time
import shutil
import logging
import threading
import requests
import frontmatter
from datetime import datetime
from pathlib import Path
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler

# ─────────────────────────────────────────────
#  ⚙️  Configuration (you must edit this)
# ─────────────────────────────────────────────

# Obsidian vault root
# iCloud storage:
VAULT_ROOT = Path.home() / "Library" / "Mobile Documents" / "iCloud~md~obsidian" / "Documents"
# Local storage (uncomment if you use it):
# VAULT_ROOT = Path.home() / "Documents" / "Obsidian"

CLIPPINGS_DIR = VAULT_ROOT / "Clippings"
RAW_DIR       = VAULT_ROOT / "RAW"
WIKI_DIR      = VAULT_ROOT / "Claude"

OLLAMA_URL = "http://localhost:11434"
MODEL      = "gemma4:26b"   # ← change to a name that `ollama list` actually shows
TIMEOUT    = 180            # seconds before giving up; use 300 if the model is slow
DEBOUNCE_SECONDS = 3

# ─────────────────────────────────────────────
#  📝  Logging
# ─────────────────────────────────────────────

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    handlers=[
        logging.StreamHandler(sys.stdout),
        logging.FileHandler(Path.home() / "clipping_watcher.log", encoding="utf-8"),
    ],
)
log = logging.getLogger(__name__)

# ─────────────────────────────────────────────
#  🗂  Wiki file paths (add a row when you add a knowledge base)
# ─────────────────────────────────────────────

WIKI_FILES = {
    "学习日志":      WIKI_DIR / "📅 学习日志.md",
    "提示词模板库":  WIKI_DIR / "提示词模板库.md",
    "Skills库":     WIKI_DIR / "🛠 Skills库.md",
    "AI工具评估":   WIKI_DIR / "知识库-AI工具评估.md",
    "AI与教育":     WIKI_DIR / "知识库-AI与教育.md",
    "GitHub设计师": WIKI_DIR / "知识库-GitHub×设计师.md",
    "设计系统":     WIKI_DIR / "知识库-设计系统.md",
    "编程与工具":   WIKI_DIR / "知识库-编程与工具.md",
}

DEST_ALIAS = {
    "提示词模板库":       "提示词模板库",
    "skills库":           "Skills库",
    "ai工具评估":         "AI工具评估",
    "知识库-ai工具评估":  "AI工具评估",
    "ai与教育":           "AI与教育",
    "知识库-ai与教育":    "AI与教育",
    "github×设计师":      "GitHub设计师",
    "github设计师":       "GitHub设计师",
    "知识库-github×设计师":"GitHub设计师",
    "设计系统":           "设计系统",
    "知识库-设计系统":    "设计系统",
    "编程与工具":         "编程与工具",
    "知识库-编程与工具":  "编程与工具",
    "学习日志":           "学习日志",
}

# ─────────────────────────────────────────────
#  🤖  Ollama API
# ─────────────────────────────────────────────

def ollama_chat(system_prompt: str, user_prompt: str, json_mode: bool = False) -> str:
    payload = {
        "model": MODEL,
        "messages": [
            {"role": "system", "content": system_prompt},
            {"role": "user",   "content": user_prompt},
        ],
        "stream": False,
        "options": {"temperature": 0.1, "num_predict": 4096},
    }
    if json_mode:
        payload["format"] = "json"
    try:
        resp = requests.post(f"{OLLAMA_URL}/api/chat", json=payload, timeout=TIMEOUT)
        resp.raise_for_status()
        return resp.json()["message"]["content"].strip()
    except requests.exceptions.ConnectionError:
        raise RuntimeError(f"无法连接 Ollama（{OLLAMA_URL}）。请确保 Ollama 正在运行：ollama serve")
    except Exception as e:
        raise RuntimeError(f"Ollama API 错误：{e}")

# ─────────────────────────────────────────────
#  📋  Prompts (edit the knowledge-base descriptions if you add a file)
# ─────────────────────────────────────────────

SYSTEM_CLASSIFY = """你是一个个人知识库管理助手。分析 Obsidian Clipping 文件，判断价值等级和归宿。

## Wiki 结构
- 学习日志：时间线索引，每条一行，所有文章都要加
- 提示词模板库：提示词/Claude 使用技巧
- Skills库：AI 工具技能包、Claude Skills
- 知识库-AI工具评估：AI 工具、插件评估
- 知识库-AI与教育：AI 与教育、认知、反思类
- 知识库-GitHub×设计师：GitHub 与设计相关
- 知识库-设计系统：UI/UX 设计系统
- 知识库-编程与工具：编程、vibe-coding、开发工具

## 价值等级
- A级：有独特洞察，值得深度整理 → 进知识库 + 学习日志
- B级：有用信息，无需展开 → 只记学习日志一行
- C级：重复或价值低 → 学习日志记「已存档」

## 输出合法 JSON：
{
  "value_level": "A" | "B" | "C",
  "destination": "目标文件名（如：知识库-AI工具评估 或 提示词模板库）",
  "log_entry_text": "一句话描述（不含日期和标签）",
  "tags": "#标签1 #标签2",
  "reason": "简短判断理由"
}

标签只能从以下选择：#知识学习 #技术编程 #提示词 #工作效率 #写作创作 #设计 #AI工具
"""

SYSTEM_GENERATE = """你是一个个人知识库管理助手。根据 Clipping 内容生成符合 Wiki 格式的条目。

## 目标知识库 → 对应格式

### 知识库-xxx（AI工具评估、编程与工具等）：
```markdown
## 条目标题 <a id="anchor-id"></a>

> 日期 · 来源（如有）

**一句话：** 这个东西是什么 / 解决什么问题

**核心内容：**
（用表格、要点列表，保持精简）

**我的判断：**
（值得用吗？什么场景？局限是什么？）
```

### 提示词模板库：
```markdown
### 提示词名称

> 日期 · 来源

**适用场景：** 一句话说明

```prompt
（提示词原文）
```
```

### Skills库：
```markdown
## Skill名称

> 日期 · 来源

**一句话：** 解决什么问题

**使用方法：**（关键步骤）

**我的判断：** 适合场景/局限
```

## 要求
- 直接输出 markdown，不加说明文字
- anchor-id 用小写英文+连字符
- 日期格式：YYYY-MM-DD
- 内容控制在 300 字以内
"""

# ─────────────────────────────────────────────
#  📄  File operations
# ─────────────────────────────────────────────

def read_file(path: Path) -> str:
    try:
        return path.read_text(encoding="utf-8")
    except Exception as e:
        log.warning(f"读取文件失败 {path}: {e}")
        return ""


def append_to_wiki(dest_key: str, content: str) -> bool:
    path = WIKI_FILES.get(dest_key)
    if not path or not path.exists():
        log.error(f"目标文件不存在：{dest_key} → {path}")
        return False
    try:
        header_match = re.search(r'^## (.+?)\s*<a id="([^"]+)"', content, re.MULTILINE)
        entry_title = header_match.group(1).strip() if header_match else None
        anchor_id   = header_match.group(2).strip() if header_match else None

        separator = "\n---\n" if dest_key not in ("提示词模板库", "Skills库") else "\n"
        with open(path, "a", encoding="utf-8") as f:
            f.write("\n" + content.strip() + separator)
        log.info(f"已写入 {path.name}")

        if dest_key in ("提示词模板库", "Skills库"):
            log.info("提示词/Skills 条目已追加，索引由用户手动维护")
        elif entry_title and anchor_id:
            wiki_text = path.read_text(encoding="utf-8")
            index_row = f"| {entry_title} | 工具评估 | [↓ 本文](#{anchor_id}) |"
            table_pattern = re.compile(
                r'(\| 主题 \|.*?\n\|[-| ]+\|\n)((?:\|.*\|\n)*)', re.DOTALL
            )
            m = table_pattern.search(wiki_text)
            if m:
                new_text = (
                    wiki_text[:m.start(2)] + m.group(2) + index_row + "\n" + wiki_text[m.end(2):]
                )
                path.write_text(new_text, encoding="utf-8")
                log.info(f"索引表已更新：{entry_title}")
        return True
    except Exception as e:
        log.error(f"写入失败 {path}: {e}")
        return False


def insert_log_entry(entry_text: str, tags: str, dest_link: str) -> bool:
    log_path = WIKI_FILES["学习日志"]
    if not log_path.exists():
        log.error("学习日志文件不存在")
        return False
    today = datetime.now().strftime("%Y-%m-%d")
    new_row = f"| {today} | {entry_text} | {tags} | {dest_link} |"
    content = log_path.read_text(encoding="utf-8")
    header_pattern = re.compile(r"\| 日期 \|.*?\n\|[-| ]+\|\n", re.DOTALL)
    match = header_pattern.search(content)
    if match:
        insert_pos = match.end()
        new_content = content[:insert_pos] + new_row + "\n" + content[insert_pos:]
    else:
        new_content = content.rstrip() + "\n" + new_row + "\n"
    try:
        log_path.write_text(new_content, encoding="utf-8")
        log.info(f"学习日志已更新：{new_row[:60]}...")
        return True
    except Exception as e:
        log.error(f"学习日志写入失败：{e}")
        return False


def mark_frontmatter(file_path: Path, destination: str) -> bool:
    today = datetime.now().strftime("%Y-%m-%d")
    try:
        post = frontmatter.load(str(file_path))
        post["processed"] = "true"
        post["processed_date"] = today
        post["destination"] = destination
        content = frontmatter.dumps(post)
        with open(file_path, "w", encoding="utf-8") as f:
            f.write(content)
        return True
    except Exception as e:
        log.error(f"Frontmatter 标记失败 {file_path}: {e}")
        return False


def move_to_raw(file_path: Path) -> bool:
    RAW_DIR.mkdir(parents=True, exist_ok=True)
    dest = RAW_DIR / file_path.name
    try:
        shutil.move(str(file_path), str(dest))
        log.info(f"已移入 RAW：{file_path.name}")
        return True
    except Exception as e:
        log.error(f"移动文件失败：{e}")
        return False


def resolve_dest_key(dest_str: str) -> str:
    normalized = dest_str.lower().replace(" ", "").replace("_", "")
    for alias, key in DEST_ALIAS.items():
        if alias.replace(" ", "") in normalized or normalized in alias.replace(" ", ""):
            return key
    return ""

# ─────────────────────────────────────────────
#  🧠  Processing
# ─────────────────────────────────────────────

def process_clipping(file_path: Path):
    log.info(f"{'='*50}")
    log.info(f"开始处理：{file_path.name}")

    raw_content = read_file(file_path)
    if not raw_content.strip():
        log.warning("文件为空，跳过")
        return

    try:
        post = frontmatter.loads(raw_content)
        if str(post.get("processed", "")).lower() == "true":
            log.info("已标记为 processed，跳过")
            return
    except Exception:
        pass

    content_for_llm = raw_content[:6000]
    if len(raw_content) > 6000:
        content_for_llm += "\n\n[... 内容过长，已截断 ...]"

    log.info("Phase 1：调用 Ollama 分类...")
    try:
        classify_response = ollama_chat(
            system_prompt=SYSTEM_CLASSIFY,
            user_prompt=f"请分析以下 Clipping 文件内容：\n\n{content_for_llm}",
            json_mode=True,
        )
    except RuntimeError as e:
        log.error(f"Phase 1 失败：{e}")
        return

    try:
        json_match = re.search(r'\{.*\}', classify_response, re.DOTALL)
        decision = json.loads(json_match.group() if json_match else classify_response)
    except json.JSONDecodeError as e:
        log.error(f"JSON 解析失败：{e}\n原始回复：{classify_response[:300]}")
        return

    value_level = decision.get("value_level", "B").upper()
    destination = decision.get("destination", "")
    log_text    = decision.get("log_entry_text", file_path.stem)
    tags        = decision.get("tags", "#知识学习")
    reason      = decision.get("reason", "")

    log.info(f"判断结果：{value_level} 级 → {destination}")
    log.info(f"理由：{reason}")

    dest_key = resolve_dest_key(destination)

    wiki_content = ""
    if value_level == "A" and dest_key and dest_key != "学习日志":
        log.info(f"Phase 2：生成知识库内容 → {dest_key}...")
        try:
            wiki_content = ollama_chat(
                system_prompt=SYSTEM_GENERATE,
                user_prompt=(
                    f"目标知识库：{destination}\n"
                    f"今天日期：{datetime.now().strftime('%Y-%m-%d')}\n\n"
                    f"Clipping 内容：\n\n{content_for_llm}"
                ),
                json_mode=False,
            )
        except RuntimeError as e:
            log.error(f"Phase 2 失败：{e}")
            value_level = "B"

    dest_link = ""
    if value_level == "A" and wiki_content and dest_key:
        success = append_to_wiki(dest_key, wiki_content)
        if success:
            wiki_file = WIKI_FILES.get(dest_key)
            if wiki_file:
                dest_link = f"[{dest_key}](./{wiki_file.name})"

    if value_level == "C":
        log_text = f"{log_text}（已存档）"
        dest_link = "已存档"

    insert_log_entry(log_text, tags, dest_link or destination)
    mark_frontmatter(file_path, destination or "已存档")
    move_to_raw(file_path)

    log.info(f"✅ 处理完成：{file_path.name}")
    log.info(f"{'='*50}\n")

# ─────────────────────────────────────────────
#  👀  Folder watch
# ─────────────────────────────────────────────

class ClippingHandler(FileSystemEventHandler):
    def __init__(self):
        self._lock = threading.Lock()
        self._processing = set()

    def _handle(self, src_path: str):
        path = Path(src_path)
        if path.suffix.lower() != ".md":
            return
        if path.name.startswith(".") or path.name.startswith("~"):
            return
        with self._lock:
            if str(path) in self._processing:
                return
            self._processing.add(str(path))
        log.info(f"检测到新文件：{path.name}，等待 {DEBOUNCE_SECONDS}s 后处理...")
        time.sleep(DEBOUNCE_SECONDS)
        try:
            process_clipping(path)
        except Exception as e:
            log.error(f"处理异常：{path.name} → {e}", exc_info=True)
        finally:
            with self._lock:
                self._processing.discard(str(path))

    def on_created(self, event):
        if not event.is_directory:
            self._handle(event.src_path)

# ─────────────────────────────────────────────
#  🚀  Main
# ─────────────────────────────────────────────

def check_ollama():
    try:
        resp = requests.get(f"{OLLAMA_URL}/api/tags", timeout=5)
        models = [m["name"] for m in resp.json().get("models", [])]
        log.info(f"Ollama 可用，已加载模型：{', '.join(models)}")
        if MODEL not in models:
            log.warning(f"⚠️  配置的模型 '{MODEL}' 未找到。可用：{models}")
        return True
    except Exception:
        log.error("❌ 无法连接 Ollama。请先运行：ollama serve")
        return False


def main():
    log.info("=" * 50)
    log.info("Clipping Auto-Processor 启动")
    log.info(f"监控目录：{CLIPPINGS_DIR}")
    log.info(f"RAW 目录：{RAW_DIR}")
    log.info(f"Wiki 目录：{WIKI_DIR}")
    log.info(f"模型：{MODEL}")
    log.info("=" * 50)

    if not CLIPPINGS_DIR.exists():
        log.error(f"Clippings 目录不存在：{CLIPPINGS_DIR}")
        sys.exit(1)
    if not WIKI_DIR.exists():
        log.error(f"Wiki 目录不存在：{WIKI_DIR}")
        sys.exit(1)

    if not check_ollama():
        log.warning("Ollama 不可用，仍将启动监控（Ollama 启动后自动生效）")

    existing = list(CLIPPINGS_DIR.glob("*.md"))
    if existing:
        log.info(f"发现 {len(existing)} 个已有文件，开始处理...")
        for f in existing:
            try:
                process_clipping(f)
            except Exception as e:
                log.error(f"处理已有文件失败：{f.name} → {e}")

    handler = ClippingHandler()
    observer = Observer()
    observer.schedule(handler, str(CLIPPINGS_DIR), recursive=False)
    observer.start()

    log.info("✅ 监控已启动，等待新 Clipping 文件...")
    log.info("按 Ctrl+C 停止\n")

    try:
        while True:
            time.sleep(1)
    except KeyboardInterrupt:
        observer.stop()
        log.info("监控已停止")
    observer.join()


if __name__ == "__main__":
    main()
````

---

## Appendix C: a checklist for Claude

Once you have both tutorial files, do this in order:

- [ ] Ask the user: vault path / storage (iCloud or local) / Ollama model name
- [ ] Confirm the software is installed (Obsidian / Ollama / Python)
- [ ] Create the three folders: Clippings, RAW, Claude
- [ ] Create every wiki file in Appendix A
- [ ] Save `clipping_watcher.py` from Appendix B (set `VAULT_ROOT` and `MODEL`)
- [ ] Test the script
- [ ] Set the Web Clipper save path
- [ ] Set the LaunchAgent so it starts at login
- [ ] Save one article with Web Clipper as an end-to-end test
- [ ] Confirm the article shows up in the learning log and in the matching knowledge base

---

*Version 1.0 · 2026-04-22*
