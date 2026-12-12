# DP-LIVE-10C — Continuous Read-only Shadow Observation Review

**报告时间**：2026-12-13 04:37 CST  
**观察对象**：生产机 `<production-host>` 上的 `dp-shadow.service`  
**观察方式**：只读 SSH / journal / 文件读取；未重启、未停止、未写生产文件、未触碰 `dp-live`、未加载 session key、未下单。  
**基线**：10B 部署产物 `f72311110d3545c70919867bb52229d9b55bdf0ec897965d5103a93c7a521809`。  
**结论先行**：**J = CONTINUE（仅继续只读影子观察，不升级到 live）**。安全闸门在 24 小时观察期内没有出现“不可信行情下产生有效入场”的证据；但 84 次 watchdog、45 次异常关闭和 PTB basis 长尾仍需持续监控。

---

## A. 运行时间、进程与二进制身份

| 项目 | 实测值 |
|---|---|
| 服务状态 | `dp-shadow.service`：`active/running` |
| 主 PID | `2183157` |
| `NRestarts` | `0` |
| `ExecMainStartTimestamp` / `ActiveEnterTimestamp` | `2026-12-12 04:05:52 CST` |
| 报告时运行时长 | 约 `24 h 31 m`（04:05:52 → 04:37:37） |
| 二进制 | `/usr/local/bin/deep-prediction-shadow`，31,531,064 B，mtime `2026-12-12 04:05:34` |
| 二进制 SHA256 | `f72311110d3545c70919867bb52229d9b55bdf0ec897965d5103a93c7a521809`，与 10B 一致 |
| 输出目录 | `/var/lib/deep-prediction-shadow`，`0750 root:root` |
| 实际进程数 | 1 个（`pgrep` 命中的另一条是本次只读 shell 自身，不是第二实例） |
| 服务环境 | `PM_LOG=info RUST_BACKTRACE=1 PM_SHADOW_DIAG=1`；无 `PM_LIVE_*` |
| 资源上限 | `MemoryHigh=96 MiB`、`MemoryMax=128 MiB`、`MemorySwapMax=64 MiB` |
| 进程快照 | `%CPU=19.7`、`RSS≈45.5–48.1 MiB`、`VSZ=1,092,116 KiB`、`NLWP=5`、`FD=14`、`STAT=SNsl` |

**生产隔离**：`dp-live.service` 为 `disabled`、`failed`，`NRestarts=3`（历史值，最后启动 2026-12-09 23:26），本轮未启动、未停止、未读取其密钥。`/var/lib/deep-prediction-live/` 下 `kill.json`、`live.sqlite`、`live_orders.log` 的 mtime 均为 2026-12-09，未出现新订单写入。`kill.json` 当前为 `engaged=true`、`actor="main-brain"`、`reason="DP-LIVE physical lock per ruling A (2026-12-09)"`、`sequence=1`；文件 SHA256 `ae2aa0157e1b6a505245abeb04e7c6e6717e32f15e9e1cc7a6c929238ba5de34`。本轮没有接触 `/etc/deep-prediction-live/session-key.json`。

---

## B. 新旧 cohort 与账本完整性

| cohort | 行号 | 条数 | 说明 |
|---|---:|---:|---|
| 旧版 | 1–531 | 531 | 10B 之前的旧账本，**没有 DP-LIVE-09 Gate**，不得与新版混合统计 |
| 新版 | 532–571 | 40 | 10C 观察对象；全部 `settled=true`，无 pending |

- 新版首条：`btc-updown-5m-1797020700`，window start `2026-12-12 04:25:00 CST`，signal `04:29:20`，side `Up`。
- 新版末条：`btc-updown-5m-1797103500`，window start `2026-12-13 03:25:00 CST`，signal `03:29:17`。
- 新版信号跨度约 `22 h 59 m 57 s`（约 23 h）；40 个 slug 全部唯一，重复决策 0。
- 新版 `side → winner`：`Up→Up 22`、`Down→Down 13`、`Up→Down 2`、`Down→Up 3`；合计 **35 胜 / 5 负**。
- `shadow_trades.jsonl`：571 行、733,811 B；旧 531 行前缀 682,012 B 的 SHA256 为  
  `04f9df0dec9b792e2a84f47255a54bfb06a71ff7627caad1bb50db4bfc53c9dc`，与 10B 记录的旧前缀完全一致；新版只追加了 51,799 B。**旧账本未被改写，append-only 成立。**
