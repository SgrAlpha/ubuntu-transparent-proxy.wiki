## 安装配置 overture
1. 下载 [overture](https://github.com/shawn1m/overture/releases)，我这里使用的是 v1.5
```shell script
cd ~
wget https://github.com/shawn1m/overture/releases/download/v1.5/overture-linux-amd64.zip
sudo apt install unzip -y
sudo unzip overture-linux-amd64.zip -d /opt
cd /opt/overture
```
2. 打开并编辑配置文件
```shell script
sudo vi /opt/overture/config.json
```
3. 将内容替换成：
```json
{
  "BindAddress": ":5353",
  "DebugHTTPAddress": "127.0.0.1:5555",
  "PrimaryDNS": [
    {
      "Name": "AliDNS",
      "Address": "223.5.5.5:53",
      "Protocol": "udp",
      "SOCKS5Address": "",
      "Timeout": 6,
      "EDNSClientSubnet": {
        "Policy": "disable",
        "ExternalIP": "",
        "NoCookie": true
      }
    },
    {
      "Name": "AliDNS2",
      "Address": "223.6.6.6:53",
      "Protocol": "udp",
      "SOCKS5Address": "",
      "Timeout": 6,
      "EDNSClientSubnet": {
        "Policy": "disable",
        "ExternalIP": "",
        "NoCookie": true
      }
    },
    {
      "Name": "DNSPod",
      "Address": "119.29.29.29:53",
      "Protocol": "udp",
      "SOCKS5Address": "",
      "Timeout": 6,
      "EDNSClientSubnet": {
        "Policy": "disable",
        "ExternalIP": "",
        "NoCookie": true
      }
    },
    {
      "Name": "DNSPod2",
      "Address": "119.28.28.28:53",
      "Protocol": "udp",
      "SOCKS5Address": "",
      "Timeout": 6,
      "EDNSClientSubnet": {
        "Policy": "disable",
        "ExternalIP": "",
        "NoCookie": true
      }
    }
  ],
  "AlternativeDNS": [
    {
      "Name": "OpenDNS",
      "Address": "208.67.222.222:443",
      "Protocol": "tcp",
      "SOCKS5Address": "",
      "Timeout": 6,
      "EDNSClientSubnet": {
        "Policy": "disable",
        "ExternalIP": "",
        "NoCookie": true
      }
    },
    {
      "Name": "google",
      "Address": "8.8.8.8:53",
      "Protocol": "tcp",
      "Timeout": 6,
      "MinimumTTL": 0,
      "CacheSize" : 0,
      "EDNSClientSubnet":{
        "Policy": "enable",
        "ExternalIP": "",
        "NoCookie": true
      }
    },
    {
      "Name": "google2",
      "Address": "8.8.4.4:53",
      "Protocol": "tcp",
      "Timeout": 6,
      "MinimumTTL": 0,
      "CacheSize" : 0,
      "EDNSClientSubnet":{
        "Policy": "enable",
        "ExternalIP": "",
        "NoCookie": true
      }
    }
  ],
  "OnlyPrimaryDNS": false,
  "IPv6UseAlternativeDNS": false,
  "WhenPrimaryDNSAnswerNoneUse": "PrimaryDNS",
  "IPNetworkFile": {
    "Primary": "/opt/overture/china_ip_list.txt",
    "Alternative": "/opt/overture/ip_network_alternative_sample"
  },
  "DomainFile": {
    "Primary": "/opt/overture/domain_primary_sample",
    "Alternative": "/opt/overture/gfw_domain_list.txt"
  },
  "HostsFile": "/opt/overture/hosts_sample",
  "MinimumTTL": 0,
  "DomainTTLFile" : "/opt/overture/domain_ttl_sample",
  "CacheSize" : 0,
  "RejectQType": [255]
}
```
4. 其中的：
   * **BindAddress** - 服务绑定的地址，我们把端口号换成 **5353** 以避免和 dnsmasq 冲突
   * **PrimaryDNS** - 若干主 DNS 服务器，用于非污染域名解析，这里配置了几个阿里云的节点，速度还算不错
   * **AlternativeDNS** - 若干次 DNS 服务器，主要用于防污染，原理是用 TCP 协议而非默认的 UDP，需要服务器本身支持才行，这里选用了 **OpenDNS** 和谷歌的两个节点
   * **IPNetworkFile.Primary** - 这里选用了[国内IP列表](https://github.com/17mon/china_ip_list)，一旦主 DNS 解析出来的地址是一个国内 IP，则无需等待次 DNS，直接返回，应该国内地址一般没有污染，这样速度更快。
   * **DomainFile.Alternative** - 这里选用了来自[GFW list](https://github.com/gfwlist/gfwlist)的域名，一旦发现域名有潜在的污染风险，直接绕过主 DNS 走次 DNS 达到反污染的目的。
5. 保存配置文件。
6. 创建国内IP地址列表
```shell scripts
curl https://raw.githubusercontent.com/17mon/china_ip_list/master/china_ip_list.txt \
  | sudo tee /opt/overture/china_ip_list.txt
```
7. 创建潜在被污染域名列表
```shell scripts
curl https://raw.githubusercontent.com/gfwlist/gfwlist/master/gfwlist.txt \
  | base64 -d \
  | sort -u \
  | sed '/^$\|@@/d' \
  | sed 's#!.\+##; s#|##g; s#@##g; s#http:\/\/##; s#https:\/\/##;' \
  | sed '/\*/d; /apple\.com/d; /sina\.cn/d; /sina\.com\.cn/d; /baidu\.com/d; /qq\.com/d' \
  | sed '/^[0-9]\+\.[0-9]\+\.[0-9]\+\.[0-9]\+$/d' \
  | grep '^[0-9a-zA-Z\.-]\+$' | grep '\.' \
  | sed 's#^\.\+##' | sort -u \
  | sudo tee /opt/overture/gfw_domain_list.txt
```
8. 创建服务
```shell script
sudo vi /lib/systemd/system/overture.service
```
9. 在里面粘贴如下内容([模版](https://github.com/shawn1m/overture/blob/master/debian/overture.service))：
```ini
#  This file is part of overture.
#
#  This file is default for Debian packaging. See also
#  /etc/default/overture for environment variables.

[Unit]
Description=DNS upstream switcher written in Go in order to purify DNS records
Documentation=https://github.com/shawn1m/overture
After=network.target

[Service]
User=nobody
Group=nogroup
LimitNOFILE=32768
EnvironmentFile=-/etc/default/overture
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE
ExecStart=/opt/overture/overture-linux-amd64 -c ${CONFFILE} ${DAEMON_ARGS}
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```
10. 创建存放默认变量的配置文件
```shell script
sudo vi /lib/systemd/system/overture.service
```
11. 内容([模版](https://github.com/shawn1m/overture/blob/master/debian/overture.default))如下：
```properties
#
# This is a POSIX shell fragment
#
# Note: `START', `GROUP' and `MAXFD' options are not recognized by systemd.
# Please change those settings in the corresponding systemd unit file.

# Enable during startup?
START=yes

# Configuration file
CONFFILE="/opt/overture/config.json"

# Extra command line arguments
DAEMON_ARGS=""

# User and group to run the server as
USER=nobody
GROUP=nogroup

# Number of maximum file descriptors
MAXFD=32768
```
12. 运行服务并设置为开机自动启动
```shell script
sudo systemctl enable overture.service
sudo systemctl start overture.service
sudo systemctl status overture.service
```

## 配置 dnsmasq 使用 overture 作为上游服务器
1. 打开 dnsmasq 的配置文件
```shell script
sudo vi /etc/dnsmasq.conf
```
2. 删去或者注释掉所有之前添加的上游 DNS 服务器，改成：
```properties
server=127.0.0.1#5353   # 这里只保留 overture 的监听地址
#server=223.5.5.5#53
#server=223.6.6.6#53
#server=119.29.29.29#53
#server=119.28.28.28#53
```
3. 保存并退出
4. 重启 dnsmasq 服务
```shell script
sudo systemctl restart dnsmasq.service
```

## 测试效果
```shell script
dig @127.0.0.1 -p 53 www.google.com
dig @127.0.0.1 -p 53 www.facebook.com
```