## Example

### 一个简单的游戏示例
https://github.com/sniper00/BallGame

### 服务使用示例

- `moon -f service_hello_world.lua`

### Socket Example
启动了`2字节大端表示长度的`协议和`websocket`协议的服务端，并且带有一个采用`协程socket`编写的客户端。运行：
- 运行服务器`./moon -r 1`
- 输入`hello world`
- websocket： websocket_client.html

### Redis Client Example
`协程socket`编写的redis client, 默认连接 127.0.0.1 6379
- `./moon -r 2`

### Service Send/Call Message
服务间发送消息示例
- `./moon -r 3` send
- `./moon -r 4` call示例

### Cluster Example
进程间发送消息示例
- `./moon -r 5`
- `./moon -r 6`

### Mysql API Example
- `./moon -r 7`

### 测试用例
- `./moon -r 8`

### 协程socket性能测试
`协程socket`编写的多线程服务端，采用`redis-benchmark`测试性能
- `./moon -r 9`

### Socket性能测试
`2字节大端表示长度的`协议的网络性能测试
- `./moon -r 10`

### 动态创建服务
- `./moon -r 11`