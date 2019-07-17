# Fonctionality :

```
./check_logs 

-encrypt "for encrypt"
-decrypt "for decrypt"
-log "log location"
-path "folder destination"
-time "define time for backup"
-lock "for create lock file"
-check "check sha256 integrity"
next TBD
```

# Exemple :

Compress and Backup logs
```
./check_logs -log /var/log/ -path /home/pc/logs/
```

Encrypt / Compress and Backup logs
```
./check_logs -encrypt linux -log /var/log/ -path /home/pc/logs/
```

Compress and Backup specific log
```
./check_logs -log /var/log/xorg.log -path /home/pc/logs/
```

Encrypt / Compress and Backup specific log
```
./check_logs -encrypt linux -log /var/log/xorg.log -path /home/pc/logs/
```

Decrypt encrypted logs folder
```
./check_logs -decrypt linux -path /home/pc/logs/
```

Decrypt specific encrypted log
```
./check_logs -decrypt linux -in /home/pc/logs/mylog.xz.aes -out /home/pc/logs/
```

Check sha256 for a logs in folder
```
./check_logs -check -path /home/pc/logs/
```

Check sha256 for a specific log
```
./check_logs -check -in /var/log/mylog.xz.aes
```

Check sha256 manualy
```
cat mylog.xz.aes | sha256sum -c mylog.xz.aes.sha
```

# For Centos 7 need to install : 

https://centos.pkgs.org/7/okey-x86_64/crypto-policies-20170816-1.git2618a6c.el7.noarch.rpm.html

https://centos.pkgs.org/7/okey-x86_64/openssl11-libs-1.1.0i-1.el7.x86_64.rpm.html

https://centos.pkgs.org/7/okey-x86_64/openssl11-devel-1.1.0i-1.el7.x86_64.rpm.html

```
sudo yum localinstall crypto-policies-20170816-1.git2618a6c.el7.noarch.rpm
sudo yum localinstall openssl11-libs-1.1.0i-1.el7.x86_64.rpm
sudo yum localinstall openssl11-devel-1.1.0i-1.el7.x86_64.rpm
sudo rm /usr/lib64/libcrypto.so
sudo ln -s /usr/lib64/libcrypto.so.1.1.0i /usr/lib64/libcrypto.so
sudo rm /usr/lib64/libssl.so
sudo ln -s /usr/lib64/libssl.so.1.1.0i /usr/lib64/libssl.so
```

Other solution : https://linuxscriptshub.com/update-openssl-1-1-0-centos-6-9-7-0/

After this now plugin work and you have possibility to compile from source.