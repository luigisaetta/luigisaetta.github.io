# Lab 0: Setup and preflight

## Introduction

An AI investigator needs both reasoning and a place to execute analysis. You will prepare Python with Conda, uv or venv, use the OCI CLI and OCI SDK credentials to access an OCI Generative AI project and its OCI Sandboxes, and connect the OpenAI Responses API through OpenAI or the alternative OCI Generative AI provider. Preflight checks verify model tool calling and sandbox isolation before you build the agent with Codex.

Estimated Time: 5–7 minutes of hands-on work, plus reading, account preparation and provisioning waits.

### Objectives

* Install dependencies using Conda, uv or venv.
* Configure an OCI project and either model provider.
* Pass quick and sandbox preflight checks.

### Prerequisites

* The accounts, tools, credentials, budget and permissions in the Introduction.
* An administrator has reviewed the [IAM guide](https://github.com/luigisaetta/ai-fraud-detective/blob/main/docs/oci-policies.md). Both paths need project and sandbox access; the OCI model path additionally needs API-key model permissions. Allow capacity for the investigation and preflight sandboxes.

## Task 1: Get the source and activate Python

1. Skip cloning if you already have the participant repository. Otherwise run these commands one at a time:

    ```bash
    <copy>
    git clone https://github.com/luigisaetta/ai-fraud-detective.git
    </copy>
    ```

    ```bash
    <copy>
    cd ai-fraud-detective
    </copy>
    ```

    Run every later command from this repository root, never from `labs/`. The Conda and uv paths use Python 3.12; the package requires Python 3.11 or later. The commands below use Bash or Zsh on macOS or Linux. On Windows, use WSL and run the commands inside your Linux environment.

2. Choose one environment path.

    **Conda:** no separately installed Python is needed. Create the environment once:

    ```bash
    <copy>
    conda create -n ai-fraud-detective python=3.12 -y
    </copy>
    ```

    Activate it now and whenever you return in a new terminal:

    ```bash
    <copy>
    conda activate ai-fraud-detective
    </copy>
    ```

    **venv:** start in a terminal with no other virtual environment active. Check the version of your Python:

    ```bash
    <copy>
    python3 --version
    </copy>
    ```

    Any version from `Python 3.11` up works, for example `Python 3.12.x` or
    `Python 3.14.x`. If it prints an older version, check whether a newer one is
    installed under its own name, for example `python3.12 --version`, and use
    that name instead of `python3` in the next step. If none is 3.11 or later,
    install a recent Python, or follow the uv path below.

    `venv` uses an existing Python installation; it does not install a Python
    version for you. Create a local environment in `.venv`, with the Python you checked:

    ```bash
    <copy>
    python3 -m venv .venv
    </copy>
    ```

    Activate it now and whenever you return to the repository in a new terminal:

    ```bash
    <copy>
    source .venv/bin/activate
    </copy>
    ```

    If venv or ensurepip is unavailable, install your operating system's venv package for that Python version and retry. See the [source venv walkthrough](https://github.com/luigisaetta/ai-fraud-detective/blob/main/docs/setup-venv.md).

    **uv:** you do not need Conda, nor Python already installed. uv installs Python,
    creates the virtual environment and installs the packages. See the
    [step-by-step uv setup guide](https://github.com/luigisaetta/ai-fraud-detective/blob/main/docs/setup-uv.md).

    Skip installation if `uv --version` already prints a version. Install uv with
    the official installer; it downloads uv into `~/.local/bin` and needs no
    administrator rights:

    ```bash
    <copy>
    curl -LsSf https://astral.sh/uv/install.sh | sh
    </copy>
    ```

    If you use Homebrew on macOS, you can run `brew install uv` instead.
    The installer adds `~/.local/bin` to your `PATH`, but only for new
    terminals. Close the terminal and open a new one, then check:

    ```bash
    <copy>
    uv --version
    </copy>
    ```

    You should see `uv` followed by a version number. Return to the repository
    root in a terminal with no other environment active. If the prompt starts
    with `(base)` or another name in brackets, run `conda deactivate` or
    `deactivate` first. Create the environment once:

    ```bash
    <copy>
    uv venv --python 3.12 --seed
    </copy>
    ```

    * `--python 3.12` uses Python 3.12. If uv does not find it on your machine,
      it downloads it: this happens once, and takes a few seconds.
    * `--seed` also installs `pip` in the environment. uv does not need it, but
      some messages of the preflight and `AGENTS.md`, the instructions for Codex,
      use `pip install`: with `--seed` those commands work too.

    If a `.venv` folder already exists, for example from the venv path, you do
    not need a new one: skip creation and reuse it, as long as its Python is
    3.11 or later. Activate it now and whenever you return to the repository
    in a new terminal:

    ```bash
    <copy>
    source .venv/bin/activate
    </copy>
    ```

    Check the interpreter and install the dependencies:

    ```bash
    <copy>
    python -c "import sys; print(sys.version); print(sys.executable)"
    uv pip install -r requirements.txt -r requirements-dev.txt
    </copy>
    ```

    The first line should start with `3.12`, or with the version of the
    `.venv` you reused (3.11 or later), and the path should point to
    `.venv/bin/python` inside your checkout. If it points elsewhere, activate
    the environment again before continuing.

    `uv pip install` works like `pip install`: it reads the same files and
    installs into `.venv`.

3. **Conda and venv:** confirm the active interpreter and install the pinned application dependencies and development tools:

    ```bash
    <copy>
    python -c "import sys; print(sys.executable)"
    python -m pip install -r requirements.txt -r requirements-dev.txt
    </copy>
    ```

4. All three paths rejoin here. `requirements.txt` also installs the OCI CLI.
    Run the commands in the terminal where the workshop environment is active:

    ```bash
    <copy>
    oci --version
    </copy>
    ```

    It must print 3.96.3 or later. An older CLI, such as one installed with
    Homebrew, does not know the `--sandbox-config` option. `which oci` shows
    which CLI runs.

    Expected result: Python points into your chosen environment, installation succeeds and the OCI CLI is 3.96.3 or later. To resume later, enter this checkout and repeat only its activation command. To leave Conda use `conda deactivate`; for uv or venv use `deactivate`.

## Task 2: Create the Generative AI project

1. OCI is required even with OpenAI as the model provider. Choose the OCI
    profile in `~/.oci/config` that has permission to create the project in
    your compartment. Use a region that supports OCI Sandboxes and has
    capacity in your tenancy.

    Set `YOUR_OCI_AUTH` to `api_key` for a profile with an OCI API signing key
    or to `security_token` for a profile created with `oci session authenticate`.
    Follow your organization's approved process for setting up credentials.
    The model provider's API key is configured separately in Task 3.

2. Replace the other `YOUR_...` placeholders with your compartment OCID,
    profile name, and region. If your OCI config file is stored elsewhere,
    change `--config-file` to its path. See the [OCI CLI authentication guide](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/clitoken.htm).

    ```bash
    <copy>
    oci generative-ai generative-ai-project create \
      --compartment-id YOUR_COMPARTMENT_OCID \
      --config-file "$HOME/.oci/config" \
      --profile YOUR_OCI_PROFILE \
      --region YOUR_OCI_REGION \
      --auth YOUR_OCI_AUTH \
      --display-name fraud-detective \
      --conversation-config file://config/project-conversation.json \
      --short-term-memory-optimization-config file://config/project-short-term-memory.json \
      --sandbox-config file://config/sandbox-project-deny-all.json
    </copy>
    ```

    Alternatively create the project in the OCI Console with these same settings. If using an existing project, verify them before reuse:

    | Setting | Required value from supplied configuration |
    | --- | --- |
    | Conversations and responses | Retained 720 hours |
    | Short-term memory | Enabled, condenser `openai.gpt-oss-120b` |
    | Long-term memory | Not enabled |
    | Sandboxes | Enabled, `MANAGED` networking, `DENY_ALL` outbound policy |

3. Save the returned project OCID. The network policy cannot be changed after creation; recreate an incorrectly configured project. Use a dedicated workshop project because cleanup considers every sandbox in it. Keep the supplied project configuration for both provider paths because preflight checks it.

    Expected result: an active project with these settings and sufficient sandbox capacity.

## Task 3: Configure the provider and credentials

1. Choose where the model runs. OCI supplies the execution workspace either way; the selected model provider stores the investigation conversation.

    | Layer | OpenAI, usual path | OCI Generative AI, alternative |
    | --- | --- | --- |
    | Investigation model | OpenAI | OCI Generative AI |
    | Stored conversation | OpenAI platform/account settings | OCI project settings from Task 2 |
    | Conversation compaction | Not explicitly configured by this application | OCI project short-term memory |
    | Analysis execution | OCI Sandbox | OCI Sandbox |

    Neither path enables long-term memory across investigations. Blocking sandbox outbound traffic contains the analysis code; your local application still sends selected tool output to the model provider and saves reports locally. Use the invented workshop data.

2. Create a secrets file only if `.env` does not already exist:

    ```bash
    <copy>
    cp .env.example .env
    </copy>
    ```

    Edit it privately. Never paste keys into chat or commit them. Environment variables already exported in your shell take precedence over `.env`. Edit the existing sections of `config/settings.toml`; do not append duplicate tables.

    | Choice | Secret in `.env` | `[model]` settings |
    | --- | --- | --- |
    | OpenAI, usual path | `OPENAI_API_KEY` | `provider = "openai"`, `model_id = "gpt-6.1-sol"` |
    | OCI Generative AI, alternative | `OCI_GENAI_API_KEY` | `provider = "oci"`, `model_id = "openai.gpt-6.1-sol"` |

    The checked-in settings default to OCI: explicitly select OpenAI for the usual path. These model IDs are the source examples; your key must have access. Use a supported tool-calling Responses model if an example is unavailable, then verify it in Task 4.

    For OpenAI, obtain the key through your OpenAI platform account. For OCI, obtain a Generative AI API key in the authorized compartment and confirm the model and condenser are available in the region. The [source IAM guide](https://github.com/luigisaetta/ai-fraud-detective/blob/main/docs/oci-policies.md) distinguishes user SDK permissions from API-key model permissions.

3. Both paths also require these settings:

    * `[oci]` uses the project OCID from Task 2 as `project_id`. Set `region`, `config_file`, `profile`, and `auth` to the values used to access that project.
    * `[sandbox]`: leave the supplied defaults unchanged. The sandbox's Python runtime is independent of your local environment.
    * `[decisions]`, for the optional Lab 4: the default uses `OPENAI_API_KEY`.
      With OCI only, set `provider = "oci"` and `model_id = "openai.gpt-6-luna"`;
      it uses `OCI_GENAI_API_KEY`. See [Lab 4](../workshops/index.html?lab=lab4).

    If `oci.project_id` is still the example value, configuration now reports:
    `oci.project_id is still the example value: set the OCID of the project created in Lab 0, step 2`.
    Replace it with the project OCID saved in Task 2.

    Expected result: settings select exactly one investigation model provider while retaining OCI sandbox configuration. Both paths rejoin at Task 4.

## Task 4: Verify configuration and model tool calling

1. Run the quick preflight from the repository root.

    ```bash
    <copy>
    python -m fraud_detective.preflight --quick
    </copy>
    ```

    This checks local dependencies, configuration, OCI credentials, project settings and permissions. It also calls the selected model to check that it can request a tool and continue the conversation; it creates no sandbox. Fix each failed check using its printed hint, then rerun.

    The *Lab 4 settings* step checks `[decisions]` and its API key without
    calling the model. It only warns when a key is missing, because Labs 1–3
    do not need it. Follow the hint to configure OpenAI or OCI before Lab 4.

    Expected result: quick checks pass for your chosen provider.

## Task 5: Verify sandbox execution and isolation

1. Run this yourself when ready to create a chargeable OCI test sandbox:

    ```bash
    <copy>
    python -m fraud_detective.preflight
    </copy>
    ```

    It checks runtime tools, transfers and reads back a file, verifies an outbound request is blocked, and requests cleanup.

    Under normal conditions, sandbox creation and deletion together take less
    than 20 seconds. Creation may occasionally take several minutes; the preflight
    shows progress while you wait. You can read Lab 1 meanwhile: it does not need
    a sandbox.

2. A successful run looks like this (shortened):

    ```text
     ✔ [ 1/12] Local environment  Python 3.12.0 (...), oci 2.192.0, openai 3.55.1, ...
     ✔ [ 5/12] Project            fraud-detective: ACTIVE, conversations 720 h, short-term memory (openai.gpt-oss-120b), sandboxes enabled, network MANAGED/DENY_ALL
     ✔ [ 7/12] Model              openai.gpt-... called get_utc_time, conversation continued on the server (4.4 s)
     ✔ [ 8/12] Sandbox            RUNNING in ... s (python-3.11, SMALL)
     ✔ [ 9/12] Runtime tools      python3 grep awk sed timeout unzip curl
     ✔ [10/12] File transfer      1 MiB written and read back intact (2.0 s)
     ✔ [11/12] Network isolation  outbound blocked in ... s (...)
     ✔ [12/12] Cleanup            test sandbox stopped and deleted

    All checks passed. You are ready for Lab 1.
    ```

    Expected result: `All checks passed`. If cleanup reports that the sandbox is still stopping, record its ID and complete deletion in Lab 3.

## Task 6: Read the coding rules

1. Read the source checkout's `AGENTS.md`. Codex must preserve provided infrastructure, existing tests, configuration and secrets, and implement only the current lab modules. Do not have Codex read `solutions/` or instructor-only case documentation.

    **Tested Codex setup.** The prompts were tested with the Codex extension for
    VS Code (`openai.chatgpt`) 26.1120.50957, with Codex 0.171.0-alpha.13.2,
    model `gpt-6.1-sol` with medium reasoning. A later Codex version, or the
    Codex CLI, should work as well. With a lighter model Codex may need more
    time, and more rounds of fixes, to make the tests pass. The acceptance tests
    are the check whatever the model: if the code still fails them, give Codex
    the test output and ask it to fix the code, or use the reference solution as
    in the source lab's *Stuck?* section.

    You configure your own settings in this setup lab; later coding prompts must preserve them. Application tests use synthetic fixtures and fake services so you can check code without cloud calls.

    Expected result: you can explain `DENY_ALL`, distinguish `.env` from `.venv`, and identify which service stores your investigation conversation.

If you are short on time, follow the [Easy Path](https://github.com/luigisaetta/ai-fraud-detective/blob/main/docs/easy-path.md) to run the investigation with the reference solutions after setup and the quick preflight.

You may now [**proceed to the next lab**](../workshops/index.html?lab=lab1) if you are building the tools with Codex.

## Acknowledgements

* **Author** - L. Saetta
* **Last Updated By/Date** - L. Saetta, December 2026
