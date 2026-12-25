---
layout: post
title: "SuperSONIC 04｜从 29 个关节到 96 维指令，Motion Token 和 Intention Token 各管什么？"
description: "把手往右移五厘米，机器人该改哪一部分动作？我用抽屉和楼梯拆解两类 Token，再看为什么开抽屉的意图标签可以一直不变。"
author: Junhong Liu
date: 2026-12-25 00:04:00 +0800
permalink: /supersonic/action-tokens/
tags: [SuperSONIC, 具身智能, 动作空间]
---

[系统学习 SuperSONIC · 系列目录](/supersonic/)　/　第 4 章

[上一章](/supersonic/system-0-training/)里，我把门把手和抽屉把手的运动画在了一起。刚开始拉的时候，两只手几乎都朝正后方走。再拉一段，门把手沿圆弧拐向铰链，抽屉把手还在沿直线走。现在轮到上层模型给身体发指令了。我应该把那条圆弧上的点发下去，还是直接告诉肩膀、手肘和手腕各转多少度？

SuperSONIC 在中间放了两组数。Motion Token 占 64 维，Intention Token 占 32 维。身体控制器读完这 96 个数，还要结合机器人此刻的状态，才给出 29 个身体关节的目标。

我第一眼的疑问是，明明只有 29 个关节，为什么动作越编码越长？读到后面又碰到一个更奇怪的细节。**机器人从伸手到拉开抽屉，手的位置一直在变，可训练视觉策略时，Intention Token 的示范标签却可以从头到尾都一样。**

这一章我想把这两个问题放在一起讲。先看执行时控制器收到了什么，再倒回去看训练时这些数从哪里来。

## 一、如果让我给机器人设计一个动作接口

假设机器人距离抽屉稍远，右手再往前伸五厘米才能握住把手。我可以把这件事写成几种不同的指令。

| 给下层的指令 | 我已经决定了什么 | 还有什么需要解决 |
| --- | --- | --- |
| 下一步的关节目标 | 每个关节往哪里转 | 手脚怎样配合，受力后下一步如何改 |
| 右手的目标位姿 | 手到哪里、朝哪个方向 | 屈膝、转腰和迈步怎样分担这五厘米 |
| 未来一段全身参考 | 手、脚、躯干之间的配合 | 怎样让真实身体跟上这段参考 |
| 学出来的运动表示 | 用控制器训练过的表示描述动作 | 怎样编码、解码，以及换控制器后能否复用 |

如果只给右手目标，身体有不少选择。站稳时，我可以略微前倾。如果已经踮起脚尖，前倾的余地就很小了，先迈一小步可能更合适。反过来，假如每个关节的位置都已经给定，怎样协调这一步的责任就更多落到了生成关节目标的一侧。

SuperSONIC 把这段分工放在视觉策略 System 1 和全身控制器 System 0 之间。读图时，我会从 80 步的计划中只抽出一行。这样就不用同时考虑整段动作和当下要发的命令。

<figure id="ss-4.1" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 332" role="img" aria-label="一个控制步里，谁负责什么？" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 4.1　一个控制步里，谁负责什么？</text><rect x="79" y="50" width="342" height="42" rx="8" fill="#dae7f6"/><text x="250" y="77" fill="#193f3b">System 1 预测的动作片段 · 取第 t 步</text><path d="M250 92V106H86V123M250 106V123M250 106H414V123" stroke="#507973" fill="none" stroke-width="2"/><rect x="6" y="123" width="160" height="42" rx="8" fill="#d4ebe4"/><text x="86" y="150" fill="#193f3b">运动 z · 64 维</text><rect x="170" y="123" width="160" height="42" rx="8" fill="#f9e3cb"/><text x="250" y="150" fill="#193f3b">意图 c · 32 维</text><rect x="334" y="123" width="160" height="42" rx="8" fill="#dae7f6"/><text x="414" y="150" fill="#193f3b">左右夹爪命令</text><path d="M86 165V178H250V165M168 178V194M414 165V266" stroke="#507973" fill="none" stroke-width="2"/><rect x="9" y="194" width="318" height="42" rx="8" fill="#d4ebe4"/><text x="168" y="221" fill="#193f3b">控制解码器 + 当前本体观测</text><text x="168" y="259" fill="#193f3b">↓</text><rect x="9" y="268" width="318" height="42" rx="8" fill="#d4ebe4"/><text x="168" y="295" fill="#193f3b">29 个身体关节目标</text><rect x="334" y="268" width="160" height="42" rx="8" fill="#dae7f6"/><text x="414" y="295" fill="#193f3b">两个夹爪</text></svg></div><figcaption style="margin-top:8px;font-size:.92em">自主执行时的数据流。橙色分支占 32 维，是否使用随时间变化的监督标签取决于任务。</figcaption></figure>

