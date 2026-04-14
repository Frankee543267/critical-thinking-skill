# 🔍 Critical Thinking Skill for Claude

> Automatically adds a critical review block to Claude's responses — exposing blind spots, counterarguments, and hidden assumptions alongside every answer.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-blueviolet)](https://claude.ai)
[![Language](https://img.shields.io/badge/语言-中文%20%7C%20EN-blue)](#)

[中文版本](./README.md)

---

## 🤔 Why does this exist?

One of the biggest risks of using AI regularly is that it **defaults to affirming, optimistic answers**. Over time, you may unconsciously outsource your judgment to the AI rather than developing your own critical thinking.

This Skill's goal: **automatically append an independent critical review block after every important answer**, so you see the other side before accepting any advice.

---

## ✨ What it looks like

**You ask:** Should I quit my job and start a company?

**After Claude's normal answer, it automatically adds:**

```
---
## 🔍 Critical Review

### ⚠️ Potential biases in my answer
- I don't know your financial situation, dependents, or risk tolerance
- Startup success stories dominate internet content — my training data may skew optimistic
- This is general advice; entrepreneurial outcomes are highly context-dependent

### 🔄 The strongest counterarguments
- Most startups fail not from bad ideas but from running out of runway — building on the side may be a lower-risk path
- The gap between "doing what you love" and "doing what pays" is routinely glossed over in startup narratives

### 🕳️ What I didn't tell you
- The hidden value of your current job: network, domain expertise, credibility
- Opportunity cost: what would the same time spent on career development return?
- Has your idea been validated by real potential customers yet?

### ❓ Questions to ask yourself before acting
- How many months of runway do you have? What's your plan if you're not profitable in 18 months?
- Have people who've actually built companies given you honest feedback — not just encouragement?
- Has this passion been consistent for years, or did it ignite recently?
```

---

## 📦 Installation

### Claude.ai users (recommended)

1. Download [`critical-thinking.skill`](./critical-thinking.skill)
2. Open [Claude.ai](https://claude.ai) → Sidebar → **Skills**
3. Click **Install Skill** → Upload the file
4. Done ✅

### Other AI tools (ChatGPT / Gemini / Cursor / etc.)

Copy the contents of [`prompt.md`](./prompt.md) and paste it into your tool's **System Prompt** or **Custom Instructions**.

---

## 🎯 Trigger logic

| Triggers ✅ | Doesn't trigger ❌ |
|-------------|-------------------|
| Business decisions, strategy analysis | Simple factual queries |
| Learning paths, career planning | Code debugging, bug fixes |
| Technology selection, architecture decisions | Translation, format conversion |
| Trend prediction, causal reasoning | Casual conversation |
| "Should I…", "Is it worth…" questions | Simple yes/no facts |

Design principle: **trigger on important questions, stay out of the way otherwise.**

---

## 🔧 Customization

To adjust the review block content or trigger conditions, edit [`src/SKILL.md`](./src/SKILL.md) directly.

Feel free to fork and adapt for your use case:
- Investment decision-focused version
- Technical architecture review version
- More aggressive "devil's advocate" mode

---

## 🤝 Contributing

Issues and PRs welcome! Especially:
- Examples from more use cases
- Translations into other languages
- Domain-specific customized versions

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

*This Skill was itself subjected to critical review: it can't replace your own judgment — it just helps you see the full picture.*
