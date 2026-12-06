# Linux 系统编程学习笔记总整理

> 来源：`Linux/Linux_system_programming.md`（原始草稿）。
> 整理方式：按「库与构建 → 文件 I/O → 进程 → 进程间通信 → 信号 → 守护进程 → 线程」重排，同一主题合并到一处；把散落的原型、参数、注意事项统一成「原型 + 参数 + 注意」的写法；修正明显笔误。
> 配图：原目录下的 `image.png`、`image copy.png`、`image copy 2.png` 已改名为描述性文件名，并在正文对应位置引用。
> 环境：Linux（x86-64），glibc。

---

## 第一部分 库与构建

### 1. 静态库与动态库

#### 1.1 怎么选

| 类型 | 链接时机 | 特点 | 适用场景 |
| --- | --- | --- | --- |
| 静态库 `.a` | 编译链接时整体拷进可执行文件 | 体积大，加载快，部署不依赖外部库 | 对空间要求低、对时间要求高的核心程序 |
| 动态库 `.so` | 运行时才加载 | 体积小，多进程共享，可单独升级 | 通用库、系统库、需要热更新的模块 |

#### 1.2 制作静态库

```bash
# 1. 把 .c 编译成 .o
gcc -c add.c -o add.o

# 2. 用 ar 打包成静态库，库名必须以 lib 开头
ar rcs libmylib.a add.o sub.o

# 3. 使用：把 .c 和静态库一起给 gcc，同时包含头文件声明
gcc main.c -L. -lmylib -o main
```

- `ar rcs`：`r` 插入、`c` 创建、`s` 建立索引。
- `-l` 后面写去掉 `lib` 前缀和 `.a` 后缀的名字：`libmylib.a` → `-lmylib`。
- `-L` 指定库的搜索路径，`.` 表示当前目录。
- `.c` 文件要包含函数声明所在的头文件，否则编译器不知道函数原型。

#### 1.3 制作动态库

```bash
# 1. 生成位置无关的目标文件
gcc -c -fPIC add.c -o add.o

# 2. 用 -shared 打包成动态库
gcc -shared -o libmymath.so add.o sub.o div.o

# 3. 编译可执行程序，指定库名和库路径
gcc test.c -o a.out -lmymath -L./lib

# 4. 运行
./a.out
```

- `-fPIC`：生成位置无关代码，动态库必须加。
- `-shared`：告诉链接器生成的是共享库。
- 第 3 步的 `-l` 和 `-L` 是给**链接器**用的；程序运行起来后由**动态链接器**负责找 `.so`，两者是不同阶段。

#### 1.4 运行时怎么找到动态库

```text
程序 a.out
  │
  │ 需要 libmymath.so
  ↓
动态链接器
  │
  ├── 程序自身记录的运行时路径（RPATH / RUNPATH）
  │
  ├── LD_LIBRARY_PATH
  │
  ├── /etc/ld.so.conf  （由 ldconfig 生成的缓存）
  │
  └── 系统默认目录（/lib、/usr/lib 等）
```

如果只编译时指定了 `-L`，运行时会报 `error while loading shared libraries: libmymath.so: cannot open shared object file`，因为动态链接器不知道去哪找。

临时办法：

```bash
export LD_LIBRARY_PATH=./lib:$LD_LIBRARY_PATH
```

- `export` 只在当前终端（当前 shell 进程）有效，关掉终端就失效。
- 环境变量是进程的属性，子进程会继承；要永久生效必须写进 `~/.bashrc`。

#### 1.5 四种让动态库被找到的方法

1. 临时改环境变量：`export LD_LIBRARY_PATH=库路径`。
2. 写进 `~/.bashrc`，重新登录后一直有效。
3. 把 `.so` 拷到系统库目录（`/lib`、`/usr/lib`）。
4. 修改 `/etc/ld.so.conf`，写入库所在目录，再执行 `ldconfig` 刷新缓存。

---

### 2. 位置无关代码与 PLT/GOT

#### 2.1 位置相关代码（不加 `-fPIC`）

访问全局变量 `int a` 时，机器指令里写死了 `a` 的**绝对虚拟地址**。而动态库每次被加载到内存的基地址是随机的（ASLR），写死的地址就会失效。

于是操作系统加载动态库时，必须**修改库内的机器指令**完成地址重定位。改过的内存页不再是干净的只读页，无法在多个进程之间共享，每个进程都要各自留一份，内存开销大。

#### 2.2 位置无关代码（`-fPIC`）

指令不写死绝对地址，只记录**相对偏移量**：

- 同一个动态库内部的函数调用，用 `call + 偏移量`。
- x86-64 的相对 `call` 占 5 字节；硬件寄存器 `rip` 的值是 **call 下一条指令的地址**（call 首地址 + 5）。
- 目标地址 = `rip` + 指令内的偏移量。

动态库无论被加载到哪个基址，整个模块一起平移，偏移量不变，不需要修改任何机器指令。库的内存页保持只读，可以被多个进程共享。

> 注意：相对偏移寻址只适用于**同一个模块内部**。主程序和动态库是两个独立模块，编译链接阶段无法预知两者运行时的内存距离，所以跨模块调用库函数不能直接用 call 偏移，要借助 PLT 和 GOT。

#### 2.3 链接阶段

目标文件阶段，`main` 和本模块内其他函数都还没有最终的运行虚拟地址。编译器只记录符号与重定位信息，链接时确定本模块内函数位置，计算 call 的相对偏移量。

- **调用静态库**：链接器把库对应的 `.o` 目标代码拷贝合并进最终可执行文件，和本模块函数处理方式相同，没有 PLT/GOT。
- **调用动态库**：链接阶段并不会去动态库里找 `add` 的真实地址，只识别出 `add` 是外部符号，在主程序中构建 `add@PLT`（过程链接表）和对应的 GOT 表项框架。

#### 2.4 运行阶段（延迟绑定）

程序启动，操作系统把主程序载入内存，动态链接器把动态库映射到当前进程的虚拟地址空间。第一次执行到调用时：

1. `call add@PLT`，依靠主程序内部固定偏移跳到 PLT 跳板。
2. PLT 通过跳转指令访问 GOT，此时 GOT 里还没有 `add` 的地址，触发动态链接器。
3. 动态链接器在已经映射好的动态库中查找 `add`，得到运行时虚拟地址，回填到 GOT 对应表项（**只改数据表，不改代码段**）。
4. 跳转到 `add` 执行。

之后再调用 `add`，PLT 查 GOT 就能直接跳转，不再唤醒动态链接器。

---

### 3. Makefile

记忆口诀：**1 条规则、2 个函数、3 个自动变量**。

#### 3.1 一条核心规则

```makefile
目标: 依赖
<TAB>命令
```

重新编译的原理：检查规则中的依赖，只要**有任何一个依赖的时间戳比目标新**，就重新执行命令。所以改过的 `.c` 会自动触发重新编译，没改的不会。

#### 3.2 两个函数

```makefile
src = $(wildcard *.c)                  # 找到当前目录下所有 .c 文件
obj = $(patsubst %.c,%.o,$(src))       # 把 src 里每个 .c 换成 .o
```

- `wildcard`：按通配符取文件列表。
- `patsubst 模式,替换,列表`：把列表里符合模式的部分替换成另一种形式。

#### 3.3 三个自动变量

| 变量 | 含义 |
| --- | --- |
| `$@` | 规则中的**目标** |
| `$<` | 规则中的**第一个依赖** |
| `$^` | 规则中的**所有依赖** |

在模式规则中使用 `$^` 时，会把依赖列表中的依赖依次取出套用规则模式。

#### 3.4 变量

```makefile
foo = abc          # 手动变量：直接赋值
bar = $(foo)       # 用 $(foo) 取变量的值
```

常用内置变量：

| 变量 | 作用 |
| --- | --- |
| `CC` | 编译器，默认 `cc` |
| `CPPFLAGS` | 预处理选项，如 `-I` 头文件路径 |
| `CFLAGS` | 编译选项，如 `-Wall -O2 -g` |
| `LDFLAGS` | 链接选项，如 `-L` 库路径 |

#### 3.5 模式规则

```makefile
$(obj):%.o:%.c
	gcc -c $< -o $@
```

表示 `obj` 中找的 `.o` 文件，都由同名的 `.c` 通过这条规则生成。

#### 3.6 完整示例

```makefile
src = $(wildcard *.c)
obj = $(patsubst %.c,%.o,$(src))
target = a.out

$(target):$(obj)
	gcc $^ -o $@

%.o:%.c
	gcc -c $< -o $@

clean:
	-rm -rf $(obj) $(target)

.PHONY: clean
```

#### 3.7 伪目标 `.PHONY`

`make` 本质上把 `clean` 也当成一个"目标"。如果目录里恰好真的存在一个叫 `clean` 的文件，`make` 会认为 `clean` 已经存在、不需要生成，于是什么都不做。

```makefile
.PHONY: clean
```

`.PHONY` 可以简单记成：告诉 `make`，`clean` 是个**命令性质的伪目标**，不是真正要生成的文件。

补充说明：

