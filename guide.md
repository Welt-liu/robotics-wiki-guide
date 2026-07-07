# Robotics Wiki 文档维护指南

## 触发时机

当用户在 wiki-documents 仓库中完成一篇 Robotics 相关 md 文档的编写后触发。

## 核心原则

**不删减用户的文字。** 只做：风格维护 + 插入产品附加内容。

## 流程

按顺序执行以下步骤，每步详情见对应文件：

1. [确定产品](./steps/determine-product.md) — 通过 git 提交确定文档归属的产品
2. [插入安全警告](./steps/safety-alert.md) — 如有，插入到文档开头
3. [插入学习路径](./steps/learning-steps.md) — 如有，插入到文档末尾
4. [风格维护](./steps/style-rules.md) — 修正格式问题，不删改原文
