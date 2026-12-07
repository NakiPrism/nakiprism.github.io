---
title: "重庆邮电大学校园网单线多拨"
published: 2026-12-08
description: "红米 AC2100 刷 OpenWrt 25.12.6 校园网单线多拨 + 防检测 + 去广告完整教程（重庆邮电大学校园网实测）"
---

本文记录在**重庆邮电大学（CQUPT）**校园网环境下，利用**已刷入 Breed 的红米 AC2100**，刷入官方正式版 **OpenWrt 25.12.6** 实现单线多拨叠加网速（单账号 2 设备 50Mbps × 2 = 100Mbps，实测 3 拨可达 142Mbps+），并一步到位配置 **TTL 防检测、全屋轻量去广告（AdBlock-Fast）** 的全流程。

---

## 为什么选择官方 OpenWrt 25.12.6 而不是旧版第三方防检测（DE）固件？

| 对比项       | 旧版第三方 DE 快照固件（5.4 内核）              | 官方正式版 OpenWrt                                 |
| :----------- | :---------------------------------------------- | :------------------------------------------------- |
| 包管理器     | `opkg`（snapshots 源已失效，很难补装依赖）      | 全新 `apk` 包管理器，官方源与清华镜像源完整可用    |
| 多拨负载均衡 | 常缺失 `xt_statistic` 内核模块，无法 50/50 均分 | 原生完整支持 `mwan3` 真正 50% / 50% 概率均衡       |
| 无线驱动     | 闭源驱动，开机或重启网络容易掉 Wi-Fi            | 开源 `mt76` 驱动，稳定性好，支持网页直接配置       |
| 防检测机制   | 内置防检测但版本老旧                            | 仅需 4 行 `nftables` 规则即可统一修改外发 `TTL=64` |

---

## 1. 在线定制并下载 OpenWrt 固件

