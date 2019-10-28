# 启动配置介绍
为了方便服务器的部署，可以使用json格式的文件作为启动配置，可以配置多个进程和每个进程启动时需要创建的服务。同时作为集群通信的配置文件。**使用配置文件启动时，会切换工作目录到配置文件所在路径**。

# 配置格式说明

## server配置

属性名 | 数据类型 | 默认值 | 说明 | 其他 
-- | :-: | :-:| :-: | -: 
sid | int|必须配置| 服务器id | 其他属性配置可以使用`#sid`替代具体值。**不能重复**。
name | string|必须配置| 服务器名 | 示例 如：sever_#sid
outer_host | string| 必须配置 | 外部ip | 其他属性配置可以使用`#outer_host`替代具体值
inner_host | string| 127.0.0.1 | 内部ip | 其他属性配置可以使用`#inner_host`替代具体值
thread | int| cpu核心数 | worker线程数 | 
log | string|  | 日志文件路径 | 如：logpath/#sid_#date.log #date当前日期。 **为空时将不再写日志文件，只在控制台输出**。
loglevel | string| DEBUG | 日志等级 | 可选 DEBUG，INFO，WARN，ERROR
path | array| lualib | lua模块搜索目录 | 给当前server下的所有服务配置lua模块搜索目录， 根据配置文件所在路径配置 ["path1","path2","path3"]，**注意自己添加```lualib```搜索目录**
cpath | array| clib | lua C 模块搜索目录 | 给当前server下的所有服务配置lua C模块搜索目录，根据配置文件所在路径配置 ["path1","path2","path3"]，**注意自己添加```clib```搜索目录**

## sevice配置

属性名 | 数据类型 | 默认值 | 说明 | 其他 
-- | :-: | :-:| :-: | -: 
type |string| lua| 服务类型 | lua编写的服务类型都为lua,可以cpp编写自定义类型的服务
unique |bool| false| 服务类型 | 是否是唯一服务。唯一服务可以用`moon.queryservice(name)`获取服务id。**唯一服务发生异常时，进程会直接退出**。
threadid |int| 0| 服务的worker线程id | 用于服务线程绑定，0不绑定，范围[1,thread]。**服务会独占这条线程**
name |string|必须配置 | 服务name
path | array| lualib | lua模块搜索目录 | 给当前服务配置lua模块搜索目录，会合并server下的配置
cpath | array| clib | lua C 模块搜索目录 | 给当前服务配置lua C模块搜索目录，会合并server下的配置

**在代码中动态创建服务时，会自动把`lua table`转换成上述`json`格式。**
## 示例

**更多示例，参考example/config.json**

```json
[
    {
        "sid": 1,
        "name": "server_#sid",
        "outer_host": "127.0.0.1",
        "inner_host": "127.0.0.1",
        "thread": 4,
        "startup": "main.lua",
        "log": "log/#sid_#date.log",
        "cpath":["../clib"],
        "path":["../lualib"],
        "services": [
            {
                "unique": true,
                "name": "network",
                "file": "network.lua",
                "host": "#inner_host",
                "port": 12345
            },
            {
                "name": "network_websocket",
                "file": "network_websocket.lua",
                "host": "#inner_host",
                "port": 12346
            }
        ]
    },
    {
        "sid": 2,
        "name": "server_#sid",
        "log": "log/#sid_#date.log",
        "cpath":["../clib"],
        "path":["../lualib"],
        "services": [
            {
                "name": "redis_example",
                "file": "redis_example.lua"
            }
        ]
    }
]
```
