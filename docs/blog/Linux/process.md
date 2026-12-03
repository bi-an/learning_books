# 进程和线程

参考资料：

Linux manunal page: `man pthreads`

## 相关函数

### 获取进程ID和线程ID

* `getpid`
* `syscall(__NR_gettid)` 或 `syscall(SYS_gettid)` - [参考](https://stackoverflow.com/questions/22351033/difference-between-nr-gettid-and-sys-gettid)
* `pthread_self`

```cpp
auto pid = getpid();
auto tid = syscall(__NR_gettid);
char program[64];
auto n = readlink("/proc/self/exe", program, sizeof(program) - 1);
```

## 命令

lsof - list open files

    https://unix.stackexchange.com/questions/11238/how-to-get-over-device-or-resource-busy

strace - trace system calls and signals

    strace -f -k -y -e trace=mmap,openat -o strace.out -p 226998

    -e trace=mmap,openat will limit the system cal tracing to trace only mmap and openat calls.

    -k should print out a stack trace for every mmap call

    -o strace.out will place the output in strace.out

    -f will make strace trace child processes

    -y tells strace to include filenames with file descriptor related output

## /proc

/proc/[pid]/status - 可查看进程的内存使用峰值等信息，关键字为"VmHWM"、"VmPeak"、"VmRSS"。
/proc/[pid]/stat - get current memory