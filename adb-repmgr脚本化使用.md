# adb-repmgr脚本化使用
## 背景
repmgr程序包含两个进程：repmgr负责节点的注册和切换等操作，repmgrd在备节点上启动，启动之后是个后台进程，对该备节点对应的主节点进行持续监控。     
repmgr使用配置文件来进行节点注册以及确定监控节点的信息，在ADB架构中，节点数量较多的时候，使用起来不是很方便，所以对repmgr的使用进行了脚本化，所有的节点信息都通过adbmgr来获取。   

根据repmgrd的功能，repmgrd进程最好在备节点所在主机上启动，所以就涉及到配置文件生成后的发布问题，这里再引入两个比较简单的远程命令执行和远程文件复制脚本，以便让repmgr的使用更方便。

## 具体的脚本描述    
包含如下几个脚本：   
remote_cmd.sh    
在集群的各个主机上执行相同的命令

remote_scp.sh    
将指定的文件复制到集群中的各个主机，参数必须为绝对路径

repmgr_register.sh    
连接adbmgr获取当前集群中的所有datanode和gtm节点，并进行注册。可以重复执行，每次注册前会清空节点注册对应的配置表。
在一个节点上执行即可。

repmgrd_start.sh    
连接adbmgr获取在本机运行的备节点信息，启动repmgrd进程。

repmgrd_list.sh    
列出本机上运行的repmgrd进程。

repmgrd_stop.sh    
停止本机上运行的repmgrd进程。

repmgr_restart.sh     
调用上述脚本，重启注册节点信息并启动repmgrd进程。

**脚本的具体代码请查看对应的page。在使用之前，请确保看懂代码！**