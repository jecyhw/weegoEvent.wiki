    get /weixin/v1/access_token
    获取公众号的全局唯一票据
    

----------
请求方式

    get

***

获取公众号的全局唯一票据

  ` 获取公众号的全局唯一票据,详情请参见:https://mp.weixin.qq.com/wiki/15/54ce45d8d30b6bf6758f68d2e95bc627.html`
 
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
            accessToken: "D2r57tFNpo7nfsxXraOHy4JEueRYde4qcI4gFWJTixJb2mwNy81zztgX-zsMSVLbWY6QF2cRhnJt6jh-ha6rRfsn5nbKAj2j6u1DnYFfkmp68mPglmg5o98WY4IM1lAbRTOgABAACX",
            date: 1463045096581,
            expire: 7200
        }
    }

|  字段名       | 类型           | 描述  |
| ------------- |:-------------:| -----:|
| code      | int |  状态标志,0表示获取成功,非0表示失败|
| msg      | string      |  对于code状态标志的描述  |
| data      | json      |  返回要获取的信息(当code非0时,该字段不存在) |
| data.accessToken      | string      |  公众号的全局唯一票据 |
| data.date      | long      |  获得accessToken的时间戳 |
| expire      | int      |  accessToken的有效期  |


    
    