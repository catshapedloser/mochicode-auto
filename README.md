# MochiCode Auto

MochiCode Auto helps Codex decide when a second agent is worth the overhead. It keeps tightly connected work with one agent and splits independent tasks only when each result can be checked separately.

[Windows beta](https://github.com/catshapedloser/mochicode-auto/releases/tag/v0.1.6) · [Benchmarks](#what-the-benchmarks-showed) · [Architecture](docs/ARCHITECTURE.md)

## Choose a version

| Version | Best for | Model selection |
| --- | --- | --- |
| [v0.1.6 release](https://github.com/catshapedloser/mochicode-auto/releases/tag/v0.1.6) | Installing on Windows | Preserves your selected model and effort, including Astra. |
| [Main branch](.codex-plugin/plugin.json) | Reproducing the v0.1.4 experiments | Uses the earlier Sol and Luna routing rules described below. |

## Install the Windows release

Use PowerShell 7, Python 3.13 or newer, Git, GitHub CLI and Codex CLI with your existing ChatGPT sign-in. The installer changes local Codex settings. Back up your configuration, instructions, roles and skills, then close Codex desktop.

In a new folder, download the release and verify its GitHub attestation.

```powershell
gh release download v0.1.6 --repo catshapedloser/mochicode-auto --pattern 'MochiCode-Auto-0.1.6.zip'
gh attestation verify .\MochiCode-Auto-0.1.6.zip --repo catshapedloser/mochicode-auto
```

Stop if verification fails. Extract the ZIP into a fresh directory and follow the [installation guide for this tag](https://github.com/catshapedloser/mochicode-auto/blob/v0.1.6/portable/docs/INSTALL-FROM-GITHUB.md). Run the extracted package verifier before installing. The release has separate commands for new installations and upgrades.

Start a fresh session after installation. Check that the expected workflow loaded and that your model and effort settings stayed intact.

## How routing works

For a change to one parser and its tests, one agent can keep both in context. For two unrelated adapters with independent tests, separate workers may save time. The parent checks each result before combining the changes.

| Work on the v0.1.4 branch | Route |
| --- | --- |
| One obvious action | Stay with the current agent. |
| Design, debugging or tightly coupled changes | Use Sol High directly. |
| One independent implementation with executable checks | Give Luna Medium the bounded task. Escalate only if needed. |
| Two or more independent tasks with a clear time saving | Start with two workers and cap the group at three. |
| A consequential result needs review | Use one fresh verifier, review the evidence and allow one repair. |

Each file has one writer. Workers cannot delegate further. The parent checks completion records against the assigned paths, command results and acceptance criteria. The experimental controller is opt-in.

## What the benchmarks showed

These were local paired experiments with earlier model configurations. They measure the tested tasks and do not predict v0.1.6 performance.

| Experiment | Direct run | With workers |
| --- | --- | --- |
| Small coding task | 67 seconds | 133 seconds with one worker |
| Visual task | 6.34 minutes | 13.22 minutes with a team |
| Game task | 9.28 minutes | 11.14 minutes with eight workers |

The game run used 3.36 times as many tokens with workers and had more integration defects. In a separate review experiment, three judges caught two defects that the unchecked run missed. These results informed the choice to request independent review selectively.

[Paired runs and limitations](docs/ADAPTIVE-ROUTING-BENCHMARK-20260901.md) · [Routing decisions](docs/ROUTING-BENCHMARK-20260902.md) · [Workflow research](docs/AGENT-WORKFLOW-RESEARCH-20260902.md)

## Work with the main branch

<details>
<summary>Install and test the earlier Sol and Luna workflow</summary>

Use this source path for the v0.1.4 baseline. Use a separate test environment if you already have a newer installation. The `-DirectFirst` option selects the earlier routing policy.

```powershell
git clone https://github.com/catshapedloser/mochicode-auto.git
cd mochicode-auto
pwsh -NoProfile -File .\install.ps1 -ConfirmInstall -DirectFirst
python .\scripts\mochicode.py doctor
```

The installer creates a timestamped backup. For an existing baseline installation, review the backup and use `-UpdateExisting` with the install command. Start a fresh Codex task with GPT-5.6 Sol High.

### Validate locally

```powershell
python -m unittest tests.test_routing tests.test_adaptive_config tests.test_agent_adapter tests.test_capabilities
python -m unittest tests.test_package.PackageTests.test_portable_python_launchers_select_one_executable
python .\scripts\mochicode.py doctor
git diff --check
```

</details>

<details>
<summary>Use Manager Mode or control a project run</summary>

Request Manager Mode explicitly with `[MOCHICODE_MANAGER]`. A Sol manager directs one implementation agent through sequential phases and checks each result. The local ledger records progress outside the repository, supports stop and resume, and parks work after repeated failures. Automatic classification only records candidates.

In the [matched benchmark](docs/MANAGER-MODE-BENCHMARK-20260904.md), one blind AI judge scored Manager Mode 9.0 versus 8.4 for the direct run. Manager Mode used 3.33 times as much input and took 1.48 times as long.

Replace the sample paths and revision placeholders with your own values.

```powershell
python scripts\mochicode.py manager classify --facts C:\path\to\manager-facts.json --json
python scripts\mochicode.py manager init --run-root C:\path\to\state --run-id project-manager --goal-hash SHA256 --source-revision GIT_SHA --decision-hash SHA256 --activation-mode explicit --activation-criterion explicit_manager_request --plan C:\path\to\manager-plan.json --json
python scripts\mochicode.py manager status --run-root C:\path\to\state --json
python scripts\mochicode.py manager stop --run-root C:\path\to\state
python scripts\mochicode.py manager resume --run-root C:\path\to\state
```

### Project run

Put the exact request in a temporary text file outside the target repository, then run:

```powershell
python scripts\mochicode.py run --project C:\path\to\repo --goal-file C:\path\to\goal.md --backend codex
```

Inspect or control it with:

```powershell
python scripts\mochicode.py status --run-root C:\path\to\run --verbose
python scripts\mochicode.py stop --run-root C:\path\to\run
python scripts\mochicode.py resume --run-root C:\path\to\run --continue-run --backend codex
```

</details>

<details>
<summary>Configure another coding agent</summary>

The portable adapter can merge the model-neutral workflow into the documented Markdown instruction file for Codex, Claude, Kimi, Z.ai, or another coding agent. Audit first:

```powershell
pwsh -NoProfile -File .\portable\install\agent-sync.ps1 -Agent claude
pwsh -NoProfile -File .\portable\install\agent-sync.ps1 -Agent kimi
pwsh -NoProfile -File .\portable\install\agent-sync.ps1 -Agent zai
pwsh -NoProfile -File .\portable\install\agent-sync.ps1 -Agent generic -Target C:\path\to\AGENT-INSTRUCTIONS.md
```

Apply only after reviewing the proposed target and backup location:

```powershell
pwsh -NoProfile -File .\portable\install\agent-sync.ps1 -Agent generic -Target C:\path\to\AGENT-INSTRUCTIONS.md -Apply -Confirm
```

The adapter does not copy credentials, login state, hooks, MCP endpoints, local plugin paths, or provider-specific model selections.

</details>

<details>
<summary>Inspect and test stored lessons</summary>

The learning store records outcome metadata and recovery patterns. It rejects raw prompts and goals. A candidate lesson enters a prompt only during an explicit trial. Promotion requires evidence of repeat success, a negative control and either human approval or two independent positive runs.

Lessons can influence prompts. They cannot change model weights, test criteria, budgets, retries or approval gates. See the [research notes](docs/RESEARCH.md) and [sync boundaries](docs/CLOUD-SYNC.md).

```powershell
python scripts\mochicode.py lessons list --json
python scripts\mochicode.py run --project C:\path\to\repo --goal-file C:\path\to\trial.md --backend codex --lesson-trial LESSON_ID --lesson-expected true
python scripts\mochicode.py run --project C:\path\to\repo --goal-file C:\path\to\negative-control.md --backend codex --lesson-trial LESSON_ID --lesson-expected false
python scripts\mochicode.py lessons promote LESSON_ID --evidence POSITIVE_REF1 --evidence POSITIVE_REF2 --negative-control-evidence NEGATIVE_REF
python scripts\mochicode.py lessons retire LESSON_ID --reason "superseded"
```

</details>

## Contribute evidence

[Report a workflow result](https://github.com/catshapedloser/mochicode-auto/issues/new?template=workflow-result.yml) with a sanitized task, model settings, elapsed time, token use, rework and acceptance results. Compare quality first, then speed and cost.

People retain final approval for deployment, spending, destructive actions and hard-to-reverse changes. The experimental controller never merges into the source branch automatically.

[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT license](LICENSE)
