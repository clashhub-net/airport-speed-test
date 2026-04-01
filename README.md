# 机场节点测速与对比工具

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/clashhub-net/airport-speed-test.svg?style=flat-square)](https://github.com/clashhub-net/airport-speed-test/stargazers)

> 机场节点测速与对比工具 - 节点延迟测试、速度对比、机场评测
> 
> 帮助你找到最快的节点和最优机场

**中文** | **[English](README_EN.md)**

---

## 目录

- [节点测速工具](#节点测速工具)
- [延迟测试方法](#延迟测试方法)
- [速度测试脚本](#速度测试脚本)
- [机场对比指标](#机场对比指标)
- [测速结果分析](#测速结果分析)

---

## 节点测速工具

### Clash 内置测速

```yaml
# 在 Clash 配置中添加测速 URL
proxy-groups:
  - name: "Auto"
    type: url-test
    proxies:
      - 节点1
      - 节点2
    url: 'http://www.gstatic.com/generate_204'
    interval: 300
```

### 命令行测速

```bash
# ping 测试延迟
ping -c 10 节点域名

# curl 测试连接时间
curl -o /dev/null -s -w "time_connect: %{time_connect}\ntime_total: %{time_total}\n" 节点域名

# traceroute 查看路由
traceroute 节点域名
```

### 一键测速脚本

```bash
# 多节点延迟测试
for node in node1.com node2.com node3.com; do
  echo "Testing $node:"
  ping -c 3 $node | tail -1
done
```

---

## 延迟测试方法

### ICMP Ping

```bash
# 基础延迟
ping -c 10 服务器IP

# 输出分析
# rtt min/avg/max/mdev = 35.123/38.456/45.678/3.210 ms
```

### TCP Ping

```bash
# 使用 nc 测试 TCP 延迟
time nc -zv 服务器IP 端口

# 使用 curl 测试
curl -o /dev/null -s -w "Time: %{time_total}s\n" https://服务器域名
```

### 批量延迟测试

```bash
#!/bin/bash
# latency_test.sh

nodes=(
  "香港节点: hk.example.com:443"
  "日本节点: jp.example.com:443"
  "美国节点: us.example.com:443"
)

for node in "${nodes[@]}"; do
  name=$(echo $node | cut -d: -f1)
  host=$(echo $node | cut -d: -f2)
  port=$(echo $node | cut -d: -f3)
  
  start=$(date +%s%N)
  timeout 5 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null
  end=$(date +%s%N)
  
  if [ $? -eq 0 ]; then
    latency=$(( (end - start) / 1000000 ))
    echo "$name: ${latency}ms"
  else
    echo "$name: 超时"
  fi
done
```

---

## 速度测试脚本

### 单节点测速

```bash
# 使用 speedtest-cli
pip install speedtest-cli
speedtest-cli --server 指定服务器ID

# 使用 iperf3
iperf3 -c 服务器IP -t 30 -i 5
```

### 批量节点测速

```bash
#!/bin/bash
# speed_test.sh

# 测试文件 URL
TEST_URL="http://speedtest.tele2.net/10MB.zip"

# 代理节点列表
proxies=(
  "节点1: socks5://127.0.0.1:1080"
  "节点2: socks5://127.0.0.1:1081"
)

for proxy in "${proxies[@]}"; do
  name=$(echo $proxy | cut -d: -f1)
  addr=$(echo $proxy | cut -d: -f2-)
  
  echo "Testing $name..."
  speed=$(curl -x $addr -o /dev/null -s -w "%{speed_download}" $TEST_URL)
  speed_mbps=$(echo "scale=2; $speed / 1024 / 1024 * 8" | bc)
  echo "$name: ${speed_mbps} Mbps"
done
```

---

## 机场对比指标

### 性能指标

| 指标 | 优秀 | 良好 | 一般 |
|------|------|------|------|
| 延迟 | <100ms | 100-200ms | >200ms |
| 下载速度 | >100Mbps | 50-100Mbps | <50Mbps |
| 丢包率 | <1% | 1-3% | >3% |

### 稳定性指标

| 指标 | 说明 | 权重 |
|------|------|------|
| 在线率 | 月度可用性 | 30% |
| 高峰速度 | 晚8-10点速度 | 25% |
| 节点数量 | 可选节点数 | 15% |
| 线路质量 | CN2/4837等 | 20% |
| 解锁能力 | 流媒体解锁 | 10% |

### 价格性价比

| 月费 | 流量 | 性价比评分 |
|------|------|------------|
| ¥15-25 | 100GB | ⭐⭐⭐⭐⭐ |
| ¥30-50 | 200GB | ⭐⭐⭐⭐ |
| ¥50-100 | 500GB | ⭐⭐⭐ |

---

## 测速结果分析

### 如何判断机场质量

| 测速结果 | 分析 | 建议 |
|----------|------|------|
| 延迟稳定 | 线路好 | 推荐 |
| 速度波动大 | 线路一般 | 谨慎 |
| 高峰期慢 | 带宽不足 | 不推荐 |
| 经常掉线 | 不稳定 | 避免 |

### 测速数据记录

```bash
# 自动记录测速结果
echo "$(date): 节点1 - $(ping -c 3 node1.com | tail -1)" >> speed_log.txt
```

---

## 推荐机场

| 机场 | 延迟 | 速度 | 价格 | 链接 |
|------|------|------|------|------|
| **ClashVIP** | 35-80ms | 150Mbps+ | ¥15/月起 | [官网](https://clashvip.net) |
| **ClashHub** | 28-70ms | 200Mbps+ | ¥20/月起 | [官网](https://clashhub.net) |
| **CFW官方** | 40-90ms | 120Mbps+ | ¥25/月起 | [官网](https://clash-for-windows.net) |

---

## License

MIT License - 2026

<p align="center">
  <a href="https://clashvip.net">ClashVIP</a> |
  <a href="https://clashhub.net">ClashHub</a> |
  <a href="https://nav.clashvip.net">机场导航</a>
</p>

---

> 更多 VPS & Clash 工具，请查看 [Awesome VPS & Clash Tools](https://github.com/CG-spring/awesome-vps-clash-tools) 精选合集
