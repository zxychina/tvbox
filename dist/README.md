# dist

合并后的 TVBox 配置。三个版本按需选一个。

| 文件 | 站点数 | 大小 | 说明 |
|---|---|---|---|
| **`best-core.json`** | 47 | 33 KB | **推荐**。只保留被 2 个以上仓库共同收录的源，全部实测可用 |
| `best.json` | 403 | 153 KB | 精简版。已去重、剔成人/低质源，但含单仓私有源 |
| `merged.json` | 606 | 224 KB | 完整版。全部原始采集结果，最杂 |

## 导入地址

```
https://raw.githubusercontent.com/zxychina/tvbox/main/dist/best-core.json
```

国内访问不稳时加代理前缀：

```
https://gh-proxy.com/https://raw.githubusercontent.com/zxychina/tvbox/main/dist/best-core.json
https://gcore.jsdelivr.net/gh/zxychina/tvbox@main/dist/best-core.json
```

## 怎么选

- **只想能用、不想折腾** → `best-core.json`
- 觉得核心版源太少，想多一些备选 → `best.json`
- 要全量自己挑 → `merged.json`

## 核心版是怎么筛出来的

`best-core.json` 的 47 个站点，判据是「被几个不同的配置仓同时收录」。
一个源如果同时被 2 个以上互不相干的仓收录，说明它长期存活、社区认可；
只出现在 1 个仓里的，大概率是那个仓的私有源或已经废弃。

实测验证：

```
核心版唯一 jar: 10  →  可用 10 / 10
核心版 http 站点: 8  →  可用 8 / 8
```

即 47 个站点背后的 18 个真实接口全部可达。

## 三个版本共同的修复

采集时已处理掉会导致「导入后大片站点失效」的问题：

- 相对路径（`./lib/drpy2.min.js`、`./list.txt`）→ 绝对 URL
- 站点 `key` 重名 → 自动加后缀，避免客户端互相覆盖
- 原作者本机代理（`socks5://127.0.0.1:10172`）→ 删除
- 作者本机文件服务（`127.0.0.1:9978`）→ 删除
- `ext` 内嵌相对路径（含嵌套对象/数组）→ 递归绝对化

## 注意

- 所有资源搜集于网络，不保证长期可用
- jar 型站点的内部逻辑无法静态验证，只能验证 jar 完整性与 md5
- http 接口型站点是真实请求验证过的
- 仅供自用，请勿传播
