---
title: Python 递归与回溯：从列表切片到出栈序列
date: 2026-12-30
tags:
  - python
  - 数据结构
  - 算法
---
同样是递归反转一个列表，为什么换一种写法，时间复杂度就从 $O(n^2)$ 变成了 $O(n)$？先从求最大值看起。下面各段 Python 代码独立运行，假设元素比较耗时为常数。

## 递归求列表最大值

```python
def maxValue(a):
    if not a:
        raise ValueError("列表不能为空")
    if len(a) == 1:
        return a[0]
    b = maxValue(a[1:])
    if a[0] > b:
        return a[0]
    else:
        return b
```

把第一个数和后面所有数的最大值比较，思路很简单。耗时的地方藏在 `a[1:]` 里。Python 的列表切片会新建列表，把选中的元素引用复制过去。

比如输入 `[3, 1, 4, 2]`，后面三次调用分别要复制 3、2、1 个引用。比较只做了 3 次，复制却做了 6 次。

$$
T(n) = T(n-1) + O(n)
$$

把每层复制的数量加起来，得到 $(n-1)+(n-2)+…+1=n(n-1)/2$，总时间为 $O(n^2)$。

## 递归反转列表

```python
def reverse(a):
    if not a:
        return []
    else:
        return [a[-1]] + reverse(a[:-1])
```

这次除了切片，还有拼接。`[a[-1]] + reverse(a[:-1])` 会创建新列表，把两边的元素引用复制进去。递归往下走时切片，返回时拼接，两边加起来仍是 $O(n^2)$。

也有 $O(n)$ 的方法。

```python
def reverse(a):
    result = []
    def rev(length):
        if length == 0:
            return
        result.append(a[length-1])
        rev(length-1)
    rev(len(a))
    return result
```

为什么复杂度变成 $O(n)$ 了？所有递归层共用原列表 `a` 和结果列表 `result`，每次只改变一个整数 `length`。

**为什么 append 是均摊 $O(1)$，而列表拼接要看长度？** Python 列表通常会预留空间。有空位时，追加一个元素只需写入末尾。偶尔扩容需要搬移已有的引用，单次可能花 $O(n)$，但从空列表连续追加 n 次，总时间是 $O(n)$。这就是摊还分析。

这个版本仍有 $O(n)$ 层调用，长列表可能触发 Python 的递归深度限制。

## 递归深度只有对数级，时间也一样吗？

```python
def f(a):
    if len(a) <= 1:
        return

    f(a[:len(a)//2])
```

每次只递归处理前一半。长度为 16 时，依次复制 8、4、2、1 个引用。递归深度是 $O(\log n)$，切片成本却要按每层的实际长度相加。

$$
T(n)=T(\lfloor n/2\rfloor)+O(n),\qquad n/2+n/4+n/8+\cdots < n
$$

所以总时间为 $O(n)$。

## 全排列

给定一个按升序排列、字母互不相同的小写字符串，按字典序输出它的所有排列。比如输入 `abc`，依次输出 `abc、acb、bac、bca、cab、cba`，每行一个。

### 标记数组回溯法

```python
s = list(input())
N = len(s)
used = [False] * N
result = [""] * N


def dfs(n):
    if n == N:
        print("".join(result))
        return

    for i in range(N):
        if not used[i]:
            result[n] = s[i]
            used[i] = True
            dfs(n + 1)
            used[i] = False


dfs(0)
```

以 `abc` 为例，沿着第一条路走到底，输出 `abc`。退回到前缀 `a` 时，b 和 c 都要重新变成可选，才能接着走出 `acb`。这就是递归返回后要把 `used[i]` 改回 `False` 的原因。

### 剩余字符递归法

```python
def dfs(path, remain):
    if not remain:
        print(path)
        return

    for i, c in enumerate(remain):
        dfs(path + c, remain[:i] + remain[i + 1:])  # 选中 c，把其余字符交给下一层


dfs("", input())
```

我觉得这种写法更优雅。每一层直接拿到“已经选了什么”和“还剩什么”。字符串切片和拼接会产生新字符串，上一层的内容保持原样，所以不用手动撤销。代价也和开头一样，复制需要时间。

## 出栈序列统计

让 1 到 n 按顺序等待入栈，每一步可以把下一个数压栈，也可以弹出栈顶。共有多少种不同的输出顺序？题目范围为 $1 \le n \le 15$。

输入 3，答案是 5。把所有可能列出来，就是 `123、132、213、231、321`。为什么没有 `312`？要先弹出 3，就得先把 1、2、3 全压进去。此时 2 挡在 1 上面，下一位只能是 2。

### 补充解法：记忆化递归

全排列要打印每条路径，这道题只求数量。固定入栈顺序且元素互异时，每个合法输出都对应唯一的操作序列。要弹出的数如果还没入栈，就必须一直压到它出现，然后立刻弹出它。

用 `wait` 表示还有几个数没入栈，`size` 表示当前栈里有几个数。只要这两个数相同，后续合法操作的数量就一样。

```python
from functools import lru_cache


def count_sequences(n):
    @lru_cache(maxsize=None)
    def dfs(wait, size):
        if wait == 0:
            return 1  # 只剩按顺序弹空栈这一种走法

        total = dfs(wait - 1, size + 1)  # 入栈
        if size > 0:
            total += dfs(wait, size - 1)  # 出栈
        return total

    return dfs(n, 0)


print(count_sequences(int(input())))
```

每个状态最多有两个分支。缓存后只需计算 $O(n^2)$ 个状态，时间和缓存空间都是 $O(n^2)$。

延伸阅读：[[recursion|从打印数字到汉诺塔，理解递归]] · [[dp-1|动态规划（一）：从爬楼梯到石子合并]]
