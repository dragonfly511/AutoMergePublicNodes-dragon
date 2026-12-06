# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-06 20:48:42 |
| 运行耗时 | 261.1s |
| 订阅源总数 | 110 |
| 健康订阅源 | 88 |
| 原始节点 | 99448 |
| 去重后节点 | 34332 |
| TCP 可达 | 3000 |
| 真实可用 | 215 |
| Verified 输出 | 19 |
| Global 输出 | 219 |
| All 输出 | 34332 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 5.9 |
| geo | 0.9 |
| tcp | 78.0 |
| probe | 75.4 |
| real_test | 53.9 |
| china_check | 36.1 |
| write_verified | 0.0 |
| generate | 11.0 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56276 |
| vmess | 22141 |
| shadowsocks | 11095 |
| trojan | 7240 |
| hysteria2 | 2210 |
| shadowsocksr | 171 |
| http | 144 |
| socks | 71 |
| anytls | 42 |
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
| 94.26 | shadowsocks | 284.7 | 0.6 | 21.19 | 14.98 | 10.0 | 14.39 | 18.44 | dragon | 23.150.152.38 |
| 93.82 | shadowsocks | 260.9 | 2.1 | 21.74 | 14.92 | 10.0 | 14.39 | 18.44 | dragon | 108.181.9.202 |
| 92.83 | shadowsocks | 261.5 | 3.1 | 21.73 | 14.88 | 10.0 | 14.39 | 18.44 | dragon | 95.215.201.18 |
| 92.51 | shadowsocks | 245.7 | 1.8 | 22.09 | 14.93 | 10.0 | 14.39 | 18.44 | dragon | 169.197.142.68 |
| 91.87 | shadowsocks | 291.3 | 5.3 | 21.03 | 14.8 | 10.0 | 14.39 | 18.44 | dragon | 137.184.89.151 |
| 91.82 | shadowsocks | 271.9 | 0.4 | 21.48 | 14.98 | 10.0 | 14.39 | 18.44 | dragon | 173.244.56.9 |
| 91.49 | hysteria2 | 234.6 | 3.3 | 22.35 | 14.88 | 7.77 | 12.75 | 18.44 | dragon | 172.87.24.53 |
| 91.48 | shadowsocks | 284.2 | 0.8 | 21.2 | 14.97 | 10.0 | 14.39 | 18.44 | dragon | 173.244.56.6 |
| 90.98 | hysteria2 | 289.7 | 0.3 | 21.07 | 14.99 | 5.83 | 12.75 | 18.44 | dragon | starlink-ft.251313.xyz |
| 87.45 | shadowsocks | 377.5 | 1.6 | 19.04 | 14.94 | 10.0 | 14.39 | 18.44 | dragon | 38.128.66.32 |
| 87.23 | shadowsocks | 275.0 | 0.5 | 21.41 | 14.98 | 9.42 | 14.39 | 18.44 | dragon | 168.138.205.100 |
| 86.8 | shadowsocks | 393.7 | 0.7 | 18.67 | 14.97 | 10.0 | 14.39 | 18.44 | dragon | 38.64.138.135 |
| 86.77 | shadowsocks | 405.6 | 5.4 | 18.39 | 14.8 | 10.0 | 14.39 | 18.44 | dragon | 67.220.73.178 |
| 86.2 | shadowsocks | 390.6 | 0.3 | 18.74 | 14.99 | 10.0 | 14.39 | 18.44 | dragon | 185.230.230.18 |
| 85.93 | shadowsocks | 387.5 | 1.7 | 18.81 | 14.94 | 10.0 | 14.39 | 18.44 | dragon | 193.151.163.18 |
| 85.83 | shadowsocks | 421.7 | 0.2 | 18.02 | 14.99 | 10.0 | 14.39 | 18.44 | dragon | 149.40.57.134 |
| 85.72 | shadowsocks | 379.4 | 0.1 | 18.99 | 15.0 | 10.0 | 14.39 | 18.44 | dragon | 38.22.17.129 |
| 85.34 | shadowsocks | 361.8 | 5.7 | 19.4 | 14.79 | 10.0 | 14.39 | 18.44 | dragon | 38.91.100.39 |
| 85.3 | shadowsocks | 438.4 | 1.5 | 17.63 | 14.94 | 9.83 | 14.39 | 18.44 | dragon | 172.111.36.123 |
| 85.0 | shadowsocks | 412.2 | 1.8 | 18.24 | 14.93 | 10.0 | 14.39 | 18.44 | dragon | 38.99.82.34 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| Surfboard-tg-mixed | 0.853 | 0.8 | 20 | 8516 | prefer |
| dragon | 0.849 | 0.771 | 236 | 10000 | prefer |
| mheidari-all | 0.529 | 0.857 | 7 | 14917 | observe |
| dragon2 | 0.302 | 0.2 | 25 | 10000 | observe |
| ermaozi-get_subscribe | 0.284 | 0.667 | 3 | 379 | observe |
| dragon3 | 0.273 | 0.667 | 3 | 100 | observe |
| ermaozi | 0.273 | 1.0 | 1 | 441 | observe |
| tg-oneclickvpnkeys | 0.258 | 1.0 | 1 | 74 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4731 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3997 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12272 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5418 | observe |
| barry-far-vless | 0.255 | None | 0 | 5546 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4449 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 70 |
| cn-block | ClientOSError | - | 3 |
| 204 | TimeoutError | - | 2 |
| speed | TimeoutError | - | 2 |
| cn-block | TimeoutError | - | 1 |
| 204 | ClientOSError | - | 1 |
| geo | TimeoutError | - | 1 |
| speed | ClientOSError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 29 | 19 | - |
| global | False | 300 | 219 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
