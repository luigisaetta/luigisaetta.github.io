# Workshop troubleshooting

## Introduction

Recovery starts by identifying the failing component. Python and pytest check the code built with Codex; the supplied preflight checks use the OCI SDK to verify access to OCI Generative AI projects and OCI Sandboxes, and test the OpenAI Responses API through the selected provider. For optional Lab 4, check the separate OpenAI Decisions API configuration. Start with the smallest relevant check before retrying an investigation.

For questions about this workshop or its lab instructions, email Luigi Saetta at `luigi.saetta@oracle.com`.

Estimated Time: 5–10 minutes as needed.

### Objectives

* Recover environment, configuration, provider and sandbox failures.
* Keep earlier lab contracts and source rules intact.
* Complete cleanup after a failed or interrupted run.

### Prerequisites

* The lab number, failing command and redacted error message.
* Access to your participant checkout and its `AGENTS.md`.

## Task 1: Diagnose setup or service access

1. Work from the participant repository root with the chosen Python environment active. Keep credentials and case reports private when asking for assistance.

    | Symptom | Action |
    | --- | --- |
    | Wrong Python or missing packages | Reactivate `conda activate ai-fraud-detective` or `source .venv/bin/activate`; reinstall both requirements files with `python -m pip`. |
    | `No such option: --sandbox-config` when you create the project | The OCI CLI is too old. Activate the workshop environment and check that `oci --version` prints 3.96.3 or later; `which oci` shows which CLI runs. |
    | Configuration check fails | Fix the named setting in `config/settings.toml` or the secret privately in `.env`. Exported environment variables override `.env`. |
    | `oci.project_id is still the example value` | Set the OCID of the project created in Lab 0, Task 2. |
    | *Lab 4 settings* warns | Only optional Lab 4 needs these settings. Set `OPENAI_API_KEY`, or use `[decisions] provider = "oci"` and `model_id = "openai.gpt-6-luna"` with `OCI_GENAI_API_KEY`. This check calls neither provider. |
    | Project returns 404 / NotAuthorizedOrNotFound | Check the project ID, region, OCI profile/session and compartment permissions with your administrator. |
    | OpenAI model request returns 401/403/404 | Check `OPENAI_API_KEY`, model access and `[model] provider/model_id`. OCI credentials do not grant OpenAI access. |
    | OCI model request returns 401/403/404 | Check `OCI_GENAI_API_KEY`, region/model availability and API-key principal policy. SDK user credentials are separate. |
    | Sandbox can be listed but not created/deleted | The administrator must check `manage generative-ai-sandbox`; `use` alone does not grant lifecycle operations. |
    | Sandbox creation returns 429 | Check quota/capacity and identify your own leftover sandboxes. |
    | Network isolation fails | Verify `MANAGED` / `DENY_ALL`. Create a correctly configured project if necessary; its network policy is immutable. |
    | Sandbox start times out | Check service state/capacity; review `sandbox.ready_timeout_seconds` before retrying. |
    | Lab 4 API or model unavailable | Verify the independent `[decisions]` configuration and provider access. Skip this optional lab if unavailable. |

2. For the uv path:

    | Symptom | Fix |
    | --- | --- |
    | `command not found: uv` after the installation | Open a new terminal. If it still fails, run `source $HOME/.local/bin/env` and check again; if your shell is not Bash or Zsh, add `~/.local/bin` to your `PATH`. |
    | `curl` or `uv venv` fails with a certificate error behind a corporate proxy | Set `export UV_NATIVE_TLS=1`, so that uv uses the certificates of your operating system, then retry. If you use a proxy, also set `HTTPS_PROXY`. |
    | `uv venv` cannot download Python | Install Python 3.12 another way (python.org, Homebrew or your Linux packages), then rerun `uv venv --python 3.12 --seed`: uv uses the Python it finds. |
    | `No module named pip` | The environment was created without `--seed`. Use `uv pip install …`, or create the environment again with `--seed`. |
    | `python` is older than 3.11, or is not in `.venv` | The environment is not active: `source .venv/bin/activate`. |
    | `oci --version` prints a version older than 3.96.3 | Another OCI CLI comes first in `PATH`: activate `.venv` again, or remove the old CLI. |

3. After correcting the issue, rerun:

    ```bash
    <copy>
    python -m fraud_detective.preflight --quick
    </copy>
    ```

    Only run full preflight when ready to create a real test sandbox. Review the [source administrator guide](https://github.com/luigisaetta/ai-fraud-detective/blob/main/docs/oci-policies.md) for identity, policies, regions and capacity.

    Expected result: the relevant preflight checks pass; failures have a specific next action.

## Task 2: Recover a coding lab

1. Run the current lab's documented acceptance command. A missing new module is expected before implementation, but an earlier lab's failure must be fixed before continuing. Ask Codex to inspect the relevant prompt, public interfaces, provided classes and existing acceptance tests. Fix your lab module; do not change or skip existing tests, modify provided infrastructure, or have Codex read `solutions/`.

2. If you need to catch up, ask the instructor for assistance with the current lab.

3. The lab modules are ignored on purpose. `git status --ignored fraud_detective`
    shows them; [Save your work](https://github.com/luigisaetta/ai-fraud-detective/blob/main/docs/save-your-work.md)
    explains how to keep them in your own branch or copy them outside the repository.

    Expected result: the current and prerequisite lab tests pass, and you can explain the implementation. Keep formatting and lint checks from the lab as part of completion.

## Task 3: Recover an investigation and finish cleanup

1. A missing `.sha256` reference or changed archive must stop before sandbox creation. Restore the intended bundle and its trusted reference rather than bypassing integrity checks. Do not replace a trusted reference merely to make a modified archive pass.

2. If the report has failed citation marks, review the trace and use Lab 3's retained-sandbox workflow to inspect the cited file and line.

3. For Lab 2's `python -m fraud_detective.try_agent`, follow the printed
    configuration or missing-lab message. If the sandbox does not start, run
    full preflight to find the cause. If deletion fails, the command prints
    the sandbox ID and asks you to remove it later with the cleanup command.

4. List resources before deleting anything:

    ```bash
    <copy>
    python -m fraud_detective.cleanup
    </copy>
    ```

5. After reviewing the list for your dedicated project:

    ```bash
    <copy>
    python -m fraud_detective.cleanup --delete
    </copy>
    ```

6. Confirm only resources you own. Rerun once stopping sandboxes become stopped. An attached sandbox is preserved by the CLI; an expired sandbox is stopped rather than deleted. Snapshots and dedicated projects need separate lifecycle review in the OCI Console. See Task 6 in [Lab 3](../workshops/index.html?lab=lab3).

    Expected result: owned sandboxes are deleted and any remaining resources have an explicit owner and cleanup action. Resume the relevant lab after resolving its acceptance checks.

## Acknowledgements

* **Author** - L. Saetta
* **Workshop support contact** - Luigi Saetta (`luigi.saetta@oracle.com`)
* **Last Updated By/Date** - L. Saetta, December 2026
