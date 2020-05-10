* [事务初探](#事务初探)
* [MySQL事务的四种隔离级别](#mysql事务的四种隔离级别)
* [Spring事务抽象](#spring事务抽象)
* [如何在项目中使用Spring事务管理](#如何在项目中使用spring事务管理)
* [Spring中的事务传播](#spring中的事务传播)

## 事务初探

### 为啥要引入事务

- 事务是一个独立的工作单元

- 事务内的语句要么全部执行成功，要么全部失败

- 保持数据一致性

注：MySQL中事务支持是在引擎层实现的

### 事务的ACID特性

事务拥有四个重要的特性（ACID）：原子性（Atomicity）、一致性（Consistency）、隔离性（Isolation）、持久性（Durability）

- 原子性Atomicity

  整个事务中的所有操作，要么全部提交成功，要么全部不做，不可能停滞在中间环节。事务执行过程中出错，会回滚到事务开始前的状态，所有的操作就像没有发生一样

  注：MySQL 使用 `undo log` 来保证事务的原子性

- 一致性Consistency

  数据库总是从一个一致性状态转变为另一种一致性的状态
  一致性状态：满足数据库完整性约束

- 隔离性Isolation

  要求每个读写事务的对象对其他事务的操作对象能互相分离，即该事务提交前对其他事务不可见。 也可以理解为多个事务并发访问时，事务之间是隔离的，一个事务不应该影响其它事务运行效果

  注：MySQL 通过MVVC + 锁机制来保证事务的隔离性

- 持久性Durability

  事务一旦提交，则其所做的修改就会永久保存到数据库中。即使发生系统故障，数据库也能将数据恢复

  注：MySQL 使用 `redo log` 来保证事务的持久性


## MySQL事务的四种隔离级别

Refer: https://dev.mysql.com/doc/refman/5.7/en/innodb-transaction-isolation-levels.html



| 隔离级别                     | 脏读（Dirty Read） | 不可重复读（NonRepeatable Read） | 幻读（Phantom Read） |
| :--------------------------- | :----------------- | :------------------------------- | :------------------- |
| 未提交读（Read uncommitted） | 可能               | 可能                             | 可能                 |
| 已提交读（Read committed）   | 不可能             | 可能                             | 可能                 |
| 可重复读（Repeatable read）  | 不可能             | 不可能                           | 可能                 |
| 可串行化（Serializable ）    | 不可能             | 不可能                           | 不可能               |


## Spring事务抽象

## 如何在项目中使用Spring事务管理

## Spring中的事务传播

