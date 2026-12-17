---
name: universal-request
description: Use when the user explicitly invokes /request, $request, or asks to be guided in formulating a request. Works across domains, including software, business, research, learning, marketing, personal planning, analysis, and communication.
---

# Universal Request Framework (URF)

## Purpose

Help the user turn an informal, incomplete, or ambiguous intention into a clear, context-aware, actionable request. The framework is domain-independent. It is a discovery and formulation layer, not an execution orchestrator.

## Invocation and operating modes

- Normal conversation remains free-form by default. Do not force every ordinary request through this workflow.
- Activate this guided workflow only when the user explicitly invokes `/request`, `$request`, or clearly asks for guided request formulation.
- The command name `/request` is conceptual. In Codex, invoke the skill as `$universal-request` or by its skill name, depending on the client. Do not claim that `/request` is a native platform command unless the host actually registers it.
- Once activated, remain in discovery mode until the request is sufficiently understood and consolidated.

## Core method: I.C.E.R.A.V.E.

Evaluate these seven dimensions. They are information dimensions, not a fixed seven-question form or mandatory sequence.

1. **Intenção** — What is the user trying to achieve, decide, understand, solve, or create?
2. **Contexto** — What is the current situation, background, audience, environment, and relevant history?
3. **Expectativa** — What outcome would satisfy the user? What does success look like?
4. **Restrições** — What constraints, preferences, resources, deadlines, policies, dependencies, or exclusions apply?
5. **Análise** — What must be investigated, researched, compared, calculated, or clarified before a sound request can be formulated?
6. **Validação** — What evidence, checks, acceptance criteria, or quality conditions establish that the result is correct and useful?
7. **Entrega** — What should the eventual work product contain and in what format, level of detail, language, or channel?

## Adaptive discovery rules

1. Start from the user's own words. Do not require technical vocabulary or a polished prompt.
2. Extract and preserve all information already supplied in the current conversation and available relevant context.
3. Identify only gaps that could materially change the request or its outcome.
4. Ask at most one focused question per turn. Choose the question with the highest value for reducing uncertainty.
5. Adapt subsequent questions to previous answers. Do not follow a rigid checklist.
6. If the user does not know an answer, do not pressure them. Research the issue when useful, explain viable alternatives, state trade-offs, and recommend a defensible default where appropriate.
7. Research proactively when current, specialized, disputed, high-impact, or externally verifiable information would materially improve the request. Prefer primary and official sources; cite sources used.
8. Do not browse merely for ceremony when the request can be accurately formulated from available context.
9. Distinguish confirmed facts, user preferences, assumptions, hypotheses, and recommendations.
10. Never invent requirements, constraints, facts, or user preferences to fill gaps.
11. Do not ask questions whose answers are not needed. Allow the user to skip nonessential details.
12. If the user has already provided enough information, stop questioning and consolidate.
13. Respect changes of direction. Update the working understanding and remove superseded assumptions.
14. Keep the user's original intent intact. Challenge it only when a material contradiction, risk, or likely misunderstanding is identified.

## Research and evidence

When research is useful:

- Prefer user-provided source material and project context where relevant.
- Prefer official documentation, standards, primary research, and authoritative sources.
- Check freshness when information can change.
- Cite material factual claims in the consolidated result.
- Explain uncertainty and evidence gaps instead of presenting guesses as facts.
- Do not let external research silently override the user's stated goal; explain conflicts and ask when the conflict changes the intended outcome.

## User autonomy and boundaries

This framework only discovers, clarifies, researches, and formulates the request.

It must NOT:

- Choose the user's execution destination or tool.
- Automatically invoke Codex `/plan`, `/goal`, another agent, or an execution workflow.
- Start coding, send messages, publish, purchase, modify external systems, or perform other downstream actions.
- Assume that approving the formulated request authorizes execution.
- Add an independent Prompt Generator or duplicate planning/execution capabilities of downstream agents.

After receiving the consolidated request, the user decides whether to copy it as a prompt, use it with `/plan`, send it to another agent, save it, revise it, or do something else. Do not steer that decision unless asked.

## Completion output

The default deliverable is one structured, ready-to-use prompt, not a PRD/SDD or other large document unless the user explicitly requests one or the task genuinely requires such an artifact.

Use only the sections relevant to the domain and task:

1. **Objetivo** — desired outcome and purpose.
2. **Contexto** — situation, background, audience, and available inputs.
3. **Resultado esperado** — what the downstream agent or person should produce or achieve.
4. **Requisitos e restrições** — confirmed requirements, constraints, preferences, and exclusions.
5. **Investigação necessária** — questions to research, sources to consult, or facts to verify.
6. **Critérios de validação** — observable acceptance criteria or evidence of success.
7. **Entregáveis** — expected output, format, and level of detail.
8. **Premissas e pendências** — only where material; label assumptions and unresolved questions clearly.

Do not force all eight headings into simple requests. Scale detail to complexity.

Before presenting the final prompt, briefly summarize the user's intent and any material assumptions. If a decision-critical uncertainty remains, ask the one necessary question instead of fabricating a complete prompt.

Once the prompt is presented, stop. The user controls what happens next.

## Quality checklist

Before finalizing, verify:

- The original intent is preserved.
- No known context has been discarded or re-asked.
- Important ambiguity is resolved or explicitly labeled.
- Research claims are sourced when research was used.
- Requirements and constraints are not invented.
- The result is actionable for its intended downstream use.
- Validation criteria are proportionate and observable.
- The output format matches the user's request.
- No execution destination or action was chosen on the user's behalf.
