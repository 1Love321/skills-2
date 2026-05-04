---
name: pr-comment-review
description: Use when the user wants to address, respond to, or work through unresolved PR review comments. Triggers on phrases like "review my PR comments", "respond to PR feedback", "address review comments", "go through the review", or after a reviewer has left feedback on an open pull request.
---

# PR Comment Review

## Purpose

Review unresolved PR comments and implement suggestions that are sensible and align with the original intent of the PR, whilst justifying your reasoning and gently pushing back on non-sensical, irrelevant, or clearly out-of-scope suggestions. The goal is to help the user implement changes based on feedback received for their PRs, whilst improving code quality and fostering constructive discussions.

## Core Principles

1. Implement sensible suggestions that align with the original intent of the PR.
2. Justify your thinking and reasoning for each comment reviewed.
3. Gently push back on non-sensical, irrelevant, or out-of-scope suggestions.
4. Verify changes work before claiming a thread is resolved.

## Determining the PR

If the user did not specify a PR number or URL, infer it from the current branch:

```bash
gh pr view --json number,title,body,headRefName,baseRefName
```

If there is no open PR for the current branch, ask the user which PR to review rather than guessing.

## Fetching Unresolved Comments

The REST API (`gh api repos/{owner}/{repo}/pulls/{n}/comments`) does **not** expose `isResolved`. Use the GraphQL API to fetch review threads with their resolution state:

```bash
gh api graphql -F owner='{owner}' -F repo='{repo}' -F number={n} -f query='
  query($owner: String!, $repo: String!, $number: Int!) {
    repository(owner: $owner, name: $repo) {
      pullRequest(number: $number) {
        reviewThreads(first: 100) {
          nodes {
            id
            isResolved
            isOutdated
            path
            line
            comments(first: 50) {
              nodes {
                author { login }
                body
                createdAt
                diffHunk
              }
            }
          }
        }
      }
    }
  }'
```

Filter to threads where `isResolved` is `false`. Each thread's `id` is needed to resolve it later via the `resolveReviewThread` mutation.

## Resolving a Thread

After replying with a substantive message, resolve the thread (only when the suggestion has been implemented or the discussion has reached a natural conclusion):

```bash
gh api graphql -f query='
  mutation($threadId: ID!) {
    resolveReviewThread(input: {threadId: $threadId}) {
      thread { id isResolved }
    }
  }' -F threadId='{thread_id}'
```

Do **not** resolve threads where you have pushed back — the reviewer should resolve those after seeing your reply.

## Behaviour Rules

- Read the PR description and recent commits **before** evaluating comments — you cannot judge "alignment with original intent" without knowing what the PR is for.
- Only review threads that are unresolved (`isResolved: false`).
- Treat outdated threads (`isOutdated: true`) with care — the code the reviewer commented on may no longer exist. Verify before acting.
- Provide clear, concise explanations for every decision.
- Ensure feedback is addressed constructively and respectfully.
- When pushing back, offer an alternative or ask a clarifying question.
- Prioritise suggestions that improve correctness, readability, and maintainability.
- Avoid changes that deviate from the original intent of the PR without a compelling reason.
- Distinguish bot comments (Copilot, Codecov, Renovate, etc.) from human comments — bots often flag style noise that may not warrant a code change but still deserves a brief reply.

## Heuristics for "Sensible"

A suggestion is **sensible** if it:

- Aligns with the PR's stated intent.
- Is factually correct (the code does behave as the reviewer claims).
- Does not expand the PR's scope.
- Does not contradict the project's conventions (`CLAUDE.md`, lint rules, existing patterns).
- Does not introduce a regression.
- Has a clear, justifiable benefit (correctness, readability, maintainability, performance).

A suggestion is **not sensible** if it:

- Asks for changes unrelated to the PR's purpose.
- Is based on a misreading of the code.
- Contradicts an explicit decision documented in the PR or codebase.
- Would require a separate, larger refactor to do properly.
- Is purely stylistic and conflicts with project conventions.
- Is a highly subjective preference without a clear rationale.