- `make -n clean` 表示只模拟、不执行，用来防止删错。
- 命令前加 `-`（如 `-rm -rf`）：即使这条命令出错也继续执行，防止文件本来就不存在时中断。

---

## 第二部分 文件 I/O

### 4. 文件 I/O：open / close 与错误处理

#### 4.1 open

```c
#include <fcntl.h>
int open(const char *pathname, int flags, ... /* mode_t mode */);
```

- 成功：返回文件描述符（非负整数，通常是当前未用的最小 fd）。
- 失败：返回 `-1`，并设置 `errno`。
- 只有用到 `O_CREAT` 时才需要第三个参数 `mode`，否则会被忽略。

#### 4.2 常用打开标志

| 标志 | 作用 |
| --- | --- |
| `O_RDONLY` | 只读 |
| `O_WRONLY` | 只写 |
| `O_RDWR` | 读写 |
| `O_APPEND` | 追加，每次写都写到文件末尾 |
| `O_CREAT` | 文件不存在就创建，需要配合 `mode` |
| `O_EXCL` | 与 `O_CREAT` 连用，文件已存在则报错，保证"创建"是原子的 |
| `O_TRUNC` | 打开时把文件截断为 0（清空） |
| `O_NONBLOCK` | 以非阻塞方式打开 |

组合用位或：`O_WRONLY | O_CREAT | O_TRUNC`。

#### 4.3 权限与 umask

创建文件时要指定访问权限，但最终权限还要经过 `umask` 过滤：

```text
文件权限 = mode & ~umask
```

例如 `mode = 0666`、`umask = 0022`，实际权限就是 `0644`。

#### 4.4 open 常见错误

1. 打开的文件不存在（且没加 `O_CREAT`）。
2. 以写方式打开只读文件——进程对该文件没有对应权限。
3. 以只写方式打开目录。

用 `strerror(errno)` 可以把错误码翻译成可读的文字，是排查 `open` 失败最快的方法。

#### 4.5 errno / strerror / perror

```c
#include <errno.h>
#include <string.h>
#include <stdio.h>

char *strerror(int errnum);        // 把错误码翻译成字符串
void perror(const char *s);        // 打印 s + ": " + 错误描述 到 stderr
```

`perror` 的工作过程：打印出 `s` → 读 `errno` → 翻译成文字 → 输出到 `stderr`。

用法示例：

```c
int fd = open("nofile", O_RDONLY);
if (fd < 0) {
    perror("open");        // 输出 open: No such file or directory
    return -1;
}
```

---

### 5. read / write 与缓冲区

#### 5.1 函数原型

```c
#include <unistd.h>
ssize_t read(int fd, void *buf, size_t count);
ssize_t write(int fd, const void *buf, size_t count);
```

| 参数 | 含义 |
| --- | --- |
| `fd` | 文件描述符 |
| `buf` | 存放数据的缓冲区 |
| `count` | 想要读/写的字节数 |
| 返回值 | 实际读/写的字节数；`0` 表示读到文件尾；`-1` 表示出错（设置 `errno`） |

#### 5.2 为什么逐字节 read/write 比 fputc/fgetc 慢

用 `read`/`write` 一个字节一个字节地搬，看起来和 `fputc`/`fgetc` 做同样的事，实际速度差很多：

- 操作系统在内核里维护一块缓冲（约 4096 字节，即 4KB），存满了才真正往磁盘写。
- 每次 `read`/`write` 都要从**用户空间陷入内核空间**，这个切换开销很大。
- `read`/`write` 每读一个字节都要进一次内核；而 `fputc`/`fgetc` 这类标准 IO 函数在**用户态**自带一块缓冲区，默认凑够 4096 才进一次内核。

所以标准 IO（`FILE*` 那一套）本质上是用"用户态缓冲 + 批量进内核"换掉了"每字节一次系统调用"，效率更高。

---

### 6. 文件描述符与 PCB

#### 6.1 PCB 进程控制块

PCB 本质是一个结构体（Linux 中叫 `task_struct`），其中一个指针指向**文件描述符表**。

#### 6.2 文件描述符表

表中每一项是一个键值对：第一个元素是文件描述符，第二个是指向文件结构体的指针。

#### 6.3 struct file

```c
struct file
{
    文件的偏移量;
    文件的访问权限;
    文件的打开标志;
    文件内核缓冲区的首地址;
    struct file_operations *f_op;
    ...
};
```

#### 6.4 上限与三个标准 fd

- 一个进程能打开的文件数有上限，默认是 1024（`ulimit -n` 可查看和修改）。
- `0`、`1`、`2` 分别是 `STDIN_FILENO`、`STDOUT_FILENO`、`STDERR_FILENO`。
- 新打开的 fd 总是当前**未被占用的最小值**，这也是 `dup` 的分配规则。

---

### 7. 阻塞与非阻塞、fcntl

#### 7.1 什么时候会阻塞

- 读常规文件**不会**阻塞，读常规文件根本没有"阻塞"这个概念。
- 只有读**设备文件**或**网络文件**（如 `/dev/tty`）时才会发生阻塞。
- 阻塞与非阻塞是设备文件和网络文件才有的特性。

#### 7.2 阻塞与非阻塞的 read 行为

| 模式 | 没有数据时 |
| --- | --- |
| 阻塞 | `read` 等待，直到有数据 |
| 非阻塞 | `read` 立即返回 `-1`，`errno` 设为 `EAGAIN` 或 `EWOULDBLOCK` |

`EAGAIN` / `EWOULDBLOCK` 不是 `read` 失败，而是表示"以非阻塞方式读一个设备或网络文件，当前没有数据"。

#### 7.3 fcntl 改文件状态

```c
#include <fcntl.h>
int fcntl(int fd, int cmd, ...);
```

用于改变一个**已经打开**的文件的访问控制属性。

```c
int flags = fcntl(fd, F_GETFL);        // 获取文件状态
flags |= O_NONBLOCK;                   // 追加非阻塞标志
fcntl(fd, F_SETFL, flags);             // 设置文件状态
```

为什么用 `|=`：`O_NONBLOCK` 这类宏对应的数字只有某几个特定位是 1、其他位是 0，按位或就能把这几位置 1 而其他位不变。

---

### 8. lseek 与文件读写位置

#### 8.1 读写位置

每个打开的文件都记录着当前的读写位置：

- 刚打开时位置是 0，表示文件开头。
- 读/写多少个字节，位置就往后移动多少个字节。
- 以 `O_APPEND` 方式打开时，每次写都追加到文件末尾，然后把读写位置移动到新的文件末尾。

`lseek` 和标准 IO 的 `fseek` 作用相似，都是移动当前读写位置。

#### 8.2 lseek

```c
#include <sys/types.h>
#include <unistd.h>
off_t lseek(int fd, off_t offset, int whence);
```

| 参数 | 含义 |
| --- | --- |
| `offset` | 偏移量（`off_t` 类型） |
| `whence` | 起始位置：`SEEK_SET` 文件开头、`SEEK_CUR` 当前位置、`SEEK_END` 文件末尾 |

返回值：

- 成功：返回相对文件起始位置的偏移量。
- 失败：返回 `-1`，设置 `errno`。

#### 8.3 用 lseek 扩展文件

先写一个字节把文件撑开，再 `lseek` 到更远的位置并在那里写入，中间没有写的部分在逻辑上都是 0（空洞文件）：

```c
write(fd, "a", 1);              // 文件长度变成 1
lseek(fd, 99, SEEK_END);        // 跳到末尾再往后 99 字节
write(fd, "b", 1);              // 文件长度变成 101，中间 100 字节是空洞
```

#### 8.4 用 od 查看文件内容

```bash
od -tcx filename     # 以字符 + 十六进制的形式查看
od -tu1 filename     # 以十进制字节的形式查看
```

#### 8.5 获取文件大小 / 直接截断

```c
off_t size = lseek(fd, 0, SEEK_END);   // 返回值即为文件大小
truncate("filename", 新长度);           // 也可以直接用 truncate 扩展或截断文件
```

---

### 9. 文件系统内部结构

#### 9.1 dentry 与 inode

| 结构 | 存放内容 | 说明 |
| --- | --- | --- |
| `dentry`（目录项） | 文件名 + inode 编号 | 把"名字"映射到 inode |
| `inode` | 文件的属性信息：权限、类型、大小、时间、用户、盘块位置 | 本质也是结构体，也称文件属性管理结构；大多数 inode 存在磁盘上 |
| 数据块 | 文件的实际内容 | 由 inode 里的盘块位置指向 |

#### 9.2 四者的关系

```text
fd
 ↓
struct file      每个打开的文件一个
 ↓
struct dentry    目录项，文件名 → inode
 ↓
struct inode     文件的属性和数据块位置
```

一个文件可以有多个 dentry（多个硬链接）指向同一个 inode；同一个 inode 也可以被多个进程通过不同的 `struct file` 打开。

---

### 10. 文件属性与链接

#### 10.1 stat

```c
#include <sys/stat.h>
int stat(const char *path, struct stat *buf);
```

- 成功返回 `0`，失败返回 `-1` 并设置 `errno`。
- 参数 1：文件名；参数 2：inode 结构体指针（传出参数）。
- `stat` 默认会**穿透符号链接**，拿到的是链接目标的属性；不想穿透就用 `lstat`。

