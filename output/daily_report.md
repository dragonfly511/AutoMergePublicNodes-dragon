# AutoNodes 每日报告

生成时间：2026-12-05 20:48:37

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 89/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/88 |
| 原始节点数 | 98790 |
| 去重后节点数 | 34620 |
| TCP 可达数 | 3000 |
| 真测通过数 | 319 |
| verified 输出数 | 30 |
| global 输出数 | 300 |
| all 输出数 | 34620 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 28.7 |
| fetch | 8.7 |
| generate | 18.3 |
| geo | 1.4 |
| probe | 99.3 |
| real_test | 68.4 |
| tcp | 84.9 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 5 | 5 | 0 | 100.0% |
| hysteria2 | 27 | 22 | 5 | 81.5% |
| shadowsocks | 266 | 197 | 69 | 74.1% |
| trojan | 4 | 4 | 0 | 100.0% |
| vless | 110 | 90 | 20 | 81.8% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 59 |
| cn-block:ClientOSError | 11 |
| speed:TimeoutError | 8 |
| 204:TimeoutError | 5 |
| cn-block:TimeoutError | 4 |
| speed:ClientOSError | 3 |
| 204:ProxyError | 2 |
| speed:status | 1 |
| geo:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7036 |
| ConnectionRefusedError | 1177 |
| gaierror | 276 |
| OSError | 235 |
| SSRFBlocked | 4 |
| ConnectionResetError | 2 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.919 | prefer | 178 | 0.843 | 10000 |
| dragon2 | 0.758 | prefer | 203 | 0.68 | 10000 |
| mheidari-all | 0.679 | observe | 11 | 0.909 | 14828 |
| SoliSpirit-all | 0.629 | observe | 8 | 1.0 | 12238 |
| dragon3 | 0.553 | observe | 8 | 1.0 | 100 |
| ermaozi-get_subscribe | 0.412 | observe | 4 | 1.0 | 311 |
| tg-oneclickvpnkeys | 0.259 | observe | 1 | 1.0 | 108 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4657 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8216 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 7 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 462 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 457 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 340 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 318 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 317 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 309 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 287 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 282 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 206 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 193 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon2 | 0.68 | 138 | 65 | 203 |
| dragon | 0.843 | 150 | 28 | 178 |
| mheidari-all | 0.909 | 10 | 1 | 11 |
| tg-oneclickvpnkeys | 1.0 | 1 | 0 | 1 |
| ermaozi-get_subscribe | 1.0 | 4 | 0 | 4 |
| dragon3 | 1.0 | 8 | 0 | 8 |
| SoliSpirit-all | 1.0 | 8 | 0 | 8 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14828 | yes | 6.46 | 0 |
| SoliSpirit-all | 12238 | yes | 2.9 | 0 |
| dragon | 10000 | yes | 8.28 | 0 |
| dragon2 | 10000 | yes | 4.71 | 0 |
| Surfboard-tg-mixed | 8216 | yes | 3.89 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 3.13 | 0 |
| barry-far-vless | 5534 | yes | 1.69 | 0 |
| Surfboard-tg-vless | 5315 | yes | 3.63 | 0 |
| 10ium-ScrapeCategorize-Vless | 4657 | yes | 1.49 | 0 |
| mahdibland-V2RayAggregator | 4437 | yes | 2.84 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 59 |
| cn-block | 15 |
| speed | 12 |
| 204 | 7 |
| geo | 1 |
