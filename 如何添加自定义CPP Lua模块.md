**为了部署方便，所有的lua模块都静态链接到主程序中**

1. 在lualib-src中新建文件夹，并把你编写好的lua c/cpp模块源码放进去

2. 修改premake5.lua，在文件末尾按如下格式添加
- 添加C编写的模块
```lua
add_lua_module("./lualib-src/你的文件夹名字", "你的模块名")
```
- 添加cpp编写的模块
```lua
add_lua_module("./lualib-src/文件夹名字", "模块名",function()
    --添加头文件搜索目录，注意根目录为premake5.lua文件所在目录
    --includedirs {"./lualib-src/文件夹名字"}
    language "C++"
end)
```
**更多编译选项参考premake5.lua中的其它项目，或者参考[premake wiki](https://github.com/premake/premake-core/wiki)**

3. 修改moon-src/moon.cpp，添加代码
```cpp
void open_custom_libraries(lua_State* L)
{
    /*其它已经加载的模块*/
    REGISTER_CUSTOM_LIBRARY("模块名", luaopen_模块openAPI);
}
```

