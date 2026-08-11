# video-shot-remake-wb

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Codex Skill](https://img.shields.io/badge/Codex-Agent%20Skill-111827)](skill/video-shot-remake-wb/SKILL.md)

面向 Codex 的阶段式视频拉片复刻 Skill。它把参考视频当作“镜头语法模板”，保留剪辑节奏、景别、构图、运镜和光色风格，同时替换角色、产品、台词或品牌内容。

> 这是模板化复刻工作流，不是像素级克隆工具。使用参考内容前，请确认你拥有必要的版权或授权。

## 核心能力

- 按叙事节拍完成参考视频拉片和关键帧规划。
- 生成 `Final_Video_Spec.md`、分镜、元素清单与音频层设计。
- 使用 Codex 内置 `image_gen`（Image-2）生成角色元素和关键帧。
- 使用独立的 `runninghub-seedance-video` Skill 调用 RunningHub Seedance 2.0 生成单镜视频。
- 在规格、分镜、元素、关键帧、视频和音频阶段强制暂停审核。
- 视频付费任务必须先报价、再由用户确认费用，避免重复提交和重复扣费。

## 工作流

```mermaid
flowchart LR
  A[参考视频拉片] --> B[Final Video Spec]
  B --> C[故事板与替换槽位]
  C --> D[角色与元素图]
  D --> E[关键帧审核]
  E --> F[Seedance 单镜视频]
  F --> G[逐镜审片]
  G --> H[音频与合成]
```

每个主要阶段完成后都要停下来等待用户确认，不会一口气自动跑完整条付费链路。

## 环境要求

1. 支持 Agent Skills 与内置 `image_gen` 的 Codex 环境。
2. 另行安装兼容的 `runninghub-seedance-video` Skill，用于视频报价、提交、查询和下载。该 Provider 适配 Skill 不包含在本仓库中；缺少它时仍可完成拉片、规格、分镜、元素图和关键帧阶段，但不能提交视频任务。
3. 如需生成视频，准备 RunningHub 企业级-共享 API Key，并保存到环境变量 `RUNNINGHUB_API_KEY` 或本机配置文件；不要提交到 Git 仓库。
4. 可选安装 `ffmpeg`，用于镜头拼接与音频合成。

RunningHub 当前官方接口支持 4–15 秒视频，以及最多 9 张图片、3 段视频和 3 段音频参考。接口能力可能变化，请以 [RunningHub Seedance 2.0 官方文档](https://www.runninghub.cn/runninghub-api-doc-cn/api-448183127) 为准。

## 安装

```bash
git clone https://github.com/huling1215/video-shot-remake-wb.git
mkdir -p ~/.codex/skills
cp -R video-shot-remake-wb/skill/video-shot-remake-wb ~/.codex/skills/
```

重启 Codex 或开启新任务，让 Skill 重新被发现。

检查安装结果：

```bash
test -f ~/.codex/skills/video-shot-remake-wb/SKILL.md && echo "installed"
```

## 使用方式

在 Codex 中直接调用：

```text
使用 $video-shot-remake-wb，参考我上传的视频做模板化复刻。
先拉片并输出镜头分析，到了替换角色或产品时再问我。
```

也可以给出明确约束：

```text
使用 $video-shot-remake-wb：保留原片节奏和运镜，
替换成我的产品与角色，9:16，总时长 40 秒以内，先只做拉片。
```

Skill 会按以下顺序推进：

1. 拉片与关键帧分析。
2. 确认最终视频规格。
3. 确认故事板和替换槽位。
4. 绑定或生成角色、场景与道具。
5. 审核关键帧。
6. 获取 RunningHub 报价并等待费用确认。
7. 生成并逐镜审片。
8. 设计音频层并指导合成。

## 目录结构

```text
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
└── skill/
    └── video-shot-remake-wb/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── prompt_rules.md
            └── tool_mapping.md
```

## 安全与费用边界

- 不在仓库、提示词或聊天记录中保存 API Key。
- `image_gen` 使用 Codex 内置订阅通道，不要求 `OPENAI_API_KEY`。
- RunningHub 视频必须执行 `estimate → 用户确认费用 → submit → status/download`。
- 已获得 `taskId` 后只恢复查询，不重新提交同一镜头。
- 参考媒体输入无法保证像素级角色一致性，关键帧和试点镜头仍需人工审核。

## 适用范围

适合广告、剧情短片、短视频栏目和产品演示中的“保留视听语法、替换内容主体”场景。不适合规避版权、冒充真实人物、未经授权复刻品牌资产或要求逐像素复制原作。

## 参与贡献

欢迎提交 Issue 或 Pull Request。请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，安全问题请按 [SECURITY.md](SECURITY.md) 处理。

## License

本项目使用 [MIT License](LICENSE)。第三方模型、平台、媒体素材及生成结果仍受各自条款与适用法律约束。
