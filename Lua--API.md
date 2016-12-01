# Time
包含时间相关函数
* `Time.GetSecond()`
获取自1970年1月1日以来持续时间的秒数，等同于 C API time(NULL)。
* `Time.GetMillsecond()`
获取毫秒,C++ std::chrono 库实现。
* `Time.MakeTime(year,month,day,hour,min,sec)`
将时间转换为自1970年1月1日以来持续时间的秒数,等同 C API mktime。参数
year [1900,-),
month [1,12],
day[1,31],
hour[0,23],
min[0,59],
sec[0,59],

# Timer
一个转盘式计时器的实现
**每个lua service 都带有一个计时器实例 Timer, 可以直接使用**
* `Timer.ExpiredOnce(duration,callback)`失效一次的计时器, duration 计时器间隔(ms)， callback 计时器回掉, return TimerID
```lua
--example 一秒后超时的计时器
    Timer.ExpireOnce(1000, function()
        print("timer expired")
    end)
```
* `Timer.Repeat(duration,times,callback)` 重复执行的计时器，duration计时器间隔(ms), times 计时器重复次数(-1，不限次数),callback 计时器回掉， return TimerID
```lua
--example 一个超时10次的计时器
    Timer.Repeat(1000,10,function()
        print("timer expired")
    end)

--example 一个永远执行的计时器
    Timer.Repeat(1000,-1,function()
        print("timer expired")
    end)
```
* `Timer.Remove(timerID)` 根据timerID 移除一个计时器
```lua
--example 这个计时器执行一次后就会被移除
    local timerID = 0
    timerID = Timer.Repeat(1000,-1,function()
        print("timer expired")
        Timer.Remove(timerID)
    end)
```
* `Timer.StopAllTimer()` 暂停所有计时器
* `Timer.StartAllTimer()` 启动所有计时器

# Util 
辅助库，包含一些通用函数
* `Util.HashString(str)` hash一个字符串，采用std::hash实现**返回值 size_t类型 和系统位数相关**
* `Util.Sleep(ms)` 线程sleep函数，采用std::thread库实现， 一般只用作调试使用，会阻塞 改服务所在的线程

# Path
跨平台的路径操作
* `TraverseFolder(path,pathDepth,callback)` 根据深度遍历一个目录。path 路径。pathDepth 路径深度，设置遍历子目录的深度（0 path同级目录）。callback 回掉。 no return。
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
* `Path.Exist(path)` 判断一个路径是否存在
* `Path.CreateDirectory(path)` 如果目录不存在，创建完整的目录
* `Path.GetDirectory(filepath)` 根据文件路径，获取路径
* `Path.GetExtension(filepath)` 获取文件的扩展名
* `Path.GetName(filepath)` 根据文件路径，获取文件名
* `Path.GetNameWithoutExtension(filepath)` 同上，获取不带扩展名的文件名
* `Path.GetCurrentDir()`获取当前工作目录

# message
用于服务间数据传递的C++ Class
* `sender()` 获取消息的发送者。如果是 OnNetwork 回掉收到的消息，则 sender是 客户端的session ID。其他情况sender 都是service ID。
* `rpc()` 用于请求回掉模式，如果收到message的 rpc 不为0 ，则应该把 rpc 值回应给发送者
* `receiver()` 消息的接收者，一般情况下等于接收到消息的 服务的 ID
* `type()` 消息类型，详见 message_type
* `userctx()` 消息附加的用户自定义数据(lua string类型)。消息数据是单独存储的，方便广播同一份消息数据，减少消息的复制。
* `bytes()` 消息数据(lua string类型)。

# message_type
消息类型，用来区分不同的消息，枚举类型
* `unknown` 为止类型，这种类型的消息将不会被发送，发送消息前 要是设置好消息的类型
* `service_send` 一个服务向另一个服务发送的消息
* `service_response` 请求回掉消息
* `service_client` 发送给客户端的消息
* `network_connect` 网络连接，这种消息格式是固定的"ip:port"
* `network_recv` 网络数据
* `network_close` 网络断开
* `network_error` 网络错误
* `network_logic_error` 网络逻辑错误
* `system_service_crash` 服务crash
* `system_network_report` 网络层报告的数据


