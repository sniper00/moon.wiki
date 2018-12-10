# Lua Mysql 库的使用

## 编译

依赖

- Mysql C client
- windows 下需要设置MYSQL_HOME.
- Linux 下需要确保mysql C client头文件目录和库文件目录正确

取消premake.lua中project mysql的注释,生成工程文件
- windows
```
    premake vs2017
```
- linux
```
    ./premake gmake
    make mysql
```

## 使用
```lua
local mysql = require("mysql")

local conn = mysql.create()--创建mysql对象

-- host,port,user,password,database,2
local result,errmsg = conn:connect("127.0.0.1", 3306, "root", "4321", "mysql",2)
print(result,errmsg)

--查询
local result,errmsg = conn:query("select * from article_detail;")
log.dump(result)

--连接是否存活
print(conn:connected())

local create_table = [[
    DROP TABLE IF EXISTS `article_detail`;
    CREATE TABLE `article_detail` (
    `id` BIGINT NOT NULL,
    `parentid` BIGINT DEFAULT '0',
    `title` varchar(255) DEFAULT '',
    `content` varchar(255) DEFAULT '',
    `updatetime` varchar(255) DEFAULT '',
    PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
]]

print(conn:execute(create_table))

print(conn:execute("INSERT INTO article_detail(id,parentid,title,content,updatetime) VALUES(1,2,'abc','abc','abc')"))

--执行预编译
local stmtid,ec = conn:prepare("INSERT INTO article_detail(id,parentid,title,content,updatetime) VALUES(?,?,?,?,?)")
print(conn:execute_stmt(stmtid,2,3,'abc','abc','abc'))
```

## 单独使用C++ Mysql Client
```cpp
#include "mysql.hpp"
#include "data_table.hpp"
#include <iostream>
int main()
{
    try{
        db::mysql mysql;
        mysql.connect("127.0.0.1",3306,"root","4321","mysql");

        auto sql = R"(
            DROP TABLE IF EXISTS `article_detail`;
            CREATE TABLE `article_detail` (
            `id` BIGINT NOT NULL,
            `parentid` BIGINT DEFAULT '0',
            `title` varchar(255) DEFAULT '',
            `content` varchar(255) DEFAULT '',
            `updatetime` varchar(255) DEFAULT '',
            PRIMARY KEY (`id`)
            ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
        )";

        mysql.execute(sql);
        mysql.execute("INSERT INTO article_detail(id,parentid,title,content,updatetime) VALUES(1,2,'abc','abc','abc')");

        auto stmtid = mysql.prepare("INSERT INTO article_detail(id,parentid,title,content,updatetime) VALUES(?,?,?,?,?)");
        //stmt
        mysql.execute_stmt(stmtid, 2,2,"abc","abc","abc");
        
        auto result = mysql.query<db::data_table>("select * from article_detail;");
        for(auto& row : *result)
        {
           std::cout<<std::get<int64_t>(row[0])<<std::endl;
           std::cout<< std::get<int64_t>(row[1])<<std::endl;
           std::cout<< std::get<std::string>(row[2])<<std::endl;
           std::cout<< std::get<std::string>(row[3])<<std::endl;
           std::cout<< std::get<std::string>(row[4])<<std::endl;
        }
    
    }catch(std::exception& e)
    {
        std::cout<<"mysql exception:"<<e.what()<<std::endl;
    }
    return 0;
}
```