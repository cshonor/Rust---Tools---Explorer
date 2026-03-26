# pprof-rs
## 作用
为 Rust 程序集成 pprof 采样能力，生成可分析的性能剖析报告。

## 安装命令
```bash
cargo install cargo-pprof
cargo add pprof
```

## 常用用法
```bash
cargo pprof --release
cargo pprof --release --bench my_bench
cargo pprof --release --bin my_app
```

## 适用场景
适合需要在 Rust 项目中内置性能剖析能力，并和基准测试联动分析时使用。
