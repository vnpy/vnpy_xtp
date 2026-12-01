# 第 2 册 · 交易链路

> 覆盖：`XtpTdApi` 的登录/会话、下单与撤单的字段组装、两融分支、委托/成交回报与状态机、
> 资金/持仓/信用查询。事实来源：`vnpy_xtp/gateway/xtp_gateway.py`（交易部分 527–1251 行）
> 与 `vnpy_xtp/api/vnxtp/vnxtptd/`（pybind11 封装，头文件 GBK 编码）。

## 2.1 交易 API 栈（以代码为准）

- 封装类 `TdApi` 继承 SDK 的 `TraderSpi`（namespace `XTP::API`，旧版交易 API），
  运行库为 `libxtptraderapi.so`（Linux）/ `xtptraderapi.dll`（Windows）。**交易未随行情升级 Pro。**
- pybind 绑定在 `vnxtptd.cpp` 尾部（`PYBIND11_MODULE(vnxtptd)`）：`createTraderApi/init/exit/login/logout/
  insertOrder/cancelOrder/query*` 等全量导出。
- `insertOrder(const dict &req, uint64_t session_id) -> uint64_t`：Python 侧传字典，C++ 侧组装
  `XTPOrderInsert`；`cancelOrder(uint64_t order_xtp_id, uint64_t session_id)`。

## 2.2 连接与登录（`XtpTdApi.connect` / `login_server`）

1. `connect()`：协议固定 `PROTOCOL_VT2XTP["TCP"] = 1`（**交易没有 UDP 选项**）。
2. `createTraderApi(client_id, path, log_level)`：日志目录 `get_folder_path("xtp")` 且路径按 GBK 编码传给 SDK。
3. `setSoftwareKey(授权码)` → `subscribePublicTopic(0)`（resume 方式 0 = 从本交易日重传）→ `login_server()`。
4. `login()` 返回非 0 即 session_id：
   - 成功：`init()` + `init_contract_data()`（vnpy 侧查询启动）。
   - 失败：`sleep(3)` 后递归重试，上限 `max_retry_login_times = 3600`（约 3 小时）。
   - 登录末尾固定 `query_option_info()`（查期权合约，`queryOptionAuctionInfo`）。
5. `onDisconnected(session, reason)`：置非连接态后**立即** `login_server()`（无退避 sleep，与行情侧不同；
   SDK 注释本身建议断线后由用户重登，见 `vnxtptd.h` OnDisconnected 注释）。

## 2.3 下单（`send_order`）

前置拒绝：

- `req.exchange not in MARKET_VT2XTP` → 拒。
- 两融账户且 `offset == Offset.NONE` → 拒（两融必须显式开平方向）。

字段组装按品种分两条路：

| 分支 | 判定 | 关键字段 |
| --- | --- | --- |
| 期权 | `len(req.symbol) == 8` | `side=DIRECTION_OPTION_VT2XTP`、`position_effect=OFFSET_VT2XTP`、`price_type∈OPTION_ORDERTYPE_VT2XTP{1 LIMIT,2 MARKET,8 FOK}`、`business_type=10` |
| 股票-科创板 | 代码以 `688` 开头 | `price_type` 用 `STAR_ORDERTYPE_VT2XTP{1 LIMIT,7 MARKET}` |
| 股票-其他 | 其余 | `price_type` 用 `EQUITY_ORDERTYPE_VT2XTP{1 LIMIT,4 MARKET}` |

两融（`margin_trading=True`，由 `onQueryAsset` 见 `account_type==1` 置位）：

- 融资买入（`req.get_is_buy_with_rongzi()` 为真，vnpy 侧扩展字段）：`side = DIRECTION_STOCK_VT2XTP[(direction, offset)]`、`business_type=4`。
- 信用普通交易：`business_type=4`、`side` 按 `(direction, Offset.NONE)` 查表——代码注释写明对应柜台的
  担保品买/卖（28/29 语义）。
- 普通账户：`business_type=0`，`side = DIRECTION_STOCK_VT2XTP[(direction, Offset.NONE)]`（买=1，卖=2）。

下单后本地立即 `req.create_order_data(orderid, gateway_name)` 生成 SUBMITTING 委托推给 vnpy，
`orderid` 即 `insertOrder` 返回的本地 order_client_id 字符串形式，存入 `self.orders`。

## 2.4 撤单

- `cancel_order(req)` → `self.cancelOrder(int(req.orderid), self.session_id)`，无本地预检。
- 失败回报 `onCancelOrderError`：`error_id` 非 0 时写「撤单失败」错误日志；SDK 保证只在出错时回调。
- **部撤状态 XTP 不推**（`vnxtptd.h` OnOrderEvent 注释）：部分成交由成交回报累计，见 2.5。

## 2.5 委托与成交回报、状态机

