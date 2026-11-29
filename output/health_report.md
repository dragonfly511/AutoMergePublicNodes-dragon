# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-11-29 20:47:52 |
| 运行耗时 | 270.7s |
| 订阅源总数 | 110 |
| 健康订阅源 | 89 |
| 原始节点 | 98120 |
| 去重后节点 | 33369 |
| TCP 可达 | 3000 |
| 真实可用 | 212 |
| Verified 输出 | 14 |
| Global 输出 | 216 |
| All 输出 | 33369 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 6.4 |
| geo | 1.3 |
| tcp | 85.8 |
| probe | 77.8 |
| real_test | 50.9 |
| china_check | 35.5 |
| write_verified | 0.0 |
| generate | 13.1 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 57290 |
| vmess | 20073 |
| shadowsocks | 10817 |
| trojan | 7574 |
| hysteria2 | 1910 |
| shadowsocksr | 147 |
| http | 132 |
| socks | 86 |
| anytls | 39 |
| hysteria | 34 |
| tuic | 18 |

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
| 90.47 | vless | 358.4 | 10.8 | 19.48 | 14.59 | 10.0 | 8.18 | 18.22 | dragon | 169.40.42.35 |
| 89.64 | vless | 398.6 | 5.5 | 18.55 | 14.79 | 10.0 | 8.18 | 18.22 | dragon | 169.40.42.163 |
| 87.62 | vless | 366.1 | 1.7 | 19.3 | 14.94 | 10.0 | 8.18 | 18.22 | dragon | 169.40.42.229 |
| 86.52 | hysteria2 | 250.3 | 4.8 | 21.98 | 14.82 | 0.0 | 12.5 | 18.22 | dragon | 206.189.229.48 |
| 86.09 | vless | 392.3 | 3.4 | 18.7 | 14.87 | 10.0 | 8.18 | 18.22 | dragon | 169.40.42.74 |
| 84.83 | shadowsocks | 274.2 | 0.4 | 21.43 | 14.98 | 2.96 | 12.14 | 18.22 | dragon | 38.99.82.34 |
| 83.58 | shadowsocks | 238.5 | 1.1 | 22.26 | 14.96 | 0.0 | 12.14 | 18.22 | dragon | 37.19.198.236 |
| 83.53 | shadowsocks | 242.4 | 0.1 | 22.17 | 15.0 | 0.0 | 12.14 | 18.22 | dragon | 37.19.198.160 |
| 83.51 | shadowsocks | 241.6 | 1.0 | 22.19 | 14.96 | 0.0 | 12.14 | 18.22 | dragon | 37.19.198.244 |
| 83.09 | shadowsocks | 237.1 | 1.5 | 22.29 | 14.94 | 0.0 | 12.14 | 18.22 | dragon | 172.111.38.72 |
| 83.07 | vless | 332.5 | 2.7 | 20.08 | 14.9 | 10.0 | 8.18 | 18.22 | dragon | 74.208.55.79 |
| 83.06 | shadowsocks | 247.2 | 9.4 | 22.05 | 14.65 | 0.0 | 12.14 | 18.22 | dragon | 37.19.198.243 |
| 82.83 | shadowsocks | 247.2 | 2.3 | 22.06 | 14.91 | 0.0 | 12.14 | 18.22 | dragon | 185.230.230.18 |
| 82.79 | hysteria2 | 397.4 | 0.2 | 18.58 | 14.99 | 4.98 | 12.5 | 18.22 | dragon | 62.210.124.146 |
| 82.73 | shadowsocks | 244.5 | 6.6 | 22.12 | 14.75 | 0.0 | 12.14 | 18.22 | dragon | 45.86.51.18 |
| 82.68 | shadowsocks | 255.8 | 1.2 | 21.86 | 14.96 | 0.0 | 12.14 | 18.22 | dragon | 193.151.163.18 |
| 82.67 | shadowsocks | 257.0 | 0.5 | 21.83 | 14.98 | 0.0 | 12.14 | 18.22 | dragon | 216.106.178.169 |
| 82.41 | shadowsocks | 255.0 | 1.1 | 21.87 | 14.96 | 0.0 | 12.14 | 18.22 | dragon | 38.128.66.32 |
| 82.09 | shadowsocks | 258.7 | 1.5 | 21.79 | 14.94 | 0.0 | 12.14 | 18.22 | dragon | 108.181.133.138 |
| 81.83 | shadowsocks | 246.7 | 2.6 | 22.07 | 14.9 | 0.0 | 12.14 | 18.22 | dragon | 138.197.89.234 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.964 | 0.888 | 223 | 10000 | prefer |
| Surfboard-tg-mixed | 0.438 | 1.0 | 3 | 8271 | observe |
| dragon2 | 0.393 | 0.3 | 30 | 9926 | observe |
| mheidari-all | 0.385 | 0.5 | 8 | 14300 | observe |
| ermaozi | 0.329 | 1.0 | 2 | 442 | observe |
| MatinGhanbari-all-sub | 0.287 | 0.5 | 2 | 3997 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4864 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 11937 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5416 | observe |
| barry-far-vless | 0.255 | None | 0 | 5597 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4407 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.245 | None | 0 | 1751 | observe |
| Au1rxx-clash | 0.245 | None | 0 | 1751 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 34 |
| speed | TimeoutError | - | 7 |
| cn-block | ClientOSError | - | 4 |
| 204 | ClientOSError | - | 2 |
| 204 | ProxyError | - | 1 |
| speed | ClientOSError | - | 1 |
| geo | TimeoutError | - | 1 |
| cn-block | TimeoutError | - | 1 |
| 204 | TimeoutError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 15 | 14 | - |
| global | False | 224 | 216 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
