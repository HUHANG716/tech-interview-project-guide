# 项目分析 Prompt 集合

一套专业的 AI Prompt 模板，用于从项目代码快速生成详细技术文档、架构图和简历版项目描述。

## 📖 简介

本仓库提供了一系列精心设计的 prompt 模板，帮助开发者通过 AI 工具（如 ChatGPT、Claude 等）快速分析项目，生成专业的技术文档。这些文档可用于：

- 📝 项目复盘和技术总结
- 🎯 面试准备和技术答辩
- 📄 简历项目经历撰写
- 🏗️ 架构图可视化
- 📊 技术方案汇报

## 🚀 快速开始

### 使用完整 Prompt

1. 查看 [完整 Prompt](./prompts/complete-prompt.md)
2. 将 prompt 内容复制到您的 AI 对话框中
3. 在 prompt 后附上项目相关信息（代码、文档、描述等）
4. AI 将自动生成两份文档：
   - **文档A**：详细的项目总结与技术说明（含架构图、Q&A 等）
   - **文档B**：精简的简历版描述（400字内）

### 模块化使用

根据需求选择特定模块：

- **[详细版文档模块](./prompts/modules/detailed-version.md)**：生成完整的技术文档
- **[简历版模块](./prompts/modules/resume-version.md)**：生成简历级别的项目描述
- **[架构图模块](./prompts/modules/architecture-diagram.md)**：专注于系统架构可视化

### 示例输出

查看 [示例输出](./prompts/examples/sample-output.md) 了解使用 prompt 后的预期效果。

## 📂 目录结构

```
project-analyzer-prompts/
├── README.md                           # 主说明文档
├── prompts/
│   ├── complete-prompt.md              # 完整的项目分析 prompt
│   ├── modules/                        # 模块化 prompt
│   │   ├── detailed-version.md         # 详细版文档模块
│   │   ├── resume-version.md           # 简历版文档模块
│   │   └── architecture-diagram.md     # 架构图生成模块
│   └── examples/                       # 示例输出
│       └── sample-output.md            # 示例输出文档
└── .gitignore
```

## 📋 输出文档结构

### 文档A：详细版

包含以下 8 个部分：

1. **项目背景**：核心痛点和目标
2. **主要职责**：关键角色和负责范围
3. **系统架构**：架构说明 + Mermaid 架构图
4. **核心实现**：关键技术实现和优化
5. **重点与难点**：3-6 个技术难点及解决方案
6. **技术栈**：前后端、数据库、中间件等
7. **问题与成效**：量化指标和改进效果
8. **项目 Q&A**：不少于 10 个高质量问答

### 文档B：简历版

精简至 400 字内，包含：

1. **项目背景**：一句话说明
2. **主要职责**：核心贡献
3. **核心实现**：关键技术
4. **技术栈**：技术列表
5. **问题与成效**：量化指标

## 🎯 使用场景

### 面试准备
- 使用详细版文档梳理项目技术细节
- 通过 Q&A 模块准备常见面试问题
- 用架构图清晰展示系统设计

### 简历撰写
- 使用简历版模块生成专业项目描述
- 突出技术亮点和量化成果
- 控制字数，提高可读性

### 技术汇报
- 生成完整的技术文档用于汇报
- 使用 Mermaid 架构图可视化系统
- 准备充分的技术问答

### 项目复盘
- 系统化总结项目经验
- 记录技术难点和解决方案
- 积累技术知识库

## 💡 使用技巧

1. **提供完整信息**：尽可能提供详细的项目信息（代码、文档、设计等）
2. **分模块使用**：对于大型项目，可以分模块分别生成文档
3. **多次迭代**：根据生成结果调整输入信息，优化输出质量
4. **人工润色**：AI 生成的内容建议人工审核和润色
5. **保存结果**：及时保存生成的文档，建立个人项目库

## 🛠️ 支持的 AI 工具

- ChatGPT (GPT-4 推荐)
- Claude (Claude 3 Opus/Sonnet 推荐)
- 其他支持长文本输入的 AI 助手

## 📝 贡献指南

欢迎提交 Issue 和 Pull Request 来改进这些 prompt 模板。

如果您有好的想法或改进建议，可以：
1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证。详见 [LICENSE](./LICENSE) 文件。

## 🤝 致谢

感谢所有使用和改进这些 prompt 的开发者们。

## 📮 联系方式

如有问题或建议，欢迎通过 GitHub Issues 联系我们。

---

⭐ 如果这个项目对您有帮助，欢迎 Star 支持！

