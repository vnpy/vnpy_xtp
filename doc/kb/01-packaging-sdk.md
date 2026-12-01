# 第 1 册 · 打包、发行与 SDK

> 覆盖：fork 与发行口径、setup.py 编译门控、SDK 二进制与头文件布局、两套部署脚本、生成器目录、文档与代码漂移清单。
> 所有事实取自 `main` @ `a231373`。

## 1.1 fork 与发行口径

| 事实 | 来源 |
| --- | --- |
| 这是 vnpy 官方 vnpy_xtp 仓的 LPC fork，remote 为 `iFrankWu/vnpy_xtp` | 仓库 remote |
| 发行名 `lpc-xtp`，版本 `2.2.32.2.1`，描述注明替换 PyPI 的 vnpy_xtp | `setup.cfg` |
| Python import 名仍是 `vnpy_xtp`（覆盖上游 import 空间） | 包目录结构 |
| 与上游最大的分叉：行情链路升级 XTP Pro（commit `f5dba85`「升级行情接入至 XTP Pro 1.1.0-r.1」） | `git log` |

## 1.2 setup.py：编译门控与链接（`setup.py`，87 行）

- 只编译两个扩展：
  - `vnxtpmd`：**无条件编译**，`libraries=["xtpxquoteapi"]`（Pro 行情库）。
  - `vnxtptd`：由 `_has_trader_lib()` 门控——Windows 看 `vnpy_xtp/api/libs/xtptraderapi.lib`；
    Linux 看 `api/libs/libxtptraderapi.so` **或** `api/libxtptraderapi.so`，两者都没有就不编译交易扩展。
- Linux 链接参数：`-std=c++17 -O3`，`runtime_library_dirs=["$ORIGIN"]`（运行时从扩展模块所在目录找 so）。
- Mac 平台 `get_ext_modules()` 直接返回 `[]`（无官方库支持）。
- **一致性风险（代码事实）**：`vnpy_xtp/api/__init__.py` 只有 3 行，无条件
  `from .vnxtpmd import MdApi` / `from .vnxtptd import TdApi`。如果构建机上交易库缺位导致
  vnxtptd 未编译，import `vnpy_xtp.api` 会直接 ImportError——行情-only 的构建方式在当前
  `__init__.py` 下不可用。→ 待确认（见 1.7）。

## 1.3 SDK 二进制与头文件在仓内的布局

| 位置 | 内容 | 说明 |
| --- | --- | --- |
| `vnpy_xtp/api/include/xtp/` | SDK 头文件 | 含 Pro 行情头 `xtpx_quote_api.h`（namespace `XTPX::API`）与旧交易头 `xtp_trader_api.h`（`XTP::API`） |
| `vnpy_xtp/api/libs/libxtpxquoteapi.so` | Pro 行情 Linux 库（约 2.7M） | 编译期链接对象 |
| `vnpy_xtp/api/libxtpxquoteapi.so` | 同一库的运行时副本 | 配合 `$ORIGIN` 运行时加载 |
| `vnpy_xtp/api/libs/libxtptraderapi.so`、`vnpy_xtp/api/libxtptraderapi.so` | 交易 Linux 库（约 2.1M） | **git 跟踪状态见待确认 1.7**：若不在仓内，Linux 克隆构建时 vnxtptd 不编译 |
| `vnpy_xtp/api/libs/xtptraderapi.dll/.lib`、`xtpxquoteapi.dll/.lib` | Windows 库与导入库 | 在仓内 |
| `vnpy_xtp/api/xtptraderapi.dll`、`xtpxquoteapi.dll` | Windows 运行时副本 | 由部署脚本从 `libs/` 拷贝 |

`script/deploy_xtp_pro_linux.sh` 的做法印证了这个双目录约定：先把 `api/libs/` 下的库同步到 `api/`，再 `pip3 install .`。

## 1.4 两套部署脚本

