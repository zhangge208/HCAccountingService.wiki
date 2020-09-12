## Spring事务抽象概述 ##
### JDBC事务时代

我们先回到开始，看看如何使用JDBC事务

```java
Connection connection;
try {
    //1.加载数据库驱动程序
    Class.forName("com.mysql.jdbc.Driver");
    //2.获得数据库连接
    connection = DriverManager.getConnection(url, username, password);
    //3.开启事务
    connection.setAutoCommit(false);
    //4.执行CRUD
    Statement sql = connection.createStatement();
    sql.executeUpdate("UPDATE xx ....");
    sql.executeUpdate("UPDATE xx ....");
    //5-1.提交事务
    connection.commit();    
} catch (SQLException e) {
    e.printStackTrace();
    try{
        //5-2.回滚
        connection.rollback();
    } catch (SQLException ex){
        ...
    }
} finally {
	try {
            //6.关闭连接
            connection.close();
   	} catch (SQLException e) {
            ...
        }
  }
}

```

痛点：

1. 要写很多代码重复这个过程
2. 需要显式事务控制
3. .需要显式异常处理

### Spring事务

- Spring 针对 Java Transaction API (JTA)、JDBC、Hibernate 和 Java Persistence API
(JPA) 等事务 API，实现了一致的编程模型
- Spring 的声明式事务功能更是提供了简洁的事务配置方式
- 大多数Spring Boot 项目只需要在方法上标记 @Transactional注解即可一键开启方法的事务配置
- Spring事务本质还是数据库对事务的支持，数据库不支持事务，Spring就无法提供事务功能

## Spring 事务原理详解

### 事务抽象的核心接口

#### PlatformTransactionManager

```java
public interface PlatformTransactionManager {

    TransactionStatus getTransaction(TransactionDefinition definition) throws TransactionException;

    void commit(TransactionStatus status) throws TransactionException;

    void rollback(TransactionStatus status) throws TransactionException;
}
```



| 类型      | 对应实现                     |
| --------- | ---------------------------- |
| JDBC      | DataSourceTransactionManager |
| JPA       | JapTransactionManager        |
| Hibernate | HibernateTransactionManager  |
| JTA       | JtaTransactionManager        |

DataSourceTransactionManager, HibernateTransactionManager, JtaTransactionManager都是它的实现类

这是种常见的编程思想，定义好方法，然后对于不同的情况做不同的实现，装配时选择特定的实现

事务管理器使用案例：

```java
@Configuration
public TransactionManagerConfiguration {
    @Bean
		public PlatformTransactionManager transactionManager(@Qualifier("defaultDatasource") DataSource datasource){
				JpaTransactionManager transactionManager = new JpaTransactionManager();
    		transactionManager.setDataSource(datasource);
    		return transactionManager;
		}
}
```



#### TransactionDefinition

定义与Spring兼容的事务属性的接口

四个主要属性：

- Propagation：Spring事务的传播属性

- Isolation: 事务隔离属性

- Timeout：事务超时属性

- Read-only：只读事务标志

Spring事务的传播属性, 就是定义在存在多个事务同时存在的时候，spring应该如何处理这些事务的行为。

| 常量                      | 值   | 常量解释                                                     |
| :------------------------ | ---- | :----------------------------------------------------------- |
| PROPAGATION_REQUIRED      | 0    | 支持当前事务，如果当前没有事务，就新建一个事务，是 Spring 默认的事务传播属性 |
| PROPAGATION_REQUIRES_NEW  | 1    | 新建事务，如果当前存在事务，把当前事务挂起。新建的事务将和被挂起的事务没有任何关系，是两个独立的事务，外层事务失败回滚之后，不能回滚内层事务执行的结果，内层事务失败抛出异常，外层事务捕获，也可以不处理回滚操作 |
| PROPAGATION_SUPPORTS      | 2    | 支持当前事务，如果当前没有事务，就以非事务方式执行           |
| PROPAGATION_MANDATORY     | 3    | 支持当前事务，如果当前没有事务，就抛出异常                   |
| PROPAGATION_NOT_SUPPORTED | 4    | 不支持事务，如果当前存在事务，就把当前事务挂起               |
| PROPAGATION_NEVER         | 5    | 不支持事务，如果当前存在事务，则抛出异常                     |
| PROPAGATION_NESTED        | 6    | 如果一个活动的事务存在，就在当前事务里面再起一个事务。如果没有活动事务，则按REQUIRED属性执行。它使用了一个单独的事务，这个事务拥有多个可以回滚的保存点。内部事务的回滚不会对外部事务造成影响。只对DataSourceTransactionManager事务管理器有效 |

事务隔离属性

| 常量                       | 值   | 脏读 | 不可重复读 | 幻读 | 解释                                                         |
| :------------------------- | ---- | ---- | ---------- | ---- | :----------------------------------------------------------- |
| ISOLATION_DEFAULT          | -1   |      |            |      | PlatfromTransactionManager 默认的隔离级别，使用数据库默认的事务隔离级别 |
| ISOLATION_READ_UNCOMMITTED | 1    | yes  | yes        | yes  | 事务最低的隔离级别，充许另外一个事务可以看到这个事务未提交的数据。这种隔离级别会产生脏读，不可重复读和幻像读 |
| ISOLATION_READ_COMMITTED   | 2    | no   | yes        | yes  | 保证一个事务修改的数据提交后才能被另外一个事务读取。另外一个事务不能读取该事务未提交的数据 |
| ISOLATION_REPEATABLE_READ  | 3    | no   | no         | yes  | 这种事务隔离级别可以防止脏读，不可重复读。但是可能出现幻像读 |
| ISOLATION_SERIALIZABLE     | 4    | no   | no         | no   | 最高代价但最可靠的事务隔离级别，事务被处理为串行化执行       |

#### TransactionStatus

```java
public interface TransactionStatus extends TransactionExecution, SavepointManager, Flushable {

	/**
	 * Return whether this transaction internally carries a savepoint,
	 * that is, has been created as nested transaction based on a savepoint.
	 * <p>This method is mainly here for diagnostic purposes, alongside
	 * {@link #isNewTransaction()}. For programmatic handling of custom
	 * savepoints, use the operations provided by {@link SavepointManager}.
	 * @see #isNewTransaction()
	 * @see #createSavepoint()
	 * @see #rollbackToSavepoint(Object)
	 * @see #releaseSavepoint(Object)
	 */
	boolean hasSavepoint();

	/**
	 * Flush the underlying session to the datastore, if applicable:
	 * for example, all affected Hibernate/JPA sessions.
	 * <p>This is effectively just a hint and may be a no-op if the underlying
	 * transaction manager does not have a flush concept. A flush signal may
	 * get applied to the primary resource or to transaction synchronizations,
	 * depending on the underlying resource.
	 */
	@Override
	void flush();

}
```

### 