## Swagger 简介 ##
Automated JSON API documentation for API's built with Spring

http://springfox.github.io/springfox/
## 集成 Swagger2 ##

### 添加依赖 ###
```xml
        <!--Swagger-UI API doc generator-->
        <dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-swagger2</artifactId>
            <version>2.7.0</version>
        </dependency>
        <dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-swagger-ui</artifactId>
            <version>2.7.0</version>
        </dependency>
```
### 添加配置 ###

#### SpringFoxConfig ####
Refer: http://springfox.github.io/springfox/docs/current/#configuration-explained

```java
@Configuration
@EnableSwagger2
public class SpringFoxConfig {

    /**
     * The bean for Docket.
     * @return Docket bean instance.
     */
    @Bean
    public Docket api() {
        return new Docket(DocumentationType.SWAGGER_2)
            .select()
            .apis(RequestHandlerSelectors.any())
            .paths(PathSelectors.any())
            .build();
    }

}

```

#### ShiroConfig ####
添加相应url路径

```java
        //swagger related url.
        shiroFilterDefinitionMap.put("/swagger-ui.html/**", "anon");
        shiroFilterDefinitionMap.put("/swagger-resources/**", "anon");
        shiroFilterDefinitionMap.put("/v2/**", "anon");
        shiroFilterDefinitionMap.put("/webjars/**", "anon");
```

## 验证 ##

http://localhost:8080/swagger-ui.html 
