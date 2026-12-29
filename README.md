<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Poteto · 让 Codex 从你的想法出发，用证据验证结果">
</p>

<p align="center">
  <strong>简体中文</strong> &nbsp;·&nbsp; <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="#安装到-codex">安装技能</a> &nbsp; · &nbsp;
  <a href="https://github.com/zihayi/poteto/raw/refs/heads/main/Poteto.html">下载离线提示词库</a> &nbsp; · &nbsp;
  <a href="docs/guide.zh-CN.md">完整指南</a>
</p>

**Poteto 是一个帮你理清需求、验证结果的 Codex 技能。** 一段口述、一个现象或一份草稿就能开始。你可以让它每次只问一个关键问题，写出能直接发给同事的任务说明，或动手解决问题并给出复现步骤。

## 安装到 Codex

把这一行复制到 **Codex 对话框**，发送即可安装中文版。

```text
$skill-installer 请安装 https://github.com/zihayi/poteto/tree/main/skills/zh-CN/poteto
```

安装完成后，**新开一个 Codex 对话**，试试这句话。

```text
$poteto 我想把每周写周报的时间减半。先采访我，每次只问一个问题。
弄清哪些内容必须由我确认后，给我一份精简流程。
```

> [!TIP]
> 中文版和[英文版](README.en.md#install-in-codex)都用 `$poteto` 调用，任选一个安装即可。两版默认都用你提问的语言回答。

## 同一个问题，两种用法

**交给同事排查** · 只要一条提示词

```text
$poteto 点「保存」没看到反馈，连点三次后页面出现了三张相同的订单。
用 Reframe 和 Sharpen 把这个现象写成一条发给同事的排障提示词。
写清怎么区分页面重复展示和实际重复下单，补上验收标准。限 180 字，先别改代码。
```

**在当前项目里修复** · 用测试验证结果

```text
$poteto 在测试环境复现连点三次「保存」后出现三张相同订单的问题。
对照请求记录和订单 ID，查明原因后修复。加回归测试并给出修复前后的结果。
同一次下单重复点击只生成一张订单，主动再下一单仍能成功。
```

更多组合见[使用指南](docs/guide.zh-CN.md)，包括把研究设想改成可检验的问题、排查串口丢包，以及从实际例子学懂互斥锁和信号量。

## 离线提示词库

**[下载 Poteto.html](https://github.com/zihayi/poteto/raw/refs/heads/main/Poteto.html)** &nbsp; · &nbsp; [下载整个项目 ZIP](https://github.com/zihayi/poteto/archive/refs/heads/main.zip)

保存 `Poteto.html` 后双击，用浏览器打开。如果下载的是 ZIP，先解压，再打开项目根目录里的同名文件。

一个文件收录 **10 条提示词和 3 组场景组合**，支持中英文切换、搜索、编辑和一键复制。页面在本地运行，无需服务器，也不会发送你输入的内容。

![Poteto 离线提示词库中文版，可搜索、编辑并复制提示词](assets/preview-zh.png)

## 方法出处

本项目根据 Lauren Tan（@poteto）公开分享的协作方法独立改编，面向 Codex 编写。使用时无需安装 pstack。

[pstack 提示词指南](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/02-poteto-mode.md) · [验证与纠错示例](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md) · [自动化文章](https://www.linkedin.com/pulse/automate-anything-grok-bot-lauren-tan-ypvrc) · [挑战目标帖](https://x.com/poteto/status/2126754224843473374)
