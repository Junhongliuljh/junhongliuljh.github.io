---
layout: post
title: "SuperSONIC 03｜System 0 怎样用一个控制器学会七类任务？"
description: "把手压下去，门却没开。我从一条失败轨迹读懂七类任务怎样共享控制器，为什么要分别估值，以及 24 分钟的开门动作为何分到 16 张 GPU。"
author: Junhong Liu
date: 2026-12-25 00:01:00 +0800
permalink: /supersonic/system-0-training/
tags: [SuperSONIC, 具身智能, 强化学习]
---

[系统学习 SuperSONIC · 系列目录](/supersonic/)　/　第 3 章

在[第二章](/supersonic/motion-tracking/)里，我试着让机器人跟上一段下蹲动作。这次我只加一个要求，蹲下去以后，把眼前这扇矮门拉开。

假如两次尝试的手腕轨迹只差两厘米，第一次门开了，第二次却差点把机器人带倒，我会把两段录像都停在开始往后拉的前一刻。那时门扇还没动，真正决定后面会发生什么的，可能是把手下面那截锁舌。

<figure id="ss-3.1" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 239" role="img" aria-label="同样向后拉，门会开吗？" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 3.1　同样向后拉，门会开吗？</text><g transform="translate(86,0)"><text x="0" y="67" fill="#193f3b">① 手搭上去</text><path d="M-58 143H58" stroke="#acbdb9" stroke-width="3" stroke-dasharray="4 4"/><g transform="rotate(0 -58 143)"><path d="M-58 143H58" stroke="#33766d" stroke-width="9"/><circle cx="-58" cy="143" r="7"/><rect x="34" y="137" width="12" height="20" rx="4" fill="#b75625"/><path d="M40 157h-30" stroke="#b75625" stroke-width="7" stroke-linecap="round"/></g><rect x="59" y="127" width="10" height="29" fill="#738981"/><rect x="50" y="138" width="15" height="10" fill="#d47735"/><text x="0" y="101" fill="#95421c">锁舌伸出</text></g><g transform="translate(250,0)"><text x="0" y="67" fill="#193f3b">② 压下把手</text><path d="M-58 143H58" stroke="#acbdb9" stroke-width="3" stroke-dasharray="4 4"/><g transform="rotate(0 -58 143)"><path d="M-58 143H58" stroke="#33766d" stroke-width="9"/><circle cx="-58" cy="143" r="7"/><rect x="34" y="137" width="12" height="20" rx="4" fill="#b75625"/><path d="M40 157h-30" stroke="#b75625" stroke-width="7" stroke-linecap="round"/></g><rect x="59" y="127" width="10" height="29" fill="#738981"/><text x="0" y="101" fill="#95421c">锁舌收回</text></g><g transform="translate(414,0)"><text x="0" y="67" fill="#193f3b">③ 拉开门扇</text><path d="M-58 143H58" stroke="#acbdb9" stroke-width="3" stroke-dasharray="4 4"/><g transform="rotate(29 -58 143)"><path d="M-58 143H58" stroke="#33766d" stroke-width="9"/><circle cx="-58" cy="143" r="7"/><rect x="34" y="137" width="12" height="20" rx="4" fill="#b75625"/><path d="M40 157h-30" stroke="#b75625" stroke-width="7" stroke-linecap="round"/></g><rect x="59" y="127" width="10" height="29" fill="#738981"/><text x="0" y="101" fill="#95421c">绕铰链转动</text></g></svg></div><figcaption style="margin-top:8px;font-size:.92em">俯视示意。绿色是门扇，左端圆点是铰链。按压发生在竖直方向，图中只画出锁舌状态的变化。</figcaption></figure>

手搭上去以后，哪怕沿着参考轨迹往回拉，只要锁舌还卡着，门框就会给机器人一个反作用力。参考动作里的那一步后退，原本是为了给门扇让路，现在却可能把自己拽得失去平衡。几帧之前很小的跟踪误差，到这里已经改变了整个身体面对的物理条件。

