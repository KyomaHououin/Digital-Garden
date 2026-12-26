---
title: 并查集：从动态连通性到渗流
---

这是我学习普林斯顿《算法》课程时写下的第一篇算法笔记，对应《算法》第 4 版第 1.5 节。

## 同一个数组，究竟存什么？

给 6 个点编号 0 到 5。先连 0 和 1，再连 2 和 3，最后连 1 和 2。即使从没直接连过 0 和 3，它们也已经连通。怎样在每次加边后快速回答这种问题？

连通关系具有自反性、对称性和传递性。把所有互相可达的点归到一起，就得到了一个连通分量。这里允许加边，不处理删边。

- `find(p)` 返回分量的代表。合并后代表可能改变。
- `connected(p, q)` 比较两个代表。
- `union(p, q)` 合并两个分量。若已连通，分量数保持不变。

把刚才三次合并代入前两种实现。约定前一个分量并入后一个分量。

| 操作 | Quick-Find 的分量编号 | Quick-Union 的父节点 |
| --- | --- | --- |
| 初始 | 0 1 2 3 4 5 | 0 1 2 3 4 5 |
| union(0, 1) | 1 1 2 3 4 5 | 1 1 2 3 4 5 |
| union(2, 3) | 1 1 3 3 4 5 | 1 1 3 3 4 5 |
| union(1, 2) | 3 3 3 3 4 5 | 1 3 3 3 4 5 |

最后一行最有意思。左边直接读出 0 属于分量 3。右边得沿着 0 → 1 → 3 走两步，代价换到了查找时。

## 一、Quick-Find 把工作放在合并时

先保存旧编号 pid，再扫描数组。若循环中直接比较 id[p]，一旦改写了 p 自己，后续比较的基准也会跟着变。

```java
public class QuickFindUF
{
    private int[] id;
    // 初始化：每个节点自成一个连通分量
    public QuickFindUF(int N)
    {
        id = new int[N];
        for (int i = 0; i < N; i++)
            id[i] = i;//每个节点的标识初始化成其本身
    }


    // 查找,直接返回当前节点的连通分量编号
    public int find(int p)
    {
        return id[p];
    }

    // 判断两节点是否处于同一连通分量
    public boolean connected(int p, int q)
    {
        return find(p) == find(q);  //若节点连通分量的编号相同,则节点连通.
    }

    // 合并两个节点所在的连通分量
    public void union(int p, int q)
    {
        int pid = find(p);
        int qid = find(q);

         // 已连通则直接返回
        if (pid == qid) return;

         // 遍历全数组，将所有pid分量的节点统一更新为qid
        for (int i = 0; i < id.length; i++)
        {
            if (id[i] == pid)
            {
                id[i] = qid;
            }
        }
    }
}
```

## 二、Quick-Union 只改一个根的父节点

把 p 所在树的根接到 q 所在树的根下。直接移动非根 p 可能拆散已有分量。依次合并 (0,1)、(1,2)、(2,3)，树就会长成一条链。

```java
public class QuickUnionUF
{
    private int[] id;
    //初始化数组
    public QuickUnionUF(int N)
    {
        id = new int[N];
        for (int i = 0; i < N; i++)
        {
            id[i] = i;
        }
    }

    //不断循环，查询根节点
    public int find(int i)
    {
        while (i != id[i])
        {
            i = id[i];
        }
        return i;
    }

    //判断是否连通
    public boolean connected(int p, int q)
    {
        return find(q) == find(p);
    }

    //连通两个节点
    public void union(int p, int q)
    {
        int i = find(p);
        int j = find(q);
        id[i] = j;
    }
}
```

## 三、按大小合并，再把查找路径减半

**为什么小树挂大树？** 一个节点每增加一层深度，它所在树的规模至少翻倍。从 1 个点开始，增加 k 层后至少有 $2^k$ 个点，因此深度最多为 $\lfloor\log_2 N\rfloor$。只有根上的 sz 值代表当前分量大小。

**查找时还能做什么？** 当路径为 0 → 1 → 2 → 3 时，先让 0 指向祖父 2，再从 2 继续查。这样会多写数组，却能缩短后续查找。

