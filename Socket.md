# Socket

moon框架是多线程的，每个线程都有一个`asio::io_context`， 所以运行在worker线程中的所有`服务`都有网络通信的能力。框架为lua提供了基础的Socket API，为了方便游戏开发，封装了常用协议的(如websocket)，同时也支持编写自定义协议。

现在支持三种模式：
- `PTYPE_SOCKET_TCP` 提供了tcp流式读写相关API(框架自带的redis客户端就是用的这种模式)。
- `PTYPE_SOCKET_WS` Websocket协议
- `PTYPE_SOCKET_MOON` tcp协议 2Byte(big-endian)+Data, 数据帧:

```
                 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5
                +-+-----------------------------+
                |C|                             |
                |H|                             |
                |U|          Len(15)            |
                |N|                             |
                |K|                             |
                +-+-----------------------------+
                :                               |
                +             Data...           |
                |                               |
                +-------------------------------+
```

- - Len 不包括头部2字节
- - CHUNK 长度为1bit,表示是否为被切片的包,如果遇到CHUNK为1的包
    需要继续读取直到CHUNK为0的包，把他们拼接到一起才是一个完整的数据包。


客户端端想和服务器通信，只需要遵循这个分包协议，可以编写C/C++,C# ,lua,python等客户端。数据内容的格式可以自定义，如google protocol buffers 或者 json,或者自定义的协议。

## 使用Lua Socket API编写服务端

```lua
local listenfd = socket.listen(host,port,moon.PTYPE_SOCKET_MOON)
socket.start(listenfd)--auto accept

--注册网络事件
socket.on("accept",function(fd, msg)
    print("accept ", fd, moon.decode(msg, "Z"))
    socket.settimeout(fd, 10)
    --socket.setnodelay(fd)
    --socket.set_enable_chunked(fd, "w")
end)

socket.on("message",function(fd, msg)
    socket.write(fd, moon.decode(msg, "Z"))
end)

socket.on("close",function(fd, msg)
    print("close ", fd, moon.decode(msg, "Z"))
end)

socket.on("error",function(fd, msg)
    print("error ", fd, moon.decode(msg, "Z"))
end)
```

Socket API的使用与常规的socket编程非常类似，并且有一定程度的简化。

## 使用Lua Socket API编写客户端
下面的代码完全是异步，采用协程封装，编写起来像同步代码一样。
```lua
local function send(fd,data)
    if not fd then
        return false
    end
    local len = #data
    return socket.write(fd, string.pack(">H",len)..data)
end

local function session_read( fd )
    if not fd then
        return false
    end
    local data,err = socket.read(fd, 2)
    if not data then
        print(fd,"fd read error",err)
        return false
    end

    local len = string.unpack(">H",data)

    data,err = socket.read(fd, len)
    if not data then
        print(fd,"fd read error",err)
        return false
    end
    return data
end

moon.async(function()
    local fd,err = socket.connect(HOST,PORT,moon.PTYPE_SOCKET_TCP)
    if not fd then
        print("connect failed", err)
        return
    end
    local send_data = "Hello world"
    send(fd, send_data)
    local rdata = session_read(fd)
    socket.close(fd)
    assert(rdata == send_data)
end)

```
`socket.connect`第三个参数表示协议类型。

## 多线程与Lua Socket API
对于游戏业务来说，一般来说单个线程处理一个进程的网络收发是足够的，但有时需要多线程处理网络消息。Lua Socket API 提供了相应的功能，具体做法是：提前创建好服务，`accept`时从这个服务所在的worker申请`asio::ip::tcp::socket`对象,并和这个服务绑定，这样就可以把`accept`到的连接分散到不同线程中。

```lua
local listenfd  = socket.listen(host,port,moon.PTYPE_SOCKET_MOON)
local slave = {}
moon.async(function()

    for _=1,servicenum do
        local sid = moon.new_service("lua",{name="slave",file="network_benchmark.lua"})
        table.insert(slave,sid)
    end

    local balance = 1
    while true do
        if balance>#slave then
            balance = 1
        end
        socket.accept(listenfd,slave[balance])
        balance = balance + 1
    end
end)
```

