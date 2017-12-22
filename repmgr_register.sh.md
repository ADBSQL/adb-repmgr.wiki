repmgr_register.sh 脚本代码如下，在具体的环境中，请将mgrhost、mgrport、coordport、conf_dir的定义进行修改。    
脚本运行前提：各个节点都处于running状态、remote_scp 命令在PATH中    
执行脚本： sh repmgr_register.sh
```shell
#!/bin/bash

# generate_conf

source /home/adb/.bashrc

function generate_conf
{
hostname=$1
nodename=$2
nodeport=$3
is_agtm=$4
master_host=$5
master_port=$6

if [ $is_agtm -eq 0 ]; then
   regist_port=$coordport
   nodetype="datanode"
else
   regist_port=$nodeport
   nodetype="gtm"    
fi   

if [ "x$master_host" = "x" -a "x$master_port" = "x"  ]; then
  regist_conninfo="host=$hostname user=repmgr port=$regist_port dbname=repmgr"
else
  regist_conninfo="host=$master_host user=repmgr port=$master_port dbname=repmgr"
fi
conninfo="host=$hostname user=repmgr port=$nodeport dbname=repmgr"



cat > $conf_file << EOF
cluster=$repmgr_cluster
group_name=$nodename
node=$node_id          # a unique integer
node_name=$nodename
loglevel=DEBUG
is_agtm=$is_agtm
#coordinator conninfo.all datanode will use this conninfo to regsiter it's nodeinfo.
regist_conninfo='$regist_conninfo'
#local datanode conninfo
conninfo='$conninfo'
failover=automatic
promote_command='psql -p $mgrport -h $mgrhost -d postgres -c "failover $nodetype $nodename;"'
#follow_command='repmgr standby follow -f repmgr.conf'
master_response_timeout=15
reconnect_attempts=3
reconnect_interval=2
EOF
}



#conf_dir="/data/hostmon/repmgr/conf"
conf_dir="/home/sh2.2/hostmon/repmgr/conf"
conf_file=${conf_dir}/repmgr_${hostname}_${nodename}.conf


hostname=`hostname`
#mgrhost=$1
#mgrport=$2
#coordport=$3
mgrhost="10.1.226.201"
mgrport=17321
coordport=17322
repmgr_cluster="adb"
alias pgsql='psql "port=$mgrport host=$mgrhost dbname=postgres options='\''-c command_mode=sql'\''"'
node_id=0

masternodesql="select host.hostaddr||'|'||host.hostname||'|'||node.nodetype||'|'||node.nodename||'|'||node.nodeport
from pg_catalog.mgr_node node, pg_catalog.mgr_host host
where 1=1
and node.nodehost=host.oid
and node.nodetype in ('g','d')
--and host.hostname='$hostname'
order by node.nodename;"

dnslavenodesql="select host.hostaddr||'|'||host.hostname||'|'||node.nodetype||'|'||node.nodename||'|'||node.nodeport
from pg_catalog.mgr_node node, pg_catalog.mgr_host host
where 1=1
and node.nodehost=host.oid
and node.nodetype  in ('b','n')
--and host.hostname='$hostname'
order by node.nodename,node.nodesync desc;"


gtmslavenodesql="select gtm_s.hostaddr||'|'||gtm_s.hostname||'|'||gtm_s.nodetype||'|'||gtm_s.nodename||'|'||gtm_s.nodeport||'|'||gtm_m.hostaddr||'|'||gtm_m.hostname||'|'||gtm_m.nodeport
from
(
select node.oid,host.hostaddr,host.hostname,node.nodetype,node.nodename,node.nodeport,node.nodemasternameoid
from pg_catalog.mgr_node node, pg_catalog.mgr_host host
where node.nodehost=host.oid
and node.nodetype  in ('p','e')
order by node.nodename,node.nodesync desc
) gtm_s,
(
select node.oid,host.hostaddr,host.hostname,node.nodetype,node.nodename,node.nodeport
from pg_catalog.mgr_node node, pg_catalog.mgr_host host
where node.nodehost=host.oid
and node.nodetype  in ('g')
order by node.nodename
) gtm_m
where gtm_s.nodemasternameoid=gtm_m.oid;"

masternodes=`pgsql -q -t -c "$masternodesql"`
dnslavenodes=`pgsql -q -t -c "$dnslavenodesql"`
gtmslavenodes=`pgsql -q -t -c "$gtmslavenodesql"`

# truncate table repmgr_node & register master node to repmgr_nodes;
echo "truncate table repmgr_node & register master node to repmgr_nodes"
for m_node in ${masternodes[@]}
do 
   hostaddr=`echo $m_node |cut -f 1 -d '|'`
   hostname=`echo $m_node |cut -f 2 -d '|'`
   nodetype=`echo $m_node |cut -f 3 -d '|'`
   nodename=`echo $m_node |cut -f 4 -d '|'`
   nodeport=`echo $m_node |cut -f 5 -d '|'`
   echo "hostaddr:$hostaddr,hostname:$hostname,nodetype:$nodetype,nodename:$nodename,nodeport:$nodeport"
   truncate_sql="truncate table repmgr_${repmgr_cluster}_$nodename.repl_nodes;"
   conf_file=${conf_dir}/repmgr_${hostname}_${nodename}.conf
   if [ "$nodetype" = "g" ]; then
     is_agtm=1
     psqlconn="psql -p $nodeport -d repmgr -U repmgr -h $hostname"
   elif [ "$nodetype" = "d" ]; then
     is_agtm=0
     psqlconn="psql -p $coordport -d repmgr -U repmgr -h $hostname"
   fi   
   $psqlconn -c "$truncate_sql"  
   let node_id++
   generate_conf $hostaddr $nodename $nodeport $is_agtm
   remote_scp $conf_file
   repmgr -f $conf_file master register 
done

# register datanode slave node to remgr_nodes
echo "register datanode slave node to remgr_nodes"
for s_node in ${dnslavenodes[@]}
do 
   hostaddr=`echo $s_node |cut -f 1 -d '|'`
   hostname=`echo $s_node |cut -f 2 -d '|'`
   nodetype=`echo $s_node |cut -f 3 -d '|'`
   nodename=`echo $s_node |cut -f 4 -d '|'`
   nodeport=`echo $s_node |cut -f 5 -d '|'`
   echo "hostaddr:$hostaddr,hostname:$hostname,nodetype:$nodetype,nodename:$nodename,nodeport:$nodeport"
   conf_file=${conf_dir}/repmgr_${hostname}_${nodename}.conf
   is_agtm=0
   let node_id++
   generate_conf $hostaddr $nodename $nodeport $is_agtm
   remote_scp $conf_file
   repmgr -f $conf_file standby register 
done

# register gtm slave node to remgr_nodes
echo "register gtm slave node to remgr_nodes"
for gtm_node in ${gtmslavenodes[@]}
do
   hostaddr=`echo $gtm_node |cut -f 1 -d '|'`
   hostname=`echo $gtm_node |cut -f 2 -d '|'`
   nodetype=`echo $gtm_node |cut -f 3 -d '|'`
   nodename=`echo $gtm_node |cut -f 4 -d '|'`
   nodeport=`echo $gtm_node |cut -f 5 -d '|'`
   m_hostaddr=`echo $gtm_node |cut -f 6 -d '|'`
   m_hostname=`echo $gtm_node |cut -f 7 -d '|'`
   m_nodeport=`echo $gtm_node |cut -f 8 -d '|'`
   echo "hostaddr:$hostaddr,hostname:$hostname,nodetype:$nodetype,nodename:$nodename,nodeport:$nodeport"
   conf_file=${conf_dir}/repmgr_${hostname}_${nodename}.conf
   is_agtm=1
   let node_id++
   generate_conf $hostaddr $nodename $nodeport $is_agtm $m_hostaddr $m_nodeport
   remote_scp $conf_file
   repmgr -f $conf_file standby register
done
```