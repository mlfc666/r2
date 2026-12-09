# MlfcRepo 的 Arch 包来源

本仓库（`mlfc666/r2`）是 [`dickwu/r2`](https://github.com/dickwu/r2) 的 fork，只做三件事：

1. 把上游 release 的 `.deb` 安装树重打成两个 Arch 包（`packaging/arch/`）：
   - `r2-bin` — 应用本体，提供 `r2`
   - `r2-ffmpeg-bin` — 上游捆绑的 ffmpeg sidecar（176 MB，压完 52 MB）
2. 把产物作为 release 资产发到本仓库：
   `r2_<ver>_linux_amd64.pkg.tar.zst`、`r2-ffmpeg_<ver>_linux_amd64.pkg.tar.zst`
3. 通过 `repository_dispatch` 通知 [`mlfc666/MlfcRepo`](https://github.com/mlfc666/MlfcRepo) 立刻同步。

工作流 `.github/workflows/mlfcrepo-package.yml` 每天 04:30 CST 巡检上游最新 release，
也可在 Actions 页面手动触发；流程与 `vscpush` / `clipocr` 的 release → 通知 MlfcRepo 一致。

## 为什么拆成两个包

上游 `.deb` 里的 `usr/bin/r2`（163 MB）加 `usr/bin/r2-ffmpeg`（176 MB）打成一个包是
153 MB，超过 GitHub 单文件 100 MB 限制，`MlfcRepo` 推不上去。拆开后 83 MB + 52 MB，
两个都在限制内；`r2-bin` 用 `depends` 把 `r2-ffmpeg-bin` 拉进来，安装体验不变。

## 本地重打一遍

```bash
gh release download v0.3.31 -R dickwu/r2 -p 'r2_0.3.31_amd64.deb' -D /tmp/r2arch
cd /tmp/r2arch
for p in r2-bin r2-ffmpeg-bin; do
  mkdir -p $p && cp /path/to/packaging/arch/$p/PKGBUILD $p/
  sed -i "s|__SHA256__|$(sha256sum r2_0.3.31_amd64.deb | cut -d' ' -f1)|" $p/PKGBUILD
  ( cd $p && makepkg -f --nodeps )
done
sudo pacman -U r2-bin-*.pkg.tar.zst r2-ffmpeg-bin-*.pkg.tar.zst
```

## 架构

上游只提供 Linux `amd64` 的资产（另有 macOS arm64 的 dmg），所以只出 `x86_64`；
`aarch64` 在 MlfcRepo 的 `projects.tsv` 里写作 `-`，被跳过。
