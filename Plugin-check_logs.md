# Fonctionality :

```
./check_logs 
Usage: ./check_logs [-lock <lock_file> [-cron <cron_spec>]] <action> <path_spec> [<options>] [-then <action> <path_spec> [<options>] ...]

Global options:
    -lock <lock_file>        Avoid concurrent execution by locking <lock_file>
                             upon startup
    -cron <cron_spec>        Abort execution if runned before the end of
                             the current period
                             Requires -lock
                             Refer to the <cron_spec> section

<cron_spec>: Simplified cron expression, must be one of the following:
    <M> <H> <d> <m>          Any of them can be either a number, * or */<n>, with:
                                 <M>: Minute [0-59]
                                 <H>: Hour [0-23]
                                 <d>: Day of the month [1-31]
                                 <m>: Month [1-12]
    @hourly                  Same as 0 * * *
    @daily                   Same as 0 0 * *
    @midnight                Same as @daily
    @monthly                 Same as 0 0 1 *
    @annually                Same as 0 0 1 1
    @yearly                  Same as @annually

<action>: Must be exactly one of the following:
    -encrypt <password>      Compress, encrypt and produce a hash
    -decrypt <password>      Check the hash, decrypt and extract
    -compress                Compress
    -extract                 Extract
    -check                   Check the hash
    -clean <duration>        Remove files older than <duration>
                             Refer to the <duration> section
    -move                    Move the files to a destination

<path_spec>: Can be a combination of the following:
    -in-path <dir>           The input directory
    -in <file>               The input file
    -out-path <dir>          The output directory
    -out <file>              The output file
If -in-path is specified then -out cannot be specified
Refer to the "Available <action> and <path_spec> combinations" section

<options>:
    -keep                    Do not remove input files
    -threads <count>         Set the thread count available for compression

<duration>: The result of concatenation of one or more of the following:
    <n>h                     Hour count
    <n>d                     Day count
    <n>m                     Month count
    <n>y                     Year count
The resulting <duration> is the sum of all individual durations
(e.g. 3m1d1h2h is 3 months + 1 day + 3 hours)

Available <action> and <path_spec> combinations:
    -encrypt <password> -in-path <dir> [-out-path <dir>]
    -encrypt <password> -in <file> [-out-path <dir> | -out <file>]

    -decrypt <password> -in-path <dir> [-out-path <dir>]
    -decrypt <password> -in <file> [-out-path <dir> | -out <file>]

    -compress -in-path <dir> [-out-path <dir>]
    -compress -in <file> [-out-path <dir> | -out <file>]

    -extract -in-path <dir> [-out-path <dir>]
    -extract -in <file> [-out-path <dir> | -out <file>]

    -check -in-path <dir>
    -check -in <file>

    -clean <duration> -in-path <dir>
    -clean <duration> -in <file>

    -move -in-path <dir> -out-path <dir>
    -move -in <file> -out-path <dir>
    -move -in <file> -out <file>
```

# Exemple :

#### Lock & Cron & Compress & Backup & Encrypt & Check & Clean logs
```
./check_logs -lock /save/file.lock -cron '@hourly' -encrypt linux -in-path /var/log/ -out-path /save/ -then -check -in-path /save/ -then -clean 1h -in-path /save/
```

#### Compress and Backup logs
```
check_logs -compress -in-path /var/log/ -out-path /home/pc/logs/
```

#### Encrypt / Compress and Backup logs
```
./check_logs -encrypt linux -in-path /var/log/ -out-path /home/pc/logs/
```

#### Compress and Backup specific log
```
./check_logs -compress -in /var/log/xorg.log -out-path /home/pc/logs/
```

#### Encrypt / Compress and Backup specific log
```
./check_logs -encrypt linux -in /var/log/xorg.log -out-path /home/pc/logs
```

#### Decrypt encrypted logs folder and remove logs in same folder
```
./check_logs -decrypt linux -in-path /home/pc/logs/
```

#### Decrypt specific encrypted log and remove log in same folder
```
./check_logs -decrypt linux -in /home/pc/logs/mylog.xz.aes
```

#### Decrypt encrypted logs folder and keep logs in same folder
```
./check_logs -keep -decrypt linux -in-path /home/pc/logs/
```

#### Decrypt specific encrypted log and keep log in same folder
```
./check_logs -keep -decrypt linux -in /home/pc/logs/mylog.xz.aes
```

#### Decrypt encrypted logs folder and remove logs in other folder
```
./check_logs -decrypt linux -in-path /home/pc/logs/ -out-path /home/pc/read/
```

#### Decrypt specific encrypted log and remove log in other folder
```
./check_logs -decrypt linux -in /home/pc/logs/mylog.xz.aes -out-path /home/pc/read/
```

#### Decrypt encrypted logs folder and keep logs in other folder
```
./check_logs -keep -decrypt linux -in-path /home/pc/logs/ -out-path /home/pc/read/
```

#### Decrypt specific encrypted log and keep log in other folder
```
./check_logs -keep -decrypt linux -in /home/pc/logs/mylog.xz.aes -out-path /home/pc/read/
```

#### Check sha256 for a logs in folder
```
./check_logs -check -in-path /home/pc/logs/
```

#### Check sha256 for a specific log
```
./check_logs -check -in /var/log/mylog.xz.aes
```

#### Check sha256 manualy
```
cat mylog.xz.aes | sha256sum -c mylog.xz.aes.sha256
```

#### Move one log "This option not move the folder only files"
```
./check_logs -move -in /Data/mylog.xz.aes -out-path /Backup/
```

#### Move logs "This option not move the folder only files"
```
./check_logs -move -in-path /Data/ -out-path /Backup/
```

#### Copy one log "This option not move the folder only files"
```
./check_logs -move -keep -in /Data/mylog.xz.aes -out-path /Backup/
```

#### Copy logs "This option not move the folder only files"
```
./check_logs -move -keep -in-path /Data/ -out-path /Backup/
```

# Script Exemple "Backup in Folder" : 

```
#!/bin/bash
./check_logs -threads 4 \
             -lock /Backup/file.lock \
             -encrypt mypassword \
             -in-path /Data/ \
             -out-path /Backup/ \
             -then -check -in-path /Backup/ \
             -then -clean 1y -in-path /Backup/

systemctl restart rsyslog
```

# Script Exemple "Backup & move on Folder" : 

```
#!/bin/bash
./check_logs -threads 4 \
             -lock /Backup-NAS/file.lock \
             -encrypt mypassword \
             -in-path /Data/ \
             -out-path /Backup/ \
             -then -check -in-path /Backup/ \
             -then -move -in-path /Backup/ -out-path /Backup-NAS/ \
             -then -clean 1y -in-path /Backup-NAS/

systemctl restart rsyslog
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

# For Fedora 30 need to install : 

```
yum install -y xz-devel
```
After this now plugin work and you have possibility to compile from source.

# On Nagios - NRPE :

With visudo

```nagios ALL=NOPASSWD: /usr/local/nagios/libexec/check_logs```

This plugin need a root access for "/var/log" or correct access for work on logs with rsyslog.
