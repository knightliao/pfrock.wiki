Tutorial pfrock命令介绍
=======

### 默认情况
    
    ➜  demo git:(master) ✗ pfrockpy
       _ (`-.            _  .-')                          .-. .-')
      ( (OO  )          ( \( -O )                         \  ( OO )
     _.`     \   ,------.,------.  .-'),-----.    .-----. ,--. ,--.
    (__...--''('-| _.---'|   /`. '( OO'  .-.  '  '  .--./ |  .'   /
     |  /  | |(OO|(_\    |  /  | |/   |  | |  |  |  |('-. |      /,
     |  |_.' |/  |  '--. |  |_.' |\_) |  |\|  | /_) |OO  )|     ' _)
     |  .___.'\_)|  .--' |  .  '.'  \ |  | |  | ||  |`-'| |  .   \
     |  |       \|  |_)  |  |\  \    `'  '-'  '(_'  '--'\ |  |\   \
     `--'        `--'    `--' '--'     `-----'    `-----' `--' '--'
    pfrock version 0.2.2
    [I 2016-03-04 17:24:29,434 pfrock.core MainThread __init__:19] started server 8888 with autoreload mode
    [I 2016-03-04 17:24:30,912 pfrock.web MainThread web:33] 304 GET /api1/json (127.0.0.1) 9.47ms
    [I 2016-03-04 17:24:31,131 pfrock.web MainThread web:33] 304 GET /api1/json (127.0.0.1) 0.76ms

具有自动 reload 能力
    
### -d debug

    ➜  demo git:(master) ✗ pfrockpy -d
       _ (`-.            _  .-')                          .-. .-')
      ( (OO  )          ( \( -O )                         \  ( OO )
     _.`     \   ,------.,------.  .-'),-----.    .-----. ,--. ,--.
    (__...--''('-| _.---'|   /`. '( OO'  .-.  '  '  .--./ |  .'   /
     |  /  | |(OO|(_\    |  /  | |/   |  | |  |  |  |('-. |      /,
     |  |_.' |/  |  '--. |  |_.' |\_) |  |\|  | /_) |OO  )|     ' _)
     |  .___.'\_)|  .--' |  .  '.'  \ |  | |  | ||  |`-'| |  .   \
     |  |       \|  |_)  |  |\  \    `'  '-'  '(_'  '--'\ |  |\   \
     `--'        `--'    `--' '--'     `-----'    `-----' `--' '--'
    pfrock version 0.2.2
    [D 2016-03-04 17:24:47,847 pfrock.routes MainThread routes:76] add : /api1/json FrockStaticFileHandler {'path': u'mocks/static/a.json', 'methods': [], 'headers': {'Content-Type': 'application/json'}}
    [D 2016-03-04 17:24:47,847 pfrock.routes MainThread routes:76] add : /api1/(.*) FrockStaticDirHandler {'path': u'mocks/static', 'methods': []}
    [D 2016-03-04 17:24:47,848 pfrock.routes MainThread routes:76] add : /api HelloWorldHandler {u'query': u'1!', u'handler': u'mocks.handler.hello_world.HelloWorldHandler', 'methods': [u'GET'], u'pageno': 1}
    [D 2016-03-04 17:24:47,852 pfrock.routes MainThread routes:76] add : .* ProxyHandler {'header_host': '', 'proxy_url': u'http://www.sov5.com', 'methods': []}
    [I 2016-03-04 17:24:47,852 pfrock.core MainThread __init__:19] started server 8888 with autoreload mode
    [I 2016-03-04 17:24:50,530 pfrock.web MainThread web:30] 304 GET /api1/json (127.0.0.1) 8.04ms
     HTTPServerRequest(protocol='http', host='127.0.0.1:8888', method='GET', uri='/api1/json', version='HTTP/1.1', remote_ip='127.0.0.1', headers={'Accept-Language': 'en-US,en;q=0.8,zh-CN;q=0.6,zh;q=0.4', 'Accept-Encoding': 'gzip, deflate, sdch', 'If-Modified-Since': 'Wed, 24 Feb 2016 06:20:04 GMT', 'Host': '127.0.0.1:8888', 'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8', 'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/48.0.2564.116 Safari/537.36', 'Connection': 'keep-alive', 'Cookie': '_xsrf=2|ec1999d4|dec668c97ecccf98dcef35fc628185a0|1457068187; traid=c18ddb24101f462d823536257ae5c834; Hm_lvt_ae82c603610e17a7408f7d3478e7a0b3=1457071059; Hm_lpvt_ae82c603610e17a7408f7d3478e7a0b3=1457082672', 'Cache-Control': 'max-age=0', 'Alexatoolbar-Alx_ns_ph': 'AlexaToolbar/alxg-3.3', 'If-None-Match': '"86c7c86b7aa49fde558ba26bf1182798"', 'Upgrade-Insecure-Requests': '1'})

具有自动 reload 能力, 并且会打印 debug 日志

### -w 无法自动reload

    ➜  demo git:(master) ✗ pfrockpy -w
       _ (`-.            _  .-')                          .-. .-')
      ( (OO  )          ( \( -O )                         \  ( OO )
     _.`     \   ,------.,------.  .-'),-----.    .-----. ,--. ,--.
    (__...--''('-| _.---'|   /`. '( OO'  .-.  '  '  .--./ |  .'   /
     |  /  | |(OO|(_\    |  /  | |/   |  | |  |  |  |('-. |      /,
     |  |_.' |/  |  '--. |  |_.' |\_) |  |\|  | /_) |OO  )|     ' _)
     |  .___.'\_)|  .--' |  .  '.'  \ |  | |  | ||  |`-'| |  .   \
     |  |       \|  |_)  |  |\  \    `'  '-'  '(_'  '--'\ |  |\   \
     `--'        `--'    `--' '--'     `-----'    `-----' `--' '--'
    pfrock version 0.2.2
    [I 2016-03-04 17:25:28,962 pfrock.core MainThread __init__:19] started server 8888
    [I 2016-03-04 17:25:31,213 pfrock.web MainThread web:33] 304 GET /api1/json (127.0.0.1) 13.14ms
