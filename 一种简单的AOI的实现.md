# 简介
游戏中AOI(Area of Interest)通常用于逻辑事件触发，网络数据同步，优化逻辑计算。如触发NPC攻击进入视野玩家，计算手雷爆炸伤害范围等。常规的实现方式有**网格**和**十字链表**，十字链表的方式实现比较复杂，这里不讨论。我的实现是采用**四叉树**划分**网格**的方式，这种实现方式比较简单，并且比较方便任意区域的查询.
# 实现
主要接口有
```cpp
void insert(objectid_t uid, float x, float y);
void update(objectid_t uid, float x, float y);
//width object视野宽度
//height object视野长度
//Handler：void(math::objectid_t id). 查询结果回掉
void query(objectid_t uid, float width, float height, const Handler& callback);
void erase(objectid_t uid);
```
接口的实现非常简单,主要是增删改查。```uid``` 表示一个**AOI实体**(玩家 NPC)的唯一ID。最核心的接口是```query```,许多逻辑操作都要通过这个接口完成。



# 使用方式

进出视野主要是通过比较两次查询结果的差异来计算的。如 第一次查询得到集合 **A**,第二次查询得到集合 **B**, 比较两个集合: 一个对象**B**包含而**A**没有包含，就是**进视野**；一个对象**B**没有包含而**A**包含，就是**出视野**。
```cpp

struct player
{
    //uid-version, version用于优化差异比较计算，通过2次遍历即可得出进出视野结果
    using entity_view_t = std::unordered_map<math::objectid_t, int32_t>;
    int32_t version = 1;
    float view_w = 20.0f;//视野长宽
    float view_h = 20.0f;
    entity_view_t view;
};

void print_view_event(math::objectid_t uid, const player& p)
{
    for (auto& v : p.view)
    {
        if (v.second == p.version)
        {
            //进入视野
            std::cout << "player " << v.first << " enter " << uid << "view" << std::endl;
        }
        else if (v.second != (p.version - 1))//出视野
        {
            std::cout << "player " << v.first << " leave " << uid << "view" << std::endl;
            //注意这里要从 p.view 删除已经出视野的玩家
        }
    }
}

void example()
{
    float width = 512.0f;
    float height = 512.0f;

    constexpr size_t minimum_area = 8*8;//小于此面积的格子 将不会继续分割
    
    math::rect rc(-width / 2.f, -height / 2.f, width, height);
    math::quad_tree<minimum_area> qtree(rc);

    std::unordered_map<math::objectid_t, player> players;

    auto insert = [&](math::objectid_t uid, float x, float y) {
        qtree.insert(uid, x, y);
        players.try_emplace(uid, player());
    };

    insert(1, 10.0f, 25.0f);
    insert(2, 10.0f, 20.0f);
    insert(3, 10.0f, 200.0f);
    insert(4, 100.0f, 200.0f);

    auto update = [&]()
    {
        for (auto& p : players)
        {
            p.second.version += 2;
            qtree.query(p.first, p.second.view_w, p.second.view_h, [&p](math::objectid_t id) {
                if (id == p.first)
                {
                    return;
                }
                auto res = p.second.view.try_emplace(id, p.second.version);//新进入玩家
                if (!res.second)//玩家已经在视野内
                {
                    res.first->second = p.second.version - 1;//更新已经在视野内玩家的版本号,比当前版本号小1
                }
            });
            print_view_event(p.first, p.second);//第一次遍历打印结果
        }
    };

    update();// 1 -><- 2;
    qtree.update(3, 20, 35);
    update();// 1 -><- 3;
    qtree.update(3, 25, 100);
    update();// 1 <--> 3; //离开
}
```

# 用法优化
    上面根据版本号**不相等**判断出视野，可能会造成AOI边缘处的玩家频繁进出视野，可以采用如下办法优化：
    根据玩家的速度动态设置一个版本号的差值范围， 根据这个差值判断出视野。
# 性能测试
四叉树的查询性能也是很高的，下面是不同参数性能测试：

**地图最小分割单元36，每次进行N次update,N次query, N = 实体数量**


1.玩家较慢移动（speed = 10）,单次移动大概率不会跨越地图最小分割单元


case | 地图宽度 |地图长度 | 实体数量 | 实体AOI宽 | 实体AOI长
-- | :-: | :-: | :-:| :-: | -: 
1 | 512 | 512 | 1000 | 10 | 10
2 | 512 | 512 | 1000 | 50 | 50
3 | 512 | 512 | 1000 | 100 | 100
4 | 512 | 512 | 2000 | 10 | 10
5 | 512 | 512 | 2000 | 50 | 50
6 | 512 | 512 | 2000 | 100 | 100

结果： 

case | insert |update | query 
-- | :-: | :-: | -: 
1 | 518us | 102us | 198us
2 | 524us | 106us | 539us
3 | 541us | 107us | 971us
4 | 1004us | 208us | 709us
5 | 963us | 211us | 1545us
6 | 1140us | 211us | 2833us

2.玩家较快移动（speed = 100）,单次移动大概率会跨越地图最小分割单元

case | 地图宽度 |地图长度 | 实体数量 | 实体AOI宽 | 实体AOI长
-- | :-: | :-: | :-:| :-: | -: 
1 | 512 | 512 | 1000 | 10 | 10
2 | 512 | 512 | 1000 | 50 | 50
3 | 512 | 512 | 1000 | 100 | 100
4 | 512 | 512 | 2000 | 10 | 10
5 | 512 | 512 | 2000 | 50 | 50
6 | 512 | 512 | 2000 | 100 | 100

结果： 

case | insert |update | query 
-- | :-: | :-: | -: 
1 | 523us | 216us | 236us
2 | 518us | 222us | 508us
3 | 614us | 217us | 872us
4 | 987us | 416us | 1283us
5 | 1043us | 414us | 2002us
6 | 1088us | 428us | 3118us

可见查询的性能主要受**实体数量**，和**AOI视野范围**影响；更新的新能主要受**实体数量**，和是否频**繁跨域单元格**影响。并且基本上是线性关系。可以多次测试调整**地图最小分割单元**，来满足自己情况。
