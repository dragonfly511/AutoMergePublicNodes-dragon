# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-06 07:55:20 |
| 运行耗时 | 226.7s |
| 订阅源总数 | 110 |
| 健康订阅源 | 89 |
| 原始节点 | 99063 |
| 去重后节点 | 34128 |
| TCP 可达 | 3000 |
| 真实可用 | 100 |
| Verified 输出 | 29 |
| Global 输出 | 300 |
| All 输出 | 34128 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 6.6 |
| geo | 1.6 |
| tcp | 89.7 |
| probe | 74.1 |
| real_test | 22.9 |
| china_check | 18.7 |
| write_verified | 0.0 |
| generate | 13.2 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56085 |
| vmess | 21910 |
| shadowsocks | 11022 |
| trojan | 7438 |
| hysteria2 | 2070 |
| http | 185 |
| shadowsocksr | 170 |
| socks | 86 |
| anytls | 39 |
| hysteria | 33 |
| tuic | 25 |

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
| 93.33 | shadowsocks | 209.7 | 1.4 | 22.92 | 14.95 | 10.0 | 11.08 | 18.38 | dragon | 173.244.56.9 |
| 93.26 | shadowsocks | 193.0 | 0.3 | 23.31 | 14.99 | 10.0 | 11.08 | 18.38 | dragon | 95.215.201.18 |
| 93.19 | shadowsocks | 217.6 | 0.3 | 22.74 | 14.99 | 10.0 | 11.08 | 18.38 | dragon | 173.244.56.6 |
| 92.72 | shadowsocks | 220.4 | 11.2 | 22.68 | 14.58 | 10.0 | 11.08 | 18.38 | dragon | 108.181.9.202 |
| 91.13 | shadowsocks | 265.6 | 7.3 | 21.63 | 14.73 | 10.0 | 11.08 | 18.38 | dragon | 137.184.89.151 |
| 90.59 | shadowsocks | 305.3 | 2.0 | 20.71 | 14.92 | 10.0 | 11.08 | 18.38 | dragon | 23.150.152.38 |
| 90.32 | shadowsocks | 312.5 | 4.8 | 20.54 | 14.82 | 10.0 | 11.08 | 18.38 | dragon | 169.197.142.68 |
| 89.68 | hysteria2 | 287.5 | 11.0 | 21.12 | 14.59 | 4.79 | 11.9 | 18.38 | dragon | 172.87.24.53 |
| 88.47 | trojan | 306.9 | 2.0 | 20.67 | 14.92 | 10.0 | 12.5 | 18.38 | dragon | 66.212.28.12 |
| 86.69 | shadowsocks | 300.7 | 2.0 | 20.82 | 14.93 | 9.97 | 11.08 | 18.38 | dragon | 67.220.73.178 |
| 85.96 | trojan | 246.8 | 4.3 | 22.06 | 14.84 | 5.02 | 12.5 | 18.38 | dragon | 141.98.41.29 |
| 85.12 | shadowsocks | 359.7 | 1.8 | 19.45 | 14.93 | 9.96 | 11.08 | 18.38 | dragon | 216.106.178.169 |
| 84.97 | shadowsocks | 360.2 | 0.8 | 19.44 | 14.97 | 9.89 | 11.08 | 18.38 | dragon | 172.111.38.72 |
| 84.93 | shadowsocks | 349.0 | 0.5 | 19.7 | 14.98 | 9.86 | 11.08 | 18.38 | dragon | 185.230.230.18 |
| 84.85 | shadowsocks | 358.0 | 0.4 | 19.49 | 14.98 | 9.86 | 11.08 | 18.38 | dragon | 45.86.51.18 |
| 84.76 | trojan | 252.3 | 3.6 | 21.94 | 14.86 | 5.0 | 12.5 | 18.38 | dragon | 141.98.41.80 |
| 84.46 | shadowsocks | 391.0 | 2.2 | 18.73 | 14.92 | 9.98 | 11.08 | 18.38 | dragon | 38.128.66.32 |
| 84.34 | shadowsocks | 395.8 | 1.3 | 18.61 | 14.95 | 9.98 | 11.08 | 18.38 | dragon | 38.64.138.135 |
| 84.08 | shadowsocks | 407.9 | 1.1 | 18.34 | 14.96 | 10.0 | 11.08 | 18.38 | dragon | 38.22.17.129 |
| 83.71 | shadowsocks | 442.3 | 0.1 | 17.54 | 15.0 | 9.94 | 11.08 | 18.38 | dragon | 67.220.73.247 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.922 | 0.849 | 93 | 10000 | prefer |
| dragon2 | 0.622 | 0.667 | 15 | 10000 | observe |
| ermaozi | 0.459 | 1.0 | 5 | 501 | observe |
| mheidari-all | 0.446 | 0.8 | 5 | 14828 | observe |
| ermaozi-get_subscribe | 0.328 | 1.0 | 2 | 431 | observe |
| dragon3 | 0.315 | 1.0 | 2 | 100 | observe |
| tg-oneclickvpnkeys | 0.315 | 1.0 | 2 | 93 | observe |
| Surfboard-tg-mixed | 0.287 | 0.5 | 2 | 8311 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4657 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3999 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11948 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5438 | observe |
| barry-far-vless | 0.255 | None | 0 | 5652 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4449 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 14 |
| speed | ClientOSError | - | 3 |
| 204 | ProxyError | - | 1 |
| geo | ClientOSError | - | 1 |
| speed | ProxyError | - | 1 |
| speed | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 30 | 29 | - |
| global | True | 300 | 100 | 0.5 |

---

此文件由 `core.report.write_health_report()` 自动生成。
