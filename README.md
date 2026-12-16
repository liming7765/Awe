# Awe

[![CI](https://github.com/liming7765/Awe/actions/workflows/ci.yml/badge.svg)](https://github.com/liming7765/Awe/actions/workflows/ci.yml)
[![Excavator](https://github.com/liming7765/Awe/actions/workflows/excavator.yml/badge.svg)](https://github.com/liming7765/Awe/actions/workflows/excavator.yml)

Awe 是一个个人维护的 [Scoop](https://scoop.sh/) 软件源。

## 使用方法

在 PowerShell 中添加软件源并安装 QuickView。

~~~powershell
scoop bucket add Awe https://github.com/liming7765/Awe.git
scoop install Awe/quickview
~~~

已添加 Awe 的用户可以直接查看[软件清单](https://github.com/liming7765/Awe/tree/master/bucket)，用不含 `.json` 后缀的文件名安装软件。

## 维护清单

在仓库根目录检查指定软件的上游版本。加上 `-Update` 会更新本地清单的版本、下载链接和哈希。

~~~powershell
.\bin\checkver.ps1 quickview
.\bin\checkver.ps1 quickview -Update
~~~

提交前请核对各架构的下载文件和解压目录。清单字段见 [Scoop App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests)。
