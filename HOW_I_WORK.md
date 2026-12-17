# How I work

Author: Gabriel S. Written with AI assistance. Gabriel also wrote the October review comments, including the five published by script after merge.

How a change to my two projects gets from an idea to `main`, who does what,
and the rules the work follows. The projects' READMEs say what each one does
and how it was built; their `PROVENANCE.md` says what happened to their
history. This page links to them rather than repeating them.

## How a change gets made

1. **An issue.** I draft it with AI assistance from a review of the repo: the
   problem, acceptance criteria and priority. I approve the scope, change it or drop it
   before any work starts. So far I haven't dropped any, but I changed two:
   the Docker images issue, which I moved up to be done from `main` without
   waiting for the `demo` command, and the journal export issue, where I
   scoped the formats myself before anything was written — Dynamics 365 and
   a generic CSV, plus a note on Lucanet.
2. **A branch and a pull request**, one per issue, never a push to `main`.
   Every PR follows the
   [template](https://github.com/gabriel-fin-arch/intercompany-close-agent/blob/main/.github/pull_request_template.md):
   what the issue asked, what I drafted with disclosed AI assistance, what I
   changed or rejected in review, and how it was verified.
   Example: [revrec-contract-reviewer#20](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/pull/20).
   The exception is dependency updates: once a month Dependabot opens one
   pull request that updates `uv.lock`, with no issue and its own
   description. CI runs on it, and I review and merge it like any other.
3. **CI** on every PR:
   - the pre-commit hooks;
   - mypy;
   - the tests with coverage and no API key;
   - the offline pipeline end to end;
   - the container image;
   - the tests again on the oldest dependency versions the project allows.
   
   ([intercompany](https://github.com/gabriel-fin-arch/intercompany-close-agent/blob/main/.github/workflows/ci.yml),
   [revrec](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/blob/main/.github/workflows/ci.yml))
4. **My review before any merge**, then **my merge**, with a merge commit.
   I fill in "What I changed or rejected in review", including "nothing" when
   that's the answer, as part of that review and before merging.

   On 27 October 2026 I broke this rule: I asked Claude Code to merge five
   pull requests and publish the two v0.4.0 releases before I had reviewed
   them (intercompany #52 and #53, revrec #55 and #56, and profile #8).
   I wrote the five review comments offline and reviewed them after the merge,
   on 28 October. A script then published them in one batch, between 09:07:38
   and 09:07:42 UTC; those five seconds were publication time, not the time
   taken to write five reviews. The comments are on each of those PRs. From
   now on my posts go up individually when I write them, and no merge happens
   without my review first. If I ever delegate a merge again, the PR will say
   so at the time, not in a comment afterwards.

## Who does what

**Git authorship.** Every published commit lists **Gabriel S.** as sole author
and committer. On 17 December 2026 I removed all historical `Co-Authored-By`
trailers without changing trees or dates; each project's `PROVENANCE.md` records
the rewrite and its old-to-new identifiers.

**AI assistance.** I use AI tools to help draft:
- the code, the tests and the docs;
- the commit messages, the PR descriptions and the issue drafts.

That assistance is disclosed here and in the project documentation rather than
represented by Git coauthor trailers. The Git metadata identifies the author and
committer; it does not measure how much AI assistance a change involved.

**I**:
- choose what gets done;
- make the accounting and design decisions;
- decide what the gold sets say a contract requires;
- decide when to spend on the API;
- review and merge.

The decisions I always keep: the accounting design and the materiality
policy, the gold — what it says a contract requires —, the ERP export
format, the API spend, merges and releases, and the GitHub settings
(enabling Pages, permissions, branches).

What I don't do: I don't write the projects' code or tests, and I don't
touch the CI configuration except to approve it. Merges and releases I do
from the GitHub web — except the two v0.4.0 releases of 27 October 2026,
which Claude Code merged and published at my request before my review.
That's the batch covered in step 4 above, and it doesn't repeat.

The `recalc/` work has different authorship by file. I wrote intercompany's
`recalc/ic_recalc.sql` and its README myself, line by line. Revrec's v1
`recalc/rr_recalc.xlsx` was generated with openpyxl from my independent
readings of the source PDFs; I did not build it manually cell by cell in
Excel. Its README records that distinction. A manually rebuilt v2 has not
been committed. An LLM may explain SQL or spreadsheet syntax to me in a
separate chat, with made-up examples, and it may review my pull requests in
GitHub comments. The Git author and committer fields identify Gabriel S.; the
file's actual origin and any AI assistance are documented separately.

The exception is my own commits of 20 October 2026,
made with git on my PC: the Harbourline and Tessellate gold corrections
([revrec-contract-reviewer#27](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/pull/27)
and [#28](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/pull/28)),
the fix that passes the preparer to the sample results, and the two
releases. The gold is my accounting judgment. The code, the test and the
rescored runs that came with it I wrote with an LLM's help, and those
commits carry no `Co-Authored-By` line to say so. The PR descriptions of
that day that don't follow the template I drafted myself, in a hurry.

## The rules the assistant works under

- Nothing is pushed, merged, released, created on GitHub or changed in its
  settings without my go-ahead in the chat, each time.
- No call to the Anthropic API without:
  - a cost estimate first ([`revrec estimate`](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/blob/main/docs/evaluation.md#how-a-model-run-is-measured) works it out without calling the API);
  - my approval, with a ceiling.
  
  Each run is saved with every call's tokens, cost and seconds.
  Example: [revrec-contract-reviewer#19](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/pull/19).
  My own limit: no run above USD 5 unless I say so explicitly, and if the
  month's spend went past USD 20, everything stops and we talk. No run has
  come close so far.
- Tests and CI run with no API key; the CI workflows use no secrets.
- The key lives in a `.env` file that I edit and that the assistant doesn't
  read or show. The commands read it themselves; I never paste it in the
  chat or in any file that gets pushed.
- Real dates, with every history rewrite documented. The restoration of
  15 October 2026 and the authorship normalization of 17 December 2026 are both
  described in each project's `PROVENANCE.md`; the provenance check pins the
  normalized history and continues to reject undocumented changes.

## How the numbers stay honest

- **The README figures.** Every figure in a README is rendered by a script from a run, and a test fails if the
  README and the run disagree:
  - [`sample_results.py`](https://github.com/gabriel-fin-arch/intercompany-close-agent/blob/main/src/intercompany_close_agent/sample_results.py)
    reruns the sample close;
  - [`evaluate/published.py`](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/blob/main/src/revrec_contract_reviewer/evaluate/published.py)
    reads the saved evaluation runs.
- **The saved runs.** Model runs are saved with what the model returned and every call it made, in
  [`evals/results/`](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/tree/main/evals/results),
  so a score can be recomputed without calling the model again.
- **The held-out test set.** It was written and committed with its answers before anything ran on it, and
  nothing is tuned on it
  ([revrec-contract-reviewer#18](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/pull/18)).
  A prompt change argued from the development set was measured on both sets and dropped
  ([#20](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/pull/20)).

## How I review

- **CI first.** If it's not green I don't even open the PR. Then "What to
  look at in review", which tells me where to look, then Files changed. I
  read the description last, once I already know what's inside.
- **Line by line only what touches accounting**: the matching rules, the
  elimination calculations, the materiality policy, the gold judgments and
  anything that writes a journal entry. The rest — CLI, formatting,
  infrastructure tests — I skim and trust CI with.
- **I run it myself when the PR touches something you can see or run**: the
  demo, the dashboard, the journal exporter. When the PR is CI,
  configuration or docs, green CI and reading the diff is enough.
- **The accounting gets checked with pen and paper, literally.** I take two
  or three items and redo the calculation by hand — an intercompany pair's
  elimination against the ledger, or an ASC 606 judgment against the
  contract clause. Materiality I check against the policy file, not against
  my memory. If my hand-computed figure and the code's don't match, it
  doesn't get merged.
- **Published figures, both ways.** The test that fails when the README and
  the run disagree is the everyday guarantee; but in the PR that introduces
  or changes a published figure I run the script once myself and see the
  figure come out for real. After that I trust the test.
- **What makes me ask for a change**: a figure that doesn't tie, an
  accounting judgment badly reasoned, or docs that promise something the
  code doesn't do. A real example: the gold corrections for Harbourline and
  Tessellate, which I decided and committed myself — they show in
  [revrec-contract-reviewer#27](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/pull/27)
  and [#28](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/pull/28).
- **What I leave to CI**: style and formatting (the pre-commit hooks),
  types (mypy), coverage, whether the Docker image builds, and the tests
  against the oldest allowed dependency versions. I say nothing about those
  unless CI fails.

## Why

Because this portfolio is precisely about audit trails: if I can't defend
every figure, every date and every decision as mine, it's worth nothing.
Working this way is what lets me defend it.

Two things changed because they didn't work. On 20 October I resolved merge
conflicts in the GitHub web UI and I won't do that again — it's slow and
done with no tests, blind —; from now on the assistant fixes conflicts in
its own environment with green CI and I just review the PR. I also changed
the order of releases: everything gets merged first and published after,
not the other way round.
