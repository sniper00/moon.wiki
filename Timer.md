## 框架提供了两种不同方式的定时器

- 回调模式定时器

这种模式的定时器，可以获得定时器ID,方便取消定时器。

```lua
local count = 10
local timerid = moon.repeated(1000, count, function()
    print("repeate 10 times timer tick",count)
    count = count - 1
end)

---移除定时器
-- moon.remove_timer(timerid)

```

- 协程模式定时器

这种模式对编写复杂的定时逻辑比较友好，优先考虑使用这种模式的定时器

```lua
moon.async(function()
    print("coroutine timer start")
    moon.sleep(1000)
    print("coroutine timer tick 1 seconds")
    moon.sleep(1000)
    print("coroutine timer tick 1 seconds")
    moon.sleep(1000)
    print("coroutine timer tick 1 seconds")
    moon.sleep(1000)
    print("coroutine timer tick 1 seconds")
    moon.sleep(1000)
    print("coroutine timer tick 1 seconds")
    print("coroutine timer end")
end)
```