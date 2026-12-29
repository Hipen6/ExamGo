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

## 快速使用（AI 桌面智能体一键部署）

在电脑端打开百度搭子（DuMate），发送以下指令部署；装好后把你的期末课件直接拖给它即可定制专属题库：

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
    ├── deploy.py             # 纯标准库离线部署脚本（明文开源可审计）
    └── payload.enc           # 版权保护加密的 60FPS 战术 RPG 期末复习单文件模板
```

---

## 安全与加密说明

- **100% 纯本地离线，零联网零收集**：`deploy.py` 仅使用 Python 标准库，不发起任何网络请求、不上传任何数据、不修改系统注册表或环境变量，唯一写操作是在用户桌面生成单个 `.html` 复习游戏文件。
- **为什么对 `payload.enc` 加密？**：为保护作者原创模板版权并限定在【百度搭子（DuMate）电脑端】运行，模板采用标准 256 位认证加密（SHA256-CTR + HMAC-SHA256）。解密密钥仅在本地通过读取正版百度搭子客户端的公开只读图标与官方代码签名指纹实时派生，**绝不读取任何用户隐私、账号凭据或聊天记录**。
- **生成结果完全明文透明**：部署完成后，桌面生成的 `ExamGo期末闯关复习.html` 为标准单文件网页，可直接用任意文本编辑器或浏览器开发者工具审查全部源码。
- **未安装百度搭子？**：前往百度搭子官网 [https://dumate.baidu.com/](https://dumate.baidu.com/) 点击页面左上角下载 PC 桌面端，安装登录后发送上方指令即可。
