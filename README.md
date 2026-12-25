# 张宇航 · Zhang Yuhang

生物医学硕士在读。我把科研和内容创作里的实际问题做成能用的产品：发现痛点、定义功能、指挥 AI 编码 Agent 实现，再用测试验收。

*Biomedical master's student building research tools, AI-analysis checks and interactive products with AI coding agents.*

## 可以直接试玩

| <a href="https://yuhangzhang068-afk.github.io/otherline/app/"><img src="https://raw.githubusercontent.com/yuhangzhang068-afk/otherline/main/docs/images/square.png" width="260" alt="戏中人"></a> | <a href="https://yuhangzhang068-afk.github.io/one-line-arcade/"><img src="https://raw.githubusercontent.com/yuhangzhang068-afk/one-line-arcade/main/docs/screenshots/release/card-game-mobile.png" width="200" alt="一句话游戏机"></a> | <a href="https://yuhangzhang068-afk.github.io/shiomi-street/"><img src="https://raw.githubusercontent.com/yuhangzhang068-afk/shiomi-street/main/docs/evidence/p6-shots/s02_street_mid.png" width="360" alt="汐见街"></a> |
| :---: | :---: | :---: |
| **[戏中人](https://yuhangzhang068-afk.github.io/otherline/app/)**<br>互动故事原型与[产品提案](https://github.com/yuhangzhang068-afk/otherline) | **[一句话游戏机](https://yuhangzhang068-afk.github.io/one-line-arcade/)**<br>写一句话，生成一局小游戏 · [代码](https://github.com/yuhangzhang068-afk/one-line-arcade) | **[汐见街](https://yuhangzhang068-afk.github.io/shiomi-street/)**<br>浏览器里的 3D 街道漫步 · [代码](https://github.com/yuhangzhang068-afk/shiomi-street) |

## 科研工具：从分析到可追溯

| 项目 | 解决什么问题 | 实现要点 |
| --- | --- | --- |
| [OmicsFlow](https://github.com/yuhangzhang068-afk/omicsflow) | 计数矩阵或 FASTQ 加样本表，一条命令生成交付包和报告；分析前检查实验设计，分析后回查数字 | 六条组学分析路径；公开数据验收 |
| [crosscheck](https://github.com/yuhangzhang068-afk/agent-crosscheck) | 核对 AI 写的分析报告，数字、方向、分组和引文能否对上原始结果表与原文 | 离线、确定性；库、命令行、HTTP、MCP 等六种接入 |
| [科研之家 Provenio](https://github.com/yuhangzhang068-afk/provenio) | 把课题文件夹拖进来，找得到文件，也说得清每个结果的来历 | SQLite + FastAPI + React，本地运行 |

## 一个案例：数字全对，方向反了

用 AI Agent 搭的 16S 差异丰度流程里，效应量、P 值、q 值都能复现，但其中一种方法（ALDEx2）的效应方向反了：R 函数按字母序排分组，和流程约定的参照组、目标组不一致。跨方法比对发现它与另外三种方法在 91% 的特征上方向相反，修复后一致率为 90.9%。我把这类错误做成 crosscheck 的一个检测维度，让它以后能被自动发现。[复盘与复现命令](https://github.com/yuhangzhang068-afk/agent-crosscheck/blob/main/docs/CASE_ALDEX2_SIGN.md)

## 更多

- [ET 教学工具箱](https://github.com/yuhangzhang068-afk/et-teaching-toolbox)：高校生物实验课的网页工具，[在线版](https://yuhangzhang068-afk.github.io/et-teaching-toolbox/)
- Agent 技能：[ppt-craft](https://github.com/yuhangzhang068-afk/ppt-craft)（可编辑 PPT 制作）、[lit-author-craft](https://github.com/yuhangzhang068-afk/lit-author-craft)（长篇小说改稿规则）
