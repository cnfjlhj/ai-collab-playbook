# AI Collab Playbook

[中文](README.md) · [Full essay in Chinese](docs/phd-ai-collab.md) · [Skill index](skills/full/README.en.md)

Two methods ran for 50 updates. The second got a higher score. An AI assistant sums up the table as “the second method did better at the same budget.”

I'd circle **same budget**. How many candidates did each update generate? Did either method ever sample an extra batch? The number of updates alone can't tell us. You can [switch budgets in one of our own experiments](https://cnfjlhj.github.io/PAST/#results) to see why I care about this distinction.

I'm a PhD student in AI. I've been using language models since GPT-3.5 to find papers, read code, and edit drafts. The tricky part for me is recognizing when a perfectly fluent summary has quietly made a stronger claim than the evidence allows.

## Try this on a paper you're reading

> Quote the sentence that carries the argument. Explain it in plain language, then point me to the row or footnote that supports it. Which qualification would change the claim if we dropped it? Tell me if the evidence is missing from the material I gave you.

For a slower read, try the [paragraph-by-paragraph prompt](prompts/论文精读.md). For unfamiliar terminology, see the [concept explainer](prompts/概念解释器.md). Most of the [essay](docs/phd-ai-collab.md) and [prompts](prompts/) are in Chinese.

[![How I split work with an agent](docs/figs/phd-ai-agent-framework.png)](docs/phd-ai-collab.md#code-agent-framework)

## Tools I use

| Task | Where to start |
| --- | --- |
| Decide what to read | [research-intel](https://github.com/cnfjlhj/research-intel) filters papers by research interests and links the reading notes back to the PDF. |
| Check a draft | [paper-review-pipeline](https://github.com/cnfjlhj/paper-review-pipeline) checks claims against evidence. [paperreview](https://github.com/cnfjlhj/paperreview) uploads a PDF to an external service, so check that you can share the manuscript first. |
| Turn a voice note into a brief or edit a paragraph | [prompt-polisher](https://github.com/cnfjlhj/prompt-polisher) keeps track of the constraints. [writing-anti-ai](https://github.com/cnfjlhj/writing-anti-ai) shows edits side by side in English and Chinese. |
| Resume or cross-check work | [session-recovery-codex](https://github.com/cnfjlhj/session-recovery-codex) reads local logs. [collaborating-with-codex](https://github.com/cnfjlhj/collaborating-with-codex) asks a second session for an independent check. |
| Look back on a day or a single decision | [agent-daily-review](https://github.com/cnfjlhj/agent-daily-review) collects the day's sessions. [completion-learn](https://github.com/cnfjlhj/completion-learn) helps decide what to change next time. |
| Organize notes and skills | [Mubu CLI](https://github.com/cnfjlhj/cli-anything-mubu) previews bulk moves. [skills-governance](https://github.com/cnfjlhj/skills-governance) finds duplicate skill names. |
| Prepare a Xiaohongshu post | [xhs-note-creator](https://github.com/cnfjlhj/xhs-note-creator) renders cards. [xhs-longform-private-publisher](https://github.com/cnfjlhj/xhs-longform-private-publisher) places images in a long post and defaults to private visibility. |

The [copies here](skills/full/README.en.md) and the standalone repositories can differ. Keep the instructions, scripts, and dependencies from the same version. You can also browse my [Codex rules](AGENTS.md), [Claude rules](CLAUDE.md), and [diagrams](docs/figs/). Adapt permissions and paths to your own setup.

## Feedback

When have you taken a decision back from an assistant? I'd love to hear the story in [Discussions](https://github.com/cnfjlhj/ai-collab-playbook/discussions/1). For corrections, [open an issue](https://github.com/cnfjlhj/ai-collab-playbook/issues/new/choose).

[Xiaohongshu post](https://www.xiaohongshu.com/discovery/item/69ab040f000000001a02d99e) · [Human Finds a Way](https://github.com/cnfjlhj/human-finds-a-way)

<details>
<summary>Star History</summary>

<a href="https://www.star-history.com/?repos=cnfjlhj%2Fai-collab-playbook&type=date&legend=top-left">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="https://api.star-history.com/image?repos=cnfjlhj%2Fai-collab-playbook&type=date&theme=dark&legend=top-left"
    />
    <source
      media="(prefers-color-scheme: light)"
      srcset="https://api.star-history.com/image?repos=cnfjlhj%2Fai-collab-playbook&type=date&legend=top-left"
    />
    <img
      alt="Star History Chart"
      src="https://api.star-history.com/image?repos=cnfjlhj%2Fai-collab-playbook&type=date&legend=top-left"
    />
  </picture>
</a>

</details>