~~~python
# 执行伪代码，只展开一个控制步
plan = system1.predict(images, instruction, target, history)
z, c, left, right = plan[t]

# 同一行计划，换了身体状态，解码结果也可能变
body = robot.read_proprioception()
q_cmd = control_decoder(z, c, body)
robot.send(body=q_cmd, grippers=(left, right))
~~~

这里有两处容易数错。第一，表里写作 z 的 Motion Token 实际由两个 32 维向量组成，c 是另一个 32 维向量。第二，左右夹爪另有各自的控制命令。96 维只算身体控制用的表示，不能把夹爪闭合的时刻漏掉。

我也不会把前 32 维理解成上半身、后 32 维理解成下半身。报告规定了向量的形状，具体怎样分配信息由训练决定。想知道 z 能表达什么，最直接的办法是回去看生成它的编码器读过哪些数据。

## 二、Motion Token 是一帧，还是一段动作？

我把三段录像都停在机器人直立的那一帧。一段接下来继续站立，一段准备蹲下，另一段即将向前迈步。只截图看，很难说哪张图里的人马上要走。把进度条往后拖半秒，膝盖先弯还是脚先抬就清楚了。

构造机器人运动表示时，编码器从当前时刻开始，每隔 0.1 秒读一帧参考运动，一共读十帧。每帧包含 29 个关节角、29 个关节速度和 6 个表示根节点朝向的数。朝向相对于机器人当前的航向表达。把这十帧排起来，输入就是 **10 × (29 + 29 + 6) = 640 维**。

我用下面这段伪代码记它的索引。假定参考已经按 50 Hz 采样，而且片段末尾有足够的未来帧。

~~~python
# System 0 训练时，从已知参考构造运动指令
def motion_at(ref, t, heading):
    frames = []
    for k in range(10):
        f = ref[t + 5 * k]  # 5 个控制步 = 0.1 秒
        rot = rotation_6d(relative_to(f.root, heading))
        frames.append(concat(f.q, f.dq, rot))
    latent = robot_encoder(flatten(frames))  # 640 → 64
    return fsq(latent)
~~~

如果 t 是第 100 帧，读的就是第 100、105、110 帧，一直到第 145 帧。过了 20 毫秒，下一个窗口从第 101 帧开始。两个窗口覆盖的时间高度重叠，采到的帧却错开了一格。

所以我的答案是，**一组 z 用在一个控制时刻，但形成这组数的依据是一段运动。** 它能让身体在手碰到把手之前就开始为后退做准备。也正因为如此，拿 64 维和当前 29 个关节目标直接比较，很容易把时间信息算丢。

