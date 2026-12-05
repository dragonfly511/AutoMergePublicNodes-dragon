# AutoNodes 每日报告

生成时间：2026-12-05 08:09:47

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 89/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 3/87 |
| 原始节点数 | 98282 |
| 去重后节点数 | 34450 |
| TCP 可达数 | 3000 |
| 真测通过数 | 226 |
| verified 输出数 | 19 |
| global 输出数 | 228 |
| all 输出数 | 34450 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 17.6 |
| fetch | 5.5 |
| generate | 11.1 |
| geo | 0.7 |
| probe | 75.6 |
| real_test | 39.8 |
| tcp | 65.9 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 4 | 3 | 1 | 75.0% |
| hysteria2 | 18 | 16 | 2 | 88.9% |
| shadowsocks | 203 | 190 | 13 | 93.6% |
| socks | 3 | 3 | 0 | 100.0% |
| trojan | 1 | 1 | 0 | 100.0% |
| vless | 24 | 15 | 9 | 62.5% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 17 |
| 204:TimeoutError | 3 |
| cn-block:ClientOSError | 3 |
| 204:ClientOSError | 1 |
| 204:ProxyError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 5839 |
| ConnectionRefusedError | 1355 |
| gaierror | 558 |
| OSError | 380 |
| SSRFBlocked | 4 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon2 | 1.0 | prefer | 24 | 0.958 | 9934 |
| dragon | 0.973 | prefer | 195 | 0.897 | 10000 |
| mheidari-all | 0.853 | prefer | 20 | 0.8 | 14776 |
| dragon3 | 0.588 | observe | 9 | 1.0 | 100 |
| ermaozi | 0.375 | observe | 3 | 1.0 | 428 |
| xiaoji235-airport-v2ray-all | 0.335 | observe | 1 | 1.0 | 6752 |
| tg-proxy_mtm | 0.267 | observe | 1 | 1.0 | 302 |
| ripaojiedian-freenode | 0.256 | observe | 1 | 1.0 | 23 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4685 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 11 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |
| tg-ShadowsocksM | 0.175 | observe | 0 | None | 0 | 4 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 461 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 456 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 339 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 317 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 316 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 308 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 286 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 281 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 205 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 192 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| mheidari-all | 0.8 | 16 | 4 | 20 |
| dragon | 0.897 | 175 | 20 | 195 |
| dragon2 | 0.958 | 23 | 1 | 24 |
| tg-proxy_mtm | 1.0 | 1 | 0 | 1 |
| ripaojiedian-freenode | 1.0 | 1 | 0 | 1 |
| xiaoji235-airport-v2ray-all | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 3 | 0 | 3 |
| dragon3 | 1.0 | 9 | 0 | 9 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14776 | yes | 3.88 | 0 |
| SoliSpirit-all | 11912 | yes | 1.61 | 0 |
| dragon | 10000 | yes | 5.07 | 0 |
| dragon2 | 9934 | yes | 3.52 | 0 |
| Surfboard-tg-mixed | 8216 | yes | 2.04 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.34 | 0 |
| barry-far-vless | 5528 | yes | 0.84 | 0 |
| Surfboard-tg-vless | 5315 | yes | 2.35 | 0 |
| 10ium-ScrapeCategorize-Vless | 4685 | yes | 0.49 | 0 |
| mahdibland-V2RayAggregator | 4437 | yes | 1.79 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 17 |
| 204 | 5 |
| cn-block | 3 |
