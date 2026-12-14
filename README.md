# HKC 电脑安全中心 · 更新源

这个仓库只存放 HKC 的更新清单，程序里的「检查更新」就是读这里的 `hkc-version.json`。

## 清单格式

```json
{
  "version": "1.0.0Beta",
  "db": "1.0.0.0",
  "db_date": "2026-12-14"
}
```

- `version`：程序版本，和 HKC 内置的版本号逐字比对，不一样就提示有新版本。
- `db`：病毒库版本，规则同上。

## 怎么发布新版本

改完 `hkc-version.json` 提交到 `main` 就行，客户端下一次点「检查更新」就能看到。国内直连 GitHub 不稳定，客户端会依次尝试 gh-proxy.com、ghproxy.net、fastly.jsdelivr.net 三个镜像。

## 和安心查杀的关系

原理相同（同样是读仓库里的版本清单），但用的是独立的仓库，互不影响。云查杀的哈希库仍然共用 `wkejdjrjrre111/anxin-scan-update`。
