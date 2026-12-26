---
title: "F# 的表达式问题"
---

假设我们在写一个小计算器，目前只认识整数和加法。输入 `1 + 2`，它既能算出 `3`，也能打印出 `(1 + 2)`。

现在有两项新需求。

1. **扩展数据类型**，让表达式可以包含乘法节点 `Mul`。
2. **扩展操作**，写一个 `size`，统计表达式树有几个节点。

在这个例子里，`1 + 2` 有两个整数节点和一个加法节点，所以 `size` 应该返回 3。先试着猜一下，哪项需求改动更少？

## 把操作写在每种节点里

```fsharp
[<AbstractClass>]
type Expr() =
    abstract member Eval : unit -> int
    abstract member Print : unit -> string

type Const(n: int) =
    inherit Expr()
    override _.Eval() = n
    override _.Print() = string n

type Add(left: Expr, right: Expr) =
    inherit Expr()
    override _.Eval() = left.Eval() + right.Eval()
    override _.Print() = $"({left.Print()} + {right.Print()})"

let sum = Add(Const(1), Const(2))
printfn "%s = %d" (sum.Print()) (sum.Eval())
```

加乘法时，新写一个继承 `Expr` 的类，实现求值和打印即可。若把 `Size` 作为新的抽象成员加到基类，已有的具体类就都得补上实现。

## 用可辨识联合和模式匹配

下面是独立的第二版。先集中列出表达式的所有形状，再为每个操作写一个函数。

```fsharp
type Expr =
    | Const of int
    | Add of Expr * Expr

let rec eval = function
    | Const n -> n
    | Add (l, r) -> eval l + eval r

let rec print = function
    | Const n -> string n
    | Add (l, r) -> $"({print l} + {print r})"

let rec size = function
    | Const _ -> 1
    | Add (l, r) -> 1 + size l + size r

let sum = Add(Const 1, Const 2)
printfn "%s = %d" (print sum) (eval sum)
printfn "%d" (size sum)
```

这次新增 `size` 不用碰求值和打印。反过来，若把 `Mul` 加进联合类型，就要回到这三个函数里补分支。

| 改动 | 按类组织 | 按函数组织 |
| --- | --- | --- |
| 增加乘法节点 | 增加一个类 | 扩充联合类型，逐个补齐匹配 |
| 增加节点计数 | 扩充抽象接口，逐个实现 | 增加一个函数 |

这就是表达式问题的由来。能否在保留静态类型检查的前提下，既方便增加数据变体，也方便增加操作，而且无需修改已有代码？

我在写 [[union-find|并查集]] 时想到了这个例子。选分量编号还是父节点，会影响程序运行时在哪一步花时间。选类还是模式匹配，会影响需求变化时要改哪些代码。两边都值得先问一句，接下来更常发生的是哪种变化？
