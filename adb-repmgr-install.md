## repmgr简介
### 功能和用途
repmgr是二象限公司(2ndQuadrant)开发一款开源工具，用来监控Postgres主备状态并能够进行自动切换。亚信软件ADB团队在开源版本基础上，针对ADB进行了部分修改，解决了分布式场景下repmgr自身所需管理数据的存放问题。
部署该工具涉及到deploy adb 二进制文件以及修改shared_preload_libraries参数，需要重启节点，这点请注意。
### 关键字解释
| 名称 | 解释 |
|--------|--------|
|      failover  |   主节点故障切换     |
|     promote   |     备节点提升为主节点   |
|    datanode    |  ADB架构中的数据节点      |
|     gtm   |     ADB架构中的全局事务管理器   |



## 系统运行环境
### 硬件环境
参考配置：

| 名称 | 参数 |
|--------|--------|
| 设备型号 | X86服务器 |
|处理器 |Intel(R) Xeon(R) CPU E5-2609 v3 @ 1.90GHz|
|内存| 32G|
|硬盘 |600G*4 SAS|
|网卡 |千兆网卡|

### 软件环境
| 名称 | 参数 |
|--------|--------|
|操作系统 |Red Hat Enterprise Linux Server release 6.3 (Santiago)|
|内核版本 |2.6.32-279.el6.x86_64|
|ADB版本 |v2.2以上|

