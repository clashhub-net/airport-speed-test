# Airport Speed Test Tools

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> Node latency test, speed comparison, airport evaluation tools

---

## Latency Test

```bash
# Ping test
ping -c 10 server_ip

# TCP test
curl -o /dev/null -s -w "Time: %{time_total}s\n" https://domain
```

## Speed Test

```bash
# Using speedtest-cli
pip install speedtest-cli
speedtest-cli
```

## Metrics

| Metric | Excellent | Good | Normal |
|--------|-----------|------|--------|
| Latency | <100ms | 100-200ms | >200ms |
| Speed | >100Mbps | 50-100Mbps | <50Mbps |
| Packet Loss | <1% | 1-3% | >3% |

---

## Recommended Airports

| Airport | Latency | Speed | Price | Link |
|---------|---------|-------|-------|------|
| ClashVIP | 35-80ms | 150Mbps+ | $2.5/mo | [Website](https://clashvip.net) |
| ClashHub | 28-70ms | 200Mbps+ | $3.5/mo | [Website](https://clashhub.net) |

---

MIT License - 2026

---

> For more VPS & Clash tools, check out [Awesome VPS & Clash Tools](https://github.com/CG-spring/awesome-vps-clash-tools)
