---
layout: post
title: "从两个位置开始，手算一次 Attention"
description: "一个位置和 Query 的点积明明是 0，为什么还有 27% 的权重？我用同一组数字手算、拖动分数，再把它扩展成一张因果注意力矩阵。"
tags: [LLM, Transformer]
---

我第一次认真看 Attention 的输出时，最想查的是那个零。

一个 Query 能读到两个位置 A 和 B。它和 A 的点积是 2，和 B 的点积是 0。如果我把 B 删掉，结果会不会完全一样？

我给两个位置各放了一条很容易辨认的信息，让 A 只贡献第一个坐标，B 只贡献第二个。算完之后，输出是 **[7.311, 2.689]**。第二个坐标保留了相当明显的痕迹。把 B 真的删掉，输出则变成了 **[10, 0]**。

这篇文章只追这一组数。先手算一次单头注意力，再改动一个条件，看看结果在哪里发生变化。最后把同样的计算搬到一条序列上，检查模型为什么读不到未来。

## 一、先拆开「和谁匹配」与「读到什么」

假设我在读一份实验记录，当前要找的是「第二轮实验的结果」。每一行有一段描述，旁边还有几个测量值。我可能根据实验条件去匹配行，再从匹配上的行里取出测量值。用来匹配的内容和最后需要的信息，完全可以长得不一样。

我用这个例子帮助自己区分三个向量。Query 表示当前位置拿什么去查，Key 表示某个位置拿什么参与匹配，Value 则是这个位置能提供的内容。在自注意力里，它们通常由同一组隐藏状态经过不同的线性投影得到。这里先跳过投影，直接写出投影后的数。

假设当前的查询向量（Query）是 `[1, 1, 1, 1]`。每个可见位置都提供两组数，键向量（Key）用来和查询做匹配，值向量（Value）提供最后要汇总的信息。

| 位置 | Key | Value | 与 Query 的点积 |
|:----|:----|:------|:----------------|
| A | [1, 1, 0, 0] | [10, 0] | 2 |
| B | [0, 0, 0, 0] | [0, 10] | 0 |

A 那个 2 很好算，前两个分量各贡献了 1，后两个分量都是 0。B 的 Key 恰好是零向量，所以无论拿什么 Query 和它点积，分数都是 0。可 B 的 Value 明明还有一个 10。接下来要确定的是，这个 10 最终能留下多少。

<figure id="ss-a.1" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 255" role="img" aria-label="同一行权重，分两路取值" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 1　同一行权重，分两路取值</text><rect x="135" y="51" width="230" height="44" rx="9" fill="#d4ebe4"/><text x="250" y="79" fill="#193f3b">Query   [1, 1, 1, 1]</text><text x="124" y="119" fill="#193f3b">↓ 对照 Key A</text><text x="376" y="119" fill="#193f3b">↓ 对照 Key B</text><rect x="13" y="129" width="222" height="44" rx="9" fill="#dae7f7"/><text x="124" y="157" fill="#193f3b">点积 2  →  缩放后 1</text><rect x="265" y="129" width="222" height="44" rx="9" fill="#fae6cb"/><text x="376" y="157" fill="#193f3b">点积 0  →  缩放后 0</text><text x="250" y="201" fill="#193f3b">两个分数一起做 Softmax</text><text x="124" y="236" fill="#193f3b">73.1% × [10, 0]</text><text x="376" y="236" fill="#193f3b">26.9% × [0, 10]</text></svg></div><figcaption style="margin-top:8px;font-size:.92em">Key 参与计算分数，Value 参与最后的加权求和。两侧权重使用同一个分母。</figcaption></figure>

我特意把 Query 和 Key 写成四维，把 Value 写成二维。点积要求 Query 和 Key 的最后一维对得上。到了取值时，每个位置已经只剩一个标量权重，它可以乘到任意长度的 Value 上，只要各位置的 Value 维度一致，结果就能相加。

这个例子里输出恰好是二维，很容易把它误读成「两个位置，所以输出两个数」。如果给每个 Value 再加一个分量，位置数仍是两个，输出却会变成三维。

## 二、把 2 和 0 变成 73% 和 27%

我会把缩放点积注意力写成一行，再给每一步标上中间结果。

~~~text
Attention(Q, K, V) = softmax(Q Kᵀ / √dₖ) V
~~~

### 第一步，先确定缩放的分母

这里的 dₖ 是一个 Key 的维度，等于 4。它和能看到几个位置、每个 Value 有多长无关。√4 等于 2，所以原始点积 [2, 0] 变成 [1, 0]。

