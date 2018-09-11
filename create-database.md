**1. 进入数据库**  
```
mysql -uroot -p
```
**2. 创建数据库**  
```
create database name;
```
**3. 查看数据库**（可略）  
```
show databases
```
**4. 授权**  
```
grant all privileges on name.* to user@'%' identified by 'password';
```
**5. 刷新**  
```
flush privileges;
```