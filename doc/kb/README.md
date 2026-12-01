# vnpy_xtp 知识库

> vnpy_xtp 是 LPC 对 vnpy 官方 XTP 网关仓的 fork：发行名 `lpc-xtp`（import 名仍是 `vnpy_xtp`），
> 负责把中泰 XTP 柜台的行情与交易接入 vnpy 事件引擎。
> 行情链路已升级到 XTP Pro（`libxtpxquoteapi`），交易链路仍是旧版 XTP 交易 API（`libxtptraderapi`）。
>
> 这份知识库分「总索引 + 4 册」。所有结论都对着代码核对过；仓内旧文档与代码不符的地方在第 1 册
> 「文档与代码漂移」一节逐条列出，以代码为准。不确定的内容一律标注「待确认」，不做臆测。
>
> **代码基线**：`main` @ `a231373`（「去掉已弃用的 MIT 许可证分类器…」）。本知识库位于 `doc/kb/`。

## 1. 分册导航

| 分册 | 文件 | 覆盖内容 | 什么时候看 |
| --- | --- | --- | --- |
| 总索引 | 本文件 | 系统全景、代码地图、版本与打包、已有文档分布、维护约定 | 第一次进入，或不知道去哪找 |
| 1 打包与 SDK | [01-packaging-sdk.md](./01-packaging-sdk.md) | fork 与发行口径、setup.py 编译门控、SDK 头文件与 so 在仓内的布局、部署脚本两形态、生成器代码 | 装包失败、升级 SDK、链接找不到库 |
| 2 交易链路 | [02-trade-chain.md](./02-trade-chain.md) | 登录/会话、下单/撤单字段组装、两融分支、委托与成交回报、订单状态机、资金/持仓/负债查询 | 下单异常、状态不对、两融口径 |
| 3 行情链路 | [03-quote-chain.md](./03-quote-chain.md) | Pro 行情封装 vnxtpmd、订阅/重连/丢弃策略、tick 转换、UDP 行情配置文件生成、全市场查询 | tick 缺失、重复订阅、断线重连 |
| 4 映射与常量 | [04-constants-mappings.md](./04-constants-mappings.md) | 交易所/方向/状态/价格类型/业务类型全部映射表、`xtp_constant.py` 双份说明、两套交易所编号并存问题 | 字段值对不上、加新业务类型 |

## 2. 系统全景

```text
                 vnpy (事件引擎 / MainEngine)
                          ▲ on_tick / on_order / on_trade / on_account / on_position
                          │
        vnpy_xtp/gateway/xtp_gateway.py   （1251 行，唯一网关文件）
        ├── XtpGateway   连接装配、query_last_price、股票名称/ST 缓存
        ├── XtpMdApi(MdApi)    行情：订阅、去重、断线重连、UDP 配置生成
        └── XtpTdApi(TdApi)    交易：登录、下单/撤单、回报、查询
                          │
        vnpy_xtp/api/__init__.py（无条件 import 两个扩展模块）
        ├── vnxtpmd  ← 编译自 api/vnxtp/vnxtpmd/  ← 链接 libxtpxquoteapi.so（Pro 行情，XTPX::API）
        ├── vnxtptd  ← 编译自 api/vnxtp/vnxtptd/  ← 链接 libxtptraderapi.so（旧交易，XTP::API；Linux 库当前缺位，见待确认）
        └── xtp_constant.py（XTP 常量）
                          │
        api/libs/ 与 api/ 下的 SDK 二进制（头文件在 api/include/）
```

上下游关系（本仓之外）：lpc-stock 通过 vnpy MainEngine 使用本网关下单；lpc-stock 内部再经
`LpcOrderRpcServer → XtpGateway` 走 RPC（细节见 lpc-stock/doc/kb 第 4 册）。

## 3. 代码地图

