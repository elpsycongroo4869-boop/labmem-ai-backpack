# 第三方许可与修改说明

AI Backpack · L12-G3 · Public Alpha

LabMem 对其有权授权的中文文档、编排和改编贡献采用 [CC BY-SA 4.0](LICENSE)。第三方作品分别适用原许可。下方编号同时涵盖入口、专项和急救箱中出现的同一条目。[来源索引](SOURCES.md)逐项列出相关作者、作品和链接，[致谢](CREDITS.md)补充作者信息。

## 同许可共享的内容

以下部分按改编处理。LabMem 在本版中以中文重述、合并步骤并加入适用条件和验收边界。改编内容采用 [Creative Commons 署名－相同方式共享 4.0 国际许可](https://creativecommons.org/licenses/by-sa/4.0/)，保留原作者署名、来源和许可中的免责条款。

| 上游作品 | 涉及条目 | 本版处理 |
| --- | --- | --- |
| Trail of Bits · Variant Analysis | TC16 | 将根因识别、原例校准、逐项放宽与结果核实整理为中文行动卡，增加授权和回归边界。 |
| Trail of Bits · Differential Review 及 Methodology | TC17 | 提炼变更前后对照、历史用途和影响范围，加入未改路径回归。 |
| Trail of Bits · Sharp Edges | TC18 | 整理易误用接口、默认值和危险配置，结合状态约束与反例验收。 |
| OWASP Cheat Sheet Series contributors · Authorization、Input Validation、LLM Prompt Injection Prevention | K090–K095 | 按资源授权、输入校验、非可信内容和工具副作用组织，补充用户授权边界。 |
| Sentry · Security Review 引用的 OWASP 资料 | K034 | 保留来源链，整理为防御审查与证据要求。Sentry 自身的许可另见下表。 |

上游条款见 [Trail of Bits 许可](https://github.com/trailofbits/skills/blob/c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5/LICENSE) 和 [OWASP 许可](https://github.com/OWASP/CheatSheetSeries/blob/f87fb263e010418a6e5b01a83aa3ab62ffb8c38f/LICENSE.md)。逐份原文链接见[编号索引](SOURCES.md)。

## 署名许可与软件许可

| 作品 | 对应范围与处理 | 许可 |
| --- | --- | --- |
| Google Engineering Practices · What to look for in a code review | K030、K031、K033。整理为拆分变更、核对测试有效性及同步文档的中文提示。 | [Google 许可](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/LICENSE) · [CC BY 3.0 全文](LICENSES/CC-BY-3.0.txt) |
| Microsoft · Azure Architecture Center | K050、K053–K056。参考短暂故障与云设计模式，结合操作安全、预算和回读条件。原仓库许可页本次无法访问，本版仅引用公开方法，沿用来源记录的署名与修改说明。 | [CC BY 4.0 条款备查](LICENSES/CC-BY-4.0.txt) |
| Anthropic · Agent Skills 规范、frontend-design、skill-creator、design-critique | K018、K021、K023、K024、K035、K037、K039、TC14。重组为按需阅读、界面检查与效果对照。 | [规范](https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/LICENSE) · [frontend-design](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design/LICENSE.txt) · [skill-creator](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/LICENSE.txt) · [design-critique 所在仓库](https://github.com/anthropics/knowledge-work-plugins/blob/ac1fedc80c3113d3e2dee55b7c5a17ff887d0c25/LICENSE) |
| Sentry · Security Review | K034。提炼输入、权限与防护的检查范围。 | [Apache-2.0](https://github.com/getsentry/skills/blob/04f1e8301747ec34d01858176237349cd34e2779/LICENSE) |
| Paul Bakaus · Impeccable | TC14。参考设计评议与界面核验的区分。 | [Apache-2.0](https://github.com/pbakaus/impeccable/blob/bc91dceb9443dfa14e8c2f4b1e50cfeb30a8d382/LICENSE) · [原 NOTICE](https://github.com/pbakaus/impeccable/blob/bc91dceb9443dfa14e8c2f4b1e50cfeb30a8d382/NOTICE.md) |
| Vercel · AI SDK ADR Skill | TC05。参考决策理由和复查条件。 | [Apache-2.0](https://github.com/vercel/ai/blob/79c87ff7263c3d067cadb7c569d3c21dd70bb15f/LICENSE) |

[Apache License 2.0 全文](LICENSES/Apache-2.0.txt)适用于上表相应上游作品。适用的上游版权行包括 Copyright 2025 Anthropic, PBC，Copyright 2026 Anthropic, PBC.，Copyright 2025 Functional Software, Inc. dba Sentry，Copyright 2025 Paul Bakaus，Copyright 2023 Vercel, Inc.。本包未引入 Impeccable 的平台参考文件、字体、扩展或 Anthropic 项目的依赖软件。

### MIT 来源

下列项目提供方法或相关实践。LabMem 将涉及的研发习惯转述、合并为中文条目，未捆绑上游可执行文件、脚本或完整 Skill。为保留各项目的许可信息，内容相同的授权及免责条款与各自的版权行合并收录于 [MIT.txt](LICENSES/MIT.txt)。

| 项目及上游许可 | 涉及条目 |
| --- | --- |
| [1jehuang/jcode](https://github.com/1jehuang/jcode/blob/f2c20441fd5e248b2cc7a1a2a69a8f7900534794/LICENSE) | TC02 |
| [ARA-Labs/Agent-Native-Research-Artifact](https://github.com/ARA-Labs/Agent-Native-Research-Artifact/blob/e52a925e9d03b4ada3008653e72f99b04116fca2/LICENSE) | TC12 |
| [Optim-Agent/optim-agent](https://github.com/Optim-Agent/optim-agent/blob/39e5f94b5e19d041a9175407ac0ea41c101d100e/LICENSE) | TC10 |
| [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/LICENSE) | TC14 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8b288b6d87787e6451f24af6e095ef4488/LICENSE) | K100、TC02 |
| [cursor/plugins](https://github.com/cursor/plugins/blob/8b41f6814e682e6c9614ab8537724a0dc72bdc3a/pstack/LICENSE) | pstack 相关实践见[致谢](CREDITS.md)及[编号索引](SOURCES.md) |
| [dotnet/skills](https://github.com/dotnet/skills/blob/24b8e91131ededed7b5aa23635624dd82743a4a2/LICENSE) | TC03、TC20 |
| [edhahn/agent-skills](https://github.com/edhahn/agent-skills/blob/ffc6fc4bf1408bc3cac522916bb58e603f39ab45/LICENSE) | TC18 |
| [heroku/12factor](https://github.com/heroku/12factor/blob/5d2c4da9b8886d5284000c273fac40cacc4f31a1/LICENSE) | K044–K048 的相关仓库，网页另计 |
| [mattpocock/skills](https://github.com/mattpocock/skills/blob/de544d8daf3a6da0c6e55fee8b0c136bef0b1b8e/LICENSE) | TC01、TC05 |
| [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/9f062cad10b9d2d46c0aa4206b025be6bb5a85b1/LICENSE) | TC08、TC09 |
| [nWave-ai/nWave](https://github.com/nWave-ai/nWave/blob/f878051ea2a218cb54125bfa9d617d0d9664b642/LICENSE) | TC19 |
| [obra/superpowers](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/LICENSE) | K003、K012、K013、K016、K099、K103 |
| [obra/superpowers-skills](https://github.com/obra/superpowers-skills/blob/cdcd624ad3fd8026deb692e565351854569798dd/LICENSE) | TC01、TC04、TC05、TC13、入口分诊 |
| [ooiyeefei/ccc](https://github.com/ooiyeefei/ccc/blob/ae02ad09dffb3f1f7596d95b6464fee5fa019d25/LICENSE) | TC07 |
| [openai/openai-agents-python](https://github.com/openai/openai-agents-python/blob/fde9e0b2adc6c6d16f7ddf458bd93da4c0a78f6b/LICENSE) | TC07 |
| [simota/agent-skills](https://github.com/simota/agent-skills/blob/80dade02b5dcdd3874cf45b5ae571a8d9b1a0730/LICENSE) | TC07 |
| [wondelai/skills](https://github.com/wondelai/skills/blob/436074a61568d7805e94607bdedec4a73784a6da/LICENSE) | TC15 |

jwynia 的 Brainstorming（TC13）与 Vercel Engineering 的 React Best Practices（M01 外部索引）在文件头标注 MIT。Andrej Karpathy 的 autoresearch（TC10）在 README 标注 MIT。三者仅作方法参考或外链，未补造版权行。

## 有限制或未见明确许可的材料

- **TC06 · Amin Borghei，Claude Skills Library。** 上游 Chaos Engineering 使用 [MIT 加 Commons Clause v1.0](https://github.com/borghei/Claude-Skills/blob/8af464db1719d78007b18bb60079f805ab857739/LICENSE)。本条关注副本中的故障注入、幂等、业务结果与恢复。未采用其脚本、成熟度分级、演练模板、示例或原文。上游对销售的限制仍适用于其软件。
- **K057–K059 · Google SRE。** 两章由 O’Reilly Media 出版，分别为 © 2017、2018 Google, Inc.，标注 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)。本版只讨论监控指标、业务结果与小范围验证方法，未收录原章节、图表或译文。
- **K080–K085、K087、K088 · Nielsen Norman Group。** 参考可用性原则与测试方法，按界面反馈、操作条件、风险及用户验证写成任务提示。文章、译文、海报和图例的使用请查阅[原站转载条款](https://www.nngroup.com/copyright-and-reprint-info/)。
- **TC02 · KirillKlem/codex-skills，TC11 · warpdotdev-demos/issue-triage-loop。** 在所查提交中未找到明确的再分发许可。这里只参考性能归因和反馈复核方法。未引入其操作手册、工单示例、分级表或自动化流程。
- Simon Willison、Addy Osmani 的文章，Martin Fowler 网站各作者的文章，Anthropic 工程博客、Abseil 性能文章、Twelve-Factor 网站等均作方法参考。仓库软件许可与作者另行发表的文章分开适用。

上述链接供查证。外部资料的权利由各自权利人保留，项目署名不表示上游作者认可或参与本次发行。