SuperSONIC 在 Isaac Lab 里让同一套全身控制策略练习走路、过台阶、坐下和开门。读到这里我先记下了一处有意思的不对称。**训练程序知道眼前是哪一种任务，真正下发关节指令的 Actor 却不接收任务类别标签。** 我想沿着这扇门追一下，那些和任务有关的信息究竟去了哪里。

## 一、先给参考动作配上一扇能锁住的门

如果数据里只有人体骨架，我可以知道哪一帧手到了把手附近，哪一帧右脚向后撤。可要重现一次开门，还得知道铰链在哪边、门扇初始开了多少、把手转到什么程度才会解锁。把一段向左让路的动作配给一扇反向开启的门，手脚跟踪得越忠实，越有可能挡住门扇。

我会把一条可用的场景交互样本拆成下面三部分。字段名是方便读图的示意，具体可用的物体轨迹随任务而变。

| 信息 | 开门时我会找什么 | 用来做什么 |
| --- | --- | --- |
| 身体参考 | 骨盆、脚、手随时间的位姿 | 构造运动指令，比较身体跟踪误差 |
| 场景与关节 | 门框、铰链、把手、锁舌的约束 | 决定接触后门能否转动、往哪边转 |
| 物体参考 | 对应时刻的把手角度和门扇角度 | 检查机器人有没有真正带动物体 |

这里最容易犯的错误，是看见数据里有门扇的参考角度，就把仿真里的门逐帧摆到那个角度。这样即使机器人抓空，门也会自己打开。为了看清两类状态的区别，我把一次训练尝试写成下面的伪代码。

~~~python
# 示意数据流，参考与场景已在同一坐标系下配对
clip, scene = sample_pair("door_opening")
sim.reset(scene, robot=clip.body[0], door=clip.door[0])
for t in range(len(clip.body) - 1):
    command = encode_reference(clip.body, t, sim.robot)
    target = actor(sim.proprioception(), command)
    sim.step(target)  # 手与把手接触，物理引擎推进门的状态
    log(sim.door.angle, clip.door[t + 1].angle)
~~~

我关心最后一行的两个角度。右边随参考时间前进，左边取决于刚才的接触。只要其中一行把右边直接赋给了左边，就失去了检验开门动作的机会。一个很便宜的对照是让手故意离开把手，确认原本锁住的门还留在原处。

## 二、四组数据，七套练习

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

### 没有任务编号，怎么分辨抽屉和门？

我让机器人站在两个外观相似的把手前，一只装在抽屉上，另一只装在门上。开头很像，都是伸手、握住、往回拉。再看半秒以后的手部目标，抽屉把手仍沿直线走，门把手已经往侧面偏了。

假设把手离铰链 60 厘米，门关着时抽屉滑轨与圆弧起点的切线平行。我让两只手向后拉相同距离，算一下开门的那只手还得往侧面让多少。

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

## 三、把一次「差点成功」拆开打分

我会按时间把三条曲线叠起来看。第一条是手到参考位置的距离，第二条是把手的转角，第三条是门扇绕门轴的转角。正常情况下，手先靠近，把手随后压下，门扇才开始转动。

如果第一条误差很小，第二条几乎没动，我会先查手和把手的接触。如果把手压下去了，门扇仍没转动，就要接着查解锁条件、拉动方向和支撑脚有没有滑。这比只记一位「开或没开」更容易定位失败发生在哪个阶段。

如果只按门最后有没有打开给分，手刚刚伸到把手旁和已经压下把手却没拉动，可能得到相同结果。反过来，只奖励手的位置，手擦着把手过去也可能分数很高。所以我把开门奖励分成几组来看。

~~~python
# 教学伪代码，只表示奖励组成，省略权重和误差核函数
def door_reward(actual, ref, early_stop):
    score = body_tracking(actual.body, ref.body)
    score += global_targets(actual.body, ref.body)
    score += hand_tracking(actual.hands, ref.hands)
    score += match(actual.handle_angle, ref.handle_angle)
    score += match(actual.hinge_angle, ref.hinge_angle)
    score -= motion_penalties(actual)
    if early_stop:
        score -= early_stop_cost
    return score
~~~

