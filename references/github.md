# 查仓库和源码

以下示例可在 PowerShell 7 中独立运行。需要已登录的 `gh`。替换仓库、路径、版本或符号即可。已有目标仓库时跳过搜索。

## 按需找候选

```powershell
gh search repos 'httpx language:python' --visibility public --archived=false --stars '>=50' --limit 10 --json fullName,stargazersCount,description,url
```

只找思路时用 `--stars '10..49'`。搜合集可加 `--match name,description,readme`。用户指定星数时同步调整搜索范围。搜索结果中的 `stargazersCount` 和仓库详情中的 `stargazerCount` 拼写不同。

## 核实仓库和维护情况

```powershell
$repo = 'encode/httpx'
gh repo view $repo --json nameWithOwner,stargazerCount,isArchived,isFork,pushedAt,latestRelease,licenseInfo,url
```

`pushedAt` 只表示最近推送时间。看目标组件的实际改动、发布说明和维护者回应。稳定工具更新少也可能仍在维护。下面查默认分支的文件历史，限定版本时加 `-f sha=提交号`。

```powershell
$repo = 'encode/httpx'
$file = 'httpx/_client.py'
gh api --method GET "repos/$repo/commits" -f "path=$file" -f per_page=3 --jq '.[] | [.commit.committer.date[:10], (.commit.message | split("\n")[0]), .html_url] | @tsv'
```

## 从代码搜索追到目标版本

代码搜索通常只覆盖默认分支，用来找路径。发布版的目录、接口和行号可能已经不同。

```powershell
$repo = 'encode/httpx'
gh search code 'AsyncClient' --repo $repo --limit 4 --json path,url
```

有版本要求时使用对应标签或提交。下面演示定位一个已知标签中的类定义。路径按段编码，保留目录分隔符。

```powershell
$repo = 'encode/httpx'
$ref = '0.28.1'
$file = 'httpx/_client.py'
$sha = gh api "repos/$repo/commits/$([uri]::EscapeDataString($ref))" --jq .sha
if ($LASTEXITCODE -ne 0 -or $sha -cnotmatch '^[0-9a-f]{40}$') { throw "无法解析版本 $ref" }
$path = ($file.Split('/') | ForEach-Object { [uri]::EscapeDataString($_) }) -join '/'
$source = gh api -H 'Accept: application/vnd.github.raw+json' "repos/$repo/contents/${path}?ref=$sha"
if ($LASTEXITCODE -ne 0) { throw "无法读取 $ref 中的 $file" }
$hit = $source | Select-String -CaseSensitive '^class AsyncClient\b' | Select-Object -First 1
if ($hit) { "https://github.com/$repo/blob/$sha/$path#L$($hit.LineNumber)" }
else { "在 $ref 的 $file 中未找到该定义，请核对路径、别名和导出。" }
```

没有指定或锁定版本时，可用 `gh release view --repo encode/httpx --json tagName --jq .tagName` 查 GitHub 标记的最新发布，再核对目标组件的稳定版本。没有 Release 时查标签，若只能核实默认分支，标明提交及发布状态未知。

复用前核对目标版本的根目录、子目录和文件头许可。若无法确认授权，说明缺口。查符号时按需查看附近实现、调用方和测试。代码搜索受限时改查仓库文件树或公开源码。访问失败、没有命中都不能证明功能不存在。
