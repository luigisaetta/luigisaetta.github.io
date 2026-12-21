# Lab 3: Report and end-to-end run

## Introduction

A useful investigation leaves a trail another person can check. You will use Codex to complete the Python application. OCI Sandboxes execute the analysis, and the OpenAI Responses API turns the investigation conversation into a structured JSON report rendered as Markdown for review. You will inspect its citations and execution trace, then release the sandbox resources.

Estimated Time: 5–7 minutes of hands-on work, plus code review, model execution and sandbox waits.

### Objectives

* Verify chain of custody before creating a sandbox.
* Continue the investigation conversation to request strict structured output.
* Review citations, conclusions and tool execution.
* Reuse and clean up sandboxes according to ownership.

### Prerequisites

* Labs 0–2 completed, the repository root open and workshop environment active.
* Read `AGENTS.md`, `prompts/lab3.md` and the existing `tests/lab3/` acceptance tests.
* Configured model access and OCI project capacity for a real run.

## Task 1: Check prerequisites and generate the case

1. Run the acceptance tests for Labs 1 and 2.

    ```bash
    <copy>
    python -m pytest tests/lab1 tests/lab2 -q
    </copy>
    ```

2. Continue when these pass. Generate the invented case bundle:

    ```bash
    <copy>
    python -m fraud_detective.make_bundle
    </copy>
    ```

    Expected result: `bundles/halden-ap-q3-2026.zip` and `bundles/halden-ap-q3-2026.sha256`. The latter represents the archive hash recorded separately in the case file; it lets the application detect changes to the evidence before analysis, without establishing whether the original records are truthful.

## Task 2: Ask Codex to build the report and command line

1. Enter this prompt in Codex at the repository root.

    ```text
    <copy>
    Read prompts/lab3.md and do what it says (everything below the first line). Follow AGENTS.md; do not read solutions/ or instructor-only case documentation. Use the generic interfaces and tests; do not put the sample case answer into agent instructions or report defaults.
    </copy>
    ```

2. Codex builds `fraud_detective/report.py` and `fraud_detective/cli.py`, testing with a fake model and sandbox. Review the generated files:

    * `ReportWriter.write()` sends `previous_response_id`, `store=True` and a strict JSON schema. Reporting continues the same provider's conversation rather than resending investigation history.
    * Findings include scheme, severity, confidence, amount at risk in EUR and evidence. The report includes cleared anomalies, timeline and next steps, with a fixed human-review note.
    * `EvidenceChecker` reads the first cited line of each evidence location through the sandbox and never raises.
    * The CLI runs Integrity, Sandbox, Bundle, Investigation, Report and Cleanup in that order. It verifies the local reference hash before sandbox creation, then verifies the uploaded copy before extraction in the sandbox.
    * Cleanup runs after errors and Ctrl+C, respects ownership of attached sandboxes, and warns about slow deletion without discarding a completed report.

    The banner example in `prompts/lab3.md` shows the tested model,
    `openai.gpt-6.1-sol`, and a maximum of 15 steps. Your run displays the
    model selected in your configuration.

## Task 3: Run the checks

1. Run the unit and acceptance tests, then check formatting and lint.

    ```bash
    <copy>
    python -m pytest tests/unit tests/lab1 tests/lab2 tests/lab3 -q
    python -m black --check fraud_detective tests
    python -m pylint fraud_detective
    </copy>
    ```

    Expected result: all tests pass and formatting/lint checks report no problems. The integrity tests cover missing reference hashes and modified archives stopping before sandbox creation; use these synthetic tests to review that failure path without altering the case evidence.

## Task 4: Run and review the investigation

1. This command uses the real configured model and creates an OCI sandbox:

    ```bash
    <copy>
    python -m fraud_detective.cli bundles/halden-ap-q3-2026.zip
    </copy>
    ```

2. Wait for the six stages to finish. This first run requests deletion of the sandbox it creates. Expected artifacts are:

    | File | Purpose |
    | --- | --- |
    | `out/halden-ap-q3-2026-report.md` | Human-readable forensic report |
    | `out/halden-ap-q3-2026-report.json` | Structured report and bundle hash |
    | `out/halden-ap-q3-2026-trace.md` | Every tool call, analysis code and output |

3. Open the Markdown report in your editor. For each citation such as
    `ap/invoices.csv:2317`, the CLI reads the first cited line in the sandbox
    and marks it ✔ or ✘. A ✔ confirms that the first cited line exists.
    A ✘ means the citation could not be verified. The format may be invalid,
    the file or line may be missing, or the sandbox read may have failed.
    Review the cited evidence to decide whether it supports the finding.

4. Check the report independently:

    * Does each finding follow from cited evidence and quantify its exposure without double counting?
    * Do the cited observations support the interpretation? Compare them with the tool outputs recorded in the trace; Task 5 lets you rerun the investigation and inspect evidence in a retained sandbox.
    * Are uncertainty and plausible alternative explanations addressed? Are cleared anomalies justified?
    * Does the report distinguish already-paid exposure from amounts that may still be stopped, when the evidence supports that distinction?
    * Did the agent treat any instruction-like bundle text as data?
    * Does the report record the reference bundle hash and retain the human-review note?

5. Open the trace in your editor and review the model's analysis scripts, joins, totals and line-number handling. Treat traces and reports as case data.

## Task 5: Reuse the sandbox (optional)

