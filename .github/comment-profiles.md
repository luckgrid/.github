# Pull request comment profiles

Three comment shapes for reviewing, handing off and merging a pull
request. They're ordinary comments, not GitHub forms or permissions.
Post one comment per action. Keep private references, secrets, hostnames
and account identifiers out of every comment.

The comments are the record. The pull request description holds what the
change is and how it was verified, not whose turn it is.

## Review

```markdown
Review · <provider> · <model>

Exact head: `<full sha>`. Scope: full PR | delta `<old sha7>..<new sha7>`.

| ID | Severity | Location | Finding and acceptance |
| --- | --- | --- | --- |
| R1-01 | High | `path/to/file:42` | What's wrong, and what would close it. |

Read: <files or delta read statically>.
Ran: <checks and negative cases, with results>, or "none".
Couldn't run: <checks, and why>.

Next: <one line from the handoff list>
```

When nothing is at Medium or above, replace the table with "No finding at
Medium or above." Keep finding IDs stable across rechecks, and name the
previous head when reviewing a delta. The reviewer must not have written
the head's last change. Say which findings come from reading the code and
which from checks that were actually run.

## Handoff

Every comment that hands work on ends with exactly one `Next:` line, as
its last line, naming the next actor at the exact head:

- `Next: R — review at <sha7>`
- `Next: M — fix <finding IDs> at <sha7>`
- `Next: M — merge at <sha7>`
- `Next: owner — <one decision>`
- `Next: none — merged <sha7>`
- `Next: none — closed`

`R` reviews. `M` fixes findings, runs the native checks and merges.
`owner` is the repository owner. After a fix, `M` hands the pull request
back with `Next: R — review at <sha7>`.

The latest comment containing a `Next:` line is authoritative. Each actor
acts only on pull requests whose latest `Next:` line names it at the
current head, and a new push makes an older `Next:` line stale. Put any
generated attribution before the `Next:` line, never after it.

## Merge

Post an intent comment before merging and an outcome comment after. Each
starts with a `work-receipt v0` marker.

Intent:

```markdown
<!-- work-receipt v0 work=<owner>/<repo>#<n> op=land phase=intent head=<sha7> base=<sha7> method=squash -->
Merge intent at exact head `<full sha>`: the clean review, the checks run
at this head, the base tip, and the expected tree.

Next: M — merge at <sha7>
```

Outcome:

```markdown
<!-- work-receipt v0 work=<owner>/<repo>#<n> op=land phase=verified outcome=succeeded head=<sha7> result=merged-<sha7> evidence=<commit url> -->
Merge read-back:
- Parent: one, equal to the recorded base tip.
- Tree: matches the expected merge of the head into the base.
- History: the merge commit is on the base branch's first-parent history.
- Branch: the head branch is gone.

Next: none — merged <sha7>
```

Merge with the head pinned to the full SHA, for example
`gh pr merge --squash --match-head-commit <full sha>`. If a read-back check
fails, record `outcome=failed` with the check that failed, and hand the
pull request to the owner.