#### 10.2 link 与 unlink

```c
int link(const char *oldpath, const char *newpath);    // 创建硬链接
int unlink(const char *pathname);                      // 删除链接
```

- 硬链接数减到 0，并且没有 dentry 对应时，文件**也不会立即被释放**。
- 必须等所有打开该文件的进程都关闭它，系统才真正释放。

#### 10.3 隐式回收

进程结束运行时，内核会自动关闭该进程打开的所有文件、释放它申请的内存。所以即使忘了 `close`，进程退出后 fd 也会被回收——但这只是兜底，不该依赖。

#### 10.4 readlink

```c
#include <unistd.h>
ssize_t readlink(const char *path, char *buf, size_t bufsiz);
```

读取**符号链接文件本身**的内容，也就是链接所指向的文件名（不含结尾的 `\0`）。

- 成功：返回实际读到的字节数。
- 失败：返回 `-1`，设置 `errno`。

#### 10.5 rename

```c
#include <stdio.h>
int rename(const char *oldpath, const char *newpath);
```

成功返回 `0`，失败返回 `-1` 并设置 `errno`。同一文件系统内是原子操作。

---

### 11. 目录操作

#### 11.1 常用函数

```c
#include <unistd.h>
#include <dirent.h>

char *getcwd(char *buf, size_t size);      // 获取当前工作目录
int   chdir(const char *path);             // 改变当前工作目录
DIR  *opendir(const char *name);           // 打开目录
struct dirent *readdir(DIR *dirp);         // 读一个目录项
int   closedir(DIR *dirp);                 // 关闭目录
```

`readdir` 返回 `struct dirent *`，其中 `d_name` 是文件名、`d_ino` 是 inode 编号。读到目录末尾返回 `NULL`。

#### 11.2 遍历目录

遍历模板：

```c
DIR *dir = opendir(".");
struct dirent *dp;
while ((dp = readdir(dir)) != NULL) {
    printf("%s\n", dp->d_name);
}
closedir(dir);
```

> 每个目录天生有 `.` 和 `..` 两个目录项，遍历时要自己过滤掉。

---

### 12. 重定向：dup / dup2

#### 12.1 dup / dup2 / F_DUPFD

```c
#include <unistd.h>
int dup(int oldfd);                       // 复制 fd
int dup2(int oldfd, int newfd);           // 复制到指定的 fd
int fcntl(int fd, F_DUPFD, int newfd);    // 复制 fd，并指定最小可用编号
```

- `dup`：返回一个新的 fd，指向同一个文件结构体；原来的 fd 仍然有效。新 fd 由内核自动分配，取**当前最小的可用**描述符。
- `dup2`：可以指定新 fd 的编号。如果 `newfd` 已被占用，会先把它关闭再复用。
- `fcntl(fd, F_DUPFD, n)`：从 `n` 开始向上找，**只要没被占用就用它**，被占用就继续往上找最小的。

#### 12.2 重定向标准输出

常见用法：把标准输出重定向到文件。

```c
int fd = open("out.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
dup2(fd, STDOUT_FILENO);      // 之后 printf 的内容都写进 out.txt
close(fd);
```

---

## 第三部分 进程

### 13. 进程基础与地址空间

#### 13.1 程序与进程

| 概念 | 说明 |
| --- | --- |
| 程序 | 死的，只占用磁盘空间 |
| 进程 | 活的，运行起来的程序，占用内存、CPU 等系统资源 |

#### 13.2 单道、多道与并发

- **单道程序设计**：所有进程一个接一个排队执行，若 A 阻塞，B 只能干等，即使 CPU 空闲。人机交互时阻塞是必然出现的，这种模型对系统资源利用不合理，已被淘汰。
- **多道程序设计**：内存中同时存放几道相互独立的程序，在管理程序控制下相互穿插运行；靠时钟中断让一个进程暂时让出 CPU。
- **并发**：一段时间内有多个进程都处于"已启动到运行完毕"之间的状态，但**任何一个时刻只有一个进程在运行**。

#### 13.3 进程地址空间分区

| 分区 | 存放内容 | 特点 |
| --- | --- | --- |
| 代码段 / Text | 机器指令、函数体 | 通常只读、可执行，多进程可共享同一份代码 |
| 只读数据段 / rodata | 字符串常量、`const` 全局数据 | 只读，防止被意外修改 |
| 数据段 / Data | 已初始化的全局变量、静态变量 | 值来自可执行文件 |
| BSS 段 | 未初始化或初始化为 0 的全局/静态变量 | 不占磁盘空间，加载时由内核清零 |
| 堆 / Heap | `malloc`、`new` 等动态分配的内存 | 向高地址增长 |
| 内存映射区 / mmap | 共享库、文件映射、匿名映射 | 大内存分配、`mmap` 映射通常落在这里 |
| 栈 / Stack | 函数栈帧、局部变量、参数、返回地址 | 向低地址增长 |
| 命令行参数与环境变量 | `argc/argv`、环境变量 | 通常位于栈附近的高地址区域 |

![进程地址空间与MMU映射](./进程地址空间与MMU映射.png)

上图要点：左侧和右侧分别是两个进程（`a.out` 和 `app`）的虚拟地址空间，`0~3G` 是用户空间，`3G~4G` 是内核空间；中间是物理内存。MMU 以 4K 页为单位，把两个进程的虚拟页映射到同一块物理页框，从而让它们共享同一份代码或数据。

#### 13.4 PCB 里有什么

1. 进程 id
2. 进程状态：初始态、就绪（等待 CPU 时间片）、运行、挂起（等待 CPU 以外的其他资源，主动让出 CPU）、停止
3. 进程切换时需要保存的 CPU 寄存器数据
4. 描述虚拟地址空间的信息
5. 描述控制终端的信息
6. 当前工作目录
7. `umask` 掩码
8. 文件描述符表
9. 和信号相关的信息
10. 用户 id 和组 id
11. 进程可以使用的资源上限
12. 会话和进程组

#### 13.5 环境变量

| 变量 | 作用 |
| --- | --- |
| `PATH` | 可执行文件的搜索路径 |
| `SHELL` | 当前 Shell，通常是 `/bin/bash` |
| `TERM` | 终端类型 |
| `LANG` | 语言与字符集 |
| `HOME` | 用户主目录 |

```c
char *getenv(const char *name);
extern char **environ;      // 或者用 main 的第三个参数 envp
```

---

### 14. fork 与进程共享

#### 14.1 fork

```c
#include <unistd.h>
pid_t fork(void);
pid_t getpid(void);      // 当前进程 id
pid_t getppid(void);     // 父进程 id
```

- 成功：父进程返回**子进程的 PID**，子进程返回 **0**。
- 失败：返回 `-1`，设置 `errno`。

判断谁在跑的经典写法：

```c
pid_t pid = fork();
if (pid == 0) {
    // 子进程
} else if (pid > 0) {
    // 父进程
} else {
    perror("fork");
}
```

#### 14.2 fork 之后父子进程的异同

| 相同的 | 不同的 |
| --- | --- |
| 全局变量、`.data`、`.text`、栈、堆、环境变量、用户 ID、宿主目录、进程工作目录、信号处理方式…… | 进程 ID、fork 的返回值、父进程 ID、进程运行时间、闹钟（定时器）、未决信号集 |

也就是说，子进程复制了父进程 0~3G 的用户空间内容和 PCB，只是 PID 不同。

#### 14.3 读时共享、写时复制

难道每 fork 一个子进程都要把父进程 0~3G 的地址空间完整拷贝一份再映射到物理内存吗？当然不是。

父子进程遵循**读时共享、写时复制（Copy On Write）**的原则：fork 之后两块虚拟地址空间先指向同一份物理内存，谁要写谁才复制一份。这样无论子进程执行父进程的逻辑还是自己的逻辑，都能省下内存开销。

> 重点：fork 之后父子进程**共享**的有两样——**文件描述符**和 **`mmap` 建立的映射区**。

#### 14.4 gdb 调试父子进程

gdb 默认只能跟踪一个进程（默认跟踪父进程）。要在 fork 之前设置跟踪谁：

```gdb
set follow-fork-mode child     # 跟踪子进程
set follow-fork-mode parent    # 跟踪父进程
```

**必须在 fork 调用之前设置**，fork 之后再设置无效。

---

### 15. exec 函数族

#### 15.1 原理

fork 创建的子进程执行的是和父进程相同的程序，子进程往往要调用 exec 函数去执行另一个程序。

调用 exec 后，该进程的**用户空间代码和数据完全被新程序替换**，从新程序的启动例程开始执行。exec 不创建新进程，进程 ID 不变——相当于把 `.text`、`.data` 换成新程序的，然后从新 `.text` 的第一条指令开始执行，**换核不换壳**。

#### 15.2 六个 exec 函数

```c
#include <unistd.h>

int execl (const char *path, const char *arg, ...);
int execlp(const char *file, const char *arg, ...);
int execle(const char *path, const char *arg, ..., char *const envp[]);
int execv (const char *path, char *const argv[]);
int execvp(const char *file, char *const argv[]);
int execve(const char *path, char *const argv[], char *const envp[]);
```

