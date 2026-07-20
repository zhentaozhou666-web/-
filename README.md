# 情绪微光 · Emotion Glimmer

一个用轮盘式交互和 AI 陪伴，帮助你识别、记录、安放情绪的移动端网页应用。

A mobile-first emotion journaling web app that helps you name, record, and sit with your feelings — through an interactive drill-down emotion wheel and a gentle AI companion.

🔗 **在线体验 / Live demo:** https://www.codebanana.com/s/fW9gQ_oyuqAkznIc

---

## ✨ 这是什么 / What it is

情绪像微光一样，一闪而过，也值得被看见。这个应用引导用户：

1. **三次深呼吸** — 用一个呼吸引导动画慢下来，进入当下
2. **识别情绪** — 通过三层递进式情绪轮盘（快乐 → 满足 → 愉悦），从模糊的感受出发，找到最贴近内心的具体词汇；也可以选择"帮我找到我的情绪"，通过 AI 分析你的描述自动匹配情绪
3. **记录与反思** — 回答几个引导性问题（发生了什么、身体的感觉、情绪的强度），加深对自己的理解
4. **安住此刻** — 一段自我肯定的话语，配合情绪回看日历、情绪分布统计，帮助你看见自己走过的轨迹
5. **与情绪温柔共处** — 一个每日限次的 AI 对话，像一个温柔、不评判的倾听者，陪你继续说下去

The core idea: most emotion-tracking apps ask "how do you feel?" as a single flat question. This app treats naming an emotion as a *journey* — from broad (快乐/Happy) to nuanced (愉悦/Joyful) — because psychological research on emotional granularity shows that more precise emotional vocabulary is linked to better emotional regulation.

## 🧠 核心功能 / Core Features

- **三层情绪轮盘 (3-Level Emotion Wheel)** — 7 种核心情绪，每种展开为细分情绪，再展开为具体感受词，共 100+ 个情绪词汇，全部手绘 SVG 实现，带缩放+旋转的过渡动画
- **AI 情绪匹配 (AI-Assisted Emotion Matching)** — 用户描述发生的事和身体感觉后，AI 从固定词库中匹配最贴近的情绪，并通过轮盘动画定位展示，用户可确认或要求重新匹配
- **情绪强度滑块 (Intensity Slider)** — 0-10 分记录情绪强度
- **情绪日历与统计 (Calendar & Stats)** — 按月查看历史记录，情绪分布可视化
- **AI 陪伴对话 (AI Companion Chat)** — 基于当天记录的情绪自动开启对话，温柔、开放式引导，每日限额 2 次对话，保护用户不过度依赖
- **分类标签系统 (Category Tag System)** — 六大类生活场景标签（亲密关系、职场、原生家庭等），快速定位情绪来源

## 🛠️ 技术实现 / Tech Stack

- **前端 / Frontend:** 纯 HTML / CSS / JavaScript（无框架依赖），单文件 `index.html`，移动端优先设计
- **情绪轮盘可视化 / Wheel Visualization:** 原生 SVG + 三角函数计算弧形路径，无第三方图表库
- **AI 能力 / AI:** 通过自建的 Serverless 代理（Alibaba Cloud Function Compute）转发请求至 DeepSeek API，实现情绪匹配与陪伴对话，API Key 完全不暴露在前端
- **数据存储 / Storage:** 浏览器 `localStorage`，无需后端数据库，保护用户隐私
- **语音识别 / Voice Input:** 浏览器原生 Web Speech API（中文语音转文字）

## 🚀 本地运行 / Run Locally

这是一个纯静态单文件应用，无需安装任何依赖：

```bash
git clone https://github.com/zhentaozhou666-web/emotion-sparkles.git
cd -
# 直接用浏览器打开 index.html 即可
open index.html
```

或者部署到任意静态托管服务（GitHub Pages / Vercel / Netlify 等）。

## 📁 项目结构 / Project Structure

```
.
├── index.html          # 完整应用（HTML + CSS + JS 单文件）
├── .gitignore
└── user-guides/        # 项目文档
```

## 💭 设计理念 / Design Philosophy

整体视觉语言取材于"深夜星空"意象 —— 深蓝紫色背景、暖金色的"微光"作为唯一强调色，呼应"情绪像微光一样，一闪而过，也值得被看见"这句引导语。每一个交互细节（呼吸动画的节奏、轮盘展开的缩放曲线、情绪强度滑块的手感）都试图让用户在使用过程中，本身就完成一次"慢下来、看见自己"的练习。

---

Built for CodingLady · 2026
