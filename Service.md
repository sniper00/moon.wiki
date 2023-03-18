# 服务

moon中的服务是线程调度的最小单元。 Lua Service用一个LuaVM表示，它们可以独占或者共享线程。不同Lua Service之间不能直接访问，它们只能通过消息通信来交互。服务主要分为`唯一服务`和`普通服务`。moon中创建服务的API是`moon.new_service(stype, config)`。

## 唯一服务

游戏服务器经常会有一些运行期常驻的模块，如 Gate, Center, WorldMap, DB proxy。这些模块拥有共同的特点：

- 长时间运行，直到进程关闭
- 经常被其它服务访问
- 是当前进程节点的重要组件，缺少它们就不能正常运行

这些模块就可以用`唯一服务`来编写，moon中的唯一服务有如下特点

- 唯一服务通常非常重要，如果启动失败，服务器就不应该继续运行。
- 名字唯一, 可以使用`moon.queryservice(name)`查询到服务ID, 方便被其他服务访问。
- 必须自己控制唯一服务的退出，方便控制进程关闭流程。如数据库连接服务应该最后退出。
- 可以独占线程提高处理和响应能力。

1. 创建唯一服务

```lua
moon.async(function()
    local id = moon.new_service("lua", {
        name = "worldmap",
        file = "worldmap.lua",
        unique = true --唯一服务标识
    })
    assert(id>0,"create service failed")
end)
```

```lua
moon.async(function()
    local id = moon.new_service("lua", {
        name = "worldmap",
        file = "worldmap.lua",
        unique = true,
        threadid = 1, --独占id为1的线程
    })
    assert(id>0,"create service failed")
end)
```

2. 唯一服务退出

- 优雅退出

注册一个消息处理，进程关闭时，bootstrap 服务向其它唯一服务，按逻辑顺序，发送消息。

```lua
function CMD.Shutdown()
    moon.quit()
end
```

- 自动退出

```lua
---进程正常关闭时会调用此函数
moon.shutdown(function()
    --- do something
    moon.quit()
end)
```

- 强制退出

```lua
--other service
moon.kill(id)
```

3. 查询唯一服务

```lua
local id = moon.queryservice("worldmap")
assert(id>0, "queryservice worldmap failed")
moon.send("lua", id, arg1, arg2, arg3, ...)
```

## 普通服务

有些游戏模块是需要在运行时动态创建和删除的，他们多个实例之间通常没有关联，为了利用多核能力提高服务器负载，可以用普通服务表示这些模块。如副本场景，Moba游戏的房间。普通服务不能使用`moon.queryservice`查询到服务ID。它的创建通常是与逻辑相关的，需要你自己保存。

```lua
local roomid = 0
local rooms = {}

moon.async(function()
    for i=1,100 do
        local addr = moon.new_service(service_type,{
            name = "room",
            file = "room.lua",
        })

        roomid = roomid + 1
        rooms[roomid] = addr ---自己保存映射关系
    end
end)
```

注意普通服务，在收到到进程关闭信号时会直接退出，这样做的好处是，在编写某些命令行脚本时能简化一些代码。如果需要控制普通服务的退出，可以覆盖掉默认退出逻辑，来手动管理

```lua
moon.shutdown(function ()
    --do nothing
end)

--然后在管理服务中给它发送消息，优雅的关闭
```

## 创建服务时可以传递传递额外的参数

```lua
moon.async(function()
    local id = moon.new_service("lua", {
        name = "worldmap",
        file = "worldmap.lua",
        unique = true,
        threadid = 1, --独占id为1的线程
        test_arg1 = 1001,
        test_arg2 = "hello",
        test_arg3 = {a=1,b=2,c=3}
    })
    assert(id>0,"create service failed")
end)
```

worldmap.lua
```lua
local moon = require("moon")
local conf = ...
print_r(conf) --打印上面传递的服务配置
```
