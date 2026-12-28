# ZOGLAB-Releases

ZOGLAB 产品 OTA 更新发布仓库。**公开仓库，仅存放更新包、签名更新清单与发布说明；
不包含任何产品源代码、私钥、用户数据或访问令牌。** 客户端无需 GitHub 账号或令牌
即可检查与下载更新（公开 raw 清单 + 公开 Release 资产）。

## 目录结构

```
products/
  <产品标识>/
    stable/
      update.json        # 当前正式版更新清单（Ed25519 签名，客户端唯一检测入口）
      history/           # 历史清单存档（<tag>-update.json）
    beta/                # 测试版通道（预留）
```

## 命名规则

- Release Tag：`产品名-v版本号`，例如 `VISMonitor-v1.6.4`
- 更新包资产：`产品名-v版本号-win-x64.zip`，例如 `VISMonitor-v1.6.4-win-x64.zip`
- 更新清单：`update.json`，由 `tools/publish_release.py` 自动生成并签名，禁止手工编辑

## 已注册产品

| 产品标识 | 产品名 | 渠道 |
|---|---|---|
| `zoglab.vismonitor` | VISMonitor | stable / beta |

## 版本发布流程

1. 构建产品发布目录（PyInstaller 等）。
2. 运行发布脚本（令牌经 `GITHUB_TOKEN` 环境变量或 gh 凭据提供，不落盘）：
   `python tools/publish_release.py --product <产品标识> --version <版本号> --app-dir <发布目录> --notes "<更新说明>" --private-key <离线私钥>`
3. 脚本自动完成：压缩 → SHA-256 → 签名 → 创建 Release 并上传资产 → 验证资产 → **最后**更新 `update.json` 清单。
4. 清单更新成功后客户端才可能检测到新版本；失败时重跑脚本（Release 已存在会复用）。

## 新增产品

1. 在产品源码的 `app/ota/config.py` 注册 `ProductConfig`（产品标识、产品名、重启 exe、公钥）。
2. 复制 `app/ota/` 与 `tools/publish_release.py`（或共享同一发布脚本）。
3. 首次发布前用 `--init-repo` 或手工在本仓库创建 `products/<产品标识>/stable/` 目录。

## 安全红线

- 不上传私钥、访问令牌、源代码、用户配置及历史数据。
- 客户端只内置公钥；私钥离线保管，泄露须更换密钥并重发所有产品清单。
