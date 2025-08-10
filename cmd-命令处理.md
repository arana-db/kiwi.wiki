# CMD 命令处理（以源码为准）

## 已注册命令

- 单命令：
  - set（写）
  - get（读）
- 组命令：
  - client（通过 group_client 构造）

注册位置与方式（概念摘录）：
````rust
register_cmd!(cmd_table, crate::set::SetCmd, crate::get::GetCmd);
register_group_cmd!(cmd_table, crate::group_client::new_client_group_cmd);
````

请勿在文档中罗列未在源码实现或注册的其他 Redis 命令。

---

## 命令生命周期（从解析到回复）

- 解析：Net 层用 RESP2 解析出 Array，元素 0 为命令名，其余为参数（argv）
- 查表：命令名转为小写后在 CmdTable 中查找对应实现
- 执行：调用 Cmd::execute → do_initial → do_cmd
- 产出：命令在 client.reply_mut() 中写入一个 RespData，随后经编码写回

关键接口定义（节选）：
````rust
pub trait Cmd {
    fn do_initial(&self, client: &mut Client) -> bool;
    fn do_cmd(&self, client: &mut Client, storage: Arc<Storage>);
    fn execute(&self, client: &mut Client, storage: Arc<Storage>) { /* ... */ }
}
````

## 参数规则与 arity

- 正数 arity：表示参数个数必须“正好等于”该数（含命令名）
- 负数 arity：表示“至少需要”若干参数（例如 -2 表示至少 2 个）

示例（节选）：
- GET 需要 2 个参数（GET key）
````rust
CmdMeta { name: "get".into(), arity: 2, flags: CmdFlags::READONLY, .. }
````
- SET 需要 3 个参数（SET key value）
````rust
CmdMeta { name: "set".into(), arity: 3, flags: CmdFlags::WRITE, .. }
````
- 组命令 client 至少 2 个参数（client subcmd ...）
````rust
let mut client_cmd = BaseCmdGroup::new("client".into(), -2, CmdFlags::ADMIN, AclCategory::ADMIN);
````

## 命令标志（常用）

- READONLY：不修改数据集（例如 GET）
- WRITE：会修改数据集（例如 SET）
- ADMIN：管理类命令（例如 client 组）

标志来自 bitflags 定义（节选）：
````rust
bitflags! { pub struct CmdFlags: u32 { const WRITE = 1<<0; const READONLY = 1<<1; const ADMIN = 1<<3; /* ... */ } }
````

## 现有命令的行为（与 RESP 对应）

- SET key value → 返回 SimpleString "OK"
````rust
*client.reply_mut() = RespData::SimpleString("OK".to_string().into());
````

- GET key → 存在时返回 BulkString(value)，不存在返回 Null BulkString
````rust
Ok(value) => RespData::BulkString(Some(value.into()));
Err(KeyNotFound{..}) => RespData::BulkString(None);
````

- client getname / client setname name
  - getname → 返回当前连接名（BulkString）
  - setname → 成功返回 SimpleString "OK"
````rust
*client.reply_mut() = RespData::BulkString(Some(name.into()));
*client.reply_mut() = RespData::SimpleString("OK".to_string().into());
````

## 常见错误与表现

- 参数数量错误（arity 不匹配）
  - 组命令缺少子命令时：
````rust
RespData::Error("ERR wrong number of arguments for command".into());
````
  - 个别命令自行返回的通用提示：
````rust
RespData::Error("ERR wrong number of arguments".to_string().into());
````

- 未知命令或未知子命令：
````rust
let err_msg = format!("ERR unknown command '{} {}'", self.name(), sub_cmd_name);
````

## 交互示例（以 redis-cli 为准）

- 基本读写：
```
SET k v          → OK
GET k            → "v"
GET not_exists   → (nil)
```

- 连接名：
```
CLIENT SETNAME worker-1  → OK
CLIENT GETNAME           → "worker-1"
```

- 错误示例：
```
GET            → (error) ERR wrong number of arguments for command
CLIENT FOO     → (error) ERR unknown command 'client foo'
```
