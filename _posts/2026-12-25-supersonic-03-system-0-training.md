---
layout: post
title: "SuperSONIC 03｜System 0 怎样用一个控制器学会七类任务？"
description: "手碰到了把手，门却没开。沿着这次失败，我拆解七类训练任务、共享 Actor、独立 Critic，以及 24 分钟开门动作背后的 16 张 GPU。"
author: Junhong Liu
date: 2026-12-25 00:01:00 +0800
permalink: /supersonic/system-0-training/
tags: [SuperSONIC, 具身智能, 强化学习]
---

[系统学习 SuperSONIC · 系列目录](/supersonic/)　/　第 3 章

[上一章](/supersonic/motion-tracking/)最后，我给自己留了一个实验。让机器人反复去开同一扇门，分别记录手腕的轨迹误差和开门成功率。假如手腕只差两厘米，门却一次都没打开，该从哪里查起？

我会把录像停在机器人开始往后拉的前一刻，先看把手到底压下去没有。

<figure id="ss-3.1" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 239" role="img" aria-label="同样向后拉，门会开吗？" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 3.1　同样向后拉，门会开吗？</text><g transform="translate(86,0)"><text x="0" y="67" fill="#193f3b">① 手搭上去</text><path d="M-58 143H58" stroke="#acbdb9" stroke-width="3" stroke-dasharray="4 4"/><g transform="rotate(0 -58 143)"><path d="M-58 143H58" stroke="#33766d" stroke-width="9"/><circle cx="-58" cy="143" r="7"/><rect x="34" y="137" width="12" height="20" rx="4" fill="#b75625"/><path d="M40 157h-30" stroke="#b75625" stroke-width="7" stroke-linecap="round"/></g><rect x="59" y="127" width="10" height="29" fill="#738981"/><rect x="50" y="138" width="15" height="10" fill="#d47735"/><text x="0" y="101" fill="#95421c">锁舌伸出</text></g><g transform="translate(250,0)"><text x="0" y="67" fill="#193f3b">② 压下把手</text><path d="M-58 143H58" stroke="#acbdb9" stroke-width="3" stroke-dasharray="4 4"/><g transform="rotate(0 -58 143)"><path d="M-58 143H58" stroke="#33766d" stroke-width="9"/><circle cx="-58" cy="143" r="7"/><rect x="34" y="137" width="12" height="20" rx="4" fill="#b75625"/><path d="M40 157h-30" stroke="#b75625" stroke-width="7" stroke-linecap="round"/></g><rect x="59" y="127" width="10" height="29" fill="#738981"/><text x="0" y="101" fill="#95421c">锁舌收回</text></g><g transform="translate(414,0)"><text x="0" y="67" fill="#193f3b">③ 拉开门扇</text><path d="M-58 143H58" stroke="#acbdb9" stroke-width="3" stroke-dasharray="4 4"/><g transform="rotate(29 -58 143)"><path d="M-58 143H58" stroke="#33766d" stroke-width="9"/><circle cx="-58" cy="143" r="7"/><rect x="34" y="137" width="12" height="20" rx="4" fill="#b75625"/><path d="M40 157h-30" stroke="#b75625" stroke-width="7" stroke-linecap="round"/></g><rect x="59" y="127" width="10" height="29" fill="#738981"/><text x="0" y="101" fill="#95421c">绕铰链转动</text></g></svg></div><figcaption style="margin-top:8px;font-size:.92em">俯视示意。绿色是门扇，左端圆点是铰链。按压发生在竖直方向，图中只画出锁舌状态的变化。</figcaption></figure>

手搭上去以后，哪怕沿着参考轨迹往回拉，只要锁舌还卡着，门框就会给机器人一个反作用力。参考动作里的那一步后退，原本是为了给门扇让路，现在却可能把自己拽得失去平衡。几帧之前很小的跟踪误差，到这里已经改变了整个身体面对的物理条件。

SuperSONIC 把这样的门放进仿真器，和楼梯、椅子、抽屉等场景一起训练。让我好奇的是，**训练程序明明知道哪台机器人在开门，却没有把「开门」这个标签喂给底层控制器。** 它怎么知道该做什么？

## 把开门和拉抽屉放在同一帧看

想象我截了两张图，机器人都用右手握着把手，手肘微弯，左脚稍微靠前。只看姿势，很难分辨它要拉抽屉还是开门。把接下来半秒的手部目标画出来，区别就出现了。抽屉沿滑轨走直线，门把手绕铰链走圆弧。开门还可能需要先向下压，再侧身让出空间。

