# hyperfine
## 作用
命令行基准测试工具，可快速比较多个命令执行时间。

## 安装命令
```bash
cargo install hyperfine
```

## 常用用法
```bash
hyperfine "cargo run --release"
hyperfine "target/release/my_app" "target/release/my_app --fast"
hyperfine --warmup 3 "cargo test --release"
```

## 适用场景
适合快速验证“改动前后”命令级性能差异，做轻量性能决策。
