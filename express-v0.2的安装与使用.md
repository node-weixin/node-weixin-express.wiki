## demo

为了方便了解express能做什么，现在已经可以通过网站很直接的察看demo信息了。

[demo](http://express.ngrok.t1bao.com/)

对于ID是1000的公共号来说，他的访问地址是：

[http://xxx.com/appId/config/app](http://express.ngrok.t1bao.com/1000/config/app)

## 安装

```sh
$ npm install --g node-weixin-express
```

## 需安装npm3

npm 的版本要大于3,否则无法正常运行。

因为settings, sessions是通过npm包进行共享的，npm3以下的npm包无法实现这一功能。

所以如果没有安装npm3，需要升级到npm3。

命令如下：

```sh
$ npm install -g npm
```
## 使用说明

安装后在命令行会多出一个命令:

```sh
weixin
```
注意：这里的命令名是weixin，不是node-weixin-express

### 查看命令

```sh
$ weixin --help
```

不需要再写代码，可以直接通过命令执行。

端口port默认是3333,需要配置HTTP代理才能更好的工作
  >如果没有代理服务器，请将port指定为80，以防微信验证无法通过。


### 参数说明：

```sh
--port port         //服务器侦听的端口
--host oauthHost    //进行Oauth验证的主机域名
--config file       //配置文件的相对或者绝对路径
```

开启服务器之后需要输入appId,然后进入参数匹配页面手动进行匹配，即可。

### 启动方式

```sh
$ weixin --port 80
$ weixin --port 8080 --host www.node-weixin.com
$ weixin --port 8080 --host www.node-weixin.com --config config.json
```

#### config 文件的格式
参考： [格式](https://github.com/node-weixin/node-weixin-express/wiki/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E6%A0%BC%E5%BC%8F)