| 路径 | 职责 |
| --- | --- |
| `vnpy_xtp/gateway/xtp_gateway.py` | 网关全部逻辑：映射表、XtpGateway/XtpMdApi/XtpTdApi |
| `vnpy_xtp/api/__init__.py` | 导出 `MdApi`、`TdApi`、`xtp_constant.*`（3 行，无条件 import） |
| `vnpy_xtp/api/vnxtp/vnxtpmd/` | Pro 行情 pybind11 封装（`PYBIND11_MODULE(vnxtpmd)`） |
| `vnpy_xtp/api/vnxtp/vnxtptd/` | 交易 pybind11 封装（`PYBIND11_MODULE(vnxtptd)`，`vnxtptd.h` 是 GBK 编码） |
| `vnpy_xtp/api/include/xtp/` | SDK 头文件（含 Pro 行情 `xtpx_quote_api.h`） |
| `vnpy_xtp/api/libs/`、`vnpy_xtp/api/` | SDK 动态库/导入库；部署时 `libs/` 会拷到 `api/` 作为运行时目录 |
| `vnpy_xtp/api/generator/` | 从 SDK 头文件生成封装代码的脚本与产物（日常不改，升级 SDK 时用） |
| `setup.py` | 编译入口；`_has_trader_lib()` 门控 vnxtptd |
| `setup.cfg` | 发行口径：`lpc-xtp` 2.2.32.2.1 |
| `deploy_vnpy_xtp.sh`、`script/deploy_xtp_pro_linux.sh` | 两种部署形态，见第 1 册 |
| `doc/xtp_pro_market_data_migration.md` | 2026-05-21 的 Pro 行情迁移方案（计划文档，落地度见其 §8） |

## 4. 版本与打包口径（以代码为准）

- `setup.cfg`：包名 `lpc-xtp`，版本 `2.2.32.2.1`，描述里说明这是 LPC fork、替换 PyPI 上的 vnpy_xtp。
- Python import 名保持 `vnpy_xtp` 不变。
- README/CHANGELOG 中「基于 vnpy 2.2.32.2」「Windows/UDP」等说法与现状有出入，见第 1 册漂移清单。

## 5. 已有文档分布（引用不抄写）

| 文档 | 讲什么 | 什么时候看 |
| --- | --- | --- |
| `../xtp_pro_market_data_migration.md` | Pro 行情迁移方案与阶段划分、测试环境地址 | 升级行情、查迁移 TODO |
| `../../script/setup_xtp_pro_sdk.md` | SDK 随仓维护、Windows 安装、UDP local_ip 注意事项 | 装环境 |
| `../../README.md`、`../../CHANGELOG.md` | 上游 vnpy_xtp 的原始说明 | 仅作历史参考，以本知识库为准 |

## 6. 维护约定

1. **以代码为事实来源**：改网关逻辑（映射表、状态机、重连策略）时同步改对应分册；发现文档与代码不符，改文档并在第 1 册漂移清单记一笔。
2. **新增/升级 SDK** 时：更新第 1 册的库清单和版本口径，并消掉相关「待确认」。
3. **新增映射或业务类型** 时：第 4 册的映射表必须同步补全，并写明 XTP 侧数值来源。
4. **每册末尾保留「待确认」**：下一轮维护优先消掉这些项，而不是重新猜一遍。
5. 链接用相对路径：本目录是 `doc/kb/`，指向仓内其他位置用 `../../` 开头的相对路径。

## 7. 术语表

| 术语 | 含义 |
| --- | --- |
| XTP / 新 XT | 中泰证券柜台系统；本仓交易侧用旧版 `XTP::API`（xtptraderapi） |
| XTP Pro / Pro 行情 | 升级后的行情系统 `XTPX::API`（xtpxquoteapi），2026-05 迁移，见第 3 册 |
| 两融 | 融资融券信用账户交易；`margin_trading=True` 分支，`business_type=4`（第 2 册 2.3） |
| side | XTP 报单方向编号（1 买 / 2 卖 / 21–24 两融…），见第 4 册 4.2 |
| order_xtp_id | 柜台订单号，本仓作为 vnpy 的 orderid 使用 |
| exec_id | XTP 成交编号，作为 TradeData.tradeid；上交所可能重复（自成交信号） |
| software_key | 用户开发端授权码（default_setting「授权码」），登录前 setSoftwareKey |
| 应急开关 | `sys_config` 表 `re_auto_login_xtp`，控制行情断线是否自动重连（第 3 册 3.3） |

## 8. 基线说明

- 代码基线：`main` @ `a231373`；工作区基于 `iFrankWu/vnpy_xtp` 全新克隆，未携带本地未提交改动。
- 编写时主工作区另有 2 项未提交改动（`.flake8`、`.gitignore`），与本知识库结论无关，未纳入依据。
- 本次只新增 `doc/kb/` 下的文档，未修改任何代码与原有文档。
