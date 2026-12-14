<p align="center">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL%20v3-blue.svg" alt="license" /></a>
</p>

## Network Quality Check Script - [网络质量体检脚本 (CN)](README.md)

This repository is an **AGPL-3.0** fork maintained at [ningyvu/NetQuality](https://github.com/ningyvu/NetQuality), based on `xykt/NetQuality` (AGPL-3.0 release). Key changes:
- Replaced the domestic speedtest module with [ningyvu/TcpQuality](https://github.com/ningyvu/TcpQuality) single-thread nodes (IPv4 & IPv6 with unified live progress display).
- Removed sponsor banners, upstream report uploads, and terminal screen-clearing calls.
- Updated global `iperf3` servers (Leaseweb dual-stack for New York and dual-stack Ecuador for South America).
- Improved `NextTrace` concurrency, retry validation (compatible with `NextTrace v1.7.7`), and `AS58453` (CMI) / provincial-hop classification to reduce `NoData` results.

**Supported OS/Platform: Ubuntu | Debian | Linux Mint | Fedora | Red Hat Enterprise Linux (RHEL) | CentOS | Arch Linux | Manjaro | Alpine Linux | AlmaLinux | Rocky Linux | macOS | Anolis OS | Alibaba Cloud Linux | SUSE Linux | openSUSE | Void Linux**

- Bilingual support (English / Chinese) with IPv4 / IPv6 dual-stack queries
- Seven modules: BGP info, local policy, connectivity, three-network TCP large-packet latency, return routing, domestic speedtest, and international interconnection
- Base BGP data from *BGP.TOOLS* and *BGP.HE.NET*
- China Mainland 31-province latency across China Telecom, China Unicom, and China Mobile
- Domestic single-thread speedtests powered by [TcpQuality](https://github.com/ningyvu/TcpQuality)
- Full return route traces powered by *NextTrace*
- Global dual-stack speed and latency tests across five continents
- Supports latency mode, low-data mode, full route mode, section skipping, and JSON export

## Usage

##### Default Dual-Stack Check (English):
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -E
```

##### IPv4-Only / IPv6-Only Check:
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -E4
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -E6
```

##### Latency Mode / Low-Data Mode:
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -EP
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -EL
```

##### Full Route Mode (Beijing / Shanghai / Guangdong by default, or specify a province):
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -E -R
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -E -R GX
```

##### Skip Sections / Select Language:
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -E -S 1234567
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -l cn|en
```

##### JSON Output ([Example Output](res/output.json)) and File Export:
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -Ej
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -E -o /path/to/file.ansi
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -E -o /path/to/file.json
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -E -o /path/to/file.txt
```

##### Other Options:
- `-n`: Skip OS and dependency checks
- `-y`: Auto-install dependencies
- `-f`: Display full IP addresses
- `-h`: Show help

## Acknowledgments & License

- Licensed under **AGPL-3.0**, forked from [xykt/NetQuality](https://github.com/xykt/NetQuality) (AGPL-3.0 release).
- Thanks to the [NextTrace](https://github.com/nxtrace/NTrace-core) team for the return-route tracing tool and API.
- Thanks to [TcpQuality](https://github.com/ningyvu/TcpQuality) for the domestic single-thread speedtest nodes.
- Thanks to [GlobalSign@Nodeseek](https://www.nodeseek.com/space/5813#/general), [Sherlock@Nodeseek](https://www.nodeseek.com/space/13352#/general), [酒神@Nodeseek](https://www.nodeseek.com/space/9#/general), and community contributors for feedback on the original script.
