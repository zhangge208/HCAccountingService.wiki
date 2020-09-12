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
    }catch (SQLException ex){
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

```

痛点：

1. 要写很多代码重复这个过程
2. 需要显式事务控制
3. .需要显式异常处理

### Spring事务

- Spring 针对 Java Transaction API (JTA)、JDBC、Hibernate 和 Java Persistence API

(JPA) 等事务 API，实现了一致的编程模型

- Spring 的声明式事务功能更是提供了简洁的事务配置方式
- 大多数Spring Boot 项目只需要在方法上标记 @Transactional 注解即可一键开启方法的事务配置



![](https://docs.spring.io/spring/docs/4.2.x/spring-framework-reference/html/images/tx.png)


## Spring事务抽象核心接口 ##
