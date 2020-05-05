## API接口设计

REST: Representational State Transfer（表述性状态转移）

http://en.wikipedia.org/wiki/Representational_state_transfer



参考资料：https://github.com/Microsoft/api-guidelines/blob/vNext/Guidelines.md

### URL的结构

- 易于理解和组织

- 如果是REST API不要出现动词，url里应该都是对资源的描述

- 个人建议最好带版本控制信息

```json
https://api.hardcore.com/v1.0/users/12

https://api.hardcore.com/v1.0/users/fetch/12


https://api.hardcore.com/v1.0/users/register
https:///api.hardcore.com/v1.0/sessions
```


### 支持的方法 ###

| Method  | Description                                                  | Is Idempotent |
| ------- | ------------------------------------------------------------ | ------------- |
| GET     | Return the current value of an object                        | True          |
| PUT     | Replace an object, or create a named object, when applicable | True          |
| DELETE  | Delete an object                                             | True          |
| POST    | Create a new object based on the data provided, or submit a command | False         |
| HEAD    | Return metadata of an object for a GET response. Resources that support the GET method MAY support the HEAD method as well | True          |
| PATCH   | Apply a partial update to an object                          | False         |
| OPTIONS | Get information about a request; see below for details.      | True          |

- GET /tickets - Retrieves a list of tickets
- GET /tickets/12 - Retrieves a specific ticket
- POST /tickets - Creates a new ticket
- PUT /tickets/12 - Updates ticket #12
- PATCH /tickets/12 - Partially updates ticket #12
- DELETE /tickets/12 - Deletes ticket #12



#### 幂等 

f(x) = f(f(X))

绝对值 abs(x) = abs(abs(x))

一次请求和多次请求某个资源应该具有同样的副作用

##### GET 

获取资源，不应有副作用 幂等

强调的是相同的副作用，而不是GET的结果相同

HEAD本质和GET一样

GET https://api.hardcore.com/resources/lastest

##### POST

创建资源，执行动作，有副作用 不是幂等

POST https://api.hardcore.com/resources/

https://api.hardcore.com/resources/1

https://api.hardcore.com/resources/2

##### DELETE

删除资源，有副作用，但还是会满足幂等性

DELETE https://api.hardcore.com/resources/123

删掉id为123的资源

##### PUT

更新操作，也是有副作用，满足幂等性

PUT https://api.hardcore.com/resources/123

更新id为123的资源

### Standard request headers

### Standard response headers



### Response格式

#### 基本要求

- JSON属性应该用camelCased
- Service应该将JSON作为默认编码
- Service必须要支持application/json，并且将application/json作为默认response format

```json
{
  "user": {
    "id": 1,
    "name": "hardcore"
  }
}
```



#### 错误请求的Response

一定要用HTTP status code

最简单的三类：

- OK 200

- Client side error：4XX
- Service side error： 5XX



```json
{
  "error": {
    "code": "BadArgument",
    "message": "Multiple errors in ContactInfo data",
    "target": "ContactInfo",
    "details": [
      {
        "code": "NullValue",
        "target": "PhoneNumber",
        "message": "Phone number must not be null"
      },
      {
        "code": "NullValue",
        "target": "LastName",
        "message": "Last name must not be null"
      },
      {
        "code": "MalformedValue",
        "target": "Address",
        "message": "Address is not valid"
      }
    ]
  }
}
```

##### ErrorResponse : Object

| Property | Type  | Required | Description       |
| -------- | ----- | -------- | ----------------- |
| `error`  | Error | ✔        | The error object. |

##### Error : Object

| Property     | Type       | Required | Description                                                  |
| ------------ | ---------- | -------- | ------------------------------------------------------------ |
| `code`       | String     | ✔        | One of a server-defined set of error codes.                  |
| `message`    | String     | ✔        | A human-readable representation of the error.                |
| `target`     | String     |          | The target of the error.                                     |
| `details`    | Error[]    |          | An array of details about specific errors that led to this reported error. |
| `innererror` | InnerError |          | An object containing more specific information than the current object about the error. |

##### InnerError : Object

| Property     | Type       | Required | Description                                                  |
| ------------ | ---------- | -------- | ------------------------------------------------------------ |
| `code`       | String     |          | A more specific error code than was provided by the containing error. |
| `innererror` | InnerError |          | An object containing more specific information than the current object about the error. |

##### Examples

```json
{
  "error": {
    "code": "BadArgument",
    "message": "Previous passwords may not be reused",
    "target": "password",
    "innererror": {
      "code": "PasswordError",
      "innererror": {
        "code": "PasswordDoesNotMeetPolicy",
        "minLength": "6",
        "maxLength": "64",
        "characterTypes": ["lowerCase","upperCase","number","symbol"],
        "minDistinctCharacterTypes": "2",
        "innererror": {
          "code": "PasswordReuseNotAllowed"
        }
      }
    }
  }
}
```

ErrorResponse:

```json
HttpStatusCode

Body:
{
  "statusCode":  404, //optional
  "message": "" // must
  "errorCode": "PASSWORD_INVALID", 
  "action": "",
  "details": [
   {},
	 {}
  ]
}
```
