# PQ Reading Skills

两个 Claude 技能（Skills），用于生成中文学术阅读报告：

- **paper-reading-report** — 论文阅读报告：从学术论文生成结构化的文献导读报告
- **project-deepreading** — 开源项目深度调研：从开源项目仓库生成技术解析报告

## 使用方法

### 安装技能

将 `paper-reading-report/` 和 `project-deepreading/` 目录复制到你的 Claude 技能目录中。

技能会通过 `save_skill` 或直接放入技能文件夹来加载。

### 配置敏感信息

两个技能在第四步"输出报告"中使用了占位符 `<OUTPUT_DIR>`，你需要在使用前将其替换为你本地的输出目录路径。

**需要修改的文件：**

| 文件 | 行位置 | 需要替换的内容 |
|------|--------|---------------|
| `paper-reading-report/SKILL.md` | 第四步"输出报告" | `<OUTPUT_DIR>` → 你的输出目录路径 |
| `project-deepreading/SKILL.md` | 第四步"输出报告" | `<OUTPUT_DIR>` → 你的输出目录路径 |

**替换方法：**

在上述两个 SKILL.md 文件中，搜索 `<OUTPUT_DIR>` 并替换为你希望保存报告的实际路径，例如：

```
/Users/yourname/Documents/reports
```

### 其他可能需要自定义的内容

- **输出目录路径**：两个技能中的 `<OUTPUT_DIR>` 占位符
- **写作风格偏好**：可根据需要调整"写作风格要求"部分

## 技能说明

### paper-reading-report（论文阅读报告）

根据学术论文生成结构完整的中文学术文献报告，兼容 Notion markdown 格式。报告包含七大章节：摘要、背景、文献综述、方法、实验和结果、讨论、结论。

**触发词**：阅读报告、文献报告、论文报告、paper reading report、读论文、写报告

### project-deepreading（开源项目深度调研）

对开源项目进行深度技术调研并生成报告，涵盖技术背景、竞品分析、架构解析、性能评估、社区演进等维度。

**触发词**：开源项目调研、项目深度分析、项目技术报告

## 许可

MIT
