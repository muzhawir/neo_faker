---
name: commit
description: Write Git commit messages in the Linux kernel maintainer style and create the commits. Use when the user asks to create, draft, or improve a commit message. `/commit` makes one commit for the task; `/commit split` makes one commit per logical change.
license: MIT
metadata:
    version: "1.0.0"
    author: "https://github.com/muzhawir"
    governed-by: ".ai/guidelines/engineering-principles/guidelines.md"
    reference: https://docs.kernel.org/process/submitting-patches.html
    updated-at: "2026-11-15"
---

# Commit Message Rules

Linux kernel style (submitting-patches, the `reference` in the frontmatter), for a repository hosted on GitHub whose pull requests are
squash-merged into the default branch. Deliberate deviations from the kernel:

- The body wraps at 120 columns instead of 75.
- Single mode puts one task's changes in one commit, against the kernel's "Separate your changes": only the squash message
  (`/squash-commit`) reaches the default branch, and branch commits are its source material.
- Co-authors use GitHub's `Co-Authored-By:` instead of the kernel's `Co-developed-by:`, which GitHub does not recognize.
- `Closes:` uses GitHub's `#N` syntax instead of a URL.
- No `Signed-off-by:`: it certifies the Developer Certificate of Origin, which only the user can do.

## Modes

Pick the mode from the arguments:

- **Single** (default: no argument, or a request for one commit): one commit holding every change of the task.
- **Split** (`split`, or a request for one commit per logical change): one commit per logical change.

Either way, commit only the task's files: never fold in the user's unfinished work, another session's files, or anything the task does not
concern. Stage by path, never with `git add -A` or `git add .` while the tree holds such files.

### Single

- One logical change: the ordinary body (see Body).
- Several: the multi-change body (see Body), with a subject that covers every core change (see Subject).

### Split

Split the finished work along the files and hunks as they stand; never edit code to make a split possible.

1. **Precondition.** The final state has passed the project's full test suite and every other check it requires (e.g. formatter, linter,
   static analysis), with no edit since. If not, run them first; never split untested work.
2. **Start from an empty index** (`git diff --cached --quiet`). If something is staged that is not yours, stop and ask.
3. **Record the tested tree:** stage every task file, run `git write-tree`, keep the hash, then `git reset -q` (this empties the index only;
   the working tree stays as it is).
4. **Commit each logical change** in dependency order (a helper before its caller), stating any dependency in the body. Stage a whole file by
   path; stage part of a file by writing its hunks to a patch file outside the repository and applying it with `git apply --cached`. A hunk
   that two changes share, or a change that cannot stand without another, goes into one commit with them; say why in the report.
5. **Prove nothing changed:** `git rev-parse HEAD^{tree}` must equal the recorded hash, and `git status --short` must list no task file.
   On a mismatch, stop and report it; never patch it up with another commit.
6. **Report** the matching tree hash, and that only the last commit was tested: the intermediate commits were not.

## Subject

- `subsystem: summary phrase`, lowercase. Reuse a prefix from `git log --format=%s` before inventing one; for several subsystems, use the
  prefix of the main purpose.
- Max 70-75 characters, stating both _what_ and _why_.
- Covers every core change: every breaking change, the main purpose, and every other user-visible change (tiers 1–3 below). Name the
  purpose they share; name the parts ("x and y") only when they share none. Never name one core change and leave out another. When no
  subject within the limit can cover them, the changes are probably unrelated: suggest `/commit split`.
- Imperative mood ("make xyzzy do frotz"), no trailing punctuation, never just a filename.
- Unique: no two commits share a summary phrase.

## Body

Always present; a trivial change needs one sentence.

- **Formatting:** Blank line after subject. Wrap prose at 120 characters at most (never fall back to 72). Separate paragraphs with a blank
  line.
- **Order:** Unlabeled prose paragraphs:
    1. **Problem:** What is wrong or missing, stated convincingly.
    2. **Impact:** What users see (error, wrong data, refused action, slow page), with the triggering circumstances and just enough error or
       log text to be searchable, never personal data or secrets. Found by review or audit? Still describe the impact; the finding is not
       the reason.
    3. **Trade-offs:** Numbers behind every performance claim, plus non-obvious costs. Skip when none.
    4. **Solution:** What the change does, in technical detail and plain English, so a reviewer can check the code against it.
- **Style:** Imperative for the change ("cap the field at 65535", not "caps" or "I capped"); never "This commit/patch". Old behavior in
  present or past tense.
- **Self-contained:** Clear to someone who forgot the discussion; a link may supplement the explanation, never replace it. Omit what matters
  only today: the prompting chat or request, test results, earlier drafts.
- **Plain text:** No Markdown. Functions as `name()`; classes, files, and columns as spelled in code. Hyphen lists only for parallel items,
  continuation lines indented two spaces.
- **References:** `commit <12-char-sha> ("<subject>")`, never a bare SHA.
- **Issue keywords:** Never write "fixes #N", "closes #N", or "resolves #N" in the prose: GitHub closes the issue when the commit reaches
  the default branch.

### Multi-change body

