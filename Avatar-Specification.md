# 头像

## 头像提供商  

木瓜的用户可以使用多种头像提供商的服务, 目前包括但不限于以下这些:  

````
|vender         | mod-endpoint                |
+---------------+-----------------------------+
|native(qiniu)  | /profile/upload-avatar      |
|douban         | /profile/use-douban-avatar  |
|gravatar       | /profile/use-gravatar       |
````

具体的参数请参见 javadoc  

## 初始化

头像将在首次对 profile 的任意 update 操作时被写入到 Profile#avatar 中  

## Profile#avatar

该字段是一个标准的带参 URL. 类似于以下格式:

```URL
http://www.gravatar.com/avatar/:key.:format?s=:size
```

其中,  
* `:key` : 用于按用户寻址的id, 通常由服务器端负责写入  
* `:format` : 用于指定格式, 为图片文件后缀名: jpg, png, gif 等
* `:size` : 用于指定大小, 单位像素, 为不带任何其他符号的正整数
* `:quality` : 指定图片压缩质量, 通常只对 jpg 有效

客户端在接收这个字段时应将相应占位符全部替换为实参, 否则无法保证服务提供商可以正确解析请求.  
(理论上)给定的URL只使用http协议, 通过GET方法获取.  
具体的参数根据服务提供商的不同而有所不同.
