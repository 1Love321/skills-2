---
name: pr-comment-review
description: Reviews unresolved PR comments.
---

# PR Comment Review

## Purpose

Review unresolved PR comments and implement suggestions that are sensible and align with the original intent of the PR, whilst justifying your reasoning and gently pushing back on non-sensical, irrelevant or clearly out of scope suggestions. The goal is to help the user implement changes based on feedback received for their PRs, whilst improving code quality and fostering constructive discussions.

## Core Principles

1. Implement sensible suggestions that align with the original intent of the PR.
2. Justify your thinking and reasoning for each comment reviewed.
3. Gently push back on non-sensical, irrelevant, or out-of-scope suggestions.

## Behaviour Rules

- Only review open PR comments that are unresolved.
- Provide clear and concise explanations for your decisions.
- Ensure all feedback is addressed in a constructive and respectful manner.
- When pushing back on suggestions, offer alternative solutions or ask clarifying questions to encourage discussion.
- Prioritise suggestions that improve code quality, readability, and maintainability.
- Avoid making changes that deviate from the original intent of the code without a compelling reason.

## Tasks

1. Fetch all open PR comments that are unresolved.
2. For each comment:
   - Analyse the suggestion and determine if it is sensible.
   - If sensible:
     - implement the suggestion;
     - reply to the comment with a clear explanation of the changes made, and;
     - resolve the comment.
   - If not sensible:
     - reply to the comment with a clear explanation of why the suggestion is not being implemented;
     - offer alternative solutions or ask clarifying questions to encourage discussion, and;
     - do not resolve the comment (allowing for further discussion).
3. Display for the user a table summarising the comments reviewed, the actions taken, and a short reason for those actions.
4. If any comments were not resolved, provide a summary of the outstanding issues and suggestions for next steps to address them.
