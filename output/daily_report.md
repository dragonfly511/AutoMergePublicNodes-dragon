# AutoNodes 每日报告

生成时间：2026-12-11 15:31:18

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 90/110 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 1/89 |
| 原始节点数 | 96552 |
| 去重后节点数 | 34550 |
| TCP 可达数 | 3000 |
| 真测通过数 | 221 |
| verified 输出数 | 49 |
| global 输出数 | 222 |
| all 输出数 | 34550 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 18.8 |
| fetch | 7.7 |
| generate | 17.9 |
| geo | 1.4 |
| probe | 93.3 |
| real_test | 40.9 |
| tcp | 81.7 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 5 | 5 | 0 | 100.0% |
| hysteria2 | 20 | 17 | 3 | 85.0% |
| shadowsocks | 225 | 190 | 35 | 84.4% |
| socks | 4 | 4 | 0 | 100.0% |
| trojan | 2 | 2 | 0 | 100.0% |
| vless | 8 | 7 | 1 | 87.5% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 34 |
| 204:TimeoutError | 2 |
| 204:ClientOSError | 1 |
| cn-block:TimeoutError | 1 |
| 204:ProxyError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 6969 |
| ConnectionRefusedError | 1125 |
| OSError | 258 |
| gaierror | 251 |
| SSRFBlocked | 3 |
| ConnectionResetError | 1 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| dragon | 0.928 | prefer | 235 | 0.851 | 10000 |
| mheidari-all | 0.661 | observe | 12 | 0.833 | 15121 |
| Surfboard-tg-mixed | 0.557 | observe | 6 | 1.0 | 8288 |
| dragon2 | 0.421 | observe | 6 | 0.667 | 9916 |
| tg-LonUp_M | 0.365 | observe | 3 | 1.0 | 163 |
| ermaozi | 0.313 | observe | 2 | 1.0 | 54 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4901 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12759 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5358 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 9 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-DirectVPN | 0.175 | observe | 0 | None | 0 | 12 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |
| tg-PrivateVPNs | 0.175 | observe | 0 | None | 0 | 12 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 471 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 466 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 349 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 327 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 326 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 318 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 296 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 291 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 215 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 202 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon2 | 0.667 | 4 | 2 | 6 |
| mheidari-all | 0.833 | 10 | 2 | 12 |
| dragon | 0.851 | 200 | 35 | 235 |
| ermaozi | 1.0 | 2 | 0 | 2 |
| tg-LonUp_M | 1.0 | 3 | 0 | 3 |
| Surfboard-tg-mixed | 1.0 | 6 | 0 | 6 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| mheidari-all | 15121 | yes | 4.99 | 0 |
| SoliSpirit-all | 12759 | yes | 4.58 | 0 |
| dragon | 10000 | yes | 7.21 | 0 |
| dragon2 | 9916 | yes | 3.72 | 0 |
| Surfboard-tg-mixed | 8288 | yes | 2.67 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.19 | 0 |
| barry-far-vless | 5580 | yes | 2.52 | 0 |
| Surfboard-tg-vless | 5358 | yes | 2.86 | 0 |
| 10ium-ScrapeCategorize-Vless | 4901 | yes | 2.32 | 0 |
| mahdibland-V2RayAggregator | 4486 | yes | 2.33 | 0 |

## 趋势报警

| 类型 | 信息 |
| --- | --- |
| output_guard_preserved | output shrink guard preserved previous files |

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 34 |
| 204 | 4 |
| cn-block | 1 |
