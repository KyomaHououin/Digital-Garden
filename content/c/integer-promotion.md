---
title: 为什么 5 + 126 会得到 -125？
---

学整型提升时，我记下了一个很奇怪的结果。两个正数相加，存进 char，打印出来却变成了负数。为了找出负号是在哪一步出现的，我把加法和赋值拆开了。

```c
#include <stdio.h>
#include <limits.h>

int main(void)
{
    char a = 5, b = 126;
    int sum = a + b;
    char c = a + b;
    printf("CHAR_BIT=%d CHAR_MIN=%d\n", CHAR_BIT, (int)CHAR_MIN);
    printf("sum=%d c=%d\n", sum, (int)c);
    printf("signed=%d unsigned=%u\n",
           (int)(signed char)sum, (unsigned)(unsigned char)sum);
}
```

## 同一份代码，编译两次

把代码保存为 `chars.c`，用 GCC 分别指定普通 char 的符号性。下面是 PowerShell 命令。

```powershell
gcc -std=c17 -fsigned-char chars.c -o signed.exe
.\signed.exe
gcc -std=c17 -funsigned-char chars.c -o unsigned.exe
.\unsigned.exe
```

| 编译选项 | CHAR_BIT | CHAR_MIN | sum | c |
| --- | --- | --- | --- | --- |
| `-fsigned-char` | 8 | -128 | 131 | -125 |
| `-funsigned-char` | 8 | 0 | 131 | 131 |

两次的最后一行完全一样，都是 `signed=-125 unsigned=131`。显式写出的 signed char 和 unsigned char 不受这组选项影响。

## 哪一步冒出了负号？

**第一步，提升。** 在这台机器上，int 能表示两种 char 的全部取值。做加法前，a 和 b 提升为 int，数值仍然是 5 和 126。

**第二步，相加。** 结果 131 完全装得进 int。即使我把右边直接写成 `char c = a + b`，加法仍然按前面的规则完成。

**第三步，存回去。** 8 位 unsigned char 可以表示 0 到 255，131 原样保留。8 位 signed char 在这个环境中最大只能表示 127。GCC 的转换规则在这里给出了 -125。

```text
131 的低 8 位       1000 0011
按无符号解释         128 + 2 + 1 = 131
按 8 位补码解释     -128 + 2 + 1 = -125
```

我最初把注意力放在如何从补码还原负数上。重新做完实验，才发现最有用的一行输出是 `sum=131`。它把问题定位到了最后一次转换。

## 能把 -125 当成标准答案吗？

按这里采用的 C17 规则，若目标是有符号整数类型且无法表示原值，结果由实现定义，或者触发实现定义的信号。普通 char 的符号性同样取决于实现。写需要保留 131 的程序，最直接的办法就是把结果留在 int 里。

再试一次，把 b 换成 122，接着换成 123。两次和分别是 127 和 128，恰好夹住这台机器的有符号 8 位上界。先预测哪一列会变化，再运行看看。

延伸阅读：[[arrays|数组名究竟是不是指针？]] 里也有类似的现象，同样的表达式放在不同位置，得先确定类型才能解释结果。

参考 [GCC 的整数转换说明](https://gcc.gnu.org/onlinedocs/gcc/Integers-implementation.html) 和 [C11 委员会草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 第 6.3.1.1、6.3.1.3 节。
