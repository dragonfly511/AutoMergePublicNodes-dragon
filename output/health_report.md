# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-11-29 07:48:41 |
| 运行耗时 | 273.4s |
| 订阅源总数 | 110 |
| 健康订阅源 | 89 |
| 原始节点 | 97944 |
| 去重后节点 | 33250 |
| TCP 可达 | 3000 |
| 真实可用 | 220 |
| Verified 输出 | 15 |
| Global 输出 | 224 |
| All 输出 | 33250 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.6 |
| geo | 1.6 |
| tcp | 83.3 |
| probe | 93.7 |
| real_test | 49.7 |
| china_check | 19.2 |
| write_verified | 0.0 |
| generate | 17.3 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56964 |
| vmess | 20157 |
| shadowsocks | 10758 |
| trojan | 7698 |
| hysteria2 | 1888 |
| shadowsocksr | 150 |
| http | 131 |
| socks | 100 |
| anytls | 47 |
| hysteria | 33 |
| tuic | 18 |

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
| 87.2 | vless | 212.3 | 2.6 | 22.86 | 14.9 | 10.0 | 7.24 | 17.2 | dragon | 172.233.139.98 |
| 86.75 | hysteria2 | 196.3 | 2.1 | 23.23 | 14.92 | 0.0 | 12.5 | 17.2 | dragon | 172.87.24.53 |
| 83.0 | shadowsocks | 217.5 | 2.5 | 22.74 | 14.91 | 0.0 | 12.15 | 17.2 | dragon | 173.244.56.6 |
| 82.7 | shadowsocks | 229.2 | 3.1 | 22.47 | 14.88 | 0.0 | 12.15 | 17.2 | dragon | 173.244.56.9 |
| 81.67 | hysteria2 | 205.2 | 1.6 | 23.03 | 14.94 | 0.0 | 12.5 | 17.2 | dragon | 23.94.78.254 |
| 81.66 | shadowsocks | 251.4 | 3.9 | 21.96 | 14.85 | 0.0 | 12.15 | 17.2 | dragon | 23.150.152.38 |
| 81.61 | shadowsocks | 250.6 | 5.9 | 21.98 | 14.78 | 0.0 | 12.15 | 17.2 | dragon | 137.184.89.151 |
| 81.18 | hysteria2 | 311.3 | 2.0 | 20.57 | 14.93 | 0.0 | 12.5 | 17.2 | dragon | 206.189.229.48 |
| 79.57 | shadowsocks | 267.8 | 1.4 | 21.58 | 14.95 | 0.0 | 12.15 | 17.2 | dragon | 108.181.88.2 |
| 78.69 | shadowsocks | 191.4 | 0.1 | 23.35 | 14.99 | 0.0 | 12.15 | 17.2 | dragon | 108.181.9.202 |
| 78.33 | hysteria2 | 485.8 | 17.6 | 16.53 | 14.34 | 6.04 | 12.5 | 17.2 | dragon | 62.210.124.146 |
| 77.92 | shadowsocks | 291.3 | 0.2 | 21.03 | 14.99 | 0.0 | 12.15 | 17.2 | dragon | 156.146.38.169 |
| 77.89 | shadowsocks | 270.9 | 0.5 | 21.51 | 14.98 | 0.0 | 12.15 | 17.2 | dragon | 149.22.95.183 |
| 76.43 | shadowsocks | 311.1 | 0.3 | 20.58 | 14.99 | 0.0 | 12.15 | 17.2 | dragon | 38.128.66.32 |
| 76.32 | shadowsocks | 494.6 | 2.6 | 16.33 | 14.9 | 7.48 | 12.15 | 17.2 | dragon | 47.91.74.232 |
| 76.26 | shadowsocks | 320.6 | 8.4 | 20.36 | 14.69 | 0.0 | 12.15 | 17.2 | dragon | 149.40.57.135 |
| 76.02 | shadowsocks | 304.8 | 1.5 | 20.72 | 14.94 | 0.0 | 12.15 | 17.2 | dragon | 216.106.178.169 |
| 75.89 | shadowsocks | 314.1 | 0.1 | 20.51 | 15.0 | 0.0 | 12.15 | 17.2 | dragon | 149.40.57.138 |
| 75.7 | shadowsocks | 269.4 | 4.6 | 21.54 | 14.83 | 0.0 | 12.15 | 17.2 | dragon | 169.197.142.68 |
| 75.6 | shadowsocks | 337.7 | 0.1 | 19.96 | 15.0 | 0.0 | 12.15 | 17.2 | dragon | 37.19.198.243 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.911 | 0.834 | 241 | 10000 | prefer |
| Surfboard-tg-mixed | 0.684 | 0.786 | 14 | 8292 | observe |
| dragon2 | 0.625 | 0.55 | 20 | 9946 | observe |
| mheidari-all | 0.391 | 1.0 | 2 | 14042 | observe |
| ermaozi | 0.375 | 1.0 | 3 | 429 | observe |
| dragon3 | 0.273 | 0.667 | 3 | 100 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4978 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3999 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11744 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5426 | observe |
| barry-far-vless | 0.255 | None | 0 | 5647 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4407 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.245 | None | 0 | 1751 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 34 |
| 204 | ClientOSError | - | 5 |
| cn-block | ClientOSError | - | 5 |
| 204 | ProxyError | - | 5 |
| 204 | TimeoutError | - | 3 |
| speed | TimeoutError | - | 3 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 18 | 15 | - |
| global | False | 224 | 224 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
