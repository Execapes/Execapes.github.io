---
title: 关于我的第一道pwn题目
date : 2026-12-05 22:32:20
tags:
- 随笔
- 嘿嘿
---

终于啊，我终于给这个私人题目看懂了，隔了整整一个月了
## 开始
关于我先拿到这个题目的时候我是很懵逼的一个状态的，对于push和pop我可以说是完全不知道是什么鬼东西，然后听到栈这个东西我可以说嘎嘣一下死了，真的一脑子空白
在听了学长非常清晰的讲解之后我依旧是半知半解好吧。。。总之现在是基本上搞明白了；

## 关于题目了解的前置
在写这个题目之前，我得先说一下很多前置内容，因为我的汇编学习实在没有精力进行一个系统的学习，所以知识点其实很散。

首先是关于栈的一个理解：
### 栈
栈（stack）是一种后进先出（LIFO，Last In First Out）的数据结构，程序运行时用它来管理函数调用、局部变量和返回地址。你可以把它想成一摞盘子：最后放上去的盘子，最先被拿走。
它可以是一种算法模式，比如c中以数组模拟栈进行存放取出排列工作，他也是实际上在cpu中进行的一个逻辑处理模式，内存和cpu之间的交流就是通过这种模式的

在汇编中，栈是内存中的一段区域，从高地址向低地址生长。有两个寄存器管着它：

- rsp（栈指针）：永远指向当前栈顶（最低的有效地址）。
- rbp（帧指针）：指向当前函数栈帧的底部，用来定位局部变量。

压栈（push）：rsp 先减 8，再把数据写到 rsp 指向的位置——所以栈向低地址长。
弹栈（pop）：先从 rsp 读出数据，再 rsp 加 8——栈顶向高地址回退。

对于这道题目，需要理解一下函数在栈帧中的运行逻辑
栈帧可以说是每个函数的“工作区”
每次调用函数，都会在栈上划出一块区域，叫栈帧，存放这个函数的：局部变量（比如在题目里开辟的输入空间 buf[32]）

函数入口用 push rbp; mov rbp, rsp; sub rsp, N 建立栈帧；出口用 leave; ret 收回。leave 等价于 mov rsp, rbp; pop rbp，把 rsp 拉回帧底、恢复调用者的 rbp；ret 从栈顶弹出返回地址送进 rip，跳回调用者。

关于栈的规则
- 栈从高地址向低地址生长。
- rsp 永远指向当前栈顶，也就是当前最低的有效地址。
- 每个槽位 8 字节（64 位下）。

对于push：
这个动作叫做压栈，压进栈的最前方
```asm
push rbp
; 等价于：
; rsp = rsp - 8      ; ① 栈顶先向低地址移 8 字节
; [rsp] = rbp        ; ② 再把 rbp 的值写到新的栈顶位置
```
先移 rsp，再写内存。 因为新数据要放到比原来栈顶更低的地址处。

对于pop：
这个动作叫做弹栈。pop 目标 也做两件事，顺序和 push 相反
```asm
pop rbp
; 等价于：
; rbp = [rsp]        ; ① 先把 rsp 指向的 8 字节读出来，送进 rbp
; rsp = rsp + 8      ; ② rsp 再向高地址移 8 字节
```
先读内存，再移 rsp。 因为要读的是当前栈顶的数据，读完才能把栈顶让出去。

push 是“栈顶先降、再写”，pop 是“先读、栈顶再升”；一个向低地址长，一个向高地址回退，数据本身不会被删。

如果要做一个比喻，栈就像一摞盘子，rsp 是你手放的位置。

- push：往最上面放一个盘子。手往上抬一格（rsp 向低地址走），新盘子放在手原来停的位置。

- pop：从最上面拿走一个盘子。手往下落一格（rsp 向高地址走），拿走的是手原来指着的最上面那个。

盘子（数据）不会因为被拿走就消失，只是不在手边了。放和拿都只在最上面操作，这就是后进先出。（顺便说一下，指针这个名字真的非常确切，就像是鼠标指针指到哪里了一样）；

这块的内容已经让我吃了很大一壶了，~~别急还有更jb绕的~~

