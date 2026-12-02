# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-02 03:13:26 |
| 运行耗时 | 318.3s |
| 订阅源总数 | 110 |
| 健康订阅源 | 88 |
| 原始节点 | 99373 |
| 去重后节点 | 35531 |
| TCP 可达 | 3000 |
| 真实可用 | 254 |
| Verified 输出 | 16 |
| Global 输出 | 257 |
| All 输出 | 35531 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 9.4 |
| geo | 1.2 |
| tcp | 90.3 |
| probe | 102.4 |
| real_test | 50.6 |
| china_check | 45.2 |
| write_verified | 0.0 |
| generate | 19.2 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 58464 |
| vmess | 20674 |
| shadowsocks | 10638 |
| trojan | 6739 |
| hysteria2 | 2448 |
| shadowsocksr | 141 |
| http | 132 |
| socks | 52 |
| anytls | 40 |
| hysteria | 33 |
| tuic | 12 |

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
| 83.44 | hysteria2 | 295.2 | 9.2 | 20.94 | 14.65 | 0.0 | 13.27 | 15.68 | mheidari-all | 172.87.24.53 |
| 83.4 | shadowsocks | 225.6 | 0.7 | 22.55 | 14.97 | 2.0 | 12.26 | 16.12 | dragon | 95.215.201.18 |
| 83.26 | shadowsocks | 166.7 | 1.0 | 23.92 | 14.96 | 0.0 | 12.26 | 16.12 | dragon | 49.51.39.148 |
| 81.46 | shadowsocks | 213.2 | 7.0 | 22.84 | 14.74 | 0.0 | 12.26 | 16.12 | dragon | 137.184.89.151 |
| 81.3 | shadowsocks | 242.6 | 6.5 | 22.16 | 14.76 | 0.0 | 12.26 | 16.12 | dragon | 149.22.95.183 |
| 80.35 | shadowsocks | 270.1 | 1.6 | 21.53 | 14.94 | 0.0 | 12.26 | 16.12 | dragon | 169.197.142.68 |
| 80.15 | shadowsocks | 243.5 | 4.7 | 22.14 | 14.82 | 0.0 | 12.26 | 16.12 | dragon | 173.244.56.9 |
| 79.11 | shadowsocks | 304.6 | 1.4 | 20.73 | 14.95 | 5.67 | 12.26 | 16.12 | dragon | 156.146.38.168 |
| 77.75 | shadowsocks | 454.7 | 2.8 | 17.25 | 14.9 | 7.16 | 12.26 | 16.12 | dragon | 38.99.82.34 |
| 77.7 | shadowsocks | 211.2 | 0.5 | 22.89 | 14.98 | 0.0 | 12.26 | 16.12 | dragon | 23.150.152.38 |
| 77.19 | shadowsocks | 472.1 | 3.4 | 16.85 | 14.87 | 5.75 | 12.26 | 16.12 | dragon | 108.181.88.2 |
| 76.98 | shadowsocks | 480.8 | 1.0 | 16.65 | 14.96 | 7.16 | 12.26 | 16.12 | dragon | 162.251.62.31 |
| 76.62 | hysteria2 | 367.4 | 32.2 | 19.27 | 13.79 | 0.0 | 13.27 | 15.68 | mheidari-all | 206.189.229.48 |
| 76.4 | shadowsocks | 274.2 | 0.8 | 21.43 | 14.97 | 2.79 | 12.26 | 16.12 | dragon | 149.22.87.240 |
| 75.94 | shadowsocks | 438.1 | 2.1 | 17.64 | 14.92 | 5.84 | 12.26 | 16.12 | dragon | 138.197.89.234 |
| 75.89 | shadowsocks | 382.4 | 2.0 | 18.93 | 14.93 | 3.25 | 12.26 | 16.12 | dragon | 37.19.198.243 |
| 75.56 | shadowsocks | 440.2 | 3.0 | 17.59 | 14.89 | 5.46 | 12.26 | 16.12 | dragon | 185.215.132.18 |
| 75.52 | shadowsocks | 242.2 | 6.9 | 22.17 | 14.74 | 0.0 | 12.26 | 16.12 | dragon | 173.244.56.6 |
| 75.45 | shadowsocks | 378.4 | 5.3 | 19.02 | 14.8 | 3.17 | 12.26 | 16.12 | dragon | 193.151.160.9 |
| 75.29 | shadowsocks | 460.6 | 8.2 | 17.12 | 14.69 | 5.07 | 12.26 | 16.12 | dragon | 134.195.198.163 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 1.0 | 0.924 | 197 | 10000 | prefer |
| Surfboard-tg-mixed | 0.92 | 0.87 | 23 | 8032 | prefer |
| mheidari-all | 0.868 | 0.806 | 31 | 15274 | prefer |
| dragon2 | 0.725 | 0.655 | 29 | 10000 | prefer |
| dragon3 | 0.481 | 1.0 | 6 | 100 | observe |
| ermaozi | 0.377 | 1.0 | 3 | 466 | observe |
| ninja-vless | 0.327 | 1.0 | 1 | 1791 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4883 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11947 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5472 | observe |
| barry-far-vless | 0.255 | None | 0 | 5652 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4461 | observe |
| Au1rxx-base64 | 0.251 | None | 0 | 1890 | observe |
| Au1rxx-clash | 0.251 | None | 0 | 1890 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 19 |
| geo | ClientOSError | - | 6 |
| cn-block | ClientOSError | - | 3 |
| cn-block | TimeoutError | - | 2 |
| speed | TimeoutError | - | 2 |
| 204 | ProxyError | - | 1 |
| speed | ClientOSError | - | 1 |
| 204 | TimeoutError | - | 1 |
| cn-block | ProxyError | - | 1 |
| 204 | ClientOSError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 31 | 16 | - |
| global | False | 300 | 257 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
