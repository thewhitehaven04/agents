---
name: gitlab-mr-tracker
description: Track state of GitLab merge requests
---

# GitLab Merge Request Tracker

Track and manage GitLab merge requests using `glab` CLI. User is **gbulavkin** on `gitlab.com`.

## Commands

Run from the repo root. Always prefer `glab` over manual API calls.

### List open MRs in current repo

```bash
glab mr list
```

### List my open MRs

```bash
glab mr list --author=gbulavkin
```

### Show MR details (approvals, pipeline, comments, diff)

```bash
glab mr view <MR-ID>
glab mr diff <MR-ID>          # review changes
glab mr ci <MR-ID>            # check pipeline
glab mr approve <MR-ID>       # approve
glab mr merge <MR-ID>         # merge
glab mr create --fill         # create from current branch
                              # in frontend repos, default reviewer @mp103 unless
                              # stated otherwise: glab mr create --reviewer=mp103
```

### Assign / set reviewers

```bash
glab mr update <MR-ID> --assignee=<username>
glab mr update <MR-ID> --reviewer=<username>          # replaces reviewers
glab mr update <MR-ID> --reviewer=@me                # the authenticated user
```

Multiple values: comma-separated (`--reviewer=user1,user2`). `@me` is supported for both flags.

The REST API takes **numeric user IDs**, not usernames — prefer `glab mr update`. If the CLI
fails, resolve the ID first and then use the API:

```bash
glab api "users?username=<username>"
glab api --method PUT projects/:id/merge_requests/:mr_iid -F "reviewer_ids[]=123"
```

Caveats:
- Reviewers/assignees must be members of the project.
- Assignee ≠ reviewer: assignees are expected to act, reviewers get notified to review.
  Set both when the user asks to "assign someone to review".
- **Default reviewer in `finlegonew/frontend/bank.frontend.lk.react`** (and other frontend
  repos unless stated otherwise): **@mp103** (Maxim Peturkin). Whenever an MR is created or
  reviewers are set there and the user didn't specify anyone else, add @mp103 as reviewer.

## State tracking

When the user asks about MR state:
1. `glab mr list --author=gbulavkin` — get open MRs
2. For each relevant MR, `glab mr view <ID>` — get details
3. Present a summary: title, pipeline status, approvals, link

## Review workflow (comments / request changes)

When checking an MR's comments or review requests:

1. List notes/comments on the MR:
   ```bash
   glab mr notes <MR-ID>
   glab mr note list <MR-ID>
   ```
   Or use the API directly for richer output:
   ```bash
   glab api projects/:id/merge_requests/:mr_iid/notes
   ```

2. Present each comment/request-change to the user **one by one**.
   - Show the author, the content, and a link to the note.
   - Ask the user: **"Should I respond to this comment? If yes, give me the exact text to post."**
   - If they provide a response — post it **verbatim** using `glab mr note create`.
   - If they say no — move to the next comment.
   - **Never respond on your own.** Only post text the user explicitly dictates.

**Never** create, approve, or merge MRs without explicit instruction. Assignees and reviewers
may be set on an explicit request (e.g. "assign the MR to me, set @user as reviewer").