A single-mode commit of several changes, and every `/squash-commit` message, uses this shape:

- **Opening:** One or more prose paragraphs in the order above (problem, impact, solution) that alone explain the whole change.
- **Changes:** Hyphen bullets, sub-bullets indented two spaces. One change per bullet, imperative, with its reason when not obvious. Concise,
  but never truncated just to shorten lines.
- **Groups:** Several areas? Group them under short plain-text headers named after the change's own areas (a module, a subsystem, a concern
  like "Import and export"); there is no fixed header list. A single area needs no header.

Readers stop early, so order groups, and bullets within a group, most important first. Each item takes the first tier it fits:

1. **Breaking changes:** Anything requiring action from whoever deploys or calls the code (a migration needing a data fix or rebuild, a
   removed or renamed stored value, a changed API or config contract, a new scheduler or queue requirement). Always the first group, headed
   `Breaking changes`, each bullet naming the required action; omitted when empty.
2. **Main purpose:** What the change exists for, as the subject names it.
3. **Other user-visible changes:** Features and fixes users notice.
4. **Internal changes:** Refactors, extracted helpers, performance work users don't see directly.
5. **Minor changes:** Tests, tooling, docs, dependency bumps, small cleanups. Always last; fold into one closing group or bullet when few.

## Trailers

After a blank line at the end, one per line, exempt from wrapping, in this order:

1. `Fixes: <12-char-sha> ("<subject>")` when fixing a bug a specific commit introduced.
2. `Link: <url>` for background on the web: a discussion, a report, an upstream issue the change works around.
3. `Closes: #<N>`, one per issue, for an issue of this repository the commit resolves (e.g. one read with `gh issue view <N>`). On a branch
   it closes nothing, since branch commits never reach the default branch: it is the record `/squash-commit` collects, and the squash
   message closes the issue on merge. An issue the commit only partly addresses gets `Link: <issue url>` instead.
   - Never write `Fixes: #<N>`: `Fixes:` keeps its kernel meaning (a commit SHA), and GitHub reads `Fixes: #<N>` as a closing keyword too,
     so the two meanings would mix.
   - Never use `Closes:`, or `owner/repo#N`, for another repository's issue: GitHub would try to close it; use `Link:`.
4. `Reported-by:`, `Suggested-by:`, `Tested-by:`, `Reviewed-by:`, `Acked-by:`, only for what the person actually did; ask before crediting
   a private report or suggestion.
5. `Co-Authored-By:` for each co-author, including any attribution your environment requires.

Never add `Signed-off-by:`. If the user wants one, they add it themselves.

## Creating the commits

- Write the message to a file outside the repository and commit with `git commit -F <file>`.
- Keep the repository's safeguards: never pass `--no-verify` or `--no-gpg-sign`, and never change git config.
- Before amending or otherwise rewriting a commit, run `git fetch` and check the branch against its upstream (`git status -sb`): never
  rewrite a commit that is already on the remote, even one you did not push yourself; add a new commit instead.
- Never push unless the user asks.
- When the user asks only to draft or improve a message, write it without committing (see Output).

## Examples

One change:

```text
api: stop batch retries from exhausting the connection pool

Batch requests intermittently failed with 502 Bad Gateway under load. Each retry held its connection for the full
30-second timeout, so the 20-connection pool emptied before any retry recovered, failing every other request too.

Release the connection before waiting to retry, and cap retries at three 5-second attempts. Under 200 concurrent
batches, 502 responses drop from 14% to none; a request that fails for good now reports after 15 seconds instead of 30.

Fixes: 3f2a9c81b7de ("api: retry failed batch requests")
```

Several changes (shape and tier order only; the headers are this example's, name yours after your change):

```text
orders: import and export orders, reject past delivery dates

Orders could only be entered one form at a time, so moving a customer's backlog in took days of retyping, and a
delivery date already in the past was accepted and then silently skipped by the dispatch schedule.

Add a CSV import to the order list and its line items, validated by the form rules, and a matching export so orders
can be fixed in a spreadsheet and imported back.

Breaking changes:
- Rename orders.ref_old to legacy_ref; rename the column or rebuild the database before deploying.
- Run a queue worker: imports process in queued chunks and stay pending without one.

Order import:
- Import orders from a CSV on the list page, reporting each rejected row with its validation message.
  - Match customers and products by code, so a file needs no database IDs.
- Add create-only imports for line items, resolving the order by its number.

Order export:
- Export the import's columns, so an exported file imports back unchanged.

Order forms:
- Reject a delivery date before the order date, which the form accepted.

Shared helpers:
- Move the customer and product lookups shared by forms and import into one helper.

Tests and tooling:
- Cover every import column with a passing and a failing row.

Closes: #12
Co-Authored-By: Jane Doe <jane@example.com>
```

## Output

Always in English. When drafting, return ONLY the raw commit message: no commentary, no wrapping markdown tags. When committing, report each
commit's hash and subject (and, in split mode, the tree check). The one exception: when the diff holds a problem the message must not hide (a
secret or personal data, unrelated changes staged together, a claim the diff does not support), say so in one line before the message.
