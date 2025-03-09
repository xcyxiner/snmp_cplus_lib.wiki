# 背景
看完rfc 上 snmp v1协议,还是一脸懵逼，于是想通过抓包来查看snmp发送的数据。

# 1  客户端 使用 iReasoning MIB browse
最开始看到这里提到了 iReasoning MIB browse
https://handbook.fortinet.com.cn/%E7%B3%BB%E7%BB%9F%E7%AE%A1%E7%90%86/SNMP/SNMP%E7%9A%84%E5%B8%B8%E7%94%A8%E5%B7%A5%E5%85%B7.html

下载地址
https://www.ireasoning.com/download.shtml
下载MIB Browser Free Personal Edition 也够用了
界面如下所示

![image.png](https://p0-xtjj-private.juejin.cn/tos-cn-i-73owjymdk6/adcce3f70a2d4e9fab04ae0855056635~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgeGN5eGluZXI=:q75.awebp?policy=eyJ2bSI6MywidWlkIjoiMjcwMDA1NjI4ODAzOTAwNiJ9&rk3s=e9ecf3d6&x-orig-authkey=f32326d3454f2ac7e96d3d06cdbb035152127018&x-orig-expires=1741609728&x-orig-sign=A3gOXWzqLoZhDjKX78k4%2FNYtWf0%3D)

# 2 ubuntu 下 snmp安装
一开始搜到的是如下的文章
https://handbook.fortinet.com.cn/%E7%B3%BB%E7%BB%9F%E7%AE%A1%E7%90%86/SNMP/SNMP%E7%9A%84%E5%B8%B8%E7%94%A8%E5%B7%A5%E5%85%B7.html
里面是针对centos配置的，就跳过了。。


ubuntu开始参考了如下的文档
https://supportportal.juniper.net/s/article/WLC-How-to-configure-and-use-Net-SNMP-Ubuntu?language=en_US

```
sudo apt-get install snmpd
```
但是看起来后面的mibs配置麻烦，又参考了下面的文档
https://askubuntu.com/questions/1105114/how-to-set-up-snmp-in-ubuntu-server-18-04-to-report-access-point-activity-to-zab

```
sudo apt-get update
sudo apt-get install snmpd
sudo nano /etc/snmp/snmpd.conf

"#agentAddress udp:127.0.0.1:161"
"agentAddress udp:161,udp6:[::1]:161"

sudo service snmpd restart

Step 2:

sudo apt-get install snmp-mibs-downloader
sudo download-mibs

sudo nano /etc/snmp/snmp.conf
mibs +ALL

```
ps:我没装nano,上面的我使用了vim

客户端安装这个没啥

```
sudo apt install snmp
```


# 3 window 下 net-snmp安装

## 3.1 直接使用系统进行安装
搜 应用和功能，点击 可选功能，之后 添加可选功能，输入snmp就能 安装

![image.png](https://p0-xtjj-private.juejin.cn/tos-cn-i-73owjymdk6/68cb35c6fc15498ebb0c9ff3dc409ec3~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgeGN5eGluZXI=:q75.awebp?policy=eyJ2bSI6MywidWlkIjoiMjcwMDA1NjI4ODAzOTAwNiJ9&rk3s=e9ecf3d6&x-orig-authkey=f32326d3454f2ac7e96d3d06cdbb035152127018&x-orig-expires=1741607211&x-orig-sign=Nle1ONTMeItZWXWBuKGsIdxg4EU%3D)


![image.png](https://p0-xtjj-private.juejin.cn/tos-cn-i-73owjymdk6/b044bf7bd6064f5fbf66ec9fb6830010~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgeGN5eGluZXI=:q75.awebp?policy=eyJ2bSI6MywidWlkIjoiMjcwMDA1NjI4ODAzOTAwNiJ9&rk3s=e9ecf3d6&x-orig-authkey=f32326d3454f2ac7e96d3d06cdbb035152127018&x-orig-expires=1741607267&x-orig-sign=r023P2ypfc3xITAcKZz5V2705lI%3D)

PS：我的系统禁止了更新，这里会报错。。。安装正常的可以忽略

![image.png](https://p0-xtjj-private.juejin.cn/tos-cn-i-73owjymdk6/47f4d983769b4e87a47a9954ff1948a5~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgeGN5eGluZXI=:q75.awebp?policy=eyJ2bSI6MywidWlkIjoiMjcwMDA1NjI4ODAzOTAwNiJ9&rk3s=e9ecf3d6&x-orig-authkey=f32326d3454f2ac7e96d3d06cdbb035152127018&x-orig-expires=1741607402&x-orig-sign=Bj2HSPiLaxA9XQmI9VaH%2BXDLEjM%3D)

0x80070422错误代码如何解决 https://www.php.cn/faq/533984.html

## 3.2 使用二进制安装包

### 下载二进制包

net-snmp下载页面
https://www.net-snmp.org/download.html

这里使用了 "Sourceforge download page - all files" 来下载
https://sourceforge.net/projects/net-snmp/files/net-snmp%20binaries/5.5-binaries/

然后下载了[net-snmp-5.5.0-2.x64.exe](https://sourceforge.net/projects/net-snmp/files/net-snmp%20binaries/5.5-binaries/net-snmp-5.5.0-2.x64.exe/download "Click to download net-snmp-5.5.0-2.x64.exe")

官方的README里有一堆配置，没尝试（其中snmpconf依赖32位的Perl,放弃了）
```
  The Net-SNMP Windows installer package performs the following tasks:

  - Installs the Net-SNMP binaries, MIB files and ActiveState 5.8.x Perl PPM
    package into the installation folder (defaults to c:\usr).
  - Adds (install folder)\bin to the system PATH.
  - Adds the following registry keys:
    - HKEY_LOCAL_MACHINE\Software\Net-SNMP\SNMPCONFPATH=(install folder)/etc/snmp;
      (install folder)/snmp/persist
    - HKEY_LOCAL_MACHINE\Software\Net-SNMP\SNMPSHAREPATH=(install folder)/share/snmp
  - Creates an snmp.conf file in SNMPCONFPATH which defines:
    - mibdirs (install folder)/share/snmp/mibs
    - persistentDir (install folder)/snmp/persist
    - tempFilePattern (install folder)/temp/snmpdXXXXXX

  After installing using the setup wizard, perform a quick test to verify that
  Net-SNMP was installed correctly.  Run the following from a command prompt:
```

### 修改配置文件

C:\usr\etc\snmp\snmpd.conf 新建一个配置文件,内容如下

```
# 设置只读社区名称（例如 public）
rocommunity public
# 允许所有IP访问（生产环境建议限制IP）
agentAddress udp:0.0.0.0:161
```

### 打开控制台启动

```
snmpd
```

![image.png](https://p0-xtjj-private.juejin.cn/tos-cn-i-73owjymdk6/e77fda25fbb24356bf65ec850471c07c~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgeGN5eGluZXI=:q75.awebp?policy=eyJ2bSI6MywidWlkIjoiMjcwMDA1NjI4ODAzOTAwNiJ9&rk3s=e9ecf3d6&x-orig-authkey=f32326d3454f2ac7e96d3d06cdbb035152127018&x-orig-expires=1741609783&x-orig-sign=jjz3WXtcpzTY9QFdpggaYmlr6qU%3D)

## 4 使用 iReasoning MIB browse 模拟请求

```
需要启动 snmpd
```
地址选择localhost,mib 选择一个,然后操作选择 get，最后点 go

![image.png](https://p0-xtjj-private.juejin.cn/tos-cn-i-73owjymdk6/ae2398bc10ac471bb207534f516b434e~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgeGN5eGluZXI=:q75.awebp?policy=eyJ2bSI6MywidWlkIjoiMjcwMDA1NjI4ODAzOTAwNiJ9&rk3s=e9ecf3d6&x-orig-authkey=f32326d3454f2ac7e96d3d06cdbb035152127018&x-orig-expires=1741610004&x-orig-sign=HphPaYpUqbbv%2Bd2UkSk%2BuXOZIK0%3D)

## 5 wireshark 抓取snmp

### 5.1 安装wireshark

下载页面
https://www.wireshark.org/download.html

### 5.2 选择网卡
我这里用了无线网卡 WLAN，还有一个loopback的网络，这里选择 "Adapter for loopback xxxx"，抓取本地包就行

![image.png](https://p0-xtjj-private.juejin.cn/tos-cn-i-73owjymdk6/753d8823a88743ed92e0d7531a1b5bbf~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgeGN5eGluZXI=:q75.awebp?policy=eyJ2bSI6MywidWlkIjoiMjcwMDA1NjI4ODAzOTAwNiJ9&rk3s=e9ecf3d6&x-orig-authkey=f32326d3454f2ac7e96d3d06cdbb035152127018&x-orig-expires=1741610247&x-orig-sign=IVkyJ5iSqkbeBiu%2B%2F21lh2btT8E%3D)

进入后，使用在过滤器中使用snmp协议进行过滤 如下所示
```
_ws.col.protocol == "SNMP"
```


![image.png](https://p0-xtjj-private.juejin.cn/tos-cn-i-73owjymdk6/a4548579dba04e31b7ab792ec8ffd034~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgeGN5eGluZXI=:q75.awebp?policy=eyJ2bSI6MywidWlkIjoiMjcwMDA1NjI4ODAzOTAwNiJ9&rk3s=e9ecf3d6&x-orig-authkey=f32326d3454f2ac7e96d3d06cdbb035152127018&x-orig-expires=1741610407&x-orig-sign=Bp5zc%2BeXMq%2FHcjoNQjKufV4E2KA%3D)

### 5.3 再次尝试发送get请求
iReasoning MIB browse 如下所示

![image.png](https://p0-xtjj-private.juejin.cn/tos-cn-i-73owjymdk6/2b78846d145349c8bd8dc789628d9b28~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgeGN5eGluZXI=:q75.awebp?policy=eyJ2bSI6MywidWlkIjoiMjcwMDA1NjI4ODAzOTAwNiJ9&rk3s=e9ecf3d6&x-orig-authkey=f32326d3454f2ac7e96d3d06cdbb035152127018&x-orig-expires=1741610483&x-orig-sign=9MyM%2Fu5Na859IYZtP7O2TtcUzro%3D)

wireshark中如下所示

![image.png](https://p0-xtjj-private.juejin.cn/tos-cn-i-73owjymdk6/1587129431bd460f948efb4e5bbe3542~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgeGN5eGluZXI=:q75.awebp?policy=eyJ2bSI6MywidWlkIjoiMjcwMDA1NjI4ODAzOTAwNiJ9&rk3s=e9ecf3d6&x-orig-authkey=f32326d3454f2ac7e96d3d06cdbb035152127018&x-orig-expires=1741610523&x-orig-sign=gA%2BtTfTi%2F%2B6wcmvWiSqz9V%2FY1Xg%3D)

这里点左下角的snmp协议就能看到发送的字节
snmp版本 -1, 这里的0就是 v1

![image.png](https://p0-xtjj-private.juejin.cn/tos-cn-i-73owjymdk6/ebea1298173f489fa9c2ac15a20dcc62~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgeGN5eGluZXI=:q75.awebp?policy=eyJ2bSI6MywidWlkIjoiMjcwMDA1NjI4ODAzOTAwNiJ9&rk3s=e9ecf3d6&x-orig-authkey=f32326d3454f2ac7e96d3d06cdbb035152127018&x-orig-expires=1741610592&x-orig-sign=krx%2FBDXJKAIK8T7Des7KaTvUDgs%3D)