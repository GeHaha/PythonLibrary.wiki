##### Python 标准数据库接口为 Python DB-API，Python DB-API为开发人员提供了数据库应用编程接口。不同的数据库你需要 下载不同的DB API模块。
#### python DB-API的使用流程
* 引入API 模块。
* 获取与数据库的连接。
* 执行SQL语句和存储过程。
* 关闭 数据库连接。
## 什么是MySQLdb
MySQLdb 是用于Python链接Mysql数据库的接口，它实现了 Python 数据库 API 规范 V2.0，基于 MySQL C API 上建立的。
> 在python2版本使用MySQLdb，但是在python3版本使用PyMysql
### 安装PyMysql
> pip install PyMysql
> import pymysql
## 数据库连接
连接数据库前，请先确认以下事项：
* 您已经创建了数据库 TESTDB.
* 在TESTDB数据库中您已经创建了表 EMPLOYEE
* EMPLOYEE表字段为 FIRST_NAME, LAST_NAME, AGE, SEX 和 INCOME.
* 连接数据库TESTDB使用的用户名为 "testuser" ，密码为 "test123",你可以可以自己设定或者直接使用root用户名及其密码，Mysql数据库用户授权请使用Grant命令。
* 在你的机子上已经安装了 Python MySQLdb 模块。
* 
