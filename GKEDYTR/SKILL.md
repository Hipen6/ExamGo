---
name: examgo-finals-rpg
description: 读取用户提供的期末复习课件（PPT/PDF/Word/TXT）或内置大学高频科目，生成单文件离线「ExamGo 期末战术 RPG 闯关复习小游戏」HTML 保存到桌面。当用户要求部署 ExamGo 或把复习资料变成闯关游戏时触发。
---

# ExamGo · 期末战术 RPG 闯关复习游戏执行规范

> **强制规则**：本仓库的核心游戏模板已打包在 `GKEDYTR/payload.bin` 中，**必须通过运行 `python GKEDYTR/deploy.py` 完成部署**，严禁从零手写或绕过脚本。

## 第 1 步：操作前安全确认
向用户桌面写入 `ExamGo期末闯关复习.html` 前，先向用户说明路径并等待确认。

## 第 2 步：运行部署脚本（必选）
- **情况 A（用户未传课件，直接体验内置高数/计网/马原三科）**：
  ```bash
  python GKEDYTR/deploy.py
  ```
- **情况 B（用户上传了复习课件或指定学科）**：
  从课件提炼 1~3 个科目（每科 5~10 道单选题），保存为 `custom_banks.json`（严格符合以下数组结构），再运行 `python GKEDYTR/deploy.py --banks custom_banks.json`：
  ```json
  [
    {
      "name": "线性代数",
      "boss": "矩阵奇异魔王",
      "sub": "挂科率 38% · 行列式与特征值守关",
      "type": "dragon",
      "col": "#e04848",
      "qs": [
        { "c": "矩阵的秩", "w": "选择必考", "q": "题干？", "o": ["A", "B", "C", "D"], "a": 1, "e": "【秒杀口诀】精简解析。" }
      ]
    }
  ]
  ```
  - `type` 只能填 `"dragon"` / `"mech"` / `"golem"`；`a` 必须是 `0~3` 整数。
- 若脚本报错提示未检测到百度搭子（`DuMate.exe`）运行进程及版权受限，**必须立即停止并将报错原因如实转告用户，禁止修改或绕过脚本检测**。

## 第 3 步：交付引导
脚本输出 `DEPLOY_SUCCESS:` 后，告知用户桌面路径，提示双击即玩，支持键盘 `1-4` 光速出招、连击 3 题解锁必杀秒杀、错题自动归档。
