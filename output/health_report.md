# AutoNodes 健康报告

## 总览

| 指标 | 数值 |
| --- | --- |
| 版本 | 2.4.0 |
| 更新时间 | 2026-12-08 18:54:32 |
| 运行耗时 | 242.5s |
| 订阅源总数 | 110 |
| 健康订阅源 | 89 |
| 原始节点 | 99238 |
| 去重后节点 | 34886 |
| TCP 可达 | 3000 |
| 真实可用 | 199 |
| Verified 输出 | 13 |
| Global 输出 | 200 |
| All 输出 | 34886 |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| fetch | 6.2 |
| geo | 0.8 |
| tcp | 77.7 |
| probe | 72.9 |
| real_test | 51.6 |
| china_check | 22.6 |
| write_verified | 0.0 |
| generate | 10.7 |

## 协议分布

| 协议 | 数量 |
| --- | --- |
| vless | 56749 |
| vmess | 22375 |
| shadowsocks | 11041 |
| trojan | 6664 |
| hysteria2 | 1957 |
| shadowsocksr | 143 |
| http | 138 |
| socks | 80 |
| anytls | 46 |
| hysteria | 24 |
| tuic | 21 |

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
| 87.95 | shadowsocks | 301.1 | 21.4 | 20.81 | 14.2 | 9.99 | 11.68 | 15.92 | dragon | 23.150.152.38 |
| 86.33 | shadowsocks | 267.2 | 5.2 | 21.59 | 14.8 | 10.0 | 11.68 | 15.92 | dragon | 137.184.89.151 |
| 85.9 | shadowsocks | 284.4 | 1.3 | 21.2 | 14.95 | 9.84 | 11.68 | 15.92 | dragon | 173.244.56.6 |
| 85.8 | shadowsocks | 282.2 | 0.5 | 21.25 | 14.98 | 9.83 | 11.68 | 15.92 | dragon | 173.244.56.9 |
| 85.59 | shadowsocks | 288.4 | 3.1 | 21.1 | 14.88 | 9.91 | 11.68 | 15.92 | dragon | 169.197.142.68 |
| 85.35 | shadowsocks | 279.3 | 6.0 | 21.31 | 14.77 | 9.86 | 11.68 | 15.92 | dragon | 95.215.201.18 |
| 85.21 | trojan | 269.0 | 8.9 | 21.55 | 14.67 | 10.0 | 10.0 | 15.92 | dragon | 176.122.173.224 |
| 81.4 | shadowsocks | 368.2 | 0.9 | 19.25 | 14.97 | 10.0 | 11.68 | 15.92 | dragon | 108.181.88.2 |
| 81.21 | shadowsocks | 406.5 | 1.4 | 18.37 | 14.95 | 10.0 | 11.68 | 15.92 | dragon | 38.64.138.135 |
| 81.08 | shadowsocks | 366.9 | 0.3 | 19.28 | 14.99 | 9.57 | 11.68 | 15.92 | dragon | 149.40.57.138 |
| 80.93 | shadowsocks | 374.3 | 0.2 | 19.11 | 14.99 | 10.0 | 11.68 | 15.92 | dragon | 67.220.73.247 |
| 80.6 | hysteria2 | 230.4 | 4.3 | 22.44 | 14.84 | 0.0 | 13.5 | 15.92 | dragon | 179.254.186.152 |
| 80.54 | shadowsocks | 387.8 | 1.8 | 18.8 | 14.93 | 9.58 | 11.68 | 15.92 | dragon | 185.215.132.18 |
| 80.52 | shadowsocks | 364.7 | 0.4 | 19.34 | 14.98 | 9.61 | 11.68 | 15.92 | dragon | 38.121.43.18 |
| 80.42 | shadowsocks | 388.6 | 0.4 | 18.78 | 14.99 | 9.56 | 11.68 | 15.92 | dragon | 185.215.132.9 |
| 80.34 | shadowsocks | 387.3 | 1.8 | 18.81 | 14.93 | 9.56 | 11.68 | 15.92 | dragon | 193.151.163.18 |
| 80.3 | shadowsocks | 387.0 | 0.2 | 18.82 | 14.99 | 9.52 | 11.68 | 15.92 | dragon | 38.22.17.219 |
| 80.3 | shadowsocks | 425.6 | 0.1 | 17.93 | 15.0 | 9.61 | 11.68 | 15.92 | dragon | 38.121.43.225 |
| 80.24 | shadowsocks | 398.2 | 0.5 | 18.56 | 14.98 | 9.64 | 11.68 | 15.92 | dragon | 45.86.51.18 |
| 80.14 | shadowsocks | 405.8 | 1.4 | 18.39 | 14.95 | 9.64 | 11.68 | 15.92 | dragon | 185.230.230.18 |

## 来源质量排行

| 来源 | 评分 | 通过率 | 测试数 | 解析节点 | 建议 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.901 | 0.824 | 199 | 10000 | prefer |
| tg-LonUp_M | 0.484 | 1.0 | 6 | 172 | observe |
| dragon2 | 0.458 | 0.375 | 72 | 9975 | observe |
| mheidari-all | 0.335 | 1.0 | 1 | 15261 | observe |
| dragon3 | 0.324 | 0.75 | 4 | 100 | observe |
| tg-oneclickvpnkeys | 0.315 | 1.0 | 2 | 106 | observe |
| ermaozi-get_subscribe | 0.269 | 1.0 | 1 | 347 | observe |
| 10ium-ScrapeCategorize-Vless | 0.255 | None | 0 | 4804 | observe |
| MatinGhanbari-all-sub | 0.255 | None | 0 | 3999 | observe |
| SoliSpirit-all | 0.255 | None | 0 | 12253 | observe |
| Surfboard-tg-vless | 0.255 | None | 0 | 5244 | observe |
| barry-far-vless | 0.255 | None | 0 | 5458 | observe |
| mahdibland-V2RayAggregator | 0.255 | None | 0 | 4516 | observe |
| xiaoji235-airport-v2ray-all | 0.255 | None | 0 | 6752 | observe |
| ninja-vless | 0.247 | None | 0 | 1791 | observe |

## 真实测试失败原因

| 目标 | 原因 | 状态/值 | 数量 |
| --- | --- | --- | --- |
| test_one_timeout | 15.0s | - | 70 |
| speed | TimeoutError | - | 4 |
| 204 | TimeoutError | - | 3 |
| 204 | ProxyError | - | 2 |
| cn-block | ProxyError | - | 1 |
| cn-block | TimeoutError | - | 1 |
| 204 | ClientOSError | - | 1 |

## 输出保护

| 前缀 | 是否保留旧输出 | 上一轮数量 | 本轮建议数量 | 保护比例 |
| --- | --- | --- | --- | --- |
| verified | False | 17 | 13 | - |
| global | False | 300 | 200 | - |

---

此文件由 `core.report.write_health_report()` 自动生成。