### 第二步，把两个位置放进同一个分母

对这两个分数取指数，得到约 [2.7183, 1]。再除以两项的和 3.7183，得到一行权重。

| 位置 | 原始点积 | 缩放后 | 取指数 | 归一化后 |
| --- | ---: | ---: | ---: | ---: |
| A | 2 | 1 | 2.7183 | 0.7311 |
| B | 0 | 0 | 1 | 0.2689 |

现在可以回答开头那个问题的一半了。**exp(0) 等于 1**，所以 B 虽然匹配分为 0，仍在分母里占了一份。甚至不需要 Key 全为零，只要点积刚好抵消，比如把 B 的 Key 换成 [1, −1, 0, 0]，在这个 Query 下结果也一样。

### 第三步，让权重真正作用到内容上

A 贡献 0.7311 × [10, 0]，B 贡献 0.2689 × [0, 10]。逐个坐标相加，得到约 [7.311, 2.689]。这是这个注意力头在输出投影之前的结果。

我先用纯 Python 写一遍，方便停在任意一行看数字。把两个分数都减去最大值，是为了避免给很大的数取指数时溢出。

~~~python
from math import exp, sqrt

q = [1, 1, 1, 1]
keys = [[1, 1, 0, 0], [0, 0, 0, 0]]
values = [[10, 0], [0, 10]]

def dot(a, b):
    return sum(x * y for x, y in zip(a, b))

scores = [dot(q, k) / sqrt(len(q)) for k in keys]
m = max(scores)
e = [exp(s - m) for s in scores]
w = [x / sum(e) for x in e]
out = [dot(w, column) for column in zip(*values)]
print([round(x, 4) for x in w])    # [0.7311, 0.2689]
print([round(x, 4) for x in out])  # [7.3106, 2.6894]
~~~

最后一行计算用到了转置。第一列是两个位置分别能给第一个坐标的数 [10, 0]，第二列是 [0, 10]。这组例子过于整齐，转置前后刚好相同。为了避免代码写反了也看不出来，稍后我会换一组不对称的 Value 再验一次。

## 三、拖动一个分数，看看另一个位置发生什么

现在我固定 A 的缩放分数为 1，只改 B 的分数。可以先猜三个点。B 等于 1 时，两边是不是平分？B 等于 −1 时，它的权重会变成负数吗？把 B 屏蔽以后，A 原先那 73% 又去了哪里？

<figure id="ss-a.2" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 198" role="img" aria-label="把 B 的得分从 0 往下拉" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 2　把 B 的得分从 0 往下拉</text><text x="250" y="65" fill="#193f3b">A 的缩放分数固定为 1</text><rect x="30" y="84" width="440" height="23" rx="6" fill="#e2aa67"/><rect id="attbar" x="30" y="84" width="321.67" height="23" rx="6" fill="#236b60"/><text id="attweights" x="250" y="141">A 73.1%　·　B 26.9%</text><text id="attout" x="250" y="177" font-weight="bold">输出 [7.311, 2.689]</text></svg><div style="padding:0 6% 10px"><label>B 的缩放分数　<output id="attscore">0.0</output><input type="range" min="-5" max="5" step="0.1" value="0" id="attslide" style="width:100%;accent-color:#236b60"></label><label><input type="checkbox" id="attmask"> 屏蔽 B</label></div><script>(function(){function el(id){return document.getElementById("att"+id)}function update(){var s=Number(el("slide").value),a=el("mask").checked?1:1/(1+Math.exp(s-1));el("score").textContent=s.toFixed(1);el("bar").setAttribute("width",440*a);el("weights").textContent="A "+(100*a).toFixed(1)+"%　·　B "+(100*(1-a)).toFixed(1)+"%";el("out").textContent="输出 ["+(10*a).toFixed(3)+", "+(10*(1-a)).toFixed(3)+"]"}el("slide").oninput=update;el("mask").onchange=update})();</script></div><figcaption style="margin-top:8px;font-size:.92em">绿色是 A 的权重，橙色是 B 的权重。勾选屏蔽后只有 A 可见。</figcaption></figure>

把 B 拉到 1，两边各分一半，输出就是 [5, 5]。再推到 2，A 的权重变成约 26.9%。A 的 Query、Key 和 Value 全都没动，最后从 A 读出的量却少了。变化来自另一个位置进入了同一个分母。

