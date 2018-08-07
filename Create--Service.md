# 创建服务
## 创建一个简单的服务
```lua
local moon = require("moon")

local command = {}

command.TEST = function(sender, ...)
	--这里写处理逻辑
end

local function docmd(sender,header,...)
	local f = command[header]
	if f then
		f(sender,...)
	else
		error(string.format("Unknown command %s", tostring(header)))
	end
end

moon.start(function()
	--自定义PTYPE_LUA消息处理
	moon.dispatch('lua',function(msg,p)
		local sender = msg:sender()
		local header = msg:header()
		docmd(sender,header, p.unpack(msg:bytes()))
    end)
end)
```
这个服务可以处理 command 为 ```TEST```的消息，其他服务可以使用```moon.send```调用：
```lua
	moon.send('lua', serviceid,"TEST","param1","param2","param3","paramN")
```
## 创建可以处理网络消息的服务

```lua
local moon = require("moon")

local network
local socket_handler = {}

local counter = 0

--接收到客户端连接
socket_handler[2] = function(sessionid, data)
	print("accept ",sessionid,data)
end

--接收到客户端数据
socket_handler[3] = function(sessionid, data)
	print("recv", data)
end

--客户端关闭
socket_handler[4] = function(sessionid, data)
	print("close ",sessionid, data)
end

--客户端连接网络错误
socket_handler[5] = function(sessionid, data)
	print("error ",sessionid, data)
end

--客户端连接逻辑错误，一般是协议不对，或者read timeout
socket_handler[6] = function(sessionid, data)
	print("logic error ",sessionid, data)
end

moon.start(function()

	network = moon.get_tcp("network")

	moon.register_protocol(
	{
		name = "socket",
		PTYPE = moon.PSOCKET,
		pack = function(...) return ... end,
		dispatch = function(msg)
			local sessionid = msg:sender()--当PTYPE为 PSOCKET时，message sender 就是网络连接的 sessionid
			local subtype = msg:subtype()
			local f = socket_handler[subtype]
			if f then
				local data = msg:bytes()
				f(sessionid, data)
			end
		end
	})
end)
```

