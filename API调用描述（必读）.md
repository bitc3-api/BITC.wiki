### API调用指令  

1.基于Https协议的所有请求都应将请求头信息Content-Type设置为：'application/x-www-form-urlencoded'。  

2.所有输出数据均为JSON格式。  

3.访问根URL：https://www.bitc3.com/

4.必须声明请求标头信息：Accept-Language:en（英文）或者zh（中文）

6.访问API需携带公共的请求需携带公共的请求参数。详情请查阅公共参数API和对应的API。  
  
7.获取token需登录[Bitc3](https://www.bitc3.com/)并通过“我的-安全设置-获取token”获取access_token（标记API调用者的登录信息）  


_注意_：access_token等同于您的登录信息，为了您的用户信息以及资产安全，请保护好access_token。access_token失效后需重新获取验证您的登录信息.  