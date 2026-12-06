# C++ 数据结构算法与计算机基础笔记

本仓库采用清晰的两层结构，汇集了个人手写的 **C++ 数据结构与经典算法源码**，以及课余系统自学的 **C++、Linux 系统编程、MySQL 与 Git** 核心技术笔记。

---

## 仓库目录结构

```text
C-/
├── 01-cpp-dsa/                      # 第一层：手写 C++ 数据结构与经典算法源码（37 份实现）
│   ├── 01-linear-and-union-find/    #   数组、单/双向循环链表、栈、队列、并查集
│   ├── 02-sorting/                  #   经典基础排序算法
│   ├── 03-search-and-hash/          #   二分查找、哈希表（线性探测/链地址法）、一致性哈希
│   ├── 04-trees-and-strings/        #   BST、AVL、红黑树、B 树、SkipList、Trie、哈夫曼树、倒排索引、KMP/BF
│   ├── 05-graphs/                   #   有向图/无向图、Dijkstra、Floyd 最短路径
│   ├── 06-dp-and-search/            #   动态规划、回溯、分治、贪心、分支限界
│   └── 07-big-data-algorithms/      #   布隆过滤器、位图法、Top-K（堆/快排分割）、哈希查重
└── 02-cs-notes/                     # 第二层：计算机底层基础自学笔记
    ├── cpp/                         #   C++ 学习笔记总整理 + 红黑树图解
    ├── linux/                       #   Linux 系统编程（进程/MMU/信号）、GCC/GDB/CMake、常用命令
    ├── mysql/                       #   MySQL 数据库笔记
    └── git/                         #   Git 常用指令与协作规范
```

---

## 模块直达索引

### 一、C++ 数据结构与算法源码（`01-cpp-dsa/`）
| 模块 | 核心实现 |
| :--- | :--- |
| **[01 线性结构与并查集](./01-cpp-dsa/01-linear-and-union-find/)** | 数组、单/双向循环链表、栈、队列、栈与队列互相实现、并查集 |
| **[02 排序算法](./01-cpp-dsa/02-sorting/)** | 经典基础排序算法合集 |
| **[03 查找与哈希](./01-cpp-dsa/03-search-and-hash/)** | 一致性哈希算法、哈希表（线性探测 / 链地址法）、二分查找 |
| **[04 树与字符串](./01-cpp-dsa/04-trees-and-strings/)** | 红黑树、AVL 树、BST、B 树、跳跃表（SkipList）、Trie 树、哈夫曼树、倒排索引、KMP / BF |
| **[05 图算法](./01-cpp-dsa/05-graphs/)** | 有向图/无向图、Dijkstra、Floyd |
| **[06 动态规划与搜索](./01-cpp-dsa/06-dp-and-search/)** | 动态规划、回溯、分治、贪心、分支限界 |
| **[07 大数据算法](./01-cpp-dsa/07-big-data-algorithms/)** | 布隆过滤器、位图法、Top-K 查重（堆 / 快排分割）、哈希表查重 |

### 二、计算机底层基础笔记（`02-cs-notes/`）
| 模块 | 核心文档 | 内容概述 |
| :--- | :--- | :--- |
| **[C++ 笔记](./02-cs-notes/cpp/C++学习笔记总整理.md)** | `C++学习笔记总整理.md` | C++ 核心语法、面向对象、内存模型、STL 与红黑树插入/删除图解 |
| **[Linux 系统编程](./02-cs-notes/linux/)** | `Linux系统编程.md`、`GCC_GDB_CMake.md`、`command.md` | 进程地址空间与 MMU 映射、信号集与内核态捕捉、GCC/GDB/CMake 构建调试、常用命令 |
| **[MySQL](./02-cs-notes/mysql/MySQL笔记.md)** | `MySQL笔记.md` | SQL 查询、索引、事务与基础运维 |
| **[Git](./02-cs-notes/git/GIT指令.md)** | `GIT指令.md` | Git 分支管理、变基与团队协作常用指令 |

---

## 说明
* 本仓库已同步维护 `C++数据结构.vcxproj`，支持 Visual Studio 直接打开，亦可使用 `g++ -std=c++17` 单文件编译运行。
* **AI / 机器学习 / 深度学习 / Transformer / 强化学习笔记与代码** 位于独立仓库中。