## Http

现在游戏开发经常需要对接一些SDK,它们大多使用Http协议交互, Moon提供了简单的支持。

- HttpServer

```lua
local http_server = require("moon.http.server")

-- http_server.header_max_len = 8192
-- http_server.content_max_len = 8192

http_server.error = function(fd, err)
    print("http server fd",fd," disconnected:",  err)
end

http_server.on("/get",function(request, response)
    print_r(request.parse_query(),"GET")
    response:write_header("Content-Type","text/plain")
    response:write("GET:Hello World")
end)

http_server.on("/post",function(request, response)
    response:write_header("Content-Type","text/plain")
    response:write("POST:Hello World/home")
end)

http_server.on("/postform",function(request, response)
    print_r(request.parse_form(),"POST_FORM")
    response:write_header("Content-Type","text/plain")
    response:write("POST_FROM:Hello World/home")
end)

http_server.listen("127.0.0.1",8001)
print("http_server start", "127.0.0.1",8001)
```

- HttpClient

```lua
moon.async(function ()
    httpc.get("127.0.0.1:8001", {
        path = "/get?a=1&b=2",
        keepalive = 300
    })

    httpc.post("127.0.0.1:8001","Hello Post", {
        path = "/post",
        keepalive = 300
    })

    local form = {username="wang",passwd="456",age=110}
    httpc.postform("127.0.0.1:8001", form, {
        path = "/postform",
        keepalive = 300
    })

    moon.async(function ()
        print_r(httpc.get("www.google.com:443"),{
            proxy = "127.0.0.1:10809"
        })
    end)
end)

```

- 静态文件服务器

Moon对静态文件服务器提供了有限的支持，主要用来做一些简单的后台管理网站，采用进程启动时加载所有静态文件，而不是请求时动态读取。

```lua
http_server.static("/www")
```

# Https

Moon没有直接提供Https支持，建议使用Nginx代理，Nginx更加简单，专业和高效。

- HttpClient http转https 正向代理配置

新建 `https_forward_proxy.conf` 保存到 `/etc/nginx/conf.d/` 目录下

```conf
server {
    listen 8443;
    access_log /var/log/nginx/access_proxy-8443.log main;
    # dns resolver used by forward proxying
    resolver 8.8.8.8;

    location / {
        proxy_pass https://$http_host$request_uri;
        # proxy_set_header Host $host;
        proxy_buffers 256 4k;
        proxy_max_temp_file_size 0k;
        proxy_connect_timeout 30;
        proxy_send_timeout 60;
        proxy_read_timeout 60;
    }
}
```

```lua
    ---使用
    moon.async(function ()
        print_r(httpc.get("www.baidu.com:443"),{
            proxy = "127.0.0.1:8443"
        })
    end)
```

- HttpServer https转http 反向代理

新建文件 `https_reverse_proxy.conf` 保存到 `/etc/nginx/conf.d/` 目录下

注意:证书需要自己生成

```conf
 server {
       listen       443 ssl http2;
       listen       [::]:443 ssl http2;
       server_name  xxxx.com;
       root         /usr/share/nginx/html;
    
       ssl_certificate "/usr/local/nginx/conf/some_certificate.crt";
       ssl_certificate_key "/usr/local/nginx/conf/some_certificate.key";
       ssl_session_cache shared:SSL:1m;
       ssl_session_timeout  10m;
       ssl_ciphers HIGH:!aNULL:!MD5;
       ssl_prefer_server_ciphers on;

       error_page 404 /404.html;
           location = /40x.html {
       }

       error_page 500 502 503 504 /50x.html;
           location = /50x.html {
       }

       location / {
           proxy_pass http://127.0.0.1:8001/;
       }
   }
```

这样通过访问443端口就是相当于访问http_server的8001端口

```lua
    http_server.listen("127.0.0.1", 8001)
```



