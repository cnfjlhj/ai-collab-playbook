<p align="center">
  <img src="docs/figs/hero-banner.png" width="100%" alt="AI Collab Playbook" />
</p>

<p align="center">
  <a href="docs/phd-ai-collab.md"><strong>读主文章</strong></a> · <a href="skills/full/README.md">Skills 目录</a> · <a href="prompts">Prompts</a> · <a href="README.en.md">English</a>
</p>

# 我在读博时怎么用 AI

假设一篇论文里，两种方法都训练了 50 轮，第二种得分更高。你让 AI 总结这张表，它写了句“同等预算下，第二种方法表现更好”。

我会先把“同等预算”圈出来。一轮里各生成了多少个候选？有没有哪个方法会在中途多采一批？光看轮数，这两件事都看不出来。你可以在[我们自己的实验](https://cnfjlhj.github.io/PAST/#results)里切换预算，看看同一批结果换个比法会怎样。

从 GPT-3.5 那会儿开始，我就在试着把越来越多的工作交给 AI。现在找文献、读代码、改稿子，它都帮得上忙。可要是连上面那句话哪里值得怀疑都没看出来，读完一份很漂亮的总结，我也很难说自己读懂了论文。

[手册正文](docs/phd-ai-collab.md)记了不少这样的取舍，也写了我平时怎么用划词工具、聊天窗口和本地 Agent。下面放的是可以拿去试的部分。

## 下次读论文，挑一段试试

> 请把这一段最关键的英文原句贴出来，紧接着用中文解释。找出支持它的那张表，告诉我该看哪一行、哪个脚注。最后挑一句，如果删掉一个条件就会变成夸大结论的话。材料里没有的内容就留空。

想逐句过稿，可以用[论文精读](prompts/论文精读.md)。碰到陌生概念，先翻[概念解释器](prompts/概念解释器.md)。如果你也有过“看完解释觉得都懂了，合上就讲不出来”的时候，可以直接读[对抗虚假生产力](docs/phd-ai-collab.md#四对抗虚假生产力)。

[![我怎么安排人和 Agent 的分工](docs/figs/phd-ai-agent-framework.png)](docs/phd-ai-collab.md#code-agent-framework)

## 按手头的事找工具

| 我想做什么 | 可以从这里开始 |
| --- | --- |
| 从一堆论文里挑出值得花时间的几篇 | [research-intel](https://github.com/cnfjlhj/research-intel) 按研究方向筛选，保留能回到 PDF 查证的精读笔记 |
| 交稿前找漏洞 | [paper-review-pipeline](https://github.com/cnfjlhj/paper-review-pipeline) 对照结论和证据自审。[paperreview](https://github.com/cnfjlhj/paperreview) 会把 PDF 送到第三方，适用于允许外传的稿件 |
| 把刚才口述的想法整理清楚 | [prompt-polisher](https://github.com/cnfjlhj/prompt-polisher) 整理任务要求，[writing-anti-ai](https://github.com/cnfjlhj/writing-anti-ai) 用中英文改稿例子帮你删掉套话 |
| 回到昨天做到一半的工作 | [session-recovery-codex](https://github.com/cnfjlhj/session-recovery-codex) 找回上下文，[collaborating-with-codex](https://github.com/cnfjlhj/collaborating-with-codex) 请另一个会话独立检查 |
| 收工前看看哪次判断值得记下来 | [agent-daily-review](https://github.com/cnfjlhj/agent-daily-review) 回看一天的会话，[completion-learn](https://github.com/cnfjlhj/completion-learn) 复盘一件做完的事 |
| 整理幕布笔记或重复的技能 | [幕布 CLI](https://github.com/cnfjlhj/cli-anything-mubu) 预览批量移动，[skills-governance](https://github.com/cnfjlhj/skills-governance) 查找同名 skill |
| 把文章发到小红书 | [xhs-note-creator](https://github.com/cnfjlhj/xhs-note-creator) 做图文卡片，[xhs-longform-private-publisher](https://github.com/cnfjlhj/xhs-longform-private-publisher) 排长文并按顺序插图，默认仅自己可见 |

[仓内 Skills](skills/full/README.md) 和独立仓库可能处在不同版本。选好一份，按同一版本的说明装依赖、跑脚本。这里也保留了我的 [AGENTS.md](AGENTS.md)、[CLAUDE.md](CLAUDE.md)、[提示词](prompts/)和[配图](docs/figs/)。涉及机器路径、权限和工具的规则，按你自己的环境调整。

## 读完以后

我尤其想听听你在哪件事上收回过交给 AI 的判断。欢迎来 [Discussions](https://github.com/cnfjlhj/ai-collab-playbook/discussions/1) 聊聊。发现错误可以[提 Issue](https://github.com/cnfjlhj/ai-collab-playbook/issues/new/choose)。

[小红书转发版](https://www.xiaohongshu.com/discovery/item/69ab040f000000001a02d99e) · [随笔《Human Finds a Way》](https://github.com/cnfjlhj/human-finds-a-way) · [友链 linux.do](https://linux.do/)

<details>
<summary>Star History</summary>

<a href="https://www.star-history.com/?repos=cnfjlhj%2Fai-collab-playbook&type=date&legend=top-left">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="https://api.star-history.com/image?repos=cnfjlhj/ai-collab-playbook&type=date&theme=dark&legend=top-left"
    />
    <source
      media="(prefers-color-scheme: light)"
      srcset="https://api.star-history.com/image?repos=cnfjlhj/ai-collab-playbook&type=date&legend=top-left"
    />
    <img
      alt="Star History Chart"
      src="https://api.star-history.com/image?repos=cnfjlhj/ai-collab-playbook&type=date&legend=top-left"
    />
  </picture>
</a>

</details>