我用一个平面几何算例估计这两条轨迹什么时候开始明显分开。假设把手离铰链 60 厘米，门关着时，抽屉的滑轨恰好和把手圆弧的初始切线平行。让两只手向自己靠近相同的距离，开门的手还要往铰链方向挪多少？

~~~python
from math import radians, sin, cos

radius = 60  # 厘米
for angle in (10, 30, 60):
    a = radians(angle)
    pull = radius * sin(a)
    sideways = radius * (1 - cos(a))
    print(angle, round(pull, 1), round(sideways, 1))

# 门转角   向后拉   向铰链侧移
# 10      10.4      0.9
# 30      30.0      8.0
# 60      52.0     30.0
~~~

刚开始，两条轨迹只差不到一厘米。到了 60 度，差距已经达到 30 厘米。要是我把手一直往正后方拉，门开得越大，手和把手就越难保持接触。

回到第一章的接口，Motion Token 提供要跟随的动作信息，Intention Token 补上身体部位在场景里的空间目标。再加上关节位置、速度等本体观测，Actor 就能根据指令和当前身体状态输出关节目标。上面那段代码是我用来理解指令差异的几何模型，控制器运行时不需要先算一遍门宽。

这里也有一个限制。如果两种场景给出的指令和可观测历史完全相同，底层策略就没有依据提前区分它们。它能利用的是后续指令的差别，以及接触后身体反馈的变化。选中了哪扇门、把手在哪里，仍然需要上层解决。

## 四组数据，为什么拆成七类训练任务？

我最初把项目页上的四组数据和训练配置里的七项任务一一对应，怎么数都对不上。把「场景交互」展开就清楚了。坐下、开抽屉、开门、开冰箱各有自己的物理约束和评价方式。

| 训练任务 | 参考时长（小时） | 环境占比 | GPU |
| --- | ---: | ---: | ---: |
| 通用运动跟踪 | 1,882.9 | 50% | 128 |
| 抓取与放置 | 1,331.4 | 12.5% | 32 |
| 地形穿越 | 108.1 | 12.5% | 32 |
| 坐椅子 | 4.2 | 6.25% | 16 |
| 开抽屉 | 0.45 | 6.25% | 16 |
| 开门 | 0.40 | 6.25% | 16 |
| 开冰箱 | 0.38 | 6.25% | 16 |

数据按 [SuperSONIC 技术报告](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf) 的训练配置整理，参考时长取近似值。最后两列描述仿真资源的分配。

我读这张表时，先问每项任务里**什么样的接触算做对了**。

- **通用跟踪与地形穿越。** 平地上，抬脚、摆腿、落脚和参考相近，通常就有不错的跟踪分。到了楼梯上，脚尖可能先碰到台阶立面，落地后也可能滑出踏面。脚滑得太远，仿真会提前结束这次尝试。
- **抓取与放置。** 这个名字容易让我误以为每次都要把一个瓶子抓起来。System 0 这一项训练关注伸手过程中全身是否稳定、手的位置和朝向能否跟上参考，场景里没有实际待抓物体。单看这项分数，推不出真机抓取成功率。
- **坐椅子。** 如果把所有身体接触都当成碰撞来罚，坐稳的那一刻反而会扣分。椅面承担体重是目标的一部分，所以接触惩罚和终止条件都要随任务调整。
- **三种开合操作。** 抽屉要沿滑轨移动，普通门有把手和门锁，冰箱门刚拉开时还要克服磁吸阻力。它们都需要手跟上目标，仿真器却要对相同的拉力给出不同的响应。

### 怎么给一次开门打分？

我会按时间把三条曲线叠起来看。第一条是手到参考位置的距离，第二条是把手的转角，第三条是门扇绕门轴的转角。正常情况下，手先靠近，把手随后压下，门扇才开始转动。

如果第一条误差很小，第二条几乎没动，我会先查手和把手的接触。如果把手压下去了，门扇仍没转动，就要接着查解锁条件、拉动方向和支撑脚有没有滑。这比只记一位「开或没开」更容易定位失败发生在哪个阶段。

训练奖励也体现了这个区别。各项任务有共同的身体运动跟踪目标和动作平滑等约束，空间目标把身体放回场景中。开门还关心手部跟踪、把手和门轴的角度，并惩罚提前终止。换成抽屉，物体进度就看滑轨位移。冰箱任务保留手部跟踪，却没有另加冰箱门角度奖励。**仿真里存在的物理量，不一定都要单独写进奖励。**

## 一个 Actor，七个 Critic

前面说了怎么给这一步打分。现在假设把手刚压下去，门还没开。为了判断这一步有没有帮助，我还想知道，从这个姿势继续执行当前策略，接下来大概能拿多少分。

