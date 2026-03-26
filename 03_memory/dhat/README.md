# dhat
## 作用
分析堆内存分配热点，帮助找出“分配过多/生命周期过长”的代码。

## 安装命令
```bash
cargo add dhat --features alloc
```

## 常用用法
```bash
valgrind --tool=dhat ./target/debug/my_app
valgrind --tool=dhat --num-callers=20 ./target/debug/my_app
xdg-open dhat.out.*
```

## 适用场景
适合优化内存占用与分配频率，定位高成本堆分配路径。
