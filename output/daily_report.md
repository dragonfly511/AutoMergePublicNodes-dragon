# AutoNodes 每日报告

生成时间：2026-12-04 21:05:45

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 89/110 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 1/90 |
| 原始节点数 | 98395 |
| 去重后节点数 | 34146 |
| TCP 可达数 | 3000 |
| 真测通过数 | 278 |
| verified 输出数 | 23 |
| global 输出数 | 279 |
| all 输出数 | 34146 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 20.0 |
| fetch | 7.2 |
| generate | 14.1 |
| geo | 1.6 |
| probe | 86.3 |
| real_test | 58.4 |
| tcp | 87.3 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 2 | 2 | 0 | 100.0% |
| hysteria2 | 13 | 10 | 3 | 76.9% |
| shadowsocks | 234 | 206 | 28 | 88.0% |
| trojan | 1 | 1 | 0 | 100.0% |
| vless | 74 | 58 | 16 | 78.4% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 37 |
| 204:TimeoutError | 3 |
| 204:ClientOSError | 2 |
| 204:ProxyError | 2 |
| cn-block:ClientOSError | 1 |
| speed:ClientOSError | 1 |
| speed:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7453 |
| ConnectionRefusedError | 1204 |
| OSError | 236 |
| gaierror | 232 |
| SSRFBlocked | 4 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.941 | prefer | 300 | 0.863 | 10000 |
| dragon2 | 0.633 | observe | 14 | 0.714 | 10000 |
| dragon3 | 0.362 | observe | 3 | 1.0 | 100 |
| xiaoji235-airport-v2ray-all | 0.335 | observe | 1 | 1.0 | 6752 |
| ermaozi-get_subscribe | 0.324 | observe | 2 | 1.0 | 326 |
| mheidari-all | 0.32 | observe | 4 | 0.5 | 14595 |
| tg-proxy_mtm | 0.266 | observe | 1 | 1.0 | 283 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4685 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11978 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 6 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 460 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 455 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 338 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 316 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 315 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 307 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 285 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 280 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 204 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 191 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| mheidari-all | 0.5 | 2 | 2 | 4 |
| dragon2 | 0.714 | 10 | 4 | 14 |
| dragon | 0.863 | 259 | 41 | 300 |
| xiaoji235-airport-v2ray-all | 1.0 | 1 | 0 | 1 |
| tg-proxy_mtm | 1.0 | 1 | 0 | 1 |
| ermaozi-get_subscribe | 1.0 | 2 | 0 | 2 |
| dragon3 | 1.0 | 3 | 0 | 3 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14595 | yes | 5.08 | 0 |
| SoliSpirit-all | 11978 | yes | 2.62 | 0 |
| dragon | 10000 | yes | 6.6 | 0 |
| dragon2 | 10000 | yes | 4.61 | 0 |
| Surfboard-tg-mixed | 8051 | yes | 3.34 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.95 | 0 |
| barry-far-vless | 5685 | yes | 1.01 | 0 |
| Surfboard-tg-vless | 5477 | yes | 2.91 | 0 |
| 10ium-ScrapeCategorize-Vless | 4685 | yes | 1.35 | 0 |
| mahdibland-V2RayAggregator | 4437 | yes | 1.84 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 37 |
| 204 | 7 |
| speed | 2 |
| cn-block | 1 |