我会特别圈出两个 match。压下把手的几帧里，门扇角度可以仍接近零。这时候就要求门尽快转到最大角度，会和解锁的顺序打架。跟着参考的时间进度打分，才分得清「现在就应该关着」和「到了该打开的时刻仍没动」。

把同一段伪代码搬到抽屉上，物体进度就换成沿滑轨的位移。再换到冰箱门，训练仍考虑手部跟踪，仿真里也有磁吸阻力，却没有额外添加冰箱门角度奖励。这个区别让我把三件事分开了。物理引擎需要知道什么，打分时用了什么，策略执行时能看到什么，答案可以各不相同。

## 四、任务编号出现在哪里？

先看一次仿真。Actor 根据本体观测和运动指令给关节目标，环境根据接触和运动结果给奖励。此时门可能只开了一点，Critic 负责估计从这个状态继续执行当前策略，预期还能得到多少折扣回报。

<figure id="ss-3.2" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 424" role="img" aria-label="开门样本怎样更新共享策略" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 3.2　开门样本怎样更新共享策略</text><rect x="10" y="55" width="226" height="44" rx="9" fill="#d4ebe4"/><text x="123" y="83" fill="#193f3b">本体观测 + 运动指令</text><rect x="264" y="55" width="226" height="44" rx="9" fill="#f9e5cd"/><text x="377" y="83" fill="#193f3b">参考与仿真状态</text><text x="123" y="123" fill="#193f3b">↓</text><text x="377" y="123" fill="#193f3b">↓</text><rect x="10" y="134" width="226" height="44" rx="9" fill="#d4ebe4"/><text x="123" y="162" fill="#193f3b">共享 Actor 选动作</text><rect x="264" y="134" width="226" height="44" rx="9" fill="#f9e5cd"/><text x="377" y="162" fill="#193f3b">开门 Critic 估计价值</text><text x="123" y="202" fill="#193f3b">↓</text><rect x="10" y="213" width="226" height="44" rx="9" fill="#d4ebe4"/><text x="123" y="241" fill="#193f3b">仿真推进，记录奖励</text><text x="377" y="245" fill="#9c4d1a">V 开门 (sₜ)</text><path d="M377 178V220M377 254V273H123V257M250 273V286" stroke="#567b77" stroke-width="2" fill="none"/><text x="250" y="294" fill="#193f3b">▼</text><rect x="80" y="302" width="340" height="44" rx="9" fill="#dce8f8"/><text x="250" y="330" fill="#193f3b">结合多步奖励和价值估计，计算优势</text><text x="250" y="371" fill="#193f3b">↓</text><rect x="45" y="377" width="410" height="44" rx="9" fill="#dce8f8"/><text x="250" y="405" fill="#193f3b">汇集七类样本，用 PPO 更新同一个 Actor</text></svg></div><figcaption style="margin-top:8px;font-size:.92em">左列决定机器人做什么，右列只在训练时参与估值。图中省略了每个 Critic 自身的拟合更新和下一步观测回路。</figcaption></figure>

训练时，仿真器可以直接读出把手和门轴的角度。开门 Critic 能利用这些额外信息，判断机器人离成功还有多远。真机上未必能从门里读出这样的信号，Actor 的输入就只保留部署时能获得的本体观测和运动指令。这种输入上的差异叫作**非对称 Actor-Critic**。

另一处差异在参数上。七类任务共用同一个 Actor，训练程序按样本所属的任务选择对应的 Critic。部署时，机器人不用带着七个 Critic，也不用先运行一个分类器选出「开门策略」。

我会在代码里搜索 task 这个变量。它一处决定当前跑什么环境、用什么奖励，另一处用来取出相应的价值网络。到了选择动作那行，就找不到它了。

~~~python
# 伪代码，各组实际并行采样，略去重置和终止掩码
batch = []
for task, env in groups:
    critic = critics[task]
    for t in range(24):
        obs = env.proprioception_and_command()
        value = critic(env.critic_observation())
        action, logp = actor.sample(obs)
        reward, done = env.step(action)
        env.store(obs, action, logp, reward, value, done)
    batch.extend(env.finish_rollout(critic))

