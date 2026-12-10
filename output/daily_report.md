# AutoNodes 每日报告

生成时间：2026-12-10 23:15:17

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 89/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 3/87 |
| 原始节点数 | 99817 |
| 去重后节点数 | 34425 |
| TCP 可达数 | 3000 |
| 真测通过数 | 310 |
| verified 输出数 | 49 |
| global 输出数 | 300 |
| all 输出数 | 34425 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 21.9 |
| fetch | 6.4 |
| generate | 13.4 |
| geo | 1.5 |
| probe | 76.8 |
| real_test | 55.2 |
| tcp | 87.3 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 2 | 2 | 0 | 100.0% |
| hysteria2 | 24 | 22 | 2 | 91.7% |
| shadowsocks | 299 | 256 | 43 | 85.6% |
| socks | 5 | 5 | 0 | 100.0% |
| trojan | 4 | 4 | 0 | 100.0% |
| vless | 31 | 25 | 6 | 80.6% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 35 |
| 204:ProxyError | 4 |
| 204:ClientOSError | 3 |
| cn-block:ClientOSError | 2 |
| 204:TimeoutError | 2 |
| speed:TimeoutError | 2 |
| speed:ClientOSError | 2 |
| geo:ClientOSError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7181 |
| ConnectionRefusedError | 1183 |
| OSError | 249 |
| gaierror | 219 |
| SSRFBlocked | 3 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.941 | prefer | 285 | 0.863 | 10000 |
| dragon2 | 0.901 | prefer | 54 | 0.833 | 10000 |
| mheidari-all | 0.863 | prefer | 19 | 0.842 | 15473 |
| Surfboard-tg-mixed | 0.519 | observe | 5 | 1.0 | 8288 |
| tg-LonUp_M | 0.262 | observe | 1 | 1.0 | 171 |
| dragon3 | 0.259 | observe | 1 | 1.0 | 100 |
| tg-oneclickvpnkeys | 0.259 | observe | 1 | 1.0 | 88 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4901 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12728 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-ShadowsocksM | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 5 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |
| tg-VmessProtocol | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 470 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 465 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 348 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 326 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 325 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 317 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 295 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 290 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 214 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 201 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon2 | 0.833 | 45 | 9 | 54 |
| mheidari-all | 0.842 | 16 | 3 | 19 |
| dragon | 0.863 | 246 | 39 | 285 |
| dragon3 | 1.0 | 1 | 0 | 1 |
| tg-LonUp_M | 1.0 | 1 | 0 | 1 |
| tg-oneclickvpnkeys | 1.0 | 1 | 0 | 1 |
| Surfboard-tg-mixed | 1.0 | 5 | 0 | 5 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 15473 | yes | 4.74 | 0 |
| SoliSpirit-all | 12728 | yes | 1.25 | 0 |
| dragon | 10000 | yes | 6.23 | 0 |
| dragon2 | 10000 | yes | 2.91 | 0 |
| Surfboard-tg-mixed | 8288 | yes | 3.76 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.96 | 0 |
| barry-far-vless | 5572 | yes | 0.85 | 0 |
| Surfboard-tg-vless | 5358 | yes | 2.7 | 0 |
| 10ium-ScrapeCategorize-Vless | 4901 | yes | 0.72 | 0 |
| mahdibland-V2RayAggregator | 4429 | yes | 2.4 | 0 |

## 趋势报警

| 类型 | 信息 |
| --- | --- |
| output_guard_preserved | output shrink guard preserved previous files |

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 35 |
| 204 | 9 |
| speed | 4 |
| cn-block | 2 |
| geo | 1 |
