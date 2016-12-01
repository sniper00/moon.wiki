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

