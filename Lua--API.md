# Time
包含时间相关函数

 - `Time.GetSecond()`获取自1970年1月1日以来持续时间的秒数，等同于 C API time(NULL)。
 - `Time.GetMillsecond()`获取毫秒,C++ std::chrono 库实现。
 - `Time.MakeTime(year,month,day,hour,min,sec)`将时间转换为自1970年1月1日以来持续时间的秒数,等同 C API mktime。参数year [1900,-),month [1,12],day[1,31],hour[0,23],min[0,59],sec[0,59],

# Timer
一个转盘式计时器的实现**每个lua service 已经带有一个计时器实例 Timer, 可以直接使用**

 - `Timer:ExpiredOnce(duration,callback)`失效一次的计时器, duration 计时器间隔(ms)， callback 计时器回掉, return TimerID
```lua
--example 一秒后超时的计时器
    Timer.ExpireOnce(1000, function()
        print("timer expired")
    end)
```
 - `Timer:Repeat(duration,times,callback)` 重复执行的计时器，duration计时器间隔(ms), times 计时器重复次数(-1，不限次数),callback 计时器回掉， return TimerID
```lua
--example 一个超时10次的计时器
    Timer:Repeat(1000,10,function()
        print("timer expired")
    end)

--example 一个永远执行的计时器
    Timer:Repeat(1000,-1,function()
        print("timer expired")
    end)
```

 - `Timer:Remove(timerID)` 根据timerID 移除一个计时器
```lua
--example 这个计时器执行一次后就会被移除
    local timerID = 0
    timerID = Timer:Repeat(1000,-1,function()
        print("timer expired")
        Timer:Remove(timerID)
    end)
```

 - `Timer:StopAllTimer()` 暂停所有计时器

 - `Timer:StartAllTimer()` 启动所有计时器

# Util 
辅助库，包含一些通用函数

 - `Util.HashString(str)` hash一个字符串，采用std::hash实现**返回值 size_t类型 和系统位数相关**
 - `Util.Sleep(ms)` 线程sleep函数，采用std::thread库实现， 一般只用作调试使用，会阻塞当前线程

# Path
跨平台的路径操作

 - `TraverseFolder(path,pathDepth,callback)` 根据深度遍历一个目录。path 路径。pathDepth 路径深度，设置遍历子目录的深度（0 path同级目录）。callback 回掉。 no return。
```lua
--example 遍历D:/Test目录
    local timerID = 0
    Path.TraverseFolder("D:/Test",0,function (filepath,filetype)
        --filepath 完整的路径/文件
        --filetype 0目录，1 文件
        if filetype == 1 then
            print("File:"..filepath)
        else
            print("Path:"..filepath)
        end
    end)
```
 - `Path.Exist(path)` 判断一个路径是否存在
 - `Path.CreateDirectory(path)` 如果目录不存在，创建完整的目录
 - `Path.GetDirectory(filepath)` 根据文件路径，获取路径
 - `Path.GetExtension(filepath)` 获取文件的扩展名
 - `Path.GetName(filepath)` 根据文件路径，获取文件名
 - `Path.GetNameWithoutExtension(filepath)` 同上，获取不带扩展名的文件名
 - `Path.GetCurrentDir()`获取当前工作目录

# message
用于服务间数据传递的，**Lua代码中不能创建message对象，已屏蔽message的构造函数**

 - `sender()` 获取消息的发送者。如果是 OnNetwork 回掉收到的消息，则 sender是 客户端的session ID。其他情况sender 都是service ID。
 - `rpc()` 用于请求回掉模式，**如果收到message的 rpc 不为0 ，则应该把 rpc 值回应给发送者**
 - `receiver()` 消息的接收者，一般情况下等于接收到消息的服务的 ID
 - `type()` 消息类型，详见 message_type
 - `userctx()` 消息附加的用户自定义数据(lua string类型)。消息数据是单独存储的，方便广播同一份消息数据，减少消息的复制。
 - `bytes()` 消息数据(lua string类型)。
 - `set_receiver(receiver)` 设置message的接收者，一般用来转发一条消息
 - `set_userctx(userctx)`
 - `check_uint16()` 获取消息数据的前两个前两个字节 并转成 uint16整型，如果你的消息协议用2字节表示消息ID,可以用这个函数获取这条消息的消息ID,而不用解析全部消息数据

# message_type
消息类型，用来区分不同的消息，枚举类型

 - `unknown` 为止类型，这种类型的消息将不会被发送，发送消息前 要是设置好消息的类型
 - `service_send` 一个服务向另一个服务发送的消息
 - `service_response` 请求回掉消息
 - `service_client` 发送给客户端的消息
 - `network_connect` 网络连接，这种消息格式是固定的"ip:port"
 - `network_recv` 网络数据
 - `network_close` 网络断开
 - `network_error` 网络错误
 - `network_logic_error` 网络逻辑错误。1 接收/发送消息过长（默认单条消息长度最长8192字节）. 2 recv 超时
 - `message_system` 框架消息

# LuaService
C++实现的Lua服务类，每个Lua服务中都有一个该类的实例 `_service`。

 - `name()` 获取服务名
 - `serviceid()` 获取服务的id
 - `set_enbale_update()`设置服务是否调用Update函数
 - `enable_update()` 获取服务是否调用Update函数
 - `send(receiver,data,userctx,rpc,msgtype)` 向某个服务发送消息。receiver 接收者serviceid
    ,data 消息数据（luastring)。userctx 用户自定义数据（lua string)。rpc 请求回掉id。msgtype 参见
    message_type。
 - `send_cache（receiver,cacheid,userctx,rpc,msgtype)` 发送一个缓存的消息，来实现同一份消息数据发送给
    不同的目标。参见make_cache
 - `broadcast(data,msgtype)` 向所有服务广播消息
 - `make_cache（data）` 把消息数据生成一个消息缓存，并返回一个缓存id, 可以使用 send_chache发送给不同的目标
 - `new_service(type,config)` 创建一个 LuaService。type 所注册的消息类型(参见register) config json格式的配置字符串
 - `remove_service(serviceID)`移除一个service
 - `get_config(keystring)` 根据key获取配置字符串中的value
 - `get_network` 获取该服务的netwrok组件，如果没有则返回nil
 - `register(type)` 向service pool 注册这种类型的服务.type 服务类型 

# service_pool
管理当前进程中的所有service,是service间通信的桥梁，只能有一个实例，Lua代码无法创建service_pool的实例，  并且
service_pool只有一个实例 `pool`，只能在 main.lua 脚本中访问到

- `init(config)` 初始化service_pool , 配置为key-value格式 `machine_id:1;service_worker_num:4` machine_id 代表进程ID 8 bit,
为不同进程间通信预留。service_worker_num 工作者线程数 至少为 1
- `machineid()` 获取machine_id
- `new_service(config)` 创建一个 lua service
- `remove_service(serviceid)` 移除一个service
- `broadcast(sender,data,msgtype)` 向所有服务广播消息， sender 暂时为0，data消息数据 
- `run()` 启动service_pool，此函数只能调用一次。 调用后会立即返回，应该手动阻塞主线程，防止退出
- `stop（）` 结束service_pool，service_pool 会调用所有 service 的 OnDestory 然后退出

# network
服务的网络组件

- `async_connect(ip,port)` ip (string), port(string) 异步connect
- `sync_connect(ip,port)` 同步connect， 返回连接的sessionid
- `close(sessionid)` 关闭某个连接
- `send(sessionid, data)` 向某个连接发送数据， data（string）
- `send_message(sessionid,msg)` 向某个连接发送 message
- `get_session_num()` 获取该组件所有网络连接数目
