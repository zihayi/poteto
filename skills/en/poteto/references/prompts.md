# Poteto prompts and examples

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

## Long-running project examples

- **Project constraints and goals:** `$poteto Draft design principles, observable project/subsystem goals, and an empirical research process for [ongoing project]. Clarify trade-offs and exceptions requiring human judgment first. Draft only; do not modify project files.`
- **Executable checks:** `$poteto Correct this recurring [real failure]. Define and reproduce the invariant violation. Prefer structural prevention or a minimal automated check. On matching inputs, test a valid case, the historical failure, and a deliberately broken control. Execute only within the authorized scope.`
- **Property tests:** `$poteto Design property tests only for [interactive feature]. Define 3–5 observable invariants, retain fixed critical journeys, generate bounded action sequences, record seeds, traces and expected/actual results, and design a negative control that breaks an invariant. Do not claim to have run tests.`

## Sources

These examples draw on Lauren Tan's [article on automation](https://www.linkedin.com/pulse/automate-anything-grok-bot-lauren-tan-ypvrc), the [pstack prompt guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/02-poteto-mode.md), [examples of verification and error correction](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md), and her [post on stretch goals](https://x.com/poteto/status/2126754224843473374). This page translates the local Chinese adaptation. You don't need to open these links to use the skill.
