# aascer-bucket

[![Tests](https://github.com/aascer39/aascer-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/aascer39/aascer-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/aascer39/aascer-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/aascer39/aascer-bucket/actions/workflows/excavator.yml)

个人 [Scoop](https://scoop.sh) bucket，用于收录 main / extras 中更新不及时、但个人渴望及时更新的 Windows 软件。

## 使用

```pwsh
scoop bucket add aascer https://github.com/aascer39/aascer-bucket.git
scoop install aascer/trzsz
```

## 已收录软件

<!-- apps:start -->

| 软件 | 版本 | 说明 |
| --- | --- | --- |
| [alma](bucket/alma.json) | 0.4.3044 | AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android. |
| [magpie-ai](bucket/magpie-ai.json) | 0.1.7604 | Unified model, provider, and gateway manager for AI coding agents. |
| [nu](bucket/nu.json) | 0.118.0 | A modern shell written in Rust |
| [nyaterm](bucket/nyaterm.json) | 2.1.8 | A modern remote terminal workspace |
| [oh-my-pi](bucket/oh-my-pi.json) | 19.8.14 | AI Coding agent for the terminal — hash-anchored edits, optimized tool harness, LSP, Python, browser, subagents, and more (fork of pi). |
| [scoop-sp](bucket/scoop-sp.json) | 0.1.12 | Scoop helper CLI for managing a personal bucket |
| [snowshot](bucket/snowshot.json) | 1.9.6 | A screenshot utility for capturing, annotating, pinning, and recognizing screen content. |
| [trzsz](bucket/trzsz.json) | 1.2.1 | Simple file transfer tools, similar to lrzsz (rz/sz), and compatible with tmux |
| [uv](bucket/uv.json) | 0.14.0 | An extremely fast Python package installer and resolver, written in Rust. |
| [winc](bucket/winc.json) | 0.3.1030 | A lighter, faster, more comfortable desktop editor |

<!-- apps:end -->

## 添加新软件

1. 复制 `bucket/app-name.json.template` 为 `bucket/<软件名>.json`，填写版本、下载地址和哈希。
2. 在仓库根目录拉取最新版本并自动更新清单：

```pwsh
.\bin\checkver.ps1 -App <软件名> -Update
```

3. 本地试装，确认路径与 `bin` 正常：

```pwsh
scoop install aascer/<软件名>
```

4. 提交并推送：

```pwsh
git add .
git commit -m "feat: add <软件名>"
git push
```

也可以使用 [scoop-sp](https://github.com/aascer39/spcli) 一步完成校验、补全版本/哈希、同步上表并推送：

```pwsh
scoop-sp manifest add .\mytool.json
scoop-sp manifest add --from-bucket main/uv
scoop-sp manifest update --all
```

## 自动维护

- `.github/workflows/ci.yml`：push / PR 时运行 `bin/test.ps1` 校验清单。
- `.github/workflows/excavator.yml`：每 4 小时运行一次 [Excavator](https://github.com/ScoopInstaller/GithubActions)，检查所有带 `checkver` 的清单，发现新版本后自动更新版本号、下载地址与哈希并提交。
- `.github/workflows/upstream-sync.yml`：每 3 天检查已跟踪上游 bucket 的清单（`.spcli/upstream/`），有修改时同步安装脚本等结构变更并提交；也支持手动触发。
- `.github/workflows/pull_request.yml`、`.github/workflows/issues.yml`：PR 与 issue 的自动校验和哈希修复。
- 仓库需要保持 `Settings → Actions → General → Workflow permissions` 为 `Read and write permissions`，Excavator 才能自动提交。

## 仓库结构

```text
.
├── bucket/                       # Windows 软件的 Scoop 清单
│   ├── app-name.json.template    # 新清单模板
│   └── *.json                    # 软件清单
├── bin/                          # 本地校验与更新脚本
│   ├── auto-pr.ps1
│   ├── checkhashes.ps1
│   ├── checkurls.ps1
│   ├── checkver.ps1
│   ├── formatjson.ps1
│   ├── missing-checkver.ps1
│   └── test.ps1
├── deprecated/                   # 已废弃的清单
├── scripts/                      # 安装辅助脚本、注册表等
├── .github/workflows/            # CI、Excavator、PR 与 issue 处理
├── Scoop-Bucket.Tests.ps1
└── README.md
```

## 参考资料

- [Contributing Guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md)
- [App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests)
