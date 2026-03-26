# valgrind-memcheck
## 作用
检查内存泄漏、越界访问、未初始化读取等典型内存错误。

## 安装命令
```bash
sudo apt update && sudo apt install -y valgrind
```

## 常用用法
```bash
valgrind --tool=memcheck ./target/debug/my_app
valgrind --leak-check=full ./target/debug/my_app
valgrind --track-origins=yes ./target/debug/my_app
```

## 适用场景
适合怀疑存在内存错误或泄漏，需要高可信度定位问题来源时。
