# 创建一个 LuaService
下面编写一个EchoServer

## 编写一个 LuaService

创建一个EchoServer.lua文件

```lua
--Base目录里面有一些Lua实现的辅助模块
package.path = 'Base/?.lua'

require("functions")

-- 使用 Base/function.lua 中的class辅助模块
local EchoServer =  class("EchoServer")

function EchoServer:ctor()

end

function EchoServer:Init(config)
    --初始化，可以打印一下config
    print(config)

    -- 获取网络组件
    self.network = _service:get_network()
  
    return true
end

function EchoServer:Start()
	print("EchoServer Start")
end

function EchoServer:Update()

end

function EchoServer:Destory()
	print("EchoServer Destory")
end

function EchoServer:OnNetwork(msg, msgtype)
    local sessionid = msg:sender()
    local data = msg:bytes()

	if msgtype == message_type.network_connect then
        print(string.format("CLIENT CONNECT %d: %s",sessionid,data))
    elseif msgtype == message_type.network_recv then
        --把收到的数据直接返回给客户端
        self.network:send(sessionid,data)
        print("recv:"..data)
    elseif msgtype == message_type.network_close then
        print(string.format("CLIENT CLOSE %d: %s",sessionid,data))
    elseif msgtype == message_type.network_error then
        print(string.format("CLIENT %d NETWORK ERROR",sessionid))
    elseif msgtype == message_type.network_logic_error then
        print(string.format("CLIENT %d NETWORK LOGIC ERROR",sessionid))
    end
end

function EchoServer:OnMessage(msg, msgtype)
    --这个例子只有一个服务，不牵扯和其它服务交互
end

return EchoServer
```

## 创建LuaService
修改main.lua

```lua
package.path = 'Base/?.lua;Common/?.lua;'

--注册 lua_service, type 是 lua
lua_service.register("lua")
--register service end

--init service pool machineid 为1，worker线程数 2
pool:init("machineid:1;service_worker_num:2;")

--启动框架
pool:run()

--创建刚才编写的服务
-- name 服务名字
-- file 服务文件
-- network 网络组件
-- network.type listen 或者 CONNECT
-- network.thread 网络线程数
-- network.timeout recv 超时，单位s
pool:new_service("lua",[[
{
	"name":"EchoServer",
	"file":"EchoServer.lua",
	"network":{
		"type":"listen",
		"thread":4,
		"timeout":30,
		"ip":"127.0.0.1",
		"port":11111
	}
}
]], true)

--block main thread, avoid exit, until input 'exit'
local name = io.read()
while name ~= 'exit' do
    name = io.read()
end

pool:stop()
```

## 编写客户端
moonnet 框架默认的通信协议是 2字节数据长度（小端）+ 数据，例如发送 "ABCD" ,那么发送的数据格式应该是
4(uint16)ABCD。

### Lua ECHO 客户端

```lua
--设置luasocket 的搜索路径
package.path = 'socket/?.lua;'

--按照协议打包消息
local function pack_msg(data)
	local len = #data
	return string.pack("<Hc"..len,len,data)
end

--处理接收到的消息
local function do_recv(sock)
	--获取消息长度
	local response, receive_status = sock:receive(2)
	if receive_status == "closed" then
		return false
	end

    if response then
        local len = string.unpack("<H", response)
            --获取消息数据
        response, receive_status = sock:receive(len)
        print(response)        
    end
    return true 
end


local socket = require("socket")

host = "127.0.0.1"
port = 11111

c = socket.connect(host,port)

assert(c~=nil)

c:settimeout(0)


local data = io.read()

local recvt,sendt,status
while data ~= 'exit' do
	local smsg = pack_msg(data)
	assert(c:send(smsg))

	recvt, sendt, status = socket.select({c}, nil, 1)
	while #recvt > 0 do
		if not do_recv(c) then
			break
		end
        recvt, sendt, status = socket.select({c}, nil, 1)
	end

    data = io.read()
end

c.close()

```

### Python ECHO 客户端
```python
# -*- coding:utf-8 -*-
from socket import *
import struct
import time
import Queue
import threading

HOST = "127.0.0.1"
PORT = 11111
ADDR = (HOST, PORT)

# BufferSize
BUFSIZ = 1024

def make_msg(msg):
    packdsp = "H%ss"%(len(msg))
    return struct.pack(packdsp,len(msg),msg)

class Network:
#build socket
    def __init__(self,addr):
        self.tcpCliSocket = socket(AF_INET, SOCK_STREAM)
        self.tcpCliSocket.connect(addr)
    def Send(self,data):
        self.tcpCliSocket.sendall(make_msg(data))

    def Recv(self):
        data = self.tcpCliSocket.recv(BUFSIZ)
        if data:
            mlen,msg = struct.unpack("H%ds"%(len(data)-2),data)
            print msg,"len:",mlen

c = Network(ADDR)

while True:
    data = raw_input(">")
    if not data:
        break
    c.Send(data)
    c.Recv()
```

## 运行
把 EchoServer.lua 放在和main.lua 同级目录， 运行 moon 。 用lua启动器运行客户端脚本，即可和服务器通信了。

