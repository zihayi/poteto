[简体中文](guide.zh-CN.md) · **English** · [Home](../README.en.md)

# Poteto guide

“I’d like to take my parents out this weekend” is enough to start a conversation. If your AI assistant fills two days with activities, ask it to pause and ask you one question. It might turn out that what matters most is finding a place to sit every ten minutes along the walk.

This guide adapts ideas shared by Lauren Tan (@poteto). **Pick a prompt, replace the text in brackets with your details, and paste it into your usual AI chat.** The three examples at the end are ready to try as written.

## Ten prompts to copy

### Get your idea across

#### 1. Restate the goal

After a long family group chat about a trip, it helps to see what everyone agreed on and which ideas are still up for discussion.

```text
Restate this request in your own words. Hold off on suggesting solutions.
[Paste your request or a conversation here.]
What problem am I trying to solve, and what outcome do I want?
List the constraints I stated separately from your assumptions. Wait for me to confirm.
```

#### 2. Ask the AI to interview you

Want easier weeknight dinners? Start by figuring out whether the hard part is shopping, cooking, or deciding what to eat.

```text
I have a rough idea. [Share your thoughts.]
Ask me the one question that would most affect the plan. Wait for my answer before asking the next one.
Help me explain how I make decisions, which information I trust, how I judge success, and which exceptions need my input.
Once you have enough detail, write a short brief covering the goal, constraints, and how to check the result.
```

#### 3. Find the right terms

Seeing rings around streetlights in night photos? Describe where the rings appear and when you see them. You can leave the cause open.

```text
I don't know what to call this. [Describe what you see or share a sample.]
Suggest terms in English and Chinese. Explain in plain language which details each term fits.
If several terms fit, tell me what to look for or what simple test could tell them apart.
Then rewrite my description, keeping any uncertainty clear.
```

#### 4. Refine a prompt

“Help me pick a bookcase” leaves room for questions. Where will it go? How much depth will the baseboard take up? Will the cabinet doors open all the way?

```text
Rewrite this prompt without carrying out the task inside it.
[Paste the original prompt.]
Keep the scope, constraints, and output format. Add any key steps an expert would take.
Specify the original materials needed, the method to use, and how I can check the result independently.
Mark missing inputs in brackets. Return only the revised prompt, ready to copy.
```

### Explore, learn, and verify

#### 5. Set a stretch goal

Sorting thousands of photos? Start by asking which ones you can skip processing altogether. Treat a hundredfold speedup as a target to explore and measure how far you get.

```text
Can we make [task] 100 times faster while preserving [essential features or quality]?
Measure the current speed, find the slowest part, and look for entire steps we could skip.
Compare before and after using the same inputs, environment, and quality standards.
Report the measured speedup, trade-offs, and remaining bottlenecks.
If you can't run the test, list the inputs and steps I'd need. Leave the results blank.
```

#### 6. Check a claim against evidence

“An annual pass will definitely save me money.” Try last year's actual visit count, then see if the claim holds with a few fewer visits.

```text
Help me check this claim. [State the claim and share any evidence you have.]
Find the case most likely to disprove it. Check original records or primary sources where possible.
Show the data, sources, or calculations I can review. Explain when the claim holds.
Separate verified facts from inferences. If you can't check something, tell me what's missing and how to check it.
```

#### 7. Learn a concept

To explore the difference between the mean and the median, start with the rents for five homes on one street. Then swap one home for a mansion.

```text
Teach me [concept]. I already understand [background].
Start with a familiar everyday example. Give me the intuition, then walk me through how it works and why.
Change one condition and show me how that affects the outcome.
Give me one exercise in a new setting. Wait for my response before explaining the answer.
```

#### 8. Compare options

Comparing a bike commute with a bus ride? Count the time spent finding a bike rack, waiting for the bus, and walking to the office.

```text
I want to solve [problem]. What matters most to me is [constraints or preferences].
Set common criteria first. Develop at least two distinct options independently, then compare results, costs, and risks.
If it's a close call, run a small test if possible. Otherwise, tell me how to try it. Label any estimates.
Recommend one option, explain why, and tell me what would make you switch.
```

### Make next time easier

#### 9. Prevent a recurring mistake

Still forgetting your charger even with a packing list? Think back to the last few times. Was it still plugged in beside the bed each time?

```text
This keeps happening to me. [Describe the problem and share past examples.]
Look for what the failures have in common. If the evidence is thin, ask for one key detail first.
Look for a change that removes the cause or a check that catches the mistake early.
Use one real past failure and one normal case to see whether the fix catches the error without raising a false alarm.
Label any hypothetical walkthroughs and flag decisions that still need my judgment.
```

#### 10. Simplify a routine

