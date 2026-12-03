# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-03 07:57:46 |
| 运行耗时 | 281.6s |
| 订阅源总数 | 110 |
| 健康订阅源 | 88 |
| 原始节点 | 98604 |
| 去重后节点 | 35628 |
| TCP 可达 | 3000 |
| 真实可用 | 134 |
| Verified 输出 | 16 |
| Global 输出 | 135 |
| All 输出 | 35628 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.7 |
| geo | 1.6 |
| tcp | 93.1 |
| probe | 94.3 |
| real_test | 42.2 |
| china_check | 23.3 |
| generate | 18.3 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 57519 |
| vmess | 21359 |
| shadowsocks | 10647 |
| trojan | 6320 |
| hysteria2 | 2300 |
| http | 158 |
| shadowsocksr | 145 |
| socks | 70 |
| anytls | 38 |
| hysteria | 33 |
| tuic | 15 |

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
| 89.74 | shadowsocks | 315.4 | 2.0 | 20.48 | 14.92 | 9.81 | 13.71 | 20.0 | dragon | 37.19.198.236 |
| 89.4 | shadowsocks | 346.2 | 1.2 | 19.76 | 14.95 | 10.0 | 13.71 | 20.0 | dragon | 38.99.82.34 |
| 89.04 | shadowsocks | 337.2 | 1.5 | 19.97 | 14.94 | 5.18 | 13.71 | 20.0 | dragon | 216.106.178.169 |
| 88.82 | shadowsocks | 349.0 | 7.1 | 19.7 | 14.73 | 5.18 | 13.71 | 20.0 | dragon | 38.128.66.32 |
| 88.04 | shadowsocks | 304.3 | 3.7 | 20.73 | 14.86 | 10.0 | 13.71 | 20.0 | dragon | 45.207.207.25 |
| 87.87 | shadowsocks | 321.9 | 0.8 | 20.33 | 14.97 | 5.18 | 13.71 | 20.0 | dragon | 67.220.73.178 |
| 87.58 | shadowsocks | 366.2 | 4.1 | 19.3 | 14.85 | 5.15 | 13.71 | 20.0 | dragon | 67.220.73.247 |
| 87.54 | shadowsocks | 298.0 | 0.0 | 20.88 | 15.0 | 6.64 | 13.71 | 20.0 | dragon | 149.22.95.183 |
| 87.47 | shadowsocks | 435.0 | 0.6 | 17.71 | 14.98 | 10.0 | 13.71 | 20.0 | dragon | 134.195.198.163 |
| 87.08 | shadowsocks | 300.2 | 2.4 | 20.83 | 14.91 | 5.06 | 13.71 | 20.0 | dragon | 38.121.43.231 |
| 86.77 | shadowsocks | 303.7 | 0.7 | 20.75 | 14.97 | 5.05 | 13.71 | 20.0 | dragon | 38.22.17.129 |
| 85.55 | shadowsocks | 316.8 | 0.6 | 20.45 | 14.98 | 5.05 | 13.71 | 20.0 | dragon | 185.215.132.9 |
| 85.28 | shadowsocks | 364.6 | 0.5 | 19.34 | 14.98 | 5.04 | 13.71 | 20.0 | dragon | 38.121.43.18 |
| 85.22 | shadowsocks | 333.9 | 0.1 | 20.05 | 15.0 | 4.67 | 13.71 | 20.0 | dragon | 172.111.38.72 |
| 84.62 | shadowsocks | 355.7 | 1.4 | 19.54 | 14.95 | 4.87 | 13.71 | 20.0 | dragon | 138.197.89.234 |
| 83.37 | shadowsocks | 297.7 | 0.2 | 20.89 | 14.99 | 6.82 | 13.71 | 20.0 | dragon | 38.143.66.146 |
| 83.13 | shadowsocks | 422.4 | 0.2 | 18.0 | 14.99 | 6.74 | 13.71 | 20.0 | dragon | 51.222.136.236 |
| 83.12 | hysteria2 | 296.8 | 26.5 | 20.91 | 14.01 | 0.0 | 12.35 | 17.36 | mheidari-all | 66.94.121.46 |
| 82.85 | shadowsocks | 442.4 | 3.8 | 17.54 | 14.86 | 9.81 | 13.71 | 20.0 | dragon | 149.40.57.133 |
| 82.07 | hysteria2 | 318.0 | 10.7 | 20.42 | 14.6 | 0.0 | 12.35 | 17.36 | mheidari-all | 206.189.229.48 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon2 | 0.962 | 0.906 | 32 | 9976 | prefer |
| mheidari-all | 0.88 | 0.826 | 23 | 14961 | prefer |
| dragon3 | 0.859 | 1.0 | 17 | 100 | prefer |
| dragon | 0.739 | 0.662 | 80 | 10000 | prefer |
| Surfboard-tg-mixed | 0.72 | 0.8 | 15 | 8004 | prefer |
| ermaozi | 0.604 | 1.0 | 9 | 506 | observe |
| xiaoji235-airport-v2ray-all | 0.335 | 1.0 | 1 | 6752 | observe |
| ermaozi-get_subscribe | 0.272 | 1.0 | 1 | 427 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4718 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11781 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5494 | observe |
| barry-far-vless | 0.255 | None | 0 | 5767 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4461 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 26 |
| geo | ClientOSError | - | 4 |
| cn-block | ClientOSError | - | 3 |
| 204 | ClientOSError | - | 1 |
| cn-block | ProxyError | - | 1 |
| speed | TimeoutError | - | 1 |
| speed | ClientOSError | - | 1 |
| 204 | TimeoutError | - | 1 |
| geo | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | True | 16 | 7 | 0.5 |
| global | False | 257 | 135 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
