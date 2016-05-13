    get /event/v1/detail
    查看活动详情
    

----------
请求方式

    get

***

查看活动详情

    根据活动id查看具体的活动信息

***
    
请求参数

|  字段名       | 类型           | 描述  |
| ------------- |:-------------:| -----:|
| id      | string |  活动的唯一id|
 

***

返回结果

ModelAndWiew

    View: share_detail.jsp
    Model:
    {
        event: {
            id: "572d912269b8433e3e000020",
            city: {
                id: "569c86a02fedc1e719000194",
                name: "台北"
            },
            name: "刘若英“我敢”演唱会",
            state: {
                type: "2",
                name: "报名中"
            },
            type: {
                type: "1",
                desc: "5月"
            },
            order: "4",
            time: {
                signUp: "2016年05月28日",
                active: "2016年05月28日"
            },
            image: {
                thumbnail: "http://weegotest.b0.upaiyun.com/brands/origin/572d91324794493e3e00001e.png",
                detail: "http://weegotest.b0.upaiyun.com/brands/origin/572d91674794493e3e000020.jpeg",
                signUp: "http://weegotest.b0.upaiyun.com/brands/origin/572d917d4794493e3e000022.png",
            }
        }
    }

|  字段名       | 类型           | 描述  |
| ------------- |:-------------:| -----:|
| id      | string |  活动的唯一id|
| city      | json      |   城市信息 |
| city.id | string      |   城市的id |
| city.name| string      |   城市的名称 |
| name |  string     |    活动名称 |
| state |  json     |    活动状态信息 |
| state.type | string      |    活动状态的编号 |
| state.name | string      |    活动状态的名称 |
| type      | json |  分类信息|
| type.type      | string      |  该活动的分类类型编号 |
| type.desc | string      |    该活动的分类的描述 |
| order | string      |    活动的指定显示顺序 |
| image | json      |    活动图片信息 |
| image.thumbnail | string      |    活动缩略图 |
| image.detail | string      |    活动详情图 |
| image.signUp | string      |    活动报名图 |
| image.partner | string      |    活动合作伙伴图(可有可无) |
    
    