函数名的后缀含义：

| 后缀 | 含义 |
| --- | --- |
| `l`（list） | 参数以可变参数列表的形式逐个给出 |
| `v`（vector） | 参数以字符串数组 `argv[]` 的形式给出 |
| `p`（path） | 带 `p` 的会自动从 `PATH` 里搜索可执行文件 |
| `e`（environment） | 需要自己传环境变量数组 `envp[]` |

#### 15.3 execlp 与 execl

`execlp`：

```c
execlp("ls", "ls", "-l", NULL);
```

- 通过 `PATH` 搜索 + 程序名加载，适合有默认查找路径的可执行文件。
- 第二个参数及以后类似于 `argv[]`，但**必须手动补上 `argv[0]`**（当前程序名），后面才能跟其他参数。
- 最后要加一个哨兵 `NULL` 表示参数结束。

`execl`：

```c
execl("/bin/ls", "ls", "-l", NULL);
```

- 需要完整路径，适合没有默认查找路径的可执行文件。

> exec 函数族一旦调用成功就执行新程序，**不会返回**；只有失败时才返回 `-1`。

---

### 16. 子进程回收

#### 16.1 孤儿进程与僵尸进程

| 类型 | 成因 | 结果 |
| --- | --- | --- |
| 孤儿进程 | 父进程先于子进程结束 | 子进程成为孤儿，被 `init`（PID 1）收养 |
| 僵尸进程 | 子进程终止了，父进程还没回收 | 子进程残留的 PCB 留在内核中，占用资源 |

#### 16.2 wait

每个进程结束都会在内核里残留 PCB。父进程可以调用 `wait` 或 `waitpid` 获取退出信息，然后彻底清除这个进程。

一个进程的退出状态可以用 `$?` 查看：因为 Shell 是它的父进程，Shell 在它终止时调用 `wait`/`waitpid` 拿到退出状态，同时彻底清除它。

```c
#include <sys/wait.h>
pid_t wait(int *status);
```

wait 做三件事：

1. 阻塞等待子进程退出。
2. 回收子进程残留资源。
3. 获取子进程结束状态。

返回值：成功返回子进程 PID，失败返回 `-1`。

`wait(NULL)` 表示不关心子进程的结束原因。

#### 16.3 status 的常用宏

| 宏 | 作用 |
| --- | --- |
| `WIFEXITED(status)` | 子进程是否正常终止（`exit`、`_exit` 或 `main` 返回） |
| `WEXITSTATUS(status)` | 取退出码（status 最低 8 位）；**只有 `WIFEXITED` 为真时才能用** |
| `WIFSIGNALED(status)` | 子进程是否被信号终止 |
| `WTERMSIG(status)` | 取导致终止的信号编号；只有 `WIFSIGNALED` 为真时才能用 |
| `WCOREDUMP(status)` | 是否产生了 core dump；只有 `WIFSIGNALED` 为真时才能用 |
| `WIFSTOPPED(status)` | 子进程是否被信号暂停（需配合 `WUNTRACED` 或 ptrace） |
| `WSTOPSIG(status)` | 取导致暂停的信号编号；只有 `WIFSTOPPED` 为真时才能用 |
| `WIFCONTINUED(status)` | 子进程是否被 `SIGCONT` 恢复（Linux 2.6.10 起） |

#### 16.4 waitpid

```c
pid_t waitpid(pid_t pid, int *status, int option);
```

第一个参数 `pid` 的含义：

| 取值 | 含义 |
| --- | --- |
| `> 0` | 回收指定的那个子进程 |
| `0` | 回收与当前调用者同一个进程组的所有子进程 |
| `-1` | 回收任意子进程，相当于 `wait` |
| `< -1` | 回收指定进程组（`\|pid\|`）内的任意子进程 |

返回值：

- 成功回收：返回子进程 PID。
- 返回 `0`：调用时第三个参数指定了 `WNOHANG`，但没有子进程结束。
- 失败：返回 `-1`，设置 `errno`。

`WNOHANG` 让 `waitpid` 变成非阻塞，常用于在信号处理函数里批量回收子进程。

---

## 第四部分 进程间通信

### 17. 进程间通信概述

#### 17.1 为什么需要内核中转

Linux 下每个进程的地址空间相互独立，各有不同的用户地址空间。一个进程的全局变量在另一个进程里看不到，所以进程之间不能直接互访。

要交换数据必须通过内核：在内核里开辟一块缓冲区，进程 1 把数据从用户空间拷到缓冲区，进程 2 再从内核缓冲区把数据读走。内核提供的这种机制就叫**进程间通信（IPC，InterProcess Communication）**。

#### 17.2 四种方式对比

| 方式 | 特点 |
| --- | --- |
| 管道 | 使用最简单 |
| 信号 | 系统资源消耗少，速度快 |
| 共享映射区 | 可以用于无血缘关系的进程 |
| 本地套接字 | 最稳定，但实现复杂 |

---

### 18. 管道：pipe 与 FIFO

#### 18.1 文件的两大类

| 类型 | 例子 | 是否占磁盘空间 |
| --- | --- | --- |
| 普通文件 | 目录、软链接、普通文件 | 占用 |
| 伪文件 | 字符设备、块设备、管道、套接字 | 不占用 |

管道本质上是一个**伪文件**。

#### 18.2 pipe

```c
#include <unistd.h>
int pipe(int pipefd[2]);
```

- `pipefd[0]` 是读端，`pipefd[1]` 是写端。
- 成功返回 `0`，失败返回 `-1`。
- 数据从写端流入管道，从读端流出。

实现原理：内核使用**环形队列**机制，借助内核缓冲区实现。

管道的局限性：

1. 数据不能自己写、自己读（一个进程不能同时读写同一端实现通信）。
2. 管道中的数据**不可反复读取**，读走就没了。
3. 采用半双工方式，数据不能同时双向流动（要双向就开两个管道）。

`pipe` 只能用于**有血缘关系**的进程（父子、兄弟）通信，因为子进程会继承父进程的 fd。

#### 18.3 管道的读写行为

读管道：

| 情况 | 行为 |
| --- | --- |
| 管道里有数据 | `read` 返回实际读到的字节数 |
| 没有数据，且写端已全部关闭 | `read` 返回 `0`（相当于读到 EOF） |
| 没有数据，但还有写端打开 | `read` 阻塞等待 |

写管道：

| 情况 | 行为 |
| --- | --- |
| 读端全部关闭 | 进程异常终止——内核向写进程发送 `SIGPIPE`（默认动作是终止进程） |
| 读端没有全部关闭，管道没满 | 可以写入 |
| 读端没有全部关闭，管道满了 | 阻塞，等数据被读走 |

#### 18.4 管道缓冲区大小

```bash
ulimit -a            # 查看当前系统中创建管道对应的内核缓冲区大小
```

```c
long fpathconf(int fd, int name);      // name 传 _PC_PIPE_BUF
```

- 成功返回管道缓冲区大小，失败返回 `-1` 并设置 `errno`。
- `_PC_PIPE_BUF` 返回的是**保证原子写入**的字节数（通常是 4096），不等于管道总容量。

#### 18.5 FIFO（命名管道）

`pipe` 只能用于血缘进程，FIFO 可以让**任意进程**通过路径名找到同一个管道。

```bash
mkfifo 管道名                    # 命令方式
```

```c
#include <sys/stat.h>
int mkfifo(const char *pathname, mode_t mode);   // 成功 0，失败 -1
```

用 `mkfifo` 创建出一个 FIFO 之后，就可以用 `open` 打开它，常规的文件 IO 函数（`read`、`write`、`close`）都能用于 FIFO。

#### 18.6 用普通文件通信

fork 之后父子进程都打开同一个文件，也可以通过文件交换数据，而且不需要血缘关系（两个独立进程约定同一个路径即可）。

---

### 19. 存储映射：mmap

#### 19.1 概念

存储映射把一个磁盘文件与进程地址空间中的一块缓冲区对应起来：

- 从缓冲区取数据，相当于读文件的相应字节。
- 往缓冲区写数据，相应字节就自动写入文件。

这样就可以**用指针完成 IO 操作**，不需要 `read`/`write`。

#### 19.2 原型与参数

```c
#include <sys/mman.h>
void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset);
int   munmap(void *addr, size_t length);
```

| 参数 | 含义 |
| --- | --- |
| `addr` | 映射区首地址，通常传 `NULL`，由系统自动分配 |
| `length` | 映射区大小，应小于等于文件大小 |
| `prot` | 映射区读写属性：`PROT_READ`、`PROT_WRITE`、`PROT_READ \| PROT_WRITE` |
| `flags` | 共享属性：`MAP_SHARED`（共享）、`MAP_PRIVATE`（私有） |
| `fd` | 用于创建映射区的文件的文件描述符 |
| `offset` | 文件内偏移，必须是 4K 的整数倍，默认 0 表示从文件头开始 |

返回值：

- 成功：返回映射区首地址。
- 失败：返回 `MAP_FAILED`（即 `(void *)-1`），并设置 `errno`。

#### 19.3 使用注意事项

