# 概述
ActivityManagerService(AMS)负责管理系统中四大组件的启动、切换、调度及应用进程管理和调度等工作，其职责与操作系统中的进程管理和调度模块类似。
# 重要成员变量及内部类
1. 线程类
* KillHandler
* UiHandler
* MainHandler
2. 系统服务
* Membinder

核心：ActivityManagerService.dumpApplicatioinMemoryUsage()
* GraphicsBinder

核心：ActivityManagerService.dumpGraphicsHardwareUsage()
* DbBinder

核心：ActivityManagerService.dumpDbInfo()
* CpuBinder

核心：ActivityManagerService.ProcessCpuTracker
3. 成员变量
* ProcessCpuTracker mProcessCpuTracker

用于收集每个进程处理ANR、电池等CPU使用
* Thread mProcessCpuThread

运行时CPU使用收集线程
* 广播相关

  a. mBroadcastQueues(BroadcastQueue[])

  b. mFgBroadcastQueue(BroadcastQueue)

  c. mBgBroadcastQueue(BroadcastQueue)

  d. mLastBroadcastStats(BroadcastStats)

  e. mCurBroadcastStats(BroadcastStats)
# 进程管理
在AMS中，和进程管理有关的函数只有两个， 分别是updateLruProcessLocked()和updateOomAdjLocked()。
1. updateOomAdjLocked()