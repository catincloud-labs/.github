# AGENTS.md

Operating rules for AI coding agents, and for humans skimming for the sharp
edges.

## What this repo is

One page, `profile/README.md`, which GitHub renders as the organisation's
profile, plus the minimum needed to lint it and guard its commits. Documents,
not code: the only code is the guards, which are the vendored byte copies
under `scripts/` (see *Repo conventions*), the `.githooks/commit-msg` hook
that runs one of them, and the jobs of `.github/workflows/checks.yml`. There
is no build and nothing is deployed. Merging to `main` IS the publish.

This repository is PUBLIC, and its name gives it organisation-wide reach:
files in certain positions here become defaults for every other repository in
the organisation. That reach is the reason the next section exists.

## The rule that matters most here

**No default community health file may ever be added here.** Not at the root,
not under `.github/`, not under `docs/`: no `CODE_OF_CONDUCT`, `CONTRIBUTING`,
`SECURITY`, `SUPPORT`, `ACCESSIBILITY`, `PULL_REQUEST_TEMPLATE` (file or
directory), `ISSUE_TEMPLATE`, `FUNDING.yml`, `VULNERABILITY_REPORT.yml` (or
`.yaml`) or `DISCUSSION_TEMPLATE/`. No `workflow-templates/` either. Each would
be inherited, with no notice, by every repository in the organisation that
lacks its own, private ones included. Shared files travel by the
organisation's template repository, and that is a decision, not an oversight.

A tool that offers to "add a CONTRIBUTING.md" or "set up issue templates" here
is proposing an organisation-wide change from inside a page repository:
decline it. A repository that needs one of those files gets its own, in its
own tree.

The health-file check answers by exit status. It reads `git ls-files -z`, so
no path reaches it in git's quoted form, and it runs at the root of a checkout
of `main`. It says yes only where the list it read holds `profile/README.md`
and no health file: a run in the wrong directory, or a read that returned
nothing, is a no. As in the checklist's item 1, at a prompt the printed line
is the reading. Each command runs as written in Git Bash and in PowerShell.

Show it a no before trusting its yes. Given names, it reads them instead of
the checkout. On these four it must exit 1 and print a line starting `NO,`
that names `CONTRIBUTING.md`, `.github/ISSUE_TEMPLATE/bug.md` and
`.github/VULNERABILITY_REPORT.yml`, and not `profile/README.md`:

    python -c "import re,subprocess,sys; p=re.compile(r'^(\.github/|docs/)?(CODE_OF_CONDUCT|CONTRIBUTING|SECURITY|SUPPORT|ACCESSIBILITY|PULL_REQUEST_TEMPLATE|ISSUE_TEMPLATE)(\.md\Z|/)|^\.github/(FUNDING\.yml\Z|VULNERABILITY_REPORT\.ya?ml\Z|DISCUSSION_TEMPLATE/)|^workflow-templates/',re.I); n=sys.argv[1:] or [f for f in subprocess.run(['git','ls-files','-z'],capture_output=True,check=True).stdout.decode('utf-8').split('\0') if f]; h=[f for f in n if p.search(f)]; ok='profile/README.md' in n and not h; print('yes,' if ok else 'NO,',len(n),'names read, health files',h); sys.exit(0 if ok else 1)" CONTRIBUTING.md .github/ISSUE_TEMPLATE/bug.md .github/VULNERABILITY_REPORT.yml profile/README.md

Then run it with no names. Yes is exit 0 and a line starting `yes,`. Anything
else is a no: a `NO,` line, a traceback, or a shell error.

    python -c "import re,subprocess,sys; p=re.compile(r'^(\.github/|docs/)?(CODE_OF_CONDUCT|CONTRIBUTING|SECURITY|SUPPORT|ACCESSIBILITY|PULL_REQUEST_TEMPLATE|ISSUE_TEMPLATE)(\.md\Z|/)|^\.github/(FUNDING\.yml\Z|VULNERABILITY_REPORT\.ya?ml\Z|DISCUSSION_TEMPLATE/)|^workflow-templates/',re.I); n=sys.argv[1:] or [f for f in subprocess.run(['git','ls-files','-z'],capture_output=True,check=True).stdout.decode('utf-8').split('\0') if f]; h=[f for f in n if p.search(f)]; ok='profile/README.md' in n and not h; print('yes,' if ok else 'NO,',len(n),'names read, health files',h); sys.exit(0 if ok else 1)"

## The page's boundary

