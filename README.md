# 七天深度阅读教练 · Deep Reading Coach

一个中文 Codex Skill。把你正在读的书、卡住的段落或刚写下的想法交给它，和它一起核对原文、追问理由，最后留下一份能接着读的笔记。

**可以只用五分钟试一段，也可以用一周读一本。** 七天代表阅读阶段，进度由你决定。

## 先试一次

安装后，把这段虚构的阅读练习发给 Codex，无需上传整本书。

~~~text
$deep-reading-coach 今天是第 3 天，帮我核对这段复述。

第 4 章原文：“新桥建成后，镇上的商船多了。同一年关税也降了。
缺少邻镇的货运记录，我们还不知道新桥贡献了多少。”

我的理解是修桥带动了贸易，所以邻镇也应该优先修桥。
请指出我漏掉了什么，留一个问题让我明天继续想。
~~~

教练会区分「先后发生」和「因果关系」，提醒你检查降税的影响。它可能接着问：

> 如果另一个镇同样降了税，却没修桥，你想比较两地的哪些数据？

## 安装

在装有 Git 的 macOS 或 Linux 上，将仓库克隆到 [Codex 的个人技能目录](https://developers.openai.com/codex/skills/)。

~~~sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/qinleilxl/deep-reading-coach.git "$HOME/.agents/skills/deep-reading-coach"
~~~

也可以[下载 ZIP](https://github.com/qinleilxl/deep-reading-coach/archive/refs/heads/main.zip)，解压并将目录改名为 `deep-reading-coach`，放入用户主目录下的 `.agents/skills/`。确认 `deep-reading-coach/SKILL.md` 与 `references/`、`agents/` 同级。已经安装过的用户只保留一份即可。

在 Codex 中输入 `$deep-reading-coach` 调用。如果没有出现，请重启 Codex 后重试。这个 Skill 只含指令和参考资料，无需额外脚本或单独配置 API 密钥。

## 选一种读法

| 你想读什么 | 重点练习 | 最后留下什么 |
| --- | --- | --- |
| [方法论、商业、工具书](references/practice.md) | 找到关键章节，用反例找出方法的适用条件 | 一页纸行动计划 |
| [社科、历史、哲学](references/inquiry.md) | 还原论证，比较两种对同一现象的解释 | 认知变化、证据和短评 |
| [文学、小说、传记](references/literature.md) | 按已读位置梳理人物，讨论意象和感受 | 私人阅读纪念卡 |

第 1 天先选重点。第 2～4 天读原文，用自己的话复述。第 5～6 天检验观点、联系实际。第 7 天通过逐题对话做复盘。小说可以一直读到第 5 天，读完再聊结局。

### 从目录开始

~~~text
$deep-reading-coach 这是一本管理书的目录和前言。我刚开始带团队，
想学会分配工作。每天有 30 分钟，请安排一周，今天先帮我选章节。
~~~

### 读到半章，想理清人物

~~~text
$deep-reading-coach 我只读到第三章“她把信收了起来”这一句。
请用我贴出的上文整理人物关系，身份未明的地方先留白。
~~~

### 合上书，接受一次面试

~~~text
$deep-reading-coach 用我这周的笔记做费曼测试。一次问一道情境题，
等我回答再点评。结束后把我的观点和你的建议分开整理。
~~~

## 保存和续读

默认在对话中输出 Markdown。想写入文件时，可以说「把今天的进度、我的原话和待答题追加到当前项目的 reading-notes.md」。新对话里带上这份笔记和相关原文，就能从上次的问题继续。

只提供目录时，教练只能预判结构。需要逐句校验时，请提供对应原文。防剧透最稳妥的方式是仅分享已读片段，并指出最后一句。阅读材料由你使用的 AI 环境处理，请只分享有权使用且适合提交的内容，私人笔记应保存在公开仓库之外。

本仓库采用 [MIT 许可](LICENSE)。
