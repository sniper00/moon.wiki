# 使用Lua协程取代回掉

## 异步回掉方式
moon中两个服务间需要通过发送消息来通信，这是个异步过程，通常是注册回掉函数来处理逻辑，如：
```lua
--发送方
--先注册处理结果回掉
local command = {}

command.ADDRESULT = function(sender, result)
    print(result)
end

--此处省略回掉注册逻辑

--发送消息
moon.send('lua', serviceid,"ADD",1,2)
```

```lua
--接收方
local command = {}

command.ADD = function(sender, a,b)
    --把结果返回给发送者
    moon.send('lua', sender,'ADDRESULT', a+b)
end
```

## 协程
异步回掉的方式，需要注册回掉来获取调用结果，并且逻辑上也不直观，下面使用lua协程来实现上述功能：
```lua
--发送方
--先注册处理结果回掉

--moon.async 实际上是创建一个协程
moon.async(function()
    --使用协程调用并获取调用结果，不需要再注册回掉函数
    local result = moon.co_call('lua', serviceid,"ADD",1,2)
    print(result)
end)
```

```lua
--接收方
local command = {}
--responseid 用于保存调用者的协程ID
command.ADD = function(sender,responseid,a,b)
    --把结果返回给发送者
    moon.response('lua',sender,responseid,a+b)
end
```
## 协程方式的实现

- 发送者：生成一个唯一ID,创建一个协程，并保存ID-协程的映射。 发送消息，把协程ID同时发送给接收者，然后挂起协程。 
- 接收者：收到消息处理完逻辑，把 处理结果 和收到的协程ID 返回给发送者。
- 发送者：注册一个总的回掉函数， 收到结果数据，根绝协程ID唤醒协程。
