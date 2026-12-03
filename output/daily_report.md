# AutoNodes 每日报告

生成时间：2026-12-03 07:58:18

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 88/110 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 5/86 |
| 原始节点数 | 98604 |
| 去重后节点数 | 35628 |
| TCP 可达数 | 3000 |
| 真测通过数 | 134 |
| verified 输出数 | 16 |
| global 输出数 | 135 |
| all 输出数 | 35628 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 23.3 |
| fetch | 8.7 |
| generate | 18.3 |
| geo | 1.6 |
| probe | 94.3 |
| real_test | 42.2 |
| tcp | 93.1 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 1 | 1 | 0 | 100.0% |
| hysteria2 | 11 | 9 | 2 | 81.8% |
| shadowsocks | 133 | 113 | 20 | 85.0% |
| socks | 9 | 9 | 0 | 100.0% |
| trojan | 1 | 1 | 0 | 100.0% |
| vless | 27 | 10 | 17 | 37.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 26 |
| geo:ClientOSError | 4 |
| cn-block:ClientOSError | 3 |
| 204:ClientOSError | 1 |
| cn-block:ProxyError | 1 |
| speed:TimeoutError | 1 |
| speed:ClientOSError | 1 |
| 204:TimeoutError | 1 |
| geo:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7903 |
| ConnectionRefusedError | 1115 |
| OSError | 236 |
| gaierror | 208 |
| SSRFBlocked | 3 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon2 | 0.962 | prefer | 32 | 0.906 | 9976 |
| mheidari-all | 0.88 | prefer | 23 | 0.826 | 14961 |
| dragon3 | 0.859 | prefer | 17 | 1.0 | 100 |
| dragon | 0.739 | prefer | 80 | 0.662 | 10000 |
| Surfboard-tg-mixed | 0.72 | prefer | 15 | 0.8 | 8004 |
| ermaozi | 0.604 | observe | 9 | 1.0 | 506 |
| xiaoji235-airport-v2ray-all | 0.335 | observe | 1 | 1.0 | 6752 |
| ermaozi-get_subscribe | 0.272 | observe | 1 | 1.0 | 427 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4718 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |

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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 458 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 453 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 336 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 314 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 313 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 305 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 283 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 278 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 202 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 189 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| tg-V2SayFree | 0.5 | 2 | 2 | 4 |
| dragon | 0.662 | 53 | 27 | 80 |
| Surfboard-tg-mixed | 0.8 | 12 | 3 | 15 |
| mheidari-all | 0.826 | 19 | 4 | 23 |
| dragon2 | 0.906 | 29 | 3 | 32 |
| xiaoji235-airport-v2ray-all | 1.0 | 1 | 0 | 1 |
| ermaozi-get_subscribe | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 9 | 0 | 9 |
| dragon3 | 1.0 | 17 | 0 | 17 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14961 | yes | 5.83 | 0 |
| SoliSpirit-all | 11781 | yes | 1.76 | 0 |
| dragon | 10000 | yes | 7.99 | 0 |
| dragon2 | 9976 | yes | 6.19 | 0 |
| Surfboard-tg-mixed | 8004 | yes | 3.74 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.72 | 0 |
| barry-far-vless | 5767 | yes | 1.95 | 0 |
| Surfboard-tg-vless | 5494 | yes | 3.5 | 0 |
| 10ium-ScrapeCategorize-Vless | 4718 | yes | 1.4 | 0 |
| mahdibland-V2RayAggregator | 4461 | yes | 2.68 | 0 |

## 趋势报警

| 类型 | 信息 |
| --- | --- |
| output_guard_preserved | output shrink guard preserved previous files |

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 26 |
| geo | 5 |
| cn-block | 4 |
| 204 | 2 |
| speed | 2 |