`onOrderEvent(data, error, session)`：

- `error["error_id"]` 非 0 时写「交易委托失败了」日志（订单仍按回报继续处理）。
- 方向还原：期权走 `DIRECTION_OPTION_XTP2VT + OFFSET_XTP2VT`；股票走 `DIRECTION_STOCK_XTP2VT[data["side"]]`
  （元组表含两融 side 21/22/23/24）。价格类型按 688 前缀选表，未知值兜底 `OrderType.MARKET`。
- 首见 `order_xtp_id` 建新 `OrderData`（含 `qty_traded` 初值），再见更新 `traded/status`。
- `datetime` 缺失时用回报 `insert_time`（`%Y%m%d%H%M%S%f`，Asia/Shanghai）。

状态映射 `STATUS_XTP2VT`（XTP order_status → vnpy Status）：

| XTP | 1 | 2 | 3 | 4 | 5 | 6 | 0/7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 语义 | 全部成交 | 部分成交 | 部分撤 | 未成交 | 已撤单 | 废单 | 已提交/待报 |
| vnpy | ALLTRADED | PARTTRADED | CANCELLED | NOTTRADED | CANCELLED | REJECTED | SUBMITTING |

> 注意 XTP 的「部撤(3)」直接映射为 CANCELLED；部成状态 XTP 不通过 OnOrderEvent 推送。

`onTradeEvent(data, session)`：

- `tradeid = str(exec_id)`。SDK 注释提示上交所 exec_id 可能重复（自成交识别：两笔相同 exec_id 即自成交），
  网关代码未做去重。
- 本地累计 `order.traded += trade.volume` 后改判 PARTTRADED/ALLTRADED 并重推 `on_order`；找不到委托时写
  「成交找不到对应委托」日志。
- 每次成交后 `query_account() + query_credit_asset()` 触发资产刷新。

## 2.6 查询链路

| 方法 | SDK 调用 | 回报处理 |
| --- | --- | --- |
| `query_account` | `queryAsset(session_id, reqid)` | `onQueryAsset`：`AccountData(balance=total_asset, frozen=withholding_amount)`，`available=buying_power`；`account_type==1` 置 `margin_trading`、`==2` 时重算 frozen 并置 `option_trading` |
| `query_position` | `queryPosition("", ...)` | `onQueryPosition`：`frozen = total_qty - sellable_qty`，含 `avg_price/unrealized_pnl/yesterday_position`；`market==0` 跳过 |
| `query_credit_asset` | `queryCreditFundInfo` | `onQueryCreditFundInfo`：`asset_type='CREDIT'` 的 `AccountData`（all_asset/all_debt/guaranty/maintenance_ratio/line_of_credit） |
| `query_credit_debt` | `queryCreditDebtInfo` | `onQueryCreditDebtInfo`：`debt_type==1`（融资负债）按 ticker 聚合 SHORT 方向 `PositionData`，`last` 时统一下发并清空缓存 |
| `query_option_info` | `queryOptionAuctionInfo` | `onQueryOptionAuctionInfo`：期权 `ContractData`，`OptionType` 走 `OPTIONTYPE_XTP2VT{1 CALL,2 PUT}` |

`PositionData` 用的是 `lpc_common.trader.position_data`（LPC 公共库），不是 vnpy 原生 PositionData。

## 2.7 定时查询（`init_query` / `process_timer_event`）

- 注册 `EVENT_TIMER`；交易时段（9:30–11:30、13:00–15:00）内**跳过**一切定时查询（性能保护）。
- 轮转队列 `query_functions` 当前只保留 `[query_position]`（`query_account` 已被注释掉，资金改为成交驱动）。

## 2.8 已知边界（代码事实）

- `onTradeEvent` 中「成交找不到对应委托」分支：`order` 未定义，随后的
  `if order.status in [PARTTRADED, ALLTRADED]` 会抛 `UnboundLocalError`（回报链路会断一次）。修复属代码任务，本册只登记事实。
- `XtpTdApi.__init__` 中 `userid/client_id/server_port` 等标注为 str，实际赋 int/str 混用，类型注解不可信。
- 交易登录失败靠递归 `login_server()` 重试，最长约 3 小时；期间无 timer 兜底。

## 2.9 待确认

1. 线上交易进程实际连接的柜台地址/端口与账号类型（普通/两融），本地代码与配置无法核实。
2. lpc-stock 侧 `LpcOrderRpcServer → XtpGateway` 的调用参数与频控口径（见 lpc-stock/doc/kb 第 4 册）。
3. `req.get_is_buy_with_rongzi()` 是 LPC 在 vnpy OrderRequest 上的扩展，具体语义以 lpc-stock/vnpy 主仓为准。
4. 交易 API 是否在升级计划中（迁移文档把交易列为「可选后续阶段」）。
