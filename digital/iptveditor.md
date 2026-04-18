## 安装方法
### 1 放置文件并设置文件权限
#### 建议在非系统分区放置iptv文件夹，在建立软连接至/www
```bash
ln -s /data/iptv /www/
```
确保/www下有个iptv

#### 设置权限
```bash
chmod 755 /www/iptv
chmod 755 /www/iptv/cgi-bin
chmod 755 /www/iptv/cgi-bin/save.cgi
chmod 644 /www/iptv/iptv.txt
chmod 644 /www/iptv/iptv.m3u8
```


### 2 修改uHTTPd配置 (/etc/config/uhttpd)

```bash
config uhttpd main
    # 添加以下配置
    list interpreter ".cgi=/bin/sh"
```

### 3 重启服务
```bash
/etc/init.d/uhttpd restart
```

### 4 github仓库 [IPTVEditor](https://github.com/wangweiwei104/IPTVEditor/)
到这里下载文件