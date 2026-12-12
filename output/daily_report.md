# AutoNodes 每日报告

生成时间：2026-12-12 09:52:12

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 90/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 3/87 |
| 原始节点数 | 99338 |
| 去重后节点数 | 34026 |
| TCP 可达数 | 3000 |
| 真测通过数 | 217 |
| verified 输出数 | 49 |
| global 输出数 | 218 |
| all 输出数 | 34026 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 22.1 |
| fetch | 7.6 |
| generate | 14.8 |
| geo | 1.4 |
| probe | 87.9 |
| real_test | 43.9 |
| tcp | 88.9 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 3 | 3 | 0 | 100.0% |
| hysteria2 | 15 | 14 | 1 | 93.3% |
| shadowsocks | 225 | 184 | 41 | 81.8% |
| socks | 1 | 1 | 0 | 100.0% |
| vless | 24 | 16 | 8 | 66.7% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 30 |
| 204:ProxyError | 6 |
| 204:TimeoutError | 4 |
| 204:ClientOSError | 3 |
| speed:ClientOSError | 3 |
| cn-block:ClientOSError | 2 |
| speed:TimeoutError | 2 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7141 |
| ConnectionRefusedError | 1055 |
| OSError | 239 |
| gaierror | 176 |
| SSRFBlocked | 3 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.893 | prefer | 228 | 0.816 | 10000 |
| dragon2 | 0.771 | prefer | 19 | 0.737 | 10000 |
| mheidari-all | 0.767 | prefer | 12 | 1.0 | 14632 |
| Surfboard-tg-mixed | 0.391 | observe | 2 | 1.0 | 8258 |
| dragon3 | 0.362 | observe | 3 | 1.0 | 100 |
| ermaozi-get_subscribe | 0.268 | observe | 1 | 1.0 | 326 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4899 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3999 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12859 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5317 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.096 | observe | 3 | 0.0 | 0 | 170 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 7 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-DirectVPN | 0.175 | observe | 0 | None | 0 | 12 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 472 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 467 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 350 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 328 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 327 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 319 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 297 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 292 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 216 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 203 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.0 | 0 | 3 | 3 |
| dragon2 | 0.737 | 14 | 5 | 19 |
| dragon | 0.816 | 186 | 42 | 228 |
| ermaozi-get_subscribe | 1.0 | 1 | 0 | 1 |
| Surfboard-tg-mixed | 1.0 | 2 | 0 | 2 |
| dragon3 | 1.0 | 3 | 0 | 3 |
| mheidari-all | 1.0 | 12 | 0 | 12 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14632 | yes | 5.52 | 0 |
| SoliSpirit-all | 12859 | yes | 3.66 | 0 |
| dragon | 10000 | yes | 7.07 | 0 |
| dragon2 | 10000 | yes | 5.04 | 0 |
| Surfboard-tg-mixed | 8258 | yes | 3.32 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.98 | 0 |
| barry-far-vless | 5538 | yes | 1.27 | 0 |
| Surfboard-tg-vless | 5317 | yes | 3.06 | 0 |
| 10ium-ScrapeCategorize-Vless | 4899 | yes | 3.02 | 0 |
| mahdibland-V2RayAggregator | 4470 | yes | 2.58 | 0 |

## 趋势报警

| 类型 | 信息 |
| --- | --- |
| output_guard_preserved | output shrink guard preserved previous files |

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 30 |
| 204 | 13 |
| speed | 5 |
| cn-block | 2 |
