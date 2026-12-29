---
title: "重庆邮电大学校园网单线多拨"
description: "红米 AC2100 刷 OpenWrt 25.12.6 校园网单线多拨 + TTL 防检测 + IPv6 NAT6 + SmartDNS 加密去广告完整教程（重庆邮电大学校园网实测）"
pubDate: 2026-12-08
categories: ["折腾记录"]
tags: ["OpenWrt", "校园网", "路由器"]
---
本文记录在**重庆邮电大学（CQUPT）**校园网环境下，利用**已刷入 Breed 的红米 AC2100**，刷入官方正式版 **OpenWrt 25.12.6** 实现单线多拨叠加网速（单账号 2 设备 50Mbps × 2 = 100Mbps），并一步到位配置 **TTL 防检测、IPv6 NAT6 共享、SmartDNS 加密测速 + `anti-AD` 全屋去广告、5G Wi-Fi 调优及校内教务系统避坑** 的完整流程。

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

1. 打开 [OpenWrt Firmware Selector](https://www.google.com/search?q=https%3A%2F%2Ffirmware-selector.openwrt.org%2F)，右上角版本选择 **`最新正式版`**。
2. 搜索并选择 **`Xiaomi Redmi Router AC2100`**（注意区分四根外置天线的红米 AC2100 与圆柱形的小米 AC2100，硬件规格见 [OpenWrt 官方设备页](https://www.google.com/search?q=https%3A%2F%2Fopenwrt.org%2Ftoh%2Fxiaomi%2Fxiaomi_redmi_router_ac2100)）。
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

## 3. 基础初始化：清 SSH 指纹、换清华源、调中文与时区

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

### 3.3 开启中文后台并校准北京时间
如果第 1 步已经打包了 `luci-i18n-base-zh-cn`，在网页端进入 **System → System → Language and Style**，将 Language 设为 **简体中文**；同时在 **常规设置** 里把时区从默认的 `UTC` 改为 **`Asia/Shanghai`**（否则后续设置的凌晨定时任务会在北京时间中午触发）。若刷的是标准固件，等第 4 步连上校园网后执行：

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

重邮校园网同账号允许 2 台设备同时在线（严格限制 **1 台电脑 + 1 台手机**），第 1 路用电脑登录、第 2 路务必用手机（或电脑浏览器 `F12` 手机模式）登录，否则同类型终端会把先登录的那一路顶下线。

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
> **严禁开启流卸载**：在 **网络 → 防火墙 → 常规设置** 中，**硬件/软件流卸载（Flow Offloading）必须保持关闭**，否则流量会直接绕过 `mwan3` 多拨与 `nftables` TTL 防检测规则。

---

## 7. 开启 Wi-Fi 调优与 TTL=64 防检测规则

### 7.1 开启 5G Wi-Fi（避开网页 90 秒回滚坑）
OpenWrt 官方版默认关闭无线。如果连着 Wi-Fi 在网页端改密码，无线重启断开后若 90 秒内未重连确认，系统会自动回滚成旧密码。直接用 SSH 修改最稳妥（请把 `你的密码` 替换成至少 8 位的自定义密码）：

```bash
# 5G 频段（主力推荐：80MHz + 149 信道）
uci set wireless.radio1.disabled='0'
uci set wireless.radio1.country='CN'
uci set wireless.radio1.htmode='VHT80'
uci set wireless.radio1.channel='149'
uci set wireless.default_radio1.ssid='Redmi_AC2100_5G'
uci set wireless.default_radio1.encryption='sae'
uci set wireless.default_radio1.ieee80211w='2'
uci set wireless.default_radio1.key='你的密码'

# 2.4G 频段：若宿舍无老设备/智能家居，可直接禁用以省电并减少对蓝牙的干扰
uci set wireless.radio0.disabled='1'

uci commit wireless
wifi reload
```

> **无线参数实测建议**：
> - **2.4G 与 5G 不要双频合一**：OpenWrt 默认不带商用双频引导，合一后手机容易死赖在 2.4G 不切回 5G。如确实需要开启 2.4G，建议设独立 SSID、`WPA2-PSK`、`20MHz` 频宽并关闭 `legacy_rates`。
> - **5G 加密与安全选项**：主力新设备可直接用 **`WPA3-SAE`**（`802.11w` 必需）；若有老笔记本/主机连不上，改 **`WPA2-PSK/WPA3-SAE` 混合**（`802.11w` 可选）。网页里的 **OCV、KRACK 防护、GCMP-256、SAE-EXT-KEY、禁用过渡模式** 全部保持关闭，避免兼容问题。
> - **5G 信道优先固定 `149`（`80MHz`）**：实测国内 `CN` 地区码下高频段（`149–161`）发射功率高于低频段（`36–48`），且重邮宿舍 `36` 信道上挤了多个校园网 AP，切 `36` 反而容易掉速；也不要选只能跑 `20MHz` 的 `165` 或触发雷达避让的 `52–64`（DFS）。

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

### 8.1 开启校园网 IPv6 共享（NAT6 方案）
在重邮有线口通过 `ifstatus wan6` 实测，校园网仅给路由器本身下发 1 个 **`/128`** 公网 IPv6 地址（无 `/64` 前缀），且限制了单口地址数，**IPv6 中继（Relay）模式无法给下级设备分配地址**（Windows 会报「一般故障」）。

通过 **NAT6（IPv6 地址伪装）** 可让局域网所有设备共享路由器的 `/128` 公网 IPv6：

```bash
# 1. 本地分配内网 IPv6 并强制通告默认路由
uci set dhcp.lan.ra='server'
uci set dhcp.lan.dhcpv6='server'
uci -q del dhcp.lan.ndp
uci set dhcp.lan.ra_default='1'
uci -q del dhcp.wan6
uci commit dhcp

# 2. 关闭 wan6 的源地址路由过滤（NAT6 必须修改，否则内网 fddd:: 流量无法出站）
uci set network.wan6.sourcefilter='0'
uci commit network

# 3. 开启 wan 区域的 IPv6 伪装
uci set firewall.@zone[1].masq6='1'
uci commit firewall

ifup wan6
/etc/init.d/odhcpd restart
/etc/init.d/firewall restart
```

> **为什么这种模式在重邮反而最舒服？**  
> 实测重邮 IPv6 同样受单线 50M 限速。NAT6 下内网设备获得 `fddd:` 私有前缀，Windows 和浏览器访问双栈网站时会自动**优先走已经叠加到 100M 的双线 IPv4**；而在访问纯 IPv6 站点（如 [中科大纯 IPv6 测速](https://www.google.com/search?q=https%3A%2F%2Ftest6.ustc.edu.cn%2F)、[清华 TUNA 纯 IPv6 镜像](https://www.google.com/search?q=https%3A%2F%2Fmirrors6.tuna.tsinghua.edu.cn%2F)）或 BT/PT 纯 IPv6 做种节点时又能无缝打通（测试时请确保电脑未开启接管虚拟网卡的游戏加速器）。

---

### 8.2 加密测速 DNS + 全屋轻量去广告（SmartDNS + `anti-AD`）
红米 AC2100 只有 128MB 内存。相比同时跑 `dnsmasq + adblock-fast`（实测整机内存占用约 **81.5 MB / 70%**），改用纯 C 语言的 **SmartDNS** 统一接管 **四路加密上游（阿里 + 腾讯 DoH/DoT）+ 并发测速优选 + `anti-AD` 去广告**，实测整机内存反而降至 **56.7 MB（不到 50%，其中 SmartDNS 含完整广告库仅占 14.8 MB）**，架构更轻快。

#### 1. 安装 SmartDNS
```bash
apk update
apk add smartdns luci-app-smartdns
apk add luci-i18n-smartdns-zh-cn
```

#### 2. 配置四路 IP 形式加密上游并对接 `dnsmasq`
上游直接采用 **IP 形式的阿里/腾讯 DoH 与 DoT**，既避免重启路由器时出现域名引导死锁，又能保证国内网站 CDN 就近解析不绕路：

```bash
cat << 'EOF' > /etc/config/smartdns
config smartdns
	option enabled '1'
	option server_name 'smartdns'
	option port '6053'
	option auto_set_dnsmasq '0'
	option tcp_server '1'
	option ipv6_server '1'
	option dualstack_ip_selection '1'
	option prefetch_domain '1'
	option serve_expired '1'
	option cache_size '4096'
	option rr_ttl_min '300'
	option seconddns_enabled '0'

config server
	option enabled '1'
	option name 'AliDNS-DoH'
	option ip 'https://223.5.5.5/dns-query'
	option type 'https'

config server
	option enabled '1'
	option name 'AliDNS-DoT'
	option ip '223.6.6.6'
	option type 'tls'

config server
	option enabled '1'
	option name 'DNSPod-DoH'
	option ip 'https://1.12.12.12/dns-query'
	option type 'https'

config server
	option enabled '1'
	option name 'DNSPod-DoT'
	option ip '120.53.53.53'
	option type 'tls'
EOF

# 让 dnsmasq 转发给 SmartDNS，同时保留重邮校内域名直连与重绑定保护白名单
uci set dhcp.@dnsmasq[0].noresolv='1'
uci set dhcp.@dnsmasq[0].cachesize='4096'
uci -q del dhcp.@dnsmasq[0].server
uci add_list dhcp.@dnsmasq[0].server='127.0.0.1#6053'
uci add_list dhcp.@dnsmasq[0].server='/cqupt.edu.cn/202.202.32.33'
uci -q del_list dhcp.@dnsmasq[0].rebind_domain='cqupt.edu.cn'
uci add_list dhcp.@dnsmasq[0].rebind_domain='cqupt.edu.cn'
uci commit dhcp

/etc/init.d/smartdns enable
/etc/init.d/smartdns restart
/etc/init.d/dnsmasq restart
rm -rf /tmp/luci-indexcache* /tmp/luci-modulecache
/etc/init.d/rpcd restart
```

> **关键避坑（必配）**：重邮统一身份认证（`ids.cqupt.edu.cn`）在校内会解析为私有 IP，OpenWrt 默认开启的 DNS 重绑定保护会将其拦截导致无法打开教务在线。上面加入的 `rebind_domain='cqupt.edu.cn'` 与 `/cqupt.edu.cn/202.202.32.33` 可彻底保证所有校内系统 1ms 正常打开。

#### 3. 挂载 `anti-AD` 去广告规则并设置每 3 天自动更新
脚本会在替换前校验下载内容是否为合法规则，避免校园网掉线弹出认证页时误覆盖本地规则：

```bash
mkdir -p /etc/smartdns

cat << 'EOF' > /usr/bin/update-anti-ad.sh
#!/bin/sh
URL="https://anti-ad.net/anti-ad-for-smartdns.conf"
TMP="/tmp/anti-ad.conf.tmp"
DST="/etc/smartdns/anti-ad.conf"

if uclient-fetch -q -T 20 -O "$TMP" "$URL" && [ -s "$TMP" ] && grep -q '^address ' "$TMP"; then
    mv "$TMP" "$DST"
    /etc/init.d/smartdns reload
else
    rm -f "$TMP"
fi
EOF
chmod +x /usr/bin/update-anti-ad.sh
/usr/bin/update-anti-ad.sh

grep -q 'anti-ad.conf' /etc/smartdns/custom.conf 2>/dev/null || echo 'conf-file /etc/smartdns/anti-ad.conf' >> /etc/smartdns/custom.conf
/etc/init.d/smartdns restart

mkdir -p /etc/crontabs
touch /etc/crontabs/root
grep -q 'update-anti-ad.sh' /etc/crontabs/root || echo '20 4 */3 * * /usr/bin/update-anti-ad.sh' >> /etc/crontabs/root
/etc/init.d/cron restart
```

> **效果预期**：路由器 DNS 级去广告最适合拦截**手机 App 开屏广告、信息流推广与系统遥测**，但无法拦截与正常视频同域名的广告（如 B 站视频贴片）；电脑浏览器建议配合 **uBlock Origin + SponsorBlock** 互补使用。

---

### 8.3 可选：满速下载打游戏不跳 Ping（SQM 智能流控）
如果经常需要「一边满速下游戏、一边打低延迟竞技网游」，可按需安装 SQM（双线多拨下**只挂在物理 `wan` 口**，带宽填合并总速的 90% 约 `90000` kbit/s）：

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

> **取舍提示**：SQM 会主动保留约 10% 带宽余量并消耗一定 CPU（在 AC2100 上跑满 100M 时较吃性能）。如果更看重拉满 100M+ 峰值网速与更低 CPU 占用，可不安装；已安装想卸载时执行：  
> `/etc/init.d/sqm stop && /etc/init.d/sqm disable && apk del luci-i18n-sqm-zh-cn luci-app-sqm sqm-scripts`

### 8.4 局域网日常小优化
- **静态 DHCP 绑定**：在 **网络 → DHCP/DNS → 静态地址分配** 中给常用电脑和手机固定 IP，方便使用 LocalSend、MicYou 等局域网工具直连。
- **BT 下载连接数限制**：红米 AC2100 为 128MB 内存，使用 qBittorrent 等工具满速下载时建议将全局最大连接数限制在 **200~300**，可避免连接表爆满卡顿。
- **及时导出配置备份**：全部调通后，去 **系统 → 备份与升级** 生成一份配置备份保存到电脑，后续折腾失误可 30 秒还原。

---

## 9. 常见踩坑与排查速查表

| 遇到的现象                                      | 常见原因                                                    | 解决方法                                                                                         |
| :---------------------------------------------- | :---------------------------------------------------------- | :----------------------------------------------------------------------------------------------- |
| SSH 提示“主机验证已改变”                        | 重刷系统导致路由器 SSH 密钥变化                             | 电脑端执行 `ssh-keygen -R 192.168.1.1` 后重连                                                    |
| `apk` 报错 `Fail to unlock database`            | 网页软件包页面冲突或残留锁文件                              | 执行 `killall apk; rm -f /lib/apk/db/lock /var/lock/apk*`                                        |
| 校园网报 `AC认证失败`                           | 路由器原厂 MAC 被拦截或浏览器缓存了旧参数                   | 将接口 MAC 改为 `00:E0:4C:...` 并用无痕窗口登录                                                  |
| 重启路由器后只剩一路在线                        | 重邮单账号限「1 电脑 + 1 手机」，两路都用电脑模式登录会互踢 | 第 1 路用电脑登，第 2 路加临时 `metric 5` 路由后用手机（或 F12 手机模式）登，登完删临时路由      |
| 路由器 `curl` 通但浏览器打不开认证页            | 新接口加入防火墙后未重载，或残留旧 `ip rule`                | 执行 `/etc/init.d/firewall restart`                                                              |
| Steam 下载一半某一路被 `mwan3` 踢掉             | 满速拥塞导致默认 2 秒 `ping` 超时误判                       | 按第 6 步将 `timeout` 设为 `5`、`down` 设为 `6`                                                  |
| 无法访问教务在线（`ids.cqupt.edu.cn` 报无域名） | OpenWrt 默认 DNS 重绑定保护拦截了校内私有 IP                | 执行 `uci add_list dhcp.@dnsmasq[0].rebind_domain='cqupt.edu.cn'` 并重启 `dnsmasq`               |
| 下级设备没有 IPv6 或 `ping -6` 报“一般故障”     | 重邮不支持 IPv6 中继，或电脑加速器虚拟网卡劫持了 IPv6 路由  | 按第 8.1 节改用 **NAT6** 方案，并关闭电脑上的游戏加速器/代理后用 `ping -6 2400:3200::1` 测试     |
| 电脑与手机同连 Wi-Fi 但无法互 ping / 连不上工具 | 手机息屏休眠、IP 变动，或多次 `wifi reload` 后驱动转发卡死  | 亮屏核对 IP 并确认 `ap_isolate=0`；若路由器能 ping 通两端但设备间不通，直接 `reboot` 路由器即可  |
| 网页打开转圈延迟高（但底层 `ping` 仅 10ms）     | 双线 `sticky='0'` 与浏览器 QUIC 冲突，或浏览器开了安全 DNS  | 在浏览器 `flags` 中禁用 QUIC、关闭浏览器“使用安全 DNS”，并确认两条外网线均在线                   |
| 换用公共 DNS 后 `ping` 百度延迟飙升丢包         | 选了国外或跨运营商 DNS 导致 CDN 绕路                        | 国内上游只选阿里（`223.5.5.5`）、腾讯（`1.12.12.12` / `119.29.29.29`）或校园网原 DNS             |
| 网页改 Wi-Fi 密码 90 秒后自动还原               | 无线断开导致 90 秒安全回滚触发                              | 用 SSH 命令修改，或在网页选择“强制应用”                                                          |
| 新装 LuCI 插件后菜单栏找不到                    | LuCI 菜单缓存未刷新                                         | 退出后台重新登录，或执行 `rm -rf /tmp/luci-indexcache* /tmp/luci-modulecache && /etc/init.d/rpcd restart` |
