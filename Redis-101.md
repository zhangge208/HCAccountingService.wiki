* [Redis简介](#Redis简介)
* [Redis基本数据结构详解](#Redis基本数据结构详解)
* [SpringBoot与Redis整合](#SpringBoot与Redis整合)

## Redis简介

- Remote dictionary server

- in-memory **data structure store**
- 提供丰富的数据结构与相关操作，Memcached 只能支持二进制字节块这一种数据类型
- 性能强，单线程压测可以达到 10w QPS
- 支持持久化：通过 RDB 和 AOF 文件进行的
- 支持 Cluster 特性

### Redis数据类型

- string 字符串类型

- list 列表类型

- set 集合类型

- sorted set 有序集合类型

- hash 字典类型

- bitmap 位图类型

- geo 地理位置类型

- HyperLogLog 基数统计类型

### 高性能

- Redis的单线程指的是Redis的网络I/O和命令处理都在核心进程中由单个线程处理完成

- Redis采用IOl多路复用机制避免了潜在的网络IO阻塞
- 除主进程外，Redis 还会 fork 子进程来进行重负载任务处理

### 持久化

- 快照方式:将某时刻所有数据都写入硬盘的 RDB 文件

- 追加文件方式: 将所有写命令都以追加的方式写入硬盘的 AOF 文件中

### 集群特性

- 主从复制（Replica）
- 数据分片（Sharding）：client端Sharding，Proxy Sharding和Redis Cluster

## 本地安装启动Redis

1. Docker（推荐）

```sh
0. 拉镜像
docker pull redis:latest
1. 启动redis server
docker run -p 6379:6379 -d redis:latest redis-server
docker run -p 6379:6379 --name redis -v /mydata/redis/data:/data -d redis:latest redis-server --appendonly yes --requirepass "hardcore"
2. 查容器id
docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
b4aa0111fb8b        redis:latest        "docker-entrypoint.s…"   52 seconds ago      Up 51 seconds       0.0.0.0:6379->6379/tcp   exciting_lovelace

3. 用redis-cli连接
docker exec -ti b4aa0111fb8b redis-cli

docker exec -ti redis redis-cli
```

2. 下载源码编译

```sh
wget http://download.redis.io/releases/redis-6.0.8.tar.gz
tar xzf redis-6.0.8.tar.gz
cd redis-6.0.8
make

# 运行服务器
src/redis-server

# 启动客户端
src/redis-cli
redis> set foo bar
OK
redis> get foo
"bar"
```

3. 命令行安装

```sh
# Ubuntu
sudo apt install redis-server
# CentOS/Redhat
yum install redis
# Mac
brew install redis
```

## Redis基本数据结构详解
Redis的所有数据结构均为key-value结构
key为唯一字符串作为名称标识，对于不同的数据结构来说，只是value的结构不同而已

### string 字符串类型

#### 关键点

- Redis最简单最基本的数据结构
- value为字符串结构（简单动态字符串Simple Dynamic String - SDS）

```c
struct sds {
  int len // buf中已占用字节数
  int free;// buf中剩余可用字节数
  char buf[]; //字节数组
}
```

- 空间预分配：字符串长度小于 1MB 时按所需长度的 2 倍来分配，超过 1MB则按照每次额外增加 1MB 的容量来预分配。

#### 常用命令练习

1. 设置和获取key-value

```shell
# 设置
> set server:name "HCAccountingService"
OK
# 获取
> get server:name
# 判断是否存在
> exists server:name
(integer) 1
# 删除
> del server:name
(integer) 1
# 批量设置
mset k1 v1 k2 v2
# 批量获取
mget k1 k2

# setnx:不存在key时插入，若存在则什么都不做
> setnx k3 hello
(integer) 1
> get k3
"hello"
> setnx k3 world
(integer) 0 # k3已经有了不能再创建了
> get k3
"hello"
```

2. 设置过期时间

```shell
> set name hardcore
# 3s后过期
> expire name 3
> get name
(nil)

# 利用setex： setex = set + expire
> setex name 5 hello 

> set name world ex 5
```

3.特殊操作：计数

如果 value 是一个整数可以进行自增操作

```shell
> set count 5
OK
> incr count
(integer) 6
> incrby count 4
(integer) 10
> incrby count -3
(integer) 7
```



### list 列表类型

#### 关键点

- 相当于Java中的 **LinkedList**

```c
/* Node, List, and Iterator are the only data structures used currently. */

typedef struct listNode {
    struct listNode *prev;
    struct listNode *next;
    void *value;
} listNode;

typedef struct listIter {
    listNode *next;
    int direction;
} listIter;

typedef struct list {
    listNode *head;
    listNode *tail;
    void *(*dup)(void *ptr);
    void (*free)(void *ptr);
    int (*match)(void *ptr, void *key);
    unsigned long len;
} list;
```



#### 常用命令练习

设置和获取key-value

```shell

```

list 实现队列

list 实现栈



### set 集合类型

### sorted set 有序集合类型

### hash 字典类型



## SpringBoot与Redis整合
### 基本使用
1. 添加相应依赖

```xml
<!-- spring boot redis support -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

2. 添加相应配置

application.yml

```yaml
  cache:
    type: redis
    redis:
      time-to-live: 5s

  redis:
    database: 0
    host: localhost
    port: 6379
```

RedisConfig.java

```java
@Configuration
@EnableCaching
public class RedisConfig {

    /**
     * Bean for redis cache manager.
     *
     * @param redisConnectionFactory redis connection factory.
     * @return redis cache manager.
     */
    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory redisConnectionFactory) {
				return RedisCacheManager.create(redisConnectionFactory);
    }
}
```

3. 测试
连接redis可以看到对应缓存数据已经写入Redis

### 序列化问题
如果要想在redis里面存放成json格式怎么办？

#### RedisTemplate介绍

- Operation接口
ValueOperations：简单K-V操作
SetOperations：set类型数据操作
ZSetOperations：zset类型数据操作
HashOperations：针对map类型的数据操作
ListOperations：针对list类型的数据操作

- 绑定key的事务操作封装接口
BoundValueOperations
BoundSetOperations
BoundListOperations
BoundSetOperations
BoundHashOperations

- RedisSerializer序列化策略 
StringRedisSerializer
JdkSerializationRedisSerializer
OxmSerializer
JacksonJsonRedisSerializer
GenericJackson2JsonRedisSerializer

#### 改造实战
研究auto configuration代码后发现我们对于value的序列化在使用JdkSerializationRedisSerializer，需要变成GenericJackson2JsonRedisSerializer

在RedisConfig里面添加CacheManager Bean

```java
    private static final Duration TTL = Duration.ofSeconds(60);
    /**
     * Bean for redis cache manager.
     *
     * @param redisConnectionFactory redis connection factory.
     * @return redis cache manager.
     */
    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory redisConnectionFactory) {
        //return RedisCacheManager.create(redisConnectionFactory);

        val genericJackson2JsonRedisSerializer = new GenericJackson2JsonRedisSerializer();
        StringRedisSerializer stringRedisSerializer = new StringRedisSerializer();

        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig();
        RedisCacheConfiguration redisCacheConfiguration = config
            .serializeKeysWith(RedisSerializationContext.SerializationPair
                                   .fromSerializer(stringRedisSerializer))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                                     .fromSerializer(genericJackson2JsonRedisSerializer))
            .entryTtl(TTL);
        return RedisCacheManager.builder(redisConnectionFactory).cacheDefaults(redisCacheConfiguration).build();
    }
