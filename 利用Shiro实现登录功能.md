## Shiro简介

Refer: https://shiro.apache.org/

### Features



![Shiro Features](https://shiro.apache.org/assets/images/ShiroFeatures.png)

- **Authentication:** Sometimes referred to as ‘login’, this is the act of proving a user is who they say they are.

- **Authorization:** The process of access control, i.e. determining ‘who’ has access to ‘what’.

- **Session Management:** Managing user-specific sessions, even in non-web or EJB applications.

- **Cryptography:** Keeping data secure using cryptographic algorithms while still being easy to use.



### 架构

#### High Level

![High Level](https://shiro.apache.org/assets/images/ShiroBasicArchitecture.png)

- Subject：用户主体

- SecurityManager: Shiro核心， 管理所有的Subject 关联Realm
  - Authentication
  - Authorization
  - Session Management
  - Cache Management
  - Realm coordination
  - Event propagation
  - “Remember Me” Services
  - Subject creation
  - Logout and more.

- Realm： Shiro与加密数据数据的连接桥梁

#### Detail

![Detail Arch](https://shiro.apache.org/assets/images/ShiroArchitecture.png)





## Spring Boot与Shiro开发

### 导入依赖

```xml
        <dependency>
            <groupId>org.apache.shiro</groupId>
            <artifactId>shiro-spring</artifactId>
            <version>1.4.1</version>
        </dependency>
```

### 编写Shiro配置类

#### 定义Realm类

```java
@Component
public class UserRealm extends AuthorizingRealm  {
    public UserRealm() {
    }

    @Override
    protected AuthenticationInfo doGetAuthenticationInfo(AuthenticationToken token) throws AuthenticationException {
        return null;
    }

    @Override
    protected AuthorizationInfo doGetAuthorizationInfo(PrincipalCollection principals) {
        return null;
    }
}
```



#### 定义SecurityManager

```java
    @Bean
    public SecurityManager securityManager(@Qualifier("userRealm") UserRealm userRealm) {
        DefaultWebSecurityManager securityManager = new DefaultWebSecurityManager();
        // 配置 SecurityManager，并注入 shiroRealm
        securityManager.setRealm(userRealm);
        return securityManager;
    }
```

#### 定义Filter

Shiro内置Filter，可以实现权限相关的拦截器

常用Filter：

anon： 无需认证登录可以访问

authc：必须认证才可以访问

user：如果使用rememberMe的功能可以直接访问

perms：该资源必须得到资源权限才可以访问

role：该资源必须得到角色权限才可以访问

| 过滤器简称 | 对应的java类                                                 |
| ---------- | ------------------------------------------------------------ |
| anon       | org.apache.shiro.web.filter.authc.AnonymousFilter            |
| authc      | org.apache.shiro.web.filter.authc.FormAuthenticationFilter   |
| authcBasic | org.apache.shiro.web.filter.authc.BasicHttpAuthenticationFilter |
| perms      | org.apache.shiro.web.filter.authz.PermissionsAuthorizationFilter |
| port       | org.apache.shiro.web.filter.authz.PortFilter                 |
| rest       | org.apache.shiro.web.filter.authz.HttpMethodPermissionFilter |
| roles      | org.apache.shiro.web.filter.authz.RolesAuthorizationFilter   |
| ssl        | org.apache.shiro.web.filter.authz.SslFilter                  |
| user       | org.apache.shiro.web.filter.authc.UserFilter                 |
| logout     | org.apache.shiro.web.filter.authc.LogoutFilter               |



```java
    /**
     * ShiroFilterFactoryBean
     */
    @Bean
    public ShiroFilterFactoryBean shiroFilterFactoryBean(SecurityManager securityManager) {
        val shiroFilterFactoryBean = new ShiroFilterFactoryBean();
        shiroFilterFactoryBean.setSecurityManager(securityManager);
        val filterChainDefinitionMap = new LinkedHashMap<String, String>(); // order
        filterChainDefinitionMap.put("/v1.0/session", "anon");
        filterChainDefinitionMap.put("/**", "authc");
        shiroFilterFactoryBean.setFilterChainDefinitionMap(filterChainDefinitionMap);
        return shiroFilterFactoryBean;
    }
```

### 用户登录

UserManagerImpl login

```java
    @Override
    public void login(String username, String password) {
        // Get Subject
        val subject = SecurityUtils.getSubject();

        // Generate Token
        val token = new UsernamePasswordToken(username, password);

        subject.login(token);
    }
```

SessionController

```java
@RestController
@RequestMapping("v1.0/session")
public class SessionControllerV1 {
    @Autowired
    private UserInfoManager userInfoManager;

    @PostMapping()
    public String login(@RequestParam("username") String username,
                                         @RequestParam("password") String password) {

        userInfoManager.login(username, password);

        return "success";
    }
}
```

UserRealm doGetAuthenticationInfo

```java
@Override
protected AuthenticationInfo doGetAuthenticationInfo(AuthenticationToken token) throws AuthenticationException {
    String username = (String) token.getPrincipal();
    String password = new String((char[]) token.getCredentials());

    if (username == null || username.isEmpty() || !username.equals("hardcore")) {
        throw new UnknownAccountException("unknown");
    }
    if (!password.equals("hardcore")) {
        throw new IncorrectCredentialsException("password is invalid");
    }
    return new SimpleAuthenticationInfo(username, password, null, this.getName());
}
```

## Login过程源码分析



## 连接数据库

从数据库中获取信息

doGetAuthenticationInfo中通过userManager

```java
String username = (String) token.getPrincipal();
        String password = new String((char[]) token.getCredentials());

        val userInfo = userInfoManager.getUserInfoByUserId(1L);

        if (!password.equals(userInfo.getPassword())) {
            throw new IncorrectCredentialsException("password is invalid");
        }
        return new SimpleAuthenticationInfo(userInfo.getUsername(), userInfo.getPassword(), null, this.getName());
```

```json
POST http://localhost:8080/users/login
{
	"username": "zg",
	"password": "123456,
}

Output: success
```

