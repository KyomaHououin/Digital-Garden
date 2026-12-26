---
title: 动态规划（一）：从爬楼梯到石子合并
description: 从状态定义出发，用线性 DP、最长公共子序列、三种背包和区间 DP 练习边界与遍历顺序。
---

我刚开始写动态规划时，习惯第一行就写 `f[i]`。写到最大乘积子数组，我才发现，哪怕递推式长得很像，前一道题留下的信息也可能完全不够用。

现在我会先在纸上写三行：

1. **状态**。把“`f[i]` 表示……”这句话说完。尤其注意“前 i 个”和“必须以第 i 个结尾”的差别。
2. **边界与顺序**。最小的问题答案是多少？算这一格之前，哪些格子必须已经填好？
3. **转移**。最后一步有哪些选择？要求最大值、最小值，还是方案数？

然后手算一个小例子，专门找能让自己写错的输入。

## 一、从斐波那契开始

在 [[recursion|汉诺塔]] 里，我关心的是递归返回后还要做什么。换到斐波那契，展开 F(5) 就能看到：左边算 F(4) 时需要 F(3)，右边还要再算一次 F(3)。

把算过的结果记下来，下一次直接取，就是自顶向下的记忆化搜索。也可以从最小的问题开始，按依赖顺序填表。两种写法都在利用重复的子问题。

下文代码可以按顺序放进同一份 C++17 文件，末尾有测试入口。数组下标从 0 开始，前 i 个元素的最后一个是 `a[i-1]`。示例假设长度适合 int，金额、计数、乘积等中间结果都在 long long 的范围内。

```cpp
#include <algorithm>
#include <cassert>
#include <iostream>
#include <string>
#include <vector>
using namespace std;
using ll = long long;
using V = vector<ll>;
```

### 爬楼梯：为什么第 0 级有一种走法？

每次走一级或两级。走到第 i 级的最后一步，只能从 i−1 或 i−2 来。两种走法互不重叠，所以相加。

| 台阶 i | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| 走法数 | 1 | 1 | 2 | 3 | 5 | 8 |

站在起点一步都不走，也算一种方案。这样从 0 直接跨到 2 的那条路径就被算进去了。初值已经管了 0 和 1，循环从 2 开始，避免访问负下标。

```cpp
ll stairs(int n) {  // 0 <= n <= 91
    V f(n + 1, 1);
    for (int i = 2; i <= n; ++i)
        f[i] = f[i-1] + f[i-2];
    return f[n];
}
```

### 打家劫舍：第 i 间选不选？

