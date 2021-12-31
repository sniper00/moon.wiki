# 服务间通信都是通过互相发送消息

## 注册内置消息类型的处理函数
```lua

local command = {}

command.HELLO = function()
    return "world"
end

moon.dispatch("lua", function(sender, session, cmd, ...)
    local f = command[cmd]
    if f then
        f(...)
    else
        error(string.format("Unknown command %s", tostring(cmd)))
    end
end)
```

## 注册新的消息类型
```lua
local PTYPE_CLIENT = 100 --建议大于100(1-255), 避免与内置定义冲突

moon.register_protocol({
	name = "client",
	PTYPE = PTYPE_CLIENT,
	pack = function(...) --可选,发送消息时会调用(moon.send, moon.co_call)
		-- body
	end,
	unpack = function(sz, len) --可选,收到消息时会调用
		-- body
	end,
	dispatch = function(sender, session, ...)

	end
})

---如果需要手动解析，建议不要定义pack,unpack
moon.register_protocol({
	name = "client",
	PTYPE = PTYPE_CLIENT,
	dispatch = function(msg)
        ---获取message相关信息
        ---@param msg userdata @ message* lightuserdata
        ---@param s string @ pattern string
        ---'S' message:sender()
        ---
        ---'R' message:receiver()
        ---
        ---'E' message:sessionid()
        ---
        ---'H' message:header()
        ---
        ---'Z' message:bytes()
        ---
        ---'N' message:size()
        ---
        ---'B' message:buffer()
        ---
        ---'C' C-Pointer + size

        ---根据需求获取
        print(moon.decode(msg,"SREHZNB"))
	end
})

```