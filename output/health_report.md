# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-01 02:46:15 |
| 运行耗时 | 280.2s |
| 订阅源总数 | 110 |
| 健康订阅源 | 88 |
| 原始节点 | 98975 |
| 去重后节点 | 33628 |
| TCP 可达 | 3000 |
| 真实可用 | 329 |
| Verified 输出 | 31 |
| Global 输出 | 300 |
| All 输出 | 33628 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 6.6 |
| geo | 1.5 |
| tcp | 90.4 |
| probe | 76.3 |
| real_test | 62.7 |
| china_check | 29.4 |
| write_verified | 0.0 |
| generate | 13.3 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 57296 |
| vmess | 20973 |
| shadowsocks | 11331 |
| trojan | 6698 |
| hysteria2 | 2245 |
| shadowsocksr | 148 |
| http | 114 |
| socks | 82 |
| anytls | 41 |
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
| 87.26 | vless | 261.6 | 1.0 | 21.72 | 14.96 | 8.36 | 8.57 | 17.24 | dragon | 216.227.161.95 |
| 86.51 | shadowsocks | 252.4 | 1.6 | 21.94 | 14.94 | 6.81 | 11.73 | 17.24 | dragon | 173.244.56.9 |
| 85.36 | shadowsocks | 237.2 | 3.3 | 22.29 | 14.88 | 3.22 | 11.73 | 17.24 | dragon | 156.146.38.169 |
| 84.17 | shadowsocks | 261.2 | 30.0 | 21.73 | 13.88 | 4.89 | 11.73 | 17.24 | dragon | 95.215.201.18 |
| 83.79 | shadowsocks | 286.7 | 1.3 | 21.14 | 14.95 | 4.71 | 11.73 | 17.24 | dragon | 137.184.89.151 |
| 83.79 | hysteria2 | 291.7 | 1.4 | 21.03 | 14.95 | 2.94 | 12.0 | 17.24 | dragon | 206.189.229.48 |
| 83.59 | shadowsocks | 262.3 | 2.6 | 21.71 | 14.9 | 6.61 | 11.73 | 17.24 | dragon | 169.197.142.68 |
| 83.36 | vless | 345.5 | 0.3 | 19.78 | 14.99 | 8.39 | 8.57 | 17.24 | dragon | 5.34.178.120 |
| 83.33 | shadowsocks | 230.4 | 1.1 | 22.45 | 14.96 | 6.65 | 11.73 | 17.24 | dragon | 216.105.168.18 |
| 82.92 | shadowsocks | 294.0 | 0.2 | 20.97 | 14.99 | 4.73 | 11.73 | 17.24 | dragon | 185.215.132.9 |
| 82.91 | shadowsocks | 421.8 | 1.3 | 18.01 | 14.95 | 6.8 | 11.73 | 17.24 | dragon | 149.40.57.133 |
| 82.64 | shadowsocks | 311.4 | 4.6 | 20.57 | 14.83 | 4.76 | 11.73 | 17.24 | dragon | 193.151.160.18 |
| 82.55 | shadowsocks | 305.3 | 4.5 | 20.71 | 14.83 | 4.75 | 11.73 | 17.24 | dragon | 45.86.51.18 |
| 82.38 | shadowsocks | 310.5 | 2.2 | 20.59 | 14.92 | 4.61 | 11.73 | 17.24 | dragon | 37.19.198.160 |
| 82.38 | shadowsocks | 351.7 | 7.7 | 19.64 | 14.71 | 3.06 | 11.73 | 17.24 | dragon | 156.146.38.168 |
| 82.33 | shadowsocks | 302.7 | 0.7 | 20.77 | 14.98 | 4.62 | 11.73 | 17.24 | dragon | 138.197.89.234 |
| 82.31 | vless | 459.3 | 1.1 | 17.14 | 14.96 | 8.47 | 8.57 | 17.24 | dragon | 185.95.231.156 |
| 82.08 | shadowsocks | 303.9 | 2.0 | 20.74 | 14.92 | 4.64 | 11.73 | 17.24 | dragon | 185.230.230.18 |
| 82.04 | shadowsocks | 308.8 | 1.4 | 20.63 | 14.95 | 4.76 | 11.73 | 17.24 | dragon | 169.197.140.247 |
| 82.04 | shadowsocks | 362.1 | 10.8 | 19.4 | 14.6 | 3.07 | 11.73 | 17.24 | dragon | 108.181.88.2 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.806 | 0.727 | 417 | 10000 | prefer |
| mheidari-all | 0.784 | 0.929 | 14 | 14630 | prefer |
| dragon3 | 0.404 | 1.0 | 4 | 100 | observe |
| dragon2 | 0.401 | 0.571 | 7 | 10000 | observe |
| Surfboard-tg-mixed | 0.349 | 0.667 | 3 | 8271 | observe |
| ermaozi-get_subscribe | 0.27 | 1.0 | 1 | 365 | observe |
| xiaoji235-airport-v2ray-all | 0.259 | 0.333 | 3 | 6752 | observe |
| ripaojiedian-freenode | 0.256 | 1.0 | 1 | 20 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4881 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12252 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5416 | observe |
| barry-far-vless | 0.255 | None | 0 | 5596 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4461 | observe |
| Au1rxx-clash | 0.248 | None | 0 | 1830 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 94 |
| speed | status | 403 | 23 |
| speed | ClientOSError | - | 16 |
| speed | TimeoutError | - | 7 |
| geo | ClientOSError | - | 6 |
| 204 | TimeoutError | - | 6 |
| 204 | ProxyError | - | 3 |
| cn-block | ClientOSError | - | 2 |
| cn-block | TimeoutError | - | 2 |
| speed | ProxyError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 18 | 31 | - |
| global | False | 251 | 300 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
