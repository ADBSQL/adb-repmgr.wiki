repmgr_register.sh 脚本代码如下:
``` shell
#!/bin/bash

filename="repmgrd_list"

ps -ef|grep repmgrd|grep -v grep |grep -v $filename
```