[198](https://leetcode.cn/problems/house-robber/) 要求不能选相邻的房子。令 f[i] 表示前 i 间的最大收益。不选这一间，保留 f[i−1]。选它，上一间必须跳过，收益是 f[i−2] 加当前金额。这里求最大值，不能把两条分支相加。

对 `[1,2,3,1]`，从空前缀开始，答案依次为 `0,1,2,4,4`。只需要最近两项，可以把表压成两个变量。

[213](https://leetcode.cn/problems/house-robber-ii/) 把房子围成了环。拿 `[2,3,2]` 来看，直接套直线版本会得到 4，恰好同时选了首尾。

我把环拆成两个区间，各算一次。**排除末间**和**排除首间**覆盖了所有合法方案，两边都不选也可以。两个区间有重叠，取较大的答案 3。

```cpp
ll line(const V& a, int l, int r) {  // 左闭右开 [l, r)
    ll prev2 = 0, prev = 0;
    for (int i = l; i < r; ++i) {
        ll cur = max(prev, prev2 + a[i]);
        prev2 = prev;
        prev = cur;
    }
    return prev;
}

ll ring(const V& a) {
    int n = a.size();
    if (n <= 1) return line(a, 0, n);
    return max(line(a, 0, n-1), line(a, 1, n));
}
```

### 开餐馆：把“相邻”换成“距离太近”

沿公路有若干候选位置 m，按坐标升序排列，利润为 p。两家店的距离必须**严格大于 k**。什么信息决定前面选过的店会不会影响下一家？

先看 `m = [1,4,5]`，`p = [6,10,7]`，k = 3。位置 1 和 4 恰好差 3，不能一起选。位置 1 和 5 却能赚 13，超过中间那家店的 10。

设 f[i] 为前 i 个位置的最优利润。如果选当前点，找到它之前所有距离合格的点。它们恰好构成一个前缀，设长度为 j，就能直接用 f[j]。随着当前点右移，j 只会向右走，整个扫描是 O(n)。

```cpp
ll restaurants(const V& m, const V& p, ll k) {
    int n = m.size(), j = 0;
    V f(n + 1);
    for (int i = 0; i < n; ++i) {
        while (j < i && m[i] - m[j] > k) ++j;
        f[i+1] = max(f[i], f[j] + p[i]);
    }
    return f[n];
}
```

把过去压缩成一个状态后，如果它已经足以决定接下来能做什么，就不用再翻出整条历史。这是我理解的**无后效性**。

## 二、线性 DP：结尾在哪里？

### 最长上升子序列与最大上升子序列和

`[1,2,100,3,4]` 里，最长严格上升子序列是 1、2、3、4，长度 4。和最大的是 1、2、100，只有三个数，和却有 103。**最大不一定是最长。**

两道题都允许跳过元素。要求以 a[i] 结尾时，必须看看每个更早且更小的 a[j]。

| 要求 | 只选自己 | 接到 j 后面 |
| --- | --- | --- |
| 最长长度 | 1 | length[j] + 1 |
| 最大和 | a[i] | sum[j] + a[i] |

```cpp
ll increasing(const V& a, bool bySum) {
    int n = a.size();
    V f(n);
    for (int i = 0; i < n; ++i) {
        ll gain = bySum ? a[i] : 1;
        f[i] = gain;
        for (int j = 0; j < i; ++j)
            if (a[j] < a[i]) f[i] = max(f[i], f[j] + gain);
    }
    return n ? *max_element(f.begin(), f.end()) : 0;
}
```

这里和下面两题都约定，有元素就至少选一个，空输入返回 0。把答案一开始写成 0 会漏掉全负数的最大和。只在内层循环更新答案，又会漏掉只有一个元素的情况。两种上升子序列写法都用 O(n²) 时间、O(n) 空间。

### 从连续子段和到最大乘积

连续意味着不能跳过中间的数。若子段以当前 x 结尾，要么从 x 重新开始，要么接在前一段后面。

```cpp
ll bestSum(const V& a) {
    if (a.empty()) return 0;
    ll end = a[0], ans = end;
    for (size_t i = 1; i < a.size(); ++i) {
        end = max(a[i], end + a[i]);
        ans = max(ans, end);
    }
    return ans;
}
```

把加号换成乘号，这样真的解决了吗？

试试 `[-2,3,-4]`。读完 3，最大的结尾乘积是 3，最小的是 −6。如果只留下 3，下一步就找不回 −6 × (−4) = 24 了。

| 当前值 | 以它结尾的最大乘积 | 以它结尾的最小乘积 |
| --- | ---: | ---: |
| −2 | −2 | −2 |
| 3 | 3 | −6 |
| −4 | 24 | −12 |

乘上负数会让大小关系反过来。每轮都要保留上一步的两个极值，算完两个候选乘积后才能覆盖它们。

```cpp
ll bestProduct(const V& a) {
    if (a.empty()) return 0;
    ll hi = a[0], lo = a[0], ans = hi;
    for (size_t i = 1; i < a.size(); ++i) {
        ll x = a[i], u = hi * x, v = lo * x;
        hi = max({x, u, v});
        lo = min({x, u, v});
        ans = max(ans, hi);
    }
    return ans;
}
```

两段代码都是 O(n) 时间、O(1) 额外空间。每次都允许从 x 开始，也就自然处理了中间出现 0 的情况。

## 三、最长公共子序列：两个前缀，一张表

把 `ABCBDAB` 和 `BDCABA` 写在纸上，分别从左到右圈出 `BCBA`。字符可以跳着选，顺序不能变。现在知道答案至少是 4，怎么知道没有更长的？

让 f[i][j] 表示两个字符串分别取前 i、j 个字符时的最长公共子序列长度。任意一个前缀为空，答案就是 0。

- 末字符相同，可以把这个字符接到左上角的解后面，长度加 1。
- 末字符不同，至少有一个末字符用不上。分别舍去一个，取上方和左方的较大值。

```cpp
int lcs(const string& a, const string& b) {
    int n = a.size(), m = b.size();
    vector<vector<int>> f(n+1, vector<int>(m+1));
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j)
            f[i][j] = a[i-1] == b[j-1]
                ? f[i-1][j-1] + 1 : max(f[i-1][j], f[i][j-1]);
    return f[n][m];
}
```

最后一行从空前缀开始是 `0 1 2 2 3 4 4`。右下角的 4 和手工找到的序列对上了。这版时间和空间都是 O(nm)。

## 四、背包：容量到底该从哪头开始扫？

### 0/1 背包和完全背包

先只放一种物品，重量 2，价值 3，背包容量 4。只允许取一次，答案是 3。允许无限次，答案是 6。两者的一维转移式看起来一模一样，差别藏在读取的那一格里。

设 f[i][j] 表示只考虑前 i 种物品、总重量不超过 j 时的最大价值。允许不装，初始值全为 0。以下重量都是正整数。

| 情况 | 不拿 | 拿一件，前提是 j ≥ w |
| --- | --- | --- |
| 0/1 | f[i−1][j] | f[i−1][j−w] + v |
| 完全 | f[i−1][j] | f[i][j−w] + v |

两列取最大值。装不下时只能继承上一行。完全背包拿了一件以后仍然可以继续拿同一种，所以它的第二项还在第 i 行。

```cpp
struct Item { int w; ll v; };

ll table(const vector<Item>& items, int m, bool unlimited) {
    int n = items.size();
    vector<V> f(n+1, V(m+1));
    for (int i = 1; i <= n; ++i) {
        auto [w, v] = items[i-1];
        for (int j = 0; j <= m; ++j) {
            f[i][j] = f[i-1][j];
            if (j >= w) {
                int row = unlimited ? i : i-1;
                f[i][j] = max(f[i][j], f[row][j-w] + v);
            }
        }
    }
    return f[n][m];
}
```

现在把表压成一行。只看前面那件重量为 2 的物品：

| 顺序 | 更新容量 4 时，容量 2 那格是多少？ | 最终一行 |
| --- | --- | --- |
| 从 4 降到 2 | 旧值 0 | 0 0 3 3 3 |
| 从 2 升到 4 | 新值 3 | 0 0 3 3 6 |

这就是我记住方向的办法：**想读上一层，就别让它被提前覆盖。想读本层，就先把它算出来。**

```cpp
void once(V& f, int w, ll v) {
    for (int j = int(f.size())-1; j >= w; --j)
        f[j] = max(f[j], f[j-w] + v);
}

ll pack(const vector<Item>& items, int m, bool unlimited) {
    V f(m+1);
    for (auto [w, v] : items) {
        if (!unlimited) once(f, w, v);
        else for (int j = w; j <= m; ++j)
            f[j] = max(f[j], f[j-w] + v);
    }
    return f[m];
}
```

压缩后空间从 O(nm) 降到 O(m)，时间仍是 O(nm)。物品和容量这两层循环都还在。

### NASA 的食物计划：多一个限制

每份食品只有一份，同时占用体积和载重，目标是让热量最高。把容量拆成两个坐标，两个方向都倒着扫。这里的 f[j][k] 表示**最多**用 j 体积和 k 质量，不必塞满。

```cpp
struct Food { int volume, mass; ll calories; };

ll food(const vector<Food>& foods, int h, int t) {
    vector<V> f(h+1, V(t+1));
    for (auto [x, y, value] : foods)
        for (int j = h; j >= x; --j)
            for (int k = t; k >= y; --k)
                f[j][k] = max(f[j][k], f[j-x][k-y] + value);
    return f[h][t];
}
```

### 象棋比赛：为什么不能把每格都初始化为 0？

每名选手有先手和后手两个分数。要**恰好**选 a 人先手、a 人后手，一人不能兼任。每人有三种选择：先手、后手、不选。

还没看任何选手时，恰好选 0 人、0 人能得 0 分。恰好选 1 人、0 人却根本做不到。题目分数为正，可以用 −1 标记不可达。

假设只需各一人，两位选手是 `(10,1)` 和 `(2,9)`。第一轮必须先到达 (1,0) 或 (0,1)，第二轮才能到达 (1,1)。如果两重循环都停在 1，这两条路就断了。

```cpp
struct Player { ll first, second; };

ll chessTable(const vector<Player>& players, int a) {
    int n = players.size();
    vector<vector<V>> f(n+1, vector<V>(a+1, V(a+1, -1)));
    f[0][0][0] = 0;
    for (int i = 1; i <= n; ++i) {
        auto [p, q] = players[i-1];
        for (int j = 0; j <= a; ++j)
            for (int k = 0; k <= a; ++k) {
                ll best = f[i-1][j][k];
                if (j && f[i-1][j-1][k] >= 0)
                    best = max(best, f[i-1][j-1][k] + p);
                if (k && f[i-1][j][k-1] >= 0)
                    best = max(best, f[i-1][j][k-1] + q);
                f[i][j][k] = best;
            }
    }
    return f[n][a][a];
}

ll chess(const vector<Player>& players, int a) {
    vector<V> f(a+1, V(a+1, -1));
    f[0][0] = 0;
    for (auto [p, q] : players) {
        for (int j = a; j >= 0; --j) {
            for (int k = a; k >= 0; --k) {
                ll best = f[j][k];  // 不选
                if (j > 0 && f[j-1][k] >= 0)
                    best = max(best, f[j-1][k] + p);
                if (k > 0 && f[j][k-1] >= 0)
                    best = max(best, f[j][k-1] + q);
                f[j][k] = best;
            }
        }
    }
    return f[a][a];  // 人数不够时返回 -1
}
```

把三维表里的选手维度压掉后，两个名额都逆序。这样读到的 f[j−1][k] 和 f[j][k−1] 都还没使用当前选手。上面例子的答案是 19。

### 完全背包求方案数：为什么 f[0] = 1？

面值互不相同，均为正整数，每种硬币不限数量。目标是恰好凑出 m，换一下硬币顺序算同一种方案。

不用任何硬币恰好凑出 0，有一种方案。这一格还负责启动后续计算，否则每格都只能得到 0。

```cpp
ll coinTable(const vector<int>& values, int m) {
    int n = values.size();
    vector<V> f(n+1, V(m+1));
    f[0][0] = 1;
    for (int i = 1; i <= n; ++i) {
        int x = values[i-1];
        for (int j = 0; j <= m; ++j) {
            f[i][j] = f[i-1][j];
            if (j >= x) f[i][j] += f[i][j-x];
        }
    }
    return f[n][m];
}

ll coins(const vector<int>& values, int m) {
    V f(m+1);
    f[0] = 1;
    for (int x : values)
        for (int j = x; j <= m; ++j)
            f[j] += f[j-x];
    return f[m];
}
```

二维时是 `f[i][j] = f[i-1][j] + f[i][j-x]`，分别表示不用当前面值和至少用一枚。先枚举面值，才能把 1+2 和 2+1 算作同一种。面值 1、2 凑 3 只有两种组合：1+1+1 和 1+2。

### 多重背包：剩下 3 件怎么办？

每种物品最多有 c 件。最直观的方法是把每件都当作独立的 0/1 物品，调用 c 次 once。数量大时，试着把同种物品捆成几包。

以 6 件为例，先捆 1 件，再捆 2 件，剩下 3 件就单独捆一包。前两包能表示 0、1、2、3，再加最后一包能表示 3、4、5、6。中间没有空缺。3 有两种拼法，求最大价值没关系，直接拿去数方案就会重复。

```cpp
struct Batch { int w; ll v; int count; };

ll bounded(const vector<Batch>& items, int m, bool split) {
    V f(m+1);
    for (auto [w, v, count] : items) {
        int left = min(count, m / w);
        if (!split) {
            for (int i = 0; i < left; ++i) once(f, w, v);
            continue;
        }
        for (ll block = 1; left > 0; block *= 2) {
            int take = int(min<ll>(block, left));
            once(f, w * take, v * take);
            left -= take;
        }
    }
    return f[m];
}
```

重量为 w 的物品最多也只能装下 ⌊m/w⌋ 件。先截掉多余的数量，再分组。每种物品需要扫描背包的次数从 c 次降到 O(log(c+1)) 次。

## 五、区间 DP：石子合并从最后一步想

有四堆石子 `[1,3,5,2]`，每次只能合并相邻两堆，代价为两堆的质量和。

- 先合 1 和 3，再把 4 和 5 合起来，总代价 4 + 9 + 11 = 24。
- 同样先合 1 和 3，接着去合 5 和 2，总代价 4 + 7 + 11 = 22。

我发现最后一次付的 11 根本躲不掉。真正可以省的，是在最后一次之前，怎么把左右两段分别合好。

令 f[l][r] 为把闭区间 [l,r] 合成一堆的最小代价。最后一次合并前，左边是 [l,k]，右边是 [k+1,r]。两边都不能为空，所以 **l ≤ k < r**。一堆不用合，代价为 0。用前缀和求整段质量，从短区间往长区间填。

```cpp
ll stones(const V& a) {
    int n = a.size();
    if (!n) return 0;
    V prefix(n+1);
    for (int i = 0; i < n; ++i) prefix[i+1] = prefix[i] + a[i];
    vector<V> f(n, V(n));
    for (int len = 2; len <= n; ++len) {
        for (int l = 0; l + len <= n; ++l) {
            int r = l + len - 1;
            ll best = f[l+1][r];  // k = l，左边只有一堆
            for (int k = l+1; k < r; ++k)
                best = min(best, f[l][k] + f[k+1][r]);
            f[l][r] = best + prefix[r+1] - prefix[l];
        }
    }
    return f[0][n-1];
}
```

把三种可能的最后切法都列出来，就能证明 22 确实最小。

| 左右分段 | 左侧最小代价 | 右侧最小代价 | 加上最后一次 |
| --- | ---: | ---: | ---: |
| [1] 与 [3,5,2] | 0 | 17 | 28 |
| [1,3] 与 [5,2] | 4 | 7 | 22 |
| [1,3,5] 与 [2] | 13 | 0 | 24 |

一共有 O(n²) 个区间，每段枚举 O(n) 个分割点，总时间 O(n³)，空间 O(n²)。

## 六、把手算的结果交给程序检查

把本文所有 C++ 代码块依次拼在一起，保存为 `dp1.cpp`。用 `g++ -std=c++17 dp1.cpp -o dp1` 编译，运行后应打印 `OK`。这些小例子特意包括空输入、单元素、全负数和刚好卡在距离限制上的情况。

```cpp
int main() {
    assert(stairs(0) == 1 && stairs(5) == 8);
    assert(line({1,2,3,1}, 0, 4) == 4);
    assert(ring({2,3,2}) == 3 && ring({7}) == 7);
    assert(restaurants({1,4,5}, {6,10,7}, 3) == 13);
    V a = {1,2,100,3,4};
    assert(increasing(a, false) == 4 && increasing(a, true) == 103);
    assert(increasing({-5,-2}, true) == -2);
    assert(bestSum({-3,-1,-2}) == -1);
    assert(bestProduct({-2,3,-4}) == 24);
    assert(lcs("ABCBDAB", "BDCABA") == 4 && lcs("", "a") == 0);
    for (bool many : {false, true}) {
        assert(table({{2,3}}, 4, many) == (many ? 6 : 3));
        assert(pack({{2,3}}, 4, many) == (many ? 6 : 3));
    }
    assert(food({{2,1,5},{1,2,4},{3,3,8}}, 3, 3) == 9);
    assert(chess({{10,1},{2,9}}, 1) == 19);
    assert(chess({{10,9}}, 1) == -1);
    assert(chessTable({{10,1},{2,9}}, 1) == 19);
    assert(coinTable({1,2}, 3) == 2);
    assert(coins({1,2}, 3) == 2 && coins({}, 0) == 1);
    for (bool split : {false, true})
        assert(bounded({{2,3,6}}, 14, split) == 18);
    assert(stones({1,3,5,2}) == 22 && stones({5}) == 0);
    cout << "OK\n";
}
```

写完这一轮，我最想记住的是三个小反例。只记最大值会丢掉 −6，容量正着扫会多拿一件，象棋人数从 1 开始枚举会漏掉第一名选手。下次转移式看起来很顺的时候，先拿最小的输入试一遍。
