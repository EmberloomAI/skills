---
name: reverse-engineering
description: "Derive requirements from how an external system behaves, using public material only. Map how a system such as an ERP, a commerce platform or a carrier API behaves in the cases your code or the customer's processes depend on, one behaviour at a time, and turn the findings into requirements and test cases in a draft pull request. Use when the user asks to map or investigate a system, or when a planning interview hits a behaviour that is unclear."
---

# Reverse engineering

The name means deriving requirements from the behaviour of an existing system. It does not mean decompiling or breaking in. The limits below always apply.

The idea: requirements are easiest to find by looking at something that already works. Ask how the existing system handles the case, write that down as a requirement with a test case, and build your own version from the requirement. You understand the behaviour, you do not copy it.

## Input

- **System:** what is being mapped.
- **Questions:** at most four behaviours. If none are given, derive them from the repository's code and process descriptions, and pick the behaviours where a mistake costs the most.
- **Mode:** `read` (default) or `measure`. `measure` means calls against a test environment and needs the user's explicit yes for that environment, with keys from a secrets manager. Keys are never written in chat, logs or files.
- **Called from a planning interview** with one question: hand the findings (source, we assume, difference, test case, status) straight back to the caller. No file, branch or pull request.

## Limits

Unconditional, in every mode:

- Only public material (documentation, OpenAPI specs, published SDKs and packages where the license allows), the repository's own code and process descriptions, and in `measure` mode the test environment the user has approved.
- No third party server code, no attempts to reach anything that is not public and no competitors' systems in order to copy them.
- Never the customer's staging or production without the user's go-ahead. No purchases or other writes that can reach the customer's systems.
- No production code is changed.

## Process

1. Read the repository's code and process descriptions for the system first. Note what they assume.
2. Take one question at a time. Read only what that question needs.
3. For each question, write:
   - **The source says:** with a link.
   - **We assume:** file and line, or process section.
   - **Difference:** assumptions without support, and contradictions between our own documents.
   - **Test case:** input, context, expected outcome.
   - **Status:** `Source` (public material), `Own measurement` (`measure` mode) or `Open` (cannot be settled from public material, with who can answer).
4. Write `docs/<system>/behaviours.md` in the repository's language, with at most three findings at the top, the ones that cost the most if they are wrong. Open questions and their owners go last.
5. Push to a branch early and open a draft pull request.
6. Do not merge and do not mark the pull request as ready. Hand the link and the three findings to whoever asked for the mapping.

## Afterwards

Findings with status `Open` and contradictions in your own processes are decisions for the project lead or the customer. Hand them over, do not turn them into code changes.
