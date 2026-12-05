# dist

合并后的 TVBox 配置，可直接导入。

| 文件 | 说明 |
|---|---|
| `merged.json` | 最新版，始终指向最近一次采集结果 |
| `merged-YYYYMMDD.json` | 按日期留的快照，便于回滚对比 |

## 导入地址

raw 地址（需能访问 GitHub）：

```
https://raw.githubusercontent.com/zxychina/tvbox/main/dist/merged.json
```

国内访问不稳时用代理前缀，例如：

```
https://gh-proxy.com/https://raw.githubusercontent.com/zxychina/tvbox/main/dist/merged.json
https://raw.githubusercontent.com/zxychina/tvbox/main/dist/merged.json
```

## 本地使用（不走网络）

如果只在局域网内用，可在本机跑一个静态服务：

```bat
cd /d D:\deepseekHARNESS\tvbox
python -m http.server 8080 --bind 0.0.0.0 --directory out
```

然后在 TVBox 里填 `http://本机局域网IP:8080/merged.json`。
手机/电视需与电脑在同一 WiFi。

## 内容说明

- `sites`：点播站点，已做去重与存活校验
- `lives`：直播源
- `parses`：解析接口
- `spider`：兜底 jar

合并时已把相对路径（`./lib/xxx.js`、`./list.txt`）全部转为绝对地址，
并移除了原作者本机的代理配置（`127.0.0.1`），因此脱离原始配置也能独立使用。

## 注意

- 所有资源搜集于网络，不保证可用性
- 源站随时可能失效，`alive` 状态会随时间和地区变化
- 仅供自用，请勿传播
