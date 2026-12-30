---
title: 排序（二）：希尔、堆、桶与基数排序
date: 2026-12-30
---
# 希尔排序（Shellsort）
插入排序的升级版
插入是间隔为一地排
但是希尔的间隔（gap）不固定为一
按照gap分组，然后对每组进行插入排序
一轮过完再减小gap，继续排
```python
def shell_sort(a):
    n = len(a)
    gap = n // 2
    while gap > 0:
        for i in range(gap,n):

            key = a[i]
            j = i
            while j >= gap and a[j - gap] > key:
                a[j] = a[j-gap]
                j -= gap

            a[j] = key

        gap //= 2

```
时间复杂度：取决于增量序列（gap sequence）。这里每轮将间隔减半，最好 $O(n \log n)$，最坏 $O(n^2)$，平均耗时受输入分布影响。辅助空间：$O(1)$。

稳定性：不稳定。跨间隔移动可能改变相等元素的相对顺序。


# 堆排序（Heapsort）
这里用大顶堆（max-heap），通过向下调整（sift down）维护堆。

- 父节点（parent）：从零开始编号时，非根节点的父节点为 `(i-1)//2`；从 1 开始编号时为 `i//2`。
- 左孩子（left child）：`2*i + 1`，以下均从零开始编号。
- 右孩子（right child）：`2*i + 2`。
- 最后一个非叶子节点（internal node）：`n//2 - 1`（n ≥ 2）。

```python
def sift_down(a,i,n):
    while 2*i + 1<n:
        j = 2*i +1
        if j+1 < n and a[j+1] > a[j]:
            j+=1
        if a[i] > a[j]:
            break
        a[i],a[j] = a[j], a[i]

        i = j

def heap_sort(a):
    n = len(a)

    for i in range(n//2 - 1, -1 ,-1):
        sift_down(a,i,n)

    for end in range(n-1,0,-1):
        a[0], a[end] = a[end], a[0]
        sift_down(a,0,end)
```


时间复杂度：建堆（heap construction）为 $O(n)$，每次向下调整最多 $O(\log n)$，完整排序最好、平均和最坏的时间上界均为 $O(n \log n)$。辅助空间：$O(1)$，向下调整使用循环。

稳定性：不稳定。交换堆顶和堆尾时可能打乱相等元素的顺序。


# 桶排序（Bucket Sort）
先一个一个放到桶（bucket）里，再按桶顺序取出。这里每个整数值对应一个桶，输入要满足 `0 <= x < m`。
```python
def bucket_sort(a, m):
    buckets = [[]for _ in range(m)]

    for x in a:
        buckets[x].append(x)

    result = []

    for bucket in buckets:
        result.extend(bucket)
    return result
```

时间复杂度：这里 n 为元素个数，m 为桶数。无需桶内排序，最好、平均、最坏均为 $O(n+m)$。辅助空间：$O(n+m)$。

稳定性：稳定。同一个桶按插入顺序收集。



# 基数排序（Radix Sort）
这里使用最低位优先（LSD，Least Significant Digit）的基数排序。对非负整数，从个位开始逐位分桶，再按顺序收集。
```python
def radix_sort(a):

    if not a:
        return

    max_num = max(a)
    place = 1

    while max_num // place > 0:

        buckets = [[] for _ in range(10)]

        # 分配
        for x in a:
            digit = (x // place) % 10
            buckets[digit].append(x)

        # 收集
        i = 0

        for bucket in buckets:
            for x in bucket:
                a[i] = x
                i += 1

        # 转向更高一位
        place *= 10

```

时间复杂度：设 d 为最大数的位数（0 算一位），r 为基数（radix），这里 r = 10。非空输入按每位一次分配和收集计算，为 $O(d(n+r))$，全零时只需扫描一次。辅助空间：$O(n+r)$，每轮只保留当前的桶。

稳定性：稳定。每一轮都按原顺序分配、收集，保留低位已经排好的相对顺序。