这就是 Critic 要估计的价值。Actor 负责根据观测选动作，环境按规则给奖励，Critic 估计从当前状态出发的预期折扣回报。三者的分工在开门这里特别清楚。

<figure id="ss-3.2" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 424" role="img" aria-label="开门样本怎样更新共享策略" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 3.2　开门样本怎样更新共享策略</text><rect x="10" y="55" width="226" height="44" rx="9" fill="#d4ebe4"/><text x="123" y="83" fill="#193f3b">本体观测 + 运动指令</text><rect x="264" y="55" width="226" height="44" rx="9" fill="#f9e5cd"/><text x="377" y="83" fill="#193f3b">参考与仿真状态</text><text x="123" y="123" fill="#193f3b">↓</text><text x="377" y="123" fill="#193f3b">↓</text><rect x="10" y="134" width="226" height="44" rx="9" fill="#d4ebe4"/><text x="123" y="162" fill="#193f3b">共享 Actor 选动作</text><rect x="264" y="134" width="226" height="44" rx="9" fill="#f9e5cd"/><text x="377" y="162" fill="#193f3b">开门 Critic 估计价值</text><text x="123" y="202" fill="#193f3b">↓</text><rect x="10" y="213" width="226" height="44" rx="9" fill="#d4ebe4"/><text x="123" y="241" fill="#193f3b">仿真推进，记录奖励</text><text x="377" y="245" fill="#9c4d1a">V 开门 (sₜ)</text><path d="M377 178V220M377 254V273H123V257M250 273V286" stroke="#567b77" stroke-width="2" fill="none"/><text x="250" y="294" fill="#193f3b">▼</text><rect x="80" y="302" width="340" height="44" rx="9" fill="#dce8f8"/><text x="250" y="330" fill="#193f3b">结合多步奖励和价值估计，计算优势</text><text x="250" y="371" fill="#193f3b">↓</text><rect x="45" y="377" width="410" height="44" rx="9" fill="#dce8f8"/><text x="250" y="405" fill="#193f3b">汇集七类样本，用 PPO 更新同一个 Actor</text></svg></div><figcaption style="margin-top:8px;font-size:.92em">左列决定机器人做什么，右列只在训练时参与估值。图中省略了每个 Critic 自身的拟合更新和下一步观测回路。</figcaption></figure>

训练时，仿真器可以直接读出把手和门轴的角度。开门 Critic 能利用这些额外信息，判断机器人离成功还有多远。真机上未必能从门里读出这样的信号，Actor 的输入就只保留部署时能获得的本体观测和运动指令。这种输入上的差异叫作**非对称 Actor-Critic**。

另一处差异在参数上。七类任务共用同一个 Actor，训练程序按样本所属的任务选择对应的 Critic。部署时，机器人不用带着七个 Critic，也不用先运行一个分类器选出「开门策略」。

### 同样拿了 45 分，为什么更新方向可能相反？

我先用一个简化的优势估计来算，**优势 ≈ 采样回报 − 动作前的价值估计**。下面的数字都是我为说明问题假设的，两个任务的分数没有统一的难度刻度。

~~~python
# 任务、这次的回报、该状态下的预期回报
samples = [("走路", 95, 90), ("开门", 45, 40)]
for task, g, v in samples:
    print(task, g - v, g - 65)

#       分别估值   强行用同一常数
# 走路      5          30
# 开门      5         -20
~~~

两次表现都比各自预期高了 5 分。如果把两项预期平均成 65，走路看起来好得出奇，开门那次反倒低于预期。试着把下面的滑块从 40 拉到 65，经过 45 时，优势恰好变成零。

<figure id="ss-3.3" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 189" role="img" aria-label="开门回报固定为 45，改变预期" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 3.3　开门回报固定为 45，改变预期</text><text x="250" y="66" fill="#193f3b">低于预期　　　　　0　　　　　高于预期</text><rect x="50" y="91" width="400" height="12" rx="6" fill="#d5dfdb"/><rect id="gain3" x="250" y="87" width="40" height="20" rx="4" fill="#26776a"/><path d="M250 78v38" stroke="#173a37" stroke-width="2"/><text id="val3" x="250" y="157" font-weight="bold" font-size="22">45 − 40 = +5</text></svg><label style="display:block;padding:0 5% 12px">开门前的价值估计（20 到 70）<input id="base3" type="range" min="20" max="70" value="40" style="width:100%;accent-color:#26776a"></label><script>(function(){var s=document.getElementById("base3"),b=document.getElementById("gain3"),v=document.getElementById("val3");s.oninput=function(){var a=45-Number(s.value);b.setAttribute("x",250+8*Math.min(0,a));b.setAttribute("width",8*Math.abs(a));b.setAttribute("fill",a>=0?"#26776a":"#b65321");v.textContent="45 − "+s.value+" = "+(a>0?"+":"")+a;};})();</script></div><figcaption style="margin-top:8px;font-size:.92em">教学算例。滑块只改价值估计，机器人做过的动作和获得的回报始终相同。</figcaption></figure>

