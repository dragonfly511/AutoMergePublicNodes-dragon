# AutoNodes 每日报告

生成时间：2026-12-10 03:27:13

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 90/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/88 |
| 原始节点数 | 99609 |
| 去重后节点数 | 35178 |
| TCP 可达数 | 3000 |
| 真测通过数 | 160 |
| verified 输出数 | 49 |
| global 输出数 | 163 |
| all 输出数 | 35178 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 22.3 |
| fetch | 5.9 |
| generate | 11.4 |
| geo | 0.9 |
| probe | 68.3 |
| real_test | 48.5 |
| tcp | 68.9 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 5 | 4 | 1 | 80.0% |
| hysteria2 | 25 | 25 | 0 | 100.0% |
| shadowsocks | 58 | 52 | 6 | 89.7% |
| socks | 5 | 5 | 0 | 100.0% |
| trojan | 1 | 1 | 0 | 100.0% |
| vless | 167 | 78 | 89 | 46.7% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 47 |
| speed:ClientOSError | 22 |
| geo:ClientOSError | 14 |
| 204:ProxyError | 4 |
| 204:ClientOSError | 3 |
| cn-block:ClientOSError | 3 |
| 204:TimeoutError | 2 |
| speed:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 6408 |
| ConnectionRefusedError | 1128 |
| gaierror | 478 |
| OSError | 422 |
| SSRFBlocked | 5 |
| ConnectionResetError | 2 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| Surfboard-tg-mixed | 0.96 | prefer | 23 | 0.913 | 8288 |
| dragon2 | 0.919 | prefer | 29 | 0.862 | 10000 |
| dragon | 0.64 | observe | 180 | 0.561 | 10000 |
| mheidari-all | 0.594 | observe | 18 | 0.556 | 15585 |
| Au1rxx-base64 | 0.535 | observe | 9 | 0.778 | 1689 |
| dragon3 | 0.259 | observe | 1 | 1.0 | 100 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4772 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12417 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5358 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| ermaozi-get_subscribe | 0.141 | observe | 1 | 0.0 | 0 | 330 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 469 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 464 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 347 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 325 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 324 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 316 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 294 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 289 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 213 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 200 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| ermaozi-get_subscribe | 0.0 | 0 | 1 | 1 |
| mheidari-all | 0.556 | 10 | 8 | 18 |
| dragon | 0.561 | 101 | 79 | 180 |
| Au1rxx-base64 | 0.778 | 7 | 2 | 9 |
| dragon2 | 0.862 | 25 | 4 | 29 |
| Surfboard-tg-mixed | 0.913 | 21 | 2 | 23 |
| dragon3 | 1.0 | 1 | 0 | 1 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 15585 | yes | 4.11 | 0 |
| SoliSpirit-all | 12417 | yes | 1.79 | 0 |
| dragon | 10000 | yes | 5.3 | 0 |
| dragon2 | 10000 | yes | 3.71 | 0 |
| Surfboard-tg-mixed | 8288 | yes | 2.76 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.3 | 0 |
| barry-far-vless | 5533 | yes | 1.25 | 0 |
| Surfboard-tg-vless | 5358 | yes | 2.6 | 0 |
| 10ium-ScrapeCategorize-Vless | 4772 | yes | 1.04 | 0 |
| mahdibland-V2RayAggregator | 4427 | yes | 1.29 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 47 |
| speed | 23 |
| geo | 14 |
| 204 | 9 |
| cn-block | 3 |
