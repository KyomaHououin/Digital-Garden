---
title: 数组名究竟是不是指针？
---

写冒泡排序时，我在 main 里用 `sizeof arr / sizeof arr[0]` 算出了元素个数。既然排序函数里也能写 `arr[0]`，为什么还要多传一个长度？

## 先看两个同名的 arr

```c
#include <stdio.h>

static void bubble_sort(int arr[], size_t n)
{
    printf("parameter: %zu bytes\n", sizeof(int *));
    for (size_t end = n; end > 1; --end) {
        for (size_t j = 1; j < end; ++j) {
            if (arr[j - 1] > arr[j]) {
                int tmp = arr[j - 1];
                arr[j - 1] = arr[j];
                arr[j] = tmp;
            }
        }
    }
}

int main(void)
{
    int arr[] = {1, 5, 9, 6, 3, 4, 8, 2, 7, 0};
    size_t n = sizeof arr / sizeof arr[0];
    printf("array: %zu bytes, count: %zu\n", sizeof arr, n);
    bubble_sort(arr, n);
    for (size_t i = 0; i < n; ++i)
        printf("%d%c", arr[i], i + 1 == n ? '\n' : ' ');
}
```

在我的 64 位 MinGW 环境里，输出是：

```text
array: 40 bytes, count: 10
parameter: 8 bytes
0 1 2 3 4 5 6 7 8 9
```

main 中的 arr 是由十个 int 组成的数组。作为 `sizeof` 的操作数，它保留数组类型，所以 40 除以 4 正好等于 10。

函数声明中的 `int arr[]` 则会调整为 `int *arr`。上面用 `sizeof(int *)` 明写出调整后的类型，换成 `sizeof arr` 也会得到指针大小，编译器往往还会提醒你。拿 8 除以 4 会算出 2，跟这次排序的长度毫无关系。

## 从中间开始排，长度就更重要了

把调用换成 `bubble_sort(arr + 2, n - 2)`，保留前两个数，只排剩下的八个。你可以先在纸上预测输出。

```text
1 5 | 0 2 3 4 6 7 8 9
```

在函数里，`arr[0]` 现在对应外面原来的 `arr[2]`。如果仍然传 10，循环就会试图访问原数组以外的元素。指针告诉函数从哪里开始，长度约定允许它处理多少个元素。

## arr 和 &arr 明明从同一个地址开始

回到 main。大多数表达式里，数组名会转换为指向首元素的指针。取地址时保留了整个数组的身份。要看出差别，可以把表达式加一。

| 表达式 | 类型 | 相对起点跨过的范围 |
| --- | --- | --- |
| `arr + 1` | `int *` | 一个 int |
| `&arr[0] + 1` | `int *` | 一个 int |
| `&arr + 1` | `int (*)[10]` | 整个十元素数组 |

最后一个指针刚好越过整个数组，不能解引用。理解了步长，再看 `int grid[3][4]` 就好办了。它的首元素是一行四个 int，因此 `grid + 1` 前进一行，类型是 `int (*)[4]`。

## 为什么函数返回后，排序结果还在？

调用时复制了指针值，两个函数通过它访问同一个数组。排序期间 main 仍在执行，数组的寿命还没结束。反过来，如果排序函数自己声明一个自动局部数组，再把它的地址返回，调用者拿到地址时那个数组已经失效了。

可以对照 [[stack-frame|一次函数调用的栈帧]]，再看看 [[union-find|并查集]] 里同一个下标怎样从分量编号变成父节点编号。理解这几段代码，都得先弄清楚变量代表什么。

参考 [C11 委员会草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 的 6.3.2.1、6.5.3.4 和 6.7.6.3 节。
