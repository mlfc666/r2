# MlfcRepo 的 Arch 包来源

本仓库（`mlfc666/r2`）是 [`dickwu/r2`](https://github.com/dickwu/r2) 的 fork，只做两件事：

1. 把上游 release 的 `.deb` 安装树重打成 Arch 包 `r2-bin`（`packaging/arch/PKGBUILD`）；
2. 把产物作为 release 资产 `r2_<ver>_linux_amd64.pkg.tar.zst` 发到本仓库，再通过
   `repository_dispatch` 通知 [`mlfc666/MlfcRepo`](https://github.com/mlfc666/MlfcRepo) 立刻同步。

工作流：`.github/workflows/mlfcrepo-package.yml`（每天 04:30 CST 巡检上游最新 release，
也可在 Actions 页面手动触发）。流程与 `vscpush` / `clipocr` 的 release → 通知 MlfcRepo 一致。

本地重打一遍：

```bash
gh release download v0.3.31 -R dickwu/r2 -p 'r2_0.3.31_amd64.deb' -D /tmp/r2arch
cp packaging/arch/PKGBUILD /tmp/r2arch && cd /tmp/r2arch
sed -i "s|__SHA256__|$(sha256sum r2_0.3.31_amd64.deb | cut -d' ' -f1)|" PKGBUILD
makepkg -f --nodeps
sudo pacman -U r2-bin-0.3.31-1-x86_64.pkg.tar.zst
```

上游只提供 `amd64` 的 Linux 资产（另有 macOS arm64 的 dmg），所以本仓库只出 `x86_64`，
`aarch64` 在 MlfcRepo 的 `projects.tsv` 里标记为 `-`。
