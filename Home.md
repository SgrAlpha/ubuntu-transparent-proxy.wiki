# 如何使用 Ubuntu 搭建软路由透明代理服务器

## 目的
搭建透明代理服务器的目的，主要是希望用它作为跳板（jumpbox），为内网的机器提供代理服务，同时解决潜在的DNS污染问题，这样内网的机器无需任何配置即可实现访问真・外网。

## 原理
利用一台有两张网卡的机器，一张用于访问外网，一张用于内网，在上面假设DNS服务，并利用iptables将流量转发到外部代理上。

## 安装及配置
* [需要的硬件及软件](https://github.com/SgrAlpha/ubuntu-transparent-proxy/wiki/%E9%9C%80%E8%A6%81%E7%9A%84%E7%A1%AC%E4%BB%B6%E5%8F%8A%E8%BD%AF%E4%BB%B6)
* [网络拓扑](https://github.com/SgrAlpha/ubuntu-transparent-proxy/wiki/%E7%BD%91%E7%BB%9C%E6%8B%93%E6%89%91)
* [跳板机网络配置](https://github.com/SgrAlpha/ubuntu-transparent-proxy/wiki/%E8%B7%B3%E6%9D%BF%E6%9C%BA%E7%BD%91%E7%BB%9C%E9%85%8D%E7%BD%AE)
  * [配置 IP](https://github.com/SgrAlpha/ubuntu-transparent-proxy/wiki/%E9%85%8D%E7%BD%AEIP)
  * [配置 DNS 和 DHCP](https://github.com/SgrAlpha/ubuntu-transparent-proxy/wiki/%E9%85%8D%E7%BD%AE-DNS-%E5%92%8C-DHCP)
  * [配置透明代理](https://github.com/SgrAlpha/ubuntu-transparent-proxy/wiki/%E9%85%8D%E7%BD%AE%E9%80%8F%E6%98%8E%E4%BB%A3%E7%90%86)
  * [解决 DNS 污染问题](https://github.com/SgrAlpha/ubuntu-transparent-proxy/wiki/%E8%A7%A3%E5%86%B3-DNS-%E6%B1%A1%E6%9F%93%E9%97%AE%E9%A2%98)
