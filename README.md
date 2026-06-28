# homebrew-jupi-d2c

[jupi-d2c](https://github.com/fkcaikengren/jupi-d2c) 的 Homebrew tap。

## 安装

```bash
brew tap fkcaikengren/jupi-d2c
brew install jupi-d2c
```

升级 / 卸载：

```bash
brew upgrade jupi-d2c
brew uninstall jupi-d2c
```

## 关于本仓库

`Casks/jupi-d2c.rb`（Homebrew Cask）由主仓库 [`fkcaikengren/jupi-d2c`](https://github.com/fkcaikengren/jupi-d2c) 的 GoReleaser 在每次发布（推送 `vX.Y.Z` tag）时**自动生成并提交**，请勿手动编辑——下次发布会被覆盖。

> GoReleaser v2.16 起，发布预编译二进制的推荐方式是 Cask 而非 Formula。cask 指向对应 Release 中已内嵌前端 Web UI 的预编译二进制（macOS / Linux，amd64 + arm64），并在安装后自动去除 macOS 的 quarantine 属性。
