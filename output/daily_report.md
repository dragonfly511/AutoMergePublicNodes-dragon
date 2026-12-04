# AutoNodes 每日报告

生成时间：2026-12-04 08:09:44

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/110 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 1/90 |
| 原始节点数 | 98184 |
| 去重后节点数 | 34039 |
| TCP 可达数 | 3000 |
| 真测通过数 | 292 |
| verified 输出数 | 12 |
| global 输出数 | 297 |
| all 输出数 | 34039 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 35.6 |
| fetch | 6.8 |
| generate | 14.0 |
| geo | 1.2 |
| probe | 84.9 |
| real_test | 75.4 |
| tcp | 88.5 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| hysteria2 | 9 | 8 | 1 | 88.9% |
| shadowsocks | 285 | 225 | 60 | 78.9% |
| socks | 4 | 4 | 0 | 100.0% |
| vless | 106 | 58 | 48 | 54.7% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 76 |
| speed:TimeoutError | 8 |
| 204:ClientOSError | 6 |
| cn-block:ClientOSError | 5 |
| 204:TimeoutError | 3 |
| geo:ClientOSError | 2 |
| cn-block:ProxyError | 2 |
| geo:TimeoutError | 2 |
| 204:ProxyError | 2 |
| cn-block:TimeoutError | 2 |
| speed:ClientOSError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7436 |
| ConnectionRefusedError | 1237 |
| OSError | 241 |
| gaierror | 223 |
| SSRFBlocked | 3 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.93 | prefer | 231 | 0.853 | 10000 |
| dragon2 | 0.69 | observe | 80 | 0.613 | 10000 |
| mheidari-all | 0.586 | observe | 83 | 0.506 | 14788 |
| ermaozi | 0.418 | observe | 4 | 1.0 | 460 |
| xiaoji235-airport-v2ray-all | 0.335 | observe | 1 | 1.0 | 6752 |
| dragon3 | 0.273 | observe | 3 | 0.667 | 100 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4685 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11986 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8051 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| chromego_merge | 0.025 | observe | 0 | None | 1 | 0 |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| tg-V2SayFree | 0.128 | observe | 1 | 0.0 | 0 | 21 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 10 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 459 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 454 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 337 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 315 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 314 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 306 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 284 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 279 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 203 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 190 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| tg-V2SayFree | 0.0 | 0 | 1 | 1 |
| roosterkid-openproxylist-v2ray | 0.5 | 1 | 1 | 2 |
| mheidari-all | 0.506 | 42 | 41 | 83 |
| dragon2 | 0.613 | 49 | 31 | 80 |
| dragon3 | 0.667 | 2 | 1 | 3 |
| dragon | 0.853 | 197 | 34 | 231 |
| xiaoji235-airport-v2ray-all | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 4 | 0 | 4 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14788 | yes | 4.66 | 0 |
| SoliSpirit-all | 11986 | yes | 1.85 | 0 |
| dragon | 10000 | yes | 6.06 | 0 |
| dragon2 | 10000 | yes | 3.6 | 0 |
| Surfboard-tg-mixed | 8051 | yes | 2.8 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.06 | 0 |
| barry-far-vless | 5695 | yes | 1.57 | 0 |
| Surfboard-tg-vless | 5477 | yes | 2.41 | 0 |
| 10ium-ScrapeCategorize-Vless | 4685 | yes | 1.19 | 0 |
| mahdibland-V2RayAggregator | 4457 | yes | 1.5 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 76 |
| 204 | 11 |
| cn-block | 9 |
| speed | 9 |
| geo | 4 |