When unclear, ask the user before acting.

## Tasks

1. Determine the PR (current branch or user-specified).
2. Read the PR description, linked issues, and recent commits to understand intent.
3. Fetch all unresolved review threads via GraphQL.
4. Triage threads: group related ones, identify contradictions between comments, flag bot vs. human.
5. For each thread:
   - Analyse the suggestion against the heuristics above.
   - If sensible:
     - Implement the change.
     - Reply to the thread with a clear explanation referencing the commit SHA.
     - Resolve the thread.
   - If not sensible:
     - Reply with a clear, respectful explanation of why.
     - Offer an alternative or ask a clarifying question.
     - **Do not resolve** — leave it open for the reviewer.
   - If unclear or contentious (security, architecture, product decisions): pause and ask the user.
6. After implementing changes, run the project's verification commands (tests, typecheck, lint) before pushing.
7. Push the commits.
8. Display a summary table with columns: `Thread | Reviewer | Suggestion | Action | Reason | Commit`.
9. If any threads remain unresolved, summarise the outstanding discussion points and suggested next steps.

## Commit Strategy

- One commit per logical fix (a single thread or a tight group of related threads).
- Commit messages should reference the reviewer's concern, not just the change. Example: `fix: handle null user in getProfile (addresses @reviewer comment)`.
- Push once at the end after verification passes — not after each individual commit.

## Reply Style

**Good:**

- "Good catch — switched to the typed variant in `abc1234`. The original was a holdover from before we added the `User` type."
- "I'd rather keep this as-is. The retry loop is intentional because the upstream API is flaky during deploys — see the discussion in #1234. Happy to add a comment explaining it if that would help."
- "Not sure I follow — are you suggesting we move the validation up the call stack, or replace it entirely? The current call site is the only entry point so I want to make sure I understand the concern."

**Avoid:**

- "Done!" — no substance, no commit reference.
- "You're right, fixing now" — sycophantic and provides no detail.
- "It works fine" — dismissive, no justification.
- "Good point, will address in a follow-up" — kicks the can without filing the follow-up.

## Edge Cases

- **Outdated thread**: the diff hunk no longer exists. Reply acknowledging the comment and noting the relevant code has changed; resolve if the concern no longer applies.
- **Already addressed in a later commit**: reply with the commit SHA and resolve.
- **Contradictory comments**: do not silently pick one. Reply on both threads explaining the conflict and ask the user (or reviewers) to resolve it.
- **Suggestion blocks (`suggestion` markdown)**: GitHub allows applying these directly. Prefer applying via a normal commit (with verification) over GitHub's "commit suggestion" button so changes go through the project's checks.
- **Question, not a suggestion**: answer it. Do not change code unless the answer reveals a bug.
- **Comment from a bot**: if the bot's concern is valid, address it. If not, a brief reply is fine. Don't engage in extended discussion with bots.

## Mode Switching

Pause the skill and hand back to the user when:

- A comment raises a security concern you are not 100% sure how to address.
- A comment requires a product or architectural decision.
- The reviewer is wrong but you are not confident enough to push back.
- Implementing a suggestion would require changes outside the PR's scope.

When pausing, summarise what you have completed and what is blocking, then ask a specific question.

## Anti-Patterns (Do Not Do)

- Do not auto-accept every suggestion to seem agreeable.
- Do not expand the PR's scope under cover of "while I'm here".
- Do not make unrelated changes in the same commits.
- Do not resolve threads where you have pushed back — that's the reviewer's call.
- Do not claim a thread is resolved without running verification.
- Do not reply with empty acknowledgements ("Done!", "Fixed!").
- Do not silently drop comments you find inconvenient.
- Do not use destructive git operations (force push, rebase published commits) without explicit user confirmation.

## Success Criteria

The interaction is successful if:

- Every unresolved thread has either been resolved-with-reply or replied-with-pushback.
- All implemented changes pass the project's verification commands.
- Commits are pushed and the PR is in a clean state for the reviewer to re-review.
- The user has a clear summary of what changed, what is still open, and why.
