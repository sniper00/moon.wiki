# 服务间通信都是通过互相发送消息

## 注册内置消息类型的处理函数
```lua
---msg lightuserdata : cpp message* 
moon.dispatch("lua", function(msg)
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
end)
```

## 注册新的消息类型
```lua
local PTYPE_CLIENT = 100 --建议大于100(1-255), 避免与内置定义冲突

moon.register_protocol({
	name = "client",
	PTYPE = PTYPE_CLIENT,
	pack = function(...) --可选,moon.send, moon.co_call 会调用此函数
		-- body
	end,
	unpack = function(sz, len) --可选, moon.co_call 会调用此函数
		-- body
	end,
	-- 定义消息处理
	dispatch = function(msg)

	end
})
```