ppo_update_shared_actor(batch)
for task, critic in critics.items():
    fit_value(critic, samples_for(batch, task))
~~~

为什么连价值估计也要分开？想象开门的机器人正在后退，手还停在原处。把手被压下、门锁已释放，和手从把手上滑脱，这两种状态接下来的成功机会相差很大。开门的价值网络可以利用这些物体信息。负责过台阶的价值网络，关心的却可能是支撑脚离踏面边缘还有多少距离。

下面只用一次减法看估值会怎样影响学习信号。假设一次开门回报为 45，开门前估计能拿 40，实际就比预期高 5。把滑块推到 65，任务本身没变，按这个估计却低了 20。

<figure id="ss-3.3" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 189" role="img" aria-label="开门回报固定为 45，改变预期" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 3.3　开门回报固定为 45，改变预期</text><text x="250" y="66" fill="#193f3b">低于预期　　　　　0　　　　　高于预期</text><rect x="50" y="91" width="400" height="12" rx="6" fill="#d5dfdb"/><rect id="gain3" x="250" y="87" width="40" height="20" rx="4" fill="#26776a"/><path d="M250 78v38" stroke="#173a37" stroke-width="2"/><text id="val3" x="250" y="157" font-weight="bold" font-size="22">45 − 40 = +5</text></svg><label style="display:block;padding:0 5% 12px">开门前的价值估计（20 到 70）<input id="base3" type="range" min="20" max="70" value="40" style="width:100%;accent-color:#26776a"></label><script>(function(){var s=document.getElementById("base3"),b=document.getElementById("gain3"),v=document.getElementById("val3");s.oninput=function(){var a=45-Number(s.value);b.setAttribute("x",250+8*Math.min(0,a));b.setAttribute("width",8*Math.abs(a));b.setAttribute("fill",a>=0?"#26776a":"#b65321");v.textContent="45 − "+s.value+" = "+(a>0?"+":"")+a;};})();</script></div><figcaption style="margin-top:8px;font-size:.92em">教学算例。滑块只改价值估计，机器人做过的动作和获得的回报始终相同。</figcaption></figure>

这个算例故意把优势简化成「回报减估值」。真实更新还要综合多步奖励和一批样本。共享价值网络如果也拿到了充分的上下文，同样可能分清不同任务。SuperSONIC 选择让每类任务分别拟合价值，同时把更新身体策略的信号合起来。训练时多维护几套网络，真机上只需运行控制所需的部分。

## 五、24 分钟的开门动作，为什么分到 16 张 GPU？

表里最让我意外的是 0.40 小时。把这 24 分钟放进约 3,328 小时的参考库，按时长均匀抽一个时刻，落到开门片段的概率只有约 0.012%。我按这个比例做了一次反推。

<figure id="ss-3.4" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 247" role="img" aria-label="每个方格代表 16 张 GPU" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">图 3.4　每个方格代表 16 张 GPU</text><rect x="26" y="54" width="50" height="47" rx="6" fill="#26776a"/><text x="51" y="84" fill="white">运动</text><rect x="83" y="54" width="50" height="47" rx="6" fill="#26776a"/><text x="108" y="84" fill="white">运动</text><rect x="140" y="54" width="50" height="47" rx="6" fill="#26776a"/><text x="165" y="84" fill="white">运动</text><rect x="197" y="54" width="50" height="47" rx="6" fill="#26776a"/><text x="222" y="84" fill="white">运动</text><rect x="254" y="54" width="50" height="47" rx="6" fill="#26776a"/><text x="279" y="84" fill="white">运动</text><rect x="311" y="54" width="50" height="47" rx="6" fill="#26776a"/><text x="336" y="84" fill="white">运动</text><rect x="368" y="54" width="50" height="47" rx="6" fill="#26776a"/><text x="393" y="84" fill="white">运动</text><rect x="425" y="54" width="50" height="47" rx="6" fill="#26776a"/><text x="450" y="84" fill="white">运动</text><rect x="26" y="108" width="50" height="47" rx="6" fill="#446993"/><text x="51" y="138" fill="white">抓放</text><rect x="83" y="108" width="50" height="47" rx="6" fill="#446993"/><text x="108" y="138" fill="white">抓放</text><rect x="140" y="108" width="50" height="47" rx="6" fill="#695999"/><text x="165" y="138" fill="white">地形</text><rect x="197" y="108" width="50" height="47" rx="6" fill="#695999"/><text x="222" y="138" fill="white">地形</text><rect x="254" y="108" width="50" height="47" rx="6" fill="#edc28a"/><text x="279" y="138" fill="#382816">椅子</text><rect x="311" y="108" width="50" height="47" rx="6" fill="#edc28a"/><text x="336" y="138" fill="#382816">抽屉</text><rect x="368" y="108" width="50" height="47" rx="6" fill="#aa4c1c"/><text x="393" y="138" fill="white">开门</text><rect x="425" y="108" width="50" height="47" rx="6" fill="#edc28a"/><text x="450" y="138" fill="#382816">冰箱</text><text x="250" y="193" fill="#193f3b">16 格 × 16 张 × 2,048 个环境</text><text x="250" y="222" fill="#193f3b">共 524,288 个并行环境</text></svg></div><figcaption style="margin-top:8px;font-size:.92em">按训练配置等比例绘制。开门只占一格，却拥有 32,768 个并行环境。</figcaption></figure>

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