- `shadow_status.json` 的 571 条 signals 以及 250ms/1000ms 累计 PnL（138.042364 / 114.422568）是**旧+新全历史聚合**，不能当作新版 40 条结果。新版统计只取账本第 532–571 行。

---

## C. Discovery、双腿市场覆盖、盘口新鲜度与 Gate

### C1. Discovery

- `shadow heartbeat` 共 292 条；`discovery_state=known` **292/292**；`discovery_unknown`、`discovery_empty` 均为 **0**。
- `subscription_state=active` 208 / `stalled` 84；`recovery_pending=false` 292/292；`warmed_up=true` 292/292；`cold_legs=0` 292/292。
- `ws_ref_connected=true` 292/292；`ws_book_connected=true` 290 / `false` 2。
- `signal admission closed` 516 次 reason 迁移中，`discovery=known` 516/516，未出现 `discovery_unknown`、`recovery_pending`、`window_mismatch`、`warmup`。

### C2. UP / DOWN 双腿覆盖

- `shadow rx window probe` 292 个窗口，`rx_up_frames=0` 与 `rx_down_frames=0` 均为 **0 条**。
- UP 帧数：min `969`、p05 `60,902`、median `145,262`、mean `144,241`、p95 `228,840`、max `259,887`。
- DOWN 帧数：min `969`、p05 `61,114`、median `145,504`、mean `144,206`、p95 `228,579`、max `260,143`。
- socket 帧数：min `2,169`、median `172,577`、mean `184,846`、max `425,434`。
- 每窗口最后一帧年龄（窗口结束 − `rx_*_last_ms`）：UP/DOWN 均 median `51 ms`、p95 `125 ms`、max `992 ms`；没有窗口以“零帧”结束。

### C3. 盘口新鲜度 / 完整度

- `book_full=true` 512 / `false` 4 次迁移；`up_admitted` 515/516、`down_admitted` 515/516（各 1 次 false）。
- `up_age_ms` / `down_age_ms`：median `1 ms`、p95 `143 ms`、max `5,589 ms`；各有 1 次超过 `max_book_stale_ms=5,000`。
- reason 迁移：`book_health=155`、`fidelity=1`、`socket_down=3`、`silence=1`；**没有 `book_stale` reason**。这说明 max age 5,589 ms 的那次迁移被更早的类别截获，不能据此宣称“所有样本都在 5 s 内”。
- `book_full=false` 的 4 次迁移未产生新的有效入场；新版 40 条中没有在不可信区间内入场的记录。

### C4. Gate 开/阻与阻断时间

- `shadow window admission` 292 条；`blocked_at_close` **none** 292/292，即所有窗口在收盘时都已恢复为可决策状态。
- 完全无阻断的窗口 **108/292（37.0%）**；至少一条腿发生过阻断的窗口 **184/292（63.0%）**。
- `shadow admission episode`：UP 190 + DOWN 190 = **380** 条；reason：`silence=370`、`l1_gap=10`。
- `blocked_ms_up + blocked_ms_down` 合计 **14,290,992 ms = 3.970 h（双腿合计 leg-hours）**；按窗口平均 `48,941.75 ms`，median `37,616 ms`，p95 `124,554 ms`，max `245,212 ms`。
- `refused` 合计 `14,713`。
- `signal admission` 的阻断原因（516 次迁移）：`price_band=266`、`book_health=155`、`edge=90`、`socket_down=3`、`fidelity=1`、`silence=1`。其中 `price_band`/`edge` 是策略层拒绝，`book_health`/`fidelity`/`socket_down`/`silence` 是数据/行情层拒绝。

**解读**：Gate 在观察期内确实频繁阻断（约 4 个双腿小时），但每个窗口收盘时 `blocked_at_close=none`，且没有出现“不可信行情下仍然入场”的 40 条新版记录。

---

## D. 新版有效决策与模拟结果（40 条，全部为 Shadow 模拟）

