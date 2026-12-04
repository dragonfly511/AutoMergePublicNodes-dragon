# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-04 21:05:19 |
| 运行耗时 | 275.0s |
| 订阅源总数 | 110 |
| 健康订阅源 | 89 |
| 原始节点 | 98395 |
| 去重后节点 | 34146 |
| TCP 可达 | 3000 |
| 真实可用 | 278 |
| Verified 输出 | 23 |
| Global 输出 | 279 |
| All 输出 | 34146 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 7.2 |
| geo | 1.6 |
| tcp | 87.3 |
| probe | 86.3 |
| real_test | 58.4 |
| china_check | 20.0 |
| write_verified | 0.0 |
| generate | 14.1 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56050 |
| vmess | 21845 |
| shadowsocks | 10857 |
| trojan | 6669 |
| hysteria2 | 2564 |
| shadowsocksr | 164 |
| http | 108 |
| socks | 51 |
| anytls | 35 |
| tuic | 29 |
| hysteria | 23 |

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
| 89.68 | shadowsocks | 248.7 | 1.1 | 22.02 | 14.96 | 6.84 | 11.81 | 18.6 | dragon | 38.128.66.32 |
| 88.5 | vless | 286.2 | 0.7 | 21.15 | 14.97 | 9.66 | 8.19 | 18.6 | dragon | 67.209.184.133 |
| 88.43 | shadowsocks | 301.4 | 1.2 | 20.8 | 14.96 | 6.76 | 11.81 | 18.6 | dragon | 185.230.230.18 |
| 87.69 | vless | 429.6 | 1.4 | 17.83 | 14.95 | 9.83 | 8.19 | 18.6 | dragon | 185.95.231.156 |
| 86.57 | shadowsocks | 320.3 | 8.2 | 20.36 | 14.69 | 6.38 | 11.81 | 18.6 | dragon | 216.106.178.169 |
| 86.4 | shadowsocks | 290.0 | 0.6 | 21.06 | 14.98 | 6.96 | 11.81 | 18.6 | dragon | 45.86.51.18 |
| 86.05 | shadowsocks | 305.4 | 2.0 | 20.71 | 14.93 | 6.82 | 11.81 | 18.6 | dragon | 172.111.38.72 |
| 86.04 | shadowsocks | 338.0 | 3.4 | 19.95 | 14.87 | 7.38 | 11.81 | 18.6 | dragon | 200.102.179.179 |
| 86.02 | vless | 286.9 | 10.7 | 21.14 | 14.6 | 9.95 | 8.19 | 18.6 | dragon | 69.48.201.136 |
| 85.87 | shadowsocks | 297.0 | 0.8 | 20.9 | 14.97 | 7.32 | 11.81 | 18.6 | dragon | 95.215.201.18 |
| 85.8 | shadowsocks | 306.3 | 2.2 | 20.69 | 14.92 | 7.24 | 11.81 | 18.6 | dragon | 108.181.88.2 |
| 85.61 | shadowsocks | 302.8 | 2.4 | 20.77 | 14.91 | 7.23 | 11.81 | 18.6 | dragon | 173.244.56.9 |
| 85.61 | shadowsocks | 328.5 | 0.4 | 20.17 | 14.99 | 7.17 | 11.81 | 18.6 | dragon | 108.181.133.138 |
| 85.45 | shadowsocks | 325.4 | 1.9 | 20.24 | 14.93 | 7.27 | 11.81 | 18.6 | dragon | 38.121.43.231 |
| 85.38 | vless | 427.2 | 0.9 | 17.89 | 14.97 | 9.82 | 8.19 | 18.6 | dragon | 169.40.42.229 |
| 85.34 | vless | 385.9 | 2.0 | 18.85 | 14.93 | 9.81 | 8.19 | 18.6 | dragon | 169.40.42.74 |
| 85.16 | shadowsocks | 350.9 | 0.3 | 19.65 | 14.99 | 7.25 | 11.81 | 18.6 | dragon | 167.88.63.99 |
| 85.12 | shadowsocks | 328.2 | 1.2 | 20.18 | 14.95 | 7.26 | 11.81 | 18.6 | dragon | 38.91.107.57 |
| 84.96 | shadowsocks | 321.4 | 0.5 | 20.34 | 14.98 | 6.43 | 11.81 | 18.6 | dragon | 67.220.73.178 |
| 84.91 | shadowsocks | 342.2 | 1.6 | 19.86 | 14.94 | 6.73 | 11.81 | 18.6 | dragon | 38.99.82.34 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.941 | 0.863 | 300 | 10000 | prefer |
| dragon2 | 0.633 | 0.714 | 14 | 10000 | observe |
| dragon3 | 0.362 | 1.0 | 3 | 100 | observe |
| xiaoji235-airport-v2ray-all | 0.335 | 1.0 | 1 | 6752 | observe |
| ermaozi-get_subscribe | 0.324 | 1.0 | 2 | 326 | observe |
| mheidari-all | 0.32 | 0.5 | 4 | 14595 | observe |
| tg-proxy_mtm | 0.266 | 1.0 | 1 | 283 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4685 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11978 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8051 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5477 | observe |
| barry-far-vless | 0.255 | None | 0 | 5685 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4437 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 37 |
| 204 | TimeoutError | - | 3 |
| 204 | ClientOSError | - | 2 |
| 204 | ProxyError | - | 2 |
| cn-block | ClientOSError | - | 1 |
| speed | ClientOSError | - | 1 |
| speed | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 12 | 23 | - |
| global | False | 297 | 279 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