把 B 拉到 −1，它仍然能分到约 11.9%。指数为正，负分也会得到正权重。勾选「屏蔽 B」，输出才变成 [10, 0]。我在做模型调试时，会把这个操作和下面另一种操作分开测试。

| 改动 | 权重 A、B | 输出 |
| --- | --- | --- |
| 保留原样 | 0.731、0.269 | [7.311, 2.689] |
| 只把 B 的 Value 清零 | 0.731、0.269 | [7.311, 0] |
| 在 Softmax 前屏蔽 B | 1、0 | [10, 0] |

后两行的第二个坐标都变成了零，区别藏在第一个坐标。清空内容时，B 仍参与竞争。屏蔽它以后，A 获得了全部权重。一个位置即使自己提供的内容全是零，也能改变其他位置的贡献。

### 只需要看两个分数的差吗？

只有两个可见位置时，我可以把 A 的权重写得再短一点。把分子分母同时除以 exp(A)，得到下面的表达式。

~~~python
from math import exp

def weight_a(a, b):
    return 1 / (1 + exp(b - a))

for pair in [(1, 0), (11, 10), (2, 0), (1, 1)]:
    print(pair, round(weight_a(*pair), 4))
# (1, 0)    0.7311
# (11, 10)  0.7311
# (2, 0)    0.8808
# (1, 1)    0.5
~~~

前两行解释了为什么可以放心减去最大值。同一行分数整体平移，彼此的差没有变。第三行却不同。把 [1, 0] 放大两倍，排序没变，第一名占到的份额从 73.1% 上升到了 88.1%。

这正好解释了开头为什么要除以 √dₖ。如果把点积看作许多项相加，在各乘积项独立、均值为零、方差为一的简化条件下，4 项的和标准差是 2，64 项就变成了 8。维度越大，分数差很容易跟着放大，Softmax 可能过早地把权重集中到少数位置。除以维度的平方根，能把这个量级拉回到比较稳定的范围。

## 四、把手算变成三次张量操作

到这里，换成 PyTorch 只需要盯住三个维度，查询个数、可见位置数和每个 Value 的长度。为了让代码里的形状和表格对得上，我先不加 batch 和多头维度。

~~~python
import torch

q = torch.tensor([[1., 1., 1., 1.]])
k = torch.tensor([[1., 1., 0., 0.],
                  [0., 0., 0., 0.]])
v = torch.tensor([[10., 0.],
                  [0., 10.]])

scores = q @ k.T / (k.size(-1) ** 0.5)
weights = scores.softmax(dim=-1)
print(weights)      # tensor([[0.7311, 0.2689]])
print(weights @ v)  # tensor([[7.3106, 2.6894]])
~~~

| 运算 | 形状变化 | 这一步留下了什么 |
| --- | --- | --- |
| q @ k.T | (1 × 4) 乘 (4 × 2) → 1 × 2 | 每个候选位置一个分数 |
| softmax(dim=-1) | 1 × 2 → 1 × 2 | 当前查询分给各位置的权重 |
| weights @ v | (1 × 2) 乘 (2 × 2) → 1 × 2 | 各位置内容加权后的两个分量 |

我第一次读这种代码时会在最后一步停一下。前一个 1 × 2 的第二维代表位置，后一个 1 × 2 的第二维代表内容。相同的形状掩盖了一次语义变化。把 Value 改成三维就明显多了。

下面只改 Value，沿用上一段算好的权重。A 的第三个分量设成 2，B 的第三个分量设成 6。

~~~python
# 接上段 PyTorch 代码
v3 = torch.tensor([[10., 0., 2.],
                   [0., 10., 6.]])
print(weights @ v3)  # tensor([[7.3106, 2.6894, 3.0758]])
print((weights @ v3).shape)  # torch.Size([1, 3])
~~~

第三个分量是 0.7311 × 2 加上 0.2689 × 6，约等于 3.076。A 占了更高的注意力权重，但在这个坐标上，B 的贡献约为 1.61，反而高于 A 的 1.46。以后再看注意力热力图，我会先问 Value 里有些什么，再判断某个位置对输出有多大影响。

## 五、给每个位置各算一行，未来的信息怎么挡住？

刚才只有一个 Query。如果一句话里有三个位置 A、B、C，让每个位置都提出自己的查询，就会得到三行分数。对自回归语言模型，训练时整句话已经摆在面前，A 却不能偷看 B 或 C。解决办法是给每一行规定不同的可见范围。

