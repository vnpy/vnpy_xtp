# 第 3 册 · 行情链路（XTP Pro）

> 覆盖：Pro 行情封装 vnxtpmd、订阅与重连策略、tick 转换与丢弃规则、UDP 行情配置文件生成、
> 全市场查询。事实来源：`vnpy_xtp/gateway/xtp_gateway.py`（行情部分 264–760 行）
> 与 `vnpy_xtp/api/vnxtp/vnxtpmd/`。迁移背景见 `../xtp_pro_market_data_migration.md`。

## 3.1 行情 API 栈（以代码为准）

- commit `f5dba85` 起行情升级为 **XTP Pro Quote**：`vnxtpmd.h` include `xtp/xtpx_quote_api.h`、
  `using namespace XTPX::API;`，运行库 `libxtpxquoteapi.so`（Linux，git 跟踪）/ `xtpxquoteapi.dll`（Windows）。
- 升级动机（类 docstring 原文归纳）：XTP 升级系统后 TCP tick 推送能力提高会造成 socket 断连，
  2023-12-02 起本网关加入订阅过滤、过期 tick 丢弃、重连策略、应急开关等 8 条措施（类 docstring 有完整列表）。

## 3.2 连接与登录（`XtpMdApi.connect` / `login_server`）

1. `createQuoteApi(client_id, path, log_level, False)`：Pro 签名（末位 broadcast/参数以头文件为准）；
   日志目录路径同样按 GBK 编码传入。
2. `setHeartBeatInterval(30)`：心跳/超时 30s。
3. UDP 协议时先 `setConfigFile(quote_config_file 或 自动生成)`（见 3.4），失败则写日志但不中断。
4. `login(ip, port, user, password, protocol, local_ip)` 返回 0 为成功；`local_ip` 默认 `127.0.0.1`。
5. 登录成功后立即：`query_contract()`（沪深全量合约）→ `init()`（启动接收线程）→ `re_subscribe()`。

## 3.3 订阅与重连策略（重点）

- `subscribe(req)`：`subscribeMarketData(symbol, 1, EXCHANGE_VT2XTP[exchange])`；
  `(symbol, exchange)` 只在**首次**加入 `subscribe_request_list`（set），后续重复订阅不再登记。
- `subscribe_all_tickets()`：`subscribeAllMarketData(XTP_EXCHANGE_UNKNOWN)`（沪深全市场，不含新三板），
  并置 `subscribe_all=True`（默认 False）。
- `onDisconnected(reason)`：
  1. 置非连接态、写日志（带累计重连次数）。
  2. 有订阅记录时查系统配置 `re_auto_login_xtp`（`sys_config_repository`，LPC 数据库扩展）：
     值不是 `Y`（忽略大小写）→ **不自动重连**，直接 return（应急开关）。
  3. `sleep(3)` → `re_connect_times += 1` → `login_server()`。
- `re_subscribe()`：先对全部已登记标的 `unSubscribeMarketData` 再重新 `subscribeMarketData`
  ——类 docstring 说明：重连时 XTP 侧可能变成全市场订阅，双方都处理不过来，所以先退订再订。
  原「UDP 不重订阅」的分支已注释掉（代码现状：TCP/UDP 一视同仁重订阅；类 docstring 第 8 条说法滞后）。
- 非订阅 tick 防御：`onDepthMarketData` 里不在 `subscribe_request_list` 的 tick 直接丢弃并打 error 日志
  （`subscribe_all` 时放行）。

## 3.4 UDP 行情配置文件自动生成（`_generate_quote_config`）

写到 `get_folder_path("xtp")/quote_config.ini`，内容要点：

```ini
[md]            decode_flag=1, parse_cpu_id=0
[md.normal]     enable=ON, local_ip=<配置的 local_ip>, L1_buf_capacity=256, L2_buf_capacity=8, enable_efvi=OFF
[md.fpga]       enable=OFF
[subscribe_quote_type]  sh_level2_md_stock=ON, sz_level2_md_stock=ON
```