| 脚本 | 形态 | 关键步骤 |
| --- | --- | --- |
| `deploy_vnpy_xtp.sh`（仓根） | 从 `vnpy_xtp.tar.gz` 解包到 `/home/ubuntu/workspace/vnpy_xtp`，旧目录改名做日期备份，然后 pip 安装 | 离线/整包部署 |
| `script/deploy_xtp_pro_linux.sh`（189 行） | 默认用**仓内自带**头文件+库：同步 `libs/`→`api/` → `pip3 install .` → `verify_md_api`（import vnxtpmd、`createQuoteApi` + `getApiVersion` 冒烟） | Pro 行情部署主线 |
| 同上，`--refresh-sdk <dir> [--trader-lib <dir>]` | 从外部 SDK 目录刷新头文件与库（SDK 升级入口） | 中泰发新 SDK 时 |

脚本尾部会打印公网测试行情地址 `122.112.252.150:3002` 和验证示例路径
`lpc-stock/examples/no_ui/start_client_xtp_pro.py`（后者在 lpc-stock 仓，本仓内不存在该文件）。

## 1.5 生成器目录 `api/generator/`

- `generate_api_functions.py`（325 行）、`generate_data_type.py`、`generate_struct.py`：从 SDK 头文件生成
  `xtp_*_source_*.cpp` / `xtp_*_header_*.h` 等封装代码，以及 `xtp_typedef.py`、`xtp_quote_struct.py`、`xtp_oms_struct.py`。
- `old/` 是旧版生成产物。
- 日常不改这里；升级 SDK 时重新生成再对 vnxtpmd/vnxtptd 手工封装做增量调整。
- `xtp_constant.py` 在这里有一份，与 `api/xtp_constant.py` 逐字节相同（见第 4 册 4.5）。

## 1.6 文档与代码漂移清单（以代码为准）

| # | 文档说法 | 代码事实 | 结论 |
| --- | --- | --- | --- |
| 1 | README「本仓库基于 vnpy 2.2.32.2」、徽章 2.2.32.2.1 | 行情已换 Pro `libxtpxquoteapi`（f5dba85），交易仍是旧 XTP | README 只反映上游基线，行情口径看第 3 册 |
| 2 | README/CHANGELOG 未提及 Pro 行情、lpc-xtp | `setup.cfg` 已改 `lpc-xtp`；`doc/xtp_pro_market_data_migration.md` 是迁移方案 | 旧文档属上游历史，fork 后的事实看本知识库 |
| 3 | README 的使用示例面向上游原始行为 | 网关已加订阅去重、过期 tick 丢弃、自动重连、两融/ST 支持等 LPC 改动 | 见第 2、3 册 |
| 4 | 迁移文档是「方案」时态 | setup/部署脚本已按「行情先行」落地；交易链路未迁移 | 迁移文档 §8 的 TODO 8.1–8.4 落地度 → 待确认（1.7） |
| 5 | 跟踪了 `build/lib.win-amd64-cpython-310/`、`cpp/buildWin64/`、`.vs/` 等构建产物 | 确实在 git 索引里 | 属仓库历史卫生问题，勿在这些路径找源码 |

## 1.7 待确认

1. **Linux 交易库是否在 git 里**：主工作区 `api/libs/libxtptraderapi.so`、`api/libxtptraderapi.so` 存在，
   但本知识库编写时未逐字节核对它们是否被 git 跟踪。若不在，则任何 Linux 克隆都构建不出 vnxtptd，
   而 `api/__init__.py` 无条件 import vnxtptd 会让整个包不可用——这决定了「线上交易进程实际装的是什么包」。
2. **线上运行版本**：线上 lpc-stock 进程安装的 lpc-xtp 版本、所在机器、启动方式，本地无从核实。
3. **迁移文档 §8 TODO 8.1–8.4** 的完成度（其中交易链路迁移、ticker_status 利用等项）。
4. **XTP Pro SDK 的具体版本号**：commit 说明写 1.1.0-r.1，`getApiVersion` 实测值未在本环境验证。
5. **SDK 再分发许可**：中泰 SDK 二进制随公开仓分发是否有授权约束，未见仓内说明。