```

### 彩蛋：利用RedisTemplate对外提供缓存服务

```java
public interface CacheManager {
    /**
     * Get the cached value by the specific key.
     * @param key the specific key.
     * @return the cached value.
     */
    Object getValue(String key);

    /**
     * Set the key-value entry into cache.
     * @param key the key of cache entry.
     * @param value the value of cache entry.
     */
    void setValue(String key, Object value);

    /**
     * Set the key-value entry into cache.
     * @param key the key of cache entry.
     * @param value the value of cache entry.
     * @param timeout the key expiration timeout.
     * @param unit must not be {@literal null}.
     */
    void setValueWithTtl(String key, Object value, long timeout, TimeUnit unit);

    /**
     * Delete the value by the specific key.
     * @param key the specific key.
     */
    void delByKey(String key);

}
```

```java
@Service
@Slf4j
public class CacheManagerImpl implements CacheManager {

    private final RedisTemplate<String, Object> redisTemplate;

    public CacheManagerImpl(RedisTemplate<String, Object> redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    @Override
    public Object getValue(String key) {
        val value = redisTemplate.opsForValue().get(key);
        log.debug("From redis - key: {}, value: {}", key, value);
        return value;
    }

    @Override
    public void setValue(String key, Object value) {
        redisTemplate.opsForValue().set(key, value);
    }

    @Override
    public void setValueWithTtl(String key, Object value, long timeout, TimeUnit unit) {
        redisTemplate.opsForValue().set(key, value, 1, TimeUnit.MINUTES);
    }

    @Override
    public void delByKey(String key) {
        redisTemplate.delete(key);
    }
}
```





