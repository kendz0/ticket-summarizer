---
name: ticket-summarizer
description: Summarize a Jira work item and post the summary as a comment. Usage: /ticket-summarizer <JIRA-KEY>
---

Summarize a Jira work item and post the summary as a Jira comment.

## Argument

The user passes a Jira issue key as the skill argument (e.g., `TC-5`).

## Steps

### 1. Validate the key

Check that the argument matches `[A-Z]+-\d+`. If it is missing or malformed, stop and say:

> Please provide a valid Jira key. Example: `/ticket-summarizer TC-5`

### 2. Fetch the issue

Call `getJiraIssue` with:
- `cloudId`: `d2b5278b-c594-4131-a1ed-98623c6d7f54`
- `issueIdOrKey`: the provided key
- `fields`: `["summary", "description", "status", "assignee", "priority", "comment"]`
- `responseContentFormat`: `"markdown"`

**If the issue is not found**, say:
> Issue [KEY] was not found in the connected Atlassian workspace.

**If the Atlassian MCP is unavailable**, say:
> The Atlassian connector is not available. Run `/mcp` and authenticate with Atlassian first.

### 3. Compose the comment

Using the fetched data, write a comment in this format:

```
**Summary**
[2–3 sentences describing what the ticket is about. If there is no description and no comments, note that the ticket needs more detail.]

**Current Status**
[Status name] — [brief context: assignee if set, any notable open comment threads, relevant points from the description]

**Suggested Next Action**
[One concrete, actionable next step inferred from the ticket state, assignee, and status]

---
_Posted by ticket-summarizer skill_
```

### 4. Show preview and ask for confirmation

Display the composed comment to the user exactly as it will appear in Jira, then ask:

> Post this comment to [KEY]? Reply `yes` to post, `edit` to revise, or `cancel` to discard.

### 5. Handle the response

- **`yes`** — Call `addCommentToJiraIssue` with `cloudId` `d2b5278b-c594-4131-a1ed-98623c6d7f54`, the issue key, and the comment body. Then say: "Comment posted to [KEY]."
- **`edit`** — Ask the user to paste their revised comment. Show it back and ask for final confirmation (`yes` / `cancel`) before posting.
- **`cancel`** — Say "Cancelled. No comment was posted." and stop.
