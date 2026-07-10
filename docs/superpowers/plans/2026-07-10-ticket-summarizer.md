# ticket-summarizer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a project-local Claude Code skill that reads a Jira work item and posts a summary comment with current status and suggested next action.

**Architecture:** A single markdown skill file (`.claude/skills/ticket-summarizer/ticket-summarizer.md`) that instructs Claude to validate the Jira key argument, fetch the issue via the Atlassian MCP, compose a comment using its own reasoning, preview it for the user, and post on confirmation. No code or dependencies — just a skill file and updated MCP permissions.

**Tech Stack:** Claude Code skill system, Atlassian MCP connector (`getJiraIssue`, `addCommentToJiraIssue`), Confluence MCP connector (`createConfluencePage`)

---

### Task 1: Create feature branch

**Files:**
- No file changes — git operation only

- [ ] **Step 1: Create and switch to the feature branch**

  Run:
  ```bash
  git checkout -b feature/ticket-summarizer-skill
  ```
  Expected output:
  ```
  Switched to a new branch 'feature/ticket-summarizer-skill'
  ```

- [ ] **Step 2: Verify you are on the correct branch**

  Run:
  ```bash
  git branch
  ```
  Expected: `* feature/ticket-summarizer-skill` is the active branch.

---

### Task 2: Add addCommentToJiraIssue MCP permission

**Files:**
- Modify: `.claude/settings.local.json`

The skill will call `addCommentToJiraIssue` to post the comment. That tool is not yet in the allow list.

- [ ] **Step 1: Update `.claude/settings.local.json`**

  Replace the file contents with:
  ```json
  {
    "permissions": {
      "allow": [
        "mcp__claude_ai_Atlassian__getAccessibleAtlassianResources",
        "mcp__claude_ai_Atlassian__getJiraIssue",
        "mcp__claude_ai_Atlassian__editJiraIssue",
        "mcp__claude_ai_Atlassian__addCommentToJiraIssue"
      ]
    }
  }
  ```

- [ ] **Step 2: Verify the file saved correctly**

  Run:
  ```bash
  cat .claude/settings.local.json
  ```
  Expected: four entries in the `allow` array including `addCommentToJiraIssue`.

---

### Task 3: Create the skill file

**Files:**
- Create: `.claude/skills/ticket-summarizer/ticket-summarizer.md`

- [ ] **Step 1: Create the skills directory**

  Run:
  ```bash
  mkdir -p .claude/skills/ticket-summarizer
  ```

- [ ] **Step 2: Write the skill file**

  Create `.claude/skills/ticket-summarizer/ticket-summarizer.md` with this exact content:

  ````markdown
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
  ````

---

### Task 4: Smoke test the skill

**Files:**
- No file changes — manual verification only

- [ ] **Step 1: Invoke the skill with TC-5**

  In Claude Code (inside the `ticket-summarizer` project directory), run:
  ```
  /ticket-summarizer TC-5
  ```

- [ ] **Step 2: Verify the preview renders correctly**

  Claude should display a comment block containing three sections: `**Summary**`, `**Current Status**`, and `**Suggested Next Action**`, followed by `---` and `_Posted by ticket-summarizer skill_`.

- [ ] **Step 3: Confirm the post**

  Reply `yes`. Claude should call `addCommentToJiraIssue` and respond with "Comment posted to TC-5."

- [ ] **Step 4: Verify the comment appears in Jira**

  Open `https://dllsolutions.atlassian.net/browse/TC-5` in a browser and confirm the comment is visible with the correct three-section format.

- [ ] **Step 5: Test the cancel path**

  Run `/ticket-summarizer TC-5` again. When the preview appears, reply `cancel`. Claude should say "Cancelled. No comment was posted." and a second comment should NOT appear in Jira.

- [ ] **Step 6: Test validation — missing key**

  Run `/ticket-summarizer` with no argument. Claude should say "Please provide a valid Jira key. Example: `/ticket-summarizer TC-5`" and not make any MCP calls.

---

### Task 5: Commit and push, open PR

**Files:**
- `.claude/settings.local.json` (modified)
- `.claude/skills/ticket-summarizer/ticket-summarizer.md` (new)

- [ ] **Step 1: Stage the files**

  Run:
  ```bash
  git add .claude/settings.local.json .claude/skills/ticket-summarizer/ticket-summarizer.md
  ```

