# Time
包含时间相关函数
* Time.GetSecond()
获取自1970年1月1日以来持续时间的秒数，等同于 C API time(NULL)。
* Time.GetMillsecond()
获取毫秒,C++ std::chrono 库实现。
* Time.MakeTime(year,month,day,hour,min,sec)
将时间转换为自1970年1月1日以来持续时间的秒数,等同 C API mktime。
year [1900,-)
month [1,12]
day[1,31]
hour[0,23]
min[0,59]
sec[0,59]
`Time.GetMillsecond`