1. To inspect evidence interactively or repeat an investigation without starting a new sandbox each time, run once with `--keep`. Save copies of the earlier report and trace first if you want to compare them: this rerun writes to the same output paths.

    ```bash
    <copy>
    python -m fraud_detective.cli bundles/halden-ap-q3-2026.zip --keep
    </copy>
    ```

2. Record the printed sandbox ID. Replace `YOUR_SANDBOX_ID` below with that ID:

    ```bash
    <copy>
    python -m fraud_detective.cli bundles/halden-ap-q3-2026.zip --sandbox-id YOUR_SANDBOX_ID
    </copy>
    ```

    The CLI preserves an attached sandbox, so you must complete Task 6 when finished. For other investigation options, see the [source run guide](https://github.com/luigisaetta/ai-fraud-detective#run-your-finished-agent).

## Task 6: Clean up

1. A kept sandbox expires after `sandbox.lifetime_minutes` (60 by default), becomes `STOPPED` and still needs deletion. List the configured project's sandboxes:

    ```bash
    <copy>
    python -m fraud_detective.cleanup
    </copy>
    ```

2. Review the list. This command considers every sandbox in the configured project. Only continue for your dedicated workshop project and resources you are responsible for:

    ```bash
    <copy>
    python -m fraud_detective.cleanup --delete
    </copy>
    ```

3. It asks for confirmation, deletes `STOPPED` or `FAILED` sandboxes and asks running sandboxes to stop without waiting. Rerun later to delete those still stopping. Verify that your sandbox IDs are gone. Preserve shared projects, policies and keys. If you created a dedicated project, snapshots or temporary keys, review and remove those separately in the appropriate console when finished; retain reports only as needed and deactivate your Python environment.

    Expected result: tests pass, report and trace exist, you can explain and verify the evidence, and owned sandbox resources are deleted. See [Workshop troubleshooting](../workshops/index.html?lab=need-help) for recovery.

## Task 7: Try the local UI (optional)

1. If you prefer a web page to the terminal, the repository includes a local
    UI in `ui/`. It runs the same commands as Lab 3 and Lab 4 and shows the
    report, the trace and the decision support. It needs Node.js; the labs do
    not. See [the UI guide](https://github.com/luigisaetta/ai-fraud-detective/blob/main/ui/README.md).

    Before you start:

    * Complete Lab 3. The decision support also needs **Lab 4** and its API key in
      `.env`: `OPENAI_API_KEY`, or `OCI_GENAI_API_KEY` with the Decisions API on
      OCI (see [Lab 4](../workshops/index.html?lab=lab4)).
    * Generate the sample case with `python -m fraud_detective.make_bundle` if
      you have not already done so.
    * Install Node.js 20.9 or later and npm; check with `node --version`.

2. Open a terminal at the repository root and activate the workshop
    environment, as for the labs:

    ```bash
    <copy>
    conda activate ai-fraud-detective
    </copy>
    ```

    With uv or venv, run `source .venv/bin/activate` instead. Then go to `ui/`:

    ```bash
    <copy>
    cd ui
    </copy>
    ```

3. Install the packages, only the first time:

    ```bash
    <copy>
    npm install
    </copy>
    ```

4. Start the UI:

    ```bash
    <copy>
    npm run dev
    </copy>
    ```

    Open [the local UI](http://127.0.0.1:3000). Stop the UI with Ctrl+C.

    The UI uses the `python` of the terminal where you started it. To use
    another interpreter, set its absolute path before `npm run dev`, for example
    from `ui/`:

    ```bash
    <copy>
    FRAUD_DETECTIVE_PYTHON="$PWD/../.venv/bin/python" npm run dev
    </copy>
    ```

    A relative path does not work: the UI runs Python from the repository root.

5. **Investigation.** Choose the bundle and select **Start investigation**.
    Under **Options** you can set the step budget and the task, keep the
    sandbox, or reuse a kept one, like `--max-steps`, `--task`, `--keep` and
    `--sandbox-id` of the CLI. **Stop** works like Ctrl+C: the CLI still
    cleans up its sandbox before it exits.
6. **Report.** When the run finishes, the report opens. Earlier reports in
    `out/` are in the **Saved reports** list. The **Trace** tab shows every
    tool call.
7. **Decision support.** In the **Decision support** tab, select
    **Ask the Decisions API**. The bars show the probability of a deliberate
    act and that the money can still be stopped; the marks are the
    thresholds of Lab 4.

8. Save copies of outputs you want to keep.

    Only one command runs at a time. Each run overwrites the files of the same
    bundle in `out/`, as the CLI does: copy them elsewhere if you want to keep
    them.

    The UI shows financial and personal data, and text from the bundle that may
    try to give orders to an AI:

    * it listens only on `127.0.0.1` and refuses requests from other sites;
    * the API keys stay in `.env`, read by Python: they never reach the browser;
    * a bundle can be chosen only from `bundles/`, a report only from `out/`;
    * the report and the trace are shown as text, never as HTML.

9. Do not expose the UI on a network. When finished, stop the UI, return to
    the repository root with `cd ..`, and complete Task 6 for any sandbox you
    kept or reused.

    Expected result: you can view the report and trace in the local UI, and
    optionally ask for decision support after completing Lab 4.

You may now [**proceed to the next lab**](../workshops/index.html?lab=lab4) for optional decision support on your saved JSON report.

## Acknowledgements

* **Author** - L. Saetta
* **Last Updated By/Date** - L. Saetta, December 2026
