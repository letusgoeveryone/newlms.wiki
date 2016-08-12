
**教师页面传输的课程内容的JSON树的格式**
````js
[
    
    {
        //省略...
        "resource":[],
        "children":[
            {
                //省略...
                "resource":[],
                "children":[
                    {
                        //省略...
                        "resource":[],
                        "children":[]
                    },{}
                ]
            }
        ]
    },
    {...}
]
````
**resource的JSON结构**
````js
resource:[
    {
        "handle":[{ 

            //状态1 解析为可播放; 状态0 只可下载; 状态-1 可预览; 并且提取相应路径
            "status":0,    
            "flashPath":"",
            "playPath":"",
            "downloadPath":""
        }],
        "filename":"filename",
        "type":"", //可选,加的话可以选着显示的图标
        "size":size 
    },
    {...}
]
````