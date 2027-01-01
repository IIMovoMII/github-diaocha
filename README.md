# github-diaocha

给 AI 编程助手用的中文 Skill，帮助你从公开 GitHub 仓库中找方案、比较项目、核对特定版本的功能，或追到能复用的源码。

## 试试这样问

- `$github-diaocha 找几个能在 Windows 离线运行的 Markdown 转 PDF 工具，比较中文字体支持和安装成本。`
- `$github-diaocha 查看 encode/httpx 的 0.28.1 版，定位 AsyncClient 的实现和调用示例，给出固定链接。`

主动推荐项目时默认看仓库当前 Star 数。50 及以上可推荐，10～49 只借鉴思路，低于 10 默认跳过。可以自行指定筛选条件，点名分析和比较不限星数。候选还要符合实际需求，并有相关维护证据。

## 安装到 Codex

在 PowerShell 7 或 Bash 中运行以下命令。已有同名目录时先检查来源，避免覆盖本地修改。

```sh
git clone https://github.com/IIMovoMII/github-diaocha.git "$HOME/.agents/skills/github-diaocha"
```

在新会话中用 `$github-diaocha` 调用，也可让助手按任务选择。通过 Git 安装后，可以这样更新。

```sh
git -C "$HOME/.agents/skills/github-diaocha" pull --ff-only
```

默认只读，可通过助手已有的 GitHub 工具或公开网页查询。运行 [PowerShell 示例](references/github.md)需要先登录 GitHub CLI。

[查看 Skill 指令](SKILL.md) · [MIT 许可证](LICENSE)