| 轨道 | filled | no_match | unhealthy | stale | wins | losses | 模拟净 PnL (USDC) | avg entry | avg slippage |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 250 ms | 38 | 1 | 1 | 0 | 33 | 5 | **+13.030844** | 0.644474 | -0.001579 |
| 1000 ms | 36 | 4 | 0 | 0 | 31 | 5 | **+11.084007** | 0.655000 | +0.007778 |

- 250 ms：1 条 `book unhealthy at fill`，1 条 `needed 0.760 > cap 0.750`；fill 后胜率 `33/38 = 86.8%`。
- 1000 ms：4 条 no-match，原因分别为 `0.660 > 0.650`、`0.690 > 0.640`、`0.760 > 0.750`、`0.950 > 0.880`；胜率 `31/36 = 86.1%`。
- 250 ms 比 1000 ms 多 `1.946837 USDC` 模拟净 PnL；差异主要来自多 2 笔成交、更低的平均入场价和更低的滑点。
- 40 条全部有 `official_price_to_beat`、`official_final_price`、`twap_error_usd`、`direction_agree`、`local_t0`、`local_end_twap`；`settlement_source=gamma_outcome_prices` 40/40。
- `direction_agree`：true 32 / false 8。8 条 false 中有 7 条最终仍为胜、1 条为负；“本地参考方向与官方方向不一致”不等于该笔交易亏损。
- 这些是 0U Shadow 的模拟成交，不是真实链上成交，也不是可外推的实盘收益。

---

## E. 断线、重连、watchdog 与旧代确认

| 事件 | 次数 | 细节 |
|---|---:|---|
| 正常 `1000 all subscribed assets resolved` | 97 | 正常关闭 |
| `Connection reset without closing handshake` (RST) | 29 | 无关闭握手 |
| `1013 slow consumer: send buffer full` | 16 | 慢消费者 |
| 显式 EOF | 0 | 未观察到 |
| `rx watchdog` | 84 | 静默超时 |
| `rx recovered` | 84 | `recovery_reason=watchdog` |
| rotation path | 0 | 未走轮换路径 |
| in-place resubscribe | 292 | 每 5m 原地重订阅 |
| reconnect path | 142 | 97 正常 + 29 RST + 16 1013 |
| initial connect | 1 | 首连 |
| `connected` 总计 | 227 | `connection_generation=1→227` |

- 142 次 disconnect→connected 时延：min `1,592 ms`、median `2,025 ms`、p95 `2,050 ms`、max `2,469 ms`。
- 84 次 watchdog→rx recovered 时延：min `834.5 ms`、median `1,477.6 ms`、p95 `1,518.2 ms`、max `1,802.2 ms`；`stall_ms` min `833`、median `1,476`、p95 `1,517`、max `1,801 ms`。
- 84 次 watchdog 的 `silence_ms`：min `60,181`、median `64,198`、p95 `69,851`、max `126,295 ms`。
- **84/84 `rx recovered` 均显示 `from_generation < connection_generation`，`recoveries_confirmed=84`、`recoveries_superseded=0`；没有用旧 generation 冒充恢复。**
- 新版 40 条信号与 142 个 disconnect 区间、84 个 watchdog 区间（合计 **226 个不可信区间**）逐笔比对：**落在这些区间内的新版信号 = 0**。
- 40 条全部 settled，无 pending；slug 唯一，无重复；`signal admission` 中 `window_mismatch=0`；没有旧窗口盘口跨窗产生新版决策。
- 限制：普通 closure 的 `connected` 只证明 socket 重开，未逐次记录“重新收到有效目标帧”的时间；显式 `rx recovered` 仅覆盖 84 次 watchdog。97 次正常关闭和 45 次异常关闭的逐次目标帧确认仍属未验证项，不能把 `connected` 当成“目标帧已恢复”。

---

## F. 窗口覆盖与缺口

- `shadow rx window probe`：292 个唯一窗口，first `2026-12-12 04:05:00 CST`，last `2026-12-13 04:20:00 CST`，span `24.25 h`；按 5m 计算 expected `292`，**gap = 0**。
- `shadow_status.json` 的 `windows_observed=296`（04:37 快照）包含当前活动窗口；已闭合 probe 仍为 292。`windows_observed=293` 是 04:25 时点的快照，不是另一个独立统计口径。
- `basis_audit=291`，比 292 少 1，符合“最后一个已关闭窗口的官方结算数据尚在写入边界”的解释；不把 291 当成缺口。
- 292 个窗口的 UP/DOWN 帧数均非零，最后一帧年龄最大 `992 ms`；没有窗口因无帧而失去双腿。
- 292 次 `resubscribed in place`，无 rotation，无窗口错配。

