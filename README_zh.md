<p align="right"><a href="README.md">English</a> | <b>中文</b></p>

# 股票预测
股票价格预测数据集，包含AAPL（苹果）和SPY（标普500 ETF）历史交易数据。  
本项目构建面向股票价格预测研究的历史交易数据集，包含苹果公司（AAPL）约27年和标普500 ETF（SPY）约15年的日线级别交易数据，为后续特征工程、机器学习建模和回测分析提供数据基础。  
数据集支持多种预测任务：方向预测（二分类）、价格预测（回归）、波动率预测。

# 时间表
#### 2025.07.27
获取SPY（标普500 ETF）历史交易数据（2,517个交易日）  
#### 2025.08.18
获取AAPL（苹果公司）历史交易数据（5,256个交易日）  
#### 2025.08.19
完成数据质量检查和格式统一

# 目录
<a href="#1-项目介绍">1 项目介绍</a>  
- <a href="#关于股票数据">1.1 关于股票数据</a>  
- <a href="#目录结构">1.2 目录结构</a>  
- <a href="#数据规格">1.3 数据规格</a>  

<a href="#如何使用">2 如何使用</a>  
- <a href="#数据读取">2.1 数据读取</a>  
- <a href="#特征工程">2.2 特征工程</a>  
- <a href="#预测任务">2.3 预测任务</a>  

<a href="#开发说明">3 开发说明</a>  

<a href="#已知问题">4 已知问题</a>  


# 1 项目介绍
## 1.1 关于股票数据
股票价格预测是量化金融的核心任务，历史交易数据（OHLCV）是建模的基础。AAPL作为全球市值最大的科技公司之一，SPY作为跟踪标普500指数的ETF，两者结合可以研究个股与市场基准的关系。

目前常见的数据源对比：

| 数据源 | 相关要点 |
| ------ | ------ |
| Yahoo Finance | 免费，数据质量好，支持长期历史数据 |
| Alpha Vantage | 免费API但调用次数受限 |
| Quandl | 数据全面但免费版本有限制 |
| Wind/Bloomberg | 专业金融数据终端，价格昂贵 |

本项目使用**Yahoo Finance格式CSV数据**，包含标准的OHLCV字段：

| 标的 | 行数 | 时间范围 | 列数 | 特色字段 |
| ------ | ------ | ------ | ------ | ------ |
| AAPL | 5,256 | 约1998年起 | 6 | 标准OHLCV |
| SPY | 2,517 | 约2010年起 | 8 | OHLCV + dividends + splits |

## 1.2 目录结构
| 序号 | 文件名称 | 说明 |
| ------ | ------ | ------ |
| 1 | `AAPL.csv` | 苹果公司股票数据（5,256行，273KB） |
| 2 | `spy.csv` | 标普500 ETF数据（2,517行，135KB） |

## 1.3 数据规格
AAPL.csv字段：

| 字段 | 类型 | 说明 |
| ------ | ------ | ------ |
| `Date` | string (YYYY-MM-DD) | 交易日期 |
| `Open` | float | 开盘价 |
| `High` | float | 最高价 |
| `Low` | float | 最低价 |
| `Close` | float | 收盘价 |
| `Volume` | int | 成交量 |

spy.csv字段：

| 字段 | 类型 | 说明 |
| ------ | ------ | ------ |
| `date` | string (YYYY-MM-DD) | 交易日期 |
| `open/high/low/close` | float | OHLC价格 |
| `volume` | int | 成交量 |
| `dividends` | float | 分红 |
| `splits` | float | 拆股比例 |

# 2 如何使用
## 2.1 数据读取
```python
import pandas as pd
aapl = pd.read_csv('AAPL.csv', parse_dates=['Date'], index_col='Date')
spy = pd.read_csv('spy.csv', parse_dates=['date'], index_col='date')
```

## 2.2 特征工程
```python
# 技术指标
df['MA5'] = df['Close'].rolling(5).mean()
df['MA20'] = df['Close'].rolling(20).mean()
df['RSI'] = compute_rsi(df['Close'], 14)

# 收益率
df['return'] = df['Close'].pct_change()
df['log_return'] = np.log(df['Close'] / df['Close'].shift(1))

# 市场因子（SPY作为基准）
df['market_return'] = spy['close'].pct_change()
df['beta'] = df['return'].corr(df['market_return'])
```

## 2.3 预测任务
| 任务 | 目标 | 类型 |
| ------ | ------ | ------ |
| 方向预测 | 明日涨跌 | 二分类 |
| 价格预测 | 明日收盘价 | 回归 |
| 波动率预测 | 未来波动率 | 回归 |

# 3 开发说明
- 数据格式为Yahoo Finance标准格式，可直接用于pandas处理
- SPY包含dividends和splits字段，支持复权收益计算
- AAPL和SPY时间范围有重叠（2010-2025），可以进行跨标的研究

# 4 已知问题
1. 项目仅包含原始数据，尚无Python处理代码
2. 需要确认是否存在缺失值或异常值
3. AAPL在数据时间范围内有多次拆股，需要注意价格复权