1. 打开 [OpenWrt Firmware Selector](https://firmware-selector.openwrt.org/)，右上角版本选择 **`最新正式版`**。
2. 搜索并选择 **`Xiaomi Redmi Router AC2100`**（注意区分四根外置天线的红米 AC2100 与圆柱形的小米 AC2100，硬件规格见 [OpenWrt 官方设备页](https://openwrt.org/toh/xiaomi/xiaomi_redmi_router_ac2100)）。
3. 展开 **自定义已安装的软件包**，在原有软件包列表末尾空格追加以下包名：
   ```text
   kmod-macvlan mwan3 luci-app-mwan3 luci-i18n-mwan3-zh-cn luci-i18n-base-zh-cn curl
   ```
4. 点击 **请求构建**，构建完成后同时下载 **`KERNEL1`**（`...-kernel1.bin`）和 **`ROOTFS0`**（`...-rootfs0.bin`）两个文件。

---

## 2. 在 Breed 中刷入固件

1. 路由器断电，按住机身 `Reset` 键不放再插电，约 10 秒后指示灯闪烁时松开。
2. 电脑用网线连接路由器任意 LAN 口，浏览器打开 `192.168.1.1` 进入 Breed 控制台。
3. 在 **环境变量编辑** 中确认已有 `xiaomi.r3g.bootfw`，值为 `2`（若没有则手动添加并保存）。
4. 进入 **固件更新**：
   - 闪存布局选择 **`R3G_openwrt`**（或小米 R3G 布局）
   - 分别上传刚下载的 `kernel1` 和 `rootfs0` 文件
   - 勾选 **自动重启** 并点击更新
5. 首次开机耗时约 2 分钟，待指示灯稳定后访问 `192.168.1.1`（默认无密码直接登录），按照提示设置路由器登录密码。

---

## 3. 基础初始化：清 SSH 指纹、换清华源与调中文

### 3.1 解决 SSH“主机验证已改变”
如果之前尝试过，重刷系统后，Windows PowerShell 连接 `ssh root@192.168.1.1` 会提示密钥指纹变化，先在电脑端清除旧记录即可：

```powershell
ssh-keygen -R 192.168.1.1
ssh root@192.168.1.1
```

### 3.2 将 `apk` 切换为清华镜像源
在路由器 SSH 终端执行：

```bash
sed -i 's|https://downloads.openwrt.org|https://mirrors.tuna.tsinghua.edu.cn/openwrt|g' /etc/apk/repositories /etc/apk/repositories.d/*.list 2>/dev/null
cat /etc/apk/repositories /etc/apk/repositories.d/*.list 2>/dev/null
```

### 3.3 开启中文后台
如果第 1 步已经打包了 `luci-i18n-base-zh-cn`，在网页端进入 **System → System → Language and Style**，将 Language 设为 **简体中文** 并保存。若刷的是标准固件，等第 4 步连上校园网后执行：

```bash
apk update
apk add luci-i18n-base-zh-cn kmod-macvlan mwan3 luci-app-mwan3 luci-i18n-mwan3-zh-cn
/etc/init.d/rpcd restart
```

---

## 4. 配置单线双拨（避开 AC 认证失败与 DUID 冲突）

实测在重邮校园网环境中，直接使用路由器原厂小米 MAC 容易触发 **AC 认证失败**。将物理 `wan` 口与虚拟网卡 `veth1` 均伪装成常见电脑网卡 MAC（`00:E0:4C:...`），并开启 `sendclientid='hardware'` 即可稳定过审。

在 SSH 终端执行：

```bash
# 1. 登录阶段先停用 mwan3，避免策略路由干扰认证
/etc/init.d/mwan3 stop

# 2. 配置第 1 路（物理 wan 口，跃点 10）
uci set network.wan.metric='10'
uci set network.wan.sendclientid='hardware'
uci set network.wan_dev=device
uci set network.wan_dev.name='wan'
uci set network.wan_dev.macaddr='00:E0:4C:68:12:34'

# 3. 创建第 2 路虚拟网卡 veth1 与接口 vwan2（跃点 20）
uci set network.veth1=device
uci set network.veth1.name='veth1'
uci set network.veth1.ifname='wan'
uci set network.veth1.type='macvlan'
uci set network.veth1.macaddr='00:E0:4C:68:12:35'

uci set network.vwan2=interface
uci set network.vwan2.proto='dhcp'
uci set network.vwan2.device='veth1'
uci set network.vwan2.metric='20'
uci set network.vwan2.sendclientid='hardware'

# 4. 将 vwan2 加入 wan 防火墙区域（开启 NAT 转发，非常关键）
uci add_list firewall.@zone[1].network='vwan2'

uci commit network
uci commit firewall
/etc/init.d/network restart
/etc/init.d/firewall restart
```

> **重要提示**：每当新增 `vwan` 接口加入 `firewall` 后，**必须执行 `/etc/init.d/firewall restart`**，否则路由器本地 `curl` 能通但下级电脑浏览器会打不开认证页。

---

## 5. 错开出口完成双设备认证

重邮校园网同账号允许 2 台设备同时在线，建议第 1 路用电脑登录、第 2 路用手机（或电脑浏览器 `F12` 手机模式）登录，避免同类型终端互踢。

### 5.1 登录第 1 路（`wan`）
此时 `wan` 的跃点（10）小于 `vwan2`（20），默认流量自动走 `wan`。
1. 打开电脑浏览器**无痕窗口**，访问 `http://neverssl.com` 或 `http://192.168.200.2` 登录校园网。
2. 在 SSH 终端验证第 1 路通网：
   ```bash
   ping -I wan -c 2 223.5.5.5
   ```

### 5.2 临时切换出口并登录第 2 路（`vwan2`）
不要关闭 `wan`，改用临时高优先级路由（`metric 5`）将认证流量导向 `veth1`：

```bash
GW2=$(ifstatus vwan2 | jsonfilter -e '@.route[0].nexthop')
ip route add default via ${GW2:-10.16.0.1} dev veth1 metric 5
```

1. 打开电脑无痕窗口，按 **`F12`** 后按 **`Ctrl + Shift + M`** 在上方切换到手机模式（或直接用手机连路由器 Wi-Fi 并关闭移动数据），访问 `http://192.168.200.2` 完成第 2 个名额登录。
2. 验证第 2 路通网，并**务必删除刚才的临时 `metric 5` 路由**：
   ```bash
   ping -I veth1 -c 2 223.5.5.5
   ip route del default via ${GW2:-10.16.0.1} dev veth1 metric 5
   ip route show | grep default
   ```
   确认 `ip route show` 中只剩下 `metric 10` 和 `metric 20` 两条默认路由。

---

## 6. 配置 `mwan3` 真正 50/50 负载均衡与防误判参数

默认 `mwan3` 的 `ping` 超时较短（2 秒），在 Steam 满速下载产生网络拥塞时极易误判某一路离线并将其踢出。将 `timeout` 放宽到 5 秒、`down` 放宽到 6 次即可彻底解决误踢问题。

```bash
cat << 'EOF' > /etc/config/mwan3
config globals 'globals'
	option mmx_mask '0x3F00'

config interface 'wan'
	option enabled '1'
	option family 'ipv4'
	list track_ip '223.5.5.5'
	list track_ip '114.114.114.114'
	option track_method 'ping'
	option reliability '1'
	option count '1'
	option size '56'
	option timeout '5'
	option interval '10'
	option failure_interval '5'
	option recovery_interval '5'
	option down '6'
	option up '2'
	option initial_state 'online'

config interface 'vwan2'
	option enabled '1'
	option family 'ipv4'
	list track_ip '223.5.5.5'
	list track_ip '114.114.114.114'
	option track_method 'ping'
	option reliability '1'
	option count '1'
	option size '56'
	option timeout '5'
	option interval '10'
	option failure_interval '5'
	option recovery_interval '5'
	option down '6'
	option up '2'
	option initial_state 'online'

config member 'wan_m1_w1'
	option interface 'wan'
	option metric '1'
	option weight '1'

config member 'vwan2_m1_w1'
	option interface 'vwan2'
	option metric '1'
	option weight '1'

config policy 'balanced'
	list use_member 'wan_m1_w1'
	list use_member 'vwan2_m1_w1'
	option last_resort 'default'

config rule 'default_rule_v4'
	option dest_ip '0.0.0.0/0'
	option proto 'all'
	option sticky '0'
	option use_policy 'balanced'
EOF

# 开启多核数据包引导，降低高并发下载波动（注意不要开 Flow Offloading）
uci set network.globals.packet_steering='1'
uci commit network
/etc/init.d/network reload

/etc/init.d/mwan3 enable
/etc/init.d/mwan3 restart
sleep 10
mwan3 status | head -n 15
```

当 `balanced:` 下方同时显示 **`wan (50%)`** 和 **`vwan2 (50%)`** 时，使用 Speedtest（多连接模式）或 Steam 下载即可稳定叠加至 ~100Mbps。

> **多账号扩展说明**：若宿舍墙面网口为千兆且未封顶，可按同样方式继续添加 `veth2`/`vwan3`（跃点 `30`）登录同学账号。实测 3 拨在重邮可跑到 **142Mbps**。

---

## 7. 开启 Wi-Fi 与 TTL=64 防检测规则

### 7.1 开启 2.4G / 5G Wi-Fi（避开网页 90 秒回滚坑）
OpenWrt 官方版默认关闭无线。如果连着 Wi-Fi 在网页端改密码，无线重启断开后若 90 秒内未重连确认，系统会自动回滚成旧密码。直接用 SSH 修改最稳妥（请把 `你的密码` 替换成至少 8 位的自定义密码）：

```bash
uci set wireless.radio0.disabled='0'
uci set wireless.radio0.country='CN'
uci set wireless.default_radio0.ssid='Redmi_AC2100_2.4G'
uci set wireless.default_radio0.encryption='psk2'
uci set wireless.default_radio0.key='你的密码'

uci set wireless.radio1.disabled='0'
uci set wireless.radio1.country='CN'
uci set wireless.default_radio1.ssid='Redmi_AC2100_5G'
uci set wireless.default_radio1.encryption='psk2'
uci set wireless.default_radio1.key='你的密码'

uci commit wireless
wifi reload
```

> 建议日常高速下载与测速连接 **5G Wi-Fi**（红米 AC2100 的 5G 速率远超 100，建议在网页中将 5G 频宽设为 80MHz、信道固定为 149）。

### 7.2 添加 TTL=64 防共享检测规则
通过 `nftables` 将所有经路由器发往外网的数据包 TTL 统一改写为 `64`，替代第三方 DE 固件的核心防检测功能：

```bash
cat << 'EOF' > /etc/nftables.d/10-ttl.nft
chain mangle_postrouting_ttl {
    type filter hook postrouting priority mangle; policy accept;
    oifname != { "br-lan", "lo" } ip ttl set 64
}
EOF
/etc/init.d/firewall restart
```

---

## 8. 进阶生活质量提升玩法

### 8.1 全屋轻量去广告（AdBlock-Fast）
红米 AC2100 只有 128MB 内存，相比吃内存的 AdGuard Home，更推荐使用官方轻量的 `adblock-fast`（[OpenWrt 广告拦截文档](https://openwrt.org/docs/guide-user/services/ad-blocking)），仅在更新规则时运行，平时几乎零内存占用：

```bash
apk add adblock-fast luci-app-adblock-fast luci-i18n-adblock-fast-zh-cn gawk grep sed coreutils-sort
/etc/init.d/rpcd restart

uci set adblock-fast.config.enabled='1'
uci set adblock-fast.config.dns='dnsmasq.conf'

# 添加国内轻量去广告规则 anti-AD
uci add adblock-fast file_url
uci set adblock-fast.@file_url[-1].name='anti-AD'
uci set adblock-fast.@file_url[-1].url='https://anti-ad.net/domains.txt'
uci set adblock-fast.@file_url[-1].action='block'
uci set adblock-fast.@file_url[-1].enabled='1'
uci commit adblock-fast

/etc/init.d/adblock-fast enable
/etc/init.d/adblock-fast restart
sleep 15
/etc/init.d/adblock-fast status
```

设置每 3 天凌晨 4:20 自动更新广告规则：

```bash
mkdir -p /etc/crontabs
grep -q "adblock-fast" /etc/crontabs/root 2>/dev/null || echo "20 4 */3 * * /etc/init.d/adblock-fast dl" >> /etc/crontabs/root
/etc/init.d/cron restart
```

### 8.2 满速下载打游戏不跳 Ping（SQM 智能流控）
双线多拨环境下，**SQM 只挂在物理 `wan` 口上**，带宽按合并后总网速的 90%（约 `90000` kbit/s）填写，避免重复限速：

```bash
apk add luci-app-sqm luci-i18n-sqm-zh-cn
/etc/init.d/rpcd restart

uci set sqm.eth1.enabled='1'
uci set sqm.eth1.interface='wan'
uci set sqm.eth1.download='90000'
uci set sqm.eth1.upload='90000'
uci set sqm.eth1.qdisc='cake'
uci set sqm.eth1.script='piece_of_cake.qos'
uci set sqm.eth1.linklayer='ethernet'
uci set sqm.eth1.overhead='44'
uci commit sqm

/etc/init.d/sqm enable
/etc/init.d/sqm restart
```

> 若全速下载时发现红米 AC2100 CPU 占用拉满导致掉速，可在网页 **网络 → SQM QoS** 中将队列算法由 `cake` / `piece_of_cake.qos` 切换为更省 CPU 的 `fq_codel` / `simplest.qos`。

---

## 9. 常见踩坑与排查速查表

| 遇到的现象                           | 常见原因                                      | 解决方法                                                  |
| :----------------------------------- | :-------------------------------------------- | :-------------------------------------------------------- |
| SSH 提示“主机验证已改变”             | 重刷系统导致路由器 SSH 密钥变化               | 电脑端执行 `ssh-keygen -R 192.168.1.1` 后重连             |
| `apk` 报错 `Fail to unlock database` | 网页软件包页面冲突或残留锁文件                | 执行 `killall apk; rm -f /lib/apk/db/lock /var/lock/apk*` |
| 校园网报 `AC认证失败`                | 路由器原厂 MAC 被拦截或浏览器缓存了旧参数     | 将接口 MAC 改为 `00:E0:4C:...` 并用无痕窗口登录           |
| 路由器 `curl` 通但浏览器打不开认证页 | 新接口加入防火墙后未重载，或残留旧 `ip rule`  | 执行 `/etc/init.d/firewall restart`                       |
| Steam 下载一半某一路被 `mwan3` 踢掉  | 满速拥塞导致默认 2 秒 `ping` 超时误判         | 按第 6 步将 `timeout` 设为 `5`、`down` 设为 `6`           |
| 网页改 Wi-Fi 密码 90 秒后自动还原    | 无线断开导致 90 秒安全回滚触发                | 用 SSH 命令修改，或在网页选择“强制应用                    |
| 浏览器广告没拦住                     | 浏览器开启了“安全 DNS（DoH）”绕过路由器       | 在 Chrome / Edge 设置中关闭“使用安全 DNS”                 |
| 下级设备没有 IPv6                    | 校园网通常仅下发 `/128` 单地址而非 `/64` 前缀 | 先用 `ifstatus wan6` 确认，有 `/128` 时改开 IPv6 中继模式 |
