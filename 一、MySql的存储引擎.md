#一、查询引擎类型
`
mysql> show table status like 'sys-acl';
`
#二、InnoDB存储引擎：MySql的默认存储引擎，也是最重要使用最广泛的存储引擎。它被设计成用来处理大量的短期事务（short-lived）。短期事务大部分是正常提交的，很少会被回滚。InnoDB的性能和自动崩溃恢复特性，是的它在非事务性存储的需求中也很流行。除非有非常特别的原因，否则应该优先使用InnoDB引擎。
## 2.1 MyISAM存储引擎：不支持事务和行级索。MyISAM对整张表加锁，而不是正对行，读取时对需要读到的锁加共享锁，写入时则对锁加排他锁。但是在表读取查询的时候，也可以往表中插入新的记录。
## 2.2总结：
 - 如果应用需要事务支持，那么InnoDB或者（XtraDB）是目前稳定且经过验证的选择。如果不需要事务，并且主要是Select和Insert操作，那么MyISAM是不错的选择；
- 崩溃恢复：数据量比较大的时候，系统崩溃后如何快速的恢复是一个需要考虑的问题。相对而言，MyISAM崩溃后发生损坏的概率比InnoDB要高的多，且恢复速度也要慢。因此，即使不需要事务支持，很多人也选择InnoDB引擎；
#三、转换表的引擎：
- 最简单的办法：这种办法需要的执行时间很长，MySql会按行将数据从原表复制到新表，在复制期间可能会损耗所有的I/O能力，同时原表上会加锁，
`
alter table user engine = InnoDB;
mysql> show table status like 'user'\G
`
- 导入与导出：使用MySQLdump工具将数据导出到文件，然后修改文件中的create table 语句的存储引擎选项，同时注意修改表名，因为即使存储引擎不同。
- 手动导出
```
- show table status like 'sys_acl';
- create table innodb_table like 'sys_acl';
- alter table innodb_table engine = InnoDB;
- insert into innodb_table select * from sys_acl;
```
- 加入数据量不大的话可以做到，加入数据量较大此时最好分批处理。针对每一段数据执行事务提交操作，以避免大事务产生过多的undo。
```
- start transaction;
- insert into innodb_table  select * from sys_acl where id between 1 and 5;
- commit;

```



