# cloudflare-doh（m7 DoH）运维说明

> 2026-12-02 按现行部署核对。此摊与 aiapi 一并交小号（哈曼）巡检，部署动作仍在小老弟机器上执行。

## 当前部署实况

- 仓库：freedomdb/cloudflare-doh（本文件在 ops/doh-guide.md）
- 本体：Cloudflare Worker，脚本名 `doh-race`，部署源文件 `_worker.clean.js`（在小老弟机器的 research/cloudflare-doh/ 目录）
- 对外入口：`https://m7.zetadb.top/<UUID>/race/query-dns`
- **UUID 门牌**：路径前缀是代码里的 SECRET_PREFIX 常量，无 UUID 一律 404，老地址已死。**UUID 的值不写进任何公开文档、不外传**，要查去 `_worker.js` 源码里看
- 干的活：按路径把 DoH 请求转发/竞速到上游（/google → dns.google、/google-rfc → dns.google RFC 格式、/cloudflare → CF Gateway），谁快用谁
- 客户端：小火箭最终版配置和 sing-box 的远程 DNS 都指这个带 UUID 的地址，Worker 挂了这两边的解析都会受影响

## 部署（改完代码怎么上线）

一条命令全包，在小老弟机器上跑：

```
cd ~/workspace/research/cloudflare-doh
python3 deploy.py "这次改了什么"
```

deploy.py 自动做两件事：① 把 `_worker.clean.js` PUT 到 Cloudflare 账户的 doh-race 脚本；② 把同一份代码提交回本仓库的 `_worker.js`，仓库和线上永远一致。

## 验证

- 带 UUID 的地址发一条 DoH 查询，应返回正常解析结果
- 不带 UUID 的老地址访问，应返回 404
- 小火箭里随手开个国外站，看解析和连接日志对不对

## 回滚

- 仓库 git 历史里每一版 `_worker.js` 都在（每次部署自动提交）
- 把上一版 `_worker.js` 的内容放回 `_worker.clean.js`，重跑 deploy.py 即可

## 注意事项

- **UUID 是唯一的门**：换 UUID 等于所有客户端地址失效，必须同步改小火箭和 sing-box 的配置再发布，别单独换
- **改路径映射要两头对齐**：Worker 里加/改上游路径，客户端配置里的路径也要跟着改
- **挑低峰动手**：部署即时生效，m7 是主力 DNS，工作时段别乱动
- **巡检只看不修**（哈曼的活）：定期验带 UUID 地址通不通、老地址是不是 404，异常报主号；部署和改代码不在巡检范围
- WAF 那边 zetadb.top 只有 1 条「Block scanner ASNs」在生效，与本 Worker 无关，别混着改
