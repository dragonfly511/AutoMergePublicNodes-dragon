# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-05 08:09:27 |
| 运行耗时 | 216.2s |
| 订阅源总数 | 110 |
| 健康订阅源 | 89 |
| 原始节点 | 98282 |
| 去重后节点 | 34450 |
| TCP 可达 | 3000 |
| 真实可用 | 226 |
| Verified 输出 | 19 |
| Global 输出 | 228 |
| All 输出 | 34450 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 5.5 |
| geo | 0.7 |
| tcp | 65.9 |
| probe | 75.6 |
| real_test | 39.8 |
| china_check | 17.6 |
| write_verified | 0.0 |
| generate | 11.1 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 55928 |
| vmess | 22208 |
| shadowsocks | 10884 |
| trojan | 6611 |
| hysteria2 | 2142 |
| http | 175 |
| shadowsocksr | 147 |
| socks | 81 |
| anytls | 44 |
| hysteria | 32 |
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
| 94.93 | shadowsocks | 250.1 | 1.0 | 21.99 | 14.96 | 10.0 | 13.16 | 18.82 | dragon | 108.181.133.138 |
| 94.91 | shadowsocks | 229.7 | 0.8 | 22.46 | 14.97 | 10.0 | 13.16 | 18.82 | dragon | 185.230.230.18 |
| 94.67 | shadowsocks | 261.4 | 1.1 | 21.73 | 14.96 | 10.0 | 13.16 | 18.82 | dragon | 38.99.82.34 |
| 94.49 | shadowsocks | 246.6 | 1.6 | 22.07 | 14.94 | 10.0 | 13.16 | 18.82 | dragon | 38.128.66.32 |
| 94.39 | shadowsocks | 246.1 | 4.6 | 22.08 | 14.83 | 10.0 | 13.16 | 18.82 | dragon | 138.197.89.234 |
| 94.27 | shadowsocks | 257.0 | 1.1 | 21.83 | 14.96 | 10.0 | 13.16 | 18.82 | dragon | 185.215.132.18 |
| 94.07 | shadowsocks | 265.7 | 1.1 | 21.63 | 14.96 | 10.0 | 13.16 | 18.82 | dragon | 185.215.132.9 |
| 94.03 | shadowsocks | 265.9 | 1.7 | 21.62 | 14.93 | 10.0 | 13.16 | 18.82 | dragon | 200.102.179.179 |
| 93.92 | shadowsocks | 267.6 | 3.8 | 21.58 | 14.86 | 10.0 | 13.16 | 18.82 | dragon | 167.88.63.39 |
| 93.91 | shadowsocks | 269.3 | 2.9 | 21.54 | 14.89 | 10.0 | 13.16 | 18.82 | dragon | 38.22.17.214 |
| 93.76 | shadowsocks | 280.3 | 0.2 | 21.29 | 14.99 | 10.0 | 13.16 | 18.82 | dragon | 38.91.107.188 |
| 93.73 | vless | 410.1 | 0.3 | 18.28 | 14.99 | 10.0 | 11.64 | 18.82 | dragon | 185.95.231.156 |
| 93.21 | shadowsocks | 239.8 | 40.0 | 22.23 | 13.5 | 10.0 | 13.16 | 18.82 | dragon | 172.111.38.72 |
| 92.99 | shadowsocks | 313.1 | 0.6 | 20.53 | 14.98 | 10.0 | 13.16 | 18.82 | dragon | 38.22.17.219 |
| 92.98 | shadowsocks | 254.7 | 36.9 | 21.88 | 13.62 | 10.0 | 13.16 | 18.82 | dragon | 193.151.163.18 |
| 92.88 | shadowsocks | 297.7 | 13.1 | 20.89 | 14.51 | 10.0 | 13.16 | 18.82 | dragon | 15.204.246.107 |
| 92.39 | shadowsocks | 332.0 | 4.9 | 20.09 | 14.82 | 10.0 | 13.16 | 18.82 | dragon | 38.91.100.39 |
| 92.38 | shadowsocks | 336.9 | 2.2 | 19.98 | 14.92 | 10.0 | 13.16 | 18.82 | dragon | 38.91.107.19 |
| 92.24 | shadowsocks | 344.4 | 1.3 | 19.81 | 14.95 | 10.0 | 13.16 | 18.82 | dragon | 38.121.43.225 |
| 92.24 | shadowsocks | 345.3 | 0.5 | 19.78 | 14.98 | 10.0 | 13.16 | 18.82 | dragon | 162.251.62.31 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon2 | 1.0 | 0.958 | 24 | 9934 | prefer |
| dragon | 0.973 | 0.897 | 195 | 10000 | prefer |
| mheidari-all | 0.853 | 0.8 | 20 | 14776 | prefer |
| dragon3 | 0.588 | 1.0 | 9 | 100 | observe |
| ermaozi | 0.375 | 1.0 | 3 | 428 | observe |
| xiaoji235-airport-v2ray-all | 0.335 | 1.0 | 1 | 6752 | observe |
| tg-proxy_mtm | 0.267 | 1.0 | 1 | 302 | observe |
| ripaojiedian-freenode | 0.256 | 1.0 | 1 | 23 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4685 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11912 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8216 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5315 | observe |
| barry-far-vless | 0.255 | None | 0 | 5528 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4437 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 17 |
| 204 | TimeoutError | - | 3 |
| cn-block | ClientOSError | - | 3 |
| 204 | ClientOSError | - | 1 |
| 204 | ProxyError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 23 | 19 | - |
| global | False | 279 | 228 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
