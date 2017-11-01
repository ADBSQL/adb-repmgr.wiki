repmgrd_stop.sh 脚本代码如下:
```shell
#!/bin/bash

filename="repmgrd_stop"

ps -ef|grep repmgrd|grep -v grep |grep -v $filename|awk '{print "kill -9 "$2}'|sh
```