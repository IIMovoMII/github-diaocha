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
HTTPX 升级后 `proxies` 报错，怎么改？

<img src="./.github/art/answer.svg" width="22" height="22" align="absmiddle" alt="">&nbsp; **Agent 的回答**\
HTTPX 在 [0.28.0](https://github.com/encode/httpx/releases/tag/0.28.0) 移除了 [`proxies`](https://github.com/encode/httpx/blob/609df7ecc0f7cb10a1c998aa9c269bba77337c5f/httpx/_client.py#L1386-L1388) 参数。如果所有请求都走同一个代理，把参数名改成 `proxy` 就行。

```diff
- httpx.AsyncClient(proxies=proxy_url)
+ httpx.AsyncClient(proxy=proxy_url)
```

如果你之前传的是代理字典，改用 [`mounts`](https://github.com/encode/httpx/blob/26d48e0634e6ee9cdc0533996db289ce4b430177/httpx/_client.py#L1353-L1375) 按协议或域名分别配置代理。

<a name="install"></a>

## <img alt="" width="26" height="26" align="absmiddle" src="./.github/art/install.svg"> 安装到 Agent

把下面的提示词复制给支持 Skills 的 Agent。

```text
请从 GitHub 安装 IIMovoMII/github-diaocha，验证后演示用法。
```

<details>
<summary><strong>更新提示词与工具要求</strong></summary>

```text
请检查 github-diaocha 是否有新版，如有就保留本地修改并更新，完成后验证能否调用。
```

默认只读，可使用助手已有的 GitHub 工具或公开网页。运行 [PowerShell 查询示例](references/github.md) 需要先登录 GitHub CLI。

</details>

<a name="prompts"></a>

## <img alt="" width="26" height="26" align="absmiddle" src="./.github/art/prompt.svg"> 试试这样问

如果你的 Agent 不支持 `$github-diaocha` 这种写法，可以直接说「用 github-diaocha 帮我……」。

<details>
<summary><strong>找方案</strong>　哪些工具能离线处理中文文档？</summary>

```text
$github-diaocha 推荐一款能在 Windows 离线把 Markdown 转成 PDF 的工具，要求支持中文和目录书签。
```

</details>

<details>
<summary><strong>做选型</strong>　现有项目值得换技术栈吗？</summary>

```text
$github-diaocha 我用 requests，想加异步请求。比较 HTTPX 和 aiohttp 的迁移成本，值得换吗？
```

</details>

<details>
<summary><strong>查版本与源码</strong>　复现上面的 HTTPX 调查</summary>

```text
$github-diaocha 查查 HTTPX 哪版移除了 AsyncClient 的 proxies 参数，给出改法、发布说明和源码链接。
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
