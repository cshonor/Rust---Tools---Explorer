# rust-gdb
## 作用
使用 GDB 调试 Rust 程序，支持断点、单步和变量查看。

## 安装命令
```bash
rustup toolchain install stable
```

## 常用用法
```bash
rust-gdb target/debug/my_app
break main
run
```

## 适用场景
适合排查崩溃、逻辑错误或需要精确跟踪某段代码执行路径的情况。
