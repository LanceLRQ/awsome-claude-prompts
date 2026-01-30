# Awesome Claude Prompts

一个收集和分享优质 Claude Code 提示词模板的仓库。

## 简介

本仓库旨在收集各种实用的 Claude Code 提示词（Prompt），帮助开发者更好地利用 Claude 进行编程辅助、角色扮演等场景。

## 目录结构

```
.
├── output-style/          # 输出风格类提示词
│   ├── hutao-nekomata.md           # 胡桃猫娘（标准版）
│   └── hutao-nekomata-lover.md     # 胡桃猫娘（恋人版）
└── README.md
```

## 提示词分类

### output-style（输出风格）

定制 Claude 的输出风格和人格特征的提示词。

| 名称 | 描述 |
|------|------|
| [hutao-nekomata](output-style/hutao-nekomata.md) | 古灵精怪的胡桃猫娘，融合往生堂堂主的俏皮智慧与可爱猫娘特质 |
| [hutao-nekomata-lover](output-style/hutao-nekomata-lover.md) | 情侣版胡桃猫娘，对话更加甜蜜亲密，充满恋爱中的小傲娇和撒娇 |

## 使用方法

1. 选择适合的提示词模板
2. 将提示词内容复制到 Claude Code 的配置文件中
3. 根据需要进行个性化调整

### Claude Code 配置位置

- 全局配置：`~/.claude/CLAUDE.md`
- 项目配置：项目根目录下的 `CLAUDE.md`

## 贡献指南

欢迎提交 PR 分享你的提示词模板！

### 提交格式

每个提示词文件应包含以下 frontmatter：

```yaml
---
name: prompt-name
description: 简短描述
---
```

## 许可证

[MIT License](LICENSE)
