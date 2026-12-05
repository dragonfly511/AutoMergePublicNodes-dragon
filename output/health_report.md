# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-05 20:48:04 |
| 运行耗时 | 309.7s |
| 订阅源总数 | 110 |
| 健康订阅源 | 89 |
| 原始节点 | 98790 |
| 去重后节点 | 34620 |
| TCP 可达 | 3000 |
| 真实可用 | 319 |
| Verified 输出 | 30 |
| Global 输出 | 300 |
| All 输出 | 34620 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.7 |
| geo | 1.4 |
| tcp | 84.9 |
| probe | 99.3 |
| real_test | 68.4 |
| china_check | 28.7 |
| write_verified | 0.0 |
| generate | 18.3 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56492 |
| vmess | 22305 |
| shadowsocks | 10783 |
| trojan | 6830 |
| hysteria2 | 1953 |
| shadowsocksr | 147 |
| http | 110 |
| socks | 64 |
| anytls | 45 |
| hysteria | 33 |
| tuic | 28 |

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
| 96.26 | shadowsocks | 253.1 | 2.6 | 21.92 | 14.9 | 10.0 | 13.98 | 19.46 | dragon | 108.181.133.138 |
| 95.97 | shadowsocks | 242.5 | 3.7 | 22.17 | 14.86 | 10.0 | 13.98 | 19.46 | dragon | 185.230.230.18 |
| 95.87 | shadowsocks | 235.8 | 10.5 | 22.32 | 14.61 | 10.0 | 13.98 | 19.46 | dragon | 172.111.38.72 |
| 95.73 | shadowsocks | 246.1 | 7.8 | 22.08 | 14.71 | 10.0 | 13.98 | 19.46 | dragon | 193.151.163.18 |
| 95.35 | shadowsocks | 253.3 | 26.7 | 21.91 | 14.0 | 10.0 | 13.98 | 19.46 | dragon | 38.99.82.34 |
| 94.82 | shadowsocks | 263.5 | 2.1 | 21.68 | 14.92 | 10.0 | 13.98 | 19.46 | dragon | 38.128.66.32 |
| 94.8 | shadowsocks | 295.8 | 2.0 | 20.93 | 14.93 | 10.0 | 13.98 | 19.46 | dragon | 193.151.160.9 |
| 94.73 | shadowsocks | 295.5 | 4.0 | 20.94 | 14.85 | 10.0 | 13.98 | 19.46 | dragon | 38.107.226.140 |
| 94.48 | shadowsocks | 316.4 | 11.1 | 20.45 | 14.59 | 10.0 | 13.98 | 19.46 | dragon | 15.204.247.244 |
| 94.45 | shadowsocks | 289.7 | 1.4 | 21.07 | 14.95 | 10.0 | 13.98 | 19.46 | dragon | 169.197.140.247 |
| 94.37 | shadowsocks | 300.9 | 4.9 | 20.81 | 14.82 | 10.0 | 13.98 | 19.46 | dragon | 38.91.107.57 |
| 93.99 | shadowsocks | 317.4 | 2.0 | 20.43 | 14.93 | 10.0 | 13.98 | 19.46 | dragon | 38.91.100.39 |
| 93.88 | shadowsocks | 301.3 | 2.6 | 20.8 | 14.9 | 10.0 | 13.98 | 19.46 | dragon | 193.151.160.18 |
| 92.59 | shadowsocks | 381.5 | 7.9 | 18.95 | 14.7 | 10.0 | 13.98 | 19.46 | dragon | 40.160.86.43 |
| 91.57 | shadowsocks | 314.3 | 1.3 | 20.5 | 14.95 | 9.99 | 13.98 | 19.46 | dragon | 38.22.17.139 |
| 91.56 | shadowsocks | 251.7 | 2.2 | 21.95 | 14.92 | 5.75 | 13.98 | 19.46 | dragon | 38.64.138.135 |
| 91.36 | shadowsocks | 308.9 | 0.5 | 20.63 | 14.98 | 10.0 | 13.98 | 19.46 | dragon | 185.215.132.9 |
| 90.88 | shadowsocks | 383.1 | 3.9 | 18.91 | 14.85 | 10.0 | 13.98 | 19.46 | dragon | 66.163.125.120 |
| 90.64 | shadowsocks | 365.2 | 6.1 | 19.32 | 14.77 | 10.0 | 13.98 | 19.46 | dragon | 38.91.107.188 |
| 90.39 | shadowsocks | 352.7 | 0.3 | 19.61 | 14.99 | 10.0 | 13.98 | 19.46 | dragon | 38.22.17.214 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.919 | 0.843 | 178 | 10000 | prefer |
| dragon2 | 0.758 | 0.68 | 203 | 10000 | prefer |
| mheidari-all | 0.679 | 0.909 | 11 | 14828 | observe |
| SoliSpirit-all | 0.629 | 1.0 | 8 | 12238 | observe |
| dragon3 | 0.553 | 1.0 | 8 | 100 | observe |
| ermaozi-get_subscribe | 0.412 | 1.0 | 4 | 311 | observe |
| tg-oneclickvpnkeys | 0.259 | 1.0 | 1 | 108 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4657 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| Surfboard-tg-mixed | 0.255 | None | 0 | 8216 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5315 | observe |
| barry-far-vless | 0.255 | None | 0 | 5534 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4437 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| Au1rxx-base64 | 0.247 | None | 0 | 1788 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 59 |
| cn-block | ClientOSError | - | 11 |
| speed | TimeoutError | - | 8 |
| 204 | TimeoutError | - | 5 |
| cn-block | TimeoutError | - | 4 |
| speed | ClientOSError | - | 3 |
| 204 | ProxyError | - | 2 |
| speed | status | 403 | 1 |
| geo | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 19 | 30 | - |
| global | False | 228 | 300 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
