

> 重要：完整的请求格式请参考[API请求、返回格式说明](https://github.com/Biboxcom/API_Docs/wiki/REST_Request_Response)，以下描述API接口时只列出部分。


## 合约账户信息(需要apikey)
### 查询合约资产
POST https://api.bibox.com/v1/cquery

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |

POST请求方法：query/assets

返回结果说明
```
{
    "result":[
        {
            "result":{
                "balance":"97.2378", // 可用余额
                "freeze":"1.7326", // 冻结金额
                "profit":"-2.4327", 
                "margin":"1.7326",
                "imargin":"0.0000",
                "total_balance":"98.8397",
                "BTCValue":"0.02528321",
                "CNYValue":"664.61",
                "USDValue":"98.84",
                "floatProfitBTC":"-0.00003344",
                "floatProfit":"-0.1308",
                "profitBTC":"-0.00062226",
                "freezeBTC":"0.00044322"
            },
            "cmd":"query/assets"
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"query/assets",
    "body":{

    }
}

// Response
{
    "result":[
        {
            "result":{
                "balance":"97.2378", // 可用余额
                "freeze":"1.7326", // 冻结金额
                "profit":"-2.4327", 
                "margin":"1.7326",
                "imargin":"0.0000",
                "total_balance":"98.8397",
                "BTCValue":"0.02528321",
                "CNYValue":"664.61",
                "USDValue":"98.84",
                "floatProfitBTC":"-0.00003344",
                "floatProfit":"-0.1308",
                "profitBTC":"-0.00062226",
                "freezeBTC":"0.00044322"
            },
            "cmd":"query/assets"
        }
    ]
}
```

### 查询单个合约持仓信息
POST https://api.bibox.com/v1/cquery

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- | 
| pair | true | string | 合约符号 |  | 4BTC_USDT,4ETH_USDT, ... |

POST请求方法：query/order

返回结果说明
```
{
    "result":[
        {
            "result":{
                "coin_symbol":"USDT",
                "pair":"4BTC_USDT", // 合约符号
                "contract":2, // 持仓张数
                "margin":"1.5612", // 持仓保证金
                "profit":"-2.4995",
                "price":"3903.0450", // 开仓均价
                "order_side":2, // 开仓方向：1开多，2开空
                "price_force":"3961.5907", // 强平价格
                "floatProfit":"-0.1376",
                "leverage":50, // 0:全仓，其它:逐仓杠杆倍数
                "icontract_up":2, // 开多未成交订单张数
                "icontract_down":0 // 开空未成交订单张数
            },
            "cmd":"query/order"
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"query/order",
    "body":{
        "pair":"4BTC_USDT" // 合约符号：BTCUSDT永续合约符号为4BTC_USDT，ETHUSDT永续合约符号为4ETH_USDT 。。。
    }
}

// Response
{
    "result":[
        {
            "result":{
                "coin_symbol":"USDT",
                "pair":"4BTC_USDT",
                "contract":2,
                "margin":"1.5612",
                "profit":"-2.4995",
                "price":"3903.0450",
                "order_side":2,
                "price_force":"3961.5907",
                "floatProfit":"-0.1376",
                "leverage":50,
                "icontract_up":2,
                "icontract_down":0
            },
            "cmd":"query/order"
        }
    ]
}
```

### 查询所有合约持仓信息
POST https://api.bibox.com/v1/cquery

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- | 
| pair | true | string | 合约符号 |  | 4BTC_USDT,4ETH_USDT, ... |

POST请求方法：query/orderAll

返回结果说明
```
{
    "result":[
        {
            "result":[
                {
                    "coin_symbol":"USDT",
                    "pair":"4BTC_USDT", // 合约符号
                    "contract":2, // 持仓张数
                    "margin":"1.5612", // 持仓保证金
                    "profit":"-2.4995",
                    "price":"3903.0450", // 开仓均价
                    "order_side":2, // 开仓方向：1开多，2开空
                    "price_force":"3961.5907", // 强平价格
                    "floatProfit":"-0.1376",
                    "leverage":50, // 0:全仓，其它:逐仓杠杆倍数
                    "icontract_up":2, // 开多未成交订单张数
                    "icontract_down":0 // 开空未成交订单张数
                },
                ...
            ],
            "cmd":"query/orderAll"
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"query/orderAll",
    "body":{

    }
}

// Response
{
    "result":[
        {
            "result":[
                {
                    "coin_symbol":"USDT",
                    "pair":"4BTC_USDT",
                    "contract":2,
                    "margin":"1.5612",
                    "profit":"-2.4995",
                    "price":"3903.0450",
                    "order_side":2,
                    "price_force":"3961.5907",
                    "floatProfit":"-0.1376",
                    "leverage":50,
                    "icontract_up":2,
                    "icontract_down":0
                },
                {
                    "coin_symbol":"USDT",
                    "pair":"4ETH_USDT",
                    "contract":6,
                    "margin":"0.1714",
                    "profit":"0.0668",
                    "price":"142.8816",
                    "order_side":2,
                    "price_force":"145.0248",
                    "floatProfit":"0.0063",
                    "leverage":50,
                    "icontract_up":6,
                    "icontract_down":0
                }
            ],
            "cmd":"query/orderAll"
        }
    ]
}
```

### 查询合约未成交订单
POST https://api.bibox.com/v1/cquery

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- | 
| page | true | integer | 第几页 |  | 1,2, ... |
| size | true | integer | 条数 |  | 10,20, ... |
| pair | false | string | 合约符号 |  | 4BTC_USDT,4ETH_USDT, ... |

POST请求方法：query/orderPending

返回结果说明
```int
{
    "result":[
        {
            "result":{
                "count":3,
                "page":1,
                "items":[
                    {
                        "id":491168, // 订单号
                        "coin_symbol":"USDT",
                        "pair":"4ETH_USDT", // 合约符号
                        "order_side":1, // 挂单方向：1开多，2开空
                        "order_type":2,
                        "contract":3, // 委托合约张数
                        "order_from":1,
                        "status":1, // 0,1: 未成交，2: 部分成交
                        "price":"136.0000", // 委托价格
                        "price_deal":"0.0000", // 成交均价
                        "deal_count":0, 
                        "contract_deal":0, // 已成交合约张数
                        "createdAt":"2019-02-20T02:01:46.000Z",
                        "updatedAt":"2019-02-20T02:01:46.000Z"
                    },
                    ...
                ]
            },
            "cmd":"query/orderPending"
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"query/orderPending",
    "body":{
        "page":1,
        "size":20,
        "pair":""
    }
}

// Response
{
    "result":[
        {
            "result":{
                "count":3,
                "page":1,
                "items":[
                    {
                        "id":491168,
                        "coin_symbol":"USDT",
                        "pair":"4ETH_USDT",
                        "order_side":1,
                        "order_type":2,
                        "contract":3,
                        "order_from":1,
                        "status":1,
                        "price":"136.0000",
                        "price_deal":"0.0000",
                        "deal_count":0,
                        "contract_deal":0,
                        "createdAt":"2019-02-20T02:01:46.000Z",
                        "updatedAt":"2019-02-20T02:01:46.000Z"
                    },
                    {
                        "id":489453,
                        "coin_symbol":"USDT",
                        "pair":"4BTC_USDT",
                        "order_side":1,
                        "order_type":2,
                        "contract":2,
                        "order_from":1,
                        "status":1,
                        "price":"3850.0000",
                        "price_deal":"0.0000",
                        "deal_count":0,
                        "contract_deal":0,
                        "createdAt":"2019-02-20T01:51:41.000Z",
                        "updatedAt":"2019-02-20T01:51:42.000Z"
                    }
                ]
            },
            "cmd":"query/orderPending"
        }
    ]
}
```

### 合约下单
POST https://api.bibox.com/v1/ctrade

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- | 
| order_type | true | integer | 订单类型 |  | 1:市价,2:限价 |
| leverage | true | integer | 杠杆倍数 |  | 全仓:0,逐仓:1,2,... |
| order_side | true | integer | 挂单方向 |  | 1:开多,2:开空 |
| price | true | string | 委托价格 |  | 大于0的数 |
| contract | true | string | 合约张数 |  | 1,2, ... |
| pair | true | string | 合约符号 |  | 4BTC_USDT,4ETH_USDT, ... |

POST请求方法：order/open

返回结果说明
```
{
    "result":[
        {
            "result":{
                "id":"569607", // 订单号
                "user_id":1010101010, 
                "coin_symbol":"USDT",
                "pair":"4BTC_USDT", // 合约符号 
                "order_side":1, // 挂单方向 1:开多,2:开空
                "order_type":2, // 订单类型 1:市价,2:限价
                "price":3929.97, // 委托价格
                "contract":1, // 委托合约张数
                "fee_rate_maker":0, 
                "fee_rate_taker":0, 
                "order_from":1,
                "status":0, // 0,1:未成交 2:部分成交
                "price_deal":0, // 成交均价
                "contract_deal":0, // 已成交合约张数
                "deal_count":0,
                "createdAt":"2019-02-20T08:53:18.439Z", // 挂单时间
                "updatedAt":"2019-02-20T08:53:18.439Z"
            },
            "cmd":"order/open"
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"order/open",
    "body":{
        "pair":"4BTC_USDT",
        "order_type":2,
        "price":"3929.97",
        "contract":"1",
        "order_from":1,
        "leverage":50,
        "order_side":1
    }
}

// Response
{
    "result":[
        {
            "result":{
                "id":"569607",
                "user_id":1010101010,
                "coin_symbol":"USDT",
                "pair":"4BTC_USDT",
                "order_side":1,
                "order_type":2,
                "price":3929.97,
                "contract":1,
                "fee_rate_maker":0,
                "fee_rate_taker":0,
                "order_from":1,
                "status":0,
                "price_deal":0,
                "contract_deal":0,
                "deal_count":0,
                "createdAt":"2019-02-20T08:53:18.439Z",
                "updatedAt":"2019-02-20T08:53:18.439Z"
            },
            "cmd":"order/open"
        }
    ]
}
```

### 合约批量下单
POST https://api.bibox.com/v1/ctrade

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- | 
| leverage | true | integer | 杠杆倍数 |  | 全仓:0,逐仓:1,2,... |
| order_side | true | integer | 挂单方向 |  | 1:开多,2:开空 |
| price | true | string | 委托价格 |  | 大于0的数 |
| contract | true | string | 合约张数 |  | 1,2, ... |
| pair | true | string | 合约符号 |  | 4BTC_USDT,4ETH_USDT, ... |

POST请求方法：order/openBatch

返回结果说明
```
{
    "result":[
        {
            "result":[
                {
                   "id":"569607", // 订单号
                   "user_id":1010101010, 
                   "coin_symbol":"USDT",
                   "pair":"4BTC_USDT", // 合约符号 
                   "order_side":1, // 挂单方向 1:开多,2:开空
                   "order_type":2, // 订单类型 1:市价,2:限价
                   "price":3929.97, // 委托价格
                   "contract":1, // 委托合约张数
                   "fee_rate_maker":0, 
                   "fee_rate_taker":0, 
                   "order_from":1,
                   "status":0, // 0,1:未成交 2:部分成交
                   "price_deal":0, // 成交均价
                   "contract_deal":0, // 已成交合约张数
                   "deal_count":0,
                   "createdAt":"2019-02-20T08:53:18.439Z", // 挂单时间
                   "updatedAt":"2019-02-20T08:53:18.439Z"
                },
                ...
            ],
            "cmd":"order/openBatch"
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"order/openBatch",
    "body":{
        "pair":"4ETH_USDT",
        "leverage":50,
        "arr":[
            {
                "order_side":1,
                "price":140,
                "contract":1
            },
            {
                "order_side":1,
                "price":140.5,
                "contract":1
            }
        ]
    }
}

// Response
{
    "result":[
        {
            "result":[
                {
                    "id":"574953",
                    "user_id":1010101010,
                    "coin_symbol":"USDT",
                    "pair":"4ETH_USDT",
                    "order_side":1,
                    "order_type":2,
                    "price":140,
                    "contract":1,
                    "fee_rate_maker":0,
                    "fee_rate_taker":0,
                    "order_from":6,
                    "status":0,
                    "price_deal":0,
                    "contract_deal":0,
                    "deal_count":0,
                    "createdAt":"2019-02-20T09:21:00.933Z",
                    "updatedAt":"2019-02-20T09:21:00.933Z"
                },
                {
                    "id":"574954",
                    "user_id":1010101010,
                    "coin_symbol":"USDT",
                    "pair":"4ETH_USDT",
                    "order_side":1,
                    "order_type":2,
                    "price":140.5,
                    "contract":1,
                    "fee_rate_maker":0,
                    "fee_rate_taker":0,
                    "order_from":6,
                    "status":0,
                    "price_deal":0,
                    "contract_deal":0,
                    "deal_count":0,
                    "createdAt":"2019-02-20T09:21:00.933Z",
                    "updatedAt":"2019-02-20T09:21:00.933Z"
                }
            ],
            "cmd":"order/openBatch"
        }
    ]
}
```

### 合约撤单
POST https://api.bibox.com/v1/ctrade

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- | 
| order_id | true | integer | 订单号 |  |  |

POST请求方法：order/close

返回结果说明
```
{
    "result":[
        {
            "result":"success",
            "cmd":"order/close"
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"order/close",
    "body":{
        "order_id":574954
    }
}

// Response
{
    "result":[
        {
            "result":"success",
            "cmd":"order/close"
        }
    ]
}
```

### 合约撤多单
POST https://api.bibox.com/v1/ctrade

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- | 
| order_ids | true | integer | 订单号数组 |  |  |

POST请求方法：order/closeBatch

返回结果说明
```
{
    "result":[
        {
            "result":"success",
            "cmd":"order/closeBatch",
            "index":13
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"order/closeBatch",
    "body":{
        "order_ids":[
            574953,
            574954
        ]
    },
    "index":13
}

// Response
{
    "result":[
        {
            "result":"success",
            "cmd":"order/closeBatch",
            "index":13
        }
    ]
}
```

### 合约撤1000单
POST https://api.bibox.com/v1/ctrade

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- | 
| pair | false | string | 合约符号 |  | 4BTC_USDT,4ETH_USDT, ... |

POST请求方法：order/closeAll

返回结果说明
```
{
    "result":[
        {
            "result":"success",
            "cmd":"order/closeAll",
            "index":13
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"order/closeAll",
    "body":{
        "pair":"4BTC_USDT"
    },
    "index":13
}

// Response
{
    "result":[
        {
            "result":"success",
            "cmd":"order/closeAll",
            "index":13
        }
    ]
}
```

### 合约调整杠杆倍数
POST https://api.bibox.com/v1/ctrade

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- | 
| pair | false | string | 合约符号 |  | 4BTC_USDT,4ETH_USDT, ... |
| leverage | true | integer | 杠杆倍数 |  | 全仓:0,逐仓:1,2,... |

POST请求方法：order/changeLeverage

返回结果说明
```
{
    "result":[
        {
            "result":{
                "coin_symbol":"USDT",
                "pair":"4BTC_USDT", // 合约符号
                "contract":1,
                "margin":"0.9757",
                "profit":"-2.7687",
                "price":"3903.0450",
                "order_side":2,
                "price_force":"3981.1059",
                "leverage":40, // 杠杆倍数
                "icontract_up":0,
                "icontract_down":0
            },
            "cmd":"order/changeLeverage",
            "index":13
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"order/changeLeverage",
    "body":{
        "pair":"4BTC_USDT",
        "leverage":40
    },
    "index":13
}

// Response
{
    "result":[
        {
            "result":{
                "coin_symbol":"USDT",
                "pair":"4BTC_USDT",
                "contract":1,
                "margin":"0.9757",
                "profit":"-2.7687",
                "price":"3903.0450",
                "order_side":2,
                "price_force":"3981.1059",
                "leverage":40,
                "icontract_up":0,
                "icontract_down":0
            },
            "cmd":"order/changeLeverage",
            "index":13
        }
    ]
}
```

### 主账户资金转入合约账户
POST https://api.bibox.com/v1/ctrade

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- | 
| amount | true | integer | 金额 |  |  |

POST请求方法：transfer/in

返回结果说明
```
{
    "result":[
        {
            "result":"success",
            "cmd":"transfer/in"
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"transfer/in",
    "body":{
        "amount":"100"
    }
}

// Response
{
    "result":[
        {
            "result":"success",
            "cmd":"transfer/in"
        }
    ]
}
```
