# Working on The Clean Coder's Playbook

## Plan work in GitHub Issues

Use the repository’s [issues](https://github.com/kopsha/clean-coder-playbook/issues)
as the source of truth. Set **Priority** and **Type** directly on each issue.
These are native issue fields. No GitHub Project is required.

Work on one issue at a time. Finish active work first. When choosing the next
issue, take the highest-priority one that is ready and unassigned. For ties,
follow the editing sequence recorded in the issues.

| Priority | When to use it |
| --- | --- |
| Urgent | Genuinely time-sensitive work that needs immediate attention |
| High | Work that should come first, such as establishing a chapter’s argument |
| Medium | Work that develops the argument or helps readers follow it |
| Low | Work best done after the main edits, such as the final read-through |

| Type | Example |
| --- | --- |
| Feature | Add a new language guide |
| Task | Rewrite an introduction or review a chapter |
| Bug | Fix a broken link or an incorrect code example |

Use the repository’s existing labels to describe the nature of the work.
Check available labels and their descriptions before creating or updating
an issue. Apply multiple labels when relevant. Avoid duplicating priority,
issue type or workflow status through labels.

Before creating an issue, check for existing work. Name the affected file,
explain what the reader should gain and include a short checklist of
acceptance criteria. For a sequence of edits, link the earlier issues from
the final review issue.

## Write a programming handbook

The Markdown files in [`docs/`](docs/) form the book. Its purpose is to
teach teammates how to write better software.

For the first editorial pass, write as dryly and concisely as possible.

- List principles directly.
- Explain reasoning when it is not obvious.
- Include relevant trade-offs and exceptions.
- Use small code examples where helpful.
- Avoid storytelling, rhetorical questions and conversational prose.
- Remove repetition and filler.

Prioritise technical accuracy, clarity and completeness. Preserve the
author's technical judgement. Verify quotations and attributions against
primary sources.

Use the [README](README.md#work-on-the-book) to preview the book and run
the strict build. Check any links you changed in the preview.
