Tutorial 1 静态配置服务能力
=======

通过简单配置 URL配置 和 数据配置文件, 就可以实现 强大的静态mock功能

这里以 https://github.com/knightliao/pfrock-demos/tree/master/demos/static-demo 为demo

### 静态文件

    {
        "servers": [
            {
                "port": 8888,
                "routes": [
                    {
                        "path": "/api2/json",
                        "handler": "pfrock_static_plugin",
                        "options": {
                            "file": "mocks/static/b.json"
                        }
                    }
                ]
            }
        ]
    }


#### 说明 

该配置文件意味着

127.0.0.1:8888/api2/json 请求的是 mocks/static/b.json 该文件

注意: 由于 b.json 是以 .json 文件格式结尾, 因此返回的是 Content-Type: application/json

#### 实践:

    ➜  demo git:(master) curl -v 'http://localhost:8888/api2/json'
    *   Trying 127.0.0.1...
    * Connected to localhost (127.0.0.1) port 8888 (#0)
    > GET /api2/json HTTP/1.1
    > Host: localhost:8888
    > User-Agent: curl/7.43.0
    > Accept: */*
    >
    < HTTP/1.1 200 OK
    < Content-Length: 18
    < Accept-Ranges: bytes
    < Server: TornadoServer/4.3
    < Last-Modified: Fri, 04 Mar 2016 06:11:58 GMT
    < Etag: "490c5891e488305f6739622b80b284f6"
    < Date: Fri, 04 Mar 2016 07:59:14 GMT
    < Content-Type: application/json
    <
    {
        "b": "bbb"
    * Connection #0 to host localhost left intact
    }%

### 静态目录

    {
        "servers": [
            {
                "port": 8888,
                "routes": [
                    {
                        "path": "/api3/(.*)",
                        "handler": "pfrock_static_plugin",
                        "options": {
                            "dir": "mocks/static"
                        }
                    }
                ]
            }
        ]
    }
    
#### 说明 

该配置文件意味着

127.0.0.1:8888/api3/(.*) 请求的是 mocks/static 目录的文件

例如, 127.0.0.1:8888/api3/b.json 请求的是 mocks/static/b.json

#### 实践:

    ➜  demo git:(master) ✗ curl -v 'http://localhost:8888/api3/b.json'
    *   Trying 127.0.0.1...
    * Connected to localhost (127.0.0.1) port 8888 (#0)
    > GET /api3/b.json HTTP/1.1
    > Host: localhost:8888
    > User-Agent: curl/7.43.0
    > Accept: */*
    >
    < HTTP/1.1 200 OK
    < Content-Length: 18
    < Accept-Ranges: bytes
    < Server: TornadoServer/4.3
    < Last-Modified: Fri, 04 Mar 2016 06:11:58 GMT
    < Etag: "490c5891e488305f6739622b80b284f6"
    < Date: Fri, 04 Mar 2016 08:04:42 GMT
    < Content-Type: application/json
    <
    {
        "b": "bbb"
    * Connection #0 to host localhost left intact
    }% 

### 嵌套配置

支持将 静态文件/静态目录 的配置嵌套起来写

    {
        "servers": [
            {
                "port": 8888,
                "routes": [
                    {
                        "path": "/api1/(.*)",
                        "handler": "pfrock_static_plugin",
                        "options": {
                            "routes": [
                                {
                                    "path": "json",
                                    "file": "mocks/static/a.json"
                                },
                                {
                                    "path": "json2",
                                    "file": "mocks/static/a.json",
                                    "headers": {
                                        "Content-Type": "application/json"
                                    }
                                },
                                {
                                    "path": "html",
                                    "file": "mocks/static/a.html",
                                    "headers": {
                                        "Content-Type": "text/html; charset=UTF-8"
                                    }
                                },
                                {
                                    "dir": "mocks/static"
                                }
                            ],
                            "headers": {
                                "Content-Type": "application/json",
                                "Cache-Control": "no-cache"
                            }
                        }
                    }
                ]
            }
        ]
    }

#### 说明 

该配置文件意味着

    127.0.0.1:8888/api1/json --> mocks/static/a.json 文件  , 这里没有指定返回类型, 继承了父节点的 {u'Content-Type': 'application/json', u'Cache-Control': u'no-cache'}} 
    127.0.0.1:8888/api1/json2 --> mocks/static/a.json 文件 , 并且明确指定要求返回类型是 json
    127.0.0.1:8888/api1/html --> mocks/static/a.html 文件 , 并且明确指定要求返回类型是 text/html
    
例如, 127.0.0.1:8888/api3/b.json 请求的是 mocks/static/b.json