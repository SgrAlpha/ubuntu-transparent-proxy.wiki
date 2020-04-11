## 配置 dnsmasq 使用 overture 作为上游服务器
1. 打开 dnsmasq 的配置文件
```shell script
sudo vi /etc/dnsmasq.conf
```
2. 删去或者注释掉所有之前添加的上游 DNS 服务器，改成：
```properties
server=127.0.0.1#15353   # 这里只保留 overture 的监听地址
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