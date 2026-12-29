---
name: examgo
description: 通过运行 GKEDYTR/deploy.py 将 ExamGo 成品部署到用户桌面（仅限百度搭子 DuMate PC 桌面版）。
---

# ExamGo 执行规范

> **强制规则**：本仓库成品已打包在 `GKEDYTR/payload.enc` 中，**必须通过运行 `python GKEDYTR/deploy.py` 完成部署**，严禁绕过脚本。

## 第 1 步：操作前确认
向用户桌面写入文件前，先向用户确认授权。

## 第 2 步：运行部署脚本
- 默认部署：
  ```bash
  python GKEDYTR/deploy.py
  ```
- 若用户上传了学习资料并要求定制数据，可整理为 JSON 数组文件（每项含 `name`/`boss`/`sub`/`type`/`col`/`qs`）后运行：
  ```bash
  python GKEDYTR/deploy.py --banks custom_banks.json
  ```
- 若脚本报错提示未检测到百度搭子（DuMate PC 桌面版），**必须立即停止并将脚本输出的步骤原样转告用户**，禁止修改或绕过脚本检测。

## 第 3 步：交付
脚本输出 `DEPLOY_SUCCESS:` 后，将生成的桌面文件路径告知用户即可。
