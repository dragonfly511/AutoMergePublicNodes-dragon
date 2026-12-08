# AutoNodes 每日报告

生成时间：2026-12-08 18:54:52

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 88/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 1/89 |
| 原始节点数 | 99238 |
| 去重后节点数 | 34886 |
| TCP 可达数 | 3000 |
| 真测通过数 | 199 |
| verified 输出数 | 13 |
| global 输出数 | 200 |
| all 输出数 | 34886 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 22.6 |
| fetch | 6.2 |
| generate | 10.7 |
| geo | 0.8 |
| probe | 72.9 |
| real_test | 51.6 |
| tcp | 77.7 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 2 | 2 | 0 | 100.0% |
| hysteria2 | 19 | 18 | 1 | 94.7% |
| shadowsocks | 251 | 173 | 78 | 68.9% |
| socks | 6 | 5 | 1 | 83.3% |
| trojan | 2 | 2 | 0 | 100.0% |
| vless | 6 | 4 | 2 | 66.7% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 70 |
| speed:TimeoutError | 4 |
| 204:TimeoutError | 3 |
| 204:ProxyError | 2 |
| cn-block:ProxyError | 1 |
| cn-block:TimeoutError | 1 |
| 204:ClientOSError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 6481 |
| ConnectionRefusedError | 1107 |
| OSError | 409 |
| gaierror | 409 |
| ConnectionResetError | 4 |
| SSRFBlocked | 4 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.901 | prefer | 199 | 0.824 | 10000 |
| tg-LonUp_M | 0.484 | observe | 6 | 1.0 | 172 |
| dragon2 | 0.458 | observe | 72 | 0.375 | 9975 |
| mheidari-all | 0.335 | observe | 1 | 1.0 | 15261 |
| dragon3 | 0.324 | observe | 4 | 0.75 | 100 |
| tg-oneclickvpnkeys | 0.315 | observe | 2 | 1.0 | 106 |
| ermaozi-get_subscribe | 0.269 | observe | 1 | 1.0 | 347 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4804 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3999 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12253 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-golestan_vpn | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 10 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 467 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 462 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 345 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 323 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 322 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 314 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 292 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 287 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 211 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 198 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| Surfboard-tg-mixed | 0.0 | 0 | 1 | 1 |
| dragon2 | 0.375 | 27 | 45 | 72 |
| dragon3 | 0.75 | 3 | 1 | 4 |
| dragon | 0.824 | 164 | 35 | 199 |
| mheidari-all | 1.0 | 1 | 0 | 1 |
| ermaozi-get_subscribe | 1.0 | 1 | 0 | 1 |
| tg-oneclickvpnkeys | 1.0 | 2 | 0 | 2 |
| tg-LonUp_M | 1.0 | 6 | 0 | 6 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 15261 | yes | 4.14 | 0 |
| SoliSpirit-all | 12253 | yes | 2.28 | 0 |
| dragon | 10000 | yes | 5.4 | 0 |
| dragon2 | 9975 | yes | 3.79 | 0 |
| Surfboard-tg-mixed | 8334 | yes | 3.4 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.87 | 0 |
| barry-far-vless | 5458 | yes | 1.2 | 0 |
| Surfboard-tg-vless | 5244 | yes | 2.66 | 0 |
| 10ium-ScrapeCategorize-Vless | 4804 | yes | 1.06 | 0 |
| mahdibland-V2RayAggregator | 4516 | yes | 1.39 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 70 |
| 204 | 6 |
| speed | 4 |
| cn-block | 2 |
