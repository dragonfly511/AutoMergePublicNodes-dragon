# AutoNodes 每日报告

生成时间：2026-11-28 20:26:13

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 89/110 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 1/90 |
| 原始节点数 | 98320 |
| 去重后节点数 | 33273 |
| TCP 可达数 | 3000 |
| 真测通过数 | 218 |
| verified 输出数 | 18 |
| global 输出数 | 224 |
| all 输出数 | 33273 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 19.7 |
| fetch | 6.3 |
| generate | 11.8 |
| geo | 1.4 |
| probe | 82.7 |
| real_test | 50.3 |
| tcp | 90.7 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 1 | 1 | 0 | 100.0% |
| hysteria2 | 10 | 9 | 1 | 90.0% |
| shadowsocks | 240 | 195 | 45 | 81.2% |
| socks | 8 | 6 | 2 | 75.0% |
| vless | 27 | 13 | 14 | 48.1% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 42 |
| speed:TimeoutError | 5 |
| 204:TimeoutError | 4 |
| cn-block:ClientOSError | 4 |
| cn-block:TimeoutError | 4 |
| geo:ClientOSError | 1 |
| geo:TimeoutError | 1 |
| speed:ClientOSError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7047 |
| ConnectionRefusedError | 1009 |
| OSError | 254 |
| gaierror | 194 |
| SSRFBlocked | 3 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.86 | prefer | 257 | 0.782 | 10000 |
| Surfboard-tg-mixed | 0.57 | observe | 11 | 0.727 | 8381 |
| dragon2 | 0.547 | observe | 9 | 0.778 | 9911 |
| mheidari-all | 0.335 | observe | 1 | 1.0 | 14375 |
| xiaoji235-airport-v2ray-all | 0.335 | observe | 1 | 1.0 | 6752 |
| tg-LonUp_M | 0.318 | observe | 2 | 1.0 | 169 |
| dragon3 | 0.273 | observe | 3 | 0.667 | 100 |
| ermaozi | 0.272 | observe | 1 | 1.0 | 430 |
| ermaozi-get_subscribe | 0.269 | observe | 1 | 1.0 | 346 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4978 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 452 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 447 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 330 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 308 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 307 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 299 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 277 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 272 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 196 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 183 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon3 | 0.667 | 2 | 1 | 3 |
| Surfboard-tg-mixed | 0.727 | 8 | 3 | 11 |
| dragon2 | 0.778 | 7 | 2 | 9 |
| dragon | 0.782 | 201 | 56 | 257 |
| mheidari-all | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 1 | 0 | 1 |
| xiaoji235-airport-v2ray-all | 1.0 | 1 | 0 | 1 |
| ermaozi-get_subscribe | 1.0 | 1 | 0 | 1 |
| tg-LonUp_M | 1.0 | 2 | 0 | 2 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14375 | yes | 4.39 | 0 |
| SoliSpirit-all | 11771 | yes | 1.96 | 0 |
| dragon | 10000 | yes | 5.61 | 0 |
| dragon2 | 9911 | yes | 4.03 | 0 |
| Surfboard-tg-mixed | 8381 | yes | 2.57 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.49 | 0 |
| barry-far-vless | 5545 | yes | 0.55 | 0 |
| Surfboard-tg-vless | 5365 | yes | 2.96 | 0 |
| 10ium-ScrapeCategorize-Vless | 4978 | yes | 0.9 | 0 |
| mahdibland-V2RayAggregator | 4526 | yes | 2.09 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 42 |
| cn-block | 8 |
| speed | 6 |
| 204 | 4 |
| geo | 2 |
