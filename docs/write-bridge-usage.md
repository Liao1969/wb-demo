# GitHub 代写桥接工具使用说明

启用日期：2026-12-24  
适用仓库：`Liao1969/wb-demo`（Public，`main`）

## 一、启用背景

WorkBuddy GitHub 连接器为只读：账号、分支与文件读取正常，建仓与写文件均返回 `403 Resource not accessible by integration`。本仓库的 README、`.gitignore` 及权限说明均由已登录 GitHub 网页端提交。为此启用项目级技能工具 `github-write-bridge`，把「探测 → 预检 → 路由 → 写入 → 回读校验」固化为自动闭环。

## 二、使用方式

```bash
PY="D:/龙虾文档/2026-12-23-19-49-45/.workbuddy/skills/github-write-bridge/scripts/github_write_bridge.py"
python "$PY" auto --owner Liao1969 --repo wb-demo --path <文件路径> --content-file <D盘源文件>
```

- 检测到 `GITHUB_TOKEN`（Classic PAT，仅勾 `public_repo`）时：直接写入并强制回读校验，返回 `AUTO_VERIFIED`；
- 无令牌时：返回 `AUTO_BUNDLE_READY`（退出码 7），生成逐字节一致的粘贴包，由已登录 GitHub 网页端提交，再以 `verify --expect-sha256` 验收；
- 交互式应用：`app/index.html`，令牌仅驻留内存，不落盘、不写 localStorage。

## 三、安全与异常处理

- 路径闸门拒绝绝对路径、`..`、`.git/`、`.env`、`*.pem`、`*_token.txt`、`weiyun_token.txt`，单文件上限 1 MB；
- 内容一致时返回 `AUTO_NOOP`，不产生空提交；遇 409 冲突自动刷新 SHA 重试一次；
- 写入后回读不一致标记 `AUTO_VERIFY_FAILED`，需人工复核；
- 网页端偶发「存储库创建失败」提示以 API 回读为唯一验收依据。

## 四、权限边界

本工具不创建仓库、不修改集成权限、不落盘凭据。若需由连接器直接写入，仍须补授 Contents 写权限或提供含 `public_repo` 的 Classic PAT。
