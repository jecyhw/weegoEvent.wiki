    get /weixin/v1/jsapi_ticket
    获取公众号用于调用微信JS接口的临时票据
    

----------
请求方式

    get

***

获取公众号用于调用微信JS接口的临时票据

    获取公众号用于调用微信JS接口的临时票据,详情请参见:https://mp.weixin.qq.com/wiki/7/aaa137b55fb2e0456bf8dd9148dd613f.html#.E9.99.84.E5.BD.951-JS-SDK.E4.BD.BF.E7.94.A8.E6.9D.83.E9.99.90.E7.AD.BE.E5.90.8D.E7.AE.97.E6.B3.95

***
    
请求参数

    无


***
 
返回结果
json

    {
        code: 0,
        msg: "success",
        data: {
            jsapiTicket: "sM4AOVdWfPE4DxkXGEs8VObhmf4fe6kv1xZXEPQtQJdiG1mphv5ufWJmKb73EcQRWaBVHXir_56mhUdcXy94JA",
            date: 1463045096681,
            expire: 7200
        }
    }

|  字段名       | 类型           | 描述  |
| ------------- |:-------------:| -----:|
| code      | int |  状态标志,0表示获取成功,非0表示失败|
| msg      | string      |  对于code状态标志的描述  |
| data      | json      |  返回要获取的信息(当code非0时,该字段不存在) |
| data.jsapiTicket      | string      |  公众号用于调用微信JS接口的临时票据 |
| data.date      | long      |  获得jsapiTicket的时间戳 |
| expire      | int      |  jsapiTicket的有效期  |


    
    