# 基于 LLM 驱动的 Polymarket Full-Set 折价套利策略方案（研究版）

## 一、策略定位

本方案聚焦 Polymarket 最基础、最干净的一类结构套利：

> **单个二元 market 的 `Yes` 与 `No` 应当在结算价值上组成一个完整的 full set，合计价值恒等于 1。**

因此，这条策略不依赖方向判断，不依赖外部预测，也不依赖复杂的 event 图谱。  
它的核心问题只有一个：

> 当前盘口里，`Yes + No` 这对 token 是否被错误定价？

这类策略的特点是：

- 数学结构最清晰
- API 依赖最少
- 最适合作为 Polymarket 结构套利的基础课
- LLM 不是收益核心，而是规则审计辅助

---

## 二、官方机制与市场结构调研

### 1. CTF 基础事实

Polymarket 官方 CTF 文档说明：

- 每个二元 market 都有两种 outcome token：`Yes` 与 `No`
- 它们都基于 Conditional Token Framework（CTF）
- 任意时刻，一对完整的 `Yes + No` 在结算价值上都等于 `1 USDC.e`

官方 `split` / `merge` 文档进一步说明：

- `split`：`1 USDC.e -> 1 Yes + 1 No`
- `merge`：`1 Yes + 1 No -> 1 USDC.e`

因此，full-set 套利有两种天然方向：

1. **折价套利**：市场上直接买入 `Yes + No` 的总成本 `< 1`
2. **溢价套利**：先链上 `split`，再把 `Yes + No` 卖出，若总卖价 `> 1`

### 2. 真实市场样本

截至 **2026-03-09**，抽样了两类当前/近期二元市场：

- `named-storm-forms-before-hurricane-season-197`
- `will-bitcoin-hit-150k-by-march-31-2026`

这两条样本都显示：

- `clobTokenIds` 为两枚 token
- 市场结构标准
- 当前 best ask 往往极宽，`buy Yes + buy No` 的成本远高于 `1`

这说明：

1. **理论 full-set 恒等式成立**
2. **但立即 taker 执行并不天然有套利**
3. 真正的机会通常来自：
   - 挂单错价
   - 局部 stale quotes
   - fee-free 二元市场的短时失衡
   - 可以使用 `split / merge` 的链上路径

### 3. 哪些市场适合做

### 优先做

- 标准二元 `Yes/No` 市场
- resolution rule 清晰
- 没有复杂 placeholder / `Other`
- `feesEnabled=false` 或费用可精确建模

### 暂缓做

- 结算口径复杂、可能变动的事件
- 盘口非常稀疏、缺腿严重的市场
- 需要复杂链上操作但 gas 成本不稳定的市场

---

## 三、API 方案

### 1. Gamma API

基础域名：`https://gamma-api.polymarket.com`

推荐接口：

| 用途 | 接口 | 说明 |
| --- | --- | --- |
| 读取 market | `GET /markets/slug/{slug}` | 获取 `clobTokenIds`、`feesEnabled`、`orderMinSize`、`outcomePrices` |
| 列表筛选 | `GET /markets` | 发现候选二元市场 |
| 搜索 | `GET /public-search` | 辅助人工排查 |

### 2. CLOB API

基础域名：`https://clob.polymarket.com`

推荐接口：

| 用途 | 接口 | 说明 |
| --- | --- | --- |
| `Yes` 订单簿 | `GET /book?token_id=yes_token_id` | 获取买卖盘与深度 |
| `No` 订单簿 | `GET /book?token_id=no_token_id` | 获取买卖盘与深度 |
| 快速价格 | `GET /price?token_id=...&side=buy` | 快速估算 taker 成本 |
| 中间价 | `GET /midpoint?token_id=...` | 做理论平价监控 |
| 点差 | `GET /spread?token_id=...` | 过滤极宽市场 |
| 手续费 | `GET /fee-rate/{token_id}` | 运行时计费输入 |

### 3. 是否必须接 WebSocket

V1 不强制要求 WebSocket。  
原因是 full-set 策略更像“结构扫描器”：

- 不要求毫秒级决策
- 更关注完整 pair 的同时错价
- 可以先用 REST 做候选发现与临界点复核

若后续要做：

- 高频 stale quote 抓取
- maker 挂单套利

再补市场 WebSocket 即可。

---

## 四、套利逻辑

### 1. 折价套利：直接买入 `Yes + No`

设当前 market 的 `Yes` 和 `No` 最优买入价分别为：

$$
Ask_Y,\ Ask_N
$$

若买入各 1 份，则总成本为：

$$
Cost_{buy} = Ask_Y + Ask_N + Fee_{buy} + Slippage
$$

因为到结算时两者中必有一者兑付 `1`，另一者兑付 `0`，所以：

$$
Payoff = 1
$$

因此，锁定套利条件为：

$$
Ask_Y + Ask_N + TotalCosts < 1
$$

### 解释

这是最朴素的“地上捡钱”条件，但现实里极少在 taker best ask 上长期存在。  
所以 V1 不要假设它经常出现。

### 2. 溢价套利：`split -> 卖出 Yes + No`

若可以链上执行 `split`，则：

$$
1\ USDC.e \xrightarrow{split} 1\ Yes + 1\ No
$$

若此时能在盘口卖出：

$$
Proceeds_{sell} = Bid_Y + Bid_N - Fee_{sell} - Slippage
$$

则套利条件为：

$$
Bid_Y + Bid_N - TotalCosts > 1
$$

### 解释

这条路径比“直接买入折价 full set”更实用，因为：

- 你不需要等别人同时挂出低价 `Yes` 和低价 `No`
- 只需要 market 上有人愿意高价买任一边

但它引入了新的成本：

- `split` 链上 gas
- 资金在 Polygon / CTF 的操作复杂度

