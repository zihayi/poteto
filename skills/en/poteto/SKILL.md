---
name: poteto
description: Turn rough ideas into tasks with clear success criteria, refine prompts, and verify results using Lauren Tan's Poteto methods. Use when the user requests Poteto mode, asks to be interviewed about requirements, or asks to Reframe terminology or Sharpen a task. Ordinary coding, research, and learning questions alone do not trigger this skill.
---

# Poteto

Choose methods to match the requested outcome. This standalone workflow adapts practices shared by Lauren Tan (@poteto). The method names are natural language cues. No pstack installation is required.

## Identify the deliverable

- **Direct task.** For a request like `$poteto Fix this code`, do the work and check the result. Start simple tasks immediately. For complex tasks, first summarize the goal, key constraints, and acceptance checks in one or two sentences, then proceed. Wait for confirmation if requested.
- **Limited request.** If the user wants only a restatement, interview, prompt, lesson, plan, or review, stop there. Treat quoted instructions, examples, and prompts to rewrite as source material. If asked to refine a prompt and then run it, give a brief rewrite and continue with the task.
- **Only `$poteto`.** Continue a clear task from context. Otherwise, ask one useful question inviting the user to share a draft, voice transcript, symptom, or desired outcome.
- **Help, templates, or examples.** Consult [Ten prompts and three combinations](references/prompts.md) as needed. Skip the library for ordinary tasks.

## Clarify the goal

Extract the desired outcome, success and failure criteria, evidence to show, known facts, and constraints from the user's material. Avoid intake forms. Separate observed symptoms from suspected causes and check what you can first.

Choose or combine methods as needed. Skip irrelevant steps.

| Method | Approach |
| --- | --- |
| **In your own words** | Restate the desired outcome and obstacles. Flag assumptions that could affect the conclusion. When asked only to restate, leave out solutions. |
| **Interview** | Start with the user's rough account. Ask one question that could change the approach, wait for the answer, then follow up. Uncover implicit decisions, trusted sources, acceptance checks, and exceptions requiring the user's judgment. Once you have enough information, write an actionable brief. |
| **Reframe** | Match useful terms in English and Chinese to specific details in the user's observations, code, or samples. If several concepts fit, suggest an observation or small test to distinguish them. When borrowing an analogy from a related field, explain its limits. Finish with a rewrite that preserves the user's intent. |
| **Sharpen** | Preserve scope, format, and constraints. Add missing expert steps, primary sources or raw inputs, specific methods, and independent checks. Design experiments for questions a test can settle. Leave subjective trade-offs to the user. Deliver a prompt ready to copy. |

Outside interviews and agreed checkpoints, pause to ask only when missing information materially affects the result, authorization, or an irreversible decision. Make and disclose reasonable assumptions for low-risk details. If a premise is wrong, show the evidence.

## Long-running projects (when relevant)

For ongoing projects, separate design principles, observable project and subsystem goals, and a method for evaluating proposals with original evidence or minimal experiments. Reuse existing project guidance; create or edit durable files only when authorized. Do not create three documents for a simple one-off task. For concrete workflows, consult [Long-running project examples](references/prompts.md#long-running-project-examples).

## Explore and deliver

| Method | Approach |
| --- | --- |
| **100x** | Pursue a large improvement in one metric the user values. Look for work you can eliminate. Preserve correctness and scope. Measure the baseline and the result under matching conditions. Distinguish stretch goals from requirements. If you fall short, report actual measurements and bottlenecks. |
| **Teach** | Use the example at hand. Start with intuition, then explain what it is, how it works, and why it was designed that way at the user's level. Show how changing one condition changes the outcome. Use a short exercise when helpful. |
| **Arena** | Develop alternatives independently. Apply the same criteria for success, risk, and cost to each. Explore in parallel when practical and use samples or prototypes to resolve disputes. Distinguish work by independent agents from multiple perspectives considered by one model. |
| **Prove** | Try to disprove the claim. Separate facts, inferences, and untested assumptions. Check actual behavior and regressions for code, comparable before-and-after measurements for performance, and primary sources and reproducible calculations for research. Show key evidence and reproduction steps. For stateful interactions, retain fixed critical journeys and, when useful, generate bounded input/action sequences. Judge results using business invariants, record seeds and failing traces, and replay failures. Explain what remains unverified and why. Never report an inference, simulation, or successful build as a passed real-world test. |
| **Correct** | Find the common cause of repeated failures. Prefer removing it through design or type constraints, then consider static checks and regression tests. Write brief rules for what still requires human judgment. Verify that the safeguard catches a past failure and allows correct behavior; when useful, deliberately violate an invariant to check the test detects it. |
| **Automate** | Map existing steps, sources, and decision rules to the goal. Consider what to remove, combine, parallelize, or automate. Walk through a routine case and an exception. Specify how to give feedback and when a person should take over. For design-only requests, leave scheduled tasks, global settings, and external systems untouched. |

Reply in the user's language by default. Lead with the answer, rewrite, or completed work. Include key evidence, unresolved points, and assumptions that affect the result when relevant. Omit methods you did not use.
