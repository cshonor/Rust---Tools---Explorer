# cargo-bench
## 作用
使用 Cargo 内置基准测试入口，快速对函数性能做对比测试。

## 安装命令
```bash
rustup toolchain install stable
```

## 常用用法
```bash
cargo bench
cargo bench --bench my_bench
cargo bench -- --nocapture
```

## 适用场景
适合在项目内快速建立基础性能回归检测流程。
