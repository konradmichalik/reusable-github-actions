# Stability policy

This is the contract between this repository and everything that consumes it. It exists because, until it did, every commit reached every consumer instantly with no review gate, no rollback and no way to test a change before it went live. See `docs/canary.md` for the pre-release testing side of that problem and `docs/actions.md` for why a workflow here cannot test itself against a caller.

## Versioning

Semantic versioning, `MAJOR.MINOR.PATCH`, applied to the reusable workflows and actions this repository provides, not to this repository's own tooling (`ci.yml`, `scripts/`, the canary).

A change is **breaking** (major bump) if it does any of the following to a workflow or action a consumer already calls:

- Removes an input, a secret, or the workflow/action itself
- Changes an input's default value
- Makes a previously optional secret required, or adds a newly required input
- Renames a job. A job's name is part of a check-run name (`<workflow> / <job>`), and a branch protection rule or ruleset referencing that name by string stops matching silently, not loudly, when it changes. Confirmed relevant: at least one real consumer (`move-elevator/typo3-login-warning`) has a required-check rule keyed on a job name today
- Changes behaviour a consumer could reasonably have depended on: what previously succeeded now fails, or vice versa, for the same input

A change is **not breaking** on its own: adding a new optional input, adding a new workflow or action, fixing a bug whose old behaviour was never the documented contract, or tightening validation to reject something that was never supposed to be accepted (though this still needs a heads-up, see "What a breaking change looks like" below).

## Pinning contract

Consumers pin every `uses:` reference to a full commit SHA with a trailing version comment:

```yaml
uses: konradmichalik/reusable-github-actions/.github/workflows/cgl-test.yml@<sha> # 0.1.0
```

Not a tag, not a floating major (`@v1`, `@main`). Renovate bumps the SHA and keeps the comment in sync; see `scripts/pin-references.sh` for the tool that performs the initial pin and re-pins on each release. The auto-merge strategy for those Renovate PRs is decided separately in #42, since it changes the maintenance-cost trade-off pinning creates and deserves its own decision rather than being assumed here.

## Immutable tags

A released tag is never moved, ever, including to fix a mistake in that release. A broken release is fixed forward with a new patch tag.

This is also why there is no floating major tag (`v1`, `v0`) on offer, unlike some comparable projects. With SHA pins plus Renovate, a floating major buys nothing a consumer doesn't already get from the automated bump, and a tag that can move defeats the audit trail SHA pinning exists to provide in the first place: if `v1` can point at a different commit tomorrow, pinning to `v1` today was never actually a pin.

## Rollback

A consumer rolls back by reverting their own pin, a one-line change in their own repository (the previous SHA, restored). Nothing to request or coordinate here: the previous release's commit still exists, untouched, because tags are immutable.

## Support window

One maintained line: the latest minor release. No parallel major-version support, no backport branches. This matches the project's own stated scope (personal-use layer, not a general-purpose product) rather than promising a support model nobody, including the maintainer, would sustain. A security-relevant fix lands in a new patch release of the current minor; there is no older line it also needs to land in.

## Automerge

Pin bumps of this layer automerge on **patch and minor**; **major never does**. The
rule lives in the shared `konradmichalik/renovate-config` preset, so it is written
once rather than per repository.

The justification is the canary, not optimism: a release is not tagged until the
canary has exercised the ten workflows it covers against the commit being tagged
(everything except `pr-labels.yml`, which it does not cover yet, see `docs/canary.md`). A consumer
automerging a patch is accepting a change that has already run against a real
repository calling every workflow. A major bump, by definition, may change what a
caller has to provide, so it always gets a human.

**Third-party actions inside this repository do not automerge.** That is a different
risk profile: nobody here reviewed that code, and the whole point of SHA-pinning them
(see Pinning) is that a version move is a deliberate act.

### What actually gates it

Renovate uses branch automerge: it pushes a branch, waits for it to go green, and
fast-forwards the base branch without opening a pull request. So the gate is whatever
runs on a **push to that branch**, which is why the caller trigger convention includes
`renovate/**`.

If nothing runs there, GitHub reports the branch as `pending`, Renovate declines to
merge, and after roughly 25 hours falls back to a pull request. Nothing unsafe, but
the bump does nothing at all for a day and then becomes manual work.

