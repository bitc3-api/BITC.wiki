# BITC Trading API简介
### _[中文](https://github.com/bitc3-api/BITC/wiki)_    
### _[英文](https://github.com/bitc3-api/BITC-en/wiki)_

BITC为用户提供一套简单而又强大的开发工具，目的在于帮助用户快速高效地将BITC相关功能融合到自身应用中。本文档的作用在于帮助用户快速了解和上手BITC提供的api。

### HTTP API简介
* [API调用描述（**必读**）](API调用描述（必读）)<br>
* [代码错误说明](提示码说明)<br>
* [公共参数说明](公共参数)<br>
* 接口列表 <br>

  | 接口| 说明|
  | :--- | :--- |
  | [POST /api/w/markets/quotes](市场表中币种对)|查询市场相关消息|  
  | [POST /api/w/markets/quote](市场表中币种对)|查询市场中某个币种相关消息|  
  | [POST /api/w/orders/depth/{symbol}](委托记录)|查询市场深度|
  | [POST /api/01/w/markets/deals/{symbol}](最新成交)|查询市场上最新成交|
  | [POST /api/w/markets/kLine](K线图数据)|查询K线图数据|
  | [POST /api/w/assets/coin](查询币币资产)|查询币币钱包中的所有资产|
  | [POST /api/w/assets/present/{symbol}](当前资产)|查询币币钱包中当前交易币种对的资产|
  | [POST /api/w/orders/entrust/presents](我的当前委托)|查询当前用户币币交易中处于挂单和部分成交状态的订单|
  | [POST /api/w/orders/entrust/histories](我的历史委托)|查询当前用户币币交易中处于已撤单和完全成交状态的订单|
  | [POST /api/w/orders/histories](我的历史成交)|查询当前用户币币交易中的历史成交记录|
  | [POST /api/w/orders/trade](下单)|币币交易下单（成功与否请根据订单信息判断）|
  | [POST /api/w/orders/cancel](撤单)|币币交易撤单|
  | [POST /api/w/orders/state](订单信息)|查询币币交易订单状态|
***

如果使用API​​时出现任何问题，请联系我们：https://www.bitc3.com。
