---
name: gitlab-mr-inline-comments
description: Write concise inline review comments for GitLab merge requests with clear findings, risks, and actionable fixes.
---

# GitLab MR Inline Comments

Use this skill when reviewing code in a GitLab merge request and you need short, precise inline comments that can be pasted directly into the review.

## Goal

Produce comments that are concrete, actionable, and tied to the exact line or block under review.

## Rules

- Focus on real issues: bugs, correctness, security, performance, maintainability, and missing tests.
- Keep each comment short and specific.
- Explain the impact first, then the fix.
- Avoid vague praise or generic review language.
- Do not repeat the diff.
- If the issue is minor, say why it matters briefly.
- If no issue exists, do not force a comment.

## Good comment shape

- `Problem -> impact -> fix`
- Example: `This can return nil for empty input, which will panic later. Return an empty slice instead.`

## Output style

- Write comments in plain English.
- Keep them ready to paste into GitLab as inline review remarks.
- Prefer one issue per comment.
