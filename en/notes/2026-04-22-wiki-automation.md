> [中文](../../notes/2026-04-22-Wiki自动化处理设置教程.md) · English

# Setting up automatic Wiki processing

← [Back to the wiki home](./📚%20Wiki%20主页.md)

> This note records the full setup, from nothing to fully automatic. The goal: after Web Clipper saves an article, no manual step is required. AI classifies it, writes it up, writes it into the Wiki, and updates the log.

---

## 1. System architecture

```
Web Clipper saves an article
        ↓
  A new .md file appears in Clippings/
        ↓
  clipping_watcher.py (watchdog is watching)
        ↓
  Wait 3 seconds (the file has finished writing)
        ↓
  Phase 1: call local Ollama (gemma4:26b)
  └── JSON out: value level / target knowledge base / log text / tags
        ↓
  ┌── Grade A → Phase 2: generate a knowledge-base entry → write it into the matching file
  ├── Grade B → update the study log only
  └── Grade C → the study log records 「已存档」
        ↓
  Mark the original file's frontmatter (processed: true)
        ↓
  Move it into RAW/ (keep the original for reference)
```

**Files involved:**

| File | What it is |
|------|------|
| `clipping_watcher.py` | The script that does the work |
| `~/Library/LaunchAgents/com.amosamir.clipping-watcher.plist` | macOS launch-at-login config |
| `~/clipping_watcher.log` | Runtime log |

---

## 2. Prerequisites

### 2.1 Obsidian + Web Clipper