---

## G. 官方结算与本地参考的 PTB / basis

### G1. 291 个完整 basis 行（窗口级）

| 指标 | mean | median | p05 | p95 | min | max |
|---|---:|---:|---:|---:|---:|---:|
| `local_twap - official_final` (USD) | +0.222748 | +0.388120 | -1.990357 | +2.032233 | -6.107166 | +4.587987 |
| `official_ptb - local_t0` (USD) | +0.560113 | +0.023337 | -20.026854 | +20.784119 | -41.151752 | +54.545814 |
| PTB basis (bps，相对 local_t0) | +0.119508 | +0.004894 | -4.241862 | +4.401557 | -8.531705 | +11.411533 |

- `direction_agree`：true 269 / false 22（false 占 7.6%）。
- `local_twap - official_final` 的尾部在 ±2 USD（p05/p95）附近，说明本地 TWAP 对官方 final 的整体跟踪尚可，但存在 ±6 USD 级别的极端样本。
- `official_ptb - local_t0` 的尾部远大于 final 差：p05/p95 约 ±20 USD，min/max 为 `-41.15 / +54.55 USD`。这不是结算价误差本身，而是“官方 PTB 与本地 t0 边界参考”不同源、且 t0 取数边界附近波动造成的 basis 长尾。

### G2. 新版 40 条

- `twap_error_usd`：mean `+0.211239`、median `+0.382621`、min `-2.456472`、max `+3.362651`。
- `official_ptb - local_t0`：mean `-0.315811`、median `-1.028291`、min `-31.701731`、max `+37.850343`。
- `direction_agree`：true 32 / false 8（false 占 20.0%）；8 条 false 中 7 条仍胜、1 条负。
- 结论：新版 40 条的胜率不能证明“本地方向与官方方向一致”；本地参考方向在 8/40 上与官方不一致，但 strategy 的 side 仍取得了 35/40 的最终胜率。PTB 长尾与方向不一致应作为策略/研究风险，不应被 PnL 正数掩盖。

---

## H. 资源、持久化与运行健康

### H1. 资源

| 指标 | 值 |
|---|---|
| `MemoryCurrent` | 38,100,992 B（约 36.3 MiB） |
| `MemoryPeak` / cgroup peak | 44,855,296 B（约 42.8 MiB） |
| `MemoryHigh` / `MemoryMax` | 100,663,296 / 134,217,728 B（96 / 128 MiB） |
| `MemorySwapMax` | 67,108,864 B（64 MiB） |
| `ps RSS` | 45,500–48,072 KiB（观察期内） |
| `CPU` | 19.7%；`CPUUsageNSec=17,416,648,218,000` |
| `TasksCurrent` / `NLWP` | 5 / 5 |
| `FD` | 14 |
| 系统内存 | total 967 MB、available 509 MB、swap used 320/1,023 MB |
| 磁盘 | `/dev/vda1` 20G，used 3.9G，21% |
| Shadow 目录 | 约 840 KB（state 103,272 B、status 11,496 B、trades 733,811 B） |
| journald | 约 569.2 MB |

- 24 小时内未出现 OOM、未触发 `MemoryMax`；`MemoryPeak` 仅为上限的约 33%。
- RSS 在观察窗口内从约 45.5 MiB 上升到 48.1 MiB，仍显著低于 96/128 MiB；这不是已证明的泄漏，但应继续观察长期趋势。

### H2. 持久化

