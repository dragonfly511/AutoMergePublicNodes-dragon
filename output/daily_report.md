# AutoNodes 每日报告

生成时间：2026-11-29 20:48:16

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 89/110 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 1/90 |
| 原始节点数 | 98120 |
| 去重后节点数 | 33369 |
| TCP 可达数 | 3000 |
| 真测通过数 | 212 |
| verified 输出数 | 14 |
| global 输出数 | 216 |
| all 输出数 | 33369 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 35.5 |
| fetch | 6.4 |
| generate | 13.1 |
| geo | 1.3 |
| probe | 77.8 |
| real_test | 50.9 |
| tcp | 85.8 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| hysteria2 | 13 | 13 | 0 | 100.0% |
| shadowsocks | 239 | 190 | 49 | 79.5% |
| socks | 5 | 5 | 0 | 100.0% |
| trojan | 2 | 2 | 0 | 100.0% |
| vless | 10 | 7 | 3 | 70.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 34 |
| speed:TimeoutError | 7 |
| cn-block:ClientOSError | 4 |
| 204:ClientOSError | 2 |
| 204:ProxyError | 1 |
| speed:ClientOSError | 1 |
| geo:TimeoutError | 1 |
| cn-block:TimeoutError | 1 |
| 204:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7050 |
| ConnectionRefusedError | 1020 |
| OSError | 238 |
| gaierror | 219 |
| SSRFBlocked | 3 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.964 | prefer | 223 | 0.888 | 10000 |
| Surfboard-tg-mixed | 0.438 | observe | 3 | 1.0 | 8271 |
| dragon2 | 0.393 | observe | 30 | 0.3 | 9926 |
| mheidari-all | 0.385 | observe | 8 | 0.5 | 14300 |
| ermaozi | 0.329 | observe | 2 | 1.0 | 442 |
| MatinGhanbari-all-sub | 0.287 | observe | 2 | 0.5 | 3997 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4864 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11937 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5416 |
| barry-far-vless | 0.255 | observe | 0 | None | 5597 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| dragon3 | 0.131 | observe | 1 | 0.0 | 0 | 100 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-DirectVPN | 0.175 | observe | 0 | None | 0 | 12 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 454 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 449 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 332 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 310 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 309 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 301 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 279 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 274 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 198 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 185 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon3 | 0.0 | 0 | 1 | 1 |
| dragon2 | 0.3 | 9 | 21 | 30 |
| MatinGhanbari-all-sub | 0.5 | 1 | 1 | 2 |
| mheidari-all | 0.5 | 4 | 4 | 8 |
| dragon | 0.888 | 198 | 25 | 223 |
| ermaozi | 1.0 | 2 | 0 | 2 |
| Surfboard-tg-mixed | 1.0 | 3 | 0 | 3 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14300 | yes | 4.51 | 0 |
| SoliSpirit-all | 11937 | yes | 2.15 | 0 |
| dragon | 10000 | yes | 5.83 | 0 |
| dragon2 | 9926 | yes | 4.1 | 0 |
| Surfboard-tg-mixed | 8271 | yes | 2.61 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.82 | 0 |
| barry-far-vless | 5597 | yes | 1.0 | 0 |
| Surfboard-tg-vless | 5416 | yes | 2.41 | 0 |
| 10ium-ScrapeCategorize-Vless | 4864 | yes | 1.19 | 0 |
| mahdibland-V2RayAggregator | 4407 | yes | 2.12 | 0 |

## 趋势报警

| 类型 | 信息 |
| --- | --- |
| verified_downtrend_4_runs | verified output decreased for 4 consecutive runs |

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 34 |
| speed | 8 |
| cn-block | 5 |
| 204 | 4 |
| geo | 1 |
