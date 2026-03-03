# Open3DFlow

**Open3DFlow** 是一个用于 3D 流程图和架构图交换的开放标准格式。

[English](./README.md)

## 概述

Open3DFlow 提供了一个基于 JSON 的格式规范，用于表示 3D 流程图、架构图和其他空间可视化内容。它实现了不同工具和平台之间的互操作性。

## 规范文档

- [英文规范](./spec/spec.md)
- [中文规范](./spec/spec.zh-CN.md)

## JSON Schema

- [Core Schema](./schemas/core.schema.json) - 核心文档结构
- [Package Schema](./schemas/package.schema.json) - 打包格式（用于捆绑文档）

## 示例

查看 [examples/](./examples/) 目录获取 Open3DFlow 文档示例。

## 实现

### 官方实现

- **Zedlo** - 完整支持 Open3DFlow 的 3D 流程图编辑器
  - 仓库：[Zedlo 项目](../zedlo)
  - TypeScript 实现包含在 Zedlo 源代码中（`zedlo/src/open3dflow/`）

### 社区实现

欢迎贡献！如果你在自己的工具中实现了 Open3DFlow 支持，请提交 PR 将其添加到这里。

## 设计原则

1. **语义优先** - 图的业务含义优先于具体渲染细节
2. **分层建模** - 逻辑结构、3D 场景、编辑器状态分离
3. **核心最小化** - 互操作格式尽量小，应用私有状态放入 Package
4. **可扩展** - 允许厂商扩展和自定义形状/类型
5. **可验证** - 核心结构可通过 JSON Schema 校验
6. **可降级** - 未知扩展不应导致整个文档不可用

## 为什么是开放标准？

Open3DFlow 是一个**规范文档项目**，而不是代码库：

- ✅ 定义格式的文档和 JSON Schema
- ✅ 示例文档
- ✅ 参考实现（在 Zedlo 中）
- ❌ 不作为 npm 包发布
- ❌ 不包含可安装的代码库

这种方式类似于 PDF、JSON、Markdown 等标准 - 规范与实现分离，任何人都可以基于规范创建自己的实现。

## 贡献

欢迎对规范的贡献！请：

1. 开启 issue 讨论提议的变更
2. 提交 PR 更新规范文档
3. 包含演示变更的示例

## 许可证

MIT License - 详见 [LICENSE](./LICENSE)

## 版本

当前版本：0.1.0
