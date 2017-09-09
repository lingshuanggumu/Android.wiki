# 概述
ActivityManagerService(AMS)负责管理系统中四大组件的启动、切换、调度及应用进程管理和调度等工作，其职责与操作系统中的进程管理和调度模块类似。
# 重要成员变量及内部类
1. 线程类
* KillHandler
* UiHandler
* MainHandler
2. 系统服务
* Membinder
* GraphicsBinder
* DbBinder
* CpuBinder