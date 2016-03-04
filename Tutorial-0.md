Tutorial 0 目录结构
=======

推荐的目录结构是


    - mocks
        - handler           主要是放动态handler
            - __init__.py
        - static            主要是放静态数据
        - __init__.py
    - __init__.py
    - pfrockfile.json      URL route配置文件   

需要特别注意的是, 由于是python项目, 因此, __init__.py 在文件目录下均是需要此文件的.