---
layout: post
title: "系统学习 SuperSONIC｜人形机器人怎样把走路和操作连起来？"
description: "捡起地上的瓶子，再把它放进柜子。沿着这个任务，我把 SuperSONIC 拆成九个问题，从系统分工读到全身控制。"
author: Junhong Liu
date: 2026-12-24 16:22:00 +0800
permalink: /supersonic/
tags: [SuperSONIC, 具身智能, 系列导读]
---

如果一台人形机器人走到瓶子旁边，停稳了，手却差五厘米才够得着，我该改导航，还是改抓取？

我读 NVIDIA GEAR 的 [SuperSONIC](https://nvlabs.github.io/SuperSONIC/)，最想弄清楚的就是这五厘米。导航模块可能已经到达目标区域，手臂也可能准确执行了抓取轨迹。但只要脚多停了半步，后面的动作就得换一种做法。人伸手够东西时会顺势迈一步，拉开柜门时又会向后让出空间。把这些动作分别叫作走路、抓取和开门很方便，真的要让一具身体把它们连起来，麻烦就来了。

这也是我对 **loco-manipulation（移动操作）** 最直观的理解。脚下的位置决定手够得到哪里，手和环境的接触又会改变身体怎么站。研究这个问题，需要同时关心任务、视觉和全身运动。

## 先把这五厘米画出来

我先做一个很强的简化。只看水平方向，把肩到夹爪接触面的最大距离设成 45 厘米，把肩到瓶身近侧的距离设成 50 厘米。假定两者等高，躯干也不动。这样一来，哪怕关节控制误差为零，手仍然够不到瓶子。

<figure id="ss-0.1" style="margin:1.8em 0 2em;line-height:1.65"><div style="border-radius:13px;background:#f5f8f5;color:#173b38;overflow:hidden;border:1px solid #c9dad4"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 327" role="img" aria-label="手臂伸到极限，瓶子还在范围外" style="width:100%;max-width:640px;display:block;margin:auto;font-family:system-ui,'PingFang SC',sans-serif"><text x="22" y="34" font-size="16" fill="#067567" font-weight="700" text-anchor="start">图 0.1</text><text x="86" y="34" font-size="19" fill="#173b38" font-weight="700" text-anchor="start">手臂伸到极限，瓶子还在范围外</text><path d="M22 51H478" stroke="#c4d5d0" stroke-width="1" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="24" y="78" font-size="17" fill="#ad4528" font-weight="700" text-anchor="start">A   手再伸也差 5 cm</text><path d="M24 165H476" stroke="#c4d5d0" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><rect x="332" y="127" width="140" height="38" rx="2" fill="#e2e8e5"/><g transform="translate(375 127)"><path d="M-5 -34H5V-27L11 -21V0H-11V-21L-5 -27Z" stroke="#ad4528" stroke-width="2" fill="#fae4d6" stroke-linecap="round" stroke-linejoin="round" /><rect x="-6" y="-39" width="12" height="6" rx="1" fill="#ad4528"/><rect x="-10" y="-17" width="20" height="9" rx="0" fill="#ad4528"/></g><path d="M84 110H335" stroke="#c4d5d0" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="5 5"/><path d="M60 159h43M75 158L98 138L82 126L84 110" stroke="#173b38" stroke-width="9" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="84" cy="93" r="10" fill="#173b38" stroke="none" stroke-width="2"/><path d="M84 110l115 0h126" stroke="#067567" stroke-width="8" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="199" cy="110" r="6" fill="#ffffff" stroke="#067567" stroke-width="3"/><path d="M333 99h-9v22h9" stroke="#067567" stroke-width="4" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path d="M335 88V126M364 88V126" stroke="#ad4528" stroke-width="1.6" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="3 3"/><text x="349" y="83" font-size="15" fill="#ad4528" font-weight="700" text-anchor="middle">5 cm</text><text x="24" y="213" font-size="17" fill="#067567" font-weight="700" text-anchor="start">B   身体向前移 5 cm</text><path d="M24 300H476" stroke="#c4d5d0" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><rect x="332" y="262" width="140" height="38" rx="2" fill="#e2e8e5"/><g transform="translate(375 262)"><path d="M-5 -34H5V-27L11 -21V0H-11V-21L-5 -27Z" stroke="#ad4528" stroke-width="2" fill="#fae4d6" stroke-linecap="round" stroke-linejoin="round" /><rect x="-6" y="-39" width="12" height="6" rx="1" fill="#ad4528"/><rect x="-10" y="-17" width="20" height="9" rx="0" fill="#ad4528"/></g><path d="M113 245H364" stroke="#c4d5d0" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="5 5"/><path d="M89 294h43M104 293L127 273L111 261L113 245" stroke="#173b38" stroke-width="9" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="113" cy="228" r="10" fill="#173b38" stroke="none" stroke-width="2"/><path d="M113 245l115 0h126" stroke="#067567" stroke-width="8" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="228" cy="245" r="6" fill="#ffffff" stroke="#067567" stroke-width="3"/><path d="M362 234h-9v22h9" stroke="#067567" stroke-width="4" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="360" cy="245" r="4" fill="#067567" stroke="none" stroke-width="2"/></svg></div><figcaption style="margin-top:.65em;font-size:.88em;color:var(--muted)">侧视示意，手臂长度和间隙做了夸张处理。两次伸手的关节姿势完全一样，只改变了站位。</figcaption></figure>

把整个人向前挪五厘米，几何上刚好够到。可「刚好」其实是一种很差的抓取姿态。肘关节已经伸直，瓶子再远一点就没法补偿。真要选站位，我反而希望肘部还留一点弯曲，让夹爪可以绕开瓶身、调整朝向，再把它提起来。

这给了我一个具体的排查顺序。先固定双脚，看有没有满足关节限位、避碰和支撑条件的抓取姿态。再放开脚的位置，看看哪些站位同时允许伸手和收手。如果只有第二次能找到解，我会先调整接近位置。继续减小手臂的跟踪误差，补不上缺失的那段距离。

## 我打算带着一只瓶子读完整套系统

给机器人一句话，去厨房把地上的瓶子收进柜子。为了看清每个模块的作用，我想把同一个场景暂停三次。

**第一次，停在进厨房之前。** 柜门关着，瓶子在地上。假如先捡瓶子，余下那只手还方便开门吗？这一刻要决定的是接下来用哪个技能、目标在哪里。这是 System 2 的工作。

**第二次，停在手刚好挡住瓶子时。** 头部相机看不清瓶口，腕部相机可能还能看到。机器人要结合新的画面和身体状态，决定要不要屈膝、往前挪一点、什么时候闭合夹爪。System 1 在这里把眼前的情况转成一段身体运动计划。

**第三次，停在拿着瓶子起身时。** 同样是伸膝，重心偏前和重心偏后需要的控制并不一样。System 0 持续读身体反馈，把上层给出的运动目标转成关节指令。这个过程在前两次暂停时也一直在运行。

这三次暂停给了我两种读法。顺着任务往下看，我想知道一句话变成关节指令时，每一步补上了什么信息。沿着训练过程往上看，我想知道先把哪些身体能力练好，才能让上层换任务时少学一些东西。

## 一个数字，为什么要读两遍？

项目公布的 G1 真机测试中，桌面抓取成功率是 94%，地面抓取是 78%。我第一眼看到的是相差 16 个百分点，第二眼才去看试验是怎么算的。每种设置测试 100 个物体，单次试验允许机器人在无人帮助的情况下最多重试两次。

这就有了两个不同的问题。第一次伸手有没有抓住？没抓住时，能不能自己发现偏差，重新挪脚再试？对收拾厨房来说，两种能力都重要。只看最终成功率，却拆不出各自的贡献。地面抓取多出来的困难究竟来自视角、可达性还是平衡，也需要额外实验来区分。

所以写这个系列时，我会把论文报告的结果、为了理解机制构造的例子，以及我想做的验证分开。遇到一个模块，我会先追问它拿到了什么信息。再把它去掉，看看机器人会在哪一步犯错。

<figure id="ss-0.2" style="margin:1.8em 0 2em;line-height:1.65"><div style="border-radius:13px;background:#f5f8f5;color:#173b38;overflow:hidden;border:1px solid #c9dad4"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 260" role="img" aria-label="相同的最终成绩，两种抓取过程" style="width:100%;max-width:640px;display:block;margin:auto;font-family:system-ui,'PingFang SC',sans-serif"><text x="22" y="34" font-size="16" fill="#067567" font-weight="700" text-anchor="start">图 0.2</text><text x="86" y="34" font-size="19" fill="#173b38" font-weight="700" text-anchor="start">相同的最终成绩，两种抓取过程</text><path d="M22 51H478" stroke="#c4d5d0" stroke-width="1" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="24" y="81" font-size="17" fill="#173b38" font-weight="700" text-anchor="start">方案 A</text><text x="476" y="81" font-size="16" fill="#067567" font-weight="650" text-anchor="end">最终成功 94 次</text><rect x="24" y="94" width="452" height="25" rx="3" fill="#d2dad9"/><rect x="24" y="94" width="406.79999999999995" height="25" rx="2" fill="#067567"/><rect x="430.79999999999995" y="94" width="18.08" height="25" rx="0" fill="#d78a37"/><text x="24" y="144" font-size="16" fill="#067567" font-weight="650" text-anchor="start">首试 90 次成功</text><text x="245" y="144" font-size="16" fill="#8e4c0b" font-weight="650" text-anchor="middle">重试挽回 4 次</text><text x="476" y="144" font-size="16" fill="#4b6364" font-weight="600" text-anchor="end">失败 6 次</text><text x="24" y="186" font-size="17" fill="#173b38" font-weight="700" text-anchor="start">方案 B</text><text x="476" y="186" font-size="16" fill="#067567" font-weight="650" text-anchor="end">最终成功 94 次</text><rect x="24" y="199" width="452" height="25" rx="3" fill="#d2dad9"/><rect x="24" y="199" width="316.4" height="25" rx="2" fill="#067567"/><rect x="340.4" y="199" width="108.47999999999999" height="25" rx="0" fill="#d78a37"/><text x="24" y="249" font-size="16" fill="#067567" font-weight="650" text-anchor="start">首试 70 次成功</text><text x="245" y="249" font-size="16" fill="#8e4c0b" font-weight="650" text-anchor="middle">重试挽回 24 次</text><text x="476" y="249" font-size="16" fill="#4b6364" font-weight="600" text-anchor="end">失败 6 次</text></svg></div><figcaption style="margin-top:.65em;font-size:.88em;color:var(--muted)">我假设两组各做 100 次试验。绿色表示第一次就成功，橙色表示重试后成功，灰色表示最终失败。拆分数值只为解释统计口径。</figcaption></figure>

图里 A 的首次成功率是 90%，B 只有 70%。但只看第一次失败后的样本，A 挽回了 4/10，B 挽回了 24/30。两者都可以报 94%，一个更常一次抓住，另一个在这组样本中挽回了更高比例的失误。两组失败样本的难度也可能不同，所以我不会只凭这组比例判断哪个恢复策略更强。

### 用几行 Python 把分母找出来

我给每个物体只记一个数，1 表示首次抓住，2 或 3 表示第几次抓住，0 表示三次都没抓住。为了复现图中的两根柱子，我把所有挽回都放在第二次。这个安排只用于演示，原图看不出具体是第几次成功的。

~~~python
# 两组假设记录，每个元素对应一个物体
A = [1] * 90 + [2] * 4 + [0] * 6
B = [1] * 70 + [2] * 24 + [0] * 6

for runs in (A, B):
    first = runs.count(1)
    missed = len(runs) - first
    rescued = sum(k in (2, 3) for k in runs)
    final = (first + rescued) / len(runs)
    recovery = f"{rescued / missed:.0%}" if missed else "无样本"
    print(f"{first / len(runs):.0%}", recovery, f"{final:.0%}")

# 首次成功率  首次失败后的挽回率  最终成功率
# 90%       40%                94%
# 70%       80%                94%
~~~

我喜欢把 B 里的 24 个 2 全换成 3 再跑一次。三列结果纹丝不动，但机器人多抓了 24 次。看到这里，我才知道还得向实验日志要什么。

如果我来记录一次完整的抓取，我会同时记下首次成功率、限次重试后的成功率和完成时间。还想单独看一眼第一次失败后的画面。机器人是在原地又合了一次夹爪，还是后退、重新定位瓶身再抓？后一种行为，才真正用到了前一次失败提供的信息。

## 已发布的章节

### [01　从把瓶子放进柜子，看懂三层架构](/supersonic/architecture/)

为什么选中了把手，还要指定开门还是关门？为什么上层预测 1.6 秒，身体却每 20 毫秒更新一次？我沿着任务走一遍，再用楼梯上的落脚误差解释 Motion Token 和 Intention Token 各自的用途。

### [02　从 SONIC 到 SuperSONIC，为什么要学动作跟踪？](/supersonic/motion-tracking/)

如果手里已经有完整的动作捕捉数据，为什么还要训练控制器？我从一次下蹲讲起，把人体动作重定向、关节 PD 控制、强化学习和规模实验接起来，最后再回到那五厘米。

### [03　System 0 怎样用一个控制器学会七类任务？](/supersonic/system-0-training/)

手已经碰到把手，门却没开。我沿着这次失败，拆开共享 Actor 与七个 Critic 的分工，再算算为什么 24 分钟的开门参考动作分到了 16 张 GPU。

## 接下来想弄清楚的六个问题

| 计划章节 | 我想回答的问题 |
| --- | --- |
| 04　动作空间 | 怎样同时表达动作的形态和脚应该踩到的具体位置？ |
| 05　数据生产 | 真机示范如何扩展到仿真？底层控制器换了，旧数据还能不能用？ |
| 06　System 1 | 流匹配和分组自回归如何用不同方式生成同一种动作计划？ |
| 07　强化学习后训练 | 计划只执行了一部分，任务最终的奖励应该算给哪些动作？ |
| 08　System 2 | 如何判断上一步真的完成了？失败时该重试还是重新规划？ |
| 09　实验与复现 | 如果只能复现一个最小系统，我会保留哪些设计，用什么实验检验？ |

## 原始资料

- [SuperSONIC 项目与真机演示](https://nvlabs.github.io/SuperSONIC/)。我建议先看 Apartment cleanup，再对照 Results 里的试验条件。
- [SuperSONIC 技术报告](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf)。适合沿着系统接口追踪数据和训练流程。
- [SONIC 原论文](https://arxiv.org/html/2511.07820v1)。第二章会重点用到第 2.1 节的规模实验和第 3 节的控制方法。

---

[开始阅读第一章 · 整体架构 →](/supersonic/architecture/)
