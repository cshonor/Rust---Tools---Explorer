# rr
## 作用
可记录并重放程序执行过程，让“偶现 bug”能稳定复现调试。

## 安装命令
```bash
sudo apt update && sudo apt install -y rr
```

## 常用用法
```bash
rr record ./target/debug/my_app
rr replay
rr ps
```

## 适用场景
适合排查时序相关、偶发崩溃或难以复现的并发问题。
