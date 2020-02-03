# 执行流程
# 日志分析
# 事务处理
- MySql是一个支持多引擎的数据库系统，数据存储引擎层是插件式的，5.5之后默认是InnoDB存储引擎，其他引擎：MyISAM存储引擎、MEMORY存储引擎、MERGE存储引擎；
- 1):**MyISAM存储引擎**
      
- MySQL原生的MyISAM数据库引擎不支持事务，InnoDB引擎支持事务处理。