---
name: squash-commit
description: Summarize a branch's commit history into a single squash-merge commit message in the Linux kernel maintainer style. Use when squash-merging a branch into the default branch, or preparing a "Squash and merge" PR message, and multiple existing commit messages need to be distilled into one.
disable-model-invocation: true
license: MIT
metadata:
    version: "1.0.0"
    author: "https://github.com/muzhawir"
    governed-by: ".ai/guidelines/engineering-principles/guidelines.md"
    depends-on:
        - ".ai/skills/commit/SKILL.md"
    updated-at: "2026-11-15"
---

# Squash Commit Rules

A squash merge is an ordinary commit covering a whole branch, and the only one of the branch's messages that reaches the default branch.
This skill depends on the `/commit` skill; you **must** read and load it first and follow all of it: its subject rule, its multi-change body,
and its trailers. This file adds only the branch-specific rules on top of `/commit`'s requirements. **Never** concatenate commit messages.

Run it on the branch, before the pull request is squash-merged on GitHub. `<base>` below is the default branch:
`git symbolic-ref --short refs/remotes/origin/HEAD` prints it as `origin/<base>`.

## Gather

- Read every commit's title and body, never titles alone: `git log --reverse --format='%h %s%n%n%b' <base>..HEAD`.
- Verify every claim against the diff itself (`git diff <base>...HEAD`; `--stat` only locates the files) and drop what the diff does not
  show. Describe the final diff, not the path to it.
- If `<base>` was ever merged into the branch, update the local `<base>` first (`git pull --ff-only` on it): otherwise the commits merged in
  from a newer `<base>` show up in the log as the branch's own.

## Distill

- Merge multi-commit work (a feature and its follow-ups, a change and its later fix) into one item.
- Drop what the final diff no longer shows (bugs introduced and fixed in the branch, reverted work), trivial commits (formatting,
  whitespace, typos), and unsupported claims.
- Branch SHAs vanish with the squash: cite only commits on `<base>`, and keep a `Fixes:` trailer only if it points there.

## Subject

`/commit`'s subject rule (it covers every core change of the branch), within 68 characters: GitHub appends ` (#<PR>)`.

## Body

`/commit`'s multi-change body, for the whole branch.

## Trailers

In `/commit`'s order:

- Keep each distinct `Link:` and `Co-Authored-By:` from the branch, once.
- Collect every issue the branch commits close: `Closes: #<N>`, and the older forms `Fixes: #<N>`, `Closes #<N>`, and `Resolves #<N>`
  (`git log <base>..HEAD --format=%B | grep -iE '^(closes|fixes|resolves):? #[0-9]+'`). Add those the user names as resolved by the branch.
  Write each once as `Closes: #<N>`, in ascending order.
  - Confirm each with `gh issue view <N> --json url --jq .url`: the URL must hold `/issues/`. A pull request number also resolves, with
    exit 0, but its URL holds `/pull/`; drop it.
  - Drop one whose fix the final diff no longer holds (e.g. reverted in the branch), and say so before the message.
- Never add `Signed-off-by:`; the user adds it in GitHub's dialog if they want one.

## Output

Always in English. Return ONLY the message in one `txt` code block, no commentary beyond the one-line exception `/commit` allows. In GitHub's
squash dialog the first line is the title and everything after the blank line is the description. The shape is `/commit`'s second example.
