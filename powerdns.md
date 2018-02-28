PowerDNS 是一个跨平台的开源DNS服务组件，PowerDNS同时有Win32和Linux/Unix的版本。 PowerDNS在Win32下使用 Access的mdb文件记录DNS信息，而在Linux/Unix下则使用MySQL来记录DNS信息。无论是mdb亦或MySQL，备份是非常方便的 事情
安装步骤：
1、安装mysql
yum -y install mysql mysql-server
2、开机启动
chkconfig --levels 235 mysqld on
/etc/init.d/mysqld start
 
3、修改mysql root密码：
mysqladmin -u root password 123456
 
4、安装pdns
yum -y install pdns pdns-backend-mysql
 
5、创建powerdns数据库：
CREATE DATABASE powerdns;
6、 为PowerDNS创建powerdns数据库用户：
GRANT ALL ON powerdns.* TO 'padmin'@'localhost' IDENTIFIED BY 'padmin';
FLUSH PRIVILEGES;
grant all privileges on powerdns.* to padmin@'%' identified by 'padmin';
7、现在创建数据表：
USE powerdns;
 CREATE TABLE domains (
  id                    INT AUTO_INCREMENT,
  name                  VARCHAR(255) NOT NULL,
  master                VARCHAR(128) DEFAULT NULL,
  last_check            INT DEFAULT NULL,
  type                  VARCHAR(6) NOT NULL,
  notified_serial       INT DEFAULT NULL,
  account               VARCHAR(40) DEFAULT NULL,
  PRIMARY KEY (id)
) Engine=InnoDB;

CREATE UNIQUE INDEX name_index ON domains(name);
CREATE TABLE records (
  id                    BIGINT AUTO_INCREMENT,
  domain_id             INT DEFAULT NULL,
  name                  VARCHAR(255) DEFAULT NULL,
  type                  VARCHAR(10) DEFAULT NULL,
  content               VARCHAR(21000) DEFAULT NULL,
  ttl                   INT DEFAULT NULL,
  prio                  INT DEFAULT NULL,
  change_date           INT DEFAULT NULL,
  disabled              TINYINT(1) DEFAULT 0,
  ordername             VARCHAR(255) BINARY DEFAULT NULL,
  auth                  TINYINT(1) DEFAULT 1,
  PRIMARY KEY (id)
) Engine=InnoDB;

CREATE INDEX nametype_index ON records(name,type);
CREATE INDEX domain_id ON records(domain_id);
CREATE INDEX recordorder ON records (domain_id, ordername);

CREATE TABLE supermasters (
  ip                    VARCHAR(64) NOT NULL,
  nameserver            VARCHAR(255) NOT NULL,
  account               VARCHAR(40) NOT NULL,
  PRIMARY KEY (ip, nameserver)
) Engine=InnoDB;
CREATE TABLE comments (
  id                    INT AUTO_INCREMENT,
  domain_id             INT NOT NULL,
  name                  VARCHAR(255) NOT NULL,
  type                  VARCHAR(10) NOT NULL,
  modified_at           INT NOT NULL,
  account               VARCHAR(40) NOT NULL,
  comment               VARCHAR(21000) NOT NULL,
  PRIMARY KEY (id)
) Engine=InnoDB;

CREATE INDEX comments_domain_id_idx ON comments (domain_id);
CREATE INDEX comments_name_type_idx ON comments (name, type);
CREATE INDEX comments_order_idx ON comments (domain_id, modified_at);

CREATE TABLE domainmetadata (
  id                    INT AUTO_INCREMENT,
  domain_id             INT NOT NULL,
  kind                  VARCHAR(32),
  content               TEXT,
  PRIMARY KEY (id)
) Engine=InnoDB;

CREATE INDEX domainmetadata_idx ON domainmetadata (domain_id, kind);

CREATE TABLE cryptokeys (
  id                    INT AUTO_INCREMENT,
  domain_id             INT NOT NULL,
  flags                 INT NOT NULL,
  active                BOOL,
  content               TEXT,
  PRIMARY KEY(id)
) Engine=InnoDB;

