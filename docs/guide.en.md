[简体中文](guide.zh-CN.md) · **English** · [Home](../README.en.md)

# Poteto guide

Poteto helps you turn a rough idea into a task with clear success criteria. You can ask Codex to refine a prompt, do the work, or check the result against evidence.

This guide translates a Chinese-language Codex workflow adapted from practices shared by Lauren Tan (@poteto). The method names below are plain-language cues. You can use the skill on its own, without installing pstack.

## How to start

Type `$poteto` followed by what you want. You can also ask for “Poteto mode,” ask Codex to interview you about your requirements, or use **Reframe** to find the right terms and **Sharpen** to refine a task. A coding, research, or learning question alone doesn't activate the skill.

- **Give Codex a task.** With a request like `$poteto Fix this code`, Codex does the work and checks the result. For a complex task, it first summarizes the goal, key constraints, and how it will check success in a sentence or two. If you ask it to wait for confirmation, it waits.
- **Ask for a specific deliverable.** If you want only a restatement, interview, prompt, lesson, plan, or review, Codex stops there. It treats quoted instructions, examples, and prompts to rewrite as source material. Ask it to “refine the prompt, then run it” to get a brief rewrite followed by the work itself.
- **Type just `$poteto`.** Codex picks up a clear task from the conversation. If there isn't one, it asks one useful question to get you started. A draft, voice transcript, symptom, or description of the outcome you want is enough.
- **Ask for help or templates.** Codex can draw on the [ten prompts](#ten-prompts-to-copy) and [three combinations](#three-ways-to-combine-methods) below. Ordinary tasks don't require loading the prompt library.

## How Poteto works

Codex starts with what you give it. It identifies the outcome, what counts as success or failure, what evidence to show, the known facts, and any boundaries it must respect. You don't need to fill out a form. Codex separates observations from possible explanations and checks what it can before asking you.

Use whichever methods fit the task. You can combine them or use just one.

### Clarify the goal

| Method | What Codex does |
| --- | --- |
| **In your own words** | Restates what you want, what's getting in the way, and which assumptions could affect the conclusion. If you ask for a restatement only, it stops before suggesting solutions. |
| **Interview** | Starts with your rough description. It asks one question at a time, waits for your answer, and follows up on decisions that would change the approach. It draws out how you decide, which sources you trust, how you check results, and which exceptions need your judgment. Once it has enough information, it writes a task brief. |
| **Reframe** | Matches useful terms in Chinese and English to details in your observations, code, or samples. If several concepts fit, it suggests an observation or small test to tell them apart. When a related field offers a helpful analogy, it explains where the analogy breaks down. It then rewrites the request in terms that preserve your intent. |
| **Sharpen** | Keeps your scope, format, and constraints intact. It fills in steps an expert would take that the original prompt left out, identifies primary sources or raw inputs, spells out methods, and gives you an independent way to check the result. It designs experiments for questions a test can settle and leaves subjective trade-offs to you. You get a prompt ready to copy. |

Outside an interview or an agreed checkpoint, Codex pauses for a question only when the answer would materially change the outcome, what it's authorized to do, or an irreversible decision. It can make and disclose reasonable assumptions about low-risk details. If a premise is wrong, it explains the evidence.

### Explore, learn, and verify

| Method | What Codex does |
| --- | --- |
| **100x** | Looks for a large improvement in one metric you care about, including whether it can eliminate a step entirely. It preserves correctness and scope, measures before and after under the same conditions, and distinguishes a stretch goal from a requirement. If the goal is out of reach, it reports the measurements and the bottleneck. |
| **Teach** | Starts with an intuitive explanation grounded in the example at hand. It explains what the concept is, how it works, and why it was designed that way, going deeper at your level. It shows how changing one condition changes the outcome and can give you a short exercise to check your understanding. |
| **Arena** | Develops alternatives independently and judges each against the same success criteria, risks, and costs. When practical, it explores options in parallel and uses samples or prototypes to settle disagreements. It tells you whether separate agents worked independently or one model considered multiple perspectives. |
| **Prove** | Tries to disprove the claim. It separates facts, inferences, and untested assumptions. For code, it checks behavior and regressions. For performance, it compares measurements under matching conditions. For research, it checks primary sources and whether the results can be recalculated. It shows key evidence, how to reproduce it, and what remains unverified and why. Inference, simulation, and a successful build alone don't establish that a real-world test passed. |
| **Correct** | Looks for a common cause behind recurring mistakes. It first considers design changes or type constraints that remove the cause, then static checks and regression tests. It writes brief rules for decisions that still need human judgment. It checks that the safeguard catches a past failure and allows correct behavior. |
| **Automate** | Maps the current steps, sources, and decision rules to the outcome you want. It considers what to remove, combine, run in parallel, or automate. It walks through a routine case and an exception, then explains how to give feedback and when a person should take over. A design-only request leaves scheduled tasks, global settings, and external systems untouched. |

By default, Codex replies in your language and leads with the answer, rewrite, or completed work. When relevant, it includes key evidence, unresolved questions, and assumptions that could affect the result. It skips methods it didn't use.

## Ten prompts to copy

Replace bracketed text with your own details. If you've already shared the material, you can just type `$poteto` and say what you want done. When tailoring a prompt for you, Codex fills in details you've already provided.

### Get your idea across

#### 1. Restate the goal

```text
$poteto Restate my request in your own words and wait for my confirmation.
What problem am I trying to solve, and what do I want to end up with?
Separate the constraints I stated from the assumptions you're making.
Hold off on doing the work.
```

#### 2. Interview me

```text
$poteto Interview me about this rough idea [paste your thoughts].
Ask one question at a time. Start with the one that would most affect the
outcome, then follow up based on my answer. Help me explain how I usually
make decisions, which information I trust, how I check results, and when
I need to step in. Once you have enough detail, write a task brief.
```

#### 3. Find the right terms with Reframe

```text
$poteto Reframe my request. I want [describe the effect or share a sample],
but I don't know the technical term. Give me the terms in English and Chinese
and explain them in plain language. If several concepts fit, tell me what
to look for to tell them apart. Then rewrite my request using the best fit.
```

#### 4. Refine a prompt with Sharpen

```text
$poteto Sharpen this prompt only [paste the original]. Keep the same scope.
Identify any steps an expert would add, which primary sources or raw inputs
they'd examine, what methods they'd use, and how someone else could check
the result independently. Give me a revised prompt I can copy. Don't carry
out the task in the prompt yet.
```

### Explore, learn, and verify

#### 5. Set a stretch goal

```text
$poteto Can we improve [metric] by a factor of 100 while preserving
[essential functionality or quality]? Measure the baseline first. Find the
actual bottleneck and look for whole steps we could eliminate. Compare
before and after using the same inputs, environment, and evaluation criteria.
Report the measured improvement and what it cost.
```

#### 6. Check a claim with Prove

```text
$poteto Check this claim [claim]. Trace it to the original evidence.
Design the test most likely to disprove it and run it if feasible. Show
data or sources I can check, explain how to reproduce the result, and say
where the conclusion applies. Flag any gaps in the evidence.
```

#### 7. Teach me a concept

```text
$poteto Teach me [topic]. I already understand [background]. Start with
the example in front of us. Give me the intuition, then walk me through
how it works, why it was designed this way, and what would happen if one
condition changed. End with an exercise that asks me to apply the idea to
a new situation. Don't reveal the answer yet.
```

#### 8. Compare approaches with Arena

```text
$poteto Compare ways to solve [problem]. Set common evaluation criteria
first, then develop each option independently. Where technical judgments
differ, use a small experiment or sample to compare them if possible.
Which option do you recommend, what evidence supports it, and when would
you switch to another?
```

### Put experience to work

#### 9. Prevent a recurring mistake with Correct

```text
$poteto Help me prevent this recurring error [description or log].
Find the common root cause. Within the scope of this task, prioritize
design changes or automated checks that prevent a repeat. Test the fix
against one real past failure and one valid case. List any decisions
that still need human judgment.
```

#### 10. Improve a routine with Automate

```text
$poteto Help me improve my workflow [goal and current steps]. Identify
what we can remove, combine, run in parallel, or automate. Explain which
source takes precedence when information conflicts, how to recover from
failure, and when to bring me in. Walk through one routine case and one
exception. For now, give me a plan only. Don't connect to external systems.
```

## Three ways to combine methods

### Research · Reframe and Sharpen

```text
$poteto Use Reframe, then Sharpen. Turn this research idea into a testable
question. Specify the variables, controls, raw data, and potential
counterexamples. Keep the same sampling boundaries and don't invent results.
```

### Debugging · Reproduce, fix, and verify

```text
$poteto Diagnose and fix UART packet loss under heavy load. Keep the protocol
and baud rate unchanged. Find the conditions that reproduce the issue,
then fix it and run regression tests. Report host tests, simulations, and
tests on the target board separately. If you can't test on the board, give
me the shortest set of steps to verify the fix there.
```

### Learning · Interview and Teach

```text
$poteto Interview me first to find out what I already know. Then use a
practical example to teach me how to tell a mutex from a semaphore. End
with one true-or-false question to check my understanding.
```

## Sources

These examples draw on Lauren Tan's [article on automation](https://www.linkedin.com/pulse/automate-anything-grok-bot-lauren-tan-ypvrc), the [pstack prompt guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/02-poteto-mode.md), [examples of verification and error correction](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md), and her [post on stretch goals](https://x.com/poteto/status/2126754224843473374). This page translates the local Chinese adaptation. You don't need to open these links to use the skill.
