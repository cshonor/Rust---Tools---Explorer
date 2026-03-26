# rust-lldb
## 作用
使用 LLDB 调试 Rust 程序，适合 macOS/Linux 的交互式调试。

## 安装命令
```bash
rustup toolchain install stable
```

## 常用用法
```bash
rust-lldb target/debug/my_app
breakpoint set --name main
run
```

## 适用场景
适合在 LLDB 生态环境中做断点调试、栈回溯和问题复现分析。
