# cargo-flamegraph
## 作用
用火焰图快速定位 Rust 程序的 CPU 热点函数。

## 安装命令
```bash
cargo install flamegraph
```

## 常用用法
```bash
cargo flamegraph
cargo flamegraph --bin my_app
cargo flamegraph --example demo
```

## 适用场景
当程序“跑得慢但不知道慢在哪”时，用它直观看到最耗时的调用栈。
