    get /weixin/v1/config
    微信分享,获取微信JSSDK的配置信息
    

----------
请求方式

    get

***

获取微信JSSDK的配置信息

    获取微信JSSDK的配置信息,包括微信公众号appId,生成签名的时间戳timestamp,生成签名的随机串nonceStr,签名signature

***
    
请求参数

|  字段名       | 类型           | 描述  |
| ------------- |:-------------:| -----:|
| url      | string |  通过微信分享的url|

***
 
返回结果
json

    {
        code: 0,
        msg: "success",
        data: {
            appId: "wx15f7fb74b6f16e17",
            timestamp: 1463043914,
            nonceStr: "B2FEQmXotf37MObbRz8xhZpF0yqPNQhX",
            signature: "b81c464e708a36ebd2ff3c7471e9aeb63019df62"
        }
    }

|  字段名       | 类型           | 描述  |
| ------------- |:-------------:| -----:|
| code      | int |  状态标志,0表示获取成功,非0表示失败|
| msg      | string      |  对于code状态标志的描述  |
| data      | json      |  返回要获取的信息值(当code非0时,该字段不存在) |
| data.appId      | string      |  微信公众号 |
| data.timestamp     | long      |   生成签名的时间戳(单位是秒s) |
| data.nonceStr      | string      |  生成签名的随机串 |
| signature      | string      |  签名  |


    
    