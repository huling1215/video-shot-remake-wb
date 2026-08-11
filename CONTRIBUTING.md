# 参与贡献

感谢你改进 `video-shot-remake-wb`。

## 提交前

1. 不要提交 API Key、访问令牌、Cookie、个人绝对路径或用户媒体。
2. 保持 `SKILL.md` 的核心流程简洁；详细规则放入 `references/`。
3. 不要绕过图片或视频任务的费用确认门禁。
4. 新增第三方模型或平台时，明确依赖、费用、隐私和失败恢复方式。
5. 尊重媒体版权、肖像权、商标和平台条款。

## 修改流程

1. Fork 仓库并创建分支。
2. 修改 `skill/video-shot-remake-wb/` 下的内容。
3. 运行 Agent Skill 校验器检查 frontmatter、目录名和 UI 元数据。
4. 搜索敏感信息和本机绝对路径。
5. 提交 Pull Request，说明修改动机、影响阶段和验证方式。

建议的敏感信息检查：

```bash
rg -n --hidden -i "api[_ -]?key|secret|token|password|bearer|/Users/|C:\\\\Users\\\\" .
```

Pull Request 应尽量保持单一目的，避免同时重写无关流程。

