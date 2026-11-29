
## Python 科学计算生态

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




