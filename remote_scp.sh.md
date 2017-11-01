remote_scp.sh 脚本代码如下，在具体的环境中，请将hosts的定义进行修改。
```
#!/bin/bash
# remote scp


file=$1
scpoption=$2

hosts="adb02 adb03 adb04 adb05 adb06 adb07 adb08"

for host in ${hosts[@]} 
do
   echo "---------------"`date`" host is: $host, scp file is :$file"
   scp $scpoption $file $host:$file 
done
```