---
layout: post
title: "系统学习 SuperSONIC｜人形机器人怎样把走路和操作连起来？"
description: "我从一次抓空开始，沿着脚、手和瓶子的运动读懂 SuperSONIC。再拆开 94% 的抓取成功率，看看一段演示能告诉我们什么。"
author: Junhong Liu
date: 2026-12-24 16:22:00 +0800
permalink: /supersonic/
tags: [SuperSONIC, 具身智能, 系列导读]
---

我看人形机器人收拾屋子的演示，最容易漏掉的是它停下来的那一步。

走到瓶子旁边，俯身，伸手，把瓶子捡起来。第一次看，我盯的是夹爪有没有合拢。把画面往前倒两秒，我更想知道，机器人为什么恰好停在那个位置？往后退半步，手可能够不着。再往前挪一点，低头时瓶子又可能被自己的身体挡住。等手伸出去，有些选择已经来不及改了。

这是我读 [NVIDIA GEAR 的 SuperSONIC](https://nvlabs.github.io/SuperSONIC/) 时想弄清楚的事。对于一台能走路、也能操作物体的人形机器人，前一个动作要给下一个动作留下什么条件？

这个系列里，我会让一台宇树 G1 做一件小事，**捡起厨房地上的瓶子，把它放进柜子**。这是我把项目里展示的能力串起来设计的读论文例子。真机演示、受控测试，以及我自己设的算例，会分开讲。

## 先算一算，手真的够得到吗？

我先做一个很强的简化。只看水平方向，把肩到夹爪接触面的最大距离设成 45 厘米，把肩到瓶身近侧的距离设成 50 厘米。假定两者等高，躯干也不动。这样一来，哪怕关节控制误差为零，手仍然够不到瓶子。

<figure id="ss-0.1" style="margin:1.8em 0 2em;line-height:1.65"><div style="border-radius:13px;background:#f5f8f5;color:#173b38;overflow:hidden;border:1px solid #c9dad4"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 327" role="img" aria-label="手臂伸到极限，瓶子还在范围外" style="width:100%;max-width:640px;display:block;margin:auto;font-family:system-ui,'PingFang SC',sans-serif"><text x="22" y="34" font-size="16" fill="#067567" font-weight="700" text-anchor="start">图 0.1</text><text x="86" y="34" font-size="19" fill="#173b38" font-weight="700" text-anchor="start">手臂伸到极限，瓶子还在范围外</text><path d="M22 51H478" stroke="#c4d5d0" stroke-width="1" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="24" y="78" font-size="17" fill="#ad4528" font-weight="700" text-anchor="start">A   手再伸也差 5 cm</text><path d="M24 165H476" stroke="#c4d5d0" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><rect x="332" y="127" width="140" height="38" rx="2" fill="#e2e8e5"/><g transform="translate(375 127)"><path d="M-5 -34H5V-27L11 -21V0H-11V-21L-5 -27Z" stroke="#ad4528" stroke-width="2" fill="#fae4d6" stroke-linecap="round" stroke-linejoin="round" /><rect x="-6" y="-39" width="12" height="6" rx="1" fill="#ad4528"/><rect x="-10" y="-17" width="20" height="9" rx="0" fill="#ad4528"/></g><path d="M84 110H335" stroke="#c4d5d0" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="5 5"/><path d="M60 159h43M75 158L98 138L82 126L84 110" stroke="#173b38" stroke-width="9" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="84" cy="93" r="10" fill="#173b38" stroke="none" stroke-width="2"/><path d="M84 110l115 0h126" stroke="#067567" stroke-width="8" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="199" cy="110" r="6" fill="#ffffff" stroke="#067567" stroke-width="3"/><path d="M333 99h-9v22h9" stroke="#067567" stroke-width="4" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path d="M335 88V126M364 88V126" stroke="#ad4528" stroke-width="1.6" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="3 3"/><text x="349" y="83" font-size="15" fill="#ad4528" font-weight="700" text-anchor="middle">5 cm</text><text x="24" y="213" font-size="17" fill="#067567" font-weight="700" text-anchor="start">B   身体向前移 5 cm</text><path d="M24 300H476" stroke="#c4d5d0" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><rect x="332" y="262" width="140" height="38" rx="2" fill="#e2e8e5"/><g transform="translate(375 262)"><path d="M-5 -34H5V-27L11 -21V0H-11V-21L-5 -27Z" stroke="#ad4528" stroke-width="2" fill="#fae4d6" stroke-linecap="round" stroke-linejoin="round" /><rect x="-6" y="-39" width="12" height="6" rx="1" fill="#ad4528"/><rect x="-10" y="-17" width="20" height="9" rx="0" fill="#ad4528"/></g><path d="M113 245H364" stroke="#c4d5d0" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="5 5"/><path d="M89 294h43M104 293L127 273L111 261L113 245" stroke="#173b38" stroke-width="9" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="113" cy="228" r="10" fill="#173b38" stroke="none" stroke-width="2"/><path d="M113 245l115 0h126" stroke="#067567" stroke-width="8" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="228" cy="245" r="6" fill="#ffffff" stroke="#067567" stroke-width="3"/><path d="M362 234h-9v22h9" stroke="#067567" stroke-width="4" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="360" cy="245" r="4" fill="#067567" stroke="none" stroke-width="2"/></svg></div><figcaption style="margin-top:.65em;font-size:.88em;color:var(--muted)">侧视示意，手臂长度和间隙做了夸张处理。两次伸手的关节姿势完全一样，只改变了站位。</figcaption></figure>

把整个人向前挪五厘米，几何上刚好够到。可「刚好」其实是一种很差的抓取姿态。肘关节已经伸直，瓶子再远一点就没法补偿。真要选站位，我反而希望肘部还留一点弯曲，让夹爪可以绕开瓶身、调整朝向，再把它提起来。

我把「还差多少」写成一个有正负号的量。正数表示沿这个方向仍有伸展余量，零表示刚好碰到。下面只看肩和瓶子的相对距离，数字都为教学假设。

~~~python
reach = 45  # 厘米
for advance in (0, 5, 10):
    distance = 50 - advance
    margin = reach - distance
    print(advance, margin)

# 身体前移   伸展余量
# 0         -5
# 5          0
# 10         5
~~~

最后一行看起来最好，可这道题里没有柜门、脚尖和地面，也没有考虑夹爪要从哪一侧接近。假如瓶子靠着柜子的底板，脚再往前就踢到了柜子。人很自然地会换成一前一后的站姿，或者侧过身去。我想从机器人身上看到的，恰好是这种手和脚之间的配合。

这也是我理解移动操作（loco-manipulation）的起点。走路决定手能到达的位置，伸手又会改变身体怎么维持平衡。即使最后由夹爪抓起瓶子，动作的成败可能在几步以前就埋下了。

## 先开柜门，还是先捡瓶子？

我最先写下的顺序是「捡起瓶子，走到柜子前，打开柜门」。把自己放到现场，立刻多出几个疑问。瓶子在哪只手里？把手在门的哪一侧？往外拉时，门扇会不会撞到另一只手里的瓶子？

现在假设柜门朝外开，瓶子挡在门扇扫过的区域。先开门可能把瓶子推倒。把瓶子移到一旁再去开门，多出一次放下和抓取，却能把工作空间腾出来。改动的只有瓶子在地面上的位置，合理的动作顺序就变了。

我把这段任务写成下面的伪代码。它表达的是我期望看到的决策逻辑。项目允许人或上层智能体组织技能，下面的几条判断由我为这个厨房例子设定。

~~~python
# 教学伪代码，假设柜门初始关闭
if bottle_in_door_path(scene):
    run_skill("抓取", bottle)
    run_skill("放置", clear_spot)
    scene = observe_again()

run_skill("打开", locate_handle(scene))
scene = observe_again()
if opening_is_wide_enough(scene):
    run_skill("抓取", locate_bottle(scene))
    if still_holding(observe_again()):
        run_skill("放置", shelf)
~~~

我特意没有从头到尾复用第一次看到的瓶子坐标。只要移动过瓶子，旧目标就失效了。即使瓶子纹丝不动，机器人转身之后，它在相机画面里的位置也会变。前一个问题要重新找物体，后一个问题可以靠跟踪同一个视觉目标来处理。

### 一句「抓取」交给谁？

在项目的演示中，可以看到两种入口。操作员在平板上选技能、点目标，也可以由上层智能体把长指令拆成一连串技能。往下看，两种入口都会遇到相同的问题。

| 我暂停的位置 | 要做的决定 | 对应模块 |
| --- | --- | --- |
| 柜门还没打开 | 先移开瓶子，还是直接去拉把手？ | System 2，安排技能和目标 |
| 手开始靠近瓶子 | 右手够不到时，脚要不要再往前？ | System 1，根据画面和身体状态预测动作片段 |
| 弯腰时身体有些前倾 | 此刻膝盖、髋和脚踝怎样一起调整？ | System 0，把运动指令落实到身体关节 |

我把表格从上往下读，得到的是一次任务的执行顺序。把它从下往上读，得到的是另一条线索。如果底层连弯腰都不稳，上层每次看到的抓取结果都会带着控制误差。反过来，身体跟踪得再准，目标点标在旁边的杯子上，它也只会很准确地去拿杯子。

这三个名字在这里对应具体的模块。阅读别的机器人项目时，我会重新找它的输入输出，尤其看谁接收图像、谁接收本体状态、谁给出关节目标。单凭 System 后面的数字，很容易把两个不同项目里的职责对错。

## 如果只能看一次慢放，我会记什么？

<figure id="ss-0.3" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 237" role="img" aria-label="我会在录像里留下哪三帧？" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 0.2　我会在录像里留下哪三帧？</text><rect x="10" y="53" width="148" height="44" rx="9" fill="#d4ebe4"/><text x="84" y="81" fill="#193f3b">伸手之前</text><text x="173" y="81" fill="#193f3b">→</text><rect x="188" y="53" width="302" height="44" rx="9" fill="#fff"/><text x="339" y="81" fill="#193f3b">脚停在哪儿？手肘还有多少余量？</text><rect x="10" y="111" width="148" height="44" rx="9" fill="#fae6cb"/><text x="84" y="139" fill="#193f3b">夹爪闭合时</text><text x="173" y="139" fill="#193f3b">→</text><rect x="188" y="111" width="302" height="44" rx="9" fill="#fff"/><text x="339" y="139" fill="#193f3b">瓶子在两指之间，还是已被推走？</text><rect x="10" y="169" width="148" height="44" rx="9" fill="#dae7f7"/><text x="84" y="197" fill="#193f3b">身体站起后</text><text x="173" y="197" fill="#193f3b">→</text><rect x="188" y="169" width="302" height="44" rx="9" fill="#fff"/><text x="339" y="197" fill="#193f3b">瓶子跟着离地，还是留在了原处？</text></svg></div><figcaption style="margin-top:8px;font-size:.92em">同一次抓取的三个检查点。把动作发出和结果出现分开记，才能看见错误从哪里开始。</figcaption></figure>

拿最难判断的一幕来说，手挡住瓶子，下一帧机器人已经开始起身。此时光看夹爪开合，很容易把「合拢」当成「抓住」。我会把头部相机、腕部相机和瓶子的实际运动按同一个时间轴排开。头部画面能看出整体站位，腕部画面往往还能看到夹爪附近发生了什么。最后要看瓶子有没有随手一起离开地面。

假设录到了下面三次失败。它们最后一帧都有一只空夹爪，但下一次实验应该改的东西很不一样。

| 观察到的第一处异常 | 我会先做的对照 |
| --- | --- |
| 手已经完全伸直，仍然差几厘米 | 固定瓶子和接近方向，只改变起始站位 |
| 手到了，闭合之前把瓶子推倒了 | 固定站位，回看夹爪接近方向和闭合时刻 |
| 瓶子已经离地，站起时又掉了 | 保持抓取位置，比较慢速起身和原动作 |

这些对照只能帮我缩小范围。例如慢一点起身就不掉了，可能和手臂加速度有关，也可能是夹爪本来就抓得很浅。再看一次腕部画面，比直接给某一层判错更有用。

### 动作数据在哪里发挥作用？

把录像看完，再去读数据表就容易多了。假如我只保留一条成功录像，可以看到哪些姿态先后出现，却看不到机器人被推了一下会怎样。把相同参考动作放进仿真，让身体从略有差别的起点出发，就能收集「偏掉以后怎么回来」的经验。这是我读 System 0 时最关心的事。

轮到 System 1，问题又变了。我希望它根据此刻看到的画面，选出接下来那一段运动。为此，镜头、身体状态和动作必须在时间上对应。把同一段上楼动作换成不同材质、光照和视角去渲染，增加的是视觉条件的变化。换一段台阶高度不同、需要重新落脚的动作，增加的才是另一种运动解法。

例如项目在楼梯数据上为约 8.4 万条轨迹分别渲染 15 次。两者相乘是约 126 万个渲染版本。如果我关心的是「见过多少种落脚方式」，就得回到前一个数，还要继续看轨迹之间到底差多少。这和下面读成功率时遇到的问题很像，先问清楚分母里放的是什么。

## 94% 的抓取成功率，能看出哪一步做得好吗？

项目公布的 G1 真机测试中，桌面抓取成功率是 94%，地面抓取是 78%。我第一眼看到的是相差 16 个百分点，第二眼才去看试验是怎么算的。每种设置测试 100 个物体，单次试验允许机器人在无人帮助的情况下最多重试两次。

这就有了两个不同的问题。第一次伸手有没有抓住？没抓住时，能不能自己发现偏差，重新挪脚再试？对收拾厨房来说，两种能力都重要。只看最终成功率，却拆不出各自的贡献。地面抓取多出来的困难究竟来自视角、可达性还是平衡，也需要额外实验来区分。

我给同一个结果编了两份可能的实验记录。下图只有最终比例沿用了桌面测试的数字，首次抓住和靠重试挽回的分布是我设的。

<figure id="ss-0.2" style="margin:1.8em 0 2em;line-height:1.65"><div style="border-radius:13px;background:#f5f8f5;color:#173b38;overflow:hidden;border:1px solid #c9dad4"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 260" role="img" aria-label="相同的最终成绩，两种抓取过程" style="width:100%;max-width:640px;display:block;margin:auto;font-family:system-ui,'PingFang SC',sans-serif"><text x="22" y="34" font-size="16" fill="#067567" font-weight="700" text-anchor="start">图 0.3</text><text x="86" y="34" font-size="19" fill="#173b38" font-weight="700" text-anchor="start">相同的最终成绩，两种抓取过程</text><path d="M22 51H478" stroke="#c4d5d0" stroke-width="1" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="24" y="81" font-size="17" fill="#173b38" font-weight="700" text-anchor="start">方案 A</text><text x="476" y="81" font-size="16" fill="#067567" font-weight="650" text-anchor="end">最终成功 94 次</text><rect x="24" y="94" width="452" height="25" rx="3" fill="#d2dad9"/><rect x="24" y="94" width="406.79999999999995" height="25" rx="2" fill="#067567"/><rect x="430.79999999999995" y="94" width="18.08" height="25" rx="0" fill="#d78a37"/><text x="24" y="144" font-size="16" fill="#067567" font-weight="650" text-anchor="start">首试 90 次成功</text><text x="245" y="144" font-size="16" fill="#8e4c0b" font-weight="650" text-anchor="middle">重试挽回 4 次</text><text x="476" y="144" font-size="16" fill="#4b6364" font-weight="600" text-anchor="end">失败 6 次</text><text x="24" y="186" font-size="17" fill="#173b38" font-weight="700" text-anchor="start">方案 B</text><text x="476" y="186" font-size="16" fill="#067567" font-weight="650" text-anchor="end">最终成功 94 次</text><rect x="24" y="199" width="452" height="25" rx="3" fill="#d2dad9"/><rect x="24" y="199" width="316.4" height="25" rx="2" fill="#067567"/><rect x="340.4" y="199" width="108.47999999999999" height="25" rx="0" fill="#d78a37"/><text x="24" y="249" font-size="16" fill="#067567" font-weight="650" text-anchor="start">首试 70 次成功</text><text x="245" y="249" font-size="16" fill="#8e4c0b" font-weight="650" text-anchor="middle">重试挽回 24 次</text><text x="476" y="249" font-size="16" fill="#4b6364" font-weight="600" text-anchor="end">失败 6 次</text></svg></div><figcaption style="margin-top:.65em;font-size:.88em;color:var(--muted)">我假设两组各做 100 次试验。绿色表示第一次就成功，橙色表示重试后成功，灰色表示最终失败。拆分数值只为解释统计口径。</figcaption></figure>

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

### 从一次抓取走到整段任务

如果柜门开了、瓶子也拿到了，最后却放到了柜子外面，这算几次成功？对抓取模块的测试，它可以是一次成功。对要求收好瓶子的人，任务还没完成。我会把这两份记录并排保留。

下面是我给自己设计的一份最小日志。每一行对应一次完整尝试，依次记下是否开够了门、是否拿稳、是否放进柜内。只统计实际走到这一步的样本，免得把开门失败又算作一次抓取失败。

~~~python
# 假设未进入的步骤记为 None
runs = [(True, True, True), (True, True, False),
        (True, False, None), (False, None, None)]
for name, column in zip(["开门", "抓取", "放置"], zip(*runs)):
    seen = [x for x in column if x is not None]
    print(name, sum(seen), "/", len(seen))
print("全程", sum(all(r) for r in runs), "/", len(runs))
# 开门 3 / 4，抓取 2 / 3，放置 1 / 2，全程 1 / 4
~~~

这四条记录里，进入放置阶段的只有两次。要是把四次都当成放置尝试，得到的 25% 恰好等于全程完成率，问题却被错误地归到了最后一步。这里之所以能把三个条件比例连乘起来，是因为它们来自同一批按顺序推进的任务。拿三个独立测试集的分数直接相乘，就没有这个保证。

## 我会怎样读这个系列？

想先把视频看懂，我建议从第一章开始，顺着一次开柜门追踪信息传递。更关心机器人为什么能站稳，可以直接读第二章的下蹲算例，再接第三章的门锁实验。两条线最后会在同一个问题上汇合，视觉模型想让机器人做的事，究竟用什么形式交给身体？

## 已发布的章节

### [01　从把瓶子放进柜子，看懂三层架构](/supersonic/architecture/)

为什么选中了把手，还要指定开门还是关门？为什么上层预测 1.6 秒，身体却每 20 毫秒更新一次？我沿着任务走一遍，再用楼梯上的落脚误差解释 Motion Token 和 Intention Token 各自的用途。

### [02　从 SONIC 到 SuperSONIC，为什么要学动作跟踪？](/supersonic/motion-tracking/)

如果手里已经有完整的动作捕捉数据，为什么还要训练控制器？我从一次下蹲讲起，把人体动作重定向、关节 PD 控制、强化学习和规模实验接起来，最后再回到那五厘米。

### [03　System 0 怎样用一个控制器学会七类任务？](/supersonic/system-0-training/)

手已经碰到把手，门却没开。我沿着这次失败，拆开共享 Actor 与七个 Critic 的分工，再算算为什么 24 分钟的开门参考动作分到了 16 张 GPU。

### [04　从 29 个关节到 96 维指令，Motion Token 和 Intention Token 各管什么？](/supersonic/action-tokens/)

从开抽屉到上楼梯，我把两类 Token 的时间窗、量化和训练标签逐项拆开。为什么手一直在动，意图标签却可以保持不变？

## 接下来想弄清楚的五个问题

| 计划章节 | 我想回答的问题 |
| --- | --- |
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
