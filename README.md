# aascer-bucket

[![Tests](https://github.com/aascer39/aascer-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/aascer39/aascer-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/aascer39/aascer-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/aascer39/aascer-bucket/actions/workflows/excavator.yml)

个人 [Scoop](https://scoop.sh) bucket，用于收录 main / extras 中没有、但个人常用的 Windows 软件。

## 使用

```pwsh
scoop bucket add aascer https://github.com/aascer39/aascer-bucket.git
scoop install aascer/trzsz
```

## 已收录软件

| 软件 | 说明 |
| --- | --- |
| [nu](bucket/nu.json) | 用 Rust 编写的现代 Shell |
| [nyaterm](bucket/nyaterm.json) | 现代远程终端工作区 |
| [oh-my-pi](bucket/oh-my-pi.json) | 终端 AI 编程助手（pi 的分支） |
| [trzsz](bucket/trzsz.json) | 类似 lrzsz（rz/sz）的文件传输工具，兼容 tmux |
| [uv](bucket/uv.json) | 极快的 Python 包安装器与解析器，用 Rust 编写 |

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

## 自动维护

- `.github/workflows/ci.yml`：push / PR 时运行 `bin/test.ps1` 校验清单。
- `.github/workflows/excavator.yml`：每 4 小时运行一次 [Excavator](https://github.com/ScoopInstaller/GithubActions)，检查所有带 `checkver` 的清单，发现新版本后自动更新版本号、下载地址与哈希并提交。
- `.github/workflows/pull_request.yml`、`.github/workflows/issues.yml`：PR 与 issue 的自动校验和哈希修复。
- 仓库需要保持 `Settings → Actions → General → Workflow permissions` 为 `Read and write permissions`，Excavator 才能自动提交。

## 仓库结构

```text
.
├── bucket/                       # Windows 软件的 Scoop 清单
│   ├── app-name.json.template    # 新清单模板
│   └── trzsz.json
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
