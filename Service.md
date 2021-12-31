# 服务

服务是运行在LuaVM中的沙盒环境，可以用来表示游戏服务中的单元模块，如 一个场景，一个玩家，网关，DB Proxy 等。

服务分为`唯一服务`和`普通服务`

## 唯一服务

游戏服务器经常会在启动时开启一些模块，如 Gate, Center, DB proxy。这些模块拥有共同的特点：

- 长时间运行，直到进程关闭
- 经常被其它服务访问

这些模块就可以用`唯一服务`来编写，moon中的唯一服务有如下特点

- 名字唯一，可以使用`moon.queryservice`查询到服务ID,方便收发消息
- 创建时如果出现异常，则整个进程会立刻退出。唯一服务通常非常重要，如果启动失败，服务器就不应该继续运行。如启动时数据库连接失败。
- 必须自己控制唯一服务的退出，方便控制关服流程。如 数据库连接服务应该最后退出

### 创建唯一服务

```lua
    local conf = {
        name = "servicename",
        file = "abc.lua",
        unique = true
    }
    moon.new_service(service_type, conf)
```

### 唯一服务退出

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
    moon.remove_service(other_service_id)
```



## 普通服务

有些游戏模块是需要在运行时动态创建的，他们多个实例之间通常没有关联，为了利用多核能力提高服务器负载，可以用普通服务表示这些模块。如 副本场景，Moba游戏的房间

普通服务不能使用`moon.queryservice`查询到服务ID。它的创建通常是与逻辑相关的，需要你自己保存。

创建普通服务

```lua
    local conf = {
        name = "servicename",
        file = "abc.lua",
    }
    local addr = moon.new_service(service_type, conf)
    ---自己保存映射关系
```




