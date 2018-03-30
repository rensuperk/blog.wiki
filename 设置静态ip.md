```
vi /etc/network/interfaces

添加内容：

auto eth0
iface eth0 inet static
address 192.168.8.100
netmask 255.255.255.0
gateway 192.168.8.2
dns-nameserver 119.29.29.29


```

### 说明
1. eth0 是你的网卡的名称
2. dns需要自己指定!