A shared grocery list could merge duplicate items automatically. If two people enter different quantities, should the list add them up or ask first?

```text
Help me simplify this routine. [Describe the goal and your current steps.]
Find steps we could remove, combine, do in parallel, or automate.
Explain which source to trust when information conflicts, how to recover from mistakes, and when to involve me.
Walk through one typical case and one exception. Label any examples you make up.
Give me a plan only. Don't connect to external systems or carry out the plan.
```

## Three ways to combine methods

### Research · Turn an idea into a testable question

```text
I want to study whether students in my class focus better when they turn off phone notifications during evening study sessions.
Define “focus better” in terms of something I can observe and record. Then write a testable research question.
Limit the study to my class. Design a controlled experiment and list the factors to control, the raw data to collect, and results that could disprove the idea.
Flag any missing details. Give me a study plan only. Don't invent data or conclusions.
```

### Debugging · Reproduce, fix, and verify

```text
My device drops packets over its serial port (UART) under heavy load. Help me diagnose and fix it without changing the protocol or baud rate.
If you don't have the code or logs yet, tell me which snippets and records you need most.
Once you have them, find the conditions that reproduce the problem, propose a fix, and run regression tests before and after if possible.
Report host tests, simulations, and tests on the actual board separately. Mark anything you couldn't test as unverified and give me the shortest steps to check it.
```

### Learning · Start with what you know and work through an example

```text
I want to learn how to tell whether buying a larger pack saves money. Ask me one question to check whether I know how to calculate a unit price. Wait for my answer.
Use two tubs of yogurt as an example. The small tub costs 8 yuan for 400 grams. The large one costs 16 yuan for 1 kilogram.
Show me how to compare prices per 100 grams. Suppose I finish the small tub but only eat 600 grams of the large one and throw the rest away. Which costs less per 100 grams I actually eat?
End with one true-or-false question about a different product. Wait for my answer before explaining.
```

## Long-running projects: from prompts to verifiable work

These practices supplement the ten methods above. They are not steps to apply to every conversation. Identify the deliverable first; when the user asks only for a plan, do not execute it or alter the project.

### Three durable project documents (Interview + Sharpen)

For an ongoing project rather than a one-off question, separate design principles, project goals, and empirical research: principles govern trade-offs, goals define observable success, and empirical research tests the next decision against evidence. Do not assume permission to make exceptions or expand scope.

```text
I'm working on [project]. Help me draft three short project documents:
Design principles: What must remain true? How should conflicts be resolved? Which exceptions need my judgment?
Project goals: What counts as success for the project and key subsystems? Record baselines, targets, acceptance checks, and measured results separately.
Empirical research: How will new proposals be checked against principles, goals and original evidence? Find a counterexample or design a minimal experiment.
Ask one question that would change a decision. When you have enough information, deliver drafts only; don't execute the project.
Separate automatically checkable constraints from human trade-offs. Give a normal case and a counterexample.
```

### Turn repeated corrections into executable checks (Correct)

Turn a real past failure into a regression example. Prefer eliminating errors through design; otherwise add a small automatic check. New rules alone do not prove a problem is fixed, and safeguards do not authorize broader work.

```text
This failure keeps recurring: [real failure case].
Define the invariant and reproduce the failure in the current version.
Compare prevention by design with an automated check; choose the smallest viable change.
Using the same input, verify that valid behavior passes and that the historical failure and a deliberately broken variant are detected.
For an interactive feature, run it and check user actions. Separate completed tests, untested behavior, and remaining human judgment.
```

### Verify action sequences with invariants (Prove + Correct)

Random exploration supplements, rather than replaces, fixed regressions. In the offline prompt library, bilingual search and both menus should show the same template IDs; editing or resetting one draft must not change another. Check observable state, not just the absence of crashes.

```text
Design property tests for [program or interactive feature].
Define 3–5 observable business invariants and retain fixed tests for critical journeys.
In an isolated test environment, generate bounded inputs and action sequences, including empty values, repetition, switching and recovery.
Record seeds, actions, expected and actual outcomes; minimize and replay failures, and deliberately violate one invariant to check that the test catches it.
Report the scope actually tested and untested behavior. If execution is not authorized, return the plan only; do not invent results.
```

**Sources:** [December 29–31 method updates](updates.md) contain original links and access limitations. These are independent Poteto adaptations; their benefits depend on the project and measured evidence.

## Sources

This guide independently adapts Lauren Tan's [article on automation](https://www.linkedin.com/pulse/automate-anything-grok-bot-lauren-tan-ypvrc), the [pstack prompt guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/02-poteto-mode.md), [examples of verification and error correction](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md), and her [post on stretch goals](https://x.com/poteto/status/2126754224843473374).
