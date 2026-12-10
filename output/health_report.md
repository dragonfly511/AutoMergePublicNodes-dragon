# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-10 23:14:53 |
| 运行耗时 | 262.4s |
| 订阅源总数 | 110 |
| 健康订阅源 | 89 |
| 原始节点 | 99817 |
| 去重后节点 | 34425 |
| TCP 可达 | 3000 |
| 真实可用 | 310 |
| Verified 输出 | 49 |
| Global 输出 | 300 |
| All 输出 | 34425 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 6.4 |
| geo | 1.5 |
| tcp | 87.3 |
| probe | 76.8 |
| real_test | 55.2 |
| china_check | 21.9 |
| generate | 13.4 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 57472 |
| vmess | 22595 |
| shadowsocks | 11019 |
| trojan | 6244 |
| hysteria2 | 2045 |
| shadowsocksr | 143 |
| http | 116 |
| socks | 91 |
| anytls | 41 |
| tuic | 26 |
| hysteria | 25 |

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
| 85.5 | shadowsocks | 252.4 | 1.1 | 21.94 | 14.96 | 7.05 | 13.25 | 12.8 | dragon | 138.197.89.234 |
| 85.27 | shadowsocks | 248.0 | 2.5 | 22.04 | 14.91 | 6.95 | 13.25 | 12.8 | dragon | 193.151.163.18 |
| 85.03 | shadowsocks | 238.2 | 1.1 | 22.26 | 14.96 | 6.26 | 13.25 | 12.8 | dragon | 45.86.51.18 |
| 84.71 | shadowsocks | 244.2 | 7.1 | 22.13 | 14.73 | 6.3 | 13.25 | 12.8 | dragon | 185.230.230.18 |
| 84.29 | shadowsocks | 275.3 | 2.2 | 21.41 | 14.92 | 6.94 | 13.25 | 12.8 | dragon | 38.99.82.34 |
| 83.79 | hysteria2 | 301.0 | 0.7 | 20.81 | 14.97 | 0.17 | 14.44 | 18.38 | dragon2 | 66.94.121.46 |
| 83.33 | shadowsocks | 337.5 | 3.5 | 19.97 | 14.87 | 6.94 | 13.25 | 12.8 | dragon | 38.91.100.39 |
| 82.97 | shadowsocks | 318.8 | 6.6 | 20.4 | 14.75 | 6.27 | 13.25 | 12.8 | dragon | 38.107.226.140 |
| 82.02 | shadowsocks | 386.3 | 3.7 | 18.84 | 14.86 | 6.27 | 13.25 | 12.8 | dragon | 15.204.247.244 |
| 80.8 | shadowsocks | 378.0 | 1.4 | 19.03 | 14.95 | 6.27 | 13.25 | 12.8 | dragon | 15.204.246.107 |
| 80.05 | shadowsocks | 263.5 | 6.0 | 21.68 | 14.77 | 6.28 | 13.25 | 12.8 | dragon | 108.181.133.138 |
| 79.63 | shadowsocks | 249.9 | 0.9 | 21.99 | 14.96 | 3.13 | 13.25 | 12.8 | dragon | 200.102.179.179 |
| 79.57 | shadowsocks | 503.3 | 5.1 | 16.13 | 14.81 | 7.84 | 13.25 | 12.8 | dragon | 192.99.151.230 |
| 79.31 | shadowsocks | 237.1 | 7.5 | 22.29 | 14.72 | 6.28 | 13.25 | 12.8 | dragon | 172.111.38.72 |
| 78.3 | shadowsocks | 268.2 | 0.7 | 21.57 | 14.98 | 0.74 | 13.25 | 12.8 | dragon | 149.40.57.135 |
| 77.85 | vmess | 319.5 | 5.6 | 20.38 | 14.79 | 6.88 | 7.5 | 12.8 | dragon | 67.220.85.46 |
| 77.78 | shadowsocks | 364.5 | 1.0 | 19.34 | 14.96 | 6.26 | 13.25 | 12.8 | dragon | 15.204.246.132 |
| 77.69 | shadowsocks | 299.5 | 0.9 | 20.84 | 14.96 | 2.84 | 13.25 | 12.8 | dragon | 185.215.132.18 |
| 77.47 | shadowsocks | 308.4 | 2.5 | 20.64 | 14.91 | 1.27 | 13.25 | 12.8 | dragon | 38.91.107.188 |
| 77.43 | shadowsocks | 281.6 | 2.3 | 21.26 | 14.91 | 1.4 | 13.25 | 12.8 | dragon | 149.40.57.133 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.941 | 0.863 | 285 | 10000 | prefer |
| dragon2 | 0.901 | 0.833 | 54 | 10000 | prefer |
| mheidari-all | 0.863 | 0.842 | 19 | 15473 | prefer |
| Surfboard-tg-mixed | 0.519 | 1.0 | 5 | 8288 | observe |
| tg-LonUp_M | 0.262 | 1.0 | 1 | 171 | observe |
| dragon3 | 0.259 | 1.0 | 1 | 100 | observe |
| tg-oneclickvpnkeys | 0.259 | 1.0 | 1 | 88 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4901 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12728 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5358 | observe |
| barry-far-vless | 0.255 | None | 0 | 5572 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4429 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 35 |
| 204 | ProxyError | - | 4 |
| 204 | ClientOSError | - | 3 |
| cn-block | ClientOSError | - | 2 |
| 204 | TimeoutError | - | 2 |
| speed | TimeoutError | - | 2 |
| speed | ClientOSError | - | 2 |
| geo | ClientOSError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | True | 49 | 17 | 0.5 |
| global | False | 163 | 300 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