### linux 系统指令
ok啊，也是来到了在win打开任务窗口级别难度的超难题目了啊。
由于我头一次用linux，linux我使用的是跟学长完全不一样的wsl（说实话当时学长打开终端背景好像是洛天依真的有吓我一跳），是一个非常丑的风味cmd啊，也是怀旧一波
总之这东西很轻量但是同时很冷门，虽然用起来是一样的。~~废话真多~~
首先进入一下系统，然后来进行最基本的题目准备，就是把题目拷贝进这个风味dos系统啊
进入系统，由于我这个轻量到没有图形界面，所以得敲指令来进行文件操作

先是拷贝题目啊
- ls 进行一个瞅瞅当前目录有啥的操作
- pwd —— print working directory，这还是国内吗，这哪啊这
- whoami —— 私は誰か？ 
这块都是过家家啊，不细说
现在进行题目拷贝，建一个工作房间
- mkdir -p ~/challenges/first 问为什么名字这么雷霆，问就是ai起的
  说一下这步， mkdir = make directory（建目录）。`-p` 的意思是“路径上缺的都顺手建了”。`~/challenges/first` = 家目录下的 challenges 里的 first。

- cd
  进去，不说了和cmd一样的

- cp "/mnt/我的qq文件文件夹/pwn" .
  拆解这条命令：`cp 源路径 目标路径`。注意源路径被双引号包住了——因为中间有 空格，不加引号 Linux 会以为你要复制两个东西。末尾的 .（一个英文句点）是“当前目录”的意思，即“复制到我这”。（WSL 的妙处：Windows 的 C 盘整个挂在 Linux 的 /mnt/c 下，可以直接访问）

然后是第一次“验货”—— file
Pwn 题给的是编译好的二进制文件，记事本打开是乱码。要看懂它得靠工具。每道题的第一条工具命令永远是 **file**：
```file pwn```
能看见
```pwn: ELF 64-bit LSB executable, x86-64, ... dynamically linked, ... not stripped```
翻译一下
| 词 | 意思 | 你该关心的原因 |
|---|---|---|
| ELF | Linux 的可执行文件格式（对应 Windows 的 .exe） | 确认这是 Linux 程序，WSL 里能跑 |
| 64-bit / x86-64 | 64 位程序 | 决定以后地址是 8 字节、用 `p64()` |
| dynamically linked | 运行时要借用系统里的库（libc） | 以后 ret2libc 阶段的主角 |
| **not stripped** | 没剥掉函数名 | **大福利**：我们能直接看到每个函数叫什么、在哪 |

后面就是bonus了，执行直接cd到文件目录下./文件名就行

给它执行权限
注意 ```ls -la``` 输出开头是 ```-rw-------```，没有 ```x——x``` 就是“可执行”的标志。没权限跑，先授权：
```bash
chmod +x pwn
``` 
chmod = change mode（改权限），`+x` = 加上可执行。再看 ls -la，开头变成了 -rwx------，多了个 x。

现在正式进入题目；
## 关于ret2text
`./pwn`之后，开启了这道题的探索之旅

先看输出
程序会打印 Input:  等我输入
我瞎几把乱敲，字符就像进了黑洞，全变成滚木了

ok现在看看里面是什么好吧，**超级拆解！！**

拆解有两种方法，一个比较彻底，一个可以说比较基本，比较保守，没给他内脏扒出来

先说文静一点的

### 分析文件
程序是二进制，但里面藏着的文字（“字符串”）可以扫出来：
```bash
strings pwn | grep -i -E "sh|flag|cat"
```
拆解：`strings pwn` 把文件里所有可打印文字列出来；`|`（管道）把列表递给右边；`grep -i -E "sh|flag|cat" 只留下含 sh、flag、cat 的行（-i` 不分大小写，`|` 在这里是“或”）。

看看输出
```bash
miku@ROG:~/challenges/first$ strings pwn | grep -i -E "sh|flag|cat"
/bin/sh
_dl_relocate_static_pie
.shstrtab
.gnu.hash
```
看到  `/bin/sh` 了说明有shell，可以扒一手后门
file 告诉我们 "not stripped"——符号没剥。符号就是编译时保留的“名字标签”：每个函数叫什么、在代码里的地址。查看它的命令：
```bash
nm pwn | sort
```
nm = names，列出所有符号；`| sort` 把结果按地址排序，方便阅读。会看到一长串，大部分是系统自带的初始化函数，不用看懂它们，扫一遍就行。要找的是画风不同的自定义函数，能一眼看到这三个（按地址顺序）：
```bash
0000000000401196 T init       ← 初始化，无关
00000000004011fb T backdoor   ← ？？？
0000000000401215 T vuln       ← 鬼知道这个怎念
000000000040124e T main
```
哇真是怕我做不出来，后门还贴个标

