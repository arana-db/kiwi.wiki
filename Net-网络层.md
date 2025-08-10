# Net 网络层（以源码为准）

## 总览（新手必读）

- 入口：ServerFactory 根据协议创建服务器（"tcp"/"unix"）
- TCP：默认监听 127.0.0.1:9221
- Unix：仅在 Unix 平台可运行（cfg(unix)）
- 协议：请求与响应均使用 RESP2

## 数据流与职责边界

- Server（server/main.rs）决定协议与入口地址，调用 ServerFactory 构建具体服务器
- Net::TcpServer/UnixServer 管理监听与连接生命周期，并在每个连接上驱动 process_connection
- Client 抽象读/写，屏蔽底层 TcpStream/UnixStream 差异（通过 StreamTrait）
- RESP 子系统负责解析请求、编码响应（RespParse/RespEncoder）
- CMD 子系统完成命令查表与执行
- Storage 处理真实的数据读写

## 请求处理流程（逐步拆解）

1) 监听与接入（以 TCP 为例）
````rust
let listener = TcpListener::bind(&self.addr).await?;
info!("Listening on TCP: {}", self.addr);
let (socket, _) = listener.accept().await?;
````

2) 包装为 Client
````rust
let s = TcpStreamWrapper::new(socket);
let mut client = Client::new(Box::new(s));
````

3) 并发模型（每连接一个任务）
````rust
tokio::spawn(async move {
    process_connection(&mut client, storage, cmd_table).await.unwrap();
});
````

4) 读循环与 RESP2 解析
````rust
let mut buf = vec![0; 1024];
let mut resp_parser = resp::RespParse::new(resp::RespVersion::RESP2);
match resp_parser.parse(Bytes::copy_from_slice(&buf[..n])) { /* ... */ }
````
- 默认缓冲区大小为 1024 字节，解析器会在数据不足时返回 Incomplete，继续累积

5) 构造命令上下文并调度
````rust
if let RespData::Array(Some(params)) = data {
    if let RespData::BulkString(Some(cmd_name)) = &params[0] {
        client.set_cmd_name(cmd_name.as_ref());
    }
    let argv = params.iter().map(|p| /* BulkString → Vec<u8> */).collect::<Vec<Vec<u8>>>();
    client.set_argv(&argv);
    handle_command(client, storage.clone(), cmd_table.clone()).await;
}
````

6) 编码与回写
````rust
let response = client.take_reply();
let mut encoder = RespEncoder::new(RespVersion::RESP2);
encoder.encode_resp_data(&response);
client.write(encoder.get_response().as_ref()).await?;
````

## 错误处理与日志

- 读取/写入错误：记录 Read error/Write error，并结束当前连接
- 协议错误：RespParse 返回 Error 时，记录 Protocol error，并以无效数据错误结束
- 未知命令：在 handle_command 中返回 ERR unknown command `cmd`
````rust
let err_msg = format!("ERR unknown command `{cmd_name}`");
*client.reply_mut() = RespData::Error(err_msg.into());
````

## 与其他模块的契约

- Client：提供 read/write、argv/cmd_name 的存取、reply 的设置/提取
- CMD：依据小写命令名在 CmdTable 查找，执行后写入 reply
- Storage：对外暴露 set/get 等简化接口，供命令实现调用
- RESP：确保网络层与命令层之间用统一的数据结构传递（RespData）

## 常见排错

- unknown command：命令未注册或大小写不一致；检查 src/cmd/src/table.rs
- 请求无回包：查看日志是否有 Protocol error / Read/Write error
- 大报文或分片：解析器 Incomplete 属正常现象，后续读取会继续拼接

更多细节请参考 Server、CMD、Storage 各模块文档。
