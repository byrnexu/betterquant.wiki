# web服务
## 人工干预指令
* POST /v1/manualIntervention

| 名称 | 类型 | 描述 |
| ------ | ------ | ------ |
| stgId | INT | 策略编号 |
| stgInstId | INT | 策略实例编号 |

body中传输JSON格式数据，以下为向10000号策略1号策略实例发送内容为 {"instruction":"Cancel all order"} 的人工干预指令。
```shell
curl -i -k -H "Content-type: application/json" -X POST -d '{"instruction":"Cancel all order"}' \
  "http://localhost/v1/manualIntervention?stgId=10000&stgInstId=1"
```

在 **[人工干预指令处理](策略引擎#人工干预指令处理)** 收到此消息编写代码处理。

<br/>

## 根据区间查询历史行情  
* GET /v1/QueryHisMD/between/SSE/Spot/600888/Trades  
* GET /v1/QueryHisMD/between/SSE/Spot/600888/Orders  
* GET /v1/QueryHisMD/between/SSE/Spot/600888/Tickers  

| 名称 | 类型 | 描述 |
| ------ | ------ | ------ |
| tsBegin | INT64 | 查询区间起点 |
| tsEnd | INT64 | 查询区间终点 |

返回的数据格式：
```json
{
	"statusCode": 0,
	"statusMsg": "Success",
	"recSet": [{
		"exchts": 1678241374300000,
		"localts": 1678265956210031,
		"ordertime": 1678241374300000,
		"orderno": "2012-10006606",
		"price": 13.47,
		"size": 3000.0,
		"side": 2,
		"tradingday": "20230308"
	}, {
		"exchts": 1678241374500000,
		"localts": 1678265956227732,
		"ordertime": 1678241374500000,
		"orderno": "2012-10006645",
		"price": 13.450000000000001,
		"size": 100.0,
		"side": 1,
		"tradingday": "20230308"
	}]
}
```

&emsp;&emsp;
<br/>

## 根据时间点往前查num条记录  
* GET /v1/QueryHisMD/before/SSE/Spot/600888/Trades  
* GET /v1/QueryHisMD/before/SSE/Spot/600888/Orders  
* GET /v1/QueryHisMD/before/SSE/Spot/600888/Tickers  

| 名称 | 类型 | 描述 |
| ------ | ------ | ------ |
| ts | INT64 | 查询区间起点 |
| num | INT | 查询记录数 |

返回的数据格式：
```json
{
	"statusCode": 0,
	"statusMsg": "Success",
	"recSet": [{
		"exchts": 1678241374300000,
		"localts": 1678265956210031,
		"ordertime": 1678241374300000,
		"orderno": "2012-10006606",
		"price": 13.47,
		"size": 3000.0,
		"side": 2,
		"tradingday": "20230308"
	}, {
		"exchts": 1678241374500000,
		"localts": 1678265956227732,
		"ordertime": 1678241374500000,
		"orderno": "2012-10006645",
		"price": 13.450000000000001,
		"size": 100.0,
		"side": 1,
		"tradingday": "20230308"
	}]
}
```
&emsp;&emsp;

<br/>

## 根据时间点往后查num条记录  
* GET /v1/QueryHisMD/after/SSE/Spot/600888/Trades  
* GET /v1/QueryHisMD/after/SSE/Spot/600888/Orders  
* GET /v1/QueryHisMD/after/SSE/Spot/600888/Tickers  

| 名称 | 类型 | 描述 |
| ------ | ------ | ------ |
| ts | INT64 | 查询区间起点 |
| num | INT | 查询记录数 |

返回的数据格式：
```json
{
	"statusCode": 0,
	"statusMsg": "Success",
	"recSet": [{
		"exchts": 1678241374300000,
		"localts": 1678265956210031,
		"ordertime": 1678241374300000,
		"orderno": "2012-10006606",
		"price": 13.47,
		"size": 3000.0,
		"side": 2,
		"tradingday": "20230308"
	}, {
		"exchts": 1678241374500000,
		"localts": 1678265956227732,
		"ordertime": 1678241374500000,
		"orderno": "2012-10006645",
		"price": 13.450000000000001,
		"size": 100.0,
		"side": 1,
		"tradingday": "20230308"
	}]
}
```

&emsp;&emsp;
<br/>
