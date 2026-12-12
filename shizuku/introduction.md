#介绍

Shizuku可以帮助普通应用直接使用带有adb/root权限的系统API，并通过app_process启动Java进程。

水祖这个名字来自[一个角色](https://danbooru.donmai.us/posts/3553474).

##静祖为什么会出生？

静祖的诞生有两个主要目的。

1.提供使用系统API的方便方法
2.方便开发一些只需要adb权限的应用

##水祖与“老派”法

###“老派”方法

例如，要启用/禁用组件，某些需要root权限的应用程序将执行`PM禁用`直接进入`su`.

1.执行`Su`
2.执行`PM禁用`
3.(pre-Pie)使用app_process([请看这里](https://android.googlesource.com/platform/frameworks/base/+/oreo-release/cmds/pm/pm))
4.(Pie+)执行本机程序`CMD` ([请看这里](https://android.googlesource.com/platform/frameworks/native/+/pie-release/cmds/cmd/))
5.对参数进行处理，通过绑定器与系统服务器交互，对结果进行处理，输出文本结果。

每个“Execute”都意味着一个新进程的创建，su内部使用套接字与su守护进程交互，在这个过程中消耗了大量的时间和性能(有些设计不好的应用甚至会执行`Su` **every time**对于每个命令)

The disadvantages of this type of method are:

1. **Extremely slow**
2. Need to process the text to get the result
3. Features are subject to available commands
4. Even if adb has sufficient permissions, the app requires root privileges to run

### Shizuku method

The Shizuku app will direct the user to run a process (Shizuku service process) using root or adb.

1. When the app process starts, the Shizuku service process sends the binder to the app process.
2. The app interacts with the Shizuku service through the binder, and the Shizuku service process interacts with the system server through the binder.

The advantages of Shizuku are:

1. Minimal extra time and performance consumption
2. It is almost identical to the direct invocation API experience (app developers only need to add a small amount of code)
