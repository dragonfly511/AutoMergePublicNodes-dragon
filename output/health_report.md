# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-12 09:51:46 |
| 运行耗时 | 266.6s |
| 订阅源总数 | 110 |
| 健康订阅源 | 90 |
| 原始节点 | 99338 |
| 去重后节点 | 34026 |
| TCP 可达 | 3000 |
| 真实可用 | 217 |
| Verified 输出 | 49 |
| Global 输出 | 218 |
| All 输出 | 34026 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 7.6 |
| geo | 1.4 |
| tcp | 88.9 |
| probe | 87.9 |
| real_test | 43.9 |
| china_check | 22.1 |
| generate | 14.8 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56331 |
| vmess | 23060 |
| shadowsocks | 11242 |
| trojan | 6564 |
| hysteria2 | 1728 |
| shadowsocksr | 151 |
| http | 91 |
| socks | 69 |
| anytls | 55 |
| tuic | 24 |
| hysteria | 23 |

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
| 89.96 | shadowsocks | 265.8 | 4.5 | 21.63 | 14.83 | 6.82 | 12.62 | 18.56 | dragon | 138.197.89.234 |
| 89.74 | shadowsocks | 243.2 | 3.0 | 22.15 | 14.89 | 6.02 | 12.62 | 18.56 | dragon | 185.230.230.18 |
| 89.7 | shadowsocks | 336.0 | 2.3 | 20.0 | 14.91 | 8.11 | 12.62 | 18.56 | dragon | 149.40.57.133 |
| 89.6 | shadowsocks | 342.1 | 1.6 | 19.86 | 14.94 | 8.12 | 12.62 | 18.56 | dragon | 149.40.57.134 |
| 89.46 | shadowsocks | 354.8 | 0.4 | 19.56 | 14.99 | 8.23 | 12.62 | 18.56 | dragon | 38.91.100.39 |
| 89.16 | shadowsocks | 259.0 | 9.4 | 21.78 | 14.65 | 6.05 | 12.62 | 18.56 | dragon | 193.151.163.18 |
| 88.96 | shadowsocks | 337.2 | 0.2 | 19.97 | 14.99 | 6.82 | 12.62 | 18.56 | dragon | 15.204.247.244 |
| 88.61 | shadowsocks | 245.0 | 1.9 | 22.11 | 14.93 | 6.89 | 12.62 | 18.56 | dragon | 172.111.38.72 |
| 88.5 | shadowsocks | 295.6 | 1.1 | 20.94 | 14.96 | 5.92 | 12.62 | 18.56 | dragon | 193.151.160.9 |
| 88.05 | shadowsocks | 297.0 | 0.8 | 20.9 | 14.97 | 8.12 | 12.62 | 18.56 | dragon | 38.121.43.18 |
| 88.02 | shadowsocks | 355.5 | 2.3 | 19.55 | 14.91 | 6.88 | 12.62 | 18.56 | dragon | 38.107.226.140 |
| 87.98 | shadowsocks | 296.8 | 0.9 | 20.91 | 14.97 | 7.95 | 12.62 | 18.56 | dragon | 38.22.17.219 |
| 87.97 | shadowsocks | 294.8 | 1.6 | 20.95 | 14.94 | 7.78 | 12.62 | 18.56 | dragon | 172.111.36.123 |
| 87.46 | shadowsocks | 406.3 | 1.8 | 18.37 | 14.93 | 8.06 | 12.62 | 18.56 | dragon | 149.40.57.138 |
| 87.0 | shadowsocks | 303.2 | 3.0 | 20.76 | 14.89 | 7.22 | 12.62 | 18.56 | dragon | 38.121.43.231 |
| 85.74 | shadowsocks | 370.6 | 0.6 | 19.2 | 14.98 | 6.88 | 12.62 | 18.56 | dragon | 15.204.233.41 |
| 85.38 | shadowsocks | 383.6 | 1.7 | 18.9 | 14.94 | 7.92 | 12.62 | 18.56 | dragon | 38.121.43.225 |
| 85.21 | shadowsocks | 317.3 | 0.2 | 20.43 | 14.99 | 7.79 | 12.62 | 18.56 | dragon | 173.244.56.9 |
| 85.03 | shadowsocks | 315.1 | 0.1 | 20.48 | 15.0 | 7.8 | 12.62 | 18.56 | dragon | 173.244.56.6 |
| 84.87 | shadowsocks | 289.1 | 1.1 | 21.09 | 14.96 | 7.86 | 12.62 | 18.56 | dragon | 193.151.160.18 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.893 | 0.816 | 228 | 10000 | prefer |
| dragon2 | 0.771 | 0.737 | 19 | 10000 | prefer |
| mheidari-all | 0.767 | 1.0 | 12 | 14632 | prefer |
| Surfboard-tg-mixed | 0.391 | 1.0 | 2 | 8258 | observe |
| dragon3 | 0.362 | 1.0 | 3 | 100 | observe |
| ermaozi-get_subscribe | 0.268 | 1.0 | 1 | 326 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4899 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3999 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12859 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5317 | observe |
| barry-far-vless | 0.255 | None | 0 | 5538 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4470 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| Au1rxx-base64 | 0.245 | None | 0 | 1741 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 30 |
| 204 | ProxyError | - | 6 |
| 204 | TimeoutError | - | 4 |
| 204 | ClientOSError | - | 3 |
| speed | ClientOSError | - | 3 |
| cn-block | ClientOSError | - | 2 |
| speed | TimeoutError | - | 2 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | True | 49 | 20 | 0.5 |
| global | False | 222 | 218 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
