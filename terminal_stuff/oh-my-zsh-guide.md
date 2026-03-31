# Your Oh My Zsh Beginner Guide

## What Just Changed?

Your terminal went from a basic shell to a **supercharged** one. Think of it like going from Notepad to VS Code — same underlying thing, way better experience.

---

## The 10 Things That Will Save You the Most Time

### 1. Autosuggestions (the ghost text)

As you type, you'll see **faded gray text** suggesting a command from your history.

```
$ git pus...                  ← you see "git push origin main" in gray
```

- Press **right arrow (→)** to accept the full suggestion
- Press **Ctrl + →** to accept one word at a time
- Just keep typing to ignore it

This alone will save you from retyping long commands. The more you use your terminal, the smarter it gets.

---

### 2. Syntax Highlighting (red = bad, green = good)

Commands change color as you type:

```
$ git status          ← turns GREEN (valid command)
$ gti status          ← turns RED (typo — not a real command)
```

If it's red, you have a typo. Fix it before hitting Enter.

---

### 3. Tab Completion (your best friend)

Press **Tab** to autocomplete anything:

```
$ cd Doc↹              → cd Documents/
$ git che↹             → git checkout
$ git checkout ma↹     → git checkout main
```

- Press **Tab twice** to see all options if there are multiple matches
- Works for commands, file paths, git branches, and more

---

### 4. The `z` Plugin (teleport to directories)

Instead of typing long paths like `cd ~/Documents/projects/my-app`, just:

```
$ z my-app
```

`z` learns which directories you visit most and jumps to the best match. The more you `cd` around, the smarter it gets.

```
$ z doc          → jumps to ~/Documents (if you go there often)
$ z proj         → jumps to ~/projects
```

**Note:** You need to `cd` to directories normally a few times first so `z` can learn them.

---

### 5. Git Shortcuts

Instead of typing full git commands:

| You type | It runs | What it does |
|----------|---------|--------------|
| `gs` | `git status` | Show changed files |
| `gd` | `git diff` | Show what changed |
| `gl` | `git log --oneline --graph` | Pretty commit history |
| `ga .` | `git add .` | Stage all changes |
| `gc -m "msg"` | `git commit -m "msg"` | Commit with message |
| `gp` | `git push` | Push to remote |
| `gco main` | `git checkout main` | Switch branch |
| `gcb new-feature` | `git checkout -b new-feature` | Create & switch to new branch |
| `gst` | `git status` | Same as `gs` (from git plugin) |
| `glog` | `git log --oneline --decorate --graph` | Fancy log |

To see ALL git aliases available: `alias | grep git`

---

### 6. Double-tap Esc = Sudo

Forgot to type `sudo`? Don't retype the command. Just press **Esc twice**:

```
$ apt install something        ← permission denied!
  [press Esc Esc]
$ sudo apt install something   ← fixed!
```

---

### 7. Directory Navigation Shortcuts

```
$ ..           → cd ..              (go up 1 level)
$ ...          → cd ../..           (go up 2 levels)
$ ....         → cd ../../..        (go up 3 levels)
```

Also, with **AUTO_CD** enabled, you can just type a directory name:

```
$ Documents        → same as "cd Documents"
$ /tmp             → same as "cd /tmp"
```

---

### 8. Search Your Command History

Press **Ctrl + R** and start typing — it searches your past commands:

```
[press Ctrl+R]
$ (reverse-i-search): docker     ← finds your last docker command
```

- Press **Ctrl + R** again to go further back
- Press **Enter** to run it, or **Esc** to edit it first

Also:
```
$ h                → show full history
$ hs docker        → search history for "docker"
```

---

### 9. Handy Utility Commands

```
$ ll                 → detailed file list (size, permissions, dates)
$ la                 → list all files including hidden ones
$ extract file.zip   → extract ANY archive (zip, tar.gz, rar, 7z, etc.)
$ copypath           → copy current directory path to clipboard
$ copyfile script.py → copy file contents to clipboard
$ myip               → show your public IP address
$ ports              → show what's listening on which port
$ ofd                → open current directory in Finder
$ cdf                → cd to whatever folder Finder has open
$ pp_json < data.json   → pretty-print JSON
```

---

### 10. Web Search from Terminal

```
$ google "python virtual environment"
$ stackoverflow "zsh permission denied"
$ github "react hooks tutorial"
```

Opens your default browser with the search results.

---

## Keyboard Shortcuts Cheat Sheet

| Shortcut | What it does |
|----------|-------------|
| **Tab** | Autocomplete command/path |
| **→** (right arrow) | Accept autosuggestion |
| **Ctrl + →** | Accept one word of autosuggestion |
| **Esc Esc** | Add `sudo` to current/last command |
| **Ctrl + R** | Search command history |
| **Ctrl + A** | Jump to start of line |
| **Ctrl + E** | Jump to end of line |
| **Ctrl + W** | Delete word before cursor |
| **Ctrl + U** | Delete entire line |
| **Ctrl + L** | Clear screen (same as `clear`) |
| **Ctrl + C** | Cancel current command |
| **Ctrl + Z** | Suspend current process (type `fg` to resume) |

---

## How to Customize Further

**Edit your config:**
```
$ zshconfig          → opens ~/.zshrc in VS Code
# or
$ code ~/.zshrc      → same thing
```

**After any edit, reload:**
```
$ reload             → applies changes (same as source ~/.zshrc)
```

**Reconfigure your prompt theme:**
```
$ p10k configure     → walk through the Powerlevel10k setup wizard again
```

**See all active aliases:**
```
$ alias              → shows everything
$ alias | grep git   → just git-related ones
```

---

## Daily Workflow Example

Here's what a typical dev session looks like with your new setup:

```bash
# Jump to your project (once z has learned it)
$ z myproject

# Check git status with shortcut
$ gs

# See what changed
$ gd

# Stage and commit
$ ga .
$ gc -m "fix login bug"

# Push
$ gp

# Forgot what command you ran yesterday?
$ hs deploy

# Need to check something quick
$ google "cors error localhost"

# Extract a downloaded file
$ extract backup.tar.gz

# Go up two directories
$ ...
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Changes not showing up | Run `reload` or `source ~/.zshrc` |
| Autosuggestions not appearing | They learn from history — use the terminal more |
| `z` not jumping anywhere | You need to `cd` to dirs first so it learns them |
| Prompt looks weird/broken | Run `p10k configure` to reconfigure |
| Terminal is slow to start | You may have too many plugins — but 15 is fine |
| Auto-correct is annoying | Type `n` to reject, or disable it by setting `ENABLE_CORRECTION="false"` in ~/.zshrc |

---

## One Last Tip

The single biggest efficiency gain: **stop retyping commands**. Between autosuggestions, `Ctrl+R` history search, and the `z` plugin, you should almost never type a full command twice. Let the shell do the work.