<figure id="ss-a.3" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 284" role="img" aria-label="因果掩码按行限制可见范围" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 3　因果掩码按行限制可见范围</text><text x="273" y="64" fill="#193f3b">被读取的位置（Key）</text><text x="155" y="94" fill="#193f3b">A</text><text x="57" y="134" fill="#193f3b">查询 A</text><rect x="102" y="106" width="106" height="44" rx="9" fill="#d4ebe4"/><text x="155" y="134" fill="#193f3b">可见</text><rect x="221" y="106" width="106" height="44" rx="9" fill="#e3e6e6"/><text x="274" y="134" fill="#193f3b">屏蔽</text><rect x="340" y="106" width="106" height="44" rx="9" fill="#e3e6e6"/><text x="393" y="134" fill="#193f3b">屏蔽</text><text x="274" y="94" fill="#193f3b">B</text><text x="57" y="188" fill="#193f3b">查询 B</text><rect x="102" y="160" width="106" height="44" rx="9" fill="#d4ebe4"/><text x="155" y="188" fill="#193f3b">可见</text><rect x="221" y="160" width="106" height="44" rx="9" fill="#d4ebe4"/><text x="274" y="188" fill="#193f3b">可见</text><rect x="340" y="160" width="106" height="44" rx="9" fill="#e3e6e6"/><text x="393" y="188" fill="#193f3b">屏蔽</text><text x="393" y="94" fill="#193f3b">C</text><text x="57" y="242" fill="#193f3b">查询 C</text><rect x="102" y="214" width="106" height="44" rx="9" fill="#d4ebe4"/><text x="155" y="242" fill="#193f3b">可见</text><rect x="221" y="214" width="106" height="44" rx="9" fill="#d4ebe4"/><text x="274" y="242" fill="#193f3b">可见</text><rect x="340" y="214" width="106" height="44" rx="9" fill="#d4ebe4"/><text x="393" y="242" fill="#193f3b">可见</text></svg></div><figcaption style="margin-top:8px;font-size:.92em">每行对应一次查询。A 只能读 A，B 能读 A 和 B，C 能读全部三个位置。</figcaption></figure>

我把前面那次手算放在第二行。让 B 的查询仍然是四个 1，A 和 B 的 Key 保持不变。再给未来的 C 一个很大的匹配分，以及一个显眼的 Value。这样只要屏蔽出了问题，第二行输出就会立刻变样。

~~~python
import torch

q = torch.ones(3, 4)  # 特意让三次查询相同
k = torch.tensor([[1., 1., 0., 0.],
                  [0., 0., 0., 0.],
                  [5., 5., 5., 5.]])
v = torch.tensor([[10., 0.], [0., 10.], [99., 99.]])
scores = q @ k.T / 2
visible = torch.ones(3, 3, dtype=torch.bool).tril()
masked = scores.masked_fill(~visible, -torch.inf)
w = masked.softmax(dim=-1)
print(w @ v)
assert torch.allclose(w.sum(-1), torch.ones(3))
assert w[1, 2].item() == 0
~~~

第一行只看得到 A，输出 [10, 0]。第二行在屏蔽前的分数是 [1, 0, 10]，第三项很大，屏蔽以后却只剩 [1, 0, −∞]，输出回到熟悉的 [7.311, 2.689]。第三行终于可以读 C，结果就很接近 [99, 99]。

我会做一个比看权重更直接的验证。把 C 的 Value 从 [99, 99] 改成 [−99, −99]，重新运行，前两行必须完全不受影响。第三行应该明显改变。假如前三行一起变了，我会先检查掩码方向，再看归一化是不是沿最后一维做的。

还有个边界要留心。这段代码里每个位置至少能读自己。若把某一整行全部填成负无穷，再直接对它做普通 Softmax，就可能出现 NaN。处理补齐位置时，我会先确认有没有这样的空行。

## 六、再回头看那个零

现在我会先问，零出现在计算的哪一步？点积为零，经过指数后仍占一份。Value 为零，这个位置仍会参与分配。掩码让位置不可见，其他可见位置才会重新分走它原来的份额。

读多头注意力的实现时，我仍会从其中一个头的一行开始。选定一个查询，看它能读到哪些位置，验证这一行的归一化，再挑一个输出坐标，把每个位置的权重乘上对应的 Value 分量。等这一行对上了，再去检查多个头如何拼接、投影。大矩阵里最让我放心的，往往就是那一个手算能对上的数字。

原文对照　[Attention Is All You Need](https://arxiv.org/abs/1706.03762) 第 3.2.1 节给出了缩放点积注意力，第 3.2.3 节解释了为什么要在解码器里屏蔽未来位置。
