<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Poteto · 中英双语 AI 提示词库">
</p>

<p align="center">
  <strong>简体中文</strong> &nbsp;·&nbsp; <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="#先试这一句">先试一句</a> &nbsp; · &nbsp;
  <a href="docs/guide.zh-CN.md">10 种方法与 3 组场景</a> &nbsp; · &nbsp;
  <a href="https://github.com/zihayi/poteto/raw/refs/heads/main/Poteto.html">下载离线提示词库</a>
</p>

**Poteto 是一套中英双语 AI 提示词和协作指南。** 想法还没成形时，让 AI 先采访你。拿到答案后，让它找出能推翻结论的证据。选一句复制到常用的 AI 对话框，就能开始，不用安装插件。

## 先试这一句

```text
我每周写周报要花两个小时，想缩短到一小时，同时保留同事做决定需要的信息。
先别给我周报模板。请像采访一样，每次只问一个会改变方案的问题，等我回答。
弄清哪些内容可以省、哪些必须由我确认后，用上周的一件事演示新流程。
```

AI 可能会先问你「上周同事看完周报后，具体做了哪个决定？」从这件事往回找，就容易看出哪些细节值得保留。

## 什么时候用哪一句

| 遇到的情况 | 可以直接接着说 |
| --- | --- |
| 对话太长，担心 AI 理解偏了 | 先用自己的话讲讲我想解决什么，把我说过的限制和你猜的前提分开。 |
| 知道想要的效果，叫不出名字 | 给我几个可能的中英文术语，用一个例子说明怎么区分，再帮我改写需求。 |
| 回答听上去很专业，却没法判断对错 | 哪条证据最可能推翻你的结论？能查证的请查证，缺什么材料请直接告诉我。 |
| 两个方案各有优点，难做决定 | 用同一个真实案例比较两种方案。哪个条件一变，你会改选另一个？ |

[打开完整指南](docs/guide.zh-CN.md)，看看怎样把生活观察变成研究问题、排查串口丢包，或算清大包装到底省不省钱。指南也补充了长期项目原则、可执行检查与属性测试。

## 离线提示词库

**[下载 Poteto.html](https://github.com/zihayi/poteto/raw/refs/heads/main/Poteto.html)** &nbsp; · &nbsp; [下载整个项目 ZIP](https://github.com/zihayi/poteto/archive/refs/heads/main.zip)

把 `Poteto.html` 保存到电脑，双击打开。可以切换中英文、搜索、编辑和复制全部 13 个模板。页面在本地运行，编辑内容只保留在当前窗口。准备好后，再把提示词粘贴到你选择的 AI 对话里。

![Poteto 中文离线提示词库](assets/preview-zh.png)

## 可选工具

<details>
<summary><strong>在 Codex 里用 <code>$poteto</code> 快速调用</strong></summary>

把下面这行发给 Codex 安装中文版。

```text
$skill-installer 请安装 https://github.com/zihayi/poteto/tree/main/skills/zh-CN/poteto
```

安装后，在新对话里试试 `$poteto 先采访我，帮我把每周写周报的时间减半。`

中文和[英文](README.en.md#optional-tools)版本共用一个名字，任选一版即可。它们默认沿用你提问的语言。

</details>

## 持续更新

[最新 AI 协作方法与来源](docs/updates.md)：追踪 Lauren Tan 的公开分享，整理独立改编的中英文实践建议。

## 方法出处

这些方法来自「土豆姐」Lauren Tan（[@poteto](https://x.com/poteto)）的公开分享。Poteto 独立整理并改写了中英文提示词和示例。

[自动化文章](https://www.linkedin.com/pulse/automate-anything-grok-bot-lauren-tan-ypvrc) · [pstack 提示词指南](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/02-poteto-mode.md) · [验证与纠错示例](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md) · [挑战目标帖](https://x.com/poteto/status/2126754224843473374)
