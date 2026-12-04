# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-04 08:09:20 |
| 运行耗时 | 306.4s |
| 订阅源总数 | 110 |
| 健康订阅源 | 87 |
| 原始节点 | 98184 |
| 去重后节点 | 34039 |
| TCP 可达 | 3000 |
| 真实可用 | 292 |
| Verified 输出 | 12 |
| Global 输出 | 297 |
| All 输出 | 34039 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 6.8 |
| geo | 1.2 |
| tcp | 88.5 |
| probe | 84.9 |
| real_test | 75.4 |
| china_check | 35.6 |
| write_verified | 0.0 |
| generate | 14.0 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 55795 |
| vmess | 21650 |
| shadowsocks | 10815 |
| trojan | 6700 |
| hysteria2 | 2712 |
| http | 175 |
| shadowsocksr | 171 |
| socks | 63 |
| anytls | 45 |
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
| 89.11 | hysteria2 | 299.3 | 45.9 | 20.85 | 13.28 | 9.93 | 11.54 | 14.78 | dragon | 172.87.24.53 |
| 87.31 | shadowsocks | 262.6 | 5.6 | 21.7 | 14.79 | 7.96 | 12.67 | 14.78 | dragon | 137.184.89.151 |
| 86.25 | hysteria2 | 349.5 | 19.6 | 19.69 | 14.27 | 9.84 | 11.54 | 14.78 | dragon | 23.94.78.254 |
| 86.07 | shadowsocks | 251.6 | 2.0 | 21.95 | 14.93 | 7.56 | 12.67 | 14.78 | dragon | 23.150.152.38 |
| 84.96 | shadowsocks | 259.8 | 0.3 | 21.76 | 14.99 | 7.71 | 12.67 | 14.78 | dragon | 108.181.9.202 |
| 84.13 | shadowsocks | 286.5 | 1.3 | 21.15 | 14.95 | 8.08 | 12.67 | 14.78 | dragon | 38.143.66.146 |
| 83.9 | shadowsocks | 271.2 | 0.7 | 21.5 | 14.97 | 7.52 | 12.67 | 14.78 | dragon | 95.215.201.18 |
| 83.61 | shadowsocks | 277.7 | 2.4 | 21.35 | 14.91 | 7.49 | 12.67 | 14.78 | dragon | 173.244.56.9 |
| 81.86 | shadowsocks | 322.5 | 1.8 | 20.31 | 14.93 | 7.7 | 12.67 | 14.78 | dragon | 216.106.178.169 |
| 81.48 | hysteria2 | 571.1 | 90.8 | 14.56 | 11.6 | 10.0 | 11.54 | 14.78 | dragon | 66.94.121.46 |
| 81.15 | shadowsocks | 538.3 | 0.7 | 15.32 | 14.97 | 7.94 | 12.67 | 14.78 | dragon | 169.197.142.68 |
| 79.78 | shadowsocks | 356.6 | 1.0 | 19.52 | 14.96 | 8.06 | 12.67 | 14.78 | dragon | 108.181.88.2 |
| 79.75 | shadowsocks | 400.4 | 0.7 | 18.51 | 14.97 | 7.77 | 12.67 | 14.78 | dragon | 38.128.66.32 |
| 79.67 | shadowsocks | 315.9 | 0.5 | 20.46 | 14.98 | 7.49 | 12.67 | 14.78 | dragon | 173.244.56.6 |
| 79.65 | shadowsocks | 269.4 | 3.6 | 21.54 | 14.86 | 9.27 | 12.67 | 14.78 | dragon | 8.216.8.84 |
| 79.33 | shadowsocks | 364.4 | 1.7 | 19.34 | 14.94 | 7.83 | 12.67 | 14.78 | dragon | 185.230.230.18 |
| 79.32 | shadowsocks | 416.8 | 0.1 | 18.13 | 15.0 | 7.72 | 12.67 | 14.78 | dragon | 67.220.73.247 |
| 79.21 | shadowsocks | 357.9 | 3.4 | 19.49 | 14.87 | 7.3 | 12.67 | 14.78 | dragon | 185.215.132.18 |
| 79.19 | shadowsocks | 370.0 | 21.3 | 19.21 | 14.2 | 7.97 | 12.67 | 14.78 | dragon | 45.86.51.18 |
| 79.18 | shadowsocks | 388.8 | 0.6 | 18.78 | 14.98 | 8.07 | 12.67 | 14.78 | dragon | 108.181.133.138 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.93 | 0.853 | 231 | 10000 | prefer |
| dragon2 | 0.69 | 0.613 | 80 | 10000 | observe |
| mheidari-all | 0.586 | 0.506 | 83 | 14788 | observe |
| ermaozi | 0.418 | 1.0 | 4 | 460 | observe |
| xiaoji235-airport-v2ray-all | 0.335 | 1.0 | 1 | 6752 | observe |
| dragon3 | 0.273 | 0.667 | 3 | 100 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4685 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11986 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8051 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5477 | observe |
| barry-far-vless | 0.255 | None | 0 | 5695 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4457 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.243 | None | 0 | 1705 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 76 |
| speed | TimeoutError | - | 8 |
| 204 | ClientOSError | - | 6 |
| cn-block | ClientOSError | - | 5 |
| 204 | TimeoutError | - | 3 |
| geo | ClientOSError | - | 2 |
| cn-block | ProxyError | - | 2 |
| geo | TimeoutError | - | 2 |
| 204 | ProxyError | - | 2 |
| cn-block | TimeoutError | - | 2 |
| speed | ClientOSError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 16 | 12 | - |
| global | False | 135 | 297 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
