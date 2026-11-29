
## Python 科学计算生态

~~~

Python
├─ Pandas
├─ Polars
├─ NumPy
├─ TA-Lib
├─ Backtrader
├─ PyTorch
├─ SciPy
├─ Scikit-Learn
├─ TensorFlow
├─ StatsModels
└─ DuckDB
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

