Tutorial 3 代理服务能力
=======

在前面的例子里, 我们已经实现了对指定的URL的 静态/动态 mock服务能力.

但是除

### hello world

#### 配置文件

    {
      "servers": [
        {
          "port": 8888,
          "routes": [
            {
              "path": ".*",
              "methods": "any",
              "handler": "pfrock_proxy_plugin",
              "options": {
                "url": "http://www.sov5.com"
              }
            }
          ]
        }
      ]
    }