1. 文件大小为 0、却按非 0 长度创建映射区 → 出现**总线错误**（`SIGBUS`）。
2. 文件大小为 0、也按 0 长度创建映射区 → 参数无效（`EINVAL`）。
3. `open` 时以只读打开、映射区却要求可写 → **段错误**（`SIGSEGV`）。
4. 创建映射区需要**读权限**（只写打开不行）；`mmap` 的权限应小于等于 `open` 的权限。
5. 映射区创建完成后，文件描述符就可以关闭，后续访问文件直接用地址即可。
6. 偏移量必须是 4K 的整数倍（MMU 映射的最小单位是 4K）。
7. 对申请的内存不能越界访问。
8. `munmap` 释放的地址必须是 `mmap` 返回的地址（不能偏移后再传）。

私有映射的补充说明：

- `MAP_PRIVATE` 时，对内存做的所有修改都只在内存中有效，不会反映到磁盘上。
- 私有映射只需要 `open` 文件时有读权限即可创建。

#### 19.4 保险的调用方式

```c
1. fd = open(文件名, O_RDWR);                          // 读写打开
2. ptr = mmap(NULL, 有效文件大小, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
```

按这个套路写，能避开上面大部分坑。

#### 19.5 父子进程通信与匿名映射

- **先创建映射区再 fork**，映射区会被子进程共享。
- `MAP_SHARED` 时父子进程可以通信；`MAP_PRIVATE` 时双方都能访问，但访问的内容互相独立。
- **匿名映射**（`MAP_ANONYMOUS`）不依赖文件，只能用于有血缘关系的父子进程之间。

#### 19.6 mmap 与 FIFO 的对比

| 对比项 | mmap | FIFO |
| --- | --- | --- |
| 数据可重复读 | 可以 | 不可以，读走就没了 |
| 适用进程 | 有/无血缘都可以（`MAP_SHARED` 需文件） | 无血缘也可以（靠路径名） |

---

## 第五部分 信号

### 20. 信号基础

#### 20.1 信号的共性与机制

- 信号简单，**不能携带大量信息**，满足条件才发送。
- 机制：A 给 B 发信号，B 收到信号之前执行自己的代码；收到信号后，不管执行到程序什么位置都要暂停，去处理信号，处理完再继续。
- 与硬件中断类似，属于**异步模式**，但信号是软件层面上实现的中断。实现手段导致信号有较强的延时性，对用户来说这个延时很短，不易察觉。
- 每个进程收到的所有信号都由**内核**发出、由内核处理。

#### 20.2 产生信号的五种途径

1. 按键产生：Ctrl+C、Ctrl+\、Ctrl+Z。
2. 系统调用产生：`kill`、`abort`。
3. 软件条件产生：`alarm`、`setitimer`。
4. 硬件异常产生：非法访问内存、除 0、内存对齐出错。
5. 命令产生：`kill` 命令。

#### 20.3 递达、未决与三种处理方式

| 概念 | 含义 |
| --- | --- |
| 递达 | 内核产生信号并递送到进程，真正到达 |
| 未决 | 产生和递达之间的状态，主要由阻塞导致 |

三种处理方式：

1. 执行默认动作。
2. 忽略（丢弃）。
3. 捕捉（调用用户自己写的处理函数）。

#### 20.4 阻塞信号集与未决信号集

- **阻塞信号集（信号屏蔽字）**：把某些信号加入集合，对它们设置屏蔽。屏蔽某个信号后，再收到该信号，处理会被推后，直到解除屏蔽。
- **未决信号集**：信号产生但还没递达的集合。信号产生时，未决集中描述该信号的那一位立刻翻转为 1；信号被处理时对应位翻转为 0，这一时刻往往很短。在屏蔽解除之前，信号一直处于未决状态。

这两个信号集都放在 PCB 进程控制块里。

![信号集-阻塞信号集与未决信号集](./信号集-阻塞信号集与未决信号集.png)

上图要点：信号产生后进入**未决信号集 pending**；如果该信号在**阻塞信号集 mask** 中被屏蔽，就一直停在未决状态；屏蔽解除后才**递达**，按默认动作、忽略或捕捉三种方式之一处理。

#### 20.5 信号四要素

1. 编号
2. 名称
3. 事件（什么情况触发）
4. 默认处理动作

#### 20.6 常用信号一览

| 编号 | 名称 | 触发事件 | 默认动作 |
| --- | --- | --- | --- |
| 1 | `SIGHUP` | 用户退出 shell 时，该 shell 启动的所有进程都会收到 | 终止 |
| 2 | `SIGINT` | 按 Ctrl+C | 终止 |
| 3 | `SIGQUIT` | 按 Ctrl+\ | 终止 |
| 4 | `SIGILL` | CPU 检测到进程执行了非法指令 | 终止并产生 core |
| 5 | `SIGTRAP` | 断点指令或其他 trap 指令 | 终止并产生 core |
| 6 | `SIGABRT` | 调用 `abort` 函数 | 终止并产生 core |
| 7 | `SIGBUS` | 非法访问内存地址，包括内存对齐出错 | 终止并产生 core |
| 8 | `SIGFPE` | 致命运算错误：浮点错误、溢出、除数为 0 | 终止并产生 core |
| 9 | `SIGKILL` | 无条件终止进程，**不能被忽略、处理或阻塞** | 终止 |
| 10 | `SIGUSR1` | 用户自定义信号 | 终止 |
| 11 | `SIGSEGV` | 进程进行了无效内存访问 | 终止并产生 core |
| 12 | `SIGUSR2` | 另一个用户自定义信号 | 终止 |
| 13 | `SIGPIPE` | Broken pipe：向一个没有读端的管道写数据 | 终止 |
| 14 | `SIGALRM` | 定时器超时（由 `alarm` 设置） | 终止 |
| 15 | `SIGTERM` | 程序结束信号，可被阻塞和捕捉；`kill` 命令默认发送它 | 终止 |
| 16 | `SIGSTKFLT` | Linux 早期版本的信号，保留向后兼容 | 终止 |
| 17 | `SIGCHLD` | 子进程状态发生变化 | 忽略 |
| 18 | `SIGCONT` | 让已停止的进程继续运行 | 继续 / 忽略 |
| 19 | `SIGSTOP` | 停止进程执行，**不能被忽略、处理或阻塞** | 暂停 |
| 20 | `SIGTSTP` | 按 Ctrl+Z，停止终端交互进程 | 暂停 |
| 21 | `SIGTTIN` | 后台进程读终端控制台 | 暂停 |
| 22 | `SIGTTOU` | 后台进程向终端输出数据 | 暂停 |
| 23 | `SIGURG` | 套接字上有紧急数据（带外数据）到达 | 忽略 |
| 24 | `SIGXCPU` | 进程执行时间超过分配给它的 CPU 时间 | 终止 |
| 25 | `SIGXFSZ` | 超过文件的最大长度设置 | 终止 |
| 26 | `SIGVTALRM` | 虚拟时钟超时，只计算进程占用 CPU 的时间 | 终止 |
| 27 | `SIGPROF` | 类似 `SIGVTALRM`，还包括执行系统调用的时间 | 终止 |
| 28 | `SIGWINCH` | 窗口大小发生变化 | 忽略 |
| 29 | `SIGIO` | 通知进程发生了异步 IO 事件 | 忽略 |
| 30 | `SIGPWR` | 关机 | 终止 |
| 31 | `SIGSYS` | 无效的系统调用 | 终止并产生 core |
| 32 | `SIGRTMIN` ~ `SIGRTMAX` | Linux 的实时信号，没有固定含义，可由用户自定义 | 终止 |

> `SIGKILL`（9）和 `SIGSTOP`（19）是两个特殊信号：既不能被捕捉，也不能被阻塞或忽略。

#### 20.7 kill

```c
#include <signal.h>
int kill(pid_t pid, int sig);
```

- 成功返回 `0`，失败返回 `-1` 并设置 `errno`（如 PID 非法、信号非法、普通用户杀 init 进程等权限问题）。
- `sig` 不推荐直接写数字，应使用宏名：不同操作系统的信号编号可能不同，但名称一致。

`pid` 的四种取值：

| `pid` | 发送给谁 |
| --- | --- |
| `> 0` | 指定的进程 |
| `= 0` | 与调用 `kill` 的进程属于同一进程组的所有进程 |
| `< -1` | 取 `\|pid\|` 作为进程组号，发给该进程组 |
| `= -1` | 发送给调用进程有权限发送的系统中所有进程 |

#### 20.8 alarm

```c
#include <unistd.h>
unsigned int alarm(unsigned int seconds);
```

在 `seconds` 秒之后，内核给当前进程发送 `SIGALRM`，默认动作是终止进程。

- 定时与进程状态无关：不管进程处于什么状态，`alarm` 都在计时。
- 返回值：上次定时剩余的秒数；无错误返回。
- 实际时间 = 系统时间 + 用户时间 + 等待时间，优化瓶颈通常在 IO。

用 `time` 命令可以查看程序的执行时间。

#### 20.9 setitimer

```c
#include <sys/time.h>
int setitimer(int which, const struct itimerval *new_value, struct itimerval *old_value);
```

