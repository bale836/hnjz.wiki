1. MySQL仅绑定127.0.0.1地址，外部无法访问的问题  
A: /etc/mysql/my.cnf文件中的  
  bind-address            = 127.0.0.1  
需要修改为外部可以访问的地址  
然后重启MySQL：  
service mysql restart  

2. 新建用户：  
create user 'mobilerp'@'%' identified by 'xxxxxx';  
grant all privileges on hnjz.* to 'mobilerp'@'%';