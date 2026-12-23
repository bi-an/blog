---
title: 守护进程
date: 2026-12-23 05:33:02
categories: process
tags:
 - process
 - deamon
---

## 守护进程的特征

让我们看看常见的守护进程

```bash
ps -axj
```

其中，
- `-a`：显示由其他用户所拥有的进程的状态；
- `-x`：显示没有控制终端的进程状态；
- `-j`：显示与作业有关的信息。

输出类似于


```
UID      PID    PPID   PGID   SID    TTY  CMD
root     1      0      1      1      ?    /sbin/init
root     2      0      0      0      ?    [kthreadd]
root     3      2      0      0      ?    [ksoftirqd/0]
root     6      2      0      0      ?    [migration/0]
root     7      2      0      0      ?    [watchdog/0]
root     21     2      0      0      ?    [cpuset]
root     22     2      0      0      ?    [khelper]
root     26     2      0      0      ?    [sync_supers]
root     27     2      0      0      ?    [bdi-default]
root     29     2      0      0      ?    [kblockd]
root     35     2      0      0      ?    [kswapd0]
root     49     2      0      0      ?    [scsi_eh_0]
root     256    2      0      0      ?    [jbd2/sda5-8]
root     257    2      0      0      ?    [ext4-dio-unwrit]
syslog   847    1      843    843    ?    rsyslogd -c5
root     906    1      906    906    ?    /usr/sbin/cupsd -F
root     1037   1      1037   1037   ?    /usr/sbin/inetd
root     1067   1      1067   1067   ?    cron
daemon   1068   1      1068   1068   ?    atd
root     8196   1      8196   8196   ?    /usr/sbin/sshd -D
root     13047  2      0      0      ?    [kworker/1:0]
root     14596  2      0      0      ?    [flush-8:0]
root     26464  1      26464  26464  ?    rpcbind -w
statd    28490  1      28490  28490  ?    rpc.statd -L
root     28553  2      0      0      ?    [rpciod]
root     28554  2      0      0      ?    [nfsiod]
root     28561  1      28561  28561  ?    rpc.idmapd
root     28761  2      0      0      ?    [lockd]
root     28764  2      0      0      ?    [nfsd]
root     28775  1      28775  28775  ?    /usr/sbin/rpc.mountd --manage-gids
```

- **内核进程**：父进程 ID 一般为 0 ，在 `ps` 的显示中，命令名以方括号表示。作为系统引导装入过程的一部分而启动。通常存在于系统的整个生命周期中。以超级用户特权运行，无控制终端，无命令行。
  > 在现代 Linux 内核中，这些内核进程通常被称为**内核线程**（Kernel Thread）。它们由内核创建和管理，拥有自己的 task_struct 和内核栈，但没有独立的普通用户地址空间，只执行内核代码。每个内核线程本身是一个独立的执行流。
- `init`：特殊的用户进程。父进程 ID 为 0 。系统引导装入时启动。
- `kthreadd`：内核进程，用于创建其他内核进程。故表现为其他内核进程的父进程。
- 对于需要在进程上下文中执行工作但却不被用户进程上下文调用的每一个内核组件（即内核代码），通常有它自己的内核守护进程（即上面所述的内核进程）。
  > 内核组件可以被三种方式调用：用户进程、内核进程、硬件中断。

**总结**

- 大多数守护进程都以超级用户（root）特权运行。
- 所有的守护进程都没有控制终端。其终端名在 `ps` 输出为问号。
- 用户层守护进程都是进程组的组长进程、会话的首进程，而且是这些进程组和会话的唯一进程（`rsyslogd` 是一个例外）。
- 用户层守护进程的父进程是 `init` 进程。