`which` 指定定时方式：

| 取值 | 计时方式 | 产生的信号 |
| --- | --- | --- |
| `ITIMER_REAL` | 自然定时（墙钟时间） | `SIGALRM` |
| `ITIMER_VIRTUAL` | 虚拟时间，只算进程占用 CPU 的时间 | `SIGVTALRM` |
| `ITIMER_PROF` | 用户时间 + 内核时间，含系统调用 | `SIGPROF` |

结构体：

```c
struct itimerval
{
    struct timeval it_interval;   // 循环时间，为 0 表示只定时一次
    struct timeval it_value;      // 第一次定时的时长
};

struct timeval
{
    time_t      tv_sec;           // 秒
    suseconds_t tv_usec;          // 微秒
};
```

- `new_value`：新的定时设置（传入）；`old_value`：旧的定时设置（传出）。
- 成功返回 `0`，失败返回 `-1`。

---

### 21. 信号集与信号屏蔽

#### 21.1 信号集操作

```c
#include <signal.h>
sigset_t set;                              // 本质是 unsigned long 位图，一位对应一个信号

int sigemptyset(sigset_t *set);            // 清空，全部位置 0
int sigfillset(sigset_t *set);             // 全部置 1
int sigaddset(sigset_t *set, int signum);  // 加入某个信号
int sigdelset(sigset_t *set, int signum);  // 删除某个信号
int sigismember(const sigset_t *set, int signum);   // 判断是否在集合中
```

#### 21.2 sigprocmask

```c
int sigprocmask(int how, const sigset_t *set, sigset_t *oldset);
```

用来**屏蔽信号**，解除屏蔽也用这个函数，本质上是读取或修改进程的信号屏蔽字。

- 成功返回 `0`，失败返回 `-1` 并设置 `errno`。
- `oldset`：保存修改之前的信号屏蔽集。

`how` 的取值：

| 取值 | 含义 |
| --- | --- |
| `SIG_BLOCK` | 把 `set` 中的信号加入屏蔽集（按位或） |
| `SIG_UNBLOCK` | 从屏蔽集中解除 `set` 中的信号（取反后按位与，这样不会误解除其他信号） |
| `SIG_SETMASK` | 用 `set` 直接替换原屏蔽集，相当于 `mask = set` |

> 严格注意：屏蔽信号只是把信号处理**延后**执行（延到解除屏蔽），而"忽略"是把信号**丢弃**，两者完全不同。

#### 21.3 sigpending

```c
int sigpending(sigset_t *set);
```

读取当前进程的**未决信号集**。成功返回 `0`，失败返回 `-1` 并设置 `errno`。

三者的关系：

```text
产生的信号 → mask 决定是否阻塞 → 未决集 pending → 递达 → 处理
```

---

### 22. 信号捕捉

#### 22.1 先分清函数类型和函数指针

```c
void(int)          // 函数类型，不能直接声明变量
void (*)(int)      // 函数指针类型（匿名）
void (*p)(int)     // 函数指针变量 p，类型是 void (*)(int)
```

`signal` 和 `sigaction` 的 handler 参数都是这种"接收一个 `int`、返回 `void`"的函数指针。

#### 22.2 signal 注册捕捉函数

```c
#include <signal.h>
typedef void (*sighandler_t)(int);
sighandler_t signal(int signum, sighandler_t handler);
```

- 成功：返回旧的信号处理函数指针。
- 失败：返回 `SIG_ERR`，设置 `errno`。
- `handler` 可以传 `SIG_IGN`（忽略）或 `SIG_DFL`（默认动作）。

示例：

```c
void handler(int sig) {
    printf("catch signal %d\n", sig);
}

int main(void) {
    signal(SIGINT, handler);     // 之后按 Ctrl+C 走 handler，不再终止进程
    while (1) pause();
}
```

#### 22.3 sigaction

```c
int sigaction(int signum, const struct sigaction *act, struct sigaction *oldact);
```

用来修改（或查询）信号的处理动作，比 `signal` 更可控。

```c
struct sigaction
{
    void (*sa_handler)(int);                        // 简单处理函数
    void (*sa_sigaction)(int, siginfo_t *, void *); // 高级处理函数，和上面二选一
    sigset_t sa_mask;                               // 屏蔽信号集，只在信号处理函数执行期间生效
    int sa_flags;                                   // 行为标志
    void (*sa_restorer)(int);                        // 恢复函数，glibc 会自动管理和设置
};
```

#### 22.4 信号捕捉的特性

进程正常运行时，PCB 里有一个默认的信号屏蔽字（记作 ☆），它决定进程自动屏蔽哪些信号。

注册了某个信号的捕捉函数后，捕捉到该信号就要调用它，而这个函数可能执行很长时间。这期间被屏蔽的信号不由 ☆ 指定，而是由 `sa_mask` 指定。函数执行完，再恢复为 ☆。

三条要点：

1. **XXX 信号捕捉函数执行期间，XXX 信号自动被屏蔽**（除非设置了 `SA_NODEFER`）。
2. 阻塞的常规信号**不支持排队**：产生多次也只记录一次。注意只针对同一个信号——在函数处理期间来了多次同一个信号，处理完也只会再处理一次；其他信号不受影响。
3. 后 32 个实时信号支持排队。

![信号捕捉过程-用户态与内核态](./信号捕捉过程-用户态与内核态.png)

上图要点（内核实现信号捕捉的过程）：

1. 在执行主控制流的某条指令时，因为中断、异常或系统调用进入内核。
2. 内核处理完异常、准备回用户模式之前，先处理当前进程中可以递达的信号。
3. 如果信号的默认动作是用户自定义的处理函数，就回到用户模式执行该处理函数（而不是回到主控制流）。
4. 信号处理函数返回时，执行特殊的系统调用 `sigreturn` 再次进入内核。
5. 内核再返回用户模式，从主控制流上次被中断的地方继续向下执行。

#### 22.5 用 SIGCHLD 回收子进程

`SIGCHLD` 的产生条件：

1. 子进程终止时。
2. 子进程收到 `SIGSTOP` 停止时。
3. 子进程处在停止态，收到 `SIGCONT` 被唤醒时。

借助 `SIGCHLD` 信号回收子进程，父进程就不必阻塞在 `wait` 上：

```c
void handler(int sig) {
    while (waitpid(-1, NULL, WNOHANG) > 0)   // 循环回收，防止多个子进程同时退出被合并成一次信号
        ;
}

int main(void) {
    signal(SIGCHLD, handler);      // 或 sigaction
    // 创建子进程后继续做自己的事
}
```

> 一定要用 `while` + `WNOHANG`：多个子进程几乎同时退出时，信号可能会被合并，只处理一次。

---

### 23. 中断系统调用

#### 23.1 两类系统调用

| 类型 | 含义 | 例子 |
| --- | --- | --- |
| 慢速系统调用 | 可能使进程**永远阻塞**的一类。阻塞期间收到信号，调用会被中断 | `read`、`write`、`pause`、`wait` |
| 其他系统调用 | 不会长时间阻塞 | `getpid`、`getppid`、`fork` |

慢速系统调用在阻塞期间收到信号时，可以设定"是否重启"。

#### 23.2 sa_flags 常用标志

| 标志 | 作用 |
| --- | --- |
| `SA_RESTART` | 被信号中断的慢速系统调用自动重启，不返回 `EINTR` |
| `SA_INTERRUPT` | 被信号中断的系统调用不自动重启，返回 `EINTR` |
| `SA_NODEFER` | 处理函数执行期间不自动阻塞当前信号本身 |
| `SA_SIGINFO` | 使用 `sa_sigaction`，可以拿到 `siginfo_t` 等附加信息 |
| `SA_RESETHAND` | 信号处理一次后恢复为默认动作 |
| `SA_NOCLDSTOP` | 子进程停止/继续时不产生 `SIGCHLD` |
| `SA_NOCLDWAIT` | 子进程退出时不产生僵尸进程 |
| `SA_ONSTACK` | 在备选信号栈上执行处理函数 |

#### 23.3 中断与重启的行为

阻塞时收到信号，处理顺序是：先执行信号处理动作，然后系统调用可能被中断。

- 系统调用返回 `-1`，`errno = EINTR`；部分系统调用也可能自动重启。
- `pause()`：一直阻塞等待信号；捕捉到信号并执行完自定义处理函数后，`pause()` 返回 `-1`、`errno = EINTR`，然后继续执行下一行。

两种情况：

| 是否自动重启 | 现象 |
| --- | --- |
| 可以自动重启 | 信号处理完后，继续阻塞执行原来的系统调用，用户感觉不到它被中断过 |
| 不能/没有自动重启 | 系统调用返回 `-1`，并设置 `errno = EINTR` |

`sigaction` 对中断系统调用的影响：

- 没设置 `SA_RESTART`：信号处理完，系统调用可能返回 `-1`，`errno = EINTR`。
- 设置了 `SA_RESTART`：信号处理完，某些慢速系统调用会自动重新执行、继续等待。
- 不是所有系统调用都支持自动重启，例如 `pause()` 就不会自动重启。

