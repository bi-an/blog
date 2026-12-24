---
title: 进程关系
date: 2026-12-23 18:16:46
categories: process
tags:
 - process
 - process goup
 - session
---

### setsid() 要求调用者不能是进程组组长（Process Group Leader）

核心原因是：**进程组组长不能直接从当前 Session 脱离并创建一个新的 Session，否则会破坏进程组与 Session 之间的归属关系，保证一个进程组不能被拆分到不同的 Session 中**。

我们从 Linux 的进程管理机制来看。

1. 先理解 PID、PGID 和 SID

Linux 中，每个进程有三个相关的 ID：

- PID：进程 ID。
- PGID：进程组 ID，同一个进程组中的进程具有相同的 PGID。
- SID：Session ID，同一个 Session 中的进程具有相同的 SID。

一个 Session 可以包含多个进程组：

```text
Session（SID = 100）
│
├── 进程组 A（PGID = 100）
│   ├── 进程 P1（PID = 100，组长）
│   └── 进程 P2（PID = 101）
│
└── 进程组 B（PGID = 200）
    ├── 进程 P3（PID = 200，组长）
    └── 进程 P4（PID = 201）
```

一个 Session 可以包含多个进程组，每个进程组有自己的组长。

这里有一个重要规则：

进程组组长的 PID 等于 PGID。

2. setsid() 做了什么？

调用：

```c
setsid();
```

内核会尝试：

1. 创建一个新的 Session。
2. 将调用进程变成新 Session 的 Session Leader。
3. 创建一个新的进程组。
4. 将调用进程变成新进程组的 Process Group Leader。

因此，调用成功后：

```text
PID = PGID = SID
```

例如：

```text
调用前：
PID = 300
PGID = 200
SID = 100

调用 setsid() 后：
PID = 300
PGID = 300
SID = 300
```

注意，这里要求调用者原本不是进程组组长。

Linux 中，每个进程从创建开始就属于某个 Session，即使从来没有调用过 `setsid()`，也会有一个 Session ID（SID）。

3. 为什么会破坏进程组与 Session 的层级关系？

假设当前有：

```text
Session A（SID = 100）
    |
    +-- Process Group A（PGID = 200）
            |
            +-- P1（PID = 200，组长）
            +-- P2（PID = 201）
            +-- P3（PID = 202）
```

现在 P1 调用 setsid()。

如果允许它成功，P1 就需要成为新 Session 的 Leader：

```text
Session B（SID = 200）
    |
    +-- P1（PID = 200）
```

但是 P2、P3 仍然属于原来的进程组 A。

问题在于：

- 原进程组 A 的 PGID 是 200。
- P1 的 PID 也是 200。
- 新 Session 中，P1 又需要创建 PGID 为 200 的新进程组。

这样就会产生进程组 ID 冲突，而且会让原进程组的组长脱离原 Session，破坏进程组必须整体属于同一个 Session 的约束。

因此，Linux 禁止这种操作。

参考：Linux `setsid(2)` 手册。

4. 为什么 fork() 后就可以调用 setsid()？

这是 daemon（守护进程）编程中非常经典的操作。

```c
pid_t pid = fork();

if (pid > 0) {
    exit(0);
}

if (pid == 0) {
    setsid();
}
```

原因：

假设父进程：

```text
PID = 200
PGID = 200
```

fork 后，子进程继承父进程的 PGID，但获得新的 PID：

```text
父进程：
PID = 200
PGID = 200

子进程：
PID = 300
PGID = 200
```

此时：

```text
子进程 PID != PGID
```

所以子进程不是进程组组长，可以成功调用 setsid()：

```text
PID = 300
PGID = 300
SID = 300
```

5. 总结

   1. setsid() 会创建新 Session 和新进程组。
   2. 新 Session ID 和新进程组 ID 都等于调用者的 PID。
   3. 如果调用者已经是进程组组长，其 PID 就等于原 PGID，可能导致原进程组与新 Session 的层级关系被破坏，因此返回 EPERM。

禁止进程组组长调用 setsid()，是为了保证一个进程组不能被拆分到不同的 Session 中。
