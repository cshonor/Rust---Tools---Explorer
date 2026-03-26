# tokio-console
## 作用
实时观察 Tokio 任务、资源和调度状态，定位异步阻塞与卡顿。

## 安装命令
```bash
cargo install tokio-console
```

## 常用用法
```bash
RUSTFLAGS="--cfg tokio_unstable" cargo run
tokio-console
RUST_LOG=info cargo run
```

## 适用场景
适合排查异步任务不执行、延迟高、任务堆积等 Tokio 运行时问题。
