---
name: internal-comms
description: 一套帮助我编写各种内部沟通的资源，使用我公司喜欢使用的格式。当 Claude 被要求编写某种内部沟通（状态报告、领导层更新、3P 更新、公司通讯、FAQ、事故报告、项目更新等）时，应使用此技能。
license: 完整条款见 LICENSE.txt
---

## 何时使用此技能

编写内部沟通时，使用此技能用于：
- 3P 更新（进展 Progress、计划 Plans、问题 Problems）
- 公司通讯
- FAQ 回答
- 状态报告
- 领导层更新
- 项目更新
- 事故报告

## 如何使用此技能

要编写任何内部沟通：

1. 从请求中**识别沟通类型**
2. 从 `examples/` 目录**加载相应的指南文件**：
    - `examples/3p-updates.md` - 用于 进展/计划/问题 团队更新
    - `examples/company-newsletter.md` - 用于全公司通讯
    - `examples/faq-answers.md` - 用于回答常见问题
    - `examples/general-comms.md` - 用于任何其他不明确匹配上述内容的情况
3. **遵循该文件中的具体说明**进行格式化、语气设定和内容收集

如果沟通类型不匹配任何现有的指南，请要求澄清或提供更多关于所需格式的背景信息。

## 关键词
3P 更新, 公司通讯, 公司通告, 每周更新, faqs, 常见问题, 更新, 内部沟通