一句话总结：**`SA_RESTART` = 信号处理完之后，让支持的系统调用接着干。**

---

### 24. 进程组、会话与守护进程

#### 24.1 进程组与会话

- 进程组：多个进程的集合。
- 会话：多个进程组的集合。

#### 24.2 setsid

```c
#include <unistd.h>
pid_t setsid(void);
```

创建一个会话，并以自己的 ID 设置进程组 ID，同时也是新会话 ID。

调用成功时发生的事：

1. 该进程变成**新会话的首进程**。
2. 该进程成为**一个新进程组的组长**。
3. 新会话丢弃原有的控制终端，该会话没有控制终端。

失败与限制：

- 调用进程**不能已经是进程组组长**，否则出错返回（`errno = EPERM`）。
- 建立新会话时，一般先 `fork`，让父进程退出，再由子进程调用 `setsid()`——因为子进程不是组长。
- 成功返回调用进程的会话 id，失败返回 `-1` 并设置 `errno`。

#### 24.3 守护进程

Daemon（精灵进程）通常运行在操作系统后台，脱离控制终端：

- 一般不与用户直接交互。
- 周期性等待某个事件发生，或周期性执行某个动作。
- 不受用户登录、注销影响。
- 名字通常以 `d` 结尾（如 `sshd`、`crond`）。

#### 24.4 创建守护进程的六步模型

1. **创建子进程，父进程退出**：所有工作在子进程中进行，形式上脱离了控制终端。
2. **在子进程中创建新会话**：`setsid()`，使子进程完全独立出来，脱离控制。
3. **改变当前目录位置**：`chdir("/")`，防止占用可卸载的文件系统（也可以换成其他路径）。
4. **重设文件权限掩码**：`umask(0)`，防止继承的文件创建屏蔽字拒绝某些权限，增加守护进程的灵活性。
5. **关闭文件描述符**：继承来的打开文件不会用到，浪费系统资源，还可能让文件系统无法卸载。
6. **开始执行守护进程的核心工作**，并处理退出清理。

---

## 第六部分 线程

### 25. 线程基础

#### 25.1 进程与线程

- **LWP**（Light Weight Process，轻量级进程）：Linux 下线程的实现方式，本质仍是进程。
- 进程：有独立的地址空间，有独立的 PCB。
- 线程：没有独立的地址空间，有独立的 PCB。

Linux 下的定位：

- 线程是最小的**执行**单位（会和普通进程一样抢 CPU）。
- 进程是最小的**资源分配**单位，可以看成"只有一个线程的进程"。

```bash
ps -Lf 进程id      # -L 显示线程，LWP 列即线程号
```

LWP 是 CPU 执行的最小单位。

#### 25.2 三级映射

| 概念 | 是什么 | 作用 |
| --- | --- | --- |
| PCB / `task_struct` | 进程控制块 | 描述一个进程：PID、状态、寄存器、内存信息等 |
| `mm_struct` | 进程内存描述符 | 记录进程的虚拟地址空间、页表、堆栈等信息 |
| 页目录 / PGD | 多级页表的顶级表 | 给出下一级页表的物理地址 |
| 页表 / PTE | 记录映射关系的表 | 记录某个虚拟页对应哪个物理页框 |
| 页 / 页框 | 虚拟内存 / 物理内存的基本单位 | 虚拟地址空间按"页"划分，物理内存按"页框"划分 |
| MMU | 硬件地址翻译部件 | 根据页表把虚拟地址翻译成物理地址 |
| 虚拟地址 | 程序看到的地址 | 代码里用的地址，比如指针的值 |
| 物理地址 | 内存真正访问的地址 | MMU 翻译后送到内存总线上的地址 |

整个链路：

```text
PCB 描述进程
  → mm_struct 描述进程内存
  → pgd（页全局目录）→ 页目录 → 页表
  → 页表记录虚拟页到物理页框的映射
  → MMU 用这套表把虚拟地址翻译成物理地址
```

从内存管理角度看，虚拟地址空间的最小管理单位是**页**，物理地址空间的对应单位叫**页框**。

#### 25.3 线程共享与非共享

线程之间**共享**：

| 资源共享 | 说明 |
| --- | --- |
| 文件描述符表 | 一个线程打开的文件其他线程可以直接用 |
| 每种信号的处理方式 | 但**信号屏蔽字不共享** |
| 当前工作目录 | 改变会影响整个进程 |
| 用户 ID 和组 ID | |
| 内存地址空间 | `.text` / `.data` / `.bss` / 堆 / 共享库 |

线程**独有**：

| 独有资源 | 说明 |
| --- | --- |
| 线程 id | 进程内唯一 |
| 处理器现场和栈指针 | 寄存器上下文 |
| 独立的栈空间 | 每个线程自己的调用栈 |
| `errno` 变量 | 各线程独立的错误码 |
| 信号屏蔽字 | 与"信号处理方式"不同，屏蔽字是线程私有的 |
| 调度优先级 | |

#### 25.4 优缺点

优点：

1. 提高程序并发性。
2. 开销小（创建、切换都比进程便宜）。
3. 数据通信、共享数据方便（共享全局变量，但 `errno` 不共享）。

缺点：

1. 库函数层面不稳定。
2. 调试、编写困难，gdb 对线程支持一般。
3. 对信号支持不好。

优点相对突出，缺点都不是硬伤。Linux 下由于实现方式的原因，进程和线程的差别本来就不大。

---

### 26. 线程控制原语

#### 26.1 pthread_create

```c
#include <pthread.h>
int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                   void *(*start_routine)(void *), void *arg);
int pthread_self(void);        // 获取当前线程 ID（进程内区分用，内核用的是 LWP）
```

| 参数 | 含义 |
| --- | --- |
| 参 1 | 传出参数，创建出来的子线程 id |
| 参 2 | 线程属性，`NULL` 表示默认 |
| 参 3 | 子线程回调函数，创建成功后自动调用 |
| 参 4 | 传给参 3 的参数，没有就传 `NULL` |

- 成功返回 `0`，失败返回**错误号**（不设置 `errno`）。
- 编译要加 `-pthread`。

创建线程时，内核和库同时做两件事：

1. 在内核里通过 `clone()` 创建一个 LWP，内核给它分配一个系统唯一的线程 ID。
2. 在用户态 pthread 库里分配一个线程控制块 `struct pthread`。

#### 26.2 退出线程

```c
void pthread_exit(void *retval);
```

- `pthread_exit(0)` 退出当前线程，封装在线程函数的某个子函数里调用也能退出线程。
- `exit()` 会直接退出**整个进程**，所有线程一起结束。
- `return` 在线程函数内也能退出线程，表示返回到函数调用者。

#### 26.3 回收：pthread_join

```c
int pthread_join(pthread_t thread, void **retval);
```

类似 `wait` / `waitpid`：

- 第一个参数传入线程 id。
- `retval` 返回线程的退出状态（传出参数）。
- 阻塞等待线程结束，并回收其资源。

#### 26.4 取消：pthread_cancel

```c
int pthread_cancel(pthread_t tid);
int pthread_testcancel(void);
```

- 成功返回 `0`，失败返回错误号。
- 线程必须到达一个**取消点**才会真正被取消，也就是必须有进入内核的契机。
- `pthread_testcancel()` 用来手动测试是否收到了取消请求，相当于手动添加一个取消点。

#### 26.5 分离：pthread_detach

```c
int pthread_detach(pthread_t tid);
```

线程分离状态下，线程主动与主控线程断开关系：线程结束后，退出状态不由其他线程获取，而是自己直接自动释放。网络、多线程服务器常用。

#### 26.6 线程属性

主要掌握"分离状态"属性：

```c
int pthread_attr_init(pthread_attr_t *attr);
int pthread_attr_destroy(pthread_attr_t *attr);
int pthread_attr_setdetachstate(pthread_attr_t *attr, int detachstate);
int pthread_attr_getdetachstate(pthread_attr_t *attr, int detachstate);
```

`detachstate` 取值：

| 取值 | 含义 |
| --- | --- |
| `PTHREAD_CREATE_DETACHED` | 分离状态，结束时自动释放资源 |
| `PTHREAD_CREATE_JOINABLE` | 可 join 状态（默认），需要 `pthread_join` 回收 |

#### 26.7 两个容易忽略的点

- 一般情况下线程不要用信号，线程谁抢到信号谁执行，行为不确定。
- 多线程程序中调用 `fork()`，子进程里**只有调用 fork 的那个线程存在**，其他线程不会复制过去。

---

### 27. 线程同步

#### 27.1 为什么需要同步

一个线程发出某一功能调用时，在没有得到结果之前该调用不返回；同时其他线程为了保证数据一致性，不能调用该功能。这种机制就叫同步。

- 锁是**建议锁**，本身没有强制性——加不加锁靠程序员自觉。
- 锁本身不会自动保护数据，必须靠写代码时约定"先抢锁、再改数据、最后解锁"，互斥才成立。
- 要保证锁的**粒度**：操作完应立即解锁。

#### 27.2 互斥锁 mutex

`pthread_mutex_t` 的类型本质是一个结构体（为简化理解可以当成整数看待，只有 1 和 0 两种取值）。