### 3. midpoint 不是套利

若：

$$
Mid_Y + Mid_N \neq 1
$$

这只能说明：

- 盘口在概率层面有残差

但不能直接说明：

- 你能成交
- 你能锁定利润

因此，V1 的原则是：

> **只认 executable price，不认 midpoint 幻觉。**

---

## 五、LLM 的角色

在 full-set 套利里，LLM 不是 alpha 引擎，而是**规则安全阀**。

### LLM 适合做的事

- 检查 market 是否真的是标准二元 `Yes/No`
- 解析 description，标记是否存在非标准结算
- 审查 resolution source 是否可能延迟或修订
- 识别“不适合 full-set 套利”的特殊 market

### LLM 不适合做的事

- 预测 `Yes` / `No` 哪边会赢
- 替代套利公式
- 替代订单簿扫深度

### 推荐输出

```json
{
  "market_type": "binary_standard",
  "is_standard_yes_no": true,
  "has_nonstandard_resolution": false,
  "has_delayed_resolution_risk": false,
  "unsafe_reasons": []
}
```

若 `unsafe_reasons` 非空，则直接禁止进入套利引擎。

---

## 六、执行与模拟

### 1. V1：只做保守模拟

V1 建议分两档：

### 模式 A：纯 taker 扫盘

- 买入 `Yes`
- 买入 `No`
- 持有到结算

适合验证：

- 实际可成交价格
- full-set 折价是否真实存在

### 模式 B：理论 `split-sell` 回测

- 假设有链上 `split` 能力
- 用实际 bid 深度估算可卖出收益
- 单独计入 `gas + fee + slippage`

适合验证：

- premium-side 机会是否值得后续工程化

### 2. 深度模型

若目标规模为 `q` 份，则：

$$
Cost_Y(q) = \text{按 asks 扫盘得到的 Yes 买入成本}
$$

$$
Cost_N(q) = \text{按 asks 扫盘得到的 No 买入成本}
$$

则：

$$
Cost_{bundle}(q) = Cost_Y(q) + Cost_N(q) + Fees + Slippage
$$

若：

$$
Cost_{bundle}(q) < q
$$

则存在规模为 `q` 的折价套利。

---

## 七、风险点

### 1. 最大风险不是方向，而是执行

这条策略理论上最简单，但现实中最容易被以下因素吃掉：

- 某一腿没有深度
- 两腿价格不是同时可成交
- taker 价格极宽
- fee / gas 吞掉理论边际

### 2. 非标准 market 风险

虽然大部分二元 market 看起来都像 `Yes/No`，但并不意味着都适合 full-set 套利。  
需要特别关注：

- 异常 resolution rule
- 市场临近结算但状态滞后
- 规则可能延迟判定的事件

### 3. 资金效率风险

full-set 套利的一个现实问题是：

- 边际通常很小
- 资金占用时间可能较长

因此评估时不能只看单笔收益，还要看：

- annualized capital efficiency
- settlement cycle length

---

## 八、系统架构

```mermaid
graph TD
    A[Binary Market Scanner] --> B[Rule Auditor]
    B --> C[Pair Book Loader]
    C --> D[Full-Set Pricing Engine]
    D --> E[Virtual Executor]
    E --> F[Ledger]
    A --> G[Settlement Watcher]
    G --> F
```

### 组件说明

- **Binary Market Scanner**：发现标准二元市场
- **Rule Auditor**：用规则 + LLM 过滤非标准 market
- **Pair Book Loader**：同时加载 `Yes` / `No` 盘口
- **Full-Set Pricing Engine**：计算 discount / premium 边际
- **Virtual Executor**：按组合模拟成交
- **Settlement Watcher**：跟踪最终结算

---

## 九、评估指标

- **Executable Discount Edge**
- **Executable Premium Edge**
- **Depth-Adjusted Edge**
- **False Arb Rate**
- **Fill Failure Rate**
- **Capital Efficiency**
- **Net PnL**

其中最重要的不是“发现了多少个理论套利”，而是：

- 真正可执行的比例
- 扣成本后还能剩多少

---

## 十、推荐技术栈

这条策略对技术栈要求最轻：

- **Python**：3.11+
- **HTTP**：`httpx`
- **数据处理**：`polars`
- **落盘**：`duckdb` + `parquet`

若后续要支持链上 `split / merge`，再补：

- Polygon 钱包与签名模块
- CTF 合约交互模块

---

## 十一、10 天落地路线图

### 第 1-2 天：市场发现与规则过滤

- 扫描标准二元 market
- 建立 `Yes/No` token 映射
- 加入 LLM 规则审计

### 第 3-4 天：pair 定价引擎

- 同步 `Yes/No` 订单簿
- 计算 `ask_sum` 与 `bid_sum`
- 加入手续费与滑点模型

### 第 5-6 天：执行模拟

- 开发 taker-only full-set 扫盘模拟
- 增加 partial fill 与缺腿处理

### 第 7-8 天：premium-side 研究

- 加入 `split-sell` 理论模型
- 评估 gas / fee 敏感性

### 第 9-10 天：结算与复盘

- 自动核销持仓
- 输出 executable edge / capital efficiency / false arb

---

## 十二、最终建议

Full-Set 折价套利非常适合成为：

- 第一条结构套利策略
- Polymarket 基础设施自测策略
- 后续更复杂套利策略的底层组件

但要明确：

> **它是最干净的套利，不代表它是最容易赚到钱的套利。**

真正的难点不在公式，而在：

- 执行价格
- 资金效率
- 链上路径

所以 V1 的成功标准应是：

- 能稳定发现标准 market
- 能准确计算 executable edge
- 能区分理论套利与真实套利

只要这三条成立，这份策略文档就具备很强的工程价值。
