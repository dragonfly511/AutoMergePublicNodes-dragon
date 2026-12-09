# AutoNodes 每日报告

生成时间：2026-12-09 11:48:15

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 90/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/88 |
| 原始节点数 | 98973 |
| 去重后节点数 | 34725 |
| TCP 可达数 | 3000 |
| 真测通过数 | 67 |
| verified 输出数 | 13 |
| global 输出数 | 200 |
| all 输出数 | 34725 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 20.9 |
| fetch | 9.3 |
| generate | 18.4 |
| geo | 1.4 |
| probe | 93.3 |
| real_test | 22.9 |
| tcp | 82.1 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 4 | 2 | 2 | 50.0% |
| hysteria2 | 20 | 20 | 0 | 100.0% |
| shadowsocks | 54 | 33 | 21 | 61.1% |
| socks | 9 | 8 | 1 | 88.9% |
| trojan | 3 | 2 | 1 | 66.7% |
| vless | 10 | 10 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 22 |
| 204:ClientOSError | 1 |
| 204:TimeoutError | 1 |
| speed:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7186 |
| ConnectionRefusedError | 1074 |
| OSError | 283 |
| gaierror | 224 |
| SSRFBlocked | 3 |
| ConnectionResetError | 2 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.902 | prefer | 43 | 0.837 | 10000 |
| Surfboard-tg-mixed | 0.875 | prefer | 18 | 0.889 | 8175 |
| dragon2 | 0.625 | observe | 31 | 0.548 | 10000 |
| ermaozi | 0.375 | observe | 3 | 1.0 | 429 |
| mheidari-all | 0.335 | observe | 1 | 1.0 | 15103 |
| dragon3 | 0.259 | observe | 1 | 1.0 | 100 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4804 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12085 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5317 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| ermaozi-get_subscribe | 0.143 | observe | 1 | 0.0 | 0 | 376 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 9 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 468 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 463 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 346 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 324 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 323 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 315 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 293 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 288 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 212 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 199 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| ermaozi-get_subscribe | 0.0 | 0 | 1 | 1 |
| tg-LonUp_M | 0.5 | 1 | 1 | 2 |
| dragon2 | 0.548 | 17 | 14 | 31 |
| dragon | 0.837 | 36 | 7 | 43 |
| Surfboard-tg-mixed | 0.889 | 16 | 2 | 18 |
| dragon3 | 1.0 | 1 | 0 | 1 |
| mheidari-all | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 3 | 0 | 3 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 15103 | yes | 6.97 | 0 |
| SoliSpirit-all | 12085 | yes | 1.88 | 0 |
| dragon | 10000 | yes | 9.09 | 0 |
| dragon2 | 10000 | yes | 4.69 | 0 |
| Surfboard-tg-mixed | 8175 | yes | 3.59 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.65 | 0 |
| barry-far-vless | 5531 | yes | 2.09 | 0 |
| Surfboard-tg-vless | 5317 | yes | 3.26 | 0 |
| 10ium-ScrapeCategorize-Vless | 4804 | yes | 1.49 | 0 |
| mahdibland-V2RayAggregator | 4427 | yes | 0.46 | 0 |

## 趋势报警

| 类型 | 信息 |
| --- | --- |
| real_ok_drop_50pct | real-test ok dropped from 199 to 67 |
| output_guard_preserved | output shrink guard preserved previous files |

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 22 |
| 204 | 2 |
| speed | 1 |
