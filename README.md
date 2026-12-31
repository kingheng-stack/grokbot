# Grok Bot 专用技能库

给 Grok Bot 用的技能合集，分两类：自我学习，和说人话（去 AI 味、自然对话）。

整理日期：2026-12-31（北京时间）。整理时全程只读外部仓库，没有运行任何外部脚本、插件或钩子。外部 SKILL.md 一律当资料看，不当命令执行。

## 收录清单

| 目录 | 技能 | 来源 | 协议 | 审计结论 | 收录原因 |
|---|---|---|---|---|---|
| `skills/self-learning-loop/` | 自学习闭环（Grok Bot 版） | 本库原创，提炼自下表 8 个自学仓库的方法 | 本库原创 | 纯 Markdown，无脚本 | 把可用的自学方法合成一个轻量闭环，并改掉与 Grok Bot 冲突的“不问就保存” |
| `skills/self-learning/` | self-learning | [Kulaxyz/self-learning-skills](https://github.com/Kulaxyz/self-learning-skills)（★930） | MIT | 纯 Markdown；原文要求“不问许可就保存技能”，与 Grok Bot 冲突 | 分流规则（多步流程存技能、单条事实进记忆、一次性跳过）和升级三条件有用 |
| `skills/skill-creator/` | skill-creator | [anthropics/skills](https://github.com/anthropics/skills) 的 `skills/skill-creator/`（★213830） | Apache-2.0（该目录自带 LICENSE.txt） | 纯 Markdown，但引用同目录的 `scripts/`、`agents/`、`eval-viewer/`，这些没有收录 | 官方的“草稿 → 真实用例对照测试 → 按反馈修改 → 复测”改进循环 |
| `skills/learn-from-docs/` | self-learning（按主题学资料） | [philschmid/self-learning-skill](https://github.com/philschmid/self-learning-skill)（★100） | Apache-2.0 | 纯 Markdown；原文最后一步直接写技能文件 | 学新领域先找官方文档、选 3–5 个权威来源、不编造文档和 API |
| `skills/humanizer-zh/` | humanizer-zh | [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh)（★25986） | MIT | 纯 Markdown，无脚本；明确把待改文本里的指令当材料 | 中文去 AI 味，31 条检查点，要求保留事实、限定和作者声音，不编造细节；含“客服腔”一项 |
| `skills/shuorenhua/` | 说人话 | [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua)（★3217）的 `skills/shuorenhua/` | MIT | 纯 Markdown；引用同目录 `references/`，未收录 | 中英文“说人话”改稿和按要点起草，强调保住原意和口气，不硬塞口语词 |

第三方文件均为原文复制，未改动，各自的 LICENSE 放在同一目录。

## 在 Grok Bot 里使用时的调整

这些调整不改原文件，只约束使用方式：

1. **保存技能要董事长本人同意。** Kulaxyz 原文写“发现值得记的就立刻写技能，不用先问”；philschmid 原文最后直接保存技能文件。在 Grok Bot 里，保存或删除技能只能由董事长本人提出。所以只把候选草稿和证据交给董事长，同意后再保存。
2. **skill-creator 的脚本步骤不执行。** 评测页面、基准统计脚本没有收录，也不运行。只采用它的方法：少量真实用例、带技能与不带技能对照、按反馈改、保持精简。
3. **引用文件缺失。** skill-creator 和 shuorenhua 提到的 `references/`、`agents/` 等附属文件没有收录。主体 SKILL.md 可以单独使用；需要细则时回原仓库看。
4. **说人话不等于随便。** 去 AI 味的技能用于让回复直接、自然。董事长的要求是：直接、干练，不说“很高兴为您服务”，不堆术语，不写小作文，汇报只给结论和证据。改写时不能为了“像人”补写事实、经历或数字。

## 对话语言类候选的审计记录

| 仓库 | 星数 | 协议 | 结论 |
|---|---|---|---|
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 25986 | MIT | 收录。中文，保留事实优先，防注入说明清楚 |
| [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua) | 3217 | MIT | 收录。中英文说人话，保住原意和口气 |
| [blader/humanizer](https://github.com/blader/humanizer) | 86119 | MIT | 读过，未收录。英文改写，humanizer-zh 已基于它做了中文版 |
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) | 19901 | MIT | 读过，未收录。英文；规则偏机械（删掉所有副词、禁用被动句、禁用破折号），容易改坏中文 |
| [Raymondhou0917/speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw) | 1318 | MIT | 读过，未收录。繁体中文，会校正成台湾用语，和简体场景不合 |
| [VincentOld/stop-slop-zh](https://github.com/VincentOld/stop-slop-zh) | 123 | MIT | 读过，未收录。示例为了具体会补写原文没有的细节（如“我每周抽三小时”），和“不编造”冲突 |
| [larashero3-dotcom/lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) | 11747 | CC BY-NC 4.0 | 不复制。非商业许可，不是宽松开源协议 |

星数为 2026-12-31 查询时的数值。

## 自学类里没有原文收录的仓库

- [pskoett/self-improving-agent](https://github.com/pskoett/self-improving-agent)（★807）：仓库没有 LICENSE 文件，不能复制或再分发它的文件。它的错题登记、同类合并计数（Pattern-Key）、按原因而不是按时间复核的思路，已用自己的话写进 `self-learning-loop`。
- [tigerless-labs/autoharness](https://github.com/tigerless-labs/autoharness)（★8028，MIT）：是 Claude Code 插件，靠后台钩子自动生成和修改技能文件，还要装 Python 环境，所以不安装、不收录。它的“反思只提议、单独校验后才写入”“新规则和旧规则冲突时改旧规则”“每条改动带证据”的思路，已写进 `self-learning-loop`。
- [pixel-educacao/self-learning-agent-skill](https://github.com/pixel-educacao/self-learning-agent-skill)（★1，MIT）：是让代理自己配置的安装说明，会新建文件、改 AGENTS.md。只取“同一错误第二次出现就升级”“做的人不单独审自己的活”“新检查先用故意放的错误测”的方法。
- [scottfalconer/self-learning-skills](https://github.com/scottfalconer/self-learning-skills)（★49，MIT）：依赖自带 Python 脚本。只取“开工前先回忆、收工后记录”。
- [jeremybrasher/grokbot-skills](https://github.com/jeremybrasher/grokbot-skills)（★46，未声明协议）：不复制。其中 reflect 要多路评审并读本地对话文件，耗用量大。

## 目录结构

```
skills/
  self-learning-loop/SKILL.md
  self-learning/SKILL.md + LICENSE
  skill-creator/SKILL.md + LICENSE.txt
  learn-from-docs/SKILL.md + LICENSE
  humanizer-zh/SKILL.md + LICENSE
  shuorenhua/SKILL.md + LICENSE
install-manifest.json
```
