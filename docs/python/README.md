
## Python 科学计算生态

这是一份按量化与股票分析工作流（数据获取 → 存储查询 → 指标计算 → 统计机器学习 → 回测 → 可视化看板）整理的 Python 股票与量化生态图谱，树状结构。

~~~

Python
├─ Pandas          # 单核CPU分析
├─ Polars          # 负责计算，多核CPU分析
├─ NumPy           # 数学计算
├─ SciPy           # 高级数学库
├─ TA-Lib          # 技术指标库,负责提供MACD等
├─ Backtrader      # 量化，经典回测框架
├─ VectorBT        # 量化，超级高速回测
├─ PyTorch         # 负责模型，深度学习框架，Meta出品
├─ Scikit-Learn    # 机器学习
├─ TensorFlow      # 深度学习框架，Google出品
├─ StatsModels     # 金融统计分析，比Sklearn更偏学术
├─ Matplotlib      # 可视化
├─ Plotly          # 高级交互图表
├─ Streamlit       # 数据可视化与仪表板
└─ DuckDB          # 负责查询，数据仓库分析
~~~


~~~
Python 股票/量化生态
│
├─ 数据获取 (Data Ingestion)
│  ├─ yfinance         # 免费美股/港股/ETF历史行情与财报
│  ├─ AKShare          # 免费开源财经数据接口（偏重A股、港股、期货等）
│  ├─ Tushare          # 老牌国内金融数据接口（需积分/Token）
│  ├─ OpenBB           # 开源投资研究平台，聚合多源行情与基本面
│  └─ CCXT             # 数字货币交易所统一接口（若涉及Crypto）
│
├─ 数据处理与存储查询 (Data Engineering & Storage)
│  ├─ Pandas           # 单核CPU分析，金融时间序列处理标配
│  ├─ Polars           # 多核CPU高性能分析，Rust底层，适合大数据量
│  ├─ DuckDB           # 嵌入式分析型数据库，直接用SQL高速查询Parquet/CSV
│  └─ ArcticDB / ClickHouse # 专门针对海量Tick级金融时序数据的存储引擎
│
├─ 数学计算与特征工程 (Math & Technical Indicators)
│  ├─ NumPy            # 底层数组与矩阵高速数学计算
│  ├─ SciPy            # 高级科学计算（最优化、插值、统计分布等）
│  ├─ TA-Lib           # 经典C语言底层技术指标库（MACD、RSI、布林带等）
│  └─ Pandas-TA / Numba # 纯Python技术指标扩展 / JIT编译加速自定义因子
│
├─ 统计建模与机器学习 (Stats & ML/DL)
│  ├─ StatsModels      # 金融计量经济学（ARIMA、GARCH波动率、协整检验）
│  ├─ Scikit-Learn     # 传统机器学习（随机森林、XGBoost前置特征管道等）
│  ├─ LightGBM / XGBoost # 表格型因子挖掘与多因子选股模型主力
│  ├─ PyTorch          # 深度学习框架（Meta出品，时序预测、Transformer、强化学习）
│  └─ TensorFlow       # 深度学习框架（Google出品）
│
├─ 策略回测与绩效评估 (Backtesting & Risk)
│  ├─ Backtrader       # 经典事件驱动回测框架，逻辑贴近实盘但速度较慢
│  ├─ VectorBT         # 向量化超高速回测，基于NumPy/Numba，适合海量参数寻优
│  ├─ Qlib             # 微软开源AI量化投资平台（全流程因子到回测）
│  └─ QuantStats / Pyfolio # 专业策略绩效分析报告（夏普比率、最大回撤、归因）
│
├─ 实盘交易执行 (Live Execution)
│  ├─ vn.py (VeighNa)  # 国内主流量化交易系统框架（期货/股票）
│  └─ ib_insync        # 盈透证券 (Interactive Brokers) 异步Python接口，适合美股/港股实盘
│
└─ 可视化与交互看板 (Visualization & UI)
   ├─ Matplotlib       # 静态基础绘图，适合研究报告出图
   ├─ Plotly           # 高级交互图表（支持缩放、悬停看K线与买卖点）
   ├─ mplfinance       # 专用于绘制金融K线图、成交量及均线叠加
   └─ Streamlit        # 纯Python快速搭建交互式策略参数调节与监控仪表板


~~~

### pandas

~~~
import pandas as pd

df = pd.read_csv("stock.csv")

# 计算20日均线
df["MA20"] = df["close"].rolling(20).mean()

# 筛选涨停股票
result = df[df["pct_chg"] > 9.8]

~~~


### Polars

底层是Rust实现，比 Pandas 快很多,内存占用更少,支持多核并行

~~~
import polars as pl
df = pl.scan_parquet("stocks.parquet")

result = (
    df.group_by("code")
      .agg(pl.col("close").mean())
)

~~~


### talib

~~~
import talib

df["RSI"] = talib.RSI(df["close"], 14)
~~~


### DuckDB

读取json文件集合

#### Parquet
Parquet 将同一列的数据放在一起存储，从而大幅提升查询性能并减少存储占用。



## data visualization




