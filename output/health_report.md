# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-07 08:41:56 |
| 运行耗时 | 270.7s |
| 订阅源总数 | 110 |
| 健康订阅源 | 88 |
| 原始节点 | 99706 |
| 去重后节点 | 33624 |
| TCP 可达 | 3000 |
| 真实可用 | 271 |
| Verified 输出 | 13 |
| Global 输出 | 273 |
| All 输出 | 33624 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 7.4 |
| geo | 1.7 |
| tcp | 89.6 |
| probe | 87.2 |
| real_test | 50.7 |
| china_check | 19.7 |
| write_verified | 0.0 |
| generate | 14.5 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56256 |
| vmess | 22585 |
| shadowsocks | 11315 |
| trojan | 6707 |
| hysteria2 | 2286 |
| http | 177 |
| shadowsocksr | 172 |
| socks | 84 |
| anytls | 61 |
| hysteria | 33 |
| tuic | 30 |

## 评分权重

| 因子 | 权重 |
| --- | --- |
| latency | 25.0 |
| jitter | 15.0 |
| tcp | 10.0 |
| speed | 10.0 |
| fingerprint_resistance | 5.0 |
| protocol_history | 15.0 |
| source_history | 20.0 |

## Top 节点评分

| 评分 | 协议 | 延迟(ms) | 抖动(ms) | 延迟分 | 抖动分 | TCP分 | 协议历史分 | 来源历史分 | 来源 | 服务器 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 83.57 | shadowsocks | 241.9 | 3.4 | 22.18 | 14.87 | 2.97 | 11.07 | 16.98 | dragon | 172.111.38.72 |
| 82.88 | shadowsocks | 282.1 | 1.1 | 21.25 | 14.96 | 2.62 | 11.07 | 16.98 | dragon | 38.99.82.34 |
| 82.86 | shadowsocks | 260.2 | 20.3 | 21.75 | 14.24 | 3.32 | 11.07 | 16.98 | dragon | 193.151.163.18 |
| 82.47 | shadowsocks | 285.6 | 1.9 | 21.17 | 14.93 | 2.82 | 11.07 | 16.98 | dragon | 193.151.160.9 |
| 82.35 | shadowsocks | 260.9 | 8.0 | 21.74 | 14.7 | 2.36 | 11.07 | 16.98 | dragon | 45.86.51.18 |
| 82.21 | shadowsocks | 291.6 | 0.9 | 21.03 | 14.97 | 2.75 | 11.07 | 16.98 | dragon | 193.151.160.18 |
| 82.15 | shadowsocks | 289.6 | 5.4 | 21.08 | 14.8 | 2.72 | 11.07 | 16.98 | dragon | 38.91.107.57 |
| 82.13 | shadowsocks | 290.5 | 0.6 | 21.05 | 14.98 | 2.87 | 11.07 | 16.98 | dragon | 169.197.140.247 |
| 81.74 | shadowsocks | 339.5 | 16.9 | 19.92 | 14.37 | 3.9 | 11.07 | 16.98 | dragon | 38.91.100.39 |
| 81.71 | shadowsocks | 287.4 | 20.9 | 21.13 | 14.22 | 2.31 | 11.07 | 16.98 | dragon | 108.181.133.138 |
| 81.68 | shadowsocks | 263.6 | 22.4 | 21.68 | 14.16 | 2.29 | 11.07 | 16.98 | dragon | 185.230.230.18 |
| 81.52 | shadowsocks | 289.6 | 4.7 | 21.07 | 14.83 | 2.73 | 11.07 | 16.98 | dragon | 67.220.73.247 |
| 80.72 | shadowsocks | 344.4 | 15.8 | 19.81 | 14.41 | 2.95 | 11.07 | 16.98 | dragon | 149.40.57.134 |
| 80.12 | shadowsocks | 278.2 | 56.6 | 21.34 | 12.88 | 2.35 | 11.07 | 16.98 | dragon | 138.197.89.234 |
| 80.02 | shadowsocks | 329.0 | 5.7 | 20.16 | 14.78 | 2.53 | 11.07 | 16.98 | dragon | 15.235.121.109 |
| 80.0 | shadowsocks | 388.9 | 1.7 | 18.78 | 14.94 | 2.73 | 11.07 | 16.98 | dragon | 38.91.107.19 |
| 79.95 | shadowsocks | 341.0 | 2.0 | 19.88 | 14.92 | 2.66 | 11.07 | 16.98 | dragon | 38.64.138.135 |
| 79.82 | shadowsocks | 314.1 | 7.7 | 20.51 | 14.71 | 6.72 | 11.07 | 16.98 | dragon | 137.184.89.151 |
| 79.48 | shadowsocks | 365.0 | 0.9 | 19.33 | 14.96 | 2.95 | 11.07 | 16.98 | dragon | 162.251.62.31 |
| 79.27 | shadowsocks | 354.1 | 1.6 | 19.58 | 14.94 | 2.72 | 11.07 | 16.98 | dragon | 66.163.125.120 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.886 | 0.807 | 322 | 10000 | prefer |
| dragon2 | 0.474 | 0.6 | 10 | 10000 | observe |
| ermaozi | 0.458 | 1.0 | 5 | 475 | observe |
| dragon3 | 0.404 | 1.0 | 4 | 100 | observe |
| mheidari-all | 0.335 | 1.0 | 1 | 15217 | observe |
| tg-oneclickvpnkeys | 0.259 | 1.0 | 1 | 103 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4731 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3997 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12176 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8516 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5418 | observe |
| barry-far-vless | 0.255 | None | 0 | 5629 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4473 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 48 |
| speed | TimeoutError | - | 4 |
| speed | ClientOSError | - | 2 |
| 204 | TimeoutError | - | 2 |
| 204 | ClientOSError | - | 2 |
| geo | ClientOSError | - | 2 |
| cn-block | ClientOSError | - | 1 |
| cn-block | TimeoutError | - | 1 |
| geo | TimeoutError | - | 1 |
| 204 | ProxyError | - | 1 |
| speed | status | 403 | 1 |
| speed | ProxyError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 19 | 13 | - |
| global | False | 219 | 273 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
