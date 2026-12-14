<p align="center">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL%20v3-blue.svg" alt="license" /></a>
</p>

## 网络质量体检脚本 - [Network Quality Check Script (EN)](README_EN.md)

本仓库基于 `xykt/NetQuality` 的 **AGPL-3.0** 版本分叉维护（[ningyvu/NetQuality](https://github.com/ningyvu/NetQuality)），主要改动：
- 国内测速模块替换为 [ningyvu/TcpQuality](https://github.com/ningyvu/TcpQuality) 三网单线程测速节点（支持 IPv4 / IPv6 与实时进度条）。
- 移除赞助商横幅、第三方报告上传及清屏逻辑。
- 更新全球 `iperf3` 国际互连节点（纽约切换至 Leaseweb 双栈，南美切换至厄瓜多尔双栈）。
- 优化 `NextTrace` 回程检测并发与重试逻辑（兼容 `NextTrace v1.7.7`），修复 `AS58453`（CMI）及省网隐跳归类误报 `NoData` 的问题。

**支持 OS/Platform：Ubuntu | Debian | Linux Mint | Fedora | Red Hat Enterprise Linux (RHEL) | CentOS | Arch Linux | Manjaro | Alpine Linux | AlmaLinux | Rocky Linux | macOS | Anolis OS | Alibaba Cloud Linux | SUSE Linux | openSUSE | Void Linux**

- 中英文双语言支持，支持 IPv4 / IPv6 双栈查询
- BGP 信息、本地策略、接入信息、三网 TCP 大包延迟、三网回程路由、国内测速、国际互连七大模块
- 基础数据源自 *BGP.TOOLS* 及 *BGP.HE.NET* 数据库
- 中国大陆 31 个省/市/自治区电信/联通/移动三网回程延迟
- 基于 [TcpQuality](https://github.com/ningyvu/TcpQuality) 节点的国内三网单线程测速
- 基于 *NextTrace* 的三网回程完整路由展示
- 全球五大洲双栈网速及延迟测试
- 支持延迟模式、低数据模式、完整路由模式、跳过任意章节与 JSON 导出

## 使用方法

##### 默认双栈检测：
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh)
```

##### 只检测 IPv4 / IPv6：
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -4
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -6
```

##### 延迟模式 / 低数据模式：
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -P
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -L
```

##### 完整路由模式（TCP 大包，默认北京/上海/广东，也可指定任意省份）：
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -R
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -R 广西
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -R GX
```

##### 跳过任意章节 / 切换语言：
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -S 1234567
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -l cn|en
```

##### JSON 输出（[输出示例](res/output.json)）与导出报告文件：
```bash
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -j
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -o /path/to/file.ansi
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -o /path/to/file.json
bash <(curl -sL https://github.com/ningyvu/NetQuality/raw/main/net.sh) -o /path/to/file.txt
```

##### 其他常用参数：
- `-n`：跳过系统检测及依赖安装
- `-y`：自动安装依赖
- `-f`：报告展示完整 IP 地址
- `-h`：查看完整帮助信息

## 致谢与协议

- 本项目遵循 **AGPL-3.0** 协议开源，源自 [xykt/NetQuality](https://github.com/xykt/NetQuality)（AGPL-3.0 版本）。
- 感谢 [NextTrace](https://github.com/nxtrace/NTrace-core) 项目组提供的三网回程路由追踪工具与 API。
- 感谢 [TcpQuality](https://github.com/ningyvu/TcpQuality) 提供的国内三网单线程测速节点。
- 感谢 [GlobalSign@Nodeseek](https://www.nodeseek.com/space/5813#/general)、[福尔摩斯@Nodeseek](https://www.nodeseek.com/space/13352#/general)、[酒神@Nodeseek](https://www.nodeseek.com/space/9#/general) 等社区贡献者对原版脚本的支持与建议。