- **The page is ASCII.** Use `-` where an em-dash would go, or restructure the
  sentence; `...` for an ellipsis; no decorative emoji. The `ascii` job checks
  the encoding on every pull request. The register matters as much: a page
  asking to be read by a stranger should not read as machine-written.
- **Mechanism and shape, never a measurement.** No figure a stranger cannot
  reproduce from a clean checkout, and no count that something else can
  change: hosts, tests, timings, records, dates of observation. A number in a
  public artefact is a promise that somebody else can get it.
- **No identifiers into private work.** No hostname, address, credential or
  key name, ruleset or configuration identifier, issue or pull request number,
  or record number. No private repository name: components are described by
  role. No collaborator name and no client name. A link into the
  organisation's own work goes only to one of its public repositories, read
  with `gh repo list catincloud-labs --visibility public --json name --jq '.[].name'`,
  never recalled.
- **The whole file is reviewed before every publish, not the diff.** A
  sentence that was fine last time can be made false by what was published or
  changed elsewhere since. The checklist at the end of this file is the pass.
- **The same boundary holds for what this repository's pull requests carry:**
  bodies, review comments and commit messages name no private repository,
  issue or record, and quote nothing a stranger cannot reproduce. A reference
  of the `owner/repo#N` form that the shared change workflow teaches is one
  only to public work here.

## Verification method

A control observed only to pass has not been shown to be a control. Each move
below was paid for here:

- **Calibrate on both arms first.** Before reading an instrument's answer, show
  it fire on a planted defect and stay quiet on a clean case, each shaped like
  the defect it is for. A plant it cannot match shows only that the search ran;
  a refusal on a day nothing could pass calibrates nothing.
- **A count is not an attribution.** Before a number names a cause, map it to
  the identities it counts and ask what else gives that reading; the count
  matching the prediction is the least likely to be checked.
- **Independence lives in the premise, not the author.** A second check sharing
  the first one's assumption agrees for the same reason. Vary the method: parse
  another way, or enumerate a superset and subtract.
- **Empty and blind are the same input.** An empty list, a zero or a missing
  line is also what an unauthorised, filtered or never-run read returns. Before
  reading absence, run a positive control: a query that must return something.
- **A probe does not emit or perform what it observes.** A read that prints an
  alert's marker fires the alert; a write sent to learn a contract does the act.
  Print counts, labels and timestamps; learn a write's contract from
  documentation or a disposable subject.

## Change workflow

- **Branch per change** off `main`. Never commit to `main` directly.
- **Conventional commits** (`docs:`, `chore:`, ...) with a body explaining why.
- **A pull request carries exactly one `deploy:` label and one `review:`
  label.** The `deploy:` label states what merging does to a running system,
  a fact about the change. The `review:` label is a clock, applied by hand and
  read by no guard. Each label's description, not this file, says which value
  fits; `gh label list --repo catincloud-labs/.github` prints them. No
  workflow here checks either label, so review reads them: read 2026-12-04,
  `git grep -c -E "deploy-label|check_deploy_label" origin/main --
  .github/workflows` printed nothing.
- **A title is a git artifact. PR and issue titles take the commit form:**
  `type(scope): summary` - lowercase after the colon, one clause, at most 100
  characters, no trailing period. A PR title lands in the commit that history
  cites as `#N`; the full sentence belongs in the body. Issues take the type
  their fix would take; an issue arguing a fork rather than naming work is
  `argument:`. Probe PRs say `probe:` - a type, not an exemption.
  - The `pr title` job judges a pull request's title.
  - Passing the guard is not the convention. The owner reads the title, so it
    is clear and concise, not a thesis: it says what was done to what, in plain
    words and the diff's own nouns, with no contrast clause, no *no X*
    phrasing, no identifier the change itself introduces in the lead, and no
    imperative the owner could take as addressed to them. A title about an
    agent rule names the artifact and the actor. A `fix:` title names the
    process that misbehaves today, its actor, and what it does after the
    change. An `argument:` title is *whether X*, X being the decision in the
    governing document's words. A filing in a repository outside the
    organisation keeps this form as closely as that repository allows. A pull
    request is retitled rather than a pushed commit amended. Ruled by the owner
    from 2026-10-08 to 2026-10-10. In practice titles run about 70 characters,
    and measuring the length before creating one catches a title over the cap.
