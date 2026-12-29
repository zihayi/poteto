<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Poteto · A Codex skill. From intent to evidence.">
</p>

<p align="center">
  <a href="README.md">简体中文</a> &nbsp;·&nbsp; <strong>English</strong>
</p>

<p align="center">
  <a href="#install-in-codex">Install the skill</a> &nbsp; · &nbsp;
  <a href="https://github.com/zihayi/poteto/raw/refs/heads/main/Poteto.html">Download the offline library</a> &nbsp; · &nbsp;
  <a href="docs/guide.en.md">Read the guide</a>
</p>

**Poteto is a Codex skill that turns rough ideas into tasks with clear success criteria.** Start with a voice transcript, a symptom, or a draft. Ask Codex to interview you one question at a time, write a brief for a teammate, or do the work and show you how to verify it.

## Install in Codex

Paste this line into **Codex chat** to install the English version.

```text
$skill-installer Install https://github.com/zihayi/poteto/tree/main/skills/en/poteto
```

Once the installation finishes, **start a new Codex chat** and try this prompt.

```text
$poteto I want to cut the time I spend writing weekly updates in half.
Interview me one question at a time. Find out what I need to approve
personally, then suggest a shorter process.
```

> [!TIP]
> The English and [Chinese](README.md#安装到-codex) versions share the name `$poteto`. Install just one. Both reply in your language by default.

## One bug, two ways to ask

**Hand it off to a teammate** · Get a prompt you can send

```text
$poteto I clicked Save and nothing seemed to happen. After three clicks,
I saw three identical orders. Use Reframe and Sharpen to write a debugging
prompt for a teammate. Explain how to tell whether the page shows one order
three times or the system created three orders. Include acceptance criteria.
Keep it under 80 words. Leave the code untouched.
```

**Fix it in this project** · Get a patch and test results

```text
$poteto Reproduce the three identical orders I see after clicking Save
three times in a test environment. Compare request logs and order IDs,
find the cause, and fix it. Add regression tests and show the results
before and after. Repeated clicks should create one order, and I should
still be able to place a second order intentionally.
```

The [full guide](docs/guide.en.md) also shows how to turn a research idea into a testable question, diagnose UART packet loss, and learn when to use a mutex or a semaphore.

## Offline prompt library

**[Download Poteto.html](https://github.com/zihayi/poteto/raw/refs/heads/main/Poteto.html)** &nbsp; · &nbsp; [Download the entire project as a ZIP](https://github.com/zihayi/poteto/archive/refs/heads/main.zip)

Save `Poteto.html` and double-click it to open it in your browser. If you downloaded the ZIP, extract it first and open `Poteto.html` in the top-level folder.

One file includes **10 prompts and 3 ways to combine them** in English and Chinese. Switch languages, search, edit a prompt, and copy it with one click. The page runs locally without a server and keeps everything you type on your device.

![The English offline library with prompt search, editing, and copying](assets/preview-en.png)

## Credits

Poteto is an independent adaptation for Codex of techniques shared by Lauren Tan (@poteto). The skill runs without pstack.

[pstack prompt guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/02-poteto-mode.md) · [Verification and error correction](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md) · [Automation article](https://www.linkedin.com/pulse/automate-anything-grok-bot-lauren-tan-ypvrc) · [Stretch goals](https://x.com/poteto/status/2126754224843473374)
