## JSR-107

JCache主要定义了5个接口来规范缓存的生命周期

- **CachingProvider**：可制定建立、配置、获取和管理控制多个CacheManager
- **CacheManager**：管理多个Cache，制定建立，配置，请求机制，只有一个对应的CacheProvider
- **Cache**：类似于Map的数据结构，临时存储以key为索引的值，对缓存操作，只有一个对应的CacheManager
- **Entry**：存储在Cache中的key-value对
- **Expiry**: 为每个存在Cache中的条目定义一个有效期，超过这个有效期，条目就变为过期状态

## Spring缓存抽象

- Spring支持使用JCache简化开发

- Spring提供的Cache服务是`an abstraction (not a cache implementation) `

- 两个重要接口: `org.springframework.cache.Cache`和`org.springframework.cache.CacheManager`
  - Cache接口：定义各种常用缓存操作
  - CacheManager接口：定义缓存管理器规范，用于存放获取cache
- Spring也提供一些Cache和CacheManager接口的具体实现
- 使用缓存抽象的两点注意：
  - 缓存声明：确定需要缓存的方法及其策略
  - 缓存配置：如何在cache中存储和读取数据

## 重要的缓存注解

- `@Cacheable`: Triggers cache population. - 将数据保存到缓存
- `@CacheEvict`: Triggers cache eviction. - 触发从缓存中删除数据
- `@CachePut`: Updates the cache without interfering with the method execution. - 既调用方法，又缓存数据
- `@Caching`: Regroups multiple cache operations to be applied on a method. - 可以同时应用多个其他注解
- `@CacheConfig`: Shares some common cache-related settings at class-level. - 类级别的注解，允许共享缓存配置



| Spring                         | JSR-107           | Remark                                                       |
| :----------------------------- | :---------------- | :----------------------------------------------------------- |
| `@Cacheable`                   | `@CacheResult`    | Fairly similar. `@CacheResult` can cache specific exceptions and force the execution of the method regardless of the content of the cache. |
| `@CachePut`                    | `@CachePut`       | While Spring updates the cache with the result of the method invocation, JCache requires that it be passed it as an argument that is annotated with `@CacheValue`. Due to this difference, JCache allows updating the cache before or after the actual method invocation. |
| `@CacheEvict`                  | `@CacheRemove`    | Fairly similar. `@CacheRemove` supports conditional eviction when the method invocation results in an exception. |
| `@CacheEvict(allEntries=true)` | `@CacheRemoveAll` | See `@CacheRemove`.                                          |
| `@CacheConfig`                 | `@CacheDefaults`  | Lets you configure the same concepts, in a similar fashion.  |

## SpringBoot缓存使用

### 添加依赖

```xml
<!-- spring boot cache support -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

### 核心代码浏览

本部分请看视频

### 基本注解实验

本部分请看视频

开启缓存：@EnableCaching

使用@Cacheable， @CachePut， @CacheEvict等注解

## Reference

1. Spring官方文档：https://docs.spring.io/spring/docs/current/spring-framework-reference/integration.html#cache
2. JSR 107: JCACHE - Java Temporary Caching API: https://www.jcp.org/en/jsr/detail?id=107