# tracing
## 作用
为 Rust 程序提供结构化日志与 span 追踪，清晰还原异步调用链路。

## 安装命令
```bash
cargo add tracing tracing-subscriber
```

## 常用用法
```bash
RUST_LOG=info cargo run
RUST_LOG=debug cargo test
RUST_LOG=my_app=trace cargo run
```

## 适用场景
适合排查异步流程复杂、日志难串联、需要请求级追踪的系统。
