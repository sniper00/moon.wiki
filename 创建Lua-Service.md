# 创建一个LuaService
每个luaService 所在的 LuaState 中 都有一个 C++ service 的实例：`_service`
通过这个实例可以调用 service 的函数，详见 LuaAPI 中 service介绍。
## luaService 中的函数
```lua
   
   --[[
    luaService 的初始化函数，config 是创建时的配置字符串 key-value 形式
    在底层C++代码中已经把这个配置解析了 可以调用 `_service:get_config(key)`
    获取对应的value的值.
    return true/false 表示luaService 初始化成功 
   ]]
   function luaService:Init(config)

   end

   --[[
    服务启动的时候会调用这个
   ]]
   function luaService:Start()
   end

   --[[
    如果设置 `_service:set_enbale_update(true)` 则这个函数每帧调用
   ]]
   function luaService:Update()
   end

   
   --[[
    服务销毁时会调用这个
   ]]
   function luaService:Destory()
   end

   --[[
    这个函数是可选的，luaService 如果带有网络功能，这个函数会在收到网络消息是调用
    msg C++ class message 对象，详见LuaAPI message的介绍
    msgtype , 这里只会有network_connect ，network_recv ，network_close
        network_error ，network_logic_error  这几种消息类型
    可以参考 Gate service 的实现
   ]]
   function luaService:OnNetwork(msg,msgtype)
        local data = msg:bytes()--获取数据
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
   function luaService:OnMessage(msg,msgtype)
    local data = msg:bytes()--获取数据
    --data 格式和发送时的格式相同
   end

   --[[
    这个函数是可选的，用来接受框架内部的运行状态数据
     msgtype， system_service_crash ，system_network_report  
   ]]
   function luaService:OnSystem(msg,msgtype)
    local data = msg:bytes()--获取数据
    --data格式为json格式
   end
```
## 创建服务
这样就编写好了一个 基本的 luaService 代码然后使用`service_pool:new_service` 或着 `service:new_service` 创建服务，关于配置字符串：
- name 服务的name, 主要用来区分不同服务，必须有，尽量不要重复，如果重复 需要自己做逻辑维护
- luafile lua服务文件，参考 Gate.lua , login.lua, 必须有
- netthread 网络线程数，可选，如果模块要具有网络功能，则必须设置
- timeout 可选，网络超时 防止客户端发送错误的数据 使连接阻塞在 read，如果设置netthread， 则 timeout 也必须设置， 0 为不检测超时
- ip 网络ip  ，如果拥有网络功能，你应该在 luaService Init函数中 调用 `service:listen` 来启动监听，`service:async_connect`来连接
- port 网络端口
- 你可以添加自己的配置，在 luaService Init 中做自己的初始化

代码示例中 编写了 Component.lua Service.lua 来辅助 服务的创建