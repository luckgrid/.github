# Pull request comment profiles

Portable authoring examples for people and tools. These are not native
GitHub comment forms, execution permissions or a replacement for a
repository's review contract. Use the repository's applicable fields and
omit private references, secrets and machine-specific data.

Keep current Human next and Agent next in the PR description, once each.
Comments record events and evidence, not a second current-state register.
Use non-closing references unless the owning workflow explicitly permits
automatic closure. A suggestion is not authority to edit or land.

## Work claim

Portable attempt / lease marker for multi-worker sessions. Paste as an
ordinary comment (HTML comment line, then one line of prose). Not a native
GitHub form. Fill every field; omit nothing required by the shared protocol.

```markdown
<!-- work-claim v0 work=<owner>/<repo>#<n> lens=<review|security|write|restack|land> head=<sha7> worker=<role>@<harness> attempt=att_<uuidv7> token=<n> state=<claimed|working|candidate|abandoned> until=<UTC> -->
One-line prose: what this attempt covers and who holds the lease.
```

Required fields: `work`, `lens`, `head`, `worker`, `attempt`, `token`,
`state`, `until`. Set `token` to one plus the highest prior claim on the
same work and lens. Move `state` as the attempt progresses. A newer claim
on the same work and lens supersedes an older one.

## Work receipt

Portable run marker for one operation. Paste as an ordinary comment (HTML
comment line, then one line of prose). Not a native GitHub form. Record
success only after provider read-back.

```markdown
<!-- work-receipt v0 work=<owner>/<repo>#<n> attempt=att_<uuidv7> run=run_<uuidv7> op=<review|fix|restack|ready|land|close|comment> phase=<planned|authorized|attempted|confirmed|verified> outcome=<succeeded|failed|refused|cancelled|interrupted> head=<sha7> result=<short> evidence=<url> -->
One-line prose: phase reached, outcome, and how to recheck (name a delta range when useful).
```

Required fields: `work`, `attempt`, `run`, `op`, `phase`, `outcome`,
`head`, `result`, `evidence`. Prefer linking the evidence URL to the
head-pinned review or the commit that produced the new head.

## Review and recheck

```markdown
## Review — independent

- Lens: review | security
- Exact head:
- Range reviewed: `<base>..<head>` (or prior-reviewed..<head> for a delta)
- Independence: I did not author this range
- Ref:
- Role / harness:
- Base:
- Scope:
- Verdict: clean at this head | needs changes | blocked on <owner decision>

### Findings

| ID | Severity | Location | Finding and acceptance |
| --- | --- | --- | --- |
| | | | |

### Verification

- Checks and evidence:
- Not verified:

### Next

- Required remediation or owner action:
```

For a recheck, name the prior review, previous head, successor head and
delta scope. Preserve existing finding IDs and severity vocabulary.
Use inline review comments or suggestions for local findings and one
review submission for the overall verdict. Anchor to the exact reviewed
revision. If the review API is unavailable, report the limitation and use
a head-pinned ordinary comment only when authorized; do not imply approval.

## Remediation

```markdown
## Remediation — round N

- Ref:
- Review:
- Previous head:
- Current head:
- Role / harness:

| Finding | Disposition | Commit | Evidence |
| --- | --- | --- | --- |
| | | | |

### Verification

- Checks and evidence:
- Not verified:

### Next

- Independent recheck or unresolved owner decision:
```

Use the owning review contract's dispositions. Explain any declined or
deferred finding. Do not resolve another reviewer's finding by assertion.

## Handoff and progress

```markdown
## Handoff — <outcome>

- Ref:
- Role / harness:
- Recipient:
- Base / head:
- Scope:
- Completed:
- Remaining:
- Checks / evidence:
- Recovery or blockers:
- Human next:
- Agent next:
```

A progress update uses the same fields, with only material changes. The
receiving worker revalidates all refs and permissions before mutation.

## Audit, maintenance, operations and closeout

```markdown
## Operation — <outcome>

- Profile: audit | maintenance | operations | closeout
- Ref:
- Role / harness:
- Target / revision:
- Authority:
- Observed:
- Actions (or none):
- Verification / evidence:
- Not verified:
- Recovery / remaining gaps:
- Human next:
- Agent next:
```

An audit is read-only unless a separate authorized scope admits changes.
An operations receipt distinguishes attempted, applied and verified
effects. A completed comment may have both next fields set to none.

## Decision and question

```markdown
## Decision or question — <topic>

- Ref:
- Owning record:
- Evidence:
- Question or recorded decision:
- Options (for a decision request):
- Recommendation (for a decision request):
- Blocks:
```

Record enduring decisions in their owning source and link them here.
Do not copy private records into public repositories.