再算一个更贴近开门的问题。假如一次开门要几秒，0.48 秒可能只够看完按下把手的片段。采样走满 24 步就到了收集这一批数据的边界，不代表门必须在 24 步内打开。读训练日志时，我会把环境真正结束一次尝试和训练器截取一段经验分开。

### 反复练同一段动作，经验从哪里来？

假设我重复播放一条开冰箱的参考。第一次门很轻，手一拉门就开了。第二次磁吸更强，手已经在用力，门还没动。第三次站得稍远，还没碰到把手，身体就要先向前探。这几次的参考相似，控制器实际收到的本体反馈已经不同。

我把训练里的变化分成三类。初始姿势、目标位置与朝向的扰动，让机器人练习找回几何关系。摩擦、外力、抽屉滑轨阻力和冰箱磁吸，改变发出指令后物理世界的响应。观测噪声则改变策略能从传感器里读到什么。对难接触的物体，还可以用课程学习逐渐加大阻力，让策略先有机会经历一次成功拉开的全过程。

不过，改变一百次磁吸强度，也未必能教会机器人从另一侧开门。仿真增加了同一种动作下能遇到的状态，参考库仍然影响能练到哪些动作。读到这一步，我才知道 24 分钟和 16 张 GPU 各自在回答什么。

## 六、如果我只能改一个训练配置

我会固定参考库、总环境数和训练步数，只改开门环境的比例。评测时把熟悉的门和没见过的门分开，再把每次尝试按「手碰到把手、把手压到位、门打开、身体站稳」四个阶段记录，同时保留平地跟踪误差。

如果接触率升了，解锁率不动，继续增加开门样本之前，我会回去看把手角度那条曲线。如果熟悉的门越来越容易打开，换个铰链方向就失败，我会优先检查参考动作的覆盖范围。平地跟踪误差则提醒我，多给开门的那些环境，是从别的任务里拿来的。这个实验是我的复现设想，结果还需要实测。

还有一件我会在部署前检查的事。把仿真器提供的门轴角度、把手角度和任务编号从执行路径上全部拿走，策略还能不能只凭本体观测和运动指令输出关节目标？如果不能，我就得回头看看训练阶段有没有把只属于 Critic 的信息漏给了 Actor。

这也把我带回了最开始的疑问。没有「开门」标签，控制器仍能沿着圆弧把门拉开，关键在于上层传下来的指令已经携带了动作和空间信息。那为什么不直接传一串未来关节角？下一章我会沿着这条圆弧，拆开 Motion Token 和 Intention Token。

---

资料链接　[项目页与仿真演示](https://nvlabs.github.io/SuperSONIC/) · [技术报告与训练配置](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf)

[← 第二章 · 动作跟踪](/supersonic/motion-tracking/)　·　[返回系列目录](/supersonic/)　·　[第四章 · Motion Token 与 Intention Token →](/supersonic/action-tokens/)
