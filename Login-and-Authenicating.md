# 登录和API签名方法

## 单点登录实现(× 已放弃使用)  
1. 取得服务器端参数, 其中包括签名密钥的长度 len            
2. 输入明文密码 pass  
3. 获得 RSA 密钥 m,e  
4. 生成小于等于 len 的二进制数据 secret  
5. 加密 pass'=encrypt(pass.getBytes("utf-8"), m, e), secret'=encrypt(secret, m, e)  
6. 传递的参数是 原有的uid, pass', secret'  
7. 验证 pass' , 如正确返回 uid 对应的 user 对象  
  
## 多点登录实现  
1. 输入明文密码 plain  
2. 获得 RSA 密钥 m,e  
3. **客户端生成 RSA 密钥 m',d',e'**  
4. 加密 pass'=encrypt(pass.getBytes("utf-8"), m, e)  
5. 传递的参数是 原有的uid, pass', m', e'  
6. 服务器验证 pass', 如正确返回 uid 对应的 user 对象, 以及 secret'=encrypt(secret, m', e')  
   其中 secret 是之前约定的 secret  

* 在 `src/test/user/Login.java` 提供了样例代码, 使用以下命令执行演示:  

  ````Bash
  vim src/muuga.public.properties
  # 修改 src/muuga.public.properties : muuga.server.api.baseurl 的属性为待测试的API基址
  ant build-all  
  ant run -Drun.main=test.user.Login
  ````
  
## 签名实现  
1. 参数按 key 的字典序排序  
2. `byte[] tmp=(k1+v1+k2+v2+...+sign).getBytes("utf-8")`  
3. `s=md5(tmp)`  
4. 传递给服务器参数: `k1=v1&k2=v2&...&s=:s` (顺序不敏感)  

* 在 `src/test/authorize/Sign.java` 提供了样例代码, 使用以下命令执行演示:

  ````Bash
  vim src/muuga.public.properties
  # 修改 src/muuga.public.properties : muuga.server.api.baseurl 的属性为待测试的API基址
  ant build-all  
  ant run -Drun.main=test.authorize.Sign
  ````
