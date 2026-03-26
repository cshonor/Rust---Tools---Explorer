# criterion
## 作用
提供统计学可靠的 Rust 基准测试框架，结果更稳定、可比较。

## 安装命令
```bash
cargo add criterion --dev
```

## 常用用法
```bash
cargo bench
cargo bench --bench criterion_bench
cargo bench -- --save-baseline main
```

## 适用场景
适合函数级性能优化、版本间性能回归对比与持续基准监控。