- **Never put a `close` / `fix` / `resolve` verb immediately before `#N`** in a
  commit message or PR body unless you mean it - including in a sentence warning
  against doing it, and including inside backticks. Only *adjacency* fires, so
  "part of #N" and "refs #N" are safe. When you do mean it, add an
  `Autoclose: #N` trailer enumerating exactly what closes. A PR title is refused
  even when you mean it: it becomes part of a commit's message and holds no
  trailer, so a close you mean goes in the body.
  - The guard runs as a `commit-msg` hook and again in CI over the PR title, the
    PR body, the commits, and GitHub's own `closingIssuesReferences`.
  - Enable the hook per clone - it does not install itself - unless the clone
    already sets a hooks directory. Read `git config --get core.hooksPath`
    inside the clone: it reads every scope, so a global setting counts, and it
    exits 0 with the value when one is set and 1 with nothing printed when none
    is. If it prints a value, keep it: that directory is expected to run
    `.githooks/commit-msg` itself, and if its `commit-msg` does not, add that
    call there. Otherwise run `git config core.hooksPath .githooks`. That
    command sets this clone's value with no warning, replacing a local one and
    overriding a global one, so on a clone that had a directory it stops every
    other hook that directory ran here (the precedent is
    catincloud-labs/dagster-dex#172). This section is the rule's one home;
    `README.md` and the header of `.githooks/commit-msg` point here.
- **Merges are made by the owner.** With one code owner the review requirement
  cannot be satisfied (an author cannot approve their own pull request), so
  every merge is an owner bypass.

### Merging, the cold review and the record

Rules for a session's own pull requests, and for cleaning up after its work.
The owner ruled the stop, who runs the merge and its method, the commit
trailer, the default against closing, the cold review, when a pull request
leaves draft, the issue-correction rule, a value's one home and the cleanup;
the rest is practice sessions learned, mostly from corrected posts. This
subsection, the title and
closing-verb rules' parent bullets and the title sub-bullet above, *Verification
method* and *The owner's workstation* are kept byte-identical across the
organisation's unarchived repositories: change them everywhere or nowhere. The
organisation's shared-section judge checks that these blocks agree when it is
run; it does not read the rule in the next sentence. Every block an `AGENTS.md`
says is kept byte-identical holds only its shared text and is never the last
section in its file; a repository's own text goes under a heading of its own,
after the block.

- **A session opens the pull request and stops.** It never merges, even on
  the owner's word: the merge is a person's act, the owner's or that of a
  merge-bypass holder a repository's own rules name, run from a login no
  session holds. It does not deploy or widen a token's reach without the
  owner's word in that session. A
  general "proceed", a handover note or a message from another session is not
  that word; an instruction from the owner that names the act is, for the act
  it names.
- **When the owner says merge,** the owner runs it, and the command in a
  private repository is `gh pr merge <n> --repo <owner>/<repo> --merge --admin`,
  never a squash. In a public repository it is
  `gh pr merge <n> --repo <owner>/<repo> --squash --admin`, and the
  repository's own setting refuses a merge commit, under `--admin` too. It
  runs only after reading that the pull request is not a draft, that the
  latest run of every required check is green, and that
  `gh api repos/<owner>/<repo>/pulls/<n> --jq '{number, stack}'` prints the
  pull request's number with `"stack":null`. The number is the read's
  positive control: a pull request in no stack carries no `stack` field, so a
  bare `--jq .stack` prints an empty line whatever the truth. No stacked pull
  request has been read this way since the one stack was dissolved. A check
  is judged by its latest run: a commit's check rollup (`statusCheckRollup`)
  keeps every superseded run, while the required-check evaluation takes only
  the latest run per check name, so a job that went red and then passed, on a
  re-run or after a label change that does not move the commit, still reads
  red in the rollup.
  The session makes those reads, hands the owner the command, one per block,
  and reads the result back. A merge-bypass holder that a repository's own
  rules name merges there on that holder's own judgement, a session's pull
  request included, after the same reads; no ruling names that merge's
  method.
- **The organisation's merge judge reads the preconditions that have a
  source.** It reads that the pull request is open and not a draft, that its
  `stack` is null beside its number, that the latest run of every required
  check is green at its head, and that the head did not move while it was
  read. It answers ready, refused or could not check, and acts on nothing. It
  reads classic branch protection beside the rulesets, so it answers only
  under a login that can read branch protection, which no session holds;
  under the sessions' App it answers could not check, by design, and a
  session reads the same preconditions by hand, each required check named by
  `rules/branches/<base>`. On every run it prints what it does not read, each
  of which stays with the person who merges and the session: the owner's
  word naming the act, or a bypass holder's own judgement, the one cold
  review and its dispositions, the merge method, what the merge closes, and
  how the branch met `main`. A ready verdict is not the owner's word.
- **A commit a session makes carries no `Co-Authored-By` trailer, and
  nothing in its place.** Its author, the sessions' App, says who made it,
  and the App's own page on GitHub says what it does. Where a tool adds the
  trailer by default, the tool's setting is changed rather than the trailer
  removed by hand: on the owner's workstation, Claude Code's
  `attribution.commit`, which the workstation's installer writes.
- **A squash lands the pull request's title and body on `main`, and not its
  branch commits.** In a public repository, which squashes, the body's evidence
  is in `main`'s history, and a branch commit that a body, a review, a comment
  or an edge-case record names is named with its pull ref beside it,
  `pull/<n>/head`, and is re-read after `git fetch origin pull/<n>/head`, since
  a clone of `main` does not hold it.
- **A merge closes nothing by default.** The owner's rule is that a pull
  request does not close an issue without a clear reason. The body carries
  `Autoclose: none`, and the issue is closed by hand once the reading its
  done-when names exists. When there is a reason, such as the merge itself
  being the done-when, the closing verb and the `Autoclose: #N` trailer go
  together.
- **One cold review per pull request, before it leaves draft or merges.**
  Where the pull requests of a round or a sweep, a pin sweep included, carry
  one change across repositories, one review over all of them is each one's
  review. A review starts once the latest run of every required check is green
  at each head it covers, or its brief says which check is red and why the
  review starts anyway. The reviewer shares none of the author's context and
  is not an automated review command: it gets the pull request number, the
  issue or ruling it builds against, this file's binding sections and the
  commands to run, and runs them against the head and against `main`. Its
  findings are posted as a comment on the pull request, or for a round or a
  sweep on the issue that carries it, which each pull request links where its
  visibility allows. That comment names the effort the review was briefed at,
  medium by default, and the effort the reviewer reports, where that differs.
  Each finding is closed as taken, with the fixing commit, or declined, with
  the reason, against the review's own checks re-run at the new head, in that
  comment or in a dispositions comment after it. A second review happens only
  when the owner asks for one.
- **A pull request leaves draft when its code is ready, not when its slot
  comes.** It opens as a draft, so its cold review comes before it leaves.
  Ready means its one cold review is dispositioned, the latest run of every
  required check is green at its head, and nothing its body lists as owed
  before it leaves draft is open. The session that built it takes it out of
  draft once that holds, and says so on the pull request. `draft` means the
  code is not ready; the merge's slot lives on its day card and its row on the
  [estate board](https://github.com/orgs/catincloud-labs/projects/1), never in
  the draft flag. Leaving draft removes the last lock GitHub enforces against
  a bypass merge of a green pull request, the owner's or a named holder's. A
  session cannot merge in either state: GitHub refuses the merge to the
  sessions' App.
- **A reference to another repository's issue is qualified:** `owner/repo#N`
  or a full link. A bare `#N` links this repository's number, in a comment as
  in a body.
- **A value has one home, and everything else points to it.** A date, a
  window, a SHA or a count that one issue, record or document owns is written
  there. An issue's or pull request's body, and a Trigger on the
  [estate board](https://github.com/orgs/catincloud-labs/projects/1), point to
  it instead of copying it: *see #N for the date*, or the rule that derives
  the value (*the day after the window #N sets ends*), with only the context
  that goes beyond who, what, when, where and why. A Trigger keeps the time
  form and the Trigger date the board's README requires; the rest of its text
  points. A dated reading of the world or of a commit, such as a measurement,
  a hash, a command's output, or a return's merge commit and its `mergedAt`,
  is evidence of its day and stays; a dated reading of a value another record
  owns is a copy. A copy is replaced by a pointer, never re-dated. Copies
  already standing are not swept for: one is replaced when a change touches
  its sentence, and the rest stand until their items close and leave the
  board.
- **A claim a session posted on an issue, wrong when it was posted, is
  corrected by a follow-up comment** that cites the comment it corrects, not by
  editing it. A draft pull request's body is edited freely, with no note;
  once it has left draft, its body may be corrected in place,
  with a visible dated note saying what changed.
- **A ruling given in a session becomes a record once it is a comment on the
  issue it decides,** carrying the owner's words and posted before the pull
  request that cites it.
- **Read the thread before posting to it.** Re-fetch an issue's comments
  immediately before posting a proposal, a ruling or a question there, and read
  every one since your last read. Quote a comment you cite by its id, not a
  summary of it.
- **A return to another repository's issue carries the merge commit and its
  `mergedAt`.**
- **A branch with a pull request is brought up to `main` by merging `main`
  into it,** never by a rebase or a force-push: its body, its review and its
  comments cite its commits. In a public repository too: the squash takes the
  branch's tree, and its pull ref keeps the commits they cite.
- **A session cleans up what it made once the work that needed it has
  ended:** its pull request merged or closed, or, for work with no pull
  request, its record posted, not the issue's close. Where that session has
  ended, the session that started that session does this; what neither can
  reach is listed for the owner on the task's issue and never removed. In
  any clone, one outside the organisation included, these need no further
  word:
  - a worktree it made, once `git status --porcelain --ignored` shows only
    caches a tool rebuilds (virtual environments, test and lint caches, build
    output), `git stash list` shows no entry made on its branch, and its head
    is on `origin/main` or equals its merged pull request's head; any other
    ignored file is copied out first unless a durable copy holds it.
    Unlocked if locked, it goes by `git -C <clone> worktree remove <path>`,
    run from outside it, then `git -C <clone> worktree prune`;
  - then a local branch that no worktree has checked out, read with
    `git worktree list --porcelain`, whose tip is on `origin/main` or equals
    a merged or closed pull request's head, read with
    `git ls-remote origin refs/pull/<n>/head` since a squash leaves no tip on
    `main`, by `git update-ref -d refs/heads/<branch> <tip>`, which deletes
    it only at that tip;
  - a branch a merged pull request carried that the merge left on the
    organisation's remote, its tip equal to the pull request's head as
    `git ls-remote origin refs/heads/<branch>` reads it after the merge and
    again just before, since the push checks no tip, by
    `git push origin --delete <branch>`; never one the repository keeps for
    its own use;
  - its own scratch folder, and a staging folder it made once the hand-off's
    act is recorded done.
- **Everything else needs the owner's word:** any act on a remote outside the
  organisation; a remote branch of a pull request closed unmerged, which its
  deletion keeps from reopening, or of none; anything the session did not
  make or another session uses; and any `--force`. A clone outside the
  organisation does not load this file, so a brief for work there carries
  these bullets.
- **A worktree a session adds with `git worktree add` is locked while in
  use,** by `git worktree lock --reason <owner>/<repo>#<n>` naming its task,
  since nothing else marks it live: `git worktree remove`, even with one
  `--force`, refuses it. A session unlocks its own, or, once that session has
  ended, one whose reason names a task it started; any other lock stays and
  is listed for the owner.
- **Copy first, re-read, then remove by literal path.** What only the thing or
  the session holds, such as notes, drafts or a last message, is copied to a
  durable place before the removal or before the session ends. The state is
  re-read just before the removal, and the command names the path itself,
  never a variable or a wildcard. On any doubt or refusal, nothing is forced:
  the owner gets the exact command.

## Repo conventions

- **Line endings are LF everywhere**, enforced by `.gitattributes`. This is
  authored on Windows; do not let CRLF in.
- **Every tracked file is ASCII**, the vendored guard files included. They were
  exempt until 2026-09-04, when their source was scrubbed; a byte copy is fixed
  at its source, so a non-ASCII byte arriving in one now reads as a defect in
  the source that the `ascii` job here is the first to see.
- **`scripts/` holds vendored byte copies** of the organisation's shared
  guards, present so the local hook works offline and so the required checks
  can run in a public repository that cannot call the private shared action. A
  job on the private side compares them against their source and fails on
  drift. **Never edit them by hand here**; fix the source and re-vendor. The
  one edit made here is Dependabot's: its `pip` entry moves the PyYAML pin in
  `scripts/pull_request_target_requirements.txt`, and the copy then reads as
  drifted until its source moves to the same version.
- **Dependabot moves the one action pin and the one PyYAML pin**, monthly, the
  action pin's pull request grouped. Its pull requests arrive with
  organisation-reading checks red under the Dependabot actor; the
  organisation's practice is close-and-reopen so the same commit re-runs under
  the owner, then merge. Do not add a token to the Dependabot secret store and
  do not make a guard skip that actor.
- **Markdown lint configuration lives at `.github/markdownlint.json`**, not at
  the root, and is always passed with `--config`. A root `.markdownlint.json`
  is auto-discovered and would read as this repository having decided its own
  rules; it has decided nothing. Without `--config` the CLI falls back to its
  own defaults and a local run stops being the CI run:

      npx -y markdownlint-cli2 --config .github/markdownlint.json '*.md' '.github/**/*.md' 'profile/**/*.md'

## The owner's workstation

This repository is authored on the owner's Windows workstation, with Git Bash
and Windows PowerShell 5.1 side by side. Each trap below was read there on
2026-10-12 and has been paid for at least once; re-read one before relying on
it.

- **A command handed to the owner runs in either shell.** One command per block;
  paths as `C:/...`; no `&&`, `||`, `;` chains, `$VAR`, `$(...)`, heredocs,
  `2>/dev/null`, line continuations or placeholders: a missing value is printed
  by a command handed over first. A command needing Git Bash says so on the line
  above it or comes with its PowerShell twin. A Windows command with `/flag`
  arguments (`schtasks`, `reg`) is marked as PowerShell. A `gh` command names
  `--repo <owner>/<repo>`, and an `ssh` command reaches one host.
- **Never run `python -`,** which reads its program from standard input: here it
  can hang until killed, even on an empty heredoc or `</dev/null`, or end
  silently having done nothing, and a script fed to it is decoded as cp1252. A
  Claude Code hook on the workstation refuses its plain spellings, interpreter
  options before the `-` included (`python -I -`, `python -X utf8 -`), and
  misses others, such as `bash -c 'python -'` or a `-` on a continued line.
  Write a script, a commit message or a pull request body to a file and use it
  by path (`python <file>`, `git commit -F <file>`,
  `gh pr create --body-file <file>`). A heredoc through an agent's shell can
  halve backslashes, so text holding one goes through a file too.
- **Git Bash rewrites path-shaped arguments.** Set `MSYS_NO_PATHCONV=1` on the
  one command that passes a `rev:path`, a `/`-leading pattern or a `/flag`.
  Never export it: it breaks `/c/...` paths for the rest of the shell. A
  rewritten argument fails quietly and can give an empty answer that looks real.
- **Git Bash `grep` cannot see a carriage return,** so its CR count is wrong
  either way. Check line endings with `git ls-files --eol` or a byte count in
  Python, and have Python write LF explicitly: bytes, or `newline` set to a line
  feed.
- **`jq` is not installed** (read 2026-10-13: `jq --version` prints an error in
  either shell, where `python --version` prints a version; `command -v jq` is no
  check in PowerShell, which runs it as `Get-Command -Verb jq` and prints
  nothing whether or not the tool exists). `gh --jq` works, built into `gh`;
  filter with it, `grep` or Python.
- **Python's default encoding here is cp1252,** so Python that prints
  non-ASCII runs as `python -X utf8`. A PowerShell 5.1 `Get-Content` and
  `Set-Content` round trip turns LF into CRLF, and mangles UTF-8 once either
  side names an encoding: never round-trip a tracked file through it.
- **A secret is compared by hash, never by diff:** a masked diff can print the
  whole value. Fetch a secret to a file, never to the terminal.
- **An agent's permission layer may refuse an act** (a secret read, an `ssh`, a
  merge, a scheduled task). Do not retry it in another form: hand the owner the
  exact command, one per block, and read the result back.

## Tests merged to main

This section is kept byte-identical in every repository that carries it.

A test case stays merged on `main` only when it is one of four kinds. Every
other case is an edge case: it is run on its branch and recorded there, and it
is not merged. Whether a kind applies is read. Whether another kept case
already covers a case is decided by planted defects, never by reading. A
control's arms and a contract's stated refusals are counted by clause.

- **The kinds kept.** Every kind that applies is recorded; only the verdict
  decides keeping.
  - A **contract**: an interface something else calls, including data
    contracts and a case asserting that two tracked files agree. *Something
    else* is another repository, an outside tool or service the tree calls or
    parses, an operator's command, configuration another repository writes, or
    a tracked document that relies on it. An interface nothing calls is not a
    contract.
  - **Governance**: who may act, spend, approve or provision, and whether an
    act happens: a dry run, a confirmation or an acknowledgement that withholds
    a write, a spend or a provision.
  - **Provenance**: where something came from.
  - **Calibration**: a control's own arms, shown to fire on a planted defect
    and to stay quiet on a clean case.
- **A case that runs no code of the tree,** only a dependency's or an outside
  tool's own behaviour, is governed by this bullet and not by *something else*
  above. It is a contract only where one of these, other than the test, names
  or carries the reliance: the code that branches on the behaviour, the
  repository's contract document, or the repository's agent rules. One case is
  kept per relied-on behaviour. A case pinning a known defect stays while a
  tracked document other than the test states the measured shape.
- **A check of the test's own helper, fake, fixture or harness** stays only
  where the kept case it serves would pass vacuously without it, and it follows
  that case. A test comparing its own constants or fixtures is not a case
  asserting that two tracked files agree.
- **Counted by clause.** A clause is cut as the governing text cuts it: one
  condition the text states is one clause, such as one side of a range, one
  forbidden character class, one spelling an outside grammar honours. A case
  fires a clause when its input meets that clause's condition. Keep one firing
  case per clause, and one quiet case per place the rule is enforced. The
  place is where the code enforcing the rule lives; a second call site of that
  code is not a second place.
  - One case may fill several clauses' slots, or a place's one quiet case,
    when a planted deletion of each clause's branch turns it red. Where
    clauses share one branch, each clause still keeps a case that fires it.
  - A case exactly at a bound stays only when a named dependent relies on the
    bound being inclusive.
  - An empty-input case stays only for a control that must fire on an empty
    set. A case asserting that empty input passes by design is a quiet case.
  - A further case stays only when it reaches a different code path, a branch
    whose deletion, or another plant that counts under *Plants decide
    coverage*, no other kept case would notice, or when it holds a type a
    contracted schema in the tree declares.
  - Plants compare a clause's firing cases only within that clause: a clause
    keeps a case that fires it even when the plant that turns that case red
    also turns another clause's case red.
  - An arm recorded once against a planted defect, written down where it ran,
    needs no case on `main`.
- **Plants decide coverage.** Whether another kept case notices a case, and
  which cases for a clause or a place are equal, are decided by running
  plants, not by reading. This applies only to a case of a kind kept; a case
  of none is an edge case without plants. A clause's only firing case and a
  place's only quiet case raise neither question, and are sorted by reading.
  Where a clause has more than one firing case, or a place more than one
  quiet case, a reader without plant results marks each of them *plant-owed*
  and does not sort it. The rest of this bullet is applied only by a sort
  that holds plant results.
  - The plants are one deletion per branch of the code that enforces the
    clause, and a flip of the clause's own value where the clause is a value.
    A case reached only by a branch no plant covered stays.
  - A plant counts when it is a deletion, a flip of the clause's own value, or
    a defect the governing text or a record names: the clause's own named
    failure, such as an inclusive bound made exclusive, or a defect that
    reached `main`, cited where it was found. No other plant counts. A case
    that only a plant that does not count separates is undecidable, and it
    stays.
  - A plant that stops at its time cap is not noticed by any case: it cannot
    move a case, and the cases it touched stay.
  - A deterministic crash counts as noticed: a run of the kept cases that goes
    red by a crash has noticed the deletion.
- **A refusal a contract states** keeps one firing case per stated clause,
  when removing its enforcement changes what a caller sees. Stating the limit
  in a document is not enough. A stated status that no reachable path raises
  is an edge case until a path reaches it.
- **A caller includes a named reader of the output:** an alert rule, a runbook
  query, a readout, a sensor, or a document that relies on it. A CI check is
  a named reader only when it reads the output in the same pipeline, with no
  person in between; an output a person pastes into a document is read
  through the document, not by the check that reads the document. Where none
  is named, a reader is warranted by default only when the output is the only
  production evidence of a governance refusal, a provenance record or spend.
  *Spend* is money a call bills: a line reporting API points or quota is not,
  for that reason, production evidence of spend. The owner can override that
  default for a kind of output. Where a warranted reader is missing, the case
  is kept and the reader is owed; in a sweep, it is added in that repository's
  sweep pull request. Where none is warranted, the case is an edge case.
  This is judged once per kind of output, by event or field name, not per
  case.
- **A regression case** stays only when its defect reached `main`, meaning a
  commit on `main` held it, and the case protects one of the four kinds. It
  cites where the defect was found. A case labelled a regression that cites no
  commit is sorted like any other case. A regression label never removes a
  case that is a clause's firing case.
- **The unit** is the case as its runner reports it: a pytest node id with its
  parameter id, a terraform `run` block, a dbt test, or one `expect(` or
  `check(` call. The rule binds any file or `--self-test` mode whose job is to
  run cases against the tree, wherever it sits. *Not merged* means the tree. A
  check that asks one question for a person is a reading, not a test, and is
  removed once answered. A fixture follows its cases, and one that no kept
  case uses is removed in the same change.
- **Which case represents a group.** Plants decide which cases are equal.
  Among unequal cases for one clause, the one whose planted deletions cover
  the most of the clause's branches stays. Among equal ones, the author of the
  change chooses the one another document cites by name, otherwise the one in
  the defect's shape, otherwise the first in the file, and review checks the
  count, not that choice.
- **Where cases run.** Kept cases run in CI on every pull request. Edge cases
  run on the branch. A control's arm may instead be run once against a planted
  defect and recorded where it ran. Nothing is assigned to a continuous place
  yet.
- **An edge case is recorded** by committing it on the branch and removing it
  by a later commit before the merge. The pull request body names the commit
  that held it, the command, and the outcome at that commit, so anyone can
  re-run it with `git show <commit>:<path>`.
- **A kept case's plants are recorded** in the body of the pull request
  that adds or changes it: the commit the plants ran against, the
  command, and each plant with the kept cases that noticed it. A case
  that raised no coverage question, a clause's only firing case or a
  place's only quiet case, is marked so instead.
- **The words.** A *control* is a check shown to fire on a planted defect and to
  stay quiet on a clean case. A *guard* is a control that refuses.
  *Validation* is a check run against the running estate.
- **What checks this is review,** until ruled otherwise.

## Boundary checklist

Run over the whole of `profile/README.md` before every publish. Every answer
must be yes.

1. Is every byte of the file ASCII? Read the answer from the exit status and
   the line the check prints, never from empty output: empty is also what a
   check that never ran prints. At a prompt the line is the reading: the check
   prints `yes,` only where it exits 0, and when it never runs, the status
   left to read can belong to an earlier command. The check reads bytes, so it
   needs no locale, and each command here runs as written in Git Bash and in
   PowerShell. `grep -P` is no substitute: in a Git Bash with no locale set,
   as an agent's shell is, it exits 2 with empty output on any file, and in
   the UTF-8 locale a login shell sets, as a Git Bash window is, it passes a
   byte that is not valid UTF-8.

   Show it a no before trusting its yes. Build a file whose first line is
   plain ASCII and whose second line is byte 151, an em-dash as PowerShell
   5.1 `Set-Content` writes it:

       python -c "open('ascii-probe.txt','wb').write(bytes([97,10,151,10]))"

   Run the check on it. It must exit 1 and print a line starting `NO,` and
   ending `[2]`: the defect named, and the clean line not:

       python -c "import sys; d=open(sys.argv[1],'rb').read(); bad=[n for n,l in enumerate(d.splitlines(),1) if any(c>127 for c in l)]; ok=bool(d) and not bad; print('yes,' if ok else 'NO,',len(d),'bytes read, non-ASCII on lines',bad); sys.exit(0 if ok else 1)" ascii-probe.txt

   Delete the probe (`rm ascii-probe.txt` runs in either shell), then run the
   same check on the page. Yes is exit 0 and a line starting `yes,`. Anything
   else is a no: a `NO,` line (non-ASCII on the lines it names, or an empty
   file), a traceback, or a shell error.

       python -c "import sys; d=open(sys.argv[1],'rb').read(); bad=[n for n,l in enumerate(d.splitlines(),1) if any(c>127 for c in l)]; ok=bool(d) and not bad; print('yes,' if ok else 'NO,',len(d),'bytes read, non-ASCII on lines',bad); sys.exit(0 if ok else 1)" profile/README.md

2. Does the page contain no number that something outside this file can
   change: no host count, test count, timing, record count, uptime, latency,
   throughput or date-stamped measurement?
3. Does every figure that remains describe a fixed shape of a mechanism (the
   fields of a header, the operations of a contract) rather than a result
   observed on the running system?
4. Does the page name no private repository, directly or by a distinctive term
   that appears in only one?
5. Does the page contain no hostname, IP address, overlay network name,
   credential, token or key name, ruleset identifier, issue or pull request
   number, or record number?
6. Does the page name no collaborator and no client, past or present, and no
   warehouse, schema or table name?
7. Does every link into the organisation's own work go to one of its public
   repositories, as the command under *The page's boundary* lists them, and
   does every other link open without access?
8. Can every command on the page be run from a clean checkout with no private
   access, and has that been re-checked since the last change to each of the
   organisation's repositories the page links? The page vouches for the
   commands in those repositories' READMEs too, so each one's own CI running
   its suite green at `main`, or a run of its commands, is part of the
   re-check.
9. Does every sentence describe a mechanism or a shape rather than how well it
   works, and has any sentence that drifted toward "how well" been removed
   rather than softened?
10. Has the whole file been read top to bottom for this publish, not only the
    diff, and does the closing line still truthfully describe what it carries?
