說明一下現有的環境

CentOS Linux release 7.9.2009

mysql  Ver 15.1 Distrib 5.5.68-MariaDB

但遇到要同時安裝mysql 8的需求.

centos7 安裝mariadb 簡單帶過

>#sudo yum install mariadb mariadb-server

>#mysql_secure_installation

底下是接著安裝mysql8的過程

---
到官網下載 mysql 
https://downloads.mysql.com/archives/community/

我是選擇8.0.30版本
https://downloads.mysql.com/archives/get/p/23/file/mysql-8.0.30-linux-glibc2.12-x86_64.tar.xz

>#tar xvf mysql-8.0.30-linux-glibc2.12-x86_64.tar.xz

>#sudo mv mysql-8.0.30-linux-glibc2.12-x86_64.tar.xz /opt/mysql


建立資料庫資料夾/opt/mysql/data

>#sudo mkdir /opt/mysql/data

變更擁有者

>#sudo chown -R mysql:mysql /opt/mysql

資料庫初始化

>#sudo /opt/mysql/bin/mysqld --initialize-insecure --basedir=/opt/mysql --datadir=/opt/mysql/data 

看一下初始化的內容

>#ls -la /opt/mysql/data/

編輯設定檔,mysql8沒範本,所以參考mariadb用的/etc/my.cnf

>#sudo cp /etc/my.cnf /opt/mysql/

>#sudo vi /opt/mysql/my.cnf

my.cnf內容更改如下
---

    [mysqld]
    datadir=/opt/mysql/data
    basedir=/opt/mysql
    socket=/opt/mysql/data/mysql.sock
    port=3307
    symbolic-links=0
    [mysqld_safe]
    log-error=/opt/mysql/data/mysql.log
    pid-file=/opt/mysql/data/mysql.pid
---

編輯啟動檔

#sudo cp /opt/mysql/support-files/mysql.server /etc/init.d/mysql

#sudo vi /etc/init.d/mysql

有三行要修改

basedir= 和datadir= 內容原來是空的,加上路徑

`basedir=/opt/mysql`

`datadir=/opt/mysql/data`

找到另一行,關於設定檔的位置

$bindir/mysqld_safe --datadir="$datadir" --pid-file="$mysqld_pid_file_path" $other_args >/dev/null &

加上my.cnf位置

`$bindir/mysqld_safe --defaults-file=/opt/mysql/my.cnf --datadir="$datadir" --pid-file="$mysqld_pid_file_path" $other_args >/dev/null &`



執行mysql 8

>#sudo /etc/init.d/mysql start

>#ln -s /opt/mysql/data/mysql.sock /tmp/mysql.sock

執行mysql 8版本要指定路徑

>#/opt/mysql/bin/mysql -uroot -P 3307

進去後新增root密碼

大功告成





