# 第 4 册 · 映射与常量速查

> 全部表格逐条核对自 `vnpy_xtp/gateway/xtp_gateway.py` 头部（35–176 行）与 `vnpy_xtp/api/xtp_constant.py`。
> 改任何一侧都要同步另一侧；新增业务类型先查第 4.4 节。

## 4.1 交易所：两套编号并存（重要陷阱）

网关里同时存在两组「XTP→vnpy」交易所映射，语义**相反**：

| 映射 | 1 | 2 | 使用场景（代码实际用法） |
| --- | --- | --- | --- |
| `EXCHANGE_XTP2VT` | SSE | SZSE | 行情回调 `onDepthMarketData/onQueryAllTickers`、`EXCHANGE_VT2XTP` 反查用于订阅 |
| `MARKET_XTP2VT` | SZSE | SSE | 交易回调 `onOrderEvent/onTradeEvent/onQueryPosition`、下单 `MARKET_VT2XTP[exchange]` |

XTP SDK 官方枚举是 `XTP_EXCHANGE_SH=1 / XTP_EXCHANGE_SZ=2`（见 4.5 常量）：
**行情侧映射与 SDK 一致；交易侧 `MARKET_*` 表与 SDK 相反**，但下单与读回报用的是同一张表，
自洽所以能正常交易。是否为历史 bug 还是当年柜台编号确实不同 → 待确认（4.7）。
任何新代码务必沿用「行情用 EXCHANGE_*、交易用 MARKET_*」的现状，不要混用。

## 4.2 方向 / 开平 / 持仓方向

| 表 | 内容 |
| --- | --- |
| `DIRECTION_STOCK_XTP2VT` | 1→(LONG,NONE) 买；2→(SHORT,NONE) 卖；21/22→(LONG/SHORT,OPEN) 融资买入/卖券还款类；24/23→(LONG/SHORT,CLOSE) 还款类（21 融资买入、22 融券卖出、23 买券还券、24 卖券还款 的业务对应 → 待确认） |
| `DIRECTION_OPTION_XTP2VT` | 1→LONG，2→SHORT |
| `OFFSET_VT2XTP` | NONE=0, OPEN=1, CLOSE=2, CLOSETODAY=4, CLOSEYESTERDAY=5 |
| `POSITION_DIRECTION_XTP2VT` | 0→NET, 1→LONG, 2→SHORT, 3→SHORT |

## 4.3 委托类型 / 状态 / 产品 / 业务 / 协议 / 日志级别

| 表 | 内容 |
| --- | --- |
| `EQUITY_ORDERTYPE_XTP2VT` | 1→LIMIT；4→MARKET（对手方最优价格，A 股即市价-最优五档即时成交剩余撤销口径以柜台为准） |
| `STAR_ORDERTYPE_XTP2VT` | 1→LIMIT；7→MARKET（科创板「市价-最优五档即时成交剩余撤销」对应 XTP 7） |
| `OPTION_ORDERTYPE_XTP2VT` | 1→LIMIT；2→MARKET；8→FOK（限价即手撤） |
| `STATUS_XTP2VT` | 见第 2 册 2.5 状态机表 |
| `PRODUCT_XTP2VT` | 0→EQUITY, 1→INDEX, 2→FUND, 3→BOND, 4→OPTION, 5→EQUITY, 6→FUND |
| `BUSINESS_VT2XTP` | 普通/CREDIT(MARGIN) 键：`{CASH/NONE:0, MARGIN/OPEN/CLOSE:4, OPTION:10}`；下单代码实际直接写 0/4/10 |
| `PROTOCOL_VT2XTP` | TCP=1, UDP=2 |
| `LOGLEVEL_VT2XTP` | FATAL=0 … TRACE=5（注意与 SDK 常量 `XTP_LOG_LEVEL_FATAL=1…TRACE=6` 差 1，见 4.5） |
| `OPTIONTYPE_XTP2VT` | 1→CALL, 2→PUT |

日志级别差 1 的事实在代码里同时存在（`xtp_gateway.py` 用 0–5，`xtp_constant.py` 定义 1–6），
传给 SDK 的 `log_level` 是 0–5 口径 → 是否刻意（0=默认）还是错位 → 待确认（4.7）。

## 4.4 网关暴露的其他常量

- `CHINA_TZ = Asia/Shanghai`；交易时段常量 `9:30–11:30 / 13:00–15:00`（`is_curr_trade_time` 用闭区间）。
- 全局缓存：`symbol_contract_map`、`stock_name_map`、`st_stock_contract_map`（进程级，多网关实例共享）。
- ST 名称判定：`is_st_stock_name`，前缀 `ST / *ST / S*ST / SST`（strip+upper 后 startswith）。

## 4.5 `xtp_constant.py`（220 行）

- 内容：XTP 长度常量（`XTP_TICKER_LEN` 等）、日志级别 1–6、协议 `XTP_PROTOCOL_TCP=1/UDP=2`、
  交易所 `XTP_EXCHANGE_SH=1/SZ=2/UNKNOWN=3`（另有 NQ 新三板相关值）、价格类型 1–9
  （1 限价、2 最优五档即时成交剩余撤销、4 对手方最优、5 全部或撤、8 限价即撤 …）、
  side 1–12/21–29（含两融与担保品划转 27/28/29）、行情类型、开平、业务类型等。
- **双份文件**：`vnpy_xtp/api/xtp_constant.py` 与 `vnpy_xtp/api/generator/xtp_constant.py` 逐字节相同
  （`diff` 为空）。前者是 `api/__init__.py` 里 `import *` 生效的一份；commit `f5dba85` 手工拷贝了一份进 api 根。
  改常量必须同时改两份，否则下次从 generator 重新生成会悄悄回退。
- `XTP_EXCHANGE_UNKNOWN=3` 被 `subscribe_all_tickets` 用作「沪深全市场」参数。

## 4.6 vnpy 对象字段口径速记

- `TickData`：volume/turnover 直接取 XTP 的 `qty/turnover`；五档截前 5；名称来自合约缓存。
- `OrderData.orderid = str(order_xtp_id)`（本地 id）；`TradeData.tradeid = str(exec_id)`。
- `AccountData`：普通账户 `available=buying_power`；信用账户另发一条 `asset_type='CREDIT'`。
- `PositionData`（lpc_common 版）：`frozen = total_qty - sellable_qty`。

## 4.7 待确认

1. `MARKET_XTP2VT` 与 SDK 枚举相反：当年柜台返回是否确有不同，还是纯历史 bug；
   若是 bug，为何交易链路多年自洽（下单与回报同表抵消）。需要一次柜台实测或日志佐证才能翻案。
2. side 21–24 与两融业务（融资买入/融券卖出/买券还券/卖券还款）的一一对应关系，仓内无文档明确写出。
3. 日志级别 0–5（网关）vs 1–6（SDK 常量）的错位是否有意。
4. `PRODUCT_XTP2VT` 里 5/6（LOF/ETF 之类）的 XTP 官方含义需对 SDK 头文件核实。
