# miri
## 作用
在解释执行层面检查 Rust 未定义行为，如非法别名和越界访问。

## 安装命令
```bash
rustup +nightly component add miri
```

## 常用用法
```bash
cargo +nightly miri setup
cargo +nightly miri run
cargo +nightly miri test
```

## 适用场景
适合在开发早期发现潜在 UB（未定义行为）与不安全代码问题。