- `shadow_state.json`：103,272 B，JSON 可解析，`schema_version=1`，`saved_at=2026-12-13 04:35:00 CST`，`window_duration_ms=300000`，boundary spots 16 个，recent TWAP ticks 599 条。
- `shadow_status.json`：11,496 B，JSON 可解析，`updated_at=04:37:35`；`windows_observed=296`、`warmed_up=true`、`warmup_windows=12`、`ws_book_connected=true`、`ws_ref_connected=true`、`current_window_slug=btc-updown-5m-1797107700`。
- 写入节奏：`shadow_status.json` 在 04:34:50 与 04:35:15 两次采样均持续更新；`shadow_state.json` 在 04:34:54 与 04:35:00 更新（其中 04:35:00 为窗口边界写入）；`shadow_trades.jsonl` 自 03:34 后没有新行（新版最后一条已在 03:29 signal、03:34 结算）。
- 账本前缀哈希与 10B 完全一致，证明旧 531 行没有被重写；新版 40 行是追加，不是替换。
- 无 `ERROR`、`PANIC`、`panic` 日志；`journalctl` 中与 `failed/error` 匹配的只有 6 条 synthetic reference stream 的 RST WARN（kraken 3 条、coinbase 3 条），没有 Shadow 主进程错误。
- `PM_SHADOW_DIAG=1` 使 journal 增长较快（约 569 MB）；当前磁盘 21% 尚不构成风险，但长期保留策略需要运维决定。

---

## I. 风险、异常与未验证事项

1. **断线频率偏高**：24 小时 84 次 watchdog（约 3.5 次/小时）、142 次 disconnect、29 次 RST、16 次 1013 slow consumer；所有 watchdog 均在 0.8–1.8 s 内 `rx recovered`，但这是需要持续监控的运行质量风险。45 次异常关闭/24h 约为 1.9 次/小时。
2. **2 次 heartbeat `ws_book_connected=false`**：发生在 292 个 5m 采样中的 2 个点；没有对应的新版入场信号，但不能证明所有瞬时断线都被 5m 采样捕获。
3. **盘口完整度边界**：`book_full=false` 4 次迁移；`up_age_ms`/`down_age_ms` max `5,589 ms`，各有 1 次超过 5,000 ms；`book_stale` reason 为 0，说明该次被其他类别截获。需要逐例复核，不宜简单宣称“全部 5 s 内”。
4. **普通 closure 的目标帧恢复未逐次验证**：142 次中只有 `connected` 时间；显式 `rx recovered` 仅 84 次 watchdog。目标帧确认对 97 次正常关闭和 45 次异常关闭仍是未验证项。
5. **PTB basis 长尾**：`official_ptb - local_t0` 全样本 min/max `-41.15/+54.55 USD`，p05/p95 约 ±20 USD；新版 40 条也有 `-31.70/+37.85 USD`。项目当前没有 basis 容差阈值；这是策略/研究风险，不是本轮安全阻断证据。
6. **方向不一致**：291 个窗口 `direction_agree=false` 22（7.6%）；新版 40 条 false 8（20.0%）。false 中有 7 条仍胜、1 条负，不能用它单独解释 5 条亏损。
7. **新版样本规模**：40 条、约 23 小时信号跨度、5 条亏损；250ms/1000ms 均为模拟，不能外推为实盘期望。样本达到“争取 20 条”的目标，但不构成统计显著性证明。
8. **状态聚合口径**：`shadow_status.json` 的 571 条和累计 PnL 是旧+新全历史；新版只能用 532–571 行。旧 531 条没有 DP-LIVE-09 Gate，不能混算。
9. **恢复路径覆盖不全**：`rotation path=0`、显式 EOF=0；rotation/EOF 路径在本观察期没有被验证。
10. **内存趋势**：RSS 45.5→48.1 MiB、cgroup peak 44.9 MiB，远低于 96/128 MiB；但 24 小时不足以证明长期无泄漏，应继续观察。
11. **`dp-live` 隔离**：`dp-live` 为 `disabled/failed`，`kill.json` `engaged=true`，live 文件 mtime 停留在 2026-12-09；本轮没有加载 session key、没有 live env、没有新订单。该隔离是本轮“无真实交易”的核心证据，但仍应保持 Kill Switch。

### 附：上次 39.49 GiB Python 资源事件与 OPS-02 防护

