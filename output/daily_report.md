# AutoNodes 每日报告

生成时间：2026-12-06 20:49:03

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 88/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/88 |
| 原始节点数 | 99448 |
| 去重后节点数 | 34332 |
| TCP 可达数 | 3000 |
| 真测通过数 | 215 |
| verified 输出数 | 19 |
| global 输出数 | 219 |
| all 输出数 | 34332 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 36.1 |
| fetch | 5.9 |
| generate | 11.0 |
| geo | 0.9 |
| probe | 75.4 |
| real_test | 53.9 |
| tcp | 78.0 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 7 | 6 | 1 | 85.7% |
| hysteria2 | 24 | 21 | 3 | 87.5% |
| shadowsocks | 242 | 179 | 63 | 74.0% |
| trojan | 4 | 3 | 1 | 75.0% |
| vless | 19 | 6 | 13 | 31.6% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 70 |
| cn-block:ClientOSError | 3 |
| 204:TimeoutError | 2 |
| speed:TimeoutError | 2 |
| cn-block:TimeoutError | 1 |
| 204:ClientOSError | 1 |
| geo:TimeoutError | 1 |
| speed:ClientOSError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 6321 |
| ConnectionRefusedError | 1108 |
| gaierror | 425 |
| OSError | 380 |
| SSRFBlocked | 3 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| Surfboard-tg-mixed | 0.853 | prefer | 20 | 0.8 | 8516 |
| dragon | 0.849 | prefer | 236 | 0.771 | 10000 |
| mheidari-all | 0.529 | observe | 7 | 0.857 | 14917 |
| dragon2 | 0.302 | observe | 25 | 0.2 | 10000 |
| ermaozi-get_subscribe | 0.284 | observe | 3 | 0.667 | 379 |
| dragon3 | 0.273 | observe | 3 | 0.667 | 100 |
| ermaozi | 0.273 | observe | 1 | 1.0 | 441 |
| tg-oneclickvpnkeys | 0.258 | observe | 1 | 1.0 | 74 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4731 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-golestan_vpn | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 10 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 464 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 459 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 342 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 320 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 319 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 311 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 289 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 284 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 208 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 195 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon2 | 0.2 | 5 | 20 | 25 |
| dragon3 | 0.667 | 2 | 1 | 3 |
| ermaozi-get_subscribe | 0.667 | 2 | 1 | 3 |
| dragon | 0.771 | 182 | 54 | 236 |
| Surfboard-tg-mixed | 0.8 | 16 | 4 | 20 |
| mheidari-all | 0.857 | 6 | 1 | 7 |
| tg-oneclickvpnkeys | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 1 | 0 | 1 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14917 | yes | 3.97 | 0 |
| SoliSpirit-all | 12272 | yes | 1.9 | 0 |
| dragon | 10000 | yes | 5.32 | 0 |
| dragon2 | 10000 | yes | 3.61 | 0 |
| Surfboard-tg-mixed | 8516 | yes | 3.15 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.24 | 0 |
| barry-far-vless | 5546 | yes | 0.49 | 0 |
| Surfboard-tg-vless | 5418 | yes | 2.22 | 0 |
| 10ium-ScrapeCategorize-Vless | 4731 | yes | 0.37 | 0 |
| mahdibland-V2RayAggregator | 4449 | yes | 1.72 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 70 |
| cn-block | 4 |
| 204 | 3 |
| speed | 3 |
| geo | 1 |
