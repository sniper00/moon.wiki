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
计时器，每个Lua 服务都带有一个计时器的实例 Timer
    Timer.ExpiredOnce(duration,callback)失效一次的计时器, duration 计时器间隔(ms)， callback 计时器回掉
    example 一秒后超时的计时器
    Timer.ExpireOnce(1000, function()
        print("timer expired"
    end)

