# 创建服务
## 创建一个简单的服务
```lua
local moon = require("moon")

local command = {}

command.TEST = function(sender, ...)
	--这里写处理逻辑
end

local function docmd(sender,CMD,...)
	local f = command[CMD]
	if f then
		f(sender,...)
	else
		error(string.format("Unknown command %s", CMD))
	end
end

--自定义PTYPE_LUA消息处理逻辑
moon.dispatch('lua',function(msg,p)
	local sender = msg:sender()
	local header = msg:header()
	docmd(sender,header, p.unpack(msg:bytes()))
end)

moon.start(function()

end)
```
这个服务可以处理 command 为 ```TEST```的消息，其他服务可以使用```moon.send```调用：
```lua
	moon.send('lua', serviceid,"TEST","param1","param2","param3","paramN")
```

