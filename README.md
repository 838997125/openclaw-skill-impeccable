# OpenClaw Skill: Impeccable

[![OpenClaw](https://img.shields.io/badge/OpenClaw-Skill-blue)](https://openclaw.ai)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](LICENSE)
[![Origin](https://img.shields.io/badge/Origin-pbakaus/impeccable-orange)](https://github.com/pbakaus/impeccable)

> 🎨 A frontend design skill for OpenClaw that makes AI output distinctive, not generic.

中文 | [English](#english)

---

## 📖 项目简介

Impeccable 是一个前端设计技能包，帮助 AI 助手生成独特、高质量的前端界面，避免千篇一律的"AI 风格"设计。

本项目基于 [pbakaus/impeccable](https://github.com/pbakaus/impeccable) 改编，适配 OpenClaw 平台。

### 🎯 解决的问题

所有大模型都从相同的模板学习，导致生成的 UI 设计千篇一律：
- ❌ Inter 字体泛滥
- ❌ 紫色渐变横行
- ❌ 卡片套卡片
- ❌ 彩色背景上灰色文字

Impeccable 通过**设计规范 + 反模式 + 命令系统**来对抗这种同质化倾向。

---

## 🚀 安装方法

### 方法一：复制到 OpenClaw Workspace

```bash
# 复制到 OpenClaw workspace skills 目录
cp -r D:\code\openclaw-skill-impeccable C:\Users\HUAWEI\.openclaw\workspace\skills\impeccable
```

### 方法二：使用 Git Clone

```bash
cd C:\Users\HUAWEI\.openclaw\workspace\skills
git clone https://github.com/838997125/openclaw-skill-impeccable.git impeccable
```

### 重启 OpenClaw

```bash
openclaw gateway restart
```

---

## 💡 使用方法

### 基本命令

安装后，在 OpenClaw 中直接使用：

```
/skill impeccable /audit 博客页面
/skill impeccable /polish 按钮
/skill impeccable /critique 首页
```

### 命令列表

| 命令 | 说明 |
|------|------|
| `/teach-impeccable` | 首次设置：收集设计上下文 |
| `/audit [目标]` | 技术质量检查（可访问性、性能、响应式） |
| `/critique [目标]` | UX 设计评审（层次、清晰度、情感共鸣） |
| `/normalize [目标]` | 对齐设计系统规范 |
| `/polish [目标]` | 发布前的最终润色 |
| `/distill [目标]` | 精简设计，去除复杂度 |
| `/clarify [目标]` | 改善不清晰的 UX 文案 |
| `/optimize [目标]` | 性能优化 |
| `/harden [目标]` | 错误处理、国际化、边界情况 |
| `/animate [目标]` | 添加有意义的动效 |
| `/colorize [目标]` | 引入策略性色彩 |
| `/bolder [目标]` | 放大平庸设计 |
| `/quieter [目标]` | 收敛过于张扬的设计 |
| `/delight [目标]` | 添加愉悦时刻 |
| `/extract [目标]` | 提取为可复用组件 |
| `/adapt [目标]` | 适配不同设备 |
| `/onboard [目标]` | 设计引导流程 |
| `/typeset [目标]` | 修正字体选择、层次、大小 |
| `/arrange [目标]` | 修正布局、间距、视觉节奏 |
| `/overdrive [目标]` | 添加技术特效 |

### 组合使用

```
/skill impeccable /audit /normalize /polish 博客页面
```

### 设计上下文收集

首次在项目中使用时，运行：

```
/skill impeccable /teach-impeccable /path/to/your/project
```

这会在项目根目录创建 `.impeccable.md` 文件，包含：
- 目标用户
- 使用场景
- 品牌个性
- 技术约束

---

## 📁 项目结构

```
openclaw-skill-impeccable/
├── SKILL.md                    # 主技能文件（OpenClaw 自动加载）
├── README.md                   # 项目说明
├── LICENSE                     # Apache 2.0 许可证
└── reference/                  # 设计参考文档
    ├── typography.md           # 排版指南
    ├── color-and-contrast.md   # 色彩与对比度
    ├── spatial-design.md       # 空间设计
    ├── motion-design.md        # 动效设计
    ├── interaction-design.md   # 交互设计
    ├── responsive-design.md    # 响应式设计
    └── ux-writing.md           # UX 文案
```

---

## 🎨 设计反模式（避免）

### 排版
- ❌ Inter, Roboto, Arial, Open Sans 等常见字体
- ❌ 用等宽字体表示"技术感"
- ❌ 大图标+圆角放在标题上方

### 色彩
- ❌ 彩色背景上使用灰色文字
- ❌ 纯黑 #000 或纯白 #fff
- ❌ AI 配色：深色背景+青色、紫色渐变、霓虹色
- ❌ 渐变文字表示"冲击力"

### 布局
- ❌ 所有内容都放在卡片里
- ❌ 卡片套卡片
- ❌ 重复的相同大小卡片网格
- ❌ 大数字+小标签+渐变的指标卡片
- ❌ 所有内容居中

### 动效
- ❌ 弹性/回弹效果（过时）
- ❌ 动画布局属性（仅用 transform/opacity）

---

## 📚 参考文档

### 排版 (typography.md)
- 垂直节奏与基线网格
- 模块化字体尺寸系统
- 字体选择与配对
- Web 字体加载优化
- OpenType 特性

### 色彩 (color-and-contrast.md)
- OKLCH 色彩空间
- 带色调的中性色
- 调色板构建
- 对比度与可访问性
- 深色模式设计

### 空间设计 (spatial-design.md)
- 间距系统（4pt 基础）
- 网格系统
- 视觉层次
- 容器查询
- 触摸目标尺寸

### 动效设计 (motion-design.md)
- 持续时间规则（100/300/500）
- 缓动曲线选择
- 仅动画 transform/opacity
- 交错动画
- 减少动效偏好

### 交互设计 (interaction-design.md)
- 八种交互状态
- 焦点环设计
- 表单设计
- 加载状态
- 破坏性操作

### 响应式设计 (responsive-design.md)
- 移动优先原则
- 内容驱动的断点
- 输入方式检测
- 安全区域处理
- 响应式图片

### UX 文案 (ux-writing.md)
- 按钮标签最佳实践
- 错误消息模板
- 空状态设计
- 语气与语调
- 无障碍写作

---

## 🔗 相关链接

- [OpenClaw 官网](https://openclaw.ai)
- [OpenClaw 文档](https://docs.openclaw.ai)
- [原项目 pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- [Impeccable 官网](https://impeccable.style)

---

## 📄 许可证

本项目基于 Apache 2.0 许可证开源。

原始项目 [pbakaus/impeccable](https://github.com/pbakaus/impeccable) 由 [Paul Bakaus](https://www.paulbakaus.com) 创建，同样采用 Apache 2.0 许可证。

---

## 🙏 致谢

- [Paul Bakaus](https://www.paulbakaus.com) - Impeccable 原作者
- [Anthropic](https://www.anthropic.com) - frontend-design skill 原始版本
- [OpenClaw](https://openclaw.ai) - AI 助手平台

---

<a name="english"></a>
## English

# OpenClaw Skill: Impeccable

> 🎨 A frontend design skill for OpenClaw that makes AI output distinctive, not generic.

Based on [pbakaus/impeccable](https://github.com/pbakaus/impeccable), adapted for OpenClaw platform.

## Installation

```bash
# Copy to OpenClaw workspace skills directory
cp -r openclaw-skill-impeccable ~/.openclaw/workspace/skills/impeccable

# Restart OpenClaw
openclaw gateway restart
```

## Usage

```
/skill impeccable /audit blog-page
/skill impeccable /polish buttons
/skill impeccable /critique homepage
```

## License

Apache 2.0. See [LICENSE](LICENSE) for details.