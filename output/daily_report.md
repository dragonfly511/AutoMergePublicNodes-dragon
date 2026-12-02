# AutoNodes 每日报告

生成时间：2026-12-02 03:14:00

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 88/110 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 4/87 |
| 原始节点数 | 99373 |
| 去重后节点数 | 35531 |
| TCP 可达数 | 3000 |
| 真测通过数 | 254 |
| verified 输出数 | 16 |
| global 输出数 | 257 |
| all 输出数 | 35531 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 45.2 |
| fetch | 9.4 |
| generate | 19.2 |
| geo | 1.2 |
| probe | 102.4 |
| real_test | 50.6 |
| tcp | 90.3 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| hysteria2 | 15 | 13 | 2 | 86.7% |
| shadowsocks | 243 | 223 | 20 | 91.8% |
| socks | 4 | 3 | 1 | 75.0% |
| trojan | 4 | 1 | 3 | 25.0% |
| vless | 27 | 16 | 11 | 59.3% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 19 |
| geo:ClientOSError | 6 |
| cn-block:ClientOSError | 3 |
| cn-block:TimeoutError | 2 |
| speed:TimeoutError | 2 |
| 204:ProxyError | 1 |
| speed:ClientOSError | 1 |
| 204:TimeoutError | 1 |
| cn-block:ProxyError | 1 |
| 204:ClientOSError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7462 |
| ConnectionRefusedError | 1136 |
| OSError | 239 |
| gaierror | 209 |
| SSRFBlocked | 4 |
| ConnectionResetError | 2 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 1.0 | prefer | 197 | 0.924 | 10000 |
| Surfboard-tg-mixed | 0.92 | prefer | 23 | 0.87 | 8032 |
| mheidari-all | 0.868 | prefer | 31 | 0.806 | 15274 |
| dragon2 | 0.725 | prefer | 29 | 0.655 | 10000 |
| dragon3 | 0.481 | observe | 6 | 1.0 | 100 |
| ermaozi | 0.377 | observe | 3 | 1.0 | 466 |
| ninja-vless | 0.327 | observe | 1 | 1.0 | 1791 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4883 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11947 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 457 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 452 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 335 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 313 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 312 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 304 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 282 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 277 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 201 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 188 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| xiaoji235-airport-v2ray-all | 0.25 | 1 | 3 | 4 |
| dragon2 | 0.655 | 19 | 10 | 29 |
| mheidari-all | 0.806 | 25 | 6 | 31 |
| Surfboard-tg-mixed | 0.87 | 20 | 3 | 23 |
| dragon | 0.924 | 182 | 15 | 197 |
| ninja-vless | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 3 | 0 | 3 |
| dragon3 | 1.0 | 6 | 0 | 6 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 15274 | yes | 6.55 | 0 |
| SoliSpirit-all | 11947 | yes | 3.1 | 0 |
| dragon | 10000 | yes | 8.61 | 0 |
| dragon2 | 10000 | yes | 5.58 | 0 |
| Surfboard-tg-mixed | 8032 | yes | 4.25 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.14 | 0 |
| barry-far-vless | 5652 | yes | 2.34 | 0 |
| Surfboard-tg-vless | 5472 | yes | 3.98 | 0 |
| 10ium-ScrapeCategorize-Vless | 4883 | yes | 0.95 | 0 |
| mahdibland-V2RayAggregator | 4461 | yes | 0.15 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 19 |
| geo | 6 |
| cn-block | 6 |
| 204 | 3 |
| speed | 3 |
