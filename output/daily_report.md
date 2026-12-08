# AutoNodes 每日报告

生成时间：2026-12-08 02:26:51

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 88/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/88 |
| 原始节点数 | 99263 |
| 去重后节点数 | 33767 |
| TCP 可达数 | 3000 |
| 真测通过数 | 320 |
| verified 输出数 | 17 |
| global 输出数 | 300 |
| all 输出数 | 33767 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 25.1 |
| fetch | 8.7 |
| generate | 17.8 |
| geo | 1.7 |
| probe | 96.0 |
| real_test | 67.3 |
| tcp | 91.5 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 1 | 1 | 0 | 100.0% |
| hysteria2 | 18 | 17 | 1 | 94.4% |
| shadowsocks | 323 | 252 | 71 | 78.0% |
| socks | 4 | 3 | 1 | 75.0% |
| trojan | 1 | 1 | 0 | 100.0% |
| vless | 96 | 49 | 47 | 51.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 62 |
| speed:status | 30 |
| cn-block:ClientOSError | 7 |
| speed:TimeoutError | 5 |
| geo:ClientOSError | 5 |
| speed:ClientOSError | 4 |
| 204:ClientOSError | 2 |
| 204:TimeoutError | 2 |
| cn-block:TimeoutError | 2 |
| speed:ClientPayloadError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7217 |
| ConnectionRefusedError | 1021 |
| OSError | 236 |
| gaierror | 196 |
| SSRFBlocked | 3 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.796 | prefer | 410 | 0.717 | 10000 |
| dragon2 | 0.77 | prefer | 15 | 0.867 | 10000 |
| mheidari-all | 0.557 | observe | 6 | 1.0 | 15198 |
| dragon3 | 0.404 | observe | 4 | 1.0 | 100 |
| ermaozi | 0.376 | observe | 3 | 1.0 | 446 |
| Surfboard-tg-mixed | 0.287 | observe | 2 | 0.5 | 8395 |
| ripaojiedian-freenode | 0.269 | observe | 3 | 0.667 | 17 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4750 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3999 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12161 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-golestan_vpn | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 11 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 466 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 461 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 344 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 322 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 321 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 313 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 291 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 286 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 210 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 197 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| Surfboard-tg-mixed | 0.5 | 1 | 1 | 2 |
| ripaojiedian-freenode | 0.667 | 2 | 1 | 3 |
| dragon | 0.717 | 294 | 116 | 410 |
| dragon2 | 0.867 | 13 | 2 | 15 |
| ermaozi | 1.0 | 3 | 0 | 3 |
| dragon3 | 1.0 | 4 | 0 | 4 |
| mheidari-all | 1.0 | 6 | 0 | 6 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 15198 | yes | 5.84 | 0 |
| SoliSpirit-all | 12161 | yes | 3.66 | 0 |
| dragon | 10000 | yes | 8.13 | 0 |
| dragon2 | 10000 | yes | 5.37 | 0 |
| Surfboard-tg-mixed | 8395 | yes | 4.32 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.01 | 0 |
| barry-far-vless | 5572 | yes | 1.15 | 0 |
| Surfboard-tg-vless | 5364 | yes | 3.95 | 0 |
| 10ium-ScrapeCategorize-Vless | 4750 | yes | 0.95 | 0 |
| mahdibland-V2RayAggregator | 4516 | yes | 3.23 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 62 |
| speed | 40 |
| cn-block | 9 |
| geo | 5 |
| 204 | 4 |
