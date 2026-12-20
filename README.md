# Skill Seekers 安装与使用笔记

这是一个关于如何安装和使用 [Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 的中文指南。Skill Seekers 是一个用于爬取和生成技能文档的工具。

## 1. 安装

推荐使用 `uv` 进行安装（一种快速、现代的替代方案）。

### 尝试安装
```bash
uv tool install skill-seekers
```

**注意**：如果遇到报错，请尝试指定 Python 版本。

### 解决方案
使用 Python 3.12 进行安装：
```bash
uv tool install skill-seekers --python 3.12
```

## 2. 配置与准备

在开始爬取之前，可能需要安装一些依赖工具，例如 vim。

### 安装 Vim
```bash
sudo choco install vim -y
```

### 获取配置文件
你需要获取爬取所需的配置文件（例如 `godot.json`）。
你可以从官方仓库的配置目录下载：
[https://github.com/yusufkaraaslan/Skill_Seekers/tree/development/configs](https://github.com/yusufkaraaslan/Skill_Seekers/tree/development/configs)

将下载好的 `godot.json` 放置在当前目录下。

## 3. 使用步骤

### 启动爬虫
使用下载的配置文件启动爬取任务：
```bash
skill-seekers scrape --config godot.json
```
运行后会生成大量的 JSON 文档。

### 优化与打包
爬取完成后，使用以下命令对输出内容进行优化和打包：

1. **优化内容**：
   ```bash
   skill-seekers enhance output/godot/
   ```

2. **打包内容**：
   ```bash
   skill-seekers package output/godot/
   ```

## 4. 后续操作

- 打包完成后，可以上传到相应的平台。
- 生成的 Skills 文档理论上可以在 Copilot 等工具中使用。

---
*记录日期：2025年12月25日*

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
