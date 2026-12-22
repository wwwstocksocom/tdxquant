
## 通用函数

### 获取版本信息get_version

~~~
print("当前的tdxaidata版本号是：" + tdxaidata.__version__)
~~~

output

~~~
当前的tdxaidata版本号是：1.3.1
~~~




## 分类/板块成份股

### 证券代码列表 - get_stock_list

~~~
stock_list_data = tqs.get_stock_list(5, 1)  # 获取所有股票列表
print(stock_list_data)
~~~

## TdxAiData特有函数

### 2. F10股票综合信息get_misc_data

~~~
misc_data = tqs.get_misc_data(stock_code="300750.SZ")
print(misc_data)
~~~

output

~~~


{
  "行业地位": "动力电池使用量连续多年排名全球第一",
  "行业地域": "电池",
  "地区": "福建-宁德市",
  "主营业务": "动力电池、储能电池的研发、生产、销售。",
  "所属板块": "低空经济,通达信88,含H股,固态电池,小米汽车概念,海峡西岸,储能,特斯拉概念,钠电池,新能源车,锂电池概念,动力电池回收,百元股,大盘股,绩优股,通达信热股,昨成交20,非周期股,回购计划,券商金股,保险新进,高应收款,员工持股,基金重仓,保险重仓,行业龙头,股权转让,陆股通重仓,MSCI成份",
  "所属主题": "并购基金,参股保险,长安汽车概念,宁德时代概念,蔚来汽车概念,动力电池生产,罗素大盘",
  "最新分红": "每10股派14.11元(含税)",
  "最近解禁": "未来三个月无",
  "总质押数": "2965.00万股",
  "占总股本比": "0.67%",
  "减持计划": "无减持计划",
  "北向成交": "11月6日成交36.78亿,深股通排名第2"
}

~~~

see:https://help.tdx.com.cn/quant/docs/markdown/mindoc-1hjbidnohpjn4/mindoc-1ho92iob82c58.html


### 3. 获取股票历史分笔成交get_tick_data (没有五档数据)

获取2000年时股票的历史分笔成交
~~~
import pandas as pd
from tdxaidata import tqs

ticks = tqs.get_tick_data(
    stock_code="000001.SZ",
    date="20000609",
    startxh=0,
    wantnum=1800
)
print(ticks)
~~~
output
~~~
     BSFlag  Price    Time Volume
0         0  18.89  093000    317
1         0  18.90  093000   1032
2         1  18.90  093000     39
3         1  18.90  093000      4
4         0  18.93  093100     29
...     ...    ...     ...    ...
1371      1  18.35  145900      7
1372      1  18.35  145900     61
1373      0  18.35  145900     25
1374      0  18.35  145900     23
1375      0  18.35  145900      6

[1376 rows x 4 columns]
~~~












https://help.tdx.com.cn/quant/
