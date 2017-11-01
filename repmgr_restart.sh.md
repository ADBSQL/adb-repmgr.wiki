repmgr_restart.sh 脚本代码如下，在具体的环境中，请将mgrhost、mgrport的定义进行修改。
``` shell
#!/bin/bash
# */3 * * * * sh /data/hostmon/repmgr/bin/repmgr_restart.sh

source /home/adb/.bashrc

#repmgr_home="/home/sh2.2/hostmon/repmgr/"
repmgr_home="/data/hostmon/repmgr/"
repmgr_bin_home="${repmgr_home}/bin"
repmgr_log_home="${repmgr_home}/log"

#mgrhost=$1
#mgrport=$2
mgrhost="10.1.226.201"
mgrport=17321
alias pgsql='psql "port=$mgrport host=$mgrhost dbname=postgres options='\''-c command_mode=sql'\''"'

logfile="${repmgr_log_home}/repmgr_restart.log"

function checkmgr {
	checksql="select 1;"
	pgsql -c "$checksql"
	if [ $? -ne 0 ]; then
	  echo `date "+%Y-%m-%d %H:%M:%S" `" adbmgr does not connect,please check!"
	  exit;
	fi  
}


function main
{
  checkmgr
  echo `date "+%Y-%m-%d %H:%M:%S" `" stop repmgrd process on each host..."
  remote_cmd "sh ${repmgr_bin_home}/repmgrd_stop.sh"
  echo `date "+%Y-%m-%d %H:%M:%S" `" register nodeinfo  into repmgr_nodes tables ..."
  sh  ${repmgr_bin_home}/repmgr_register.sh
  echo `date "+%Y-%m-%d %H:%M:%S" `" start repmgrd process on each host..."
  remote_cmd "sh ${repmgr_bin_home}/repmgrd_start.sh"
  echo `date "+%Y-%m-%d %H:%M:%S" `" list repmgrd process on each host..."
  remote_cmd "sh ${repmgr_bin_home}/repmgrd_list.sh"
}


main > $logfile 2>&1


```