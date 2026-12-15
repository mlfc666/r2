# MlfcRepo 的 Arch 包来源

本仓库（`mlfc666/r2`）是 [`dickwu/r2`](https://github.com/dickwu/r2) 的 fork，只做三件事：

1. 把上游 release 的 `.deb` 安装树重打成两个 Arch 包（`packaging/arch/`）：
   - `cfr2-bin` — 应用本体，命令 **`cfr2`**（本 fork 把上游的 `/usr/bin/r2` 改名，避免和 radare2 的 `r2` 撞名；桌面项、图标同步成 `cfr2`）
   - `r2-ffmpeg-bin` — 上游捆绑的 ffmpeg sidecar，命令 `/usr/bin/r2-ffmpeg`（文件名按程序内部查找逻辑保持不变）
2. 把产物作为 release 资产发到本仓库：
   `cfr2_<ver>_linux_amd64.pkg.tar.zst`、`r2-ffmpeg_<ver>_linux_amd64.pkg.tar.zst`
3. 通过 `repository_dispatch` 通知 [`mlfc666/MlfcRepo`](https://github.com/mlfc666/MlfcRepo) 立刻同步。

工作流 `.github/workflows/mlfcrepo-package.yml` 每天 04:30 CST 巡检上游最新 release，
也可在 Actions 页面手动触发；流程与 `vscpush` / `clipocr` 的 release → 通知 MlfcRepo 一致。

## 改名范围

| 项 | 上游 | 本 fork |
|---|---|---|
| 命令 | `/usr/bin/r2` | **`/usr/bin/cfr2`** |
| 桌面项 | `r2.desktop`（Exec=r2） | `cfr2.desktop`（Exec=cfr2，Name/Icon/StartupWMClass=cfr2） |
| 图标 | `hicolor/*/apps/r2.png` | `hicolor/*/apps/cfr2.png` |
| 包名 | `r2-bin`（Tauri 默认） | `cfr2-bin`，`provides=('cfr2')`，`conflicts/replaces=('r2' 'r2-bin')` |
| 数据目录 | `com.lifefarmer.r2` | 不变（已有登录/配置保留） |
| ffmpeg | `/usr/bin/r2-ffmpeg` | 不变（程序按「可执行文件同目录/r2-ffmpeg」查找；也在 PATH 兜底） |

只改打包层，上游源码一行没动；`/usr/bin/cfr2` 就是上游那支二进制，只是文件名。

## 为什么拆成两个包

上游 `.deb` 里的 `usr/bin/r2`（163 MB）加 `usr/bin/r2-ffmpeg`（176 MB）打成一个包是
153 MB，超过 GitHub 单文件 100 MB 限制，`MlfcRepo` 推不上去。拆开后 94 MB + 67 MB，
两个都在限制内；`cfr2-bin` 用 `depends` 把 `r2-ffmpeg-bin` 拉进来，安装体验不变。

## 本地重打一遍

```bash
gh release download v0.3.31 -R dickwu/r2 -p 'r2_0.3.31_amd64.deb' -D /tmp/r2arch
cd /tmp/r2arch
for p in cfr2-bin r2-ffmpeg-bin; do
  mkdir -p $p && cp /path/to/packaging/arch/$p/PKGBUILD $p/
  sed -i "s|__SHA256__|$(sha256sum r2_0.3.31_amd64.deb | cut -d' ' -f1)|" $p/PKGBUILD
  ( cd $p && makepkg -f --nodeps )
done
sudo pacman -U cfr2-bin-*.pkg.tar.zst r2-ffmpeg-bin-*.pkg.tar.zst
```

## 架构

上游只提供 Linux `amd64` 的资产（另有 macOS arm64 的 dmg），所以只出 `x86_64`；
`aarch64` 在 MlfcRepo 的 `projects.tsv` 里写作 `-`，被跳过。
