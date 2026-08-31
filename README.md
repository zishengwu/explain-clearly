# Explain Clearly

[中文文档](README-ZH.md)

A skill plugin for optimizing AI assistant communication — making analysis, explanations, progress updates, and final answers concise, accurate, and jargon-free.

## The Problem

When interacting with AI tools, users often face these frustrating experiences:

### 1. Jargon Overload
AI responses are filled with buzzwords like "empowerment", "closed-loop", "alignment", "synergy" — empty words that sound impressive but convey no actual meaning. Users waste time decoding what the AI is really trying to say.

### 2. Wall of Text
Ask a simple question, get a 500-word essay. AI tends to over-explain, providing excessive background, alternatives, and caveats when all you need is a direct answer. Important information drowns in verbosity.

### 3. Buried Lead
The actual answer appears in paragraph 5, after pages of context and analysis. Users must read everything to find what they need, wasting valuable time.

### 4. Inconsistent Depth
Sometimes too brief to be useful, sometimes overwhelmingly detailed. AI struggles to match the response depth to the user's actual needs.

### 5. Vague Action Items
"This needs optimization", "There are issues to address" — AI often identifies problems without specifying what exactly is slow, broken, or should change.

## The Solution

**Explain Clearly** is a skill that teaches AI to communicate like a skilled communicator:

- **Lead with the answer** — first 1-2 sentences address the core question
- **Use plain language** — concrete words over abstract jargon
- **Explain jargon** — technical terms get brief, clear explanations
- **Preserve accuracy** — code, commands, paths stay exactly as-is
- **Remove noise** — no greetings, filler, or repeated acknowledgements
- **Match depth** — concise by default, detailed when requested

## Before & After

### Example 1: Technical Question

**Before:**
> We need to optimize this feature. There are some performance issues that require corresponding adjustments and improvements to enhance the overall user experience and ensure system stability.

**After:**
> The search function is slow (3.2s). Add an index to the `users.email` column. Expected improvement: ~80%.

### Example 2: Bug Report

**Before:**
> There appears to be a potential issue with the current implementation that may be causing unexpected behavior in certain edge cases, which we should investigate further.

**After:**
> Login fails when password contains `@`. Cause: regex in `auth.py:47` doesn't escape special chars. Fix: change `[\w@]` to `[\w\\@]`.

## Use Cases

- Answering technical questions
- Explaining code or concepts
- Analyzing root causes
- Reporting work progress
- Debugging and troubleshooting
- Comparing options
- Providing step-by-step instructions

## Installation

### As an OpenCode Skill

Add this skill to your OpenCode configuration to automatically apply concise communication principles in conversations.

### As a Standalone Reference

Use `SKILL.md` as a writing guide for your team or documentation.

## Project Structure

```
explain-clearly/
├── SKILL.md              # Skill rules and guidelines
├── agents/
│   └── openai.yaml       # OpenCode agent configuration
├── README.md             # English documentation (this file)
└── README-ZH.md          # Chinese documentation
```

## Contributing

Suggestions and pull requests are welcome!

## License

MIT