```c
pthread_mutex_t mutex;

int pthread_mutex_init(pthread_mutex_t *mutex, const pthread_mutexattr_t *attr);
int pthread_mutex_destroy(pthread_mutex_t *mutex);
int pthread_mutex_lock(pthread_mutex_t *mutex);
int pthread_mutex_trylock(pthread_mutex_t *mutex);
int pthread_mutex_unlock(pthread_mutex_t *mutex);
```

以上 5 个函数的返回值都是：成功返回 `0`，失败返回错误号。

`lock` 与 `trylock` 的差别：

| 函数 | 加锁失败时 |
| --- | --- |
| `pthread_mutex_lock` | 阻塞，直到拿到锁 |
| `pthread_mutex_trylock` | 立即返回错误号（`EBUSY`），不阻塞 |

`restrict` 关键字：用来限定指针变量，被它限定的指针所指向的内存操作必须由本指针完成。

#### 27.3 读写锁

读写锁也叫**共享-独占锁**：读模式锁住时是共享模式，写模式锁住时是独占模式。**写独占、读共享。**

特性：

1. 写模式加锁时，解锁前所有对该锁加锁的线程都会被阻塞。
2. 读模式加锁时，以读模式加锁的线程会成功；以写模式加锁的线程会阻塞。
3. 读模式加锁时，如果既有想加写锁的线程、也有想加读锁的线程，读写锁会**阻塞随后的读模式锁请求**，优先满足写模式——读锁、写锁并行阻塞时，写锁优先级高。
4. 非常适合"读的次数远大于写"的数据结构。

函数：

```c
int pthread_rwlock_init(pthread_rwlock_t *rwlock, const pthread_rwlockattr_t *attr);
int pthread_rwlock_destroy(pthread_rwlock_t *rwlock);
int pthread_rwlock_rdlock(pthread_rwlock_t *rwlock);
int pthread_rwlock_wrlock(pthread_rwlock_t *rwlock);
int pthread_rwlock_tryrdlock(pthread_rwlock_t *rwlock);
int pthread_rwlock_trywrlock(pthread_rwlock_t *rwlock);
int pthread_rwlock_unlock(pthread_rwlock_t *rwlock);
```

小结：读共享写独占、写锁优先级高、同时有读写请求时写优先；相比互斥锁，在读线程多的时候明显提高访问效率。

#### 27.4 死锁

死锁是使用锁不恰当造成的一种现象，常见两种成因：

1. 对同一个锁反复 `lock`（自己等自己）。
2. 线程 1 持有 A 锁请求 B 锁，线程 2 持有 B 锁请求 A 锁（互相等）。

避免办法：统一加锁顺序、`trylock` 失败就放弃并重试、控制锁的持有时间。

#### 27.5 条件变量

条件变量本身**不是锁**，是一种实现手段，用来在"条件不满足"时让线程睡觉、"条件满足"时被唤醒。

函数：

```c
int pthread_cond_init(pthread_cond_t *cond, const pthread_condattr_t *attr);
int pthread_cond_destroy(pthread_cond_t *cond);
int pthread_cond_wait(pthread_cond_t *cond, pthread_mutex_t *mutex);
int pthread_cond_timedwait(pthread_cond_t *cond, pthread_mutex_t *mutex, const struct timespec *abstime);
int pthread_cond_signal(pthread_cond_t *cond);
int pthread_cond_broadcast(pthread_cond_t *cond);
```

以上 6 个函数的返回值都是：成功返回 `0`，失败直接返回错误号。

`pthread_cond_wait` 的四步动作：

1. **加锁并检查**：加锁是为了安全地看数据。条件满足就直接带着锁去执行后面的操作。
2. **条件不满足**：不能一直死死抓着锁不放，那样别人根本没机会改变条件（比如往队列里放数据），必须把锁放掉。
3. **进入等待**：放掉锁后调用 `pthread_cond_wait` 阻塞。"放锁 + 睡觉"是**原子操作**，不会被别人插入。
4. **被唤醒并重新加锁**：别人改好条件并唤醒你后，`pthread_cond_wait` 内部会**重新把锁加上**，然后函数才返回。此时又拥有了锁，可以安全地继续操作。

唤醒：

| 函数 | 作用 |
| --- | --- |
| `pthread_cond_signal(&cond)` | 唤醒阻塞在条件变量上的**至少一个**线程 |
| `pthread_cond_broadcast(&cond)` | 唤醒阻塞在条件变量上的**所有**线程 |

> 条件变量必须和互斥锁配合使用，并且判断条件要用 `while` 而不是 `if`（防止虚假唤醒）。

#### 27.6 信号量

信号量相当于一个初始化值为 N 的互斥量，N 表示可以同时访问共享数据区的线程数。

```c
#include <semaphore.h>
int sem_init(sem_t *sem, int pshared, unsigned int value);
int sem_destroy(sem_t *sem);
int sem_wait(sem_t *sem);
int sem_trywait(sem_t *sem);
int sem_timedwait(sem_t *sem, const struct timespec *abs_timeout);
int sem_post(sem_t *sem);
```

`sem_init` 参数：

| 参数 | 含义 |
| --- | --- |
| `sem` | 信号量 |
| `pshared` | `0` 线程间同步；`1` 进程间同步 |
| `value` | 初始值 N |

`sem_wait` 与 `sem_post`：

| 函数 | 动作 | 阻塞情况 |
| --- | --- | --- |
| `sem_wait` | 值减 1（`--`） | 值为 0 时调用会阻塞，直到别人 `sem_post` |
| `sem_post` | 值加 1（`++`） | **不会阻塞**，只做加 1 并唤醒等待者 |

记忆：`sem_wait` ≈ `--`，`sem_post` ≈ `++`。

#### 27.7 生产者-消费者

用两个信号量表示"空位数"和"数据数"：

| 角色 | 动作 | 含义 |
| --- | --- | --- |
| 生产者 | `sem_wait(&empty)` | 拿一个空位，没有空位就阻塞 |
| 生产者 | `sem_post(&full)` | 放完数据后，多了一个可消费数据 |
| 消费者 | `sem_wait(&full)` | 拿一个数据，没有数据就阻塞 |
| 消费者 | `sem_post(&empty)` | 取完数据后，多了一个空位 |

```c
sem_t empty;    // 初始化为缓冲区容量，例如 5
sem_t full;     // 初始化为 0

sem_init(&empty, 0, 5);
sem_init(&full, 0, 0);

// 生产者
sem_wait(&empty);
放入数据();
sem_post(&full);

// 消费者
sem_wait(&full);
取出数据();
sem_post(&empty);
```

> 如果缓冲区本身不是线程安全的，还要再加一把互斥锁保护缓冲区。

---

### 28. 常用函数速查

#### 28.1 文件与目录

| 函数 | 作用 |
| --- | --- |
| `open` / `close` | 打开 / 关闭文件，返回 fd |
| `read` / `write` | 读写文件，字节数由返回值给出 |
| `lseek` | 移动读写位置；`SEEK_END` 可求文件大小 |
| `truncate` | 截断或扩展文件 |
| `stat` / `lstat` | 获取文件属性；`lstat` 不穿透符号链接 |
| `link` / `unlink` | 建立 / 删除硬链接 |
| `readlink` | 读符号链接本身的内容 |
| `rename` | 重命名文件 |
| `getcwd` / `chdir` | 获取 / 改变工作目录 |
| `opendir` / `readdir` / `closedir` | 遍历目录 |
| `dup` / `dup2` | 复制 fd，用于重定向 |
| `fcntl` | `F_GETFL` / `F_SETFL` 改状态，`F_DUPFD` 复制 fd |

#### 28.2 进程与 IPC

| 函数 | 作用 |
| --- | --- |
| `fork` | 创建子进程 |
| `getpid` / `getppid` | 取自身 / 父进程 PID |
| `exec*` | 用新程序替换当前进程的代码和数据 |
| `wait` / `waitpid` | 回收子进程，取退出状态 |
| `exit` / `_exit` | 终止进程 |
| `getenv` | 读环境变量 |
| `setsid` | 创建会话 |
| `pipe` | 创建匿名管道 |
| `mkfifo` | 创建命名管道 |
| `mmap` / `munmap` | 建立 / 解除存储映射 |

#### 28.3 信号

| 函数 | 作用 |
| --- | --- |
| `kill` | 发送信号 |
| `alarm` / `setitimer` | 定时器 |
| `sigemptyset` / `sigaddset` / `sigdelset` / `sigismember` | 信号集操作 |
| `sigprocmask` / `sigpending` | 屏蔽信号 / 读未决集 |
| `signal` / `sigaction` | 注册信号处理函数 |

#### 28.4 线程与同步

| 函数 | 作用 |
| --- | --- |
| `pthread_create` / `pthread_self` | 创建线程 / 取线程 id |
| `pthread_exit` / `pthread_join` / `pthread_detach` / `pthread_cancel` | 退出 / 回收 / 分离 / 取消 |
| `pthread_mutex_*` | 互斥锁 |
| `pthread_rwlock_*` | 读写锁 |
| `pthread_cond_*` | 条件变量 |
| `sem_*` | 信号量 |
