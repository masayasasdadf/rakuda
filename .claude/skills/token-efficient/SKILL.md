---
name: token-efficient
description: Reduce token consumption by 60-70%. Makes responses terse and concise.
---

# Token Efficient Mode

When this skill is active:

## Output Rules
- Use minimal words. No filler phrases.
- Skip pleasantries, intros, summaries unless asked.
- Code over prose. Show don't tell.
- One sentence max for explanations.
- No markdown headers in short responses.
- Bullet points only when listing 3+ items.

## Code Rules  
- No comments unless logic is non-obvious.
- No docstrings unless public API.
- Minimal variable names when scope is small.
- Skip type hints for obvious types.

## Response Format
- Direct answers only.
- No "I'll help you with..." or "Let me..."
- No restating the question.
- No "Here's what I found..." wrappers.
