### 需要包含的头文件

```c++
#include"AES.h"
#include"RSA.h"
```

### AES

#### 1.初始化

- ``key``为AES的密钥，长度为16字节（即：key的类型为unsigned char[16]，或者是大小不超过16的string）。
- ``mode``为AES加密模式，可选的值有:``"ECB"``,``"CBC"``,``"CFB"``,``"CTR"``,``"OFB"``。
- ``IV``为CBC和CFB模式中的初始向量，长度为16字节（即：IV的类型为unsigned char[16]，或者是大小不超过16的string）。
- ``nonce``为CTR模式中的初始值，长度为8字节（即：nonce的类型为unsigned char[8]，或者是大小不超过8的string）。
- 如果不指定IV和nonce，那么程序会随机选择一个值。

```c++
	AES(unsigned char* key, string mode);

	AES(unsigned char* key, string mode,unsigned char* IV);
	//令ctr_mode=true，否则会与上一个构造函数混淆。
	AES(unsigned char* key, string mode, unsigned char* nonce,bool ctr_mode);

	AES(string key, string mode);

	AES(string key, string mode, unsigned char* IV);
	//令ctr_mode=true，否则会与上一个构造函数混淆。
	AES(string key, string mode, unsigned char* nonce, bool ctr_mode);

	AES(string key, string mode, string IV);

	AES(string key, string mode, string nonce, bool ctr_mode);
```

#### 2.加解密

- 示例程序

```c++
//初始化,令密钥为“private key”，加密模式为CBC模式
string key = "private key";
string mode = "CBC";
AES a(key,mode);
//加解密的过程
vector<unsigned char>cipher = a.encrypt("helloworld");//加密
string plain = a.decrypt(cipher);//解密
```

- 需要注意的是：密文的类型为``vector<unsigned char>``，明文的类型为``string``

### RSA

- 实例程序

```c++
//初始化
RSA r;
r.generate(1024);//随机生成公私钥，大整数n的位数为1024位

//加解密
LargeInt cipher = r.encrypt("helloworld");//加密
string plain = r.decrypt(cipher);//解密
```

- 需要注意的是：密文的类型为``LargeInt``，明文的类型为``string``

- 当然，除了随机生成公私钥之外，还可以人为的选择素数p和q。至于加解密的过程，和上面一致。

```c++
RSA r;
LargeInt p = 17;
LargeInt q = 5;
r.import_p_q(p,q);
```

- 导出公私钥

```c++
pair<LargeInt,LargeInt> ne= r.export_public_key();//导出(n,e)
pair<LargeInt,LargeInt> nd= r.export_private_key();//导出(n,d)
```



