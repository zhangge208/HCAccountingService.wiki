## MySQL相关实现

### 使用order by进行排序 ###

order by 子句可实现排序

```sql
ORDER BY column1 [ASC|DESC]
```

### 实现分页查询 ###

LIMIT 接受一个或两个参数。参数必须是整数常量

如果给定两个参数，第一个参数指定第一个返回记录行的偏移量，第二个参数指定返回记录行的最大数目。

```sql
LIMIT row_count 
LIMIT offset, count

SELECT id, description, user_id, status, create_time, update_time FROM hcas_tag LIMIT 3, 2; -> id = 4 和 id = 5
SELECT id, description, user_id, status, create_time, update_time FROM hcas_tag LIMIT 3
-> 等价于 LIMIT 0, 3
```

### 分页计算 ###

```sql
offset = (pageNumber - 1) * pageSize
SELECT * FROM table WHERE XX LIMIT offset,pageSize;
SELECT * FROM table WHERE XX LIMIT pageSize OFFSET offset;
```



## Spring boot整合PageHelper实现分页

### 添加依赖

**pom.xml**

```xml
				<!-- Page Helper -->
        <dependency>
            <groupId>com.github.pagehelper</groupId>
            <artifactId>pagehelper-spring-boot-starter</artifactId>
            <version>1.2.13</version>
        </dependency>
```

### 添加配置

**application.yml**

```yaml
pagehelper:
  support-methods-arguments: true
```

### 编写代码

#### TagMapper

```java
    @Select("SELECT id, user_id, amount, note, category, status FROM hcas_record ORDER by create_time")
    @Results({@Result(property = "id", column = "id"),
              @Result(property = "userId", column = "user_id"),
              @Result(property = "amount", column = "amount"),
              @Result(property = "category", column = "category"),
              @Result(property = "status", column = "status"),
              @Result(property = "tagList", javaType = List.class, column = "id",
                      many = @Many(select = "com.hardcore.accounting.dao.mapper."
                                            + "RecordTagMappingMapper.getTagListByRecordId"))})
    List<Record> getRecords(@Param("pageNum") int pageNum,
                            @Param("pageSize") int pageSize);
```



## Token pagination/流式分页/游标分页



```SQL
select * from table where id > lastEvaluatedKey limit pageSize
```



## Reference

1. Amazon DynamoDB Paginating Table Query Results
   https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html

2. PageHelper: https://pagehelper.github.io/

3. 流式分页方案探索: https://aotu.io/notes/2017/06/27/infinite-scrolling/index.html

4. 浅谈APP流式分页服务端设计https://www.jianshu.com/p/13941129c826