想看看源代码，那就运行（其实也不算源代码，是cpu实际操作反汇编出来的结果）
```bash
objdump -d pwn --disassemble=backdoor
```
（需要运行库工具）

现在看见代码了，这就是backdoor具体干的事情
```bash
miku@ROG:~/challenges/first$ objdump -d pwn --disassemble=backdoor

pwn:     file format elf64-x86-64


Disassembly of section .init:

Disassembly of section .plt:

Disassembly of section .plt.sec:

Disassembly of section .text:

00000000004011fb <backdoor>:
  4011fb:       f3 0f 1e fa             endbr64
  4011ff:       55                      push   %rbp
  401200:       48 89 e5                mov    %rsp,%rbp
  401203:       48 8d 05 fa 0d 00 00    lea    0xdfa(%rip),%rax        # 402004 <_IO_stdin_used+0x4>
  40120a:       48 89 c7                mov    %rax,%rdi
  40120d:       e8 5e fe ff ff          call   401070 <system@plt>
  401212:       90                      nop
  401213:       5d                      pop    %rbp
  401214:       c3                      ret
```
仔细看看，怎么不对，%是什么鬼？
ok啊别急，看不懂的现在可以去看看我的“关于汇编学习”这篇文章，有说
> 汇编主要分为两个阅读语法，一个是**AT&T**语法，一个是?> >
> **intel**语法，两种语法的阅读顺序不一致，例如：
> ```AT&T
> mov %rdi , %rsi
> ```
> 他的意思代指rsi=rdi，而intel则相反，同样的效果写成：
> ```intel
> mov rsi , rdi
> ```
> 以下讨论的（包括我学习的）都是intel语法。

哎呀这个at&t我看不懂啊怎么办，别急啊看我替
改成
```bash
objdump -d -M intel pwn --disassemble=vuln
```
现在正常了，-M intel 的作用就是告诉 objdump 把反汇编输出从默认的 AT&T 语法切换成 Intel 语法。这样寄存器就不用加 %，操作数顺序也更符合阅读习惯（目的操作数在前，源操作数在后）。
~~bvvd这雷霆汇编本来就雷霆还加个雷霆镜像谁受得了~~

ok
现在看见输出的backdoor变成了
```bash
pwn:     file format elf64-x86-64


Disassembly of section .init:

Disassembly of section .plt:

Disassembly of section .plt.sec:

Disassembly of section .text:

0000000000401215 <vuln>:
  401215:       f3 0f 1e fa             endbr64
  401219:       55                      push   rbp
  40121a:       48 89 e5                mov    rbp,rsp
  40121d:       48 83 ec 20             sub    rsp,0x20
  401221:       48 8d 05 e4 0d 00 00    lea    rax,[rip+0xde4]        # 40200c <_IO_stdin_used+0xc>
  401228:       48 89 c7                mov    rdi,rax
  40122b:       b8 00 00 00 00          mov    eax,0x0
  401230:       e8 4b fe ff ff          call   401080 <printf@plt>
  401235:       48 8d 45 e0             lea    rax,[rbp-0x20]
  401239:       ba 00 01 00 00          mov    edx,0x100
  40123e:       48 89 c6                mov    rsi,rax
  401241:       bf 00 00 00 00          mov    edi,0x0
  401246:       e8 45 fe ff ff          call   401090 <read@plt>
  40124b:       90                      nop
  40124c:       c9                      leave
  40124d:       c3                      ret

Disassembly of section .fini:
```
这斯螺母的终于改过来了好吧，后面想看其他函数可以自己拨开来看

然后讲稍微方便一点的分析文件
就是直接甩进ida，基本上啥都能看见了，按下tab键还能看见反汇编反编成c语言，真是要炸就炸的暴力点。
甚至还有注释，~~收到，暴力了啊~~

back可以翻译翻译为
```c
int backdoor()
{
  return system("/bin/sh");
}
```
~~收到，暴力了啊~~ 我了

后面我就按照ida的讲了，电脑没电了暂时写到这了，周末有空补上