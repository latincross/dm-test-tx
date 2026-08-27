# dm-test-tx — DM v8.5.7 dm-worker 构建包（schema-tracker 补丁修正版）

通过 GitHub Actions 从官方 `pingcap/tiflow v8.5.7` 源码构建 dm-worker，并应用
schema-tracker 的 MySQL 8.0 下游 `sql_mode` 修复补丁。

## 背景

DM 增量同步到 **MySQL 8.0 下游** 时，schema-tracker 初始化报错：

```
Error 1231 (42000): Variable 'sql_mode' can't be set to 'NO_AUTO_CREATE_USER'
code=44016 class=schema-tracker / code=38032
```

根因：`dm/pkg/schema/tracker.go` 的 `downstreamTracker.initDownStreamSQLModeAndParser()`
（v8.5.7 中位于约 1048 行）使用 `mysql.DefaultSQLMode` 拼接
`SET SESSION SQL_MODE = '...'` 发送给下游。该常量包含 `NO_AUTO_CREATE_USER`，
而该模式项已在 MySQL 8.0 中移除，下游直接拒绝（Error 1231）。

## 补丁内容

- 在 `dm/pkg/schema/tracker.go` 新增 `fixedSQLMode` 常量：
  `mysql.DefaultSQLMode` 去掉 `NO_AUTO_CREATE_USER`（其余项完全一致）。
- `initDownStreamSQLModeAndParser` 内 4 处 `mysql.DefaultSQLMode` 全部替换为
  `fixedSQLMode`（SET SESSION 发送、两处错误信息、解析器初始化）。
- **不改** tidb 主仓 `pkg/parser/mysql/const.go` 的 `DefaultSQLMode` 常量。

### 文件

- `patches/tracker.go.patch` — unified diff 补丁，可干净应用于官方 v8.5.7
  （`cd tiflow && git apply --check patches/tracker.go.patch`）。
- `patches/source/dm/pkg/schema/tracker.go` — 官方 v8.5.7 原文件 + 补丁后的完整文件，
  可离线直接替换。

## 构建方式

### 方式一：GitHub Actions（本仓库默认方式）

1. 推送 `main` 分支或手动触发：
   Actions 页面 → `build-dm-worker` → **Run workflow**。
2. 构建流程：
   - checkout `pingcap/tiflow v8.5.7`
   - `git apply` 应用补丁
   - 按官方 ldflags 编译 `./cmd/dm-worker`（`CGO_ENABLED=0`）
   - 打包 `dm-worker-v8.5.7-schema-tracker-fix-linux-amd64.tar.gz` 并上传 artifact
3. 构建完成后在 Actions run 的 **Artifacts** 区下载。

### 方式二：本地构建

```bash
git clone --depth 1 --branch v8.5.7 https://github.com/pingcap/tiflow.git
cd tiflow
git apply ../patches/tracker.go.patch

export RELEASE_VERSION="v8.5.7-dm-worker-schema-tracker-fix"
export GITHASH="$(git rev-parse HEAD)"
export GITBRANCH="v8.5.7"
export BUILDTS="$(date -u '+%Y-%m-%d %H:%M:%S')"
LDFLAGS="\
  -X \"github.com/pingcap/tiflow/pkg/version.ReleaseVersion=${RELEASE_VERSION}\" \
  -X \"github.com/pingcap/tiflow/pkg/version.BuildTS=${BUILDTS}\" \
  -X \"github.com/pingcap/tiflow/pkg/version.GitHash=${GITHASH}\" \
  -X \"github.com/pingcap/tiflow/pkg/version.GitBranch=${GITBRANCH}\" \
  -X \"github.com/pingcap/tidb/pkg/parser/mysql.TiDBReleaseVersion=${RELEASE_VERSION}\""
CGO_ENABLED=0 GO111MODULE=on go build -trimpath -ldflags "$LDFLAGS" -o bin/dm-worker ./cmd/dm-worker

./bin/dm-worker -V
```

## 验证

- 构建产物 `dm-worker -V` 显示版本 `v8.5.7-dm-worker-schema-tracker-fix`。
- 二进制中包含不含 `NO_AUTO_CREATE_USER` 的 SQL mode 常量字符串。
- 补丁应用后 `dm/pkg/schema/tracker.go` 中 `fixedSQLMode` 共 6 处
  （1 注释 + 1 常量定义 + 4 处使用）。