On that fallback pull request GitHub's own auto-merge applies, and Renovate documents
that with no required status checks configured GitHub may merge it regardless of test
results. Most consumers of this layer have no required status checks. The `renovate/**`
trigger is therefore the load-bearing part of this arrangement, not a convenience.

### Opting out

A consumer that wants every bump reviewed sets `automerge: false` for this layer in
its own `renovate.json`. Nothing here forces the default.

## Release procedure

The standing procedure for any release that contains a breaking change, not only this milestone's first one. Written once here so it does not need re-deciding under time pressure next time.

1. **Freeze.** Tag the current `main` as a marker release with **no functional change** — a pure freeze point, not a real release
2. **Pin.** Every known consumer gets pinned to the freeze tag's resolved commit SHA (`scripts/find-consumers.sh` produces the list, `scripts/pin-references.sh` resolves the tag and performs the pin — per the pinning contract above, what actually lands in a consumer's `uses:` line is the SHA, with the tag only as a trailing comment). From this point, nothing that happens on `main` reaches anyone
3. **Change.** The breaking work happens and merges to `main`, behind the freeze, with nobody watching it happen because nobody is exposed to it
4. **Rewrite internal references.** Every `uses:` inside this repository that points at this repository is set to the version about to be released, and that commit is what gets tagged. See Internal references below
5. **Release.** Tag the real release, on the commit from step 4. The release notes name every consumer-visible behaviour change explicitly — not "see changelog", an actual list, because that list is the thing a consumer bumping their pin needs to decide whether now is a good time
6. **Bump, deliberately.** Consumers are re-pinned from the freeze tag's SHA to the release tag's SHA, one at a time, starting with whatever this repository's own canary is at the time (`docs/canary.md`), not all at once and not automatically. Automated bumps (Renovate) take over only after this first deliberate bump confirms the release is sound

Steps 1 and 2 cost one extra tag and one extra pin sweep over doing this in a single pass. That is the price of never letting a consumer see an in-progress breaking change; see the milestone that first used this procedure for the reasoning in full.

## Internal references

Once this repository contains composite actions, its own workflows and actions refer
to each other. Those references cannot be relative: a step-level `uses: ./...`
resolves against the **caller's** checkout, and silently runs the caller's file if one
exists at that path. Verified in [`actions.md`](actions.md); enforced by the
`check-relative-uses` job.

So they are fully qualified — and, unlike a consumer's pin, they name **the tag, not
the commit SHA**:

```yaml
uses: konradmichalik/reusable-github-actions/.github/actions/setup-php@0.2.0
```

### Why a tag here and a SHA there

It looks like a contradiction of the pinning rule and is not. That rule exists because
a *foreign* project can move a tag out from under you. These tags are this project's
own, and this document already forbids moving them. Pinning inward to a tag nobody
else can move is a different risk from trusting one you do not control.

It also resolves a bootstrap problem that has no clean answer otherwise: a reference
must name a version, but the version's commit does not exist until the reference is
written. A tag can be created *after* the commit that names it, so writing `@0.2.0`,
committing, and tagging that commit `0.2.0` is self-consistent. Pinning inward by SHA
would require either two tags per release or a tag that moves — and this document does
not permit the second.

### The cost, stated rather than discovered

**Between releases, `main` runs the previous release's actions.** The references on
`main` name the last tag, so a change to an action is not exercised by anything —
including the canary, which tracks `@main` — until the next release is tagged.

That is the price of the arrangement and it is accepted, not overlooked. It means an
action change is verified at release time rather than at merge time, so the canary run
that follows a tag carries more weight than it does today. Treat a release that
changed an action as a release that has not been tested yet.

The alternatives were worse: two tags per release makes the history unreadable, and
leaving the references on the previous version permanently means the layer never runs
its own current code at all.

### One thing to watch

Renovate reads these as ordinary references and will offer to bump them, since they
point at this repository's own releases. Right after a release that is a no-op; between
releases it proposes exactly what step 4 would do anyway. It has not been observed yet
— when the first bump arrives, check whether it helps or just makes noise.

## What a breaking change looks like, from a consumer's side

Before: `uses: .../cgl-test.yml@<old-sha> # 0.1.0`. A Renovate PR (or a manual bump, if auto-merge is off for this workflow, see #42) opens proposing `@<new-sha> # 0.2.0`. The PR description names the breaking change from the release notes. The consumer merges it when ready, and not before; nothing forces the bump.
