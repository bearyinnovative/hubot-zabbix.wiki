





1. 需要一台部署hubot的机器，得有域名，或至少固定IP，并且能够从这台机器可以访问zabbix
2. zabbix 安装好并且有数据，配置好监控图
3. 创建AWS bucket， 并且生成有权限的API key 
4. 如果没有BearyChat账号，可以创建团队
5. 到团队管理页面，创建hubot， 并且指向到hubot机器的8080端口，如果加了nginx等proxy的话，可以做相应的修改， 如果使用了AWS，Google Cloud， 记得修改防火墙规则， BearyChat 需要从公网访问Hubot
6. 登录即将要安装hubot的机器， 拷贝 hubot-zabbix 代码，`git clone https://github.com/bearyinnovative/hubot-zabbix.git` 
7. 修改 `run.sh`
 ```  #!/bin/bash
      
      ## zabbix域名， 需要一个可以从公网可以访问的域名，或者固定IP
      export HUBOT_ZABBIX_ENDPOINT=http://192.168.1.1/zabbix
      
      ## zabbix 账号密码
      export HUBOT_ZABBIX_USER=
      export HUBOT_ZABBIX_PASSWORD=
      
      ## S3 配置  
      export HUBOT_ZABBIX_S3_BUCKET=
      export HUBOT_ZABBIX_S3_ACCESS_KEY=
      export HUBOT_ZABBIX_S3_SECRET_KEY=
      export HUBOT_ZABBIX_S3_REGION=
      
      ## Beraychat管理面板，机器人配置页面里的Hubot token
      export HUBOT_BEARYCHAT_TOKENS=
      export HUBOT_BEARYCHAT_MODE=http
      
      # 如果想调试，可以去掉注释
      #export HUBOT_LOG_LEVEL="debug"
      
      bin/hubot --adapter bearychat
```
  
