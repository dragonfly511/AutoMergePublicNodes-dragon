# AutoNodes 每日报告

生成时间：2026-12-01 02:46:38

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 88/110 |
| 清理建议：禁用/降权 | 19/1 |
| 清理建议：优先/观察 | 2/88 |
| 原始节点数 | 98975 |
| 去重后节点数 | 33628 |
| TCP 可达数 | 3000 |
| 真测通过数 | 329 |
| verified 输出数 | 31 |
| global 输出数 | 300 |
| all 输出数 | 33628 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 29.4 |
| fetch | 6.6 |
| generate | 13.3 |
| geo | 1.5 |
| probe | 76.3 |
| real_test | 62.7 |
| tcp | 90.4 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 1 | 1 | 0 | 100.0% |
| hysteria2 | 24 | 22 | 2 | 91.7% |
| shadowsocks | 315 | 258 | 57 | 81.9% |
| socks | 6 | 3 | 3 | 50.0% |
| trojan | 1 | 1 | 0 | 100.0% |
| vless | 145 | 47 | 98 | 32.4% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 94 |
| speed:status | 23 |
| speed:ClientOSError | 16 |
| speed:TimeoutError | 7 |
| geo:ClientOSError | 6 |
| 204:TimeoutError | 6 |
| 204:ProxyError | 3 |
| cn-block:ClientOSError | 2 |
| cn-block:TimeoutError | 2 |
| speed:ProxyError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7335 |
| ConnectionRefusedError | 972 |
| OSError | 236 |
| gaierror | 192 |
| SSRFBlocked | 3 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.806 | prefer | 417 | 0.727 | 10000 |
| mheidari-all | 0.784 | prefer | 14 | 0.929 | 14630 |
| dragon3 | 0.404 | observe | 4 | 1.0 | 100 |
| dragon2 | 0.401 | observe | 7 | 0.571 | 10000 |
| Surfboard-tg-mixed | 0.349 | observe | 3 | 0.667 | 8271 |
| ermaozi-get_subscribe | 0.27 | observe | 1 | 1.0 | 365 |
| xiaoji235-airport-v2ray-all | 0.259 | observe | 3 | 0.333 | 6752 |
| ripaojiedian-freenode | 0.256 | observe | 1 | 1.0 | 20 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4881 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| Au1rxx-base64 | 0.146 | downweight | 39 | 0.051 | 0 | 1830 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 456 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 451 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 334 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 312 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 311 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 303 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 281 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 276 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 200 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 187 | 连续死亡次数 >= 2 |
| downweight | Au1rxx-base64 | 0.146 | 39 | 0.051 | 0 | 已测数量 >= 5 且评分偏低 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| ninja-vless | 0.0 | 0 | 1 | 1 |
| Au1rxx-base64 | 0.051 | 2 | 37 | 39 |
| xiaoji235-airport-v2ray-all | 0.333 | 1 | 2 | 3 |
| ermaozi | 0.5 | 1 | 1 | 2 |
| dragon2 | 0.571 | 4 | 3 | 7 |
| Surfboard-tg-mixed | 0.667 | 2 | 1 | 3 |
| dragon | 0.727 | 303 | 114 | 417 |
| mheidari-all | 0.929 | 13 | 1 | 14 |
| ripaojiedian-freenode | 1.0 | 1 | 0 | 1 |
| ermaozi-get_subscribe | 1.0 | 1 | 0 | 1 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14630 | yes | 1.1 | 0 |
| SoliSpirit-all | 12252 | yes | 2.66 | 0 |
| dragon | 10000 | yes | 5.95 | 0 |
| dragon2 | 10000 | yes | 4.59 | 0 |
| Surfboard-tg-mixed | 8271 | yes | 3.61 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.65 | 0 |
| barry-far-vless | 5596 | yes | 3.51 | 0 |
| Surfboard-tg-vless | 5416 | yes | 3.09 | 0 |
| 10ium-ScrapeCategorize-Vless | 4881 | yes | 2.13 | 0 |
| mahdibland-V2RayAggregator | 4461 | yes | 2.6 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 94 |
| speed | 47 |
| 204 | 9 |
| geo | 6 |
| cn-block | 4 |
