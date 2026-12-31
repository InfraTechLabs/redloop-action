# RedLoop Security Gate GitHub Action

Fails the check of a pull request that touches code with an open security finding at or above your threshold, and says why in one comment. It can also download RedLoop's SARIF 2.1.0 report, or start a full test and wait for its result.

## Quick start

```yaml
name: RedLoop Security Gate
on:
  pull_request:
    branches: [main] # replace with every branch that requires this check
    types: [opened, synchronize, reopened, edited]
  merge_group:

permissions:
  contents: read
  pull-requests: write

jobs:
  redloop-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: infratechlabs/redloop-action@v1
        with:
          url: https://redloop.example.com
          token: ${{ secrets.REDLOOP_TOKEN }}
          application-id: 00000000-0000-0000-0000-000000000000
```

- **`branches`**: name every branch that requires this check, and no other. GitHub keeps a check by commit: a second pull request from the same commit, into another named branch, counts for both.
- **`edited`**: without it, a pull request turned to another base branch keeps its old result.
- **`merge_group`**: a merge queue needs it. The gate then judges what the group adds, and posts no comment.

## Before you start

- **Token:** a Lead makes a *Workspace service account* token for this application in RedLoop, under *Settings → API & MCP → Automation tokens*. If you do not see that page, ask your RedLoop contact. Save it as the secret `REDLOOP_TOKEN`, never in a file. It ends after 90 days unless another time was chosen.
- **Address and application id:** in RedLoop, open the application, then *Settings → Schedule → CI/CD pipeline templates*. The snippet there has both filled in.
- **Runner:** Linux with `bash`, `curl`, `jq` and `git`, as GitHub's Ubuntu runners are. A private RedLoop address needs a self-hosted runner that reaches it.
- **Your own certificate authority:** first add its certificate to the runner's system store (`sudo cp ca.crt /usr/local/share/ca-certificates/ && sudo update-ca-certificates`).
- **Required check:** the gate stops no merge until your branch rules require the check `redloop-gate`, the job's name. Put no `if:` on that job: GitHub counts a skipped job as passed.
- **First full test:** the gate passes nothing before a full test of the application as it is now has completed, with no focus and no narrower project.
- **An application tested by its web address only:** its findings name no file. While one that blocks is open, every pull request that changes a file is `inconclusive`, and the step fails.
- **Forks and Dependabot:** their pull requests get no Actions secrets, so the step fails with "Input 'token' is required." Review a fork's code, then push its branch to your own repository. For Dependabot, add `REDLOOP_TOKEN` to the Dependabot secrets too. Do not turn to `pull_request_target` for this. Where you use it, never check out the pull request's code: it would run beside your secrets.

## GitHub Code Scanning

Give the report a workflow of its own, never a step before the gate. A private repository needs GitHub Code Security for it.

```yaml
name: RedLoop SARIF report
on:
  pull_request: # leave out in a public repository
  push:
    branches: [main]

permissions:
  contents: read
  security-events: write
  actions: read # what the upload asks for in a private repository

jobs:
  redloop-report:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - id: redloop
        uses: infratechlabs/redloop-action@v1
        with:
          url: https://redloop.example.com
          token: ${{ secrets.REDLOOP_TOKEN }}
          application-id: 00000000-0000-0000-0000-000000000000
          mode: sarif
      - if: steps.redloop.outputs.sarif-file != ''
        uses: github/codeql-action/upload-sarif@v4
        with:
          sarif_file: ${{ steps.redloop.outputs.sarif-file }}
          category: redloop
```

The report holds every open finding with its title, and GitHub prints new ones beside the changed lines of a pull request, to everyone who may read the repository. So where the repository is not private, the action gives the file on the default branch alone. There only people with write access see the findings, under *Security*.

**A pull request opened from the default branch itself, such as `main` into `production`, can still show titles.** A public repository that opens such requests should upload no report.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `url` | required | Address of your RedLoop, with `https://`. No redirect is followed. |
| `token` | required | A RedLoop automation token (`rlak_…`). |
| `application-id` | required | The application's UUID in RedLoop. |
| `mode` | `pr-gate` | `pr-gate`, `sarif` or `scan`. |
| `threshold` | — | Lowest severity that blocks in `pr-gate`: `critical`, `high`, `medium` or `low`. Unset, the application's release gate in RedLoop decides. |
| `post-comment` | `true` | Keep one comment on the pull request up to date (`true` or `false`). |
| `upload-sarif` | `false` | Also download the SARIF report, after the verdict (`true` or `false`). If that fails, the step fails and the verdict stands. |
| `box-mode` | `white_box` | Test type in `scan`: `black_box`, `gray_box` or `white_box`. |
| `github-token` | the job's own | Lists the changed files and writes the comment. With a person's token, each run writes a new comment. |

## Outputs

| Output | Description |
| --- | --- |
| `verdict` | `pass`, `fail` or `inconclusive`; in `scan`, `passed`, `blocking` or `inconclusive`, or `queued` or `running` when the wait ended first. Empty when nothing was judged. Only `pass` and `passed` let the step through. |
| `blocking-count`, `matched-count` | In `pr-gate`: open findings that block, and all that the change touches. |
| `sarif-file` | Path to the report, empty when none was given. |

## What the PR comment names

It gives each finding's title and place only where two repositories are private: the one the workflow runs in, and the application's, connected in RedLoop with the GitHub App or an access token. Otherwise it gives ratings, counts, and references that link into RedLoop. The job's page says the same.

The comment ends with the commit it judged. A later run that stops without a verdict leaves it as it was: the check on the commit is what counts.

## Scan mode

`mode: scan` starts a full test of the application as RedLoop has it on file, not of the pull request's code. Each start uses one full test of the month's allowance: run it after a deployment, in a workflow of its own, never on a pull request. The token must be given **May start runs**. The default `white_box` needs source code attached in RedLoop.

The step asks for the result 120 times, 30 seconds apart; ten failed reads in a row end the wait. The step then fails, but the run goes on in RedLoop, and no other run of the application can start until it ends. If the answer to the start is lost, the step does not try again: look in RedLoop whether a run is going.

The log says why a test does not pass, or what a passing one left untested. It names paths, packages and files only in a private repository.

## When the step fails without a verdict

It never passes a change it could not judge whole: RedLoop or GitHub did not answer, an answer was not theirs, GitHub listed too few files, the pull request changes 3,000 files or more (split it), or an old run was started again after a newer commit. The log says which. When RedLoop refuses, it shows a number:

| Number | What it means |
| --- | --- |
| 400 | The application lacks what `box-mode` needs, such as source code for `white_box`, or its allowance is not set yet. |
| 401 | The token is wrong or has ended. |
| 403 | The token may not start runs. |
| 404 | The token does not name this application, or the `application-id` is wrong. |
| 409 | No run can start now: one is going, the month's allowance is used up, or a setting stops it. |
| 429 | Too many requests with this token. Wait, then run the job again. |

## Versions and licence

`v1` moves with each compatible release. To take a change only when you choose to, pin a full commit id. The MIT licence (`LICENSE`) covers this action alone, not RedLoop itself.
