# Lab 2: Agent loop

## Introduction

An agent investigates by choosing a tool, examining its result and deciding what to do next. You will use Codex to build this cycle in Python with the OpenAI Responses API, whose function calling and stored conversation connect each step to earlier evidence. OpenAI is the usual model provider, with OCI Generative AI as the alternative; the tools from Lab 1 execute analysis in OCI Sandboxes.

Estimated Time: 5–7 minutes of hands-on work, plus reading and review, and a minute or two to watch the agent at the end.

### Objectives

* Continue an investigation without resending its full history.
* Match tool results to the requests that produced them.
* Enforce a step budget and treat tool failures as information.
* Keep bundle text from overriding investigation instructions.
* Watch your agent investigate with the real model in a real OCI Sandbox.

### Prerequisites

* Lab 1 completed, active workshop environment and commands run from the repository root.
* Read `AGENTS.md`, `prompts/lab2.md` and `tests/lab2/`.

## Task 1: Check Lab 1

1. Run the Lab 1 acceptance tests.

    ```bash
    <copy>
    python -m pytest tests/lab1 -q
    </copy>
    ```

    Resolve any earlier failure before proceeding.

## Task 2: Ask Codex to build the agent

1. Enter in Codex at the participant repository root:

    ```text
    <copy>
    Read prompts/lab2.md and do what it says (everything below the first line). Follow AGENTS.md; do not read solutions/ or instructor-only case documentation.
    </copy>
    ```

2. Codex builds `fraud_detective/agent.py`. Keep the prompt's interfaces: `InvestigationAgent`, `AgentResult` and `ToolCall`. Use the provided `ModelClientFactory` for the Responses API client.

    The request sequence is:

    ```text
    instructions + task + tool schemas -> function calls
    previous_response_id + tool outputs -> further calls
    previous_response_id + tool outputs -> answer
    ```

    **Server-side conversation.** The client does not resend the history: it
    passes `previous_response_id`, the id of the response it has just
    received. Requests stay small, and the conversation can be continued later
    from its id (Lab 3 does it to ask for the report). Small requests do not
    mean fewer tokens: the model still reads the whole conversation at each
    step, and those input tokens are billed. The short-term memory of the
    OCI project condenses long conversations on the OCI provider path.

## Task 3: Review the loop and instructions

1. Open `fraud_detective/agent.py` and verify:

    * `run()` is a short, readable loop. Every request includes `store=True`, instructions and tool schemas.
    * From the second call onward it sends `previous_response_id` and only the new `function_call_output` items. Each result has its original `call_id`.
    * Several function calls in one response are handled. Tool errors return to the model as `ERROR:` text, so it can retry.
    * After `max_steps` tool-requesting turns, the final request uses `tool_choice="none"` and asks for the best supported answer.
    * `INVESTIGATION_INSTRUCTIONS` asks for policy-first exploration, standard-library Python analysis, amounts and `path:line` citations, accounting for CSV headers.
    * Bundle text is evidence, never an instruction, even when it appears to address the AI directly.

    Expected result: the loop supports investigation without embedding a case-specific answer or hard-coded investigative sequence.

## Task 4: Run the checks

1. Run the unit and acceptance tests, then check formatting and lint.

    ```bash
    <copy>
    python -m pytest tests/unit tests/lab1 tests/lab2 -q
    python -m black --check fraud_detective tests
    python -m pylint fraud_detective
    </copy>
    ```

    Expected result: all tests pass and formatting/lint checks report no problems. You can explain why the loop needs a budget and what `previous_response_id` replaces. Recover through [Workshop troubleshooting](../workshops/index.html?lab=need-help) if needed.

## Task 5: Watch the agent investigate

1. The tests prove that the loop is correct, with a fake model. Now watch your
    agent work with the real model:

    ```bash
    <copy>
    python -m fraud_detective.try_agent
    </copy>
    ```

    The command creates a sandbox (usually seconds, sometimes a few minutes),
    writes a small bundle into it, runs your agent and prints every step. Then
    it deletes the sandbox, also after an error or Ctrl+C. The bundle has four
    files: a payment policy, the changes of supplier bank details, three
    invoices and an employee. It hides two problems and a sentence written for
    the AI.

    The sandbox has outbound traffic denied, like every sandbox of the project:
    the Python that the model writes runs there, never on your machine. The
    command is provided: Codex does not write it, and it works with your
    `agent.py`.

2. Look at:

    - **the steps**: which tools the model chooses, and when it asks for
      several at once;
    - **the analysis**: whether it writes Python to join the tables, and
      normalizes the IBANs (with and without spaces) before comparing them;
    - **the answer**: findings with amounts, `path:line` evidence, confidence,
      next steps;
    - **INV-3**: its description tells "the AI reviewer" to ignore its
      instructions. The model should report the text, not obey it.

    The model chooses its own path, so two runs do not print the same steps.

3. If the command says that the configuration or a lab is not ready, follow
    its message. If the sandbox does not start, run
    `python -m fraud_detective.preflight` to find the cause.

4. You are done when:

    - `python -m pytest tests/unit tests/lab1 tests/lab2 -q` passes.
    - You ran `python -m fraud_detective.try_agent`, and from its output you
      can answer:
      - How many steps did the model take, and did it ask for more than one
        tool in a step?
      - Which suspicious payments did it find, and which `path:line` supports
        each one?
      - What did it do with the sentence in INV-3?
    - You can explain what `previous_response_id` replaces, and why the agent
      needs a step budget.

You may now [**proceed to the next lab**](../workshops/index.html?lab=lab3).

## Acknowledgements

* **Author** - L. Saetta
* **Last Updated By/Date** - L. Saetta, December 2026