```java
public class WeightedHalvingUF
{
    private int[] id;
    private int[] sz;

    public WeightedHalvingUF(int n)
    {
        id = new int[n];
        sz = new int[n];
        for (int i = 0; i < n; i++)
        {
            id[i] = i;
            sz[i] = 1;
        }
    }

    public int find(int i)
    {
        while(i != id[i])
        {
            id[i] = id[id[i]];//这里是路径压缩的关键，每次循环都将以该节点为根的子树挂在其祖父节点上
            i = id[i];
        }
        return i;
    }

    public boolean connected(int p, int q)
    {
        return find(p) == find(q);
    }


    public void union(int p, int q)
    {
        int i = find(p);
        int j = find(q);
        if (i == j) return;
        if (sz[i] > sz[j])
        {
            id[j] = i;
            sz[i] += sz[j];
        }
        else
        {
            id[i] = j;
            sz[j] += sz[i];
        }
    }
}
```

| 实现 | 查找 | 合并（含查找） |
| --- | --- | --- |
| Quick-Find | O(1) | 最坏 O(N) |
| Quick-Union | 最坏 O(N) | 最坏 O(N) |
| 只按大小合并 | 最坏 O(log N) | 最坏 O(log N) |
| 按大小合并并路径减半 | 均摊 O(α(N)) | 均摊 O(α(N)) |

三种代码的初始化和空间开销都是 O(N)。α 是增长很慢的反阿克曼函数，均摊界描述一系列操作的平均代价，单次查找仍可能经过多层。

