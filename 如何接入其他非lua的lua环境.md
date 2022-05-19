## 1. 不兼容lua原生的-e命令的环境
如果能修改兼容-e命令,在环境中执行指定lua代码段,请转到下面

如果不能修改源码的,则使用attach来连接调试器即可
## 2. 兼容lua原生-e命令的环境
以下以busted测试框架为例
```json
     {
            "type": "lua",
            "request": "launch",
            "name": "Debug",
            "program": "${workspaceFolder}/t/save-database.lua",
            "luaexe": "resty",
            "luaArch": "arm64",
            "luaVersion": "jit",
            "path": "${workspaceFolder}/?.lua",
            "cpath": "${workspaceFolder}/?.so"
        }
```
主要设置luaexe,luaArch,luaVersion三个参数即可