这里有两个容易误读的地方。第一，写死 65 是我故意构造的坏基线。共享 Critic 如果能区分状态和任务，也可以给出不同估值。独立 Critic 让各任务分别拟合自己的回报分布，代价是多训练几套参数。这个算例没有证明共享 Critic 一定更差。

第二，单个样本的优势为正，通常会推动策略提高相应动作的概率。实际 PPO 训练还要综合多步价值估计、策略概率比、裁剪和其他样本的梯度。不能凭这一行减法断言更新后的机器人一定更用力拉门。

### 任务编号究竟在哪里用？

我把一轮采样中最关键的几行写成伪代码。沿着 task 这个变量往下看，就能找到任务信息进入训练的位置。

~~~python
# 伪代码，省略批处理、终止掩码和重置
batch = []
for task, env in environments:
    critic = critics[task]
    for step in range(24):
        obs = env.proprioception_and_command()
        value = critic(env.privileged_obs())
        action, logp = actor.sample(obs)
        reward, done = env.step(action)
        env.store(obs, action, logp, reward, value, done)
    batch.extend(env.finish_rollout(critic))

ppo_update_shared_actor(batch)
for task, critic in critics.items():
    fit_value(critic, samples_for(batch, task))
~~~

把它和第二章的单任务循环放在一起看，变化集中在两处。采样时，每组环境有自己的场景规则和价值估计。更新时，各组算出的学习信号又汇到同一个 Actor。代码按顺序写便于阅读，训练时这些环境并行推进。

## 24 分钟的开门动作，为什么分到 16 张 GPU？

表里最让我意外的是 0.40 小时。把这 24 分钟放进约 3,328 小时的参考库，按时长均匀抽一个时刻，落到开门片段的概率只有约 0.012%。我按这个比例做了一次反推。

~~~python
hours = [1882.9, 1331.4, 108.1, 4.2, 0.45, 0.40, 0.38]
envs = 256 * 2048
by_duration = envs * 0.40 / sum(hours)
door_envs = 16 * 2048
print(round(by_duration), door_envs)  # 63 32768

steps = envs * 24
print(steps)                          # 12582912
print(round(steps / 50 / 3600, 1))    # 69.9 小时
~~~

如果按参考时长分配，平均只有约 63 个环境在练开门。按实际配置，同一时刻有 32,768 个，约为前者的 520 倍。每轮每个环境走 24 步，按 50 Hz 折算，单个环境只过去 0.48 秒。把全部环境的时间加起来，才有约 70 小时。这是累计仿真经验，不能当成一次训练耗时，也不能当成新增了 70 小时的人工示范。

那反复用同一段参考，会不会只记住一扇门？我觉得要分开看两个问题。改变初始站位、加入外力和观测噪声、扰动目标位置和朝向，可以让同一段动作产生不同的纠偏过程。抽屉滑轨摩擦、冰箱门磁吸阻力也可以变化，训练中再逐步提高阻力，让策略先学会接触，随后练习带着阻力拉开。这些变化扩充了机器人遇到的状态，却不会凭空补出一种从没见过的开门方式。

## 如果只做一个消融实验

我会固定参考库、总环境数和训练步数，只改开门环境的比例。评测时把熟悉的门和没见过的门分开，再把每次尝试按「手碰到把手、把手压到位、门打开、身体站稳」四个阶段记录，同时保留平地跟踪误差。

如果接触率升了，解锁率不动，继续增加开门样本之前，我会回去看把手角度那条曲线。如果熟悉的门越来越容易打开，换个铰链方向就失败，我会优先检查参考动作的覆盖范围。平地跟踪误差则提醒我，多给开门的那些环境，是从别的任务里拿来的。这个实验是我的复现设想，结果还需要实测。

再回到开头。现在我知道该怎样让仿真器区分「手碰到了」和「门真的开了」，也知道怎么把这次失败用来更新共享策略。还有一件事没讲透。**如果上层已经知道手要绕着门轴走圆弧，为什么不直接把未来的关节角发下来？** 下一章我会沿着这段圆弧，拆开 Motion Token 和 Intention Token，看看各自保留了什么。

---

资料链接　[项目页与仿真演示](https://nvlabs.github.io/SuperSONIC/) · [技术报告与训练配置](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf)

[← 第二章 · 动作跟踪](/supersonic/motion-tracking/)　·　[返回系列目录](/supersonic/)
