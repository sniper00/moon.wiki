# Moon中的Lua Json Lib

Lua json库通常是对`table`进行`encode`和`decode`操作，`table`对应的json数据类型是`数组`或者`object`。但`table`没有一个明确的标识来区分它是`array`还是`hash`,这就需要做一些推断。

下面结合常见的lua-json库来说明这点:
```lua
local rapidjson = require("rapidjson")
local cjson = require("cjson")

local integer_key_table1 = {
    [1] = "a",
    [2] = "b",
    [100] = "c",
}

local integer_key_table2 = {
    [101] = "a",
    [102] = "b",
    [103] = "c",
}

print("rapidjson outout1:", rapidjson.encode(integer_key_table1))
print("cjson outout1:", pcall(cjson.encode,integer_key_table1))

print("rapidjson outout2:", rapidjson.encode(integer_key_table2))
print("cjson outout2:", pcall(cjson.encode,integer_key_table2))

--[[
    rapidjson outout1:      ["a","b"]
    cjson outout1:  false   Cannot serialise table: excessively sparse array
    rapidjson outout2:      {}
    cjson outout2:  false   Cannot serialise table: excessively sparse array
]]
```

可见对于这种情况，rapidjson和cjson库表现都不好。moon中的json库解决了这个问题:采用了少量代价，先遍历一遍table来确定它是`array`还是`hash`。

```cpp
static inline size_t array_size(lua_State* L, int index)
{
    int arr_size = (int)lua_rawlen(L, index);
    if (arr_size == 0)
    {
        return arr_size;
    }
    lua_pushnil(L);
    while (lua_next(L, index) != 0) {
        if (lua_type(L, -2) == LUA_TNUMBER) 
        {
            if (lua_isinteger(L, -2)) 
            {
                lua_Integer x = lua_tointeger(L, -2);
                if (x > 0 && x <= arr_size) 
                {
                    lua_pop(L, 1);
                    continue;
                }
            }
        }
        lua_pop(L, 2);
        return 0;
    }
    return arr_size;
}
```

结果测试:

```lua
local json = require("json")

local integer_key_table = {
    [1] = "a",
    [2] = "b",
    [100] = "c",
}

print("moonjson outout:", json.encode(integer_key_table))
--- moonjson outout:  {"1":"a","2":"b","100":"c"}
```

这里就解决了encode无法区分`array`还是`hash`的问题。但decode时又有另一个问题：Json的key都是string类型，造成decode 后原本的lua integer-key 变成 string-key, 我使用了如下方案解决了这个问题：

```lua变量不能是 -,0-9 开头，json key decode时，先检测第一个字符是否是-,0-9 开头，如果是，就说明这是一个整型key。```

```lua
local json = require("json")

local integer_key_table = {
    [1] = "a",
    [2] = "b",
    [100] = "c",
}

local str = json.encode(integer_key_table)
print_r(json.decode(str))
--[[
    {
        [1] = "a",
        [2] = "b",
        [100] = "c",
    }
]]
```

**这种方案有一些限制**:

1. 不能用double类型做key,这里只处理integer类型。用浮点数做key本身就是错误的行为。
2. 避免用 -,0-9 开头的非纯数字字符串做key