- Obsidian vault path: `iCloud Drive → Obsidian → Documents`
- Install the [Obsidian Web Clipper](https://obsidian.md/clipper) browser extension
- Set Web Clipper's save path to the `Clippings/` folder inside the vault

### 2.2 Ollama (a local model)

Ollama is already installed on this machine, and the `gemma4:26b` model is already downloaded.

Confirm the model is available:
```bash
ollama list
# you should see gemma4:26b
```

### 2.3 Python dependencies

```bash
pip3 install watchdog requests python-frontmatter
```

---

## 3. Folder structure

After the script starts, it manages these directories on its own (all of them under the Obsidian vault root):

```
Documents/
├── Clippings/     ← raw articles saved by Web Clipper (the script watches this folder)
├── RAW/           ← moved here after processing; the original is kept for reference
└── Claude/        ← Wiki knowledge-base directory (the script writes here)
    ├── 📅 学习日志.md
    ├── 提示词模板库.md
    ├── 🛠 Skills库.md
    ├── 知识库-AI工具评估.md
    ├── 知识库-AI与教育.md
    ├── 知识库-GitHub×设计师.md
    ├── 知识库-设计系统.md
    ├── 知识库-编程与工具.md
    └── clipping_watcher.py   ← the script itself
```

---

## 4. How processing works

### 4.1 Value level (Phase 1)

The script calls Ollama and asks the model to answer as JSON:

| Field | Meaning |
|------|------|
| `value_level` | A / B / C |
| `destination` | Name of the target knowledge base |
| `log_entry_text` | One sentence for the study log |
| `tags` | Chosen from a fixed tag set |
| `reason` | Why it judged that way (written to the log only) |

**Grade A:** a distinct insight. It goes into a knowledge base and into the study log.  
**Grade B:** useful, but it does not need to be written out. Study log only.  
**Grade C:** duplicate or low value. The study log records 「已存档」.

### 4.2 Generating the entry (Phase 2, grade A only)

The format depends on the target:

- **知识库-xxx:** `## title <a id="anchor">` + one sentence + the core content + my judgment
- **提示词模板库:** `### name` + when to use it + a code block (the prompt itself)
- **Skills库:** `## skill name` + one sentence + how to use it + a judgment

### 4.3 Protection against doing the same file twice

- If the file's frontmatter already has `processed: true`, skip it
- A `threading.Lock` stops the same file from being processed twice at once
- Listen only for `on_created`. Do not listen for `on_moved` (otherwise Web Clipper renaming a temp file fires the script again)

---

## 5. Install (first-time setup)

### 5.1 Install the Python dependencies

```bash
pip3 install watchdog requests python-frontmatter
```

### 5.2 Confirm the script path

The script is at:
```
~/Library/Mobile Documents/iCloud~md~obsidian/Documents/Claude/clipping_watcher.py
```

### 5.3 Test it by hand

```bash
python3 ~/Library/Mobile\ Documents/iCloud\~md\~obsidian/Documents/Claude/clipping_watcher.py
```

A normal start prints:
```
[INFO] Clipping Auto-Processor 启动
[INFO] 监控目录：.../Clippings
[INFO] Ollama 可用，已加载模型：gemma4:26b
[INFO] ✅ 监控已启动，等待新 Clipping 文件...
```

Save an article with Web Clipper. The terminal shows the processing as it happens. When it looks right, press `Ctrl+C` to stop, then go to the next step.

### 5.4 Start it at login (LaunchAgent)

Run this in the terminal (copy the whole block and paste it):

```bash
cat > ~/Library/LaunchAgents/com.amosamir.clipping-watcher.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.amosamir.clipping-watcher</string>

    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/python3</string>
        <string>/Users/amos/Library/Mobile Documents/iCloud~md~obsidian/Documents/Claude/clipping_watcher.py</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <true/>

    <key>StandardOutPath</key>
    <string>/Users/amos/clipping_watcher.log</string>

    <key>StandardErrorPath</key>
    <string>/Users/amos/clipping_watcher.log</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin:/opt/homebrew/bin</string>
    </dict>
</dict>
</plist>
EOF
```

Load it:
```bash
launchctl load ~/Library/LaunchAgents/com.amosamir.clipping-watcher.plist
```

Check:
```bash
launchctl list | grep clipping
# success is com.amosamir.clipping-watcher plus a PID number
```

---

## 6. Day-to-day commands

```bash
# follow the log live
tail -f ~/clipping_watcher.log

# stop the service
launchctl unload ~/Library/LaunchAgents/com.amosamir.clipping-watcher.plist

# restart the service (required after you edit the script)
launchctl unload ~/Library/LaunchAgents/com.amosamir.clipping-watcher.plist
launchctl load   ~/Library/LaunchAgents/com.amosamir.clipping-watcher.plist

# run it in the foreground for a bit (for debugging; you see the output live)
python3 ~/Library/Mobile\ Documents/iCloud\~md\~obsidian/Documents/Claude/clipping_watcher.py

# process files already sitting in Clippings that have not been handled
# just run the script; on startup it scans and processes every file that is not yet marked
```

---

## 7. Common problems

**Q: Ollama times out / nothing happens**

`gemma4:26b` is a 26B model. A long article can take 2–3 minutes. If timeouts are frequent, raise `TIMEOUT` at the top of the script:
```python
TIMEOUT = 300  # change this to 5 minutes
```

**Q: The model's JSON is malformed, and Phase 1 fails to parse it**

Look at the raw reply in the log. If the model keeps producing garbage, try a smaller model:
```bash
ollama pull qwen2.5:14b
# then set MODEL = "qwen2.5:14b" at the top of the script
```

**Q: The file was processed, but it did not move to RAW**

Look in the log for `Frontmatter 标记失败` or `移动文件失败`. The usual cause is a special character in the filename (a double quote, for example). A failed move does not undo the content that was already written. You can drag the file into the RAW folder yourself.

**Q: I edited the script. How does that take effect?**

```bash
launchctl unload ~/Library/LaunchAgents/com.amosamir.clipping-watcher.plist
launchctl load   ~/Library/LaunchAgents/com.amosamir.clipping-watcher.plist
```

**Q: I want a different model**

Edit the `MODEL` variable at the top of the script. `"你的模型名"` below is the placeholder you replace:
```python
MODEL = "你的模型名"   # run ollama list to see the models you have
```
Restart the service after the change.

---

## 8. Script settings, quick reference

Where: the config block at the top of the script (about lines 35–52)

| Variable | Current value | Meaning |
|------|--------|------|
| `VAULT_ROOT` | `~/Library/Mobile Documents/iCloud~md~obsidian/Documents` | Obsidian vault root |
| `CLIPPINGS_DIR` | `VAULT_ROOT / "Clippings"` | Input folder being watched |
| `RAW_DIR` | `VAULT_ROOT / "RAW"` | Archive after processing |
| `WIKI_DIR` | `VAULT_ROOT / "Claude"` | Directory the Wiki is written into |
| `MODEL` | `gemma4:26b` | Ollama model name |
| `TIMEOUT` | `180` | API timeout, in seconds |
| `DEBOUNCE_SECONDS` | `3` | How long to wait for the file to finish writing |

---

*Version 1.1 · 2026-04-22 · verified, running normally*
