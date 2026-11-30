# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-11-30 08:49:17 |
| 运行耗时 | 269.5s |
| 订阅源总数 | 110 |
| 健康订阅源 | 89 |
| 原始节点 | 98032 |
| 去重后节点 | 32940 |
| TCP 可达 | 3000 |
| 真实可用 | 248 |
| Verified 输出 | 18 |
| Global 输出 | 251 |
| All 输出 | 32940 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 6.3 |
| geo | 1.1 |
| tcp | 83.8 |
| probe | 83.3 |
| real_test | 61.1 |
| china_check | 21.1 |
| write_verified | 0.0 |
| generate | 12.9 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56756 |
| vmess | 20212 |
| shadowsocks | 11162 |
| trojan | 7514 |
| hysteria2 | 1925 |
| shadowsocksr | 154 |
| http | 133 |
| socks | 84 |
| anytls | 45 |
| hysteria | 33 |
| tuic | 14 |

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
| 92.01 | hysteria2 | 244.0 | 17.5 | 22.13 | 14.34 | 3.26 | 14.0 | 19.28 | dragon | 66.94.121.46 |
| 91.81 | hysteria2 | 288.2 | 3.9 | 21.11 | 14.85 | 3.67 | 14.0 | 19.28 | dragon | 172.87.24.53 |
| 91.36 | shadowsocks | 221.3 | 2.4 | 22.65 | 14.91 | 6.63 | 11.89 | 19.28 | dragon | 173.244.56.9 |
| 91.3 | shadowsocks | 218.8 | 1.6 | 22.71 | 14.94 | 6.48 | 11.89 | 19.28 | dragon | 173.244.56.6 |
| 90.87 | shadowsocks | 208.1 | 15.9 | 22.96 | 14.4 | 6.84 | 11.89 | 19.28 | dragon | 95.215.201.18 |
| 90.83 | shadowsocks | 215.6 | 2.0 | 22.79 | 14.92 | 6.45 | 11.89 | 19.28 | dragon | 169.197.142.68 |
| 90.19 | shadowsocks | 257.0 | 1.8 | 21.83 | 14.93 | 6.76 | 11.89 | 19.28 | dragon | 23.150.152.38 |
| 90.12 | shadowsocks | 183.3 | 4.3 | 23.53 | 14.84 | 6.58 | 11.89 | 19.28 | dragon | 216.105.168.18 |
| 90.09 | shadowsocks | 257.9 | 2.0 | 21.81 | 14.92 | 6.69 | 11.89 | 19.28 | dragon | 137.184.89.151 |
| 87.38 | hysteria2 | 322.9 | 0.2 | 20.3 | 14.99 | 3.16 | 14.0 | 19.28 | dragon | 206.189.229.48 |
| 87.37 | shadowsocks | 262.9 | 0.8 | 21.69 | 14.97 | 3.54 | 11.89 | 19.28 | dragon | 156.146.38.170 |
| 86.21 | shadowsocks | 301.4 | 14.2 | 20.8 | 14.47 | 6.77 | 11.89 | 19.28 | dragon | 108.181.9.202 |
| 86.14 | shadowsocks | 277.9 | 16.1 | 21.35 | 14.4 | 6.27 | 11.89 | 19.28 | dragon | 149.22.95.183 |
| 85.15 | shadowsocks | 272.9 | 0.9 | 21.46 | 14.97 | 3.57 | 11.89 | 19.28 | dragon | 108.181.88.2 |
| 85.13 | shadowsocks | 260.6 | 0.2 | 21.75 | 14.99 | 3.56 | 11.89 | 19.28 | dragon | 156.146.38.168 |
| 84.29 | shadowsocks | 312.6 | 0.8 | 20.54 | 14.97 | 6.47 | 11.89 | 19.28 | dragon | 38.128.66.32 |
| 83.74 | shadowsocks | 418.6 | 2.1 | 18.09 | 14.92 | 3.56 | 11.89 | 19.28 | dragon | 156.146.38.169 |
| 83.54 | shadowsocks | 340.2 | 1.0 | 19.9 | 14.96 | 6.31 | 11.89 | 19.28 | dragon | 45.86.51.18 |
| 83.49 | shadowsocks | 346.6 | 1.3 | 19.76 | 14.95 | 6.25 | 11.89 | 19.28 | dragon | 37.19.198.160 |
| 83.48 | shadowsocks | 340.5 | 0.4 | 19.89 | 14.99 | 6.32 | 11.89 | 19.28 | dragon | 169.197.140.247 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.862 | 0.784 | 305 | 10000 | prefer |
| ermaozi | 0.375 | 1.0 | 3 | 427 | observe |
| mheidari-all | 0.349 | 0.667 | 3 | 14114 | observe |
| dragon2 | 0.335 | 1.0 | 1 | 10000 | observe |
| xiaoji235-airport-v2ray-all | 0.335 | 1.0 | 1 | 6752 | observe |
| dragon3 | 0.297 | 0.6 | 5 | 100 | observe |
| tg-LonUp_M | 0.262 | 1.0 | 1 | 169 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4864 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3997 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11872 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5416 | observe |
| barry-far-vless | 0.255 | None | 0 | 5597 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4457 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.245 | None | 0 | 1751 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 53 |
| speed | TimeoutError | - | 6 |
| speed | ClientOSError | - | 4 |
| cn-block | TimeoutError | - | 4 |
| cn-block | ClientOSError | - | 3 |
| 204 | ClientOSError | - | 2 |
| 204 | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 14 | 18 | - |
| global | False | 216 | 251 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
