# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-10 03:26:53 |
| 运行耗时 | 226.0s |
| 订阅源总数 | 110 |
| 健康订阅源 | 90 |
| 原始节点 | 99609 |
| 去重后节点 | 35178 |
| TCP 可达 | 3000 |
| 真实可用 | 160 |
| Verified 输出 | 49 |
| Global 输出 | 163 |
| All 输出 | 35178 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 5.9 |
| geo | 0.9 |
| tcp | 68.9 |
| probe | 68.3 |
| real_test | 48.5 |
| china_check | 22.3 |
| write_verified | 0.0 |
| generate | 11.4 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56785 |
| vmess | 22402 |
| shadowsocks | 11089 |
| trojan | 6802 |
| hysteria2 | 2070 |
| shadowsocksr | 168 |
| http | 117 |
| socks | 86 |
| anytls | 47 |
| hysteria | 23 |
| tuic | 20 |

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
| 93.51 | vless | 259.8 | 1.2 | 21.76 | 14.96 | 10.0 | 13.75 | 18.04 | dragon | 38.91.101.135 |
| 93.37 | vless | 336.8 | 0.6 | 19.98 | 14.98 | 10.0 | 13.75 | 18.04 | dragon | 38.91.101.196 |
| 93.19 | vless | 266.5 | 1.1 | 21.61 | 14.96 | 10.0 | 13.75 | 18.04 | dragon | 195.211.98.43 |
| 92.93 | vless | 281.3 | 3.3 | 21.27 | 14.87 | 10.0 | 13.75 | 18.04 | dragon | 38.125.120.177 |
| 92.73 | vless | 294.8 | 0.2 | 20.95 | 14.99 | 10.0 | 13.75 | 18.04 | dragon | 66.70.179.198 |
| 91.33 | vless | 333.8 | 4.0 | 20.05 | 14.85 | 10.0 | 13.75 | 18.04 | dragon | 38.128.66.32 |
| 91.31 | vless | 373.3 | 1.4 | 19.14 | 14.95 | 9.43 | 13.75 | 18.04 | dragon | ld.235231.xyz |
| 91.24 | vless | 290.6 | 2.3 | 21.05 | 14.92 | 10.0 | 13.75 | 18.04 | dragon | 172.67.67.178 |
| 91.18 | hysteria2 | 271.7 | 2.9 | 21.49 | 14.89 | 9.44 | 14.32 | 18.04 | dragon | 179.254.186.152 |
| 91.02 | vless | 325.5 | 0.4 | 20.24 | 14.99 | 10.0 | 13.75 | 18.04 | dragon | 104.24.30.89 |
| 90.51 | vless | 318.3 | 1.3 | 20.41 | 14.95 | 10.0 | 13.75 | 18.04 | dragon | 95.182.89.112 |
| 90.37 | vless | 348.4 | 0.7 | 19.71 | 14.97 | 10.0 | 13.75 | 18.04 | dragon | 104.17.80.176 |
| 90.3 | hysteria2 | 439.5 | 6.5 | 17.6 | 14.76 | 9.39 | 14.32 | 18.04 | dragon | 172.87.24.53 |
| 89.91 | shadowsocks | 252.9 | 4.2 | 21.92 | 14.84 | 10.0 | 9.11 | 18.04 | dragon | 38.99.82.34 |
| 89.71 | vless | 320.8 | 1.5 | 20.35 | 14.94 | 10.0 | 13.75 | 18.04 | dragon | 38.83.114.83 |
| 89.36 | vless | 378.8 | 4.5 | 19.01 | 14.83 | 10.0 | 13.75 | 18.04 | dragon | 38.91.106.247 |
| 88.99 | vless | 374.5 | 0.1 | 19.11 | 14.99 | 10.0 | 13.75 | 18.04 | dragon | 38.121.43.108 |
| 88.77 | shadowsocks | 284.5 | 1.9 | 21.19 | 14.93 | 10.0 | 9.11 | 18.04 | dragon | 38.91.107.57 |
| 88.74 | shadowsocks | 284.7 | 2.7 | 21.19 | 14.9 | 10.0 | 9.11 | 18.04 | dragon | 169.197.140.247 |
| 88.0 | vless | 397.6 | 32.2 | 18.57 | 13.79 | 10.0 | 13.75 | 18.04 | dragon | 195.123.240.65 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| Surfboard-tg-mixed | 0.96 | 0.913 | 23 | 8288 | prefer |
| dragon2 | 0.919 | 0.862 | 29 | 10000 | prefer |
| dragon | 0.64 | 0.561 | 180 | 10000 | observe |
| mheidari-all | 0.594 | 0.556 | 18 | 15585 | observe |
| Au1rxx-base64 | 0.535 | 0.778 | 9 | 1689 | observe |
| dragon3 | 0.259 | 1.0 | 1 | 100 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4772 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3997 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12417 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5358 | observe |
| barry-far-vless | 0.255 | None | 0 | 5533 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4427 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-clash | 0.243 | None | 0 | 1689 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 47 |
| speed | ClientOSError | - | 22 |
| geo | ClientOSError | - | 14 |
| 204 | ProxyError | - | 4 |
| 204 | ClientOSError | - | 3 |
| cn-block | ClientOSError | - | 3 |
| 204 | TimeoutError | - | 2 |
| speed | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 13 | 49 | - |
| global | False | 200 | 163 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