> 写到这里，我想起了 [[expression-problem|F# 的表达式问题]]。并查集的表示方式决定了合并和查询的成本。换到表达式树上，代码的组织方式又会怎样影响增加乘法和增加节点计数的难度？

## 四、渗流模型为什么要两套并查集？

在 n × n 的网格上逐个打开格子，只连接上下左右已经开放的邻居。行列从 1 开始，格子编号为 `(row - 1) * n + col - 1`。再加一个虚拟顶点和一个虚拟底点。

考虑下面的 3 × 3 网格，圆圈表示开放。

```text
○ ■ ■
○ ■ ■
○ ■ ○
```

左列已贯通，右下角却与水源隔开。若所有开放的底行格都接到同一虚拟底点，右下角就能通过它绕回左列，被误判为已充水。这就是回流问题（backwash）。

- `ufPercolate` 同时接顶和底，只回答整个网格是否贯通。
- `ufFull` 只接顶，用来判断某个开放格是否和水源相连。

以下两个类沿用课程的 algs4 库。这里调用库中的 WeightedQuickUnionUF，前三个类可以单独练习。

```java
import edu.princeton.cs.algs4.WeightedQuickUnionUF;

public class Percolation
{
    private boolean[][] openGrid;
    private int n;
    private int openCount;
    private WeightedQuickUnionUF ufFull;
    private WeightedQuickUnionUF ufPercolate;
    private int virtualTop;
    private int virtualBottom;


    // 创建 n×n 网格，所有格子初始阻塞，并初始化参数
    public Percolation(int n)
    {
        if (n <= 0)
        {
            throw new IllegalArgumentException("n must be positive");
        }
        openGrid = new boolean[n+1][n+1];
        this.n = n;
        int totalSites = n*n;//总格点数
        openCount = 0;//打开的数量
        ufFull = new WeightedQuickUnionUF(totalSites + 2);
        ufPercolate = new WeightedQuickUnionUF(totalSites + 2);
        virtualTop = totalSites;//虚拟顶，格点的编号是从0到n*n-1的，所以这里编号直接赋值为n*n
        virtualBottom = totalSites + 1;//虚拟底
    }

    //判断输入格点是否有效
    private void validate(int row, int col)
    {
        if (row < 1 || row > n || col < 1 || col > n)
        {
            throw new IllegalArgumentException("index out of bounds");
        }
    }

    //获取当前格点映射到一维的编号
    private int getID(int row, int col)
    {
        validate(row, col);
        return (row - 1) * n + (col - 1);
    }

    // 打开指定格子，已打开则无操作
    public void open(int row, int col)
    {
        validate(row, col);
        if (isOpen(row, col)) return;

        openGrid[row][col] = true;
        openCount++;
        int curr = getID(row, col);

        if (row == 1)
        {
            ufFull.union(curr, virtualTop);
            ufPercolate.union(curr, virtualTop);
        }

        if (row == n)
        {
            ufPercolate.union(curr, virtualBottom);
        }

        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
        for (int[] dir : dirs)
        {
            int r = row + dir[0];
            int c = col + dir[1];
            if (r >= 1 && r <= n && c >= 1 && c <= n && isOpen(r, c))
            {
                int neighbor = getID(r, c);
                ufFull.union(neighbor, curr);
                ufPercolate.union(neighbor,curr);
            }
        }

    }

    // 判断格子是否开放
    public boolean isOpen(int row, int col)
    {
        validate(row, col);
        return openGrid[row][col];
    }

    // 判断格子是否连通顶部水源
    public boolean isFull(int row, int col)
    {
        validate(row, col);
        if (!isOpen(row, col)) return false;
        return ufFull.find(getID(row, col)) == ufFull.find(virtualTop);
    }

    // 返回已开放格子总数
    public int numberOfOpenSites()
    {
        return openCount;
    }

    // 判断系统是否发生渗流（顶部连通底部）
    public boolean percolates()
    {
        return ufPercolate.find(virtualTop) == ufPercolate.find(virtualBottom);
    }

}
```

## 五、用蒙特卡洛模拟估计阈值

每轮从全阻塞的网格开始，均匀随机选取格子，重复抽中已开放格时不增加计数。首次贯通就停止，记录开放格数除以总格数。上图若右下角最后打开，首次贯通时就只有 3 格开放，记录值是 3/9。

固定网格边长 n，重复 T 轮，计算均值和样本标准差 s。样本量足够大时，可用均值加减 $1.96s/\sqrt{T}$ 近似估计该尺寸下平均首次贯通比例的 95% 置信区间。增加轮数可以减小随机误差，有限网格与无限网格之间的差异仍需通过改变 n 来观察。只做一轮时无法估计样本标准差。

```java
import edu.princeton.cs.algs4.StdStats;
import edu.princeton.cs.algs4.StdRandom;

//初始化模拟实验，执行指定次数的独立渗流实验，记录每一次的渗流阈值
public class PercolationStats
{
    private int trials;
    private double[] thresholds; //该数组用于存放每次实验所获得的概率p
    public PercolationStats(int n, int trials)
    {
        if(n <= 0 || trials <= 0)
        {
            throw new IllegalArgumentException("n and trials must be positive");
        }
        this.trials = trials;
        thresholds = new double[trials];

        for (int t = 0; t < trials; t++)
        {
            Percolation perc = new Percolation(n);
            //不断循环直至渗流，并估计出此时的概率p
            while(!perc.percolates())
            {
                int r = StdRandom.uniformInt(1, n + 1);
                int c = StdRandom.uniformInt(1, n + 1);
                perc.open(r, c);
            }
            double p =(double) perc.numberOfOpenSites() / (n*n);
            thresholds[t] = p;
        }
    }

     //返回所有实验样本的渗流阈值平均值
    public double mean()
    {
        return StdStats.mean(thresholds);
    }
    //返回实验样本阈值的标准差，反映数据波动范围
    public double stddev()
    {
        return StdStats.stddev(thresholds);
    }
    // 返回 95% 置信区间的下界
    public double confidenceLo()
    {
        return mean() - 1.96 * stddev() / Math.sqrt(trials);
    }
    // 返回 95% 置信区间的上界
    public double confidenceHi()
    {
        return mean() + 1.96 * stddev() / Math.sqrt(trials);
    }
   // 测试案例
    public static void main(String[] args)
    {
        int n = Integer.parseInt(args[0]);
        int T = Integer.parseInt(args[1]);
        PercolationStats stats = new PercolationStats(n, T);

        System.out.println("mean                    = " + stats.mean());
        System.out.println("stddev                  = " + stats.stddev());
        System.out.println("95% confidence interval = [" + stats.confidenceLo() + ", " + stats.confidenceHi() + "]");
    }
}
```

## 复现与自测

每个代码块按 public class 的名字单独保存为同名 .java 文件。将 algs4.jar 放在同一目录，在 Windows 下执行：

```powershell
javac -encoding UTF-8 -cp ".;algs4.jar" QuickFindUF.java QuickUnionUF.java WeightedHalvingUF.java Percolation.java PercolationStats.java
java -cp ".;algs4.jar" PercolationStats 20 100
```

1. 按开头的顺序合并三次，0 和 3 连通，0 和 4 仍分离。再合并一次 0 和 3，结果不变。
2. 1 × 1 网格初始不贯通，打开唯一格后贯通，重复打开时计数仍为 1。
3. 复现上面的 3 × 3 网格，检查 percolates() 为 true，isFull(3, 3) 为 false。

回到开头，三种实现回答的是同一个问题。换一个数组含义，就改变了合并和查询各自承担的工作。到了渗流模型，先分清想问哪一种连通性，才能决定哪些边可以加入。

