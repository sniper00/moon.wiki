# Run Command

```shell
    moon script.lua [args]
```

**Process run: will change working-directory to scriptfile's directory**:

## Run Options

There is some options for start the process:

- thread: Worker thread number, default value is result of `std::thread::hardware_concurrency()`
- enable_console: Is show console log, default value is `true`
- logfile: Log file path-name, default value is empty and not write logfile.
- loglevel: Log level, default value is `DEBUG`. options `DEBUG`,`INFO`,`WARN`,`ERROR`
  

When you want set run options, you should write these code, at the begin of scriptfile:

```lua
---__init__
if _G["__init__"] then
    local arg = ... --- command line args
    return {
        thread = 16,
        enable_console = true,
        logfile = string.format("log/moon-%s-%s.log", arg[1], os.date("%Y-%m-%d-%H-%M-%S")),
        loglevel = 'DEBUG',
    }
end
```

## Full example

```shell
    moon redis_example.lua 1
```

redis_example.lua
```lua
---__init__
if _G["__init__"] then
    local arg = ...
    return {
        thread = 16,
        enable_console = true,
        logfile = string.format("log/moon-%s-%s.log", arg[1], os.date("%Y-%m-%d-%H-%M-%S")),
        loglevel = 'DEBUG',
    }
end

-- Define lua module search dir, all services use same lua search path
local path = table.concat({
    "./?.lua",
    "moon/lualib/?.lua"
    -- Append your lua search path
},";")

package.path = path .. ";"

local moon = require("moon")
moon.set_env("PATH", string.format("package.path='%s'", package.path))

--- command line args
local arg = load(moon.get_env("ARG"))()

---write your logic bellow---

local services = {
        {
            unique = true,
            name = "redis",
            file = "../service/redisd.lua",
            host = "127.0.0.1",
            port = 6379,
            timeout = 1000,
            poolsize = 4
        },
        {
            unique = true,
            name = "call_redis_service",
            file = "start_by_config/call_redis_service.lua"
        }
}

local addrs = {}
moon.async(function()
    for _, conf in ipairs(services) do
        local service_type = conf.service_type or "lua"
        local unique = conf.unique or false
        local threadid = conf.threadid or 0
        local addr = moon.new_service(service_type, conf, unique, threadid)
        --- if create service failed, we should terminate process
        if 0 == addr then
            moon.exit(-1)
            return
        end
        table.insert(addrs, addr)
    end
end)

---register process exit handle function
moon.shutdown(function()
    moon.async(function()
        for _, addr in ipairs(addrs) do
            moon.remove_service(addr)
        end
        moon.quit()
    end)
end)
```

## more example

**see example/config.json**

