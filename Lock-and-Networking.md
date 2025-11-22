# Networking

## 1.  How to make IP Static and perform connectivity with putty.

<pre>[oracle@localhost ~]$ ifconfig
enp0s3: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.150.55.57  netmask 255.255.255.0  broadcast 10.150.55.255
        inet6 fe80::fd6c:b0f1:b37c:66ac  prefixlen 64  scopeid 0x20<link>
        inet6 2401:4900:b51c:d2d2:c173:ce95:76d6:70da  prefixlen 64  scopeid 0x0<global>
        ether 08:00:27:19:77:7a  txqueuelen 1000  (Ethernet)
        RX packets 263  bytes 234577 (229.0 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 125  bytes 14183 (13.8 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 52  bytes 4420 (4.3 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 52  bytes 4420 (4.3 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

virbr0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 192.168.122.1  netmask 255.255.255.0  broadcast 192.168.122.255
        ether 52:54:00:c3:b3:8a  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0</pre>
<img width="805" height="493" alt="n00" src="https://github.com/user-attachments/assets/81710bb2-a7cb-4ebb-8717-1c33a20d59cc" />

* Edit network configuration file enp0s3 manually

<pre>[root@localhost oracle]#  vi /etc/sysconfig/network-scripts/ifcfg-enp0s3</pre>
<img width="678" height="47" alt="n0" src="https://github.com/user-attachments/assets/69a0dadf-df78-463d-956e-cefdbabf1c8e" />

* Modify the network configuration file with static ip configuration
<pre>BOOTPROTO=static
ONBOOT=yes
IPADDR=10.150.55.57
PREFIX=24
GATEWAY=192.168.122.1
DNS1=8.8.8.8
DNS2=8.8.4.4</pre>
<img width="325" height="166" alt="n1" src="https://github.com/user-attachments/assets/6b788faa-542c-4812-a2eb-dd5dc4d79a34" />

* Restart network service 
<pre>[root@localhost oracle]# systemctl restart NetworkManager</pre>
<img width="536" height="53" alt="n2" src="https://github.com/user-attachments/assets/43c0633c-dad5-452b-9452-72cdc07743db" />

* Verify the Static IP

<pre>[root@localhost oracle]# ip addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:19:77:7a brd ff:ff:ff:ff:ff:ff
    inet 10.150.55.57/24 brd 10.150.55.255 scope global noprefixroute dynamic enp0s3
       valid_lft 1138sec preferred_lft 1138sec
    inet6 2401:4900:b51c:d2d2:c173:ce95:76d6:70da/64 scope global noprefixroute dynamic 
       valid_lft 4740sec preferred_lft 4740sec
    inet6 fe80::fd6c:b0f1:b37c:66ac/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever</pre>

<img width="933" height="194" alt="n3" src="https://github.com/user-attachments/assets/467149fd-8f46-445d-b940-b6af60ec5984" />

* Now connect using PuTTY On your Windows machine:

Open PuTTY
In Host Name (or IP address) → enter server IP
Port = 22
Connection type = SSH
Click Open

<img width="451" height="434" alt="n4" src="https://github.com/user-attachments/assets/6d1baf7c-47e7-45d3-945e-d6c0eea3625e" />


* Login with:

Username: root (or oracle)
Password: your password
<img width="622" height="116" alt="n5" src="https://github.com/user-attachments/assets/e59e1211-17df-4175-8b55-7b444e53bad5" />


## 2. Create database link name as 'SHALINK'

NULL



## 3. How to check the list of datalink

<pre>SQL> select owner,db_link,username,host from dba_db_links;

OWNER		     DB_LINK		  USERNAME	       HOST
-------------------- -------------------- -------------------- --------------------
PUBLIC		     DBLINK		  SCOTT 	       tnsprod
PUBLIC		     DBLINK2		  SCOTT 	       prod1
SYS		     SHALINK		  PROD		       tnsprod

SQL></pre>
<img width="759" height="150" alt="t1" src="https://github.com/user-attachments/assets/bca12329-c6a9-4286-8964-00d97283107a" />

## 4. How to change host name for a server 

null


# Lock

## 1. perform a deadlock scenerio.

## 2. Try to perform shared lock


## 3. Command to check Deadlock



















