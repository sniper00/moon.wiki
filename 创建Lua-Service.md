# LuaService 介绍
LuaService 是用Lua实现的服务，下面介绍其主要的函数

## luaService 中的函数
```lua
 --[[
    luaService 的初始化函数，config 是创建时的json配置字符串
    return true/false 表示luaService 初始化成功/失败。return false 该服务不会添加到service_pool中
   ]]
function luaService:Init(config)

end

--[[
    服务初始化成功启动的时候会调用这个
   ]]
function luaService:Start()
end

--[[
    每帧调用
   ]]
function luaService:Update()
end

--[[
    服务销毁时会调用这个
   ]]
function luaService:Destory()

end

--[[
    这个函数是可选的，luaService 如果带有网络组件，这个函数会在收到网络消息时调用。
    msg C++ class message 对象，详见LuaAPI message的介绍
    msgtype , 这里只会有network_connect ，network_recv ，network_close
    network_error ，network_logic_error  这几种消息类型
    可以参考 Gate service 的实现
   ]]
function luaService:OnNetwork(msg, msgtype)
    -- 获取数据
    local data = msg:bytes()

    -- 对于网络消息，message的发送者就是网络连接id
    local sessionid = msg:sender()

    -- network_connect ，data格式是 客户端的 ip:port (lua string)
    -- network_recv ，data格式与客户端发送的数据相同 (lua string)
    -- network_close ，data格式是 客户端的 ip:port (lua string)
    -- network_error ，data格式是 客户端的 ip:port (lua string)，网络错误码（int32），网络描述（lua string)
    -- network_logic_error ，data格式是 客户端的 ip:port (lua string)，逻辑错误码（int32）
end

--[[
    luaService 收到其它服务发来的消息会调用这个函数
    msgtype, 这里只会有 service_send ,service_response ,service_client 这几种消息类型
   ]]
function luaService:OnMessage(msg, msgtype)
    local data = msg:bytes()
    -- 获取数据
    -- data 格式和发送时的格式相同
end

--[[
    这个函数是可选的，用来接受框架内部的运行状态数据
   ]]
function luaService:OnSystem(msg, msgtype)
    -- 获取消息的主题 string格式，例如 service_crash 代表有服务崩溃
    local subject = msg:userctx()
    -- 获取数据
    local data = msg:bytes()
    -- data格式为json格式
end
```

以上是框架底层所调用的 luaService 的函数。 如果要从 luaService调用 C++ service的函数 可以通过 全局变量 _service。