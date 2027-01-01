<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="./.github/art/still-mobile.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="./.github/art/still.webp">
  <source media="(max-width: 640px)" srcset="./.github/art/lens-mobile.svg">
  <img width="100%" alt="github-diaocha · 选项目，查版本，追到源码那一行。" src="./.github/art/lens.svg">
</picture>

<p align="center">
  <strong>给 AI 编程助手的中文 GitHub 调研 Skill</strong>
</p>
<p align="center">
  <a href="#install"><strong>快速安装</strong></a> · <a href="#prompts">提问模板</a> · <a href="https://github.com/IIMovoMII/github-diaocha/releases/latest">最新版本</a>
</p>

贴一个公开仓库链接，或说说你要解决的问题。`github-diaocha` 会比较候选项目、核对版本，给出能点开验证的源码链接。

## <img alt="" width="26" height="26" align="absmiddle" src="./.github/art/trace.svg"> Skill 使用示例

<img src="./.github/art/ask.svg" width="22" height="22" align="absmiddle" alt="">&nbsp; **你的提问**\
用 `github-diaocha` 查一下，HTTPX 从 0.27.2 升到 0.28.1 后，`AsyncClient` 为什么不再接受 `proxies`？怎么改？

<img src="./.github/art/answer.svg" width="22" height="22" align="absmiddle" alt="">&nbsp; **Agent 的回答**\
HTTPX 在 [0.28.0](https://github.com/encode/httpx/releases/tag/0.28.0) 移除了 `proxies` 参数。如果所有请求共用一个代理，把参数名改成 `proxy` 即可。

```diff
- httpx.AsyncClient(proxies=proxy_url)
+ httpx.AsyncClient(proxy=proxy_url)
```

<details>
<summary><strong>查看证据</strong>　源码和发布记录</summary>

| 版本 | 源码与发布记录 |
| :--- | :--- |
| `0.27.2` | [第 1386–1388 行](https://github.com/encode/httpx/blob/609df7ecc0f7cb10a1c998aa9c269bba77337c5f/httpx/_client.py#L1386-L1388) 同时列出了 `proxy`、`proxies` 和 `mounts`。 |
| `0.28.0` | [发布说明](https://github.com/encode/httpx/releases/tag/0.28.0) 明确记录了移除已弃用的 `proxies` 参数。 |
| `0.28.1` | [AsyncClient 定义](https://github.com/encode/httpx/blob/26d48e0634e6ee9cdc0533996db289ce4b430177/httpx/_client.py#L1307) 和 [构造函数](https://github.com/encode/httpx/blob/26d48e0634e6ee9cdc0533996db289ce4b430177/httpx/_client.py#L1353-L1375) 显示 `proxy` 和 `mounts` 仍在，`proxies` 已移除。 |

如果原来传入的是按协议或域名分流的字典，可用 `mounts` 配置不同的传输方式。上面的单代理改法不适用。

</details>

<a name="install"></a>

## <img alt="" width="26" height="26" align="absmiddle" src="./.github/art/install.svg"> 安装到 Agent

把下面的提示词复制给支持 Skills 的 Agent。

```text
请安装这个 Skill。

GitHub 用户 IIMovoMII
仓库 github-diaocha

装好后请验证并演示用法。
```

<details>
<summary><strong>更新提示词与工具要求</strong></summary>

```text
请检查 github-diaocha
是否有新版本。
如有，请保留本地修改，
更新后验证能否调用。
```

默认只读，可使用助手已有的 GitHub 工具或公开网页。运行 [PowerShell 查询示例](references/github.md) 需要先登录 GitHub CLI。

</details>

<a name="prompts"></a>

## <img alt="" width="26" height="26" align="absmiddle" src="./.github/art/prompt.svg"> 试试这样问

如果你的 Agent 不支持 `$github-diaocha` 这种写法，可以直接说「用 github-diaocha 帮我……」。

<details>
<summary><strong>找方案</strong>　哪些工具能离线处理中文文档？</summary>

```text
$github-diaocha 找能在 Windows 离线运行的 Markdown 转 PDF 工具。
比较中文字体、目录书签和安装成本，推荐一个，附上维护依据。
```

</details>

<details>
<summary><strong>做选型</strong>　现有项目值得换技术栈吗？</summary>

```text
$github-diaocha 我们的 Python 服务在用 requests，准备增加异步请求。
比较 HTTPX 和 aiohttp，说明迁移代价，以及什么情况下留在原方案更合适。
```

</details>

<details>
<summary><strong>查版本与源码</strong>　复现上面的 HTTPX 调查</summary>

```text
$github-diaocha 对比 encode/httpx 的 0.27.2 与 0.28.1。
AsyncClient 的 proxies 参数在哪一版被移除？给出最小改法、发布说明和源码行链接。
```

</details>

## <img alt="" width="26" height="26" align="absmiddle" src="./.github/art/stars.svg"> 如何筛选项目

默认按候选仓库自己的 Star 数筛选，再核对需求匹配度、组件维护情况和接入成本。

| Star | 默认处理 |
| :--- | :--- |
| `≥ 50` | 可推荐项目，附理由和维护依据。 |
| `10–49` | 只借鉴思路。 |
| `< 10` | 默认跳过。 |

**点名分析或比较不限星数。** 你可以自行指定筛选条件。合集会单独核实目标组件，已归档或明确停维的项目不主动推荐。

<p align="center">
  <a href="SKILL.md">指令原文</a> · <a href="references/github.md">查询示例</a> · <a href="https://github.com/IIMovoMII/github-diaocha/issues">反馈</a> · <a href="LICENSE">MIT</a>
</p>
