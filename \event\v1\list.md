    get /event/v1/list
    列举所有活动
    

----------
请求方式

    get

***

列举所有活动

    返回所有的活动(除未上线活动),按照活动分类分组并按升序排序,每一活动分组里有按照order指定顺序升序排序

***

请求参数

    无

***

返回结果

ModelAndWiew

    View: newshare.jsp
    Model:
    {
        eventList: [
            {
                type: {
                    type: "1",
                    desc: "5月 . 独一无二的超级福利"
                },
                events: [
                    {
                        id: "572d8e0269b8433e3e000006",
                        state: {
                            type: "2",
                            name: "报名中"
                        },
                        order: "1",
                        image: {
                            thumbnail: "http://weegotest.b0.upaiyun.com/brands/origin/572d8e394794493e3e000002.png"
                        }
                    },
                    {
                        id: "572d8ee569b8433e3e00000b",
                        state: {
                            type: "5",
                            name: "往期回顾"
                        },
                        order: "2",
                        image: {
                            thumbnail: "http://weegotest.b0.upaiyun.com/brands/origin/572d8eff4794493e3e00000a.png"
                        }
                    }
                ]
            },
            {
                type: {
                    type: "2",
                    desc: "6月 . 玩转你的所有神经"
                },
                events: [
                    {
                        id: "572d902c69b8433e3e000014",
                        state: {
                            type: "4",
                            name: "活动即将开发"
                        },
                        order: "1",
                        image: {
                            thumbnail: "http://weegotest.b0.upaiyun.com/brands/origin/572d90624794493e3e000018.png"
                        }
                    },
                    {
                        id: "572d90b269b8433e3e00001c",
                        state: {
                            type: "4",
                            name: "活动即将开发"
                        },
                        order: "2",
                        image: {
                            thumbnail: "http://weegotest.b0.upaiyun.com/brands/origin/572d90be4794493e3e00001a.png"
                        }
                    }
                ]
            }
        ]
    }

|  字段名       | 类型           | 描述  |
| ------------- |:-------------:| -----:|
| type      | json |  分类信息|
| type.type      | string      |   分类类型编号 |
| type.desc | string      |    分类的描述 |
| events| array.json      |   该类型下的所有活动 |
| events[].state |  json     |    活动状态信息 |
| events[].state.type | string      |    活动状态的编号 |
| events[].state.name | string      |    活动状态的名称 |
| events[].order | string      |    活动的指定显示顺序 |
| events[].image | json      |    活动图片信息 |
| events[].image.thumbnail | string      |    活动缩略图 |
    
    