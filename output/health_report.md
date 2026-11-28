# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-11-28 20:25:52 |
| 运行耗时 | 262.9s |
| 订阅源总数 | 110 |
| 健康订阅源 | 89 |
| 原始节点 | 98320 |
| 去重后节点 | 33273 |
| TCP 可达 | 3000 |
| 真实可用 | 218 |
| Verified 输出 | 18 |
| Global 输出 | 224 |
| All 输出 | 33273 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 6.3 |
| geo | 1.4 |
| tcp | 90.7 |
| probe | 82.7 |
| real_test | 50.3 |
| china_check | 19.7 |
| write_verified | 0.0 |
| generate | 11.8 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56855 |
| vmess | 20218 |
| shadowsocks | 11067 |
| trojan | 7740 |
| hysteria2 | 1966 |
| shadowsocksr | 150 |
| http | 145 |
| socks | 83 |
| anytls | 48 |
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
| 97.31 | hysteria2 | 285.2 | 15.0 | 21.18 | 14.44 | 10.0 | 12.69 | 20.0 | dragon | 206.189.229.48 |
| 97.18 | hysteria2 | 257.9 | 3.2 | 21.81 | 14.88 | 10.0 | 12.69 | 20.0 | dragon | 172.87.24.53 |
| 94.64 | shadowsocks | 237.9 | 3.0 | 22.27 | 14.89 | 7.28 | 14.2 | 20.0 | dragon | 156.146.38.168 |
| 93.56 | shadowsocks | 251.1 | 0.4 | 21.97 | 14.99 | 7.24 | 14.2 | 20.0 | dragon | 38.128.66.32 |
| 93.09 | shadowsocks | 247.9 | 26.5 | 22.04 | 14.01 | 7.12 | 14.2 | 20.0 | dragon | 156.146.38.170 |
| 92.87 | shadowsocks | 307.8 | 8.3 | 20.65 | 14.69 | 7.73 | 14.2 | 20.0 | dragon | 37.19.198.236 |
| 92.59 | shadowsocks | 246.9 | 0.7 | 22.06 | 14.97 | 7.36 | 14.2 | 20.0 | dragon | 108.181.88.2 |
| 92.43 | shadowsocks | 313.4 | 1.3 | 20.52 | 14.95 | 7.26 | 14.2 | 20.0 | dragon | 216.106.178.169 |
| 92.26 | shadowsocks | 314.0 | 0.1 | 20.51 | 15.0 | 7.67 | 14.2 | 20.0 | dragon | 185.230.230.18 |
| 91.91 | shadowsocks | 285.6 | 5.0 | 21.17 | 14.81 | 7.73 | 14.2 | 20.0 | dragon | 37.19.198.244 |
| 91.88 | shadowsocks | 290.8 | 13.7 | 21.05 | 14.48 | 7.73 | 14.2 | 20.0 | dragon | 37.19.198.243 |
| 91.32 | shadowsocks | 361.5 | 2.0 | 19.41 | 14.93 | 7.28 | 14.2 | 20.0 | dragon | 67.220.73.178 |
| 90.48 | shadowsocks | 247.9 | 108.2 | 22.04 | 10.94 | 7.3 | 14.2 | 20.0 | dragon | 156.146.38.169 |
| 90.03 | vless | 337.5 | 7.6 | 19.97 | 14.71 | 6.58 | 12.0 | 20.0 | dragon | 169.40.42.163 |
| 89.98 | shadowsocks | 301.7 | 11.3 | 20.79 | 14.58 | 7.69 | 14.2 | 20.0 | dragon | 200.102.179.179 |
| 89.79 | shadowsocks | 378.9 | 8.2 | 19.01 | 14.69 | 7.34 | 14.2 | 20.0 | dragon | 67.220.73.247 |
| 89.57 | shadowsocks | 281.8 | 0.2 | 21.26 | 14.99 | 6.85 | 14.2 | 20.0 | dragon | 95.215.201.18 |
| 89.35 | shadowsocks | 302.8 | 6.4 | 20.77 | 14.76 | 7.12 | 14.2 | 20.0 | dragon | 185.215.132.9 |
| 88.94 | shadowsocks | 295.8 | 1.6 | 20.93 | 14.94 | 6.74 | 14.2 | 20.0 | dragon | 173.244.56.9 |
| 88.94 | shadowsocks | 305.9 | 14.9 | 20.7 | 14.44 | 7.76 | 14.2 | 20.0 | dragon | 38.91.100.39 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.86 | 0.782 | 257 | 10000 | prefer |
| Surfboard-tg-mixed | 0.57 | 0.727 | 11 | 8381 | observe |
| dragon2 | 0.547 | 0.778 | 9 | 9911 | observe |
| mheidari-all | 0.335 | 1.0 | 1 | 14375 | observe |
| xiaoji235-airport-v2ray-all | 0.335 | 1.0 | 1 | 6752 | observe |
| tg-LonUp_M | 0.318 | 1.0 | 2 | 169 | observe |
| dragon3 | 0.273 | 0.667 | 3 | 100 | observe |
| ermaozi | 0.272 | 1.0 | 1 | 430 | observe |
| ermaozi-get_subscribe | 0.269 | 1.0 | 1 | 346 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4978 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3996 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11771 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5365 | observe |
| barry-far-vless | 0.255 | None | 0 | 5545 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4526 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 42 |
| speed | TimeoutError | - | 5 |
| 204 | TimeoutError | - | 4 |
| cn-block | ClientOSError | - | 4 |
| cn-block | TimeoutError | - | 4 |
| geo | ClientOSError | - | 1 |
| geo | TimeoutError | - | 1 |
| speed | ClientOSError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 24 | 18 | - |
| global | False | 254 | 224 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
