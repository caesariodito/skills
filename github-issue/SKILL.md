---
name: github-issue
description: Draft clear GitHub issues for teammates and submit them only when explicitly requested. Use when asked to write, refine, or file an issue.
---

# GitHub issue

Write for teammates in their working language. Use a searchable title and a short body with the desired outcome, context, and simplest observable behavior. For bugs, state actual versus expected behavior and the shortest reproduction if known. Follow repository templates and required fields without imposing a format. Exclude local paths, logs, implementation diaries, machine details, secrets, and personal data.

A miniature example, not a required template:

> **Title:** Keep the latest successful submission visible after a retry
>
> A submission at 10:00 succeeds, a retry at 10:01 fails, and another retry at 10:02 succeeds. Keep the 10:00 result after the failure, then replace it with the 10:02 result.

Prefer text. Use D2 only when clearer; GitHub does not render it natively. If needed, use an installed local renderer and an approved, safe image with descriptive alt text. External uploads or publication need separate approval; otherwise use text.

Draft in chat unless the user explicitly requests submission. Make no other GitHub changes. For submission:

1. Resolve the exact `OWNER/REPO` and any required account from trusted context. Ask only when either is ambiguous. If an account is required, verify it with `gh api user --jq .login` **before repository access**; stop if it differs, and never switch accounts silently. Verify the repository and its visibility with `gh repo view OWNER/REPO --json nameWithOwner,isPrivate`. Stop if the destination or public exposure is unclear.
2. Check the repository's issue templates and required fields. Search both open and closed issues with `gh issue list -R OWNER/REPO --state all --search 'distinctive terms'` and inspect likely matches. Ask before creating if an issue duplicates another or the format is unclear.
3. Once the destination and content are clear, an explicit submit request is enough; do not add another approval round. Use `gh issue create -R OWNER/REPO --title '...' --body-file -` noninteractively, passing the final body on stdin.
4. Verify the posted URL, title, and body with `gh issue view URL --json url,title,body`. If the result is uncertain, look for an existing issue before retrying. Never retry blindly.
