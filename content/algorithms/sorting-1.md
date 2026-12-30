---
title: 排序（一）：插入、选择、冒泡、归并与快速排序
date: 2026-12-30
tags:
  - 数据结构
  - 算法
  - 排序
---
# 插入排序（Insertion Sort）
就像打扑克牌，从未排序区选一个插入到已排序区
```python
def insert_sort(a):
    n = len(a)

    for i in range(1,n):
        key = a[i]
        j = i - 1
        # 未排序区的第一个一个往前面试探，直到找到key的位置
        while j >= 0 and a[j] > key:
            a[j+1] = a[j]
            j -= 1
        a[j+1] = key
```
时间复杂度（time complexity）：已排序时 $O(n)$，平均和最坏都是 $O(n^2)$。辅助空间（auxiliary space）为 $O(1)$。

稳定性（stability）：稳定。相等时不会移动，不会让新元素跑到前面，因此相同关键字（key）的元素保持原有相对顺序。

二分插入排序（Binary Insertion Sort）能把单次查找插入位置的比较次数降到 $O(\log n)$，移动元素仍可能花 $O(n)$，整个排序最坏仍为 $O(n^2)$。

# 选择排序（Selection Sort）
每轮循环都找最小的放到最前面
```python
def select_sort(a):
    n = len(a)

    for i in range(n):
        min_idx = i

        for j in range(i+1,n):
            if a[j] < a[min_idx]:
                min_idx = j
        if min_idx != i:
            a[i],a[min_idx] = a[min_idx], a[i]#交换

```

时间复杂度：最好、平均、最坏都是 $O(n^2)$。辅助空间：$O(1)$。

稳定性：不稳定。把最小值交换到前面时，可能改变相等元素的相对顺序。

# 冒泡排序（Bubble Sort）
```python
def bubble_sort(a):
    n = len(a)

    for i in range(n-1):
        for j in range(1,n-i):
            if a[j] < a[j-1]:
                a[j-1], a[j] = a[j],a[j-1]

```

时间复杂度：这版没有提前退出，即使已经有序也要比较完所有轮次，最好、平均、最坏都是 $O(n^2)$。辅助空间：$O(1)$。

稳定性：稳定。只交换严格逆序的相邻元素。

# 归并排序（Merge Sort）
分治算法（Divide and Conquer）
三个步骤：Divide 分成子问题，Conquer 解决子问题，Combine 合并
```python
def merge(left,right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    #退出循环说明有一方到头了
    result.extend(left[i:])
    result.extend(right[j:])
    return result

def merge_sort(a):
    if len(a) <= 1:
        return a

    mid = len(a) // 2
    left = merge_sort(a[:mid]);
    right = merge_sort(a[mid:])

    return merge(left,right)
```


时间复杂度：单次合并长度合计为 n 的两段有序列表需要 $O(n)$，完整排序最好、平均、最坏都是 $O(n \log n)$。辅助空间：$O(n)$，包含切片和合并列表。

稳定性：稳定。相等时先取左边的元素。

# 快速排序（Quicksort）
另一种经典的分治算法，选择一个基准值（pivot）做划分（partition），小于它的放左边，大于或等于它的放右边，然后基准值的位置就对了，然后再分别排序左右两边

```python
def partition(a,lo,hi):
    pivot = a[hi]
    i = lo #i 相当于一个指针，从这个区间列表从头到尾一个一个来

    for j in range(lo, hi):#从头到尾遍历一遍区间，把小的全部往前排
        if a[j] < pivot:
            a[i],a[j] = a[j],a[i]
            i += 1

    a[i], a[hi] = a[hi], a[i]
    return i


def quick_sort(a,lo,hi):
    if lo >= hi:
        return
    p = partition(a,lo,hi)
    quick_sort(a,lo,p-1)
    quick_sort(a,p+1,hi)

```

时间复杂度：最好和随机排列下的平均情况为 $O(n \log n)$。这里固定用末尾元素作基准，已排序或全部相等时退化为 $O(n^2)$。辅助空间：递归栈（recursion stack）平均 $O(\log n)$，最坏 $O(n)$。

稳定性：不稳定。基准值归位时可能越过相等的元素。