<figure id="ss-4.2" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 271" role="img" aria-label="同样十个采样点，能看到多远？" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 4.2　同样十个采样点，能看到多远？</text><text x="151" y="64" fill="#246d65">身体运动 · 每 0.1 秒</text><path d="M50 85h198" stroke="#246d65" stroke-width="2"/><circle cx="50" cy="85" r="5" fill="#246d65"/><circle cx="72" cy="85" r="5" fill="#246d65"/><circle cx="94" cy="85" r="5" fill="#246d65"/><circle cx="116" cy="85" r="5" fill="#246d65"/><circle cx="138" cy="85" r="5" fill="#246d65"/><circle cx="160" cy="85" r="5" fill="#246d65"/><circle cx="182" cy="85" r="5" fill="#246d65"/><circle cx="204" cy="85" r="5" fill="#246d65"/><circle cx="226" cy="85" r="5" fill="#246d65"/><circle cx="248" cy="85" r="5" fill="#246d65"/><text x="151" y="129" fill="#3967a1">全局部位目标 · 每 0.1 秒</text><path d="M50 150h198" stroke="#3967a1" stroke-width="2"/><circle cx="50" cy="150" r="5" fill="#3967a1"/><circle cx="72" cy="150" r="5" fill="#3967a1"/><circle cx="94" cy="150" r="5" fill="#3967a1"/><circle cx="116" cy="150" r="5" fill="#3967a1"/><circle cx="138" cy="150" r="5" fill="#3967a1"/><circle cx="160" cy="150" r="5" fill="#3967a1"/><circle cx="182" cy="150" r="5" fill="#3967a1"/><circle cx="204" cy="150" r="5" fill="#3967a1"/><circle cx="226" cy="150" r="5" fill="#3967a1"/><circle cx="248" cy="150" r="5" fill="#3967a1"/><text x="151" y="194" fill="#a95524">双手目标位姿 · 每 0.2 秒</text><path d="M50 215h396" stroke="#a95524" stroke-width="2"/><circle cx="50" cy="215" r="5" fill="#a95524"/><circle cx="94" cy="215" r="5" fill="#a95524"/><circle cx="138" cy="215" r="5" fill="#a95524"/><circle cx="182" cy="215" r="5" fill="#a95524"/><circle cx="226" cy="215" r="5" fill="#a95524"/><circle cx="270" cy="215" r="5" fill="#a95524"/><circle cx="314" cy="215" r="5" fill="#a95524"/><circle cx="358" cy="215" r="5" fill="#a95524"/><circle cx="402" cy="215" r="5" fill="#a95524"/><circle cx="446" cy="215" r="5" fill="#a95524"/><text x="50" y="251" fill="#193f3b">当前</text><text x="248" y="251" fill="#193f3b">0.9 s</text><text x="446" y="251" fill="#193f3b">1.8 s</text><path d="M248 93V236M446 220V236" stroke="#798f87" stroke-dasharray="4 4"/></svg></div><figcaption style="margin-top:8px;font-size:.92em">System 0 构造训练条件时的时间窗。当前时刻也占一个点，因此十个点之间有九段间隔。</figcaption></figure>

顺着图往下看，我又遇到了 1.8 秒。第一章里 System 1 一次只预测 80 步，也就是 1.6 秒。难道控制器还要向未来借 0.2 秒的图像？

这里的两把尺子量的是不同的东西。1.8 秒描述制作某一时刻的手部参考条件时，从已录好的运动里往后取多远。1.6 秒描述视觉策略一次要输出多少步计划。自主执行时，视觉策略根据已有观测预测动作表示，手上没有一段未来录像可以查。

## 三、把整个动作平移五厘米，会丢掉什么？

现在我把机器人和它的参考骨架一起往右平移五厘米，保持每个关节角、速度和朝向都不变。回头检查那 640 个数，会发现它们可以一个都不变。偏偏抽屉还钉在原来的位置。原来正好能抓住把手的动作，这次可能从右侧擦过去。

这件事让我理解了为什么还要留一条通道给空间目标。运动编码器的输入里没有直接列出把手在房间里的绝对位置。训练全身控制器时，Intention Encoder 还可以收到手和身体要到达哪里的信息。这里的 intention 跟「把厨房收拾干净」那种长程意图相隔很远。

### 784 个输入值是怎么凑出来的？

我按[技术报告表 27](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=99)把意图编码器的输入拆开算了一遍。

| 输入 | 数量 | 我用它回答的问题 |
| --- | ---: | --- |
| 左右夹爪条件 | 2 | 这时两侧夹爪的目标是什么？ |
| 双手末端位姿轨迹 | 360 | 接下来双手要移动到哪里、怎样转腕？ |
| 全局身体部位轨迹 | 420 | 脚、骨盆等部位在场景里该去哪里？ |
| 两个存在标记 | 2 | 这次有没有提供手部和全局轨迹？ |
| 合计 | 784 | 编码、量化后得到 32 维 c |

最容易少算的是双手这一行。每只手有十个位姿，每个位姿用三维位置和六维旋转表示，一共 90 个数。算到这里，两只手应该是 180，表里怎么写了 360？

答案藏在表格脚注里。每只手除这 90 个值以外，还拼接了 90 个相对当前手部位姿的差值。报告说明，在这里采用的手部坐标系下，这两组值重合。于是存储形状是 **2 × (90 + 90) = 360**。多出来的数字没有把预测窗口再延长一倍。

