<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Poteto · A bilingual AI prompt library">
</p>

<p align="center">
  <a href="README.md">简体中文</a> &nbsp;·&nbsp; <strong>English</strong>
</p>

<p align="center">
  <a href="#try-this-first">Try a prompt</a> &nbsp; · &nbsp;
  <a href="docs/guide.en.md">10 methods &amp; 3 examples</a> &nbsp; · &nbsp;
  <a href="https://github.com/zihayi/poteto/raw/refs/heads/main/Poteto.html">Download the offline library</a>
</p>

**Poteto is a collection of prompts and a practical guide to working with AI, in English and Chinese.** Ask AI to interview you when an idea is still taking shape. Once you have an answer, ask what evidence would change it. Paste a prompt into your preferred AI chat to get started. No installation required.

## Try this first

```text
My weekly update takes two hours to write. I want to cut that to one hour
while keeping the information my team needs to make decisions.
Hold off on suggesting a template. Interview me one question at a time.
Wait for each answer, then ask what would most affect the plan.
Once we know what I can skip and what needs my approval, walk me through
the new process using an example from last week.
```

A useful first question might be “What decision did someone make after reading last week's update?” Working back from that decision helps you choose which details to keep.

## What to ask next

| When you're stuck | Try asking |
| --- | --- |
| A long chat has drifted off track | Restate the problem in your own words. Separate the limits I gave you from the assumptions you made. |
| You can picture the effect but can't name it | Suggest a few terms in English and Chinese. Show how to tell them apart with an example, then rewrite my request. |
| An answer sounds convincing but is hard to check | What evidence would most likely disprove your conclusion? Check what you can and tell me what's missing. |
| Two options look equally good | Compare both options on the same real case. What change would make you switch your recommendation? |

[Read the full guide](docs/guide.en.md) to turn an observation into a research question, investigate dropped UART packets, or decide whether buying in bulk saves money. The guide also covers durable project principles, executable checks, and property testing.

## Offline prompt library

**[Download Poteto.html](https://github.com/zihayi/poteto/raw/refs/heads/main/Poteto.html)** &nbsp; · &nbsp; [Download the entire project as a ZIP](https://github.com/zihayi/poteto/archive/refs/heads/main.zip)

Save `Poteto.html` and double-click it to open it in your browser. Switch languages, search, edit, and copy all 13 templates. The page runs locally. Edits stay in the current tab until you close or reload it. When you're ready, paste the prompt into the AI chat of your choice.

![The Poteto offline prompt library in English](assets/preview-en.png)

## Optional tools

<details>
<summary><strong>Use the <code>$poteto</code> shortcut in Codex</strong></summary>

Paste this line into Codex to install the English version.

```text
$skill-installer Install https://github.com/zihayi/poteto/tree/main/skills/en/poteto
```

In a new chat, try `$poteto Interview me about cutting the time I spend on weekly updates in half.`

The English and [Chinese](README.md#可选工具) versions share a name. Install either one. Both reply in your language by default.

</details>

## Ongoing updates

[Latest AI collaboration methods and sources](docs/updates.md): public advice from Lauren Tan, independently adapted into practical examples in both languages.

## Credits

This independent project adapts approaches to working with AI shared by Lauren Tan ([@poteto](https://x.com/poteto)). The prompts and examples are adaptations in both languages.

[Automation article](https://www.linkedin.com/pulse/automate-anything-grok-bot-lauren-tan-ypvrc) · [pstack prompt guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/02-poteto-mode.md) · [Verification and error correction](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md) · [Stretch goals](https://x.com/poteto/status/2126754224843473374)
