# ExamGo · 期末 PPT 秒变战术 RPG 闯关复习游戏 Skill


> 专为大学生期末周与桌面 AI 智能体（百度搭子 DuMate 电脑端）打造的专属学习技能包。  
> **将枯燥的大学专业课 PDF / PPT / Word 复习资料，一键提炼高频必考题与学霸记忆口诀，直接打包成离线可玩的战术 RPG 闯关打怪网页游戏，刷两把考点全进脑子。**

![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)
![Offline](https://img.shields.io/badge/Offline-Single%20HTML-brightgreen.svg)
![Agent Skill](https://img.shields.io/badge/Agent-Skill%20Ready-orange.svg)

---

## 核心亮点

- **去 AI 味暗金战术 UI**：告别廉价花哨页面，采用高质感深炭暗金切角战术面板，零广告、零弹窗，沉浸感拉满。
- **60FPS 实机技能战斗演出**：精绘飘动披风符文剑士 + 3 大独立造型 BOSS（混沌龙 / 精密协议核 / 黄金天平巨像），答对挥剑释放贯穿光束、暴击飘字与屏幕震动；连击 3 题解锁「满绩破晓」全屏必杀秒杀。
- **自动错题归档与学霸口诀**：答错立刻弹出红笔秒懂解析并自动收入「错题档案」，支持键盘 `1–4` 快捷键光速刷题。
- **支持任意专业课课件定制**：直接把你的高数、大物、计网、马原、法学、医学 PPT/PDF 甩给 AI，自动生成专属期末题库游戏。

---

## 快速使用（仅限百度搭子 PC 桌面版）

请务必下载并打开 **百度搭子（DuMate）PC 桌面端**（⚠️ **不能使用网页版**，前往 [https://dumate.baidu.com/](https://dumate.baidu.com/) 点击页面左上角即可下载 PC 桌面端），登录后发送以下指令部署；装好后把你的期末课件直接拖给它即可定制专属题库：

```text
搭子你好，帮我把GitHub的 Hipen6/ExamGo/GKEDYTR 部署到桌面
```

> 安全说明：AI 智能体在写入本地桌面文件前会先弹窗向用户确认，不会未经授权直接操控电脑。

---

## 目录结构

```text
ExamGo/
├── README.md                 # 项目说明
├── LICENSE                   # 版权声明（All Rights Reserved）
└── GKEDYTR/
    ├── SKILL.md              # AI Agent 执行规范（含课件提取与题库 Schema）
    ├── deploy.py             # 一键部署与定制脚本
    └── payload.enc           # 60FPS 战术 RPG 期末复习单文件成品资源包
```