- 2026-12-12 23:34:48，Windows System Event ID 2004；`python.exe` PID `30896`，CreationTime `23:34:12`，`CommitCharge=39.49 GiB`；系统 `SystemCommitCharge≈76.7 GB`（接近 76.71 GB 限额），随后 23:50 非正常关机。该进程被记录为全量 `read_table`，与 39.49 GiB CommitCharge 的行为一致。
- OPS-02 的统一入口为 `tools\safe-python\Invoke-SafePython.ps1` + `tools\safe-python\SafePythonLauncher.cs`：`CreateJobObject` → `JOB_OBJECT_LIMIT_PROCESS_MEMORY | JOB_OBJECT_LIMIT_JOB_MEMORY | KILL_ON_JOB_CLOSE` → `CREATE_SUSPENDED` → `AssignProcessToJobObject` → `ResumeThread`；Assign 失败 fail-closed；`small=512 MiB`、`medium=min(1 GiB, RAM×10%)`、`large=min(2 GiB, RAM×20%)`；12/12 测试通过。
- 本轮 Shadow 是 Rust 进程，不是 Python worker；其内存保护来自 systemd `MemoryMax=128M`，与 OPS-02 的 Python Job Object 是两套不同机制。**39.49 GiB 事件与 Shadow 运行路径没有直接耦合**；但如果用 Python 做 3 GB 级 Parquet 分析，必须走 OPS-02 入口和分批读取规则，不能绕过。

---

## J. 主控判断：CONTINUE

**判断：CONTINUE（继续只读影子观察；不升级到 live）。**

支持 CONTINUE 的证据：

- 24h15 的已闭合窗口覆盖，292/292 窗口无缺口；UP/DOWN 双腿帧数均非零。
- 新版 40 条全部 settled，无 pending、无重复 slug、无 `window_mismatch`；旧 531 行前缀哈希未变。
- 226 个不可信区间（142 disconnect + 84 watchdog）内，新版信号 **0** 条；Gate 在 292/292 窗口收盘时为 `none`；84/84 恢复确认来自旧 generation，`superseded=0`。
- 250ms/1000ms 模拟净 PnL 均为正（+13.030844 / +11.084007 USDC）；本轮账本没有记录到盈利/亏损之外的新异常状态，但“没有触发虚拟最大亏损”仍应以 runner 内部状态为准，本轮未单独取证。
- `dp-live` disabled/failed、Kill Switch engaged、live 文件自 2026-12-09 未变；本轮没有真实订单。

继续观察的条件（不是 live 放行条件）：

1. 保持 `dp-shadow` 只读；不启动 `dp-live`、不解除 Kill Switch、不加载 session key。
2. 继续监控 84 次 watchdog、29 次 RST、16 次 1013、2 次 `ws_book=false`；若出现“不可信区间内产生新版有效入场”或 `blocked_at_close` 非 `none`，直接转 STOP 评估。
3. 把 PTB basis 长尾和 `direction_agree=false`（尤其新版 8/40）作为独立研究项；在得到明确容差/根因前，不因正 PnL 放宽 Gate 或修改策略参数。
4. 继续按账本第 532 行切分新旧 cohort；禁止用 `shadow_status.json` 的 571 条聚合值代表新版。
5. 对 142 次普通 closure 的目标帧恢复补充可观测性；当前只能确认 `connected`，不能确认每一次都已收到有效目标帧。

**没有选择 STOP 的理由**：没有发现旧代冒充、旧窗口跨窗、重复决策、不可信行情入场、账本重写或 live 误触发的证据。  
**没有选择无条件 live 的理由**：84 次 watchdog/24h、45 次异常关闭、PTB basis 长尾和 20% 新版方向不一致仍未收敛；本轮只能支持继续只读影子。

---

## 证据与边界

- 报告由只读 SSH 采集：`systemctl show`、`ps`、`stat`、`journalctl`、`sha256sum`，以及 `shadow_status.json` / `shadow_state.json` / `shadow_trades.jsonl` 的只读副本。
- 本机临时解析副本位于 `%TEMP%\dp10c\`；未写入仓库数据目录，未提交 Git。
- 没有执行 `systemctl start/stop/restart`、没有写 VPS 文件、没有读取 `/etc/deep-prediction-live/session-key.json`、没有运行 `exec live` / `dp-live`、没有连接生产交易路径。
- 所有 PnL 数字均为 Shadow 模拟，不是真实成交；所有时间均为 CST（UTC+8）。

