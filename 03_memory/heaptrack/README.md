# heaptrack
## 作用
追踪程序堆分配行为并生成可视化报告，便于定位内存热点。

## 安装命令
```bash
sudo apt update && sudo apt install -y heaptrack
```

## 常用用法
```bash
heaptrack ./target/release/my_app
heaptrack_print heaptrack.*.gz
heaptrack_gui heaptrack.*.gz
```

## 适用场景
适合分析“内存占用不断增长”或“分配过于频繁”这类性能问题。
