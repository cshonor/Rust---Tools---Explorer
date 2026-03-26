# perf
## 作用
Linux 原生性能分析工具，可采集 CPU 事件并定位性能瓶颈。

## 安装命令
```bash
sudo apt update && sudo apt install -y linux-tools-common linux-tools-generic linux-tools-$(uname -r)
```

## 常用用法
```bash
perf stat ./target/release/my_app
perf record -g ./target/release/my_app
perf report
```

## 适用场景
适合在线上或接近生产环境的 Linux 主机上做低开销性能采样与对比。
