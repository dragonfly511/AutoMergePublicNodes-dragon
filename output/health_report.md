# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-08 02:26:20 |
| 运行耗时 | 308.0s |
| 订阅源总数 | 110 |
| 健康订阅源 | 88 |
| 原始节点 | 99263 |
| 去重后节点 | 33767 |
| TCP 可达 | 3000 |
| 真实可用 | 320 |
| Verified 输出 | 17 |
| Global 输出 | 300 |
| All 输出 | 33767 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 8.7 |
| geo | 1.7 |
| tcp | 91.5 |
| probe | 96.0 |
| real_test | 67.3 |
| china_check | 25.1 |
| write_verified | 0.0 |
| generate | 17.8 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56019 |
| vmess | 22634 |
| shadowsocks | 11410 |
| trojan | 6532 |
| hysteria2 | 2096 |
| http | 191 |
| shadowsocksr | 170 |
| anytls | 76 |
| socks | 76 |
| hysteria | 33 |
| tuic | 26 |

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
| 84.91 | shadowsocks | 289.4 | 2.7 | 21.08 | 14.9 | 6.25 | 12.2 | 17.72 | dragon | 137.184.89.151 |
| 83.63 | shadowsocks | 303.5 | 1.9 | 20.75 | 14.93 | 5.78 | 12.2 | 17.72 | dragon | 173.244.56.9 |
| 83.44 | shadowsocks | 284.8 | 2.7 | 21.19 | 14.9 | 5.74 | 12.2 | 17.72 | dragon | 95.215.201.18 |
| 82.86 | shadowsocks | 295.9 | 3.8 | 20.93 | 14.86 | 4.79 | 12.2 | 17.72 | dragon | 172.111.36.123 |
| 82.41 | shadowsocks | 313.9 | 1.5 | 20.51 | 14.94 | 2.55 | 12.2 | 17.72 | dragon | 138.197.89.234 |
| 82.4 | shadowsocks | 305.7 | 8.7 | 20.7 | 14.67 | 3.59 | 12.2 | 17.72 | dragon | 193.151.163.18 |
| 81.31 | shadowsocks | 307.3 | 2.8 | 20.66 | 14.89 | 2.55 | 12.2 | 17.72 | dragon | 45.86.51.18 |
| 81.22 | shadowsocks | 283.3 | 9.7 | 21.22 | 14.64 | 3.96 | 12.2 | 17.72 | dragon | 173.244.56.6 |
| 81.07 | vless | 322.7 | 1.4 | 20.31 | 14.95 | 9.95 | 8.18 | 17.72 | dragon | 172.66.148.229 |
| 81.03 | shadowsocks | 314.4 | 0.8 | 20.5 | 14.97 | 2.53 | 12.2 | 17.72 | dragon | 185.230.230.18 |
| 80.93 | shadowsocks | 370.5 | 9.7 | 19.2 | 14.64 | 3.01 | 12.2 | 17.72 | dragon | 38.64.138.135 |
| 80.91 | shadowsocks | 235.3 | 6.5 | 22.33 | 14.76 | 3.4 | 12.2 | 17.72 | dragon | 216.106.178.169 |
| 80.46 | shadowsocks | 339.0 | 1.5 | 19.93 | 14.94 | 2.61 | 12.2 | 17.72 | dragon | 108.181.133.138 |
| 80.39 | shadowsocks | 373.9 | 0.3 | 19.12 | 14.99 | 3.55 | 12.2 | 17.72 | dragon | 38.121.43.225 |
| 80.36 | shadowsocks | 321.4 | 17.5 | 20.34 | 14.34 | 3.13 | 12.2 | 17.72 | dragon | 185.215.132.18 |
| 80.36 | shadowsocks | 341.3 | 0.7 | 19.88 | 14.97 | 3.28 | 12.2 | 17.72 | dragon | 38.91.107.188 |
| 80.19 | hysteria2 | 323.2 | 11.1 | 20.3 | 14.58 | 0.0 | 11.47 | 17.72 | dragon | 172.87.24.53 |
| 79.76 | shadowsocks | 409.9 | 4.2 | 18.29 | 14.84 | 2.54 | 12.2 | 17.72 | dragon | 134.195.198.163 |
| 79.72 | shadowsocks | 362.3 | 9.8 | 19.39 | 14.63 | 6.13 | 12.2 | 17.72 | dragon | 23.150.152.38 |
| 79.42 | shadowsocks | 399.9 | 2.1 | 18.52 | 14.92 | 3.96 | 12.2 | 17.72 | dragon | 38.91.100.39 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.796 | 0.717 | 410 | 10000 | prefer |
| dragon2 | 0.77 | 0.867 | 15 | 10000 | prefer |
| mheidari-all | 0.557 | 1.0 | 6 | 15198 | observe |
| dragon3 | 0.404 | 1.0 | 4 | 100 | observe |
| ermaozi | 0.376 | 1.0 | 3 | 446 | observe |
| Surfboard-tg-mixed | 0.287 | 0.5 | 2 | 8395 | observe |
| ripaojiedian-freenode | 0.269 | 0.667 | 3 | 17 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4750 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3999 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12161 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5364 | observe |
| barry-far-vless | 0.255 | None | 0 | 5572 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4516 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 62 |
| speed | status | 403 | 30 |
| cn-block | ClientOSError | - | 7 |
| speed | TimeoutError | - | 5 |
| geo | ClientOSError | - | 5 |
| speed | ClientOSError | - | 4 |
| 204 | ClientOSError | - | 2 |
| 204 | TimeoutError | - | 2 |
| cn-block | TimeoutError | - | 2 |
| speed | ClientPayloadError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 13 | 17 | - |
| global | False | 273 | 300 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
