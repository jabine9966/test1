# SOL Intraday PWA

独立的 SOLUSDT 永续合约日内分析 PWA，数据源限定为 Binance USDⓈ-M Futures，不读取 SOLVUSDT、现货或其他交易所。

## 功能范围

1. 价格结构：多周期 K 线、EMA20/EMA50、VWAP、ATR、ADX/+DI/-DI、摆动高低点与关键价位。
2. OI 与价格联动：实时 OI、5分钟历史 OI、价格/OI 同向与背离识别。
3. CVD 与主动成交：K线主动买卖差估算、实时 aggTrade 主动方向、大额主动成交统计。
4. 多空结构：全市场账户多空比、大户账户多空比、大户持仓量多空比及其分歧。
5. 关联分析：跨指标证据、市场状态评分、数据覆盖率/时效检查、条件式限价交易场景或明确暂不交易。

## 部署

GitHub 仓库 Settings → Pages → Build and deployment → Deploy from a branch，选择 main 与根目录部署。部署后访问 GitHub Pages 地址。iPhone 使用 Safari 分享菜单中的“添加到主屏幕”安装。

## 数据口径与限制

- 价格、OI、CVD 和多空结构均来自 Binance USDⓈ-M SOLUSDT 永续合约。
- CVD 的历史主动买卖额通过 1分钟 K线 q/Q 字段估算；实时逐笔聚合成交通过 aggTrade 的 buyer-maker 标志判定主动方。两种来源口径不同，界面分别展示，不将其伪装成同一条连续逐笔历史序列。
- OI 变化本身不能区分新增多头和新增空头。多空比反映账户/持仓群体结构，不等于净仓位。
- 浏览器后台和锁屏可能暂停 WebSocket/定时任务；这不是 24/7 后台采集器。
- 缺失的 K线或历史点不会插值补造。指标覆盖不足时降低证据强度并禁止生成可执行交易计划。
- 所有交易计划为研究参考，不会连接账户或自动下单。

## 本地存储

IndexedDB 保存有限滚动窗口的 K线、OI 与 CVD 数据；保留时长可配置。设置页可扫描浏览器站点存储估算、清理历史、导出 JSON 备份。浏览器提供的总占用仅为估算值。

## 代码包与更新

页面完整前端（HTML、CSS、JavaScript）打包在 page.html.gz，入口 index.html 使用浏览器原生 DecompressionStream 解压加载。后续修改可解压该文件后编辑，再重新 gzip 并提交；每次发布必须同步递增 version.json 并更新 sw.js 的缓存版本常量。

## 版本限制

当前是首个集成版本。Binance Futures 数据接口可能受地区、CORS、频率限制或接口可用性影响；页面会显示数据状态，不保证浏览器后台持续运行。


## 数据链路诊断（1.0.1）

- 页面总览顶部新增数据链路诊断面板，分别识别 K 线、行情快照、OI、多空结构、CVD 和 WebSocket 的请求状态。
- HTTP 451 会明确标记为 Binance Futures 区域访问限制；HTTP 429 会标记为请求限流。若浏览器跨域策略阻止读取响应状态，则提示网络/CORS/区域限制待区分。
- CVD 状态会标明历史值来自 K 线 q/Q 主动买卖额估算，不将其标为逐笔历史 CVD。
- 本次诊断面板用于定位故障，不会伪造或替换缺失数据。若 Binance 官方接口在当前网络环境返回 451，需要采用当地合规可访问且明确提供 Binance Futures 原始市场数据的服务，不能用其他交易所数据代替。
