# samply
## 作用
跨平台采样分析工具，能把 Rust 程序性能数据可视化查看。

## 安装命令
```bash
cargo install samply
```

## 常用用法
```bash
samply record ./target/release/my_app
samply record -- cargo run --release
samply record -- cargo test --release
```

## 适用场景
适合本地开发时快速录制并分析性能，不想手动处理复杂采样文件时尤其方便。
