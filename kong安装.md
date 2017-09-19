1、https://getkong.org/install/ubuntu/ 页面下载对应ubuntu版本的deb包，Downloads目录下。

2、执行下述三条命令安装包：
   sudo apt-get update
   sudo apt-get install openssl libpcre3 procps perl
   sudo dpkg -i kong-0.10.3.*.deb

3、安装PostgreSQL：
   sudo apt-get install postgresql
   sudo apt-get install postgresql-client
   进入PostgreSQL命令行模式：
   sudo -u postgres psql
   执行：
   CREATE USER kong;
   ALTER USER kong WITH PASSWORD 'kong';
   CREATE DATABASE kong OWNER kong;
   \q 退出
   sudo su切换到root /usr/local/share/lua/5.1/kong/templates目录下
   编辑：kong_defaults.lua
   pg_password = kong
   exit 退出

4、运行
   kong migrations up
  kong start
   ps -ef|grep kong 有kong的进程存在
   curl 127.0.0.1:8001 验证
   kong stop

5、调优
   ulimit -n 4096
   重启