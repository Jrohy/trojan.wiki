修改/etc/systemd/system/trojan-web.service 配置文件   
在/usr/local/bin/trojan web 后面添加 -p port   
然后运行:
```
systemctl daemon-reload
systemctl restart trojan-web
``` 