## 	安装配置
### 获取源码
源码地址：[adb-repmgr](https://github.com/ADBSQL/adb-repmgr)
git clone https://github.com/ADBSQL/adb-repmgr
### 源码安装
#### 进入源码目录
```
cd adb-repmgr
```
#### 使用adb编译环境安装:
```
make USE_PGXS=1 clean
make USE_PGXS=1 install
```
查看是否安装成功
```
ls -l `which repmgrd`
-rwxr-xr-x 1 repmgr postgres 269872 May 10 13:55 /home/repmgr/adb2.2/bin/repmgrd
```
#### 通过adbmanger工具部署到集群所有主机上
```
stop agent all;
deploy all;
start agent all;
```
####  修改所有datanode节点(包括备节点)参数shared_preload_libraries
通过adbmanger工具查看datanode中参数shared_preload_libraries的当前值：

```
show db1 shared_preload_libraries;
```
如果当前值为空，则:
```
set datanode all (shared_preload_libraries = 'repmgr_funcs');
```
如果当前值不为空，则：
```
set datanode all (shared_preload_libraries = 'repmgr_funcs,origin values');  -- origin values 为原有值，repmgr_funcs作为添加的值。
```
注：该参数需要重启生效。
####	修改gtm节点(包括备节点)参数shared_preload_libraries
通过adbmanger工具查看gtm中参数shared_preload_libraries的当前值：
```
show gtm shared_preload_libraries;
```
如果当前值为空，则:
```
set gtm all (shared_preload_libraries = 'repmgr_funcs');
```
如果当前值不为空，则：
```
set gtm all (shared_preload_libraries = 'repmgr_funcs,origin values');  -- origin values 为原有值，repmgr_funcs作为添加的值。
```
注：该参数需要重启生效。
#### 创建repmgr管理数据库和用户
建议使用单独的数据库和用户存放repmgr管理数据，并建议使用repmgr作为名称：
```
create user repmgr superuser;
create  database repmgr owner=repmgr;
```
以上操作在集群和gtm中均要执行。
gtm连接使用：psql -p gtm_port -h gtm_host -d postgres -U postgres
至此，repmgr安装完成，下章介绍如何使用repmgr。
#### 配置hba信息
在各个datanode和gtm节点pg_hba.conf文件中添加如下内容：
```
host    repmgr    repmgr    10.1.226.0/24    trust
```
ip信息根据实际情况修改。
#### 重启集群
在条件允许的情况下重启集群：
```
stop all mode fast;
start all;
```

##	使用配置
### 创建相关目录
在管理主机上，创建存放repmgr配置文件和日志文件的目录：
```
mkdir -p $HOME/tools/repmgr/{conf,log}
```

### datanode配置
#### 配置文件示例：
```
cluster=adb
group_name=db1
node=1           # a unique integer
node_name=db1
loglevel=DEBUG
#coordinator conninfo.all datanode will use this conninfo to regsiter it's nodeinfo.
regist_conninfo='host=10.1.226.201 user=repmgr port=17322 dbname=repmgr'
#local datanode conninfo
conninfo='host=10.1.226.201 user=repmgr port=17331 dbname=repmgr'
failover=automatic
promote_command='psql -p 17321 -h 10.1.226.201 -d postgres -c "failover datanode db1;"'
#follow_command='repmgr standby follow -f repmgr.conf'
master_response_timeout=15
reconnect_attempts=3
reconnect_interval=5
```
其中：
regist_conninfo 为ADB新增参数，需要指定为集群的coordinator地址。因为在ADB中datanode为read only，所以需要通过coordinator来建表、更新数据等操作。    
promote_command为备节点提升为主节点的命令，在ADB中，需要连接adbmanager执行failover操作。    
master_response_timeout 指定了master节点超时给定时间(秒)后进行重连操作。    
reconnect_attempts指定了重接次数。    
reconnect_interval 指定了每次重连间隔时间(秒)    
node 参数在一个group_name 中需要保证唯一。
####  注册节点
通过配置文件将节点注册到数据库中：
```
repmgr -f /home/sh2.2/tools/repmgr/conf/repmgr_db1_201.conf master register
repmgr -f /home/sh2.2/tools/repmgr/conf/repmgr_db1_202.conf standby register
repmgr -f /home/sh2.2/tools/repmgr/conf/repmgr_db1_203.conf standby register
```
通过 repmgr --help 可以获得帮助信息。
按照示例创建各个datanode节点的配置文件，文件名称最好做到见名知节点。
#### 启动repmgrd进程
repmgrd 进程负责连接备节点，同时监控主节点，写入监控数据，在主节点出现故障之后，选出最优备节点，将其提升为主节点，并将其他备节点follow至new master节点。
```
repmgrd -f /home/sh2.2/tools/repmgr/conf/repmgr_db1_202.conf  -d -m > $HOME/tools/repmgr/log/repmgr_db1_202.log 2>&1
repmgrd -f /home/sh2.2/tools/repmgr/conf/repmgr_db1_203.conf  -d -m > $HOME/tools/repmgr/log/repmgr_db1_203.log 2>&1
```
通过 repmgrd --help 可以获得帮助信息。
依次启动各个备节点的repmgrd进程。
主节点正常的情况下，repmgrd日志内容如下：
```
[2017-06-05 14:14:51] [DEBUG] manual mode upstream disconnected = (0) 
[2017-06-05 14:14:51] [DEBUG] connecting to: 'host=10.1.226.201 user=repmgr port=17331 dbname=repmgr fallback_application_name='repmgr''
[2017-06-05 14:14:51] [DEBUG] check upstream connection  (host=10.1.226.201 user=repmgr port=17331 dbname=repmgr), type(master)
[2017-06-05 14:14:54] [DEBUG] manual mode upstream disconnected = (0) 
[2017-06-05 14:14:54] [DEBUG] connecting to: 'host=10.1.226.201 user=repmgr port=17331 dbname=repmgr fallback_application_name='repmgr''
[2017-06-05 14:14:54] [DEBUG] check upstream connection  (host=10.1.226.201 user=repmgr port=17331 dbname=repmgr), type(master)
[2017-06-05 14:14:59] [DEBUG] manual mode upstream disconnected = (0) 
[2017-06-05 14:14:59] [DEBUG] connecting to: 'host=10.1.226.201 user=repmgr port=17331 dbname=repmgr fallback_application_name='repmgr''
[2017-06-05 14:14:59] [DEBUG] check upstream connection  (host=10.1.226.201 user=repmgr port=17331 dbname=repmgr), type(master)
```

### gtm配置
gtm 节点配置示例：
```
cluster=adb
group_name=agtm
node=2         # a unique integer
node_name=agtm
is_agtm=1
loglevel=DEBUG
#coordinator conninfo.all datanode will use this conninfo to regsiter it's nodeinfo.
regist_conninfo='host=10.1.226.201 user=repmgr port=17322 dbname=repmgr'
#local datanode conninfo
conninfo='host=10.1.226.204 user=repmgr port=17326 dbname=repmgr'

failover=automatic
promote_command='psql -p 17321 -h 10.1.226.201 -d postgres -c "failover gtm gtm;"'
#follow_command='repmgr standby follow -f repmgr.conf'
master_response_timeout=15
reconnect_attempts=3
reconnect_interval=5
```
其中与datanode不同的：
regist_conninfo 这个参数在gtm配置中需要填写gtm master的地址。
增加 is_agtm 参数，保持为1。
#### 注册gtm节点
```
repmgr -f /home/sh2.2/tools/repmgr/conf/repmgr_agtm_master.conf master register
repmgr -f /home/sh2.2/tools/repmgr/conf/repmgr_agtm_slave.conf standby register

```
#### 启动gtm repmgrd进程
```
repmgrd -f /home/sh2.2/tools/repmgr/conf/repmgr_agtm_slave.conf  -d -m > $HOME/tools/repmgr/log/repmgr_agtm_slave.log 2>&1
```


### 自动failover场景
通过adbmanager停止datanode db1 主节点，观察repmgrd是否会主动进行failover操作：
停止db1 master(201):
```
stop datanode master db1 mode fast;
```
查看slave(202) 节点的repmgrd日志：
```
[2017-05-26 18:32:57] [WARNING] connection to master has been lost, trying to recover... 15 seconds before failover decision
[2017-05-26 18:33:02] [WARNING] connection to master has been lost, trying to recover... 10 seconds before failover decision
[2017-05-26 18:33:07] [WARNING] connection to master has been lost, trying to recover... 5 seconds before failover decision
[2017-05-26 18:33:12] [ERROR] unable to reconnect to master (timeout 15 seconds)...
[2017-05-26 18:33:12] [DEBUG] failure detected on master node (1); attempting to promote a standby
[2017-05-26 18:33:12] [DEBUG] 3 active nodes registered
[2017-05-26 18:33:12] [DEBUG] node=1 conninfo="host=10.1.226.201 user=repmgr port=17331 dbname=repmgr" type=master
[2017-05-26 18:33:12] [DEBUG] node=2 conninfo="host=10.1.226.202 user=repmgr port=17332 dbname=repmgr" type=standby
[2017-05-26 18:33:12] [DEBUG] connecting to: 'host=10.1.226.202 user=repmgr port=17332 dbname=repmgr fallback_application_name='repmgr''
WARNING:  standby node maybe get invalid data!!!
[2017-05-26 18:33:12] [DEBUG] node=3 conninfo="host=10.1.226.203 user=repmgr port=17333 dbname=repmgr" type=standby
[2017-05-26 18:33:12] [DEBUG] connecting to: 'host=10.1.226.203 user=repmgr port=17333 dbname=repmgr fallback_application_name='repmgr''
WARNING:  standby node maybe get invalid data!!!
[2017-05-26 18:33:12] [DEBUG] total nodes counted: registered=3, visible=2
[2017-05-26 18:33:12] [DEBUG] checking node 1...
[2017-05-26 18:33:12] [DEBUG] checking node 2...
[2017-05-26 18:33:12] [DEBUG] connecting to: 'host=10.1.226.202 user=repmgr port=17332 dbname=repmgr fallback_application_name='repmgr''
WARNING:  standby node maybe get invalid data!!!
[2017-05-26 18:33:12] [DEBUG] LSN of node 2 is: B/FD012998
[2017-05-26 18:33:12] [DEBUG] checking node 3...
[2017-05-26 18:33:12] [DEBUG] connecting to: 'host=10.1.226.203 user=repmgr port=17333 dbname=repmgr fallback_application_name='repmgr''
WARNING:  standby node maybe get invalid data!!!
[2017-05-26 18:33:12] [DEBUG] LSN of node 3 is: B/FD012998
[2017-05-26 18:33:12] [DEBUG] connecting to: 'host=10.1.226.202 user=repmgr port=17332 dbname=repmgr fallback_application_name='repmgr''
WARNING:  standby node maybe get invalid data!!!
[2017-05-26 18:33:12] [DEBUG] LSN of node 2 is: B/FD012998
[2017-05-26 18:33:12] [DEBUG] connecting to: 'host=10.1.226.203 user=repmgr port=17333 dbname=repmgr fallback_application_name='repmgr''
WARNING:  standby node maybe get invalid data!!!
[2017-05-26 18:33:12] [DEBUG] invalid LSN returned from node 3: '0/0'
[2017-05-26 18:33:12] [DEBUG] LSN of node 3 is: B/FD012998
[2017-05-26 18:33:12] [DEBUG] best candidate node id is 2, local node id is 2
[2017-05-26 18:33:17] [NOTICE] this node is the best candidate to be the new master, promoting...
[2017-05-26 18:33:17] [DEBUG] promote command is: "psql -p 17321 -h 10.1.226.201 -d postgres -c "failover datanode db1;""
[2017-05-26 18:33:21] [DEBUG] reconnect to the regist server.
[2017-05-26 18:33:21] [DEBUG] connecting to: 'host=10.1.226.201 user=repmgr port=17322 dbname=repmgr fallback_application_name='repmgr''
[2017-05-26 18:33:21] [NOTICE] update repl node status for node id=2
[2017-05-26 18:33:21] [DEBUG] setting node 2 as master and marking existing master as failed
[2017-05-26 18:33:23] [DEBUG] standby check loop will terminate
[2017-05-26 18:33:23] [INFO] connecting to master node of cluster 'adb_sh2.2'
[2017-05-26 18:33:23] [INFO] retrieving node list for cluster 'adb_sh2.2'
[2017-05-26 18:33:23] [DEBUG] connecting to: 'host=10.1.226.202 user=repmgr port=17332 dbname=repmgr fallback_application_name='repmgr''
[2017-05-26 18:33:23] [DEBUG] get_master_connection(): current master node is 2
[2017-05-26 18:33:23] [DEBUG] connecting to: 'host=10.1.226.202 user=repmgr port=17332 dbname=repmgr fallback_application_name='repmgr''
[2017-05-26 18:33:23] [INFO] checking cluster configuration with schema 'repmgr_adb_sh2.2_db1'
[2017-05-26 18:33:23] [INFO] checking node 2 in cluster 'adb_sh2.2'
[2017-05-26 18:33:23] [INFO] reloading configuration file
[2017-05-26 18:33:23] [NOTICE] options->conninfo: "host=10.1.226.202 user=repmgr port=17332 dbname=repmgr"
[2017-05-26 18:33:23] [NOTICE] options->regist_conninfo: "host=10.1.226.201 user=repmgr port=17322 dbname=repmgr"
[2017-05-26 18:33:23] [INFO] configuration has not changed
[2017-05-26 18:33:23] [INFO] starting continuous standby node monitoring
[2017-05-26 18:33:24] [DEBUG] manual mode upstream disconnected = (0) 
[2017-05-26 18:33:24] [DEBUG] no record found for upstream server
[2017-05-26 18:33:24] [DEBUG] record found for active master server
[2017-05-26 18:33:24] [DEBUG] connecting to: 'host=10.1.226.202 user=repmgr port=17332 dbname=repmgr fallback_application_name='repmgr''
[2017-05-26 18:33:24] [DEBUG] check upstream connection  (host=10.1.226.202 user=repmgr port=17332 dbname=repmgr), type(master)
[2017-05-26 18:33:24] [ERROR] It seems this server was promoted manually (not by repmgr) so you might by in the presence of a split-brain.
[2017-05-26 18:33:24] [ERROR] Check your cluster and manually fix any anomaly.
[2017-05-26 18:33:24] [INFO] repmgrd terminating...
```
在第二个从节点(203)的repmgrd的日志中，会观察到follow to new master(202)的操作：
```
[2017-05-26 18:32:20] [DEBUG] best candidate node id is 2, local node id is 3

[2017-05-26 18:33:20] [INFO] retrieving node list for cluster 'adb_sh2.2'
[2017-05-26 18:33:20] [ERROR] unable to retrieve node records: FATAL:  terminating connection due to administrator command
server closed the connection unexpectedly
        This probably means the server terminated abnormally
        before or while processing the request.

[2017-05-26 18:33:20] [NOTICE] node 2 is the best candidate for new master, attempting to follow...
[2017-05-26 18:33:20] [DEBUG] executing follow command: ""
[2017-05-26 18:33:20] [DEBUG] connecting to: 'host=10.1.226.201 user=repmgr port=17322 dbname=repmgr fallback_application_name='repmgr''
[2017-05-26 18:33:20] [DEBUG] connecting to: 'host=10.1.226.202 user=repmgr port=17332 dbname=repmgr fallback_application_name='repmgr''
[2017-05-26 18:33:20] [NOTICE] node 3 now following new upstream node 2
[2017-05-26 18:33:22] [DEBUG] standby check loop will terminate
[2017-05-26 18:33:22] [INFO] connecting to master node of cluster 'adb_sh2.2'
[2017-05-26 18:33:22] [INFO] retrieving node list for cluster 'adb_sh2.2'
[2017-05-26 18:33:22] [DEBUG] connecting to: 'host=10.1.226.202 user=repmgr port=17332 dbname=repmgr fallback_application_name='repmgr''
[2017-05-26 18:33:22] [DEBUG] get_master_connection(): current master node is 2
[2017-05-26 18:33:22] [DEBUG] connecting to: 'host=10.1.226.203 user=repmgr port=17333 dbname=repmgr fallback_application_name='repmgr''
WARNING:  standby node maybe get invalid data!!!
[2017-05-26 18:33:22] [INFO] checking cluster configuration with schema 'repmgr_adb_sh2.2_db1'
[2017-05-26 18:33:22] [INFO] checking node 3 in cluster 'adb_sh2.2'
[2017-05-26 18:33:22] [INFO] reloading configuration file
[2017-05-26 18:33:22] [NOTICE] options->conninfo: "host=10.1.226.203 user=repmgr port=17333 dbname=repmgr"
[2017-05-26 18:33:22] [NOTICE] options->regist_conninfo: "host=10.1.226.201 user=repmgr port=17322 dbname=repmgr"
[2017-05-26 18:33:22] [INFO] configuration has not changed
[2017-05-26 18:33:22] [INFO] starting continuous standby node monitoring
[2017-05-26 18:33:22] [DEBUG] manual mode upstream disconnected = (0) 
[2017-05-26 18:33:22] [DEBUG] connecting to: 'host=10.1.226.202 user=repmgr port=17332 dbname=repmgr fallback_application_name='repmgr''
[2017-05-26 18:33:22] [DEBUG] check upstream connection  (host=10.1.226.202 user=repmgr port=17332 dbname=repmgr), type(master)
```
开始重新监控new master(202)的状态。
### 多个主机上启动repmgrd
每次重启adb或者发生切换后，都需要根据当前的节点分布情况重新注册repmgr信息。
这里用到几个脚本：
repmgr_register.sh  #从adbmgr中读取节点信息并注册    
repmgrd_list.sh  #列出当前主机上的repmgrd进程    
repmgrd_stop.sh  #停止当前主机上的repmgrd进程    
repmgrd_start.sh  #启动当前主机上的repmgrd进程    
注册只需要在一个主机上执行即可，但是启动repmgrd进程需要在各个主机上执行。    
为了方便操作，采用ssh的方式在一个主机上分发命令到8台主机。    
一个完整的repmgr注册到repmgrd进程启动流程如下：
查看各个主机上的repmgrd进程：
```
remote_cmd "sh /data/hostmon/repmgr/bin/repmgrd_list.sh"
```
停止各个主机上的repmgrd进程：
```
remote_cmd "sh /data/hostmon/repmgr/bin/repmgrd_stop.sh"
```
注册当前节点信息：
```
sh /data/hostmon/repmgr/bin/repmgr_register.sh
```
在各个主机上启动repmgrd进程：
```
remote_cmd "sh /data/hostmon/repmgr/bin/repmgrd_start.sh"
```
再次查看各个主机上的repmgrd进程：
```
remote_cmd "sh /data/hostmon/repmgr/bin/repmgrd_list.sh"
```
启动完成之后，在主机上查看repmgrd日志：
```
cd /data/hostmon/repmgr/log
```
选择一个log文件进程查看，没有报错信息即可。
如果不确定错误如何处理，可以参照上述步骤重新来一遍。

## FAQ
### 命令帮助
相关命令的帮助信息可以通过 --help参数获得，如：repmgr --help, repmgrd --help
### 官方地址：
http://repmgr.org/
