# AutoNodes 每日报告

生成时间：2026-12-07 08:42:22

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 88/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 1/89 |
| 原始节点数 | 99706 |
| 去重后节点数 | 33624 |
| TCP 可达数 | 3000 |
| 真测通过数 | 271 |
| verified 输出数 | 13 |
| global 输出数 | 273 |
| all 输出数 | 33624 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 19.7 |
| fetch | 7.4 |
| generate | 14.5 |
| geo | 1.7 |
| probe | 87.2 |
| real_test | 50.7 |
| tcp | 89.6 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 1 | 1 | 0 | 100.0% |
| hysteria2 | 15 | 12 | 3 | 80.0% |
| shadowsocks | 309 | 252 | 57 | 81.6% |
| socks | 6 | 6 | 0 | 100.0% |
| trojan | 3 | 1 | 2 | 33.3% |
| vless | 9 | 5 | 4 | 55.6% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 48 |
| speed:TimeoutError | 4 |
| speed:ClientOSError | 2 |
| 204:TimeoutError | 2 |
| 204:ClientOSError | 2 |
| geo:ClientOSError | 2 |
| cn-block:ClientOSError | 1 |
| cn-block:TimeoutError | 1 |
| geo:TimeoutError | 1 |
| 204:ProxyError | 1 |
| speed:status | 1 |
| speed:ProxyError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7174 |
| ConnectionRefusedError | 1041 |
| OSError | 236 |
| gaierror | 190 |
| SSRFBlocked | 4 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.886 | prefer | 322 | 0.807 | 10000 |
| dragon2 | 0.474 | observe | 10 | 0.6 | 10000 |
| ermaozi | 0.458 | observe | 5 | 1.0 | 475 |
| dragon3 | 0.404 | observe | 4 | 1.0 | 100 |
| mheidari-all | 0.335 | observe | 1 | 1.0 | 15217 |
| tg-oneclickvpnkeys | 0.259 | observe | 1 | 1.0 | 103 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4731 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12176 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8516 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-golestan_vpn | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 12 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 465 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 460 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 343 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 321 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 320 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 312 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 290 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 285 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 209 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 196 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon2 | 0.6 | 6 | 4 | 10 |
| dragon | 0.807 | 260 | 62 | 322 |
| mheidari-all | 1.0 | 1 | 0 | 1 |
| tg-oneclickvpnkeys | 1.0 | 1 | 0 | 1 |
| dragon3 | 1.0 | 4 | 0 | 4 |
| ermaozi | 1.0 | 5 | 0 | 5 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 15217 | yes | 4.01 | 0 |
| SoliSpirit-all | 12176 | yes | 3.4 | 0 |
| dragon | 10000 | yes | 6.72 | 0 |
| dragon2 | 10000 | yes | 4.87 | 0 |
| Surfboard-tg-mixed | 8516 | yes | 3.56 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.81 | 0 |
| barry-far-vless | 5629 | yes | 1.39 | 0 |
| Surfboard-tg-vless | 5418 | yes | 2.85 | 0 |
| 10ium-ScrapeCategorize-Vless | 4731 | yes | 1.22 | 0 |
| mahdibland-V2RayAggregator | 4473 | yes | 2.6 | 0 |

## 趋势报警

| 类型 | 信息 |
| --- | --- |
| verified_downtrend_4_runs | verified output decreased for 4 consecutive runs |

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 48 |
| speed | 8 |
| 204 | 5 |
| geo | 3 |
| cn-block | 2 |
