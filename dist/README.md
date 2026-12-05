# dist

合并后的 TVBox 配置。**每个站点都经过硬校验**，不会出现"已禁用"。

| 文件 | 站点数 | 大小 | 说明 |
|---|---|---|---|
| **`best-core.json`** | 44 | 31 KB | **推荐**。被 2+ 个仓共同收录 + 全部硬校验通过 |
| `best.json` | 382 | 146 KB | 精简版。去重、剔成人/低质 + 全部硬校验通过 |
| `merged.json` | 608 | 224 KB | 完整版，未做硬校验，可能有失效站点 |

## 导入地址

```
https://raw.githubusercontent.com/zxychina/tvbox/main/dist/best-core.json
```

国内访问不稳时加代理前缀：

```
https://gh-proxy.com/https://raw.githubusercontent.com/zxychina/tvbox/main/dist/best-core.json
https://gcore.jsdelivr.net/gh/zxychina/tvbox@main/dist/best-core.json
```

## 「已禁用」是怎么回事

TVBox 加载 `type:3` 站点的完整流程：

```
1. 下载 jar                    ← 之前的校验只做到这一步
2. 校验 md5                    ← md5 不符会直接拒绝
3. DexClassLoader 加载 jar
4. 反射 com.github.catvod.spider.<去掉csp_前缀的api>   ← 类不存在就显示"已禁用"
```

旧版只验证了第 1 步（文件能下载），所以站点列表看起来正常，
实际点进去大片报"已禁用"。现在的 `best*.json` 四步全过。

## 硬校验做了什么

对每个站点逐一检查：

| 检查项 | 说明 |
|---|---|
| jar 可下载 | HTTP 200 且体积合理 |
| md5 正确 | **不符时自动修正**（上游更新了文件，配置里是旧 md5） |
| dex 可解析 | 从 `classes.dex` 提取真实类名 |
| api 类存在 | `csp_Wobg` → 查 `com.github.catvod.spider.Wobg` |
| js 型可访问 | 直接请求 js 地址确认非错误页 |
| http 型可用 | 请求接口确认返回含 `vod_id`/`vod_name` 等影片数据 |

## 剔除记录

核心版 47 → 44，剔除 3 个：

```
⚽Jrs┃球迷          js 地址返回 429
手机┃推送            csp_AweSomeGuard 类不存在于 jar
😻夸搜┃夸父          csp_PanSearchGuard 类不存在于 jar
```

精简版 403 → 382，剔除 21 个，原因见 `out/dropped.csv`。

## 一个值得说明的修复

`fan.txt` 这个 jar 影响 30+ 个站点，配置里声明 `md5;8432d174...`，
实际文件是 `5016465c...`。文件本身完好（81 个类能正常解析），
只是上游更新了而配置没同步。

一开始我按"md5 不符"把相关站点全剔了，导致精简版从 382 掉到 364。
改成**自动修正 md5** 后恢复。这是配置维护方的疏漏，不是站点失效。

## 注意

- 所有资源搜集于网络，不保证长期可用
- 站点可用性随时间和地区变化，今天能用的明天可能失效
- 仅供自用，请勿传播
