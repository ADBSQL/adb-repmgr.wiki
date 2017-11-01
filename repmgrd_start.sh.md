repmgrd_start.sh 脚本代码如下，在具体的环境中，请将mgrhost、mgrport的定义进行修改。
``` shell
#!/bin/bash
# repmgrd -f /data/hostmon/repmgr/conf/repmgr_db1_adb01.conf  -d -m > /data/hostmon/repmgr/log/repmgr_db1_adb01.log 2>&1


source /home/adb/.bashrc

function check_repmgrconf
{
  if [ -f "$repmgr_conf_file" ]; then
        return 0
  else
        echo "repmgrd config file does not exist! please check dir $repmgr_conf_dir"
        exit
  fi
}

function exec_repmgrd
{
repmgrd -f $repmgr_conf_file -d > $repmgr_log_file 2>&1
}



hostname=`hostname`
#mgrhost=$1
#mgrport=$2
mgrhost="10.1.226.201"
mgrport=17321
alias pgsql='psql "port=$mgrport host=$mgrhost dbname=postgres options='\''-c command_mode=sql'\''"'

repmgr_conf_dir="/data/hostmon/repmgr/conf"
repmgr_log_dir="/data/hostmon/repmgr/log"

slavenodesql="select host.hostaddr||'|'||host.hostname||'|'||node.nodetype||'|'||node.nodename||'|'||node.nodeport
from pg_catalog.mgr_node node, pg_catalog.mgr_host host
where 1=1
and node.nodehost=host.oid
and node.nodetype  in ('b','n','p','e')
--and host.hostname='localhost3'
and host.hostname='$hostname'
order by node.nodename;"


slavenodes=`pgsql -q -t -c "$slavenodesql"`

echo "start repmgrd process for slave node"
for s_node in ${slavenodes[@]}
do 
   hostaddr=`echo $s_node |cut -f 1 -d '|'`
   hostname=`echo $s_node |cut -f 2 -d '|'`
   nodetype=`echo $s_node |cut -f 3 -d '|'`
   nodename=`echo $s_node |cut -f 4 -d '|'`
   nodeport=`echo $s_node |cut -f 5 -d '|'`
   echo "hostaddr:$hostaddr,hostname:$hostname,nodetype:$nodetype,nodename:$nodename,nodeport:$nodeport"
   conf_file=${conf_dir}/repmgr_${hostname}_${nodename}.conf
   repmgr_conf_file=${repmgr_conf_dir}/repmgr_${hostname}_${nodename}.conf
   repmgr_log_file=${repmgr_log_dir}/repmgrd_${hostname}_${nodename}.log
   check_repmgrconf
   exec_repmgrd
done
```