CREATE INDEX domainidindex ON cryptokeys(domain_id);


CREATE TABLE tsigkeys (
  id                    INT AUTO_INCREMENT,
  name                  VARCHAR(255),
  algorithm             VARCHAR(50),
  secret                VARCHAR(255),
  PRIMARY KEY (id)
) Engine=InnoDB;

CREATE UNIQUE INDEX namealgoindex ON tsigkeys(name, algorithm);
8、  现在配置PowerDNS以使用mysql后端
vi /etc/pdns/pdns.conf
######添加#######
 
launch=gmysql
gmysql-host=127.0.0.1
gmysql-user=power_admin
gmysql-password=************
gmysql-dbname=powerdns
recursor=114.114.114.114 
allow-recursion=0.0.0.0/0
 
9、安装Poweradmin的所需要的包
添加 yum 源
CentOS 6.x 的源
# rpm -Uvh http://download.Fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
# rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm

yum -y install httpd php php-devel php-gd php-imap php-ldap php-mysql php-odbc php-pear php-xml php-xmlrpc php-mbstring php-mcrypt php-mhash gettext
 
10、设置apache自启动，并启动apache。
 
chkconfig --levels 235 httpd on
/etc/init.d/httpd start
11、Poweradmin还需要安装两个PEAR软件包。
CentOS下yum安装PHP 
yum install php-pear-DB php-pear-MDB2-Driver-mysql
 
12、下载powerdnsadmin   poweradmin-2.1.7.tgz
1.	# cd /var/www/html/
2.	# wget http://downloads.sourceforge.net/project/poweradmin/poweradmin-2.1.7.tgz 
13、安装在/var/www/html/poweradmin目录。
 
tar xvfz poweradmin-2.1.7.tgz
mv poweradmin-2.1.7 /var/www/html/poweradmin
touch /var/www/html/poweradmin/inc/config.inc.php
chmod 644 config.inc.php(赋写权)
chown -R apache:apache /var/www/html/poweradmin/
 
14、开始配置
http://IP/poweradmin/install/
第二步默认继续
 
 Step4 username、password可以复用powerpdns数据库用户padmin，其他可不填写
 
http://IP/poweradmin/
默认账号为admin，密码为步骤三设置密码
  
安装完成。

After you have removed the directory, you can login to Poweradmin with username "admin" and password "*****l". You are highly encouraged to change these as soon as you are logged in.
 
15、为了安全效果，不过也必须删除，否者产生错误Error: The install/ directory exists, you must remove it first before proceeding.
rm -fr /var/www/html/poweradmin/install/
 
删除之后，刷新页面
 
登录http://192.168.1.100/poweradmin/index.php
 
使用文档后期会逐步推出。。
参考http://www.centos.bz/2011/10/centos-5-install-powerdns-server/
 
 
	编辑powerdns 配置文件 /etc/powerdns/pdns.conf ,使其使用mysql 数据库,找到如下字段,修改如下, recursor 表示如果查询的域名不在本机上,则向上级域名服务器查询,查询的地址为8.8.8.8
[...]
# 注释如下行
#################################
# allow-recursion       List of netmasks that are allowed to recurse
allow-recursion
#allow-recursion
#################################
# launch        Which backends to launch and order to query them in
#
# launch=
launch=gmysql
[...]
#################################
# recursor      If recursion is desired, IP address of a recursing nameserver
#
recursor=8.8.8.8
创建普通用户，创建A记录是否可用
1、http://192.168.1.100/poweradmin/ 登录
2、添加用户


 
3、尝试登录
4、添加A记录

5、查看是否已经解析了

使用体验
前提条件，将DNS调整为192.168.1.100
Windows条件下：

 
Linux条件下：
修改/etc/resolv.conf  文件，改DNS为192.168.1.100
 
添加zone记录


说明添加成功
 
添加A记录
http://192.168.1.100/poweradmin/index.php?logout
登录powerdns


说明已经添加上了
 
 
 

