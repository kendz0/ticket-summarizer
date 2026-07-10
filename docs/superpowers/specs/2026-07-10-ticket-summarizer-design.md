# ticket-summarizer Skill — Design Spec

**Date:** 2026-07-10
**Status:** Approved
**Jira:** TC-5

---

## Overview

A project-local Claude Code skill that reads a Jira work item, generates a plain-English summary with current status and a suggested next action, previews it for the user, and posts it as a Jira comment on confirmation.

---

## Acceptance Criteria

- Given a valid work item key, the skill posts a comment with a summary, current status, and a suggested next action.
- Runs from Claude Code via the Atlassian connector.
- Built on a feature branch, merged to main via PR.
- A Confluence page documents how to run it.

---

## Structure

```
.claude/
  skills/
    ticket-summarizer/
      ticket-summarizer.md   ← the skill file
docs/
  superpowers/
    specs/
      2026-07-10-ticket-summarizer-design.md  ← this file
```

The skill is project-local: it is discovered automatically by Claude Code when working inside this repo and does not require global installation.

---

## Invocation

```
/ticket-summarizer <JIRA-KEY>
```

Example:
```
/ticket-summarizer TC-5
```

The skill accepts one required argument: a Jira issue key in the format `[A-Z]+-\d+`.

---

## Execution Flow

1. **Validate the key** — confirm the argument matches Jira key format. If missing or malformed, stop and tell the user what was wrong.
2. **Fetch the issue** — call `getJiraIssue` via the Atlassian MCP connector with fields: `summary`, `description`, `status`, `assignee`, `priority`, `comment`.
3. **Compose the comment** — reason from the fetched content to produce:
   - **Summary** — 2-3 sentences on what the ticket is about
   - **Current status** — status name plus relevant context (assignee, open comment threads, notable description details)
   - **Suggested next action** — one concrete step inferred from the ticket state
4. **Show preview** — display the composed comment and ask: *"Post this comment to [KEY]? (yes / edit / cancel)"*
5. **Handle response:**
   - `yes` → call `addCommentToJiraIssue`, confirm to the user
   - `edit` → user pastes revised text, re-confirm before posting
   - `cancel` → exit cleanly, nothing posted

---

## Comment Format

```
**Summary**
[2-3 sentences describing what the ticket is about]

**Current Status**
[Status name] — [brief context: assignee, open threads, relevant notes]

**Suggested Next Action**
[One concrete, actionable step]

---
_Posted by ticket-summarizer skill_
```

Claude adapts the prose to the ticket — the structure is a guide, not a rigid template.

---

## Error Handling

| Condition | Behaviour |
|-----------|-----------|
| Issue not found (404) | Tell the user the key doesn't exist in the connected workspace |
| Atlassian MCP unavailable | Tell the user to run `/mcp` and authenticate first |
| Empty ticket (no description, no comments) | Post the comment but note in the summary that the ticket needs more detail |

No silent failures. Every error surfaces a plain-English message.

---

## Out of Scope

- Summarising multiple tickets in one invocation
- Reading tickets from non-Atlassian trackers
- Automatically transitioning ticket status
- Global (user-level) installation

---

## Confluence Documentation

A Confluence page will be created in the dllsolutions workspace documenting:
- Prerequisites (Atlassian MCP authenticated in Claude Code)
- How to invoke the skill
- What the generated comment looks like
- How to extend or modify the skill
