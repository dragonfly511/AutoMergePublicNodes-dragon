# AutoNodes 每日报告

生成时间：2026-11-29 07:49:12

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 89/110 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 1/90 |
| 原始节点数 | 97944 |
| 去重后节点数 | 33250 |
| TCP 可达数 | 3000 |
| 真测通过数 | 220 |
| verified 输出数 | 15 |
| global 输出数 | 224 |
| all 输出数 | 33250 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 19.2 |
| fetch | 8.6 |
| generate | 17.3 |
| geo | 1.6 |
| probe | 93.7 |
| real_test | 49.7 |
| tcp | 83.3 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 3 | 1 | 2 | 33.3% |
| hysteria2 | 10 | 9 | 1 | 90.0% |
| shadowsocks | 250 | 203 | 47 | 81.2% |
| socks | 11 | 11 | 0 | 100.0% |
| trojan | 3 | 2 | 1 | 66.7% |
| vless | 9 | 5 | 4 | 55.6% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 34 |
| 204:ClientOSError | 5 |
| cn-block:ClientOSError | 5 |
| 204:ProxyError | 5 |
| 204:TimeoutError | 3 |
| speed:TimeoutError | 3 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 6799 |
| ConnectionRefusedError | 1021 |
| OSError | 255 |
| gaierror | 251 |
| SSRFBlocked | 3 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.911 | prefer | 241 | 0.834 | 10000 |
| Surfboard-tg-mixed | 0.684 | observe | 14 | 0.786 | 8292 |
| dragon2 | 0.625 | observe | 20 | 0.55 | 9946 |
| mheidari-all | 0.391 | observe | 2 | 1.0 | 14042 |
| ermaozi | 0.375 | observe | 3 | 1.0 | 429 |
| dragon3 | 0.273 | observe | 3 | 0.667 | 100 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4978 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3999 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11744 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5426 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 453 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 448 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 331 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 309 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 308 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 300 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 278 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 273 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 197 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 184 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| ermaozi-get_subscribe | 0.333 | 1 | 2 | 3 |
| dragon2 | 0.55 | 11 | 9 | 20 |
| dragon3 | 0.667 | 2 | 1 | 3 |
| Surfboard-tg-mixed | 0.786 | 11 | 3 | 14 |
| dragon | 0.834 | 201 | 40 | 241 |
| mheidari-all | 1.0 | 2 | 0 | 2 |
| ermaozi | 1.0 | 3 | 0 | 3 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14042 | yes | 6.12 | 0 |
| SoliSpirit-all | 11744 | yes | 1.81 | 0 |
| dragon | 10000 | yes | 7.87 | 0 |
| dragon2 | 9946 | yes | 4.11 | 0 |
| Surfboard-tg-mixed | 8292 | yes | 4.84 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.51 | 0 |
| barry-far-vless | 5647 | yes | 0.95 | 0 |
| Surfboard-tg-vless | 5426 | yes | 3.36 | 0 |
| 10ium-ScrapeCategorize-Vless | 4978 | yes | 0.88 | 0 |
| mahdibland-V2RayAggregator | 4407 | yes | 2.79 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 34 |
| 204 | 13 |
| cn-block | 5 |
| speed | 3 |
