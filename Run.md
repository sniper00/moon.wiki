# 启动

## 使用Lua脚本

这种启动方式会搜索可执行文件所在路径的`lualib`文件夹，并添加到`lua path`搜索路径中。

**注意**:使用配置文件启动时，会切换工作目录到该lua脚本所在路径。

```shell
moon -f file.lua
```

## 使用配置文件

服务器部署时只用`moon -f file.lua` 来管理多个服务器有些不太方便。因此提供了采用配置文件作的方式，可以配置一组功能相同或者不同的服务器，管理也更加灵活。配置文件也用来集群通信的服务发现。

**注意**:使用配置文件启动时，会切换工作目录到配置文件所在路径。

- 配置格式说明

配置文件是json数组格式，每一项表示一个进程。如下示例表示配置了3个gameserver,1个centerserver。

```json
[
    {
        "node": 1,
        "name": "game_#node",
        "log_level": "DEBUG",
        "log": "log/#node-#date.log",
        "bootstrap": "game_main.lua",
        "params": {
            "outer_host": "0.0.0.0",
            "outer_port": 10001
        }
    },
    {
        "node": 2,
        "name": "game_#node",
        "log_level": "DEBUG",
        "log": "log/#node-#date.log",
        "bootstrap": "game_main.lua",
        "params": {
            "outer_host": "0.0.0.0",
            "outer_port": 10002
        }
    },
    {
        "node": 3,
        "name": "game_#node",
        "log_level": "DEBUG",
        "log": "log/#node-#date.log",
        "bootstrap": "game_main.lua",
        "params": {
            "outer_host": "0.0.0.0",
            "outer_port": 10003
        }
    },
    {
        "node": 1001,
        "name": "center_#node",
        "log_level": "DEBUG",
        "log": "log/#node-#date.log",
        "bootstrap": "center_main.lua",
        "params": {
            "outer_host": "0.0.0.0",
            "outer_port": 10004
        }
    }
]
```

- 参数

属性名 | 数据类型 | 默认值 | 说明 | 其他 
-- | :-: | :-:| :-: | -: 
node | int|必须配置| 服务器id | 其他属性配置可以使用`#node`替代具体值。**不能重复**。
name | string|必须配置| 服务器名 | 示例 如：sever_#node
thread | int| cpu核心数 | worker线程数 | 
log | string|  | 日志文件路径 | 如：logpath/#sid_#date.log #date当前日期。 **为空时将不再写日志文件，只在控制台输出**。
loglevel | string| DEBUG | 日志等级 | 可选 DEBUG，INFO，WARN，ERROR
bootstrap | string|必须配置| 启动lua脚本| 启动服务(如加载pbc只读的proto,创建其它服务,控制服务的启动销毁顺序)
params| string | 必须配置| 启动文件的参数| 可以在bootstrap服务中获取，常用于配置IP端口

- 启动

```
moon -c config.json -r 1 #启动game1
moon -c config.json -r 2 #启动game2
moon -c config.json -r 3 #启动game3
moon -c config.json -r 1001 #启动center1
```

- bootstrap启动脚本格式
```lua
-- Define lua module search dir, all services use same lua search path
local path = table.concat({
    "moon/lualib/?.lua",
    "tools/?.lua",
    -- Append your lua search path
},";") 

package.path = path .. package.path

local moon = require("moon")
local json = require("json")

moon.set_env("PATH", string.format("package.path='%s'..package.path", path))

---以上代码使固定格式

---获取config.json配置中的参数
local params = json.decode(moon.get_env("PARAMS"))

local services = {
        {
            unique = true,
            name = "redis",
            file = "../service/redisd.lua",
            host = "127.0.0.1",
            port = 6379,
            timeout = 1000,
            poolsize = 4
        },
        {
            unique = true,
            name = "call_redis_service",
            file = "start_by_config/call_redis_service.lua"
        }
}

local addrs = {}
moon.async(function()
    for _, conf in ipairs(services) do
        local service_type = conf.service_type or "lua"
        local unique = conf.unique or false
        local threadid = conf.threadid or 0
        local addr = moon.new_service(service_type, conf, unique, threadid)
        ---如果创建服务失败，立刻退出进程
        if 0 == addr then
            moon.exit(-1)
            return
        end
        table.insert(addrs, addr)
    end
end)

---注册进程退出信号处理
moon.shutdown(function()
    moon.async(function()
        for _, addr in ipairs(addrs) do
            moon.remove_service(addr)
        end
        moon.quit()
    end)
end)
```

## 更多使用示例

**更多示例，参考example/config.json**

