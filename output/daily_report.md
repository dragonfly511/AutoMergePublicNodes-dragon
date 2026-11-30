# AutoNodes 每日报告

生成时间：2026-11-30 08:49:39

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 89/110 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 1/90 |
| 原始节点数 | 98032 |
| 去重后节点数 | 32940 |
| TCP 可达数 | 3000 |
| 真测通过数 | 248 |
| verified 输出数 | 18 |
| global 输出数 | 251 |
| all 输出数 | 32940 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 21.1 |
| fetch | 6.3 |
| generate | 12.9 |
| geo | 1.1 |
| probe | 83.3 |
| real_test | 61.1 |
| tcp | 83.8 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 2 | 1 | 1 | 50.0% |
| hysteria2 | 13 | 11 | 2 | 84.6% |
| shadowsocks | 296 | 232 | 64 | 78.4% |
| socks | 7 | 4 | 3 | 57.1% |
| trojan | 2 | 1 | 1 | 50.0% |
| vless | 5 | 3 | 2 | 60.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 53 |
| speed:TimeoutError | 6 |
| speed:ClientOSError | 4 |
| cn-block:TimeoutError | 4 |
| cn-block:ClientOSError | 3 |
| 204:ClientOSError | 2 |
| 204:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 6777 |
| ConnectionRefusedError | 993 |
| OSError | 241 |
| gaierror | 232 |
| SSRFBlocked | 3 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.862 | prefer | 305 | 0.784 | 10000 |
| ermaozi | 0.375 | observe | 3 | 1.0 | 427 |
| mheidari-all | 0.349 | observe | 3 | 0.667 | 14114 |
| dragon2 | 0.335 | observe | 1 | 1.0 | 10000 |
| xiaoji235-airport-v2ray-all | 0.335 | observe | 1 | 1.0 | 6752 |
| dragon3 | 0.297 | observe | 5 | 0.6 | 100 |
| tg-LonUp_M | 0.262 | observe | 1 | 1.0 | 169 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4864 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11872 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 11 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-DirectVPN | 0.175 | observe | 0 | None | 0 | 12 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 455 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 450 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 333 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 311 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 310 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 302 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 280 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 275 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 199 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 186 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| Surfboard-tg-mixed | 0.25 | 1 | 3 | 4 |
| ermaozi-get_subscribe | 0.5 | 1 | 1 | 2 |
| dragon3 | 0.6 | 3 | 2 | 5 |
| mheidari-all | 0.667 | 2 | 1 | 3 |
| dragon | 0.784 | 239 | 66 | 305 |
| tg-LonUp_M | 1.0 | 1 | 0 | 1 |
| xiaoji235-airport-v2ray-all | 1.0 | 1 | 0 | 1 |
| dragon2 | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 3 | 0 | 3 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14114 | yes | 4.42 | 0 |
| SoliSpirit-all | 11872 | yes | 1.96 | 0 |
| dragon | 10000 | yes | 5.73 | 0 |
| dragon2 | 10000 | yes | 4.0 | 0 |
| Surfboard-tg-mixed | 8271 | yes | 2.39 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.7 | 0 |
| barry-far-vless | 5597 | yes | 1.19 | 0 |
| Surfboard-tg-vless | 5416 | yes | 2.54 | 0 |
| 10ium-ScrapeCategorize-Vless | 4864 | yes | 1.41 | 0 |
| mahdibland-V2RayAggregator | 4457 | yes | 1.63 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 53 |
| speed | 10 |
| cn-block | 7 |
| 204 | 3 |
