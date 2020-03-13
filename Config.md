# 介绍
服务器部署时只用`moon -f file.lua` 来管理多个服务器有些不太方便。因此提供了采用json文件作为启动配置的方式，可以配置一组功能相同或者不同的服务器，管理也更加灵活。json配置文件同时用来集群通信的服务发现。

**注意**:使用配置文件启动时，会切换工作目录到配置文件所在路径。

# 配置格式说明

示例，配置文件是json数组格式，每一项表示一个进程， 这个配置表示了3个gameserver,1个centerserver。

```json
[
    {
        "sid": 1,
        "name": "game_#sid",
        "log_level": "DEBUG",
        "log": "log/#sid-#date.log",
        "bootstrap": "game_main.lua",
        "params": {
            "outer_host": "0.0.0.0",
            "outer_port": 10001
        }
    },
    {
        "sid": 2,
        "name": "game_#sid",
        "log_level": "DEBUG",
        "log": "log/#sid-#date.log",
        "bootstrap": "game_main.lua",
        "params": {
            "outer_host": "0.0.0.0",
            "outer_port": 10002
        }
    },
    {
        "sid": 3,
        "name": "game_#sid",
        "log_level": "DEBUG",
        "log": "log/#sid-#date.log",
        "bootstrap": "game_main.lua",
        "params": {
            "outer_host": "0.0.0.0",
            "outer_port": 10003
        }
    },
    {
        "sid": 1001,
        "name": "center_#sid",
        "log_level": "DEBUG",
        "log": "log/#sid-#date.log",
        "bootstrap": "center_main.lua",
        "params": {
            "outer_host": "0.0.0.0",
            "outer_port": 10004
        }
    }
]
```

## 配置说明

属性名 | 数据类型 | 默认值 | 说明 | 其他 
-- | :-: | :-:| :-: | -: 
sid | int|必须配置| 服务器id | 其他属性配置可以使用`#sid`替代具体值。**不能重复**。
name | string|必须配置| 服务器名 | 示例 如：sever_#sid
thread | int| cpu核心数 | worker线程数 | 
log | string|  | 日志文件路径 | 如：logpath/#sid_#date.log #date当前日期。 **为空时将不再写日志文件，只在控制台输出**。
loglevel | string| DEBUG | 日志等级 | 可选 DEBUG，INFO，WARN，ERROR
bootstrap | string|必须配置| 启动lua脚本| 负责创建服务，和初始化全局数据(如加载pbc只读的proto)
params| string | 必须配置| 启动文件的参数| 可以在bootstrap配置的启动文件获取到，常用于配置IP端口

## 启动

```
moon -c config.json -r 1 #启动game1
moon -c config.json -r 2 #启动game2
moon -c config.json -r 3 #启动game3
moon -c config.json -r 1001 #启动center1
```

## bootstrap启动脚本格式
```lua
local json = require("json")

--全局共享 key-value map
local get_env = _G.get_env
local set_env = _G.set_env
--
local new_service = _G.new_service

-- 全局搜索目录配置
-- define lua module search dir
local path = "../lualib/?.lua;../service/?.lua;start_by_config/?.lua;"

-- define lua c module search dir
local cpath = "../clib/?.dll;../clib/?.so;"

--设置之后才会对之后创建的服务生效
set_env("PATH", path)
set_env("CPATH", cpath)

package.path = path .. package.path
package.cpath = cpath .. package.cpath

--config.json 配置的启动参数
local params = json.decode(get_env("PARAMS"))

--lua数组格式，可以配置多个服务
local  services = {
        {
            type = "lua", --可选，服务类型，默认“lua”
            unique = true,--可选，是否时唯一服务，唯一服务可以在moon.start回调中，使用moon.queryservice("name")获取服务的地址
            threadid = 1,--可选，给服务绑定地址
            name = "test",--必填
            file = "start_by_config/test_moon.lua",--必填，相对于config.json的目录
            --path = ""  --可选, 给当前服务增加lua模块搜索目录，会合并全局配置
            --cpath = "" --可选,给当前服务增加lua C模块搜索目录，会合并全局配置
        }
    }

for _, conf in ipairs(services) do
    local service_type = conf.service_type or "lua"
    local unique = conf.unique or false
    local threadid = conf.threadid or 0

    new_service(service_type, json.encode(conf), unique, threadid, 0 ,0 )
end

--注意，需要返回创建了多少个服务
return #services
```

## 更多使用示例

**更多示例，参考example/config.json**

