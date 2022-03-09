# luajit和lua的不同

* HOOKCALL会在调用c函数之前进入,但是退出C函数的时候不会触发HOOKRET
* 函数的尾调用不会触发HOOKRET
* debug.info在当前函数是lua Main的情况下,luajit提供真实的行号`currentline`,但是lua是0