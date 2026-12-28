# NekoTerminyaWifi-TUI 猫猫终端无线网小工具

作者：**平成猫又**  
协议：**MITNC-1.0（MIT + NO CLAUDE License）**，谁都可以用，但是***拒绝Claude小姐使用这里的任何代码***。

Linux 终端里的交互式 WiFi 管理 TUI。静态单二进制，自动探测系统正在使用的
NetworkManager（`nmcli`）、`netplan` 或 `ifupdown`，把扫描、连接、断开、忘记、
隐藏网络、IPv4 DHCP / 静态 IP 做成键盘操作。

![输入图片说明](doc/main01.png)

## 功能

- **自动探测后端**：`nmcli`、`netplan`、`ifupdown`，诊断页显示每个候选的判定依据，
  可用 `--backend` 强制指定。
- **扫描与连接**：显示 SSID、信号、安全类型、连接/保存状态；支持开放网络、WPA/WPA2、
  WPA3（nmcli 后端使用 SAE，尽力支持）、隐藏网络。
- **IPv4 只有 IPv4**：DHCP 或静态 IP。静态 IP 在连接时就能设定，也可以在连接后通过
  `s` 键直接修改；字段为 IP 地址（CIDR）、网关（可空）、DNS（可空，逗号/空格分隔）。
- **自动备份**：所有配置改写前自动快照到可执行文件旁的 `backup/` 子目录，创建失败就
  不写入。netplan/ifupdown 应用失败时自动回滚；备份也可供手动回滚。
- **六种界面语言**：中文、日本語、English、ไทย、Русский、فارسی。运行时随时切换，
  `--lang` 可覆盖，选择持久化。
- **三架构静态产物**：Linux arm64、amd64、riscv64，均为 musl 静态 ELF。
- **无运行时依赖**：不依赖 Python / Node / ncurses / 动态库。运行时仍会调用系统自带的
  `nmcli`、`netplan`、`ifup`/`ifdown`、`iw`、`ip`、`rfkill` 等网络命令（这就是它的工作方式）。

## 构建平台

| 项目   | Linux    |
| ------ | -------- |
| AMD64  | Yes      |
| ARM64  | Yes      |
| RISC-V | Yes      |
| i386   | 暂时淘汰 |


## 后端探测

优先级从高到低，先命中的可用后端胜出：

| 优先 | 后端           | 判定条件                                                  | 实际使用             |
| ----:| -------------- | --------------------------------------------------------- | -------------------- |
| 1    | NetworkManager | `nmcli` 存在且 `nmcli -t -f RUNNING general` 为 `running` | `nmcli`              |
| 2    | netplan        | `netplan` 存在且 `/etc/netplan/*.yaml` 存在               | `netplan` + `iw`     |
| 3    | ifupdown       | `ifup` 存在且 `/etc/network/interfaces` 存在              | `ifup/ifdown` + `iw` |

`--backend nmcli|netplan|ifupdown` 可强制选择。无法使用时，诊断页会给出候选及证据。

## 运行

```sh
sudo ./dist/nekoterminya-wifi-tui-linux-arm64
```

按你的架构替换文件名：`linux-arm64`、`linux-amd64`、`linux-riscv64`。
普通用户也可以运行，只读浏览/扫描；修改类操作会提示需要 root。
TUI 至少需要 80×12 的终端；更小的窗口会显示“终端窗口太小”。

非交互命令：

```sh
./dist/nekoterminya-wifi-tui-linux-arm64 --detect
./dist/nekoterminya-wifi-tui-linux-arm64 --list
./dist/nekoterminya-wifi-tui-linux-arm64 --backend netplan --detect
./dist/nekoterminya-wifi-tui-linux-arm64 --lang ja
./dist/nekoterminya-wifi-tui-linux-arm64 --version
./dist/nekoterminya-wifi-tui-linux-arm64 --help
```

## 按键

| 键                               | 动作                                             |
| -------------------------------- | ------------------------------------------------ |
| `↑↓` / `j k` / PgUp PgDn / `g G` | 选择网络                                         |
| `Enter`                          | 连接所选网络（弹出密码和 IP 设置表单）           |
| `s`                              | 直接修改所选/当前网络的 IPv4 分配（DHCP ↔ 静态） |
| `d`                              | 断开当前 WiFi                                    |
| `x`                              | 忘记所选网络（删除保存的配置，需确认）           |
| `r` / 空格                       | 重新扫描                                         |
| `h`                              | 手动连接隐藏网络                                 |
| `t`                              | 开启/关闭 WiFi                                   |
| `b`                              | 后端诊断（显示探测依据、网卡、权限、上次备份）   |
| `L`                              | 切换语言                                         |
| `i`                              | 网卡详情                                         |
| `a`                              | 关于（版本、作者、协议）                         |
| `?`                              | 帮助                                             |
| `q`                              | 退出                                             |

表单中：`Tab` / `↑↓` 移动焦点，`Space` / `←→` 切换 DHCP/静态，`Enter` 确认，
`Esc` 取消；密码输入不回显。界面支持中文、日文、英文、泰文、俄文、波斯语。

## 语言

支持 `中文`、`日本語`、`English`、`ไทย`、`Русский`、`فارسی` 六种界面语言：

- 运行中按 `L` 打开语言菜单，选择后立即生效并持久化；
- 命令行 `--lang zh|ja|en|th|ru|fa` 可临时覆盖；
- 首次运行按 `LC_ALL` / `LANG` 自动匹配，匹配不到时使用英文；
- 语言偏好保存在 `$XDG_CONFIG_HOME/nekoterminya-wifi-tui/config`（未设置时为
  `~/.config/nekoterminya-wifi-tui/config`）；用 `sudo` 运行时按 `SUDO_USER` 查找
  真实用户的主目录。

波斯语（RTL）和泰文的字形连接/双向重排由终端模拟器决定，程序只保证输出逻辑顺序的
UTF-8 文本和正确的显示宽度计算。

## 备份与手动回滚

每次写入前，工具会把相关配置整目录快照到：

```text
<可执行文件所在目录>/backup/<UTC 时间戳>/
```

快照内按原始绝对路径存放，例如
`backup/20261228-050000Z/etc/netplan/orangepi-default.yaml`，并附带
`manifest.txt`（记录时间、后端、动作、每个 `source=` 及其 `present=`）。
目录权限为 0700，文件权限为 0600；备份里可能包含 WiFi 密码，请妥善保管。
备份不会自动删除。

手动回滚前先看 `manifest.txt`。以下示例中 `<stamp>` 换成实际时间戳目录。

**NetworkManager**

```sh
cd <程序目录>/backup/<stamp>
sudo rm -rf /etc/NetworkManager/system-connections
sudo cp -a etc/NetworkManager/system-connections /etc/NetworkManager/
sudo nmcli connection reload
```

**netplan**

```sh
cd <程序目录>/backup/<stamp>
sudo rm -rf /etc/netplan
sudo cp -a etc/netplan /etc/netplan
sudo netplan generate && sudo netplan apply
```

**ifupdown**

```sh
cd <程序目录>/backup/<stamp>
sudo cp -a etc/network/interfaces /etc/network/interfaces
sudo rm -rf /etc/network/interfaces.d
sudo cp -a etc/network/interfaces.d /etc/network/interfaces.d
sudo ifdown --force wlan0; sudo ifup wlan0
```

如果 `manifest.txt` 标记某个 `source` 为 `present=false`，说明操作前它并不存在；此时
回滚应当删除当前对应配置，而不是复制。工具在 netplan/ifupdown 的 `generate`、`apply`、
`ifup` 失败时会自动执行回滚；NetworkManager 新建 profile 激活失败时会删除新建项。

## 配置写入细节

- **NetworkManager**：按 SSID 查找已有 WiFi profile；没有则创建，有则修改，再激活。
  IP 通过 `ipv4.method`、`ipv4.addresses`、`ipv4.gateway`、`ipv4.dns` 设置；静态 IP 使用
  `manual`，DHCP 使用 `auto`。修改前备份
  `/etc/NetworkManager/system-connections`。
- **netplan**：连接时先备份 `/etc/netplan`，删除该网卡已有的
  `wifis.<iface>`（`netplan set wifis.<iface>=NULL`），再写
  `/etc/netplan/90-wifi-tui-<iface>.yaml`，执行 `netplan generate` +
  `netplan apply`。静态 IP 使用 `addresses`、`routes`（`to: default`）、
  `nameservers`；修改已有连接 IP 时用 `netplan set` 保留原 SSID/密码。
- **ifupdown**：备份 `/etc/network/interfaces` 与 `/etc/network/interfaces.d/`。
  已有 `iface` stanza 则原地重写（保留除 IP 和 wpa 之外的自定义选项），否则写入
  `interfaces.d/wifi-tui-<iface>`（或追加到主文件），然后 `ifdown --force` + `ifup`。

## 构建

需要 Rust stable 

## 已知限制

- **仅 IPv4**；不做 IPv6 配置。
- **不处理 WEP 与 802.1X 企业认证**；WPA3 仅在 nmcli 后端尽力通过 `sae` 支持。
- 密码会作为参数传给 `nmcli`，短时间内可能出现在进程列表；netplan/ifupdown 按设计
  会把密码写入配置文件。工具写入的配置文件权限设为 0600，备份为 0700/0600，
  但无法阻止 root 读取。
- ifupdown 的 `dns-nameservers` 依赖系统里的 resolvconf/resolved 集成；极简系统上
  可能不生效。
- 波斯语是 RTL，泰文有组合字符：程序按逻辑顺序输出 UTF-8 文本，最终连写/双向重排
  取决于终端模拟器（VTE 系、Konsole、mlterm 通常较好，纯 xterm 可能显示异常）。
- netplan 连接时会把该网卡已有配置替换为工具生成的片段（已先完整备份）；需要保留的
  其他自定义选项请先检查备份或改用 `s` 修改 IP。
- `netplan`/`ifupdown` 扫描需要 root；`nmcli` 扫描在普通用户下通常可用。
- 备份目录紧邻可执行文件，因此请从可写目录运行二进制；备份创建失败时不会执行写入。

## 协议

本项目遵循 **MITNC-1.0（MIT + NO CLAUDE License）**：

* 基础 MIT 条款之外附加限制——本猫拒绝 Claude 小姐使用本项目的任何代码。

* MITNC-1.0 是基于 MIT 修改的协议。