- [ ] **Step 2: Commit**

  Run:
  ```bash
  git commit -m "feat: add ticket-summarizer project-local skill

  Reads a Jira work item via the Atlassian MCP connector, generates a
  summary with current status and suggested next action, previews for
  the user, and posts as a Jira comment on confirmation.

  Closes TC-5"
  ```

- [ ] **Step 3: Push the branch**

  Run:
  ```bash
  git push -u origin feature/ticket-summarizer-skill
  ```

- [ ] **Step 4: Open a PR to main**

  Run:
  ```bash
  gh pr create \
    --title "feat: add ticket-summarizer skill" \
    --body "$(cat <<'EOF'
  ## Summary
  - Adds `.claude/skills/ticket-summarizer/ticket-summarizer.md` — a project-local Claude Code skill
  - Adds `addCommentToJiraIssue` to the MCP permission allow list
  - Skill reads a Jira key argument, fetches the issue, composes a summary comment, previews it, and posts on confirmation

  ## Test plan
  - [ ] Invoke `/ticket-summarizer TC-5` and verify three-section preview renders
  - [ ] Reply `yes` and confirm comment appears in Jira
  - [ ] Invoke again, reply `cancel`, confirm no second comment is posted
  - [ ] Invoke with no argument, confirm validation message appears

  Closes TC-5
  EOF
  )"
  ```

---

### Task 6: Merge the PR

**Files:**
- No file changes — git operation only

- [ ] **Step 1: Confirm all smoke tests passed in Task 4**

  All six test steps in Task 4 must be green before merging.

- [ ] **Step 2: Merge the PR**

  Run:
  ```bash
  gh pr merge --squash --delete-branch
  ```

- [ ] **Step 3: Pull main locally**

  Run:
  ```bash
  git checkout main && git pull
  ```

---

### Task 7: Create Confluence documentation page

**Files:**
- No repo files — Confluence page created via MCP

- [ ] **Step 1: Find the right Confluence space**

  Call `getConfluenceSpaces` to list available spaces. Pick the space most appropriate for team how-to documentation (e.g., a "How-to" or "Engineering" space in dllsolutions.atlassian.net).

- [ ] **Step 2: Create the page**

  Call `createConfluencePage` with:
  - `spaceId`: the ID of the chosen space
  - `title`: `"How to Run the ticket-summarizer Skill"`
  - `content` (markdown):

  ```markdown
  ## Overview

  **ticket-summarizer** is a Claude Code skill that reads a Jira work item and posts a plain-English summary comment — including current status and a suggested next action — directly to the ticket.

  ## Prerequisites

  - Claude Code installed and running
  - Atlassian MCP authenticated — run `/mcp` inside Claude Code and connect to Atlassian if not already done
  - Working inside the `ticket-summarizer` project directory (the skill is project-local and only loads when you open that project)

  ## How to Use

  1. Open Claude Code in the `ticket-summarizer` project directory.
  2. Run:
     ```
     /ticket-summarizer <JIRA-KEY>
     ```
     Example:
     ```
     /ticket-summarizer TC-5
     ```
  3. Claude fetches the ticket and displays a preview comment.
  4. Reply:
     - `yes` — post the comment to Jira
     - `edit` — paste revised text, then confirm
     - `cancel` — discard without posting

  ## What Gets Posted

  The comment includes three sections:

  - **Summary** — 2–3 sentences on what the ticket is about
  - **Current Status** — status name and relevant context (assignee, open threads)
  - **Suggested Next Action** — one concrete next step inferred from the ticket state

  ## Troubleshooting

  | Problem | Solution |
  |---------|----------|
  | "Issue not found" | Double-check the Jira key. The workspace is dllsolutions.atlassian.net. |
  | "Atlassian connector not available" | Run `/mcp` inside Claude Code and authenticate with Atlassian. |
  | Skill not appearing in `/help` | Make sure you opened Claude Code from inside the `ticket-summarizer` project directory. |

  ## Where the Skill Lives

  `.claude/skills/ticket-summarizer/ticket-summarizer.md` inside the [ticket-summarizer repo](https://github.com/kendz0/ticket-summarizer).
  ```

- [ ] **Step 3: Verify the page is visible**

  Open the returned Confluence page URL in a browser and confirm the content renders correctly.
