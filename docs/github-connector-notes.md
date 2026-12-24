# GitHub 连接器权限与操作说明

记录日期：2026-12-24  
账号：`Liao1969`  
仓库：`Liao1969/wb-demo`（Public）

## 一、连接器状态

- 连接器：`github@workbuddy-connector-plugins-official`
- 状态：`connected`、`bound: true`、`enabled: true`
- 认证账号：`Liao1969`（ID `357300763`）

## 二、权限边界（实测）

| 操作 | 结果 |
| --- | --- |
| 读取账号信息 | 通过 |
| 读取公开仓库列表、分支、文件内容 | 通过 |
| 创建仓库（create_repository） | `403 Resource not accessible by integration` |
| 写入文件（create_or_update_file） | `403 Resource not accessible by integration` |

结论：当前集成仅具备读权限，不具备建仓与写文件权限；重新授权账号不能改变集成安装权限。

## 三、可行写入路径

1. 在 GitHub 网页端手动创建或编辑文件（适用于无集成写权限时）；
2. 通过已登录的浏览器页面代为完成网页端操作；
3. 为集成补授 Contents 写权限，或使用含 `public_repo` 权限的 Classic PAT。

## 四、注意事项

- 细粒度个人访问令牌（fine-grained PAT）不支持创建仓库；
- 网页端偶发「存储库创建失败」提示可能为前端误报，应以仓库列表与接口核验为准；
- 凭据与令牌类文件由 `.gitignore` 排除，禁止提交。
