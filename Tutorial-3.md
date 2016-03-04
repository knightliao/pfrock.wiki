Tutorial 3 代理服务能力
=======

通常情况下, 我们

### hello world

#### 配置文件

    {
        "servers": [
            {
                "port": 8888,
                "routes": [
                    {
                        "path": "/api",
                        "methods": [
                            "GET"
                        ],
                        "handler": "pfrock_http_plugin",
                        "options": {
                            "handler": "mocks.handler.hello_world.HelloWorldHandler"
                        }
                    }
                ]
            }
        ]
    }
    
