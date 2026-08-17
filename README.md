# 💡 sp-brainstorming

Turns vague ideas into fully formed designs through natural collaborative dialogue — before a single line of code is written.

Most AI assistants jump straight to implementation. This skill fixes that.

## ⚙️ How It Works

**1. 🎤 Understand the idea**
One question at a time. Explores purpose, constraints, and success criteria — not just "what to build" but "why":
- What problem does this solve?
- Who uses it and how?
- What does success look like?
- What are the non-goals?

**2. 🔀 Explore approaches**
Presents 2–3 genuinely different options with trade-offs and a clear recommendation, so you pick the right direction before committing to it.

**3. 📐 Incremental design**
Presents the design section by section — architecture, components, data flow, error handling, testing — and validates each part before moving on.

## 📁 Output

Saves the validated design to:
```
_md/plans/YYYY-MM-DD-<topic>-design.md
```

## 🚀 Usage

Automatic invocation is disabled. Start the skill explicitly:

- **Codex:** `$sp-brainstorming-v2 I want to add a settings page to my app`
- **Claude Code:** `/sp-brainstorming-v2 I want to add a settings page to my app`

Regular feature or implementation requests do not activate the skill automatically.

## ✅ Best For

- You have an idea but haven't thought it through yet
- You want to explore trade-offs before committing to an approach
- Tasks where purpose, constraints, and design decisions matter

## ❌ Not For

- Generating boilerplate with no design decisions
- Tasks that need no exploration

## 📦 Installation

```bash
npx skills add https://github.com/SwCake1/sp-brainstorming --skill sp-brainstorming
```

**Manual:** Place `sp-brainstorming/` in your skills directory.

## 🙏 Credits

Inspired by Jesse Vincent's [Superpowers](https://github.com/obra/superpowers) brainstorming skill.
