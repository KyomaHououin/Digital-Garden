---
title: 从反汇编看函数栈帧的创建与销毁
---

单步调试到 `ret = Add(a, b)` 时，我最想知道两件事。进入 `Add` 以后，它怎么知道 3 和 5 放在哪里？执行完 `return z`，它又怎么找到回来的路？

```c
#include <stdio.h>

int Add(int x, int y)
{
    int z = 0;
    z = x + y;
    return z;
}

int main(void)
{
    int a = 3, b = 5, ret = 0;
    ret = Add(a, b);
    printf("%d\n", ret);
    return 0;
}
```

下面摘的是我当时留下的 **32 位 x86 调试记录**。这次调用用栈传参，使用 EBP 定位栈帧。换成 x64 或者打开优化，参数可能走寄存器，整个加法也可能被编译器提前算完。对照自己的反汇编时，先找数据流向，不必对齐每个地址。

## 在 call 前按下暂停

```asm
mov eax, dword ptr [ebp-14h]  ; b = 5
push eax
mov ecx, dword ptr [ebp-8]    ; a = 3
push ecx
call 00BE10B4
add esp, 8
mov dword ptr [ebp-20h], eax  ; ret
```

前两次 `push` 先放 5，再放 3。这里每次入栈，栈顶指针 ESP 都向低地址移动 4 字节。`call` 还会压入一个容易漏画的值，即下一条指令的地址。原记录里那条指令是 `00BE185D  add esp, 8`。

如果只画了两个参数，后面的偏移量就对不上了。

## 为什么 x 在 EBP 加 8 的地方？

进入 Add，先看三条指令。

```asm
push ebp
mov  ebp, esp
sub  esp, 0CCh
```

第一条保存调用者的 EBP，第二条给当前函数定下一个参照点，第三条把 ESP 下移，为局部数据等预留空间。现在从新的 EBP 往高地址数：

```text
高地址
EBP + 12   y = 5          第一个压入的实参
EBP +  8   x = 3          第二个压入的实参
EBP +  4   00BE185D       call 留下的返回地址
EBP +  0   旧 EBP         ← Add 的 EBP
EBP -  4   …
EBP -  8   z              Add 的局部变量
           …              预留区域
低地址     ↓ 栈增长方向
```

原来要跨过保存的 EBP 和返回地址这两个槽，才轮到 x。还有一个细节，main 里的 a 和 Add 里的 z 都写作 `[ebp-8]`。它们用的基准值不同，所以没有占用同一块内存。

## 8 和返回地址各走哪条路？

```asm
mov eax, dword ptr [ebp+8]
add eax, dword ptr [ebp+0Ch]
mov dword ptr [ebp-8], eax
mov eax, dword ptr [ebp-8]
```

前两条得到 8，后两条先写 z 再读回 EAX。调试版本里能看到这次往返。随后恢复前面保存的寄存器，拆掉当前栈帧。

```asm
pop edi
pop esi
pop ebx
mov esp, ebp
pop ebp
ret
```

`mov esp, ebp` 让 ESP 回到保存旧 EBP 的位置。`pop ebp` 恢复调用者的基准，栈顶此时恰好指向返回地址。`ret` 取走这个地址，执行回到 main。main 的 `add esp, 8` 收回两个参数槽，然后把 EAX 中的 **8** 写给 ret。

这里的两个 8 只是巧合。把 b 改成 6，结果就成了 9，而两个参数仍然占 8 字节。

## 调试器里的“烫烫烫”从哪里来？

我在 main 的开头还看到了这样一组指令。

```asm
lea edi, [ebp-24h]
mov ecx, 9
mov eax, 0CCCCCCCCh
rep stos dword ptr es:[edi]
```

这段代码从指定位置开始写了 9 个双字，共 36 字节，每个字节都是 `CC`。按 GBK 解码时，连续两个 `CC` 恰好对应“烫”。这解释了为什么在某些调试窗口里会看见一串“烫”，也说明调试填充值和程序自己赋的初值要分开看。不要靠打印未初始化的字符数组来复现实验。

下次遇到 [[recursion|递归调用]]，可以把栈帧图多画一层。即使两层函数的名字一样，它们也各有自己的参数和待执行的下一步。

参考 [Microsoft 的 x86 参数传递说明](https://learn.microsoft.com/en-us/cpp/cpp/argument-passing-and-naming-conventions?view=msvc-170)。
