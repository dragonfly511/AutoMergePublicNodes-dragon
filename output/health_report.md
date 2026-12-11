# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-11 15:30:45 |
| 运行耗时 | 261.7s |
| 订阅源总数 | 110 |
| 健康订阅源 | 90 |
| 原始节点 | 96552 |
| 去重后节点 | 34550 |
| TCP 可达 | 3000 |
| 真实可用 | 221 |
| Verified 输出 | 49 |
| Global 输出 | 222 |
| All 输出 | 34550 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 7.7 |
| geo | 1.4 |
| tcp | 81.7 |
| probe | 93.3 |
| real_test | 40.9 |
| china_check | 18.8 |
| generate | 17.9 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 55322 |
| vmess | 21620 |
| shadowsocks | 10824 |
| trojan | 6833 |
| hysteria2 | 1524 |
| shadowsocksr | 154 |
| http | 93 |
| socks | 82 |
| anytls | 54 |
| hysteria | 26 |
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
| 89.8 | shadowsocks | 320.5 | 4.1 | 20.36 | 14.85 | 7.46 | 12.81 | 18.82 | dragon | 38.107.226.140 |
| 87.51 | shadowsocks | 416.5 | 6.0 | 18.14 | 14.78 | 7.46 | 12.81 | 18.82 | dragon | 15.204.246.107 |
| 87.5 | hysteria2 | 331.9 | 13.5 | 20.09 | 14.49 | 5.89 | 13.27 | 18.82 | dragon | 66.94.121.46 |
| 87.44 | shadowsocks | 423.2 | 2.9 | 17.98 | 14.89 | 7.44 | 12.81 | 18.82 | dragon | 40.160.86.43 |
| 85.52 | shadowsocks | 501.0 | 0.2 | 16.18 | 14.99 | 7.22 | 12.81 | 18.82 | dragon | 135.148.42.13 |
| 84.83 | shadowsocks | 362.4 | 0.6 | 19.39 | 14.98 | 7.19 | 12.81 | 18.82 | dragon | 108.181.133.138 |
| 84.65 | shadowsocks | 352.5 | 0.4 | 19.62 | 14.99 | 5.95 | 12.81 | 18.82 | dragon | 185.215.132.9 |
| 84.55 | shadowsocks | 231.0 | 0.3 | 22.43 | 14.99 | 0.0 | 12.81 | 18.82 | dragon | 45.86.51.18 |
| 84.53 | shadowsocks | 230.3 | 1.4 | 22.45 | 14.95 | 0.0 | 12.81 | 18.82 | dragon | 185.230.230.18 |
| 84.45 | shadowsocks | 255.4 | 1.1 | 21.86 | 14.96 | 0.0 | 12.81 | 18.82 | dragon | 38.99.82.34 |
| 84.36 | shadowsocks | 238.4 | 0.8 | 22.26 | 14.97 | 0.0 | 12.81 | 18.82 | dragon | 138.197.89.234 |
| 84.3 | shadowsocks | 240.0 | 1.3 | 22.22 | 14.95 | 0.0 | 12.81 | 18.82 | dragon | 38.64.138.135 |
| 83.9 | shadowsocks | 248.2 | 7.1 | 22.03 | 14.74 | 0.0 | 12.81 | 18.82 | dragon | 193.151.163.18 |
| 83.45 | shadowsocks | 296.8 | 0.3 | 20.91 | 14.99 | 5.95 | 12.81 | 18.82 | dragon | 185.215.132.18 |
| 83.45 | shadowsocks | 356.8 | 5.6 | 19.52 | 14.79 | 7.42 | 12.81 | 18.82 | dragon | 15.204.246.111 |
| 83.33 | hysteria2 | 562.9 | 1.0 | 14.75 | 14.96 | 5.95 | 13.27 | 18.82 | dragon | 172.87.24.53 |
| 82.56 | shadowsocks | 353.5 | 6.8 | 19.59 | 14.74 | 6.57 | 12.81 | 18.82 | dragon | 51.79.64.198 |
| 82.33 | shadowsocks | 324.0 | 2.1 | 20.28 | 14.92 | 0.0 | 12.81 | 18.82 | dragon | 38.91.100.39 |
| 82.14 | shadowsocks | 303.9 | 3.4 | 20.74 | 14.87 | 0.0 | 12.81 | 18.82 | dragon | 193.151.160.18 |
| 82.07 | shadowsocks | 358.9 | 0.8 | 19.47 | 14.97 | 0.0 | 12.81 | 18.82 | dragon | 15.204.247.244 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.928 | 0.851 | 235 | 10000 | prefer |
| mheidari-all | 0.661 | 0.833 | 12 | 15121 | observe |
| Surfboard-tg-mixed | 0.557 | 1.0 | 6 | 8288 | observe |
| dragon2 | 0.421 | 0.667 | 6 | 9916 | observe |
| tg-LonUp_M | 0.365 | 1.0 | 3 | 163 | observe |
| ermaozi | 0.313 | 1.0 | 2 | 54 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4901 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3998 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12759 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5358 | observe |
| barry-far-vless | 0.255 | None | 0 | 5580 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4486 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |
| moneyfly1-collectSub | 0.222 | None | 0 | 1164 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 34 |
| 204 | TimeoutError | - | 2 |
| 204 | ClientOSError | - | 1 |
| cn-block | TimeoutError | - | 1 |
| 204 | ProxyError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | True | 49 | 20 | 0.5 |
| global | False | 300 | 222 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
