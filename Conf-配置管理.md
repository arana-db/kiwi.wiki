# Conf 配置管理（以源码为准）

## 字段与校验

- port: u16，范围 1024..=65535（默认 8080）
- timeout: u32，范围 1..=1000（默认 50）
- log_dir: String（默认 /data/kiwi_rs/logs）
- memory: u64，自定义反序列化（支持单位），默认 1GB
- redis_compatible_mode: bool，yes/no 反序列化（默认 false）

## 加载

- 从 INI 文本加载，随后调用 validator 校验。
