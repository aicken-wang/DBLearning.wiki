  # 执行流程

  # 日志分析

  # 事务处理

  - MySql是一个支持多引擎的数据库系统，数据存储引擎层是插件式的，5.5之后默认是InnoDB存储引擎，其他引擎：MyISAM存储引擎、MEMORY存储引擎、MERGE存储引擎；

  1）**MyISAM存储引擎**：

  - 不支持事务、也不支持外键，优势是访问速度快，对事务完整性没有 要求或者以select，insert为主的应用基本上可以用这个引擎来创建表；支持3种不同的存储格式，分别是：静态表；动态表；压缩表
    - **静态表**：表中的字段都是非变长字段，这样每个记录都是固定长度的，优点存储非常迅速，容易缓存，出现故障容易恢复；缺点是占用的空间通常比动态表多（因为存储时会按照列的宽度定义补足空格）ps：在取数据的时候，默认会把字段后面的空格去掉，如果不注意会把数据本身带的空格也会忽略；
    - **动态表**：记录不是固定长度的，这样存储的优点是占用的空间相对较少；缺点：频繁的更新、删除数据容易产生碎片，需要定期执行OPTIMIZE TABLE或者myisamchk-r命令来改善性能；
    - **压缩表**：因为每个记录是被单独压缩的，所以只有非常小的访问开支；

   2）**InnoDB存储引擎**：

  该存储引擎提供了具有提交、回滚和崩溃恢复能力的事务安全。但是对比MyISAM引擎，写的处理效率会差一些，并且会占用更多的磁盘空间以保留数据和索引。
  InnoDB存储引擎的特点：支持自动增长列，支持外键约束

  3）**MEMORY存储引擎**：

  - Memory存储引擎使用存在于内存中的内容来创建表。每个memory表只实际对应一个磁盘文件，格式是.frm。memory类型的表访问非常的快，因为它的数据是放在内存中的，并且默认使用HASH索引，但是一旦服务关闭，表中的数据就会丢失掉。
    MEMORY存储引擎的表可以选择使用BTREE索引或者HASH索引，两种不同类型的索引有其不同的使用范围- 
  - **Hash索引优点**：
    Hash 索引结构的特殊性，其检索效率非常高，索引的检索可以一次定位，不像B-Tree 索引需要从根节点到枝节点，最后才能访问到页节点这样多次的IO访问，所以 Hash 索引的查询效率要远高于 B-Tree 索引。
    Hash索引缺点： 那么不精确查找呢，也很明显，因为hash算法是基于等值计算的，所以对于“like”等范围查找hash索引无效，不支持；
  - Memory类型的存储引擎主要用于哪些内容变化不频繁的代码表，或者作为统计操作的中间结果表，便于高效地对中间结果进行分析并得到最终的统计结果，。对存储引擎为memory的表进行更新操作要谨慎，因为数据并没有实际写入到磁盘中，所以一定要对下次重新启动服务后如何获得这些修改后的数据有所考虑。

  4）**MERGE存储引擎**

  - Merge存储引擎是一组MyISAM表的组合，这些MyISAM表必须结构完全相同，merge表本身并没有数据，对merge类型的表可以进行查询，更新，删除操作，这些操作实际上是对内部的MyISAM表进行的；

  - PS: MySQL原生的MyISAM数据库引擎不支持事务，InnoDB引擎支持事务处理。

## 事务

- ACID（Atomicity、Consistency、Isolation、Durability，即原子性、一致性、隔离性、持久性），其中I是指的**隔离性**

- 记录隔离性和隔离级别

- 多事务并发执行时不同的隔离级别可能会出现脏读（dirty read）、不可重复读（non-repeatable read）、幻读（phantom read）的问题；通过隔离级别来解决这些问题

- SQL标准的事务隔离级别包括：读未提交（read uncommitted）、读提交（read committed）、可重复读（repeatable read）和串行化（serializable ）*隔离级别越高，效率就会越低*；

- 读未提交是指，一个事务还没提交时，它做的变更就能被别的事务看到。

- 读提交是指，一个事务提交之后，它做的变更才会被其他事务看到。

- 可重复读是指，一个事务执行过程中看到的数据，总是跟这个事务在启动时看到的数据是一致的。当然在可重复读隔离级别下，未提交变更对其他事务也是不可见的。

- 串行化，顾名思义是对于同一行记录，“写”会加“写锁”，“读”会加“读锁”。当出现读写锁冲突的时候，后访问的事务必须等前一个事务执行完成，才能继续执行。

- 查看MySQL中当前事务隔离级别

  ```mysql
  mysql> show variables like 'transaction_isolation';
  +-----------------------+-----------------+
  | Variable_name         | Value           |
  +-----------------------+-----------------+
  | transaction_isolation | REPEATABLE-READ |
  +-----------------------+-----------------+
  1 row in set (0.04 sec)
  # 或
  mysql> select @@tx_isolation;
  +-----------------+
  | @@tx_isolation  |
  +-----------------+
  | REPEATABLE-READ |
  +-----------------+
  1 row in set, 1 warning (0.00 sec)
  
  # 使用命令：SET session TRANSACTION ISOLATION LEVEL Read committed;（Read committed 为事务隔离级别,可使用的参数是：Read uncommitted，Read committed，Repeatable，Serializable）
  # 其中参数Read committed是将MySQL中的事务隔离级别改变成：Read committed，范围是当前session，即一个cmd窗口的范围
  # 查看更改成功
  
  mysql> select @@tx_isolation;
  +----------------+
  | @@tx_isolation |
  +----------------+
  | READ-COMMITTED |
  +----------------+
  1 row in set, 1 warning (0.00 sec)
  ```

  - MySQL默认隔离级别是可重复读`REPEATABLE-READ`，大部分数据库的隔离级别是读提交 `Read committed`；

  - 修改事务权限的语句是：set [ global | session ] transaction isolation level Read uncommitted | Read committed | Repeatable | Serializable; 

    - 如果选择global，意思是此语句将应用于之后的所有session，而当前已经存在的session不受影响。
    - 如果选择session，意思是此语句将应用于当前session内之后的所有事务。
    - 如果什么都不写，意思是此语句将应用于当前session内的下一个还未开始的事务

  - 示例

    ```mysql
    mysql> create table Test(val int) engine=InnoDB;
    Query OK, 0 rows affected (0.20 sec)
    
    mysql> insert Test(val) values(1);
    Query OK, 1 row affected (0.04 sec)
    
    ```

    