全局轨迹的 420 则是 14 个身体部位、10 个时刻，每处各 3 个位置坐标。目标可以固定在世界里的某级台阶上，送给控制器时再相对于当前骨盆位置和航向表达。脚少走了五厘米，同一个台阶就会在新的身体坐标里远五厘米。[第一章的落脚滑块](/supersonic/architecture/#ss-1.3)可以直接看到这个变化。

### 没给目标，和目标恰好为零

设想手已经握住把手。沿着某个方向，目标相对手的位移为零，可以表示「保持在这里」。另一段普通走路的数据里，根本就没有规定手该放在哪里。若把缺失的轨迹也全部填零，单看数值，很容易把自由摆臂理解成保持原位。

所以报告里另外放了两个标记，分别说明手部轨迹和全局轨迹是否提供。训练开始一段新尝试时就决定这两路条件是否存在。比如[表 1](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=23)里的开抽屉任务，每次都给手部轨迹，全局轨迹和夹爪条件各有一半概率提供。即使没把夹爪命令送入意图编码器，参考仍然会驱动夹爪。**让身体控制器知道夹爪准备怎么动，和真正让夹爪闭合，是两条不同的路径。**

## 四、为什么叫 Token？拖动一个坐标试试

我习惯了语言模型里的 Token，看到这个词，第一反应是去找哪一个编号代表「拉抽屉」。在这里找不到这样的动作词典。SuperSONIC 使用有限标量量化（FSQ），把编码器输出的各个坐标限制在一定范围，再分别舍入到 32 个等级之一。

为了看清这一步，我先把一个坐标归一化到 0 和 1 之间。下图里橙点可以连续移动，绿色条只能落在 32 个位置上。

<figure id="ss-4.3" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 214" role="img" aria-label="一个连续坐标，落在哪一档？" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 4.3　一个连续坐标，落在哪一档？</text><text x="250" y="63" fill="#193f3b">输入坐标（已归一化）</text><path d="M33 93H467" stroke="#507973" fill="none" stroke-width="2"/><circle id="ss4raw" cx="163.2" cy="93" r="7" fill="#ab551d"/><path id="ss4line" d="M163.2 101L159 139" stroke="#ab551d" stroke-dasharray="4 3" stroke-width="2"/><rect x="29" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="43" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="57" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="71" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="85" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="99" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="113" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="127" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="141" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="155" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="169" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="183" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="197" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="211" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="225" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="239" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="253" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="267" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="281" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="295" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="309" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="323" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="337" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="351" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="365" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="379" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="393" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="407" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="421" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="435" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="449" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect x="463" y="140" width="8" height="20" rx="3" fill="#a5c9c0"/><rect id="ss4level" x="155" y="136" width="8" height="28" rx="3" fill="#17685c"/><text x="33" y="186" fill="#193f3b">0</text><text x="467" y="186" fill="#193f3b">31</text><text id="ss4read" x="250" y="196" font-weight="bold">0.300 × 31 = 9.30 → 第 9 档</text></svg><label style="display:block;padding:0 6% 12px">拖动输入，观察橙点和绿色档位<input id="ss4slider" type="range" min="0" max="1000" value="300" step="1" style="width:100%;accent-color:#27695d"></label><script>(function(){function get(k){return document.getElementById("ss4"+k)}get("slider").oninput=function(){var x=Number(this.value)/1000,k=Math.round(x*31),a=33+434*x,b=33+14*k;get("raw").setAttribute("cx",a);get("line").setAttribute("d","M"+a+" 101L"+b+" 139");get("level").setAttribute("x",b-4);get("read").textContent=x.toFixed(3)+" × 31 = "+(31*x).toFixed(3)+" → 第 "+k+" 档"}})();</script></div><figcaption style="margin-top:8px;font-size:.92em">只演示单个坐标的舍入，档位从 0 编到 31。为方便手算，图中省略了编码器的限幅和实际数值映射。</figcaption></figure>

~~~python
# 可运行的 Python，复现图中的简化量化规则
from math import floor

def level(x):
    x = min(1.0, max(0.0, x))
    return floor(31 * x + 0.5)

for x in (0.300, 0.305, 0.307, 0.320):
    print(x, level(x))
# 依次得到 9、9、10、10
~~~

从 0.300 到 0.305，连续值变了，编号没变。再往右挪 0.002，反而跳了一档。真正的动作表示里有许多这样的坐标，控制解码器一起读取它们。我不能指着其中某一档说，右手就会多走一厘米。

这个设计让两种上层模型都能利用同一套表示。分组自回归路线可以对身体动作的每个坐标预测 32 档的分类分数。流匹配路线可以把量化后的数值排成向量序列，学习从噪声生成动作。两者给身体控制器提供的接口相同，生成这组数的过程却很不同。

## 五、怎么知道两组 Token 各自保留了什么？

假设我只检查抽屉有没有拉开。只要任务完成，哪怕控制器完全忽略 c，这条通过记录也不会告诉我。读[报告图 20 和第 4 章](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=21)时，我最在意的就是训练图里多出来的两个解码器。

一个只能读 z，要从中还原机器人运动参考。另一个只能读 c，要还原夹爪条件、手部轨迹和全局轨迹。真正发关节指令的控制解码器才同时读两组 Token 和本体状态。下面把三个用途放在一起，省略损失权重和仿真采样细节。

~~~python
# 训练伪代码，展示哪些模块能读到哪些信息
r = robot_encoder(motion_window)
z = fsq(r)
c = fsq(intention_encoder(conditions))

q_cmd = control_decoder(z, c, proprioception)
loss_motion = mse(motion_decoder(z), motion_window)
loss_intent = reconstruction_loss(
    intention_decoder(c), conditions, trajectory_masks
)

# 只在有人体和机器人配对参考时使用
if has_human_pair:
    h = human_encoder(human_window)
    loss_align = mse(h, stop_gradient(r))
~~~

有了重建任务，z 至少需要保留足够的信息来恢复运动，c 也需要保留给定的目标。没有提供的轨迹会在对应重建项里屏蔽。这个约束鼓励两者分工，但两组信息仍然可以重叠。要判断控制器在某个任务上究竟用了多少 c，还得做替换或去除输入的实验。

最后三行也值得停一下。同一个人下蹲，动捕记录的是人体关节位置，重定向后得到的是机器人的关节运动。两个编码器分别处理各自熟悉的输入。人体编码器在量化前向配对的机器人表示靠近，stop_gradient 让这项对齐损失只更新人体编码器。这样就不用要求人体和 G1 的膝盖恰好弯到同一个角度，才能给它们配上相近的动作表示。

## 六、开抽屉时，Intention Token 为什么可以不变？

前面讲了这么多手部轨迹，我原先很自然地以为，视觉策略看到把手往右挪了，就会预测一串向右修正的 c。把报告里两处训练说明对在一起，我才发现这句话把两个阶段混到了一起。

<figure id="ss-4.4" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 285" role="img" aria-label="System 1 的示范标签随时间怎么变？" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 4.4　System 1 的示范标签随时间怎么变？</text><text x="291" y="65" fill="#193f3b">时刻 0　　　时刻 1　　　时刻 2</text><text x="66" y="101" fill="#193f3b">开抽屉 · z</text><rect x="130" y="74" width="111" height="42" rx="8" fill="#dbede7"/><text x="185.5" y="101" fill="#193f3b">z[0]</text><rect x="249" y="74" width="111" height="42" rx="8" fill="#b9ddd1"/><text x="304.5" y="101" fill="#193f3b">z[1]</text><rect x="368" y="74" width="111" height="42" rx="8" fill="#97cbbd"/><text x="423.5" y="101" fill="#193f3b">z[2]</text><text x="66" y="147" fill="#193f3b">开抽屉 · c</text><rect x="130" y="120" width="111" height="42" rx="8" fill="#f9e3cb"/><text x="185.5" y="147" fill="#193f3b">固定 c</text><rect x="249" y="120" width="111" height="42" rx="8" fill="#f9e3cb"/><text x="304.5" y="147" fill="#193f3b">固定 c</text><rect x="368" y="120" width="111" height="42" rx="8" fill="#f9e3cb"/><text x="423.5" y="147" fill="#193f3b">固定 c</text><text x="66" y="193" fill="#193f3b">过地形 · z</text><rect x="130" y="166" width="111" height="42" rx="8" fill="#dbede7"/><text x="185.5" y="193" fill="#193f3b">z[0]</text><rect x="249" y="166" width="111" height="42" rx="8" fill="#b9ddd1"/><text x="304.5" y="193" fill="#193f3b">z[1]</text><rect x="368" y="166" width="111" height="42" rx="8" fill="#97cbbd"/><text x="423.5" y="193" fill="#193f3b">z[2]</text><text x="66" y="239" fill="#193f3b">过地形 · c</text><rect x="130" y="212" width="111" height="42" rx="8" fill="#dbede7"/><text x="185.5" y="239" fill="#193f3b">c[0]</text><rect x="249" y="212" width="111" height="42" rx="8" fill="#b9ddd1"/><text x="304.5" y="239" fill="#193f3b">c[1]</text><rect x="368" y="212" width="111" height="42" rx="8" fill="#97cbbd"/><text x="423.5" y="239" fill="#193f3b">c[2]</text></svg></div><figcaption style="margin-top:8px;font-size:.92em">上两行对应抽屉的三个动作时刻，下两行用地形任务的连续三步作对照。下标表示可以随时间变化，不要求相邻数值一定不同。</figcaption></figure>

**训练 System 0 时**，有配好场景的参考动作。开抽屉的手部轨迹可以送进意图编码器，帮助控制器学习接近、接触和向后拉。这里要回答的是控制器能接受什么条件。

**训练 System 1 模仿视觉示范时**，要给每一步准备监督标签。报告明确写到，在这些视觉任务里，只有地形穿越保留了随时间变化的意图标签。抓取、开抽屉、开门、导航等使用固定的意图目标。这个细节在[第 5.4.2 节](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=33)和[附录 D.3](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=104)都能找到。

~~~python
# 示意视觉示范的标签构造，省略旧控制器数据的适配
z = motion_labels(demo)
if task == "terrain_traversal":
    c = intention_labels(demo)
else:
    c = repeat(fixed_intention, steps=len(z))

targets = zip(z, c, demo.left_grip, demo.right_grip)
~~~

我会把抽屉这一行想成三个瞬间。接近时，右臂向前伸，夹爪张开。握住时，手腕短暂停留，夹爪闭合。拉开时，手臂往回收，脚向后让。即使三行 c 的示范目标完全相同，z 和夹爪命令仍然可以变化，控制器每一步读到的身体状态也在变化。

所以，把手往右移五厘米，视觉点和相机画面依然有用。它们可以改变 System 1 预测的运动，进而改变手接近把手的方向。只看 Intention 这个名字，就把所有空间修正都归给它，会漏掉这条路径。反过来，固定的是示范学习的标签，也不能据此断言模型在任何推理或后训练阶段的实际输出都逐位恒定。

## 七、换了控制器，旧动作还算同一个动作吗？

回到 96 和 29。前者在机器人参考这条路径上承接的是一段身体运动和可选的空间条件，后者是结合当前状态后下发的关节目标。换一个站姿，仍然去够同一个把手，身体可能需要发出另一组关节命令。这就是我愿意把两层分开的原因。单看维数，还判断不了哪种动作空间更容易学。

代价也很具体。假设我保存了一次成功开抽屉的相机画面、身体状态和动作 Token。几个月后升级 System 0，接口依然是 64 加 32，旧的数值传进去也不会报形状错误。但新控制器可能让脚早退了半步，夹爪合拢时，手已经不在原来的位置。

我会先挑出手碰到把手前后那几帧，在相同身体状态下比较新旧控制器的出力，再把身体稍微推偏，看两边的纠偏反应是否相近。SuperSONIC 的 Motion Retokenization 正是沿着这个方向，为旧示范重新寻找适配新控制器的动作表示。

这给下一章留下了一个很实际的问题。如果我今天开始录一千小时的机器人示范，除了图像和动作，还应该保存哪些信息，才能让这批数据在控制器升级后继续用？

---

延伸阅读　[SuperSONIC 项目演示](https://nvlabs.github.io/SuperSONIC/) · [控制器架构与训练目标](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=21) · [输入维度及脚注](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf#page=99)

[← 第三章 · System 0 的训练](/supersonic/system-0-training/)　·　[返回系列目录](/supersonic/)