`connect` 传入「行情配置文件」非空时用外部文件覆盖自动生成。

## 3.5 tick 转换（`onDepthMarketData`）

1. `data_time` 按 `%Y%m%d%H%M%S%f` 解析并加 Asia/Shanghai 时区。
2. **过期丢弃**：早于（等于）`last_tick_time[vt_symbol]` 的 tick 直接忽略（`DateUtil.datetime_a_le_b`）。
3. **非订阅丢弃**：见 3.3。
4. 五档盘口从 `data["bid"/"ask"/"bid_qty"/"ask_qty"]` 取前 5 个。
5. 有合约缓存时全部价格按 `contract.pricetick` `round_to`，并补 `tick.name`。
6. `ticker_status` **未**转换进 TickData（迁移文档 §9.2 规划过位含义，代码未落地）。
7. 成功后更新 `last_tick_time`。

## 3.6 合约与名称查询（ST 识别入口）

`query_contract()` 对 SSE/SZSE 各发一次 `queryAllTickers(exchange_id)`：

- `onQueryAllTickers`：仅 `Product.EQUITY` 下发 `ContractData`（size=1、pricetick=price_tick、
  min_volume=buy_qty_unit）；同时维护三个全局缓存：
  - `symbol_contract_map`（tick 换算 pricetick 用）
  - `stock_name_map`（vt_symbol → 名称）
  - `st_stock_contract_map`：名称前缀命中 `ST/*ST/S*ST/SST`（大写、strip）即入表，否则从表剔除；
    沪深都完成（`last=True`）后写一条「ST股票列表更新完成，共N只…」日志。
- 网关暴露 `query_stock_names()/get_stock_names()/get_st_stock_contracts()` 给上层（lpc-stock）拉取。

## 3.7 最新价查询

- `query_last_price(symbol, exchange, cnt)` → `queryTickersPriceInfo`；回报 `onQueryTickersPriceInfo`
  目前**只写 info 日志**，没有回抛 Tick/事件（vnpy 标准用法里这是登录时补 last_price 的通道，本仓未消费）。
- `query_all_last_price(exchange)` → `queryAllTickersPriceInfo`，同样只写日志。
- `query_local_latest_tick_time(vt_symbol)`：直接查本地 `last_tick_time` 缓存。

## 3.8 迁移文档与代码的对应关系

| 迁移文档条目 | 代码现状 |
| --- | --- |
| 行情先行、交易不动 | ✅ 与 setup.py/网关注状一致 |
| Pro 库进 `api/libs` + 部署脚本 | ✅ 见第 1 册 |
| UDP 组播/EFVI 高性能模式 | 配置文件 `enable_efvi=OFF`、无组播参数——代码只走普通 UDP |
| §8 TODO 8.1–8.4、§9.2 ticker_status | 代码未消费 ticker_status；其余落地度 → 待确认 |

## 3.9 待确认

1. **线上行情协议**：公网测试 `122.112.252.150:3002`（迁移文档/部署脚本口径）走 TCP 还是 UDP、
   lpc-stock 生产配置里的「行情协议」实际取值，本地无从核实。
2. **re_auto_login_xtp 现值**：开关存在 `sys_config` 表（lpc-stock DB 侧），线上是 Y 还是 N 待确认。
3. `createQuoteApi(1, SAVE_PATH, 4, False)` 第 1、4 参在 Pro SDK 头文件中的确切语义（client flag / broadcast）。
4. Pro 行情是否推送 `onRtnBid1Ask1/onRtnOrderBook/onRtnTickByTick*` 等逐笔回调、网关是否订阅：
   `vnxtpmd.cpp` 封装了哪些回调需对 `xtpx_quote_api.h` 逐一核对，本轮只确认 Python 层未使用逐笔回调。
