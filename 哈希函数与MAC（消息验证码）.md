### 需要包含的头文件

```c++
#include"hash"
```

### 哈希函数

实现的哈希函数包括SHA1，SHA256，SHA512，SHA3_256，SM3。以MD5为例进行演示，其余类似.

```c++
//初始化
MD5 m;
MD5 m("apple");
//更新
string message = "helloworld";
m.update(message);
//计算摘要
//如果是第一种初始化，那么计算的是"helloworld"的摘要；如果是第二种初始化，那么计算的是"apple"+"helloworld"的摘要
string digest = m.hexdigest();
```

### MAC（消息验证码）

实现的MAC有HMAC和CMAC两种。

#### 1.HMAC

- 初始化

```c++
string key = "apple";//密钥为"apple"
string message = "helloworld";//消息为"helloworld"
HMAC h(key,message);//默认使用md5

//也可以自己指定哈希函数，可以从"SHA1,"SHA256","SHA512","SM3","SHA3_256"中选择一个
string method = "SHA1";
HMAC h(key,message,method);
```

- 更新消息

```c++
string msg = "_hello";
h.update(msg);//此时消息为"helloworld"+"_hello"
```

- 计算并验证摘要

```c++
string digest = h.hexdigest();
//如果is_true为真，则验证通过；否则验证失败
bool is_true = h.hexverify(digest);
```

#### 2.CMAC

- 初始化

```c++
string message = "helloworld";//消息为"helloworld"
CMAC c(key);//第一种初始化
CMAC c(key,message);//第二种初始化
```



- 更新消息

```c++
string msg = "_hello";
c.update(msg);//如果使用第一种初始化，此时消息为"_hello"；如果使用第二种初始化，此时消息为"helloworld"+"_hello"
```



- 计算并验证摘要

```c++
string digest = c.hexdigest();
//如果is_true为真，则验证通过；否则验证失败
bool is_true = c.hexverify(digest);
```



