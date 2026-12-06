# AutoNodes 每日报告

生成时间：2026-12-06 07:55:43

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 89/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 1/89 |
| 原始节点数 | 99063 |
| 去重后节点数 | 34128 |
| TCP 可达数 | 3000 |
| 真测通过数 | 100 |
| verified 输出数 | 29 |
| global 输出数 | 300 |
| all 输出数 | 34128 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 18.7 |
| fetch | 6.6 |
| generate | 13.2 |
| geo | 1.6 |
| probe | 74.1 |
| real_test | 22.9 |
| tcp | 89.7 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 3 | 3 | 0 | 100.0% |
| hysteria2 | 18 | 16 | 2 | 88.9% |
| shadowsocks | 47 | 46 | 1 | 97.9% |
| socks | 6 | 5 | 1 | 83.3% |
| trojan | 40 | 30 | 10 | 75.0% |
| vless | 12 | 5 | 7 | 41.7% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 14 |
| speed:ClientOSError | 3 |
| 204:ProxyError | 1 |
| geo:ClientOSError | 1 |
| speed:ProxyError | 1 |
| speed:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 7038 |
| ConnectionRefusedError | 1080 |
| OSError | 237 |
| gaierror | 170 |
| SSRFBlocked | 3 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.922 | prefer | 93 | 0.849 | 10000 |
| dragon2 | 0.622 | observe | 15 | 0.667 | 10000 |
| ermaozi | 0.459 | observe | 5 | 1.0 | 501 |
| mheidari-all | 0.446 | observe | 5 | 0.8 | 14828 |
| ermaozi-get_subscribe | 0.328 | observe | 2 | 1.0 | 431 |
| dragon3 | 0.315 | observe | 2 | 1.0 | 100 |
| tg-oneclickvpnkeys | 0.315 | observe | 2 | 1.0 | 93 |
| Surfboard-tg-mixed | 0.287 | observe | 2 | 0.5 | 8311 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4657 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3999 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 12 |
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
| disable | tg-Letiranbreath | 0.0 | 0 | None | 463 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 458 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 341 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 319 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 318 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 310 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 288 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 283 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 207 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 194 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| Surfboard-tg-mixed | 0.5 | 1 | 1 | 2 |
| dragon2 | 0.667 | 10 | 5 | 15 |
| mheidari-all | 0.8 | 4 | 1 | 5 |
| dragon | 0.849 | 79 | 14 | 93 |
| ermaozi-get_subscribe | 1.0 | 2 | 0 | 2 |
| dragon3 | 1.0 | 2 | 0 | 2 |
| tg-oneclickvpnkeys | 1.0 | 2 | 0 | 2 |
| ermaozi | 1.0 | 5 | 0 | 5 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 14828 | yes | 4.47 | 0 |
| SoliSpirit-all | 11948 | yes | 3.16 | 0 |
| dragon | 10000 | yes | 5.97 | 0 |
| dragon2 | 10000 | yes | 3.83 | 0 |
| Surfboard-tg-mixed | 8311 | yes | 2.66 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.48 | 0 |
| barry-far-vless | 5652 | yes | 1.58 | 0 |
| Surfboard-tg-vless | 5438 | yes | 3.52 | 0 |
| 10ium-ScrapeCategorize-Vless | 4657 | yes | 1.93 | 0 |
| mahdibland-V2RayAggregator | 4449 | yes | 0.99 | 0 |

## 趋势报警

| 类型 | 信息 |
| --- | --- |
| real_ok_drop_50pct | real-test ok dropped from 319 to 100 |
| output_guard_preserved | output shrink guard preserved previous files |

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 14 |
| speed | 5 |
| 204 | 1 |
| geo | 1 |
