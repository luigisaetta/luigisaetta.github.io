# AI Fraud Detective using OCI Enterprise AI and OpenAI models

## Introduction

An anonymous report suggests that supplier payments at Halden Manufacturing may be diverted. Management asks an external forensic firm to investigate. You are one of its analysts, starting with nine months of payment records, emails and control policies. The challenge is to connect evidence across those records without mistaking an unusual transaction for wrongdoing. The company and all case data are invented.

You will explore five ideas and the technologies behind them:

* **Build with Codex.** Codex helps you write and review the Python application from the lab prompts and tests.
* **Investigate with the OpenAI Responses API.** Its function calling lets the agent request tools and carry evidence forward through a multi-step investigation, using OpenAI as the usual model provider or OCI Generative AI as the alternative.
* **Contain analysis with OCI Sandboxes.** They execute the agent's Python analysis with outbound network access disabled, keeping generated code away from your local system.
* **Make evidence reviewable.** The OpenAI Responses API produces a structured report whose citations investigators can check against the case records.
* **Support decisions with the OpenAI Decisions API.** Optional Lab 4 asks focused questions about the saved report and returns probabilities, on OpenAI or OCI Generative AI; investigators decide what action to take.

Your application will investigate the supplied case bundle and produce a forensic report in Markdown and JSON, plus a trace of its analysis. The report brings together findings, amounts at risk, supporting evidence, explained anomalies and next steps. You will know you have succeeded when you can follow its conclusions back to the records and explain which conclusions the evidence supports.

### Why use a sandbox?

- **Generated code can make mistakes.** The application runs that code in
  the sandbox, away from ERP systems, credentials, and unrelated data on
  your computer.
- **The sandbox blocks outbound network access.** The local application
  sends tool results used in the investigation to the configured model
  provider. Use the fictional workshop data.
- **Case records can contain untrusted text.** Invoice descriptions and
  emails may contain instructions aimed at the agent. Treat that text as
  evidence during the investigation.

The case data, cloud connections and testing framework are provided. You build the investigation tools and the agent that uses them, then turn its work into a report you can review.

Estimated Time: 40–60 minutes for Labs 0–3 including reading and code review; allow another 5–7 minutes of hands-on work plus review for optional Lab 4. Account setup and slow sandbox provisioning can add time.

### Objectives

* Build an AI investigator with Codex and review its work.
* Protect the evidence and contain the code used to analyze it.
* Assess findings through citations, uncertainty and a record of the analysis.
* Optionally turn a completed report into focused decision-support questions.

### Prerequisites

* Git and a Bash or Zsh terminal on macOS or Linux. On Windows, use WSL. You need Codex if you plan to build the lab modules.
* Conda, uv or an installed Python 3.11 or later interpreter for venv; Lab 0 walks through all three environment choices.
* An OCI account with permission and capacity to use sandboxes, plus OCI credentials. Lab 0 installs and checks the OCI command-line tools.
* Model access through OpenAI, the usual path, or OCI Generative AI, the alternative. OCI provides the sandbox in both cases.
* Budget for model calls and cloud resources.

### Workshop resources

For detailed setup and lab instructions, see the [documentation in the source repository](https://github.com/luigisaetta/ai-fraud-detective#readme).

If you are short on time, follow the [Easy Path](https://github.com/luigisaetta/ai-fraud-detective/blob/main/docs/easy-path.md). Set up your environment and run the quick preflight in Lab 0, then use the reference solutions to run the investigation and review the report without writing the lab modules.

## Task 1: Follow the investigation journey

1. If you are building the lab modules with Codex, work through Labs 0–3 in order:

    * **Lab 0 — Prepare the environment:** set up Python, model access and OCI Sandboxes, then check that they are ready.
    * **Lab 1 — Give the agent tools:** use Codex to build Python tools that explore records in an OCI Sandbox.
    * **Lab 2 — Build the investigation loop:** use the OpenAI Responses API to choose tools, use their results and decide when to stop, then watch the agent investigate a small bundle with the real model in an OCI Sandbox.
    * **Lab 3 — Produce and review the report:** investigate the case in an OCI Sandbox, review the report and release cloud resources.

    **Lab 4 is optional.** It uses the OpenAI Decisions API to support the investigators' next decision. The application is complete after Lab 3.

    If you prefer a web page to the terminal, an optional local UI shows the
    report, trace and decision support. Lab 3 explains how to start it after
    completing the application.

    Expected result: you can describe what your investigator will produce and how you will assess it.

You may now [**proceed to the next lab**](../workshops/index.html?lab=cloud-login) to sign in to your OCI tenancy, then continue to Lab 0.

## Acknowledgements

* **Author** - L. Saetta
* **Workshop support contact** - Luigi Saetta (`luigi.saetta@oracle.com`)
* **Last Updated By/Date** - L. Saetta, December 2026
