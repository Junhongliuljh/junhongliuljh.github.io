---
layout: post
title: "SuperSONIC 01｜从把瓶子放进柜子，看懂三层架构"
description: "一句任务指令如何变成 29 个关节的目标？我沿着开柜门的过程，追踪技能、视觉目标、两类运动表示和身体反馈。"
author: Junhong Liu
date: 2026-12-24 16:21:00 +0800
permalink: /supersonic/architecture/
tags: [SuperSONIC, 具身智能, 全身控制]
---

[系统学习 SuperSONIC · 系列目录](/supersonic/)　/　第 1 章

我给自己设了一个小任务。人形机器人站在厨房门口，地上有一只瓶子，旁边是关着的柜子。现在要把瓶子收进去。

我最初写下的流程是走过去、捡瓶子、开柜门、放进去。写到开柜门，我才发现漏了一个条件。**哪只手还空着？** 如果瓶子已经占住了最方便拉门的那只手，机器人也许得换手、挪脚，或者干脆先开门。

这个小例子让我重新看待移动操作（loco-manipulation）。捡瓶子时，脚站在哪里决定手能够到哪儿。拉门时，手受到的反作用力又会改变身体的平衡。即便任务可以写成四行，行与行之间也不能只传一个「完成」标记。

## 先看三层之间到底传什么

我把 [SuperSONIC 的系统演示](https://nvlabs.github.io/SuperSONIC/) 画在脑子里时，会先忽略模型名字，只记住每一层交给下一层的东西。

| 层次 | 此刻需要回答的问题 | 交出去的结果 |
| --- | --- | --- |
| System 2，任务编排 | 瓶子和柜门先处理哪个？ | 当前技能及其目标 |
| System 1，感知与动作 | 看到把手后，手脚接下来怎么配合？ | 一段运动与意图表示，以及左右夹爪指令 |
| System 0，全身控制 | 身体实际偏了多少，这一步怎么稳住？ | 29 个身体关节的目标位置 |

<figure id="ss-1.1" style="margin:1.8em 0 2em;line-height:1.65"><div style="border-radius:13px;background:#f5f8f5;color:#173b38;overflow:hidden;border:1px solid #c9dad4"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 478" role="img" aria-label="从任务到接触，指令往下，反馈往回" style="width:100%;max-width:640px;display:block;margin:auto;font-family:system-ui,'PingFang SC',sans-serif"><text x="22" y="34" font-size="16" fill="#067567" font-weight="700" text-anchor="start">图 1.1</text><text x="86" y="34" font-size="19" fill="#173b38" font-weight="700" text-anchor="start">从任务到接触，指令往下，反馈往回</text><path d="M22 51H478" stroke="#c4d5d0" stroke-width="1" fill="none" stroke-linecap="round" stroke-linejoin="round" /><rect x="102" y="70" width="286" height="59" rx="9" fill="#e1ebf6"/><text x="245" y="96.5" font-size="18" fill="#345e94" font-weight="700" text-anchor="middle">System 2 · 选技能</text><text x="245" y="118.5" font-size="15" fill="#345e94" font-weight="500" text-anchor="middle">先开柜门，目标是把手</text><path d="M245 130L245 168" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(245 174) rotate(90)" d="M0 0L-9 -4L-9 4Z" fill="#345e94"/><text x="259" y="157" font-size="15" fill="#345e94" font-weight="600" text-anchor="start">技能和目标</text><rect x="102" y="175" width="286" height="62" rx="9" fill="#d7eee6"/><text x="245" y="203" font-size="18" fill="#173b38" font-weight="700" text-anchor="middle">System 1 · 根据观测规划</text><text x="245" y="225" font-size="15" fill="#173b38" font-weight="500" text-anchor="middle">相机画面、身体状态和任务目标</text><path d="M190 237L190 281" stroke="#067567" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(190 287) rotate(90)" d="M0 0L-9 -4L-9 4Z" fill="#067567"/><text x="177" y="258" font-size="15" fill="#067567" font-weight="600" text-anchor="end">运动与意图</text><text x="177" y="277" font-size="14" fill="#067567" font-weight="600" text-anchor="end">两个 Token</text><rect x="103" y="288" width="208" height="59" rx="9" fill="#d7eee6"/><text x="207" y="314.5" font-size="18" fill="#173b38" font-weight="700" text-anchor="middle">System 0 · 控制</text><text x="207" y="336.5" font-size="15" fill="#173b38" font-weight="500" text-anchor="middle">结合本体反馈，50 Hz</text><path d="M207 347L207 395" stroke="#067567" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(207 401) rotate(90)" d="M0 0L-9 -4L-9 4Z" fill="#067567"/><text x="220" y="378" font-size="15" fill="#067567" font-weight="600" text-anchor="start">关节目标</text><path d="M358 237L358 395" stroke="#067567" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(358 401) rotate(90)" d="M0 0L-9 -4L-9 4Z" fill="#067567"/><text x="373" y="320" font-size="16" fill="#067567" font-weight="600" text-anchor="start">夹爪</text><text x="373" y="341" font-size="16" fill="#067567" font-weight="600" text-anchor="start">指令</text><rect x="102" y="402" width="286" height="56" rx="9" fill="#fae4d6"/><text x="245" y="427" font-size="18" fill="#ad4528" font-weight="700" text-anchor="middle">身体和环境</text><text x="245" y="449" font-size="15" fill="#ad4528" font-weight="500" text-anchor="middle">手拉动门，身体受到反作用力</text><path d="M102 431H40V207H89" stroke="#ad4528" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="5 4"/><path d="M82 207L96 207" stroke="#ad4528" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(102 207) rotate(0)" d="M0 0L-9 -4L-9 4Z" fill="#ad4528"/><path d="M40 317L97 317" stroke="#ad4528" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="5 4"/><path transform="translate(103 317) rotate(0)" d="M0 0L-9 -4L-9 4Z" fill="#ad4528"/><text x="72" y="307" font-size="15" fill="#ad4528" font-weight="650" text-anchor="middle">本体</text><text x="60" y="184" font-size="15" fill="#ad4528" font-weight="650" text-anchor="middle">新观测</text><path d="M389 430H460V99H404" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="5 4"/><path d="M415 99L395 99" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(389 99) rotate(180)" d="M0 0L-9 -4L-9 4Z" fill="#345e94"/><text x="432" y="133" font-size="15" fill="#345e94" font-weight="600" text-anchor="middle">任务</text><text x="432" y="154" font-size="15" fill="#345e94" font-weight="600" text-anchor="middle">进展</text></svg></div><figcaption style="margin-top:.65em;font-size:.88em;color:var(--muted)">实线表示指令，虚线表示反馈。右侧的任务进展代表上层重新观察结果，图里不假定有专门的成功检测器。</figcaption></figure>

沿图里的实线从上往下读一次，很容易以为整个过程像一次函数调用。可如果我在机器人刚拉动柜门的时候按下暂停，接下来的三个问题其实可以同时存在。

- **这一瞬间站得稳吗？** 拉力突然消失，身体还在往后仰。即使下一张图像没到，控制器也能根据本体状态更新关节指令。
- **接下来的动作还合适吗？** 柜门在绕铰链转，把手走的是圆弧。上一刻跟着把手向后拉，这一刻手可能已经要往侧面让。这里需要新的几何信息。
- **什么时候可以去拿瓶子？** 门开了一条缝和门开到足以容纳瓶身是两种状态。只有后者才满足这一步的目的。

三条反馈各自解决的问题不同。看日志时，我会把发出指令、开始接触、门真正打开这三个时刻分开记。这样才能判断机器人是在等推理结果，还是已经在用力却没把门拉开。

我特意把「左右夹爪」单列出来。System 1 预测的动作里有两类供身体控制器使用的表示，另有夹爪命令。把所有输出统称为关节角，后面就很难解释为什么更新一个全身控制器，过去的示范数据还需要重新适配。

## 第一次交接，先选技能，再告诉它作用在哪里

假设我决定先打开柜门。只往画面里的把手上点一下，机器人知道我要它做什么吗？开门和关门可以指向同一个把手，但施力方向和身体移动方式完全不同。反过来，只说「打开」，画面里可能有好几个柜子。

这就是我理解技能与目标要一起传递的原因。对于开柜门，技能表达操作类型，目标可以是头部相机画面中的把手点。对导航，目标可以是地面上的一个位置。到了上下楼梯，项目使用方向指令和前进提示，具体落脚点由感知策略结合台阶几何判断，并不需要操作者逐级点脚印。

这层接口也解释了为什么最上面可以换人。人可以看着平板选技能、点目标，智能体也能通过 API 或图形界面做类似的事。官方展示中，Astra 在一次约 7.5 分钟的运行里组织了八段导航和五次递送。我会把它视作技能可以串起来的证据。要估计换一套房间后能完成几次，仍需要重复试验。

## 第二次交接，把画面变成一小段未来

机器人朝柜子挪了半步，刚才点的把手在图像里就换了位置。抓取时，伸出去的手甚至可能挡住头部相机。SuperSONIC 会跟踪画面中的目标点，也利用腕部相机补充近距离信息。当前的身体状态同样重要。如果机器人已经贴到柜门前，和还隔着半步时，下一步显然不会相同。

对于这类视觉操作，System 1 把技能、视觉目标、相机观测和身体状态变成一个动作片段。用接近代码的方式写，它大致长这样。

~~~python
# 示意接口，省略模型内部的编码与采样过程
plan = system1(images, body_history, skill, visual_target)
# 每个控制步都包含下面四项
motion, intention, left_grip, right_grip = plan[0]
joint_targets = system0(proprioception, motion, intention)
~~~

这里有两个容易混淆的时间尺度。System 0 每秒更新 50 次，也就是每 20 毫秒给出一组关节目标。System 1 一次预测 80 步，覆盖 **80 × 20 毫秒 = 1.6 秒**。1.6 秒描述的是向前预测多远。仅凭这个数，推不出模型隔多久重新看一眼，也推不出每轮一定会执行完 80 步。

项目给出了两条生成路线。GR00T 2 Lightning 用流匹配联合预测动作和未来视觉，主干基于 20 亿参数的 Cosmos Predict 2.5。Qwen3.5-9B 采用分组自回归，一轮生成 20 步，四轮组成 80 步。对我来说，最有用的观察是两条路线都能接到同一个全身控制器上。模型如何生成计划和身体如何执行计划，可以分开比较。

## 为什么要同时传 Motion Token 和 Intention Token？

先离开厨房，换到更容易看出误差的楼梯上。假设第一步比计划少走了五厘米。下一步如果照着原来的节奏抬腿、屈膝、落脚，动作可能看起来很自然，鞋底却刚好踩在台阶边缘。

我用两句话区分这两个量。**Motion Token 描述身体怎样运动。Intention Token 补充身体关键部位要到达的空间目标。** 这是功能上的划分，两种表示可以携带重叠信息。这里的 intention 也不等于「把瓶子收好」这种任务意图。

最值得琢磨的是坐标系。假设下一次落脚点固定在楼梯上，机器人又向后偏了五厘米。那么，从机器人当前骨盆的位置和朝向看，目标就比原来远了五厘米。世界里的目标保持不动，控制器收到的相对目标反而应该变化。它因此知道偏差朝哪边修。

项目给出的一个具体做法，是为 14 个身体部位各采样 10 个时刻的位置，从当前到未来 0.9 秒，间隔 0.1 秒，再由意图编码器压成 32 维表示。这个 0.9 秒描述意图编码所覆盖的目标窗口，和上面 1.6 秒的动作片段是两个概念。

<figure id="ss-1.2" style="margin:1.8em 0 2em;line-height:1.65"><div style="border-radius:13px;background:#f5f8f5;color:#173b38;overflow:hidden;border:1px solid #c9dad4"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 368" role="img" aria-label="80 个控制步、10 个采样点与 20 毫秒" style="width:100%;max-width:640px;display:block;margin:auto;font-family:system-ui,'PingFang SC',sans-serif"><text x="22" y="34" font-size="16" fill="#067567" font-weight="700" text-anchor="start">图 1.2</text><text x="86" y="34" font-size="19" fill="#173b38" font-weight="700" text-anchor="start">80 个控制步、10 个采样点与 20 毫秒</text><path d="M22 51H478" stroke="#c4d5d0" stroke-width="1" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="28" y="87" font-size="18" fill="#173b38" font-weight="680" text-anchor="start">动作计划　80 步，共 1.6 秒</text><rect x="30" y="103" width="108" height="37" rx="4" fill="#067567"/><text x="84" y="127" font-size="16" fill="#ffffff" font-weight="680" text-anchor="middle">1–20</text><rect x="140" y="103" width="108" height="37" rx="4" fill="#d7eee6"/><text x="194" y="127" font-size="16" fill="#173b38" font-weight="680" text-anchor="middle">21–40</text><rect x="250" y="103" width="108" height="37" rx="4" fill="#067567"/><text x="304" y="127" font-size="16" fill="#ffffff" font-weight="680" text-anchor="middle">41–60</text><rect x="360" y="103" width="108" height="37" rx="4" fill="#d7eee6"/><text x="414" y="127" font-size="16" fill="#173b38" font-weight="680" text-anchor="middle">61–80</text><text x="30" y="162" font-size="15" fill="#4b6364" font-weight="500" text-anchor="middle">0</text><text x="250" y="162" font-size="15" fill="#4b6364" font-weight="500" text-anchor="middle">0.8 秒</text><text x="469" y="162" font-size="15" fill="#4b6364" font-weight="500" text-anchor="end">1.6 秒</text><text x="28" y="200" font-size="18" fill="#ad4528" font-weight="680" text-anchor="start">意图目标　每隔 0.1 秒采样</text><path d="M30 219H277.5" stroke="#ad4528" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="30" cy="219" r="4.4" fill="#ad4528" stroke="none" stroke-width="2"/><circle cx="57.5" cy="219" r="4.4" fill="#ad4528" stroke="none" stroke-width="2"/><circle cx="85" cy="219" r="4.4" fill="#ad4528" stroke="none" stroke-width="2"/><circle cx="112.5" cy="219" r="4.4" fill="#ad4528" stroke="none" stroke-width="2"/><circle cx="140" cy="219" r="4.4" fill="#ad4528" stroke="none" stroke-width="2"/><circle cx="167.5" cy="219" r="4.4" fill="#ad4528" stroke="none" stroke-width="2"/><circle cx="195" cy="219" r="4.4" fill="#ad4528" stroke="none" stroke-width="2"/><circle cx="222.5" cy="219" r="4.4" fill="#ad4528" stroke="none" stroke-width="2"/><circle cx="250" cy="219" r="4.4" fill="#ad4528" stroke="none" stroke-width="2"/><circle cx="277.5" cy="219" r="4.4" fill="#ad4528" stroke="none" stroke-width="2"/><text x="30" y="244" font-size="15" fill="#ad4528" font-weight="500" text-anchor="start">现在</text><text x="278" y="244" font-size="15" fill="#ad4528" font-weight="500" text-anchor="middle">0.9 秒</text><text x="390" y="225" font-size="15" fill="#ad4528" font-weight="650" text-anchor="middle">10 点，9 段间隔</text><path d="M28 263H472" stroke="#c4d5d0" stroke-width="1" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="4 4"/><text x="28" y="295" font-size="17" fill="#345e94" font-weight="680" text-anchor="start">放大前 100 毫秒　每 20 毫秒更新一次</text><path d="M30 317H470" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path d="M30 310v14" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="30" y="346" font-size="15" fill="#345e94" font-weight="600" text-anchor="middle">0</text><path d="M118 310v14" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="118" y="346" font-size="15" fill="#345e94" font-weight="600" text-anchor="middle">20</text><path d="M206 310v14" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="206" y="346" font-size="15" fill="#345e94" font-weight="600" text-anchor="middle">40</text><path d="M294 310v14" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="294" y="346" font-size="15" fill="#345e94" font-weight="600" text-anchor="middle">60</text><path d="M382 310v14" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="382" y="346" font-size="15" fill="#345e94" font-weight="600" text-anchor="middle">80</text><path d="M470 310v14" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="470" y="346" font-size="15" fill="#345e94" font-weight="600" text-anchor="middle">100</text></svg></div><figcaption style="margin-top:.65em;font-size:.88em;color:var(--muted)">前两行用同一时间比例，第三行单独放大。第一行按分组自回归路线分成四组，色块表示计划中的步数，不代表实际推理耗时。</figcaption></figure>

我拿一个假设的重规划时刻检验自己的理解。假设第一段计划从 0 秒开始，执行了 10 步，也就是 0.2 秒，这时有一段和当前状态对齐的新计划可用。旧计划还剩 70 步，覆盖到 1.6 秒。新计划又有 80 步，能看到 1.8 秒。两个计划在时间上重叠了 1.4 秒。

重叠意味着两份计划都对同一段未来作了预测。新的观测让模型有机会改掉后面 70 步的安排。真正执行时还要考虑推理延迟和交接处的动作连续性。这里的 10 步是我选来算时间的例子，不能用它推断项目的实际重规划频率。

我用 Python 的整数步号标出交接点。这里每个步号代表一段 20 毫秒的控制区间，省去了小数时间戳的比较。

~~~python
hz = 50
switch = 10  # 假设执行 10 步后切换
old = range(80)                 # 0 到 79
new = range(switch, switch + 80)  # 10 到 89
shared = set(old) & set(new)
print(len(shared), len(shared) / hz)  # 70 1.4

# 在全局第 12 步，两份计划各该查哪一项？
step = 12
print(old.index(step), new.index(step))  # 12 2
~~~

最后一行是我真正想检查的地方。新计划的第 0 项对应全局第 10 步。如果切换后还用全局下标 12 去取新计划，就会提前用到第 22 步的动作，整整早了 0.2 秒。

### 把「目标固定」变成一道可以动手算的题

我把前进方向记作一条数轴。计划中的骨盆位置是 0，台阶上的目标是 30 厘米。假设身体实际只到了 −5 厘米，从身体出发再走 30 厘米，脚会落在 25 厘米处。要抵达原来那个目标，当前的相对位移应当是 **30 − (−5) = 35 厘米**。

<figure id="ss-1.3" style="margin:1.8em 0 2em;line-height:1.65"><div style="border-radius:13px;background:#f5f8f5;color:#173b38;overflow:hidden;border:1px solid #c9dad4"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 302" role="img" aria-label="身体偏了，台阶上的目标留在原地" style="width:100%;max-width:640px;display:block;margin:auto;font-family:system-ui,'PingFang SC',sans-serif"><text x="22" y="34" font-size="16" fill="#067567" font-weight="700" text-anchor="start">图 1.3</text><text x="86" y="34" font-size="19" fill="#173b38" font-weight="700" text-anchor="start">身体偏了，台阶上的目标留在原地</text><path d="M22 51H478" stroke="#c4d5d0" stroke-width="1" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="26" y="84" font-size="16" fill="#4b6364" font-weight="550" text-anchor="start">俯视简图 · 前进方向向右</text><path d="M348 79L461 79" stroke="#4b6364" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(467 79) rotate(0)" d="M0 0L-9 -4L-9 4Z" fill="#4b6364"/><rect x="280" y="102" width="178" height="169" rx="5" fill="#d7eee6"/><text x="368" y="127" font-size="16" fill="#067567" font-weight="650" text-anchor="middle">目标踏面</text><path d="M370 136V267" stroke="#067567" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="4 4"/><circle cx="370" cy="189" r="9" fill="#ffffff" stroke="#067567" stroke-width="3"/><g id="ss-pelvis" transform="translate(-35 0)"><circle cx="160" cy="189" r="20" fill="#345e94" stroke="none" stroke-width="2"/><path d="M156 180l12 9-12 9" stroke="#ffffff" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="160" y="156" font-size="16" fill="#345e94" font-weight="700" text-anchor="middle">骨盆</text><path d="M160 214V249H370V236" stroke="#ad4528" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="5 4"/><g transform="translate(370 233)"><path d="M-19 -21H-4L1 -10Q7 -7 16 -6Q22 -4 21 0H-19Z" stroke="#ad4528" stroke-width="2" fill="#ad4528" stroke-linecap="round" stroke-linejoin="round" /><path d="M-18 -4H19" stroke="#ffffff" stroke-width="1.5" fill="none" stroke-linecap="round" stroke-linejoin="round" /></g></g><line id="ss-length" x1="125" x2="370" y1="189" y2="189" stroke="#067567" stroke-width="3"/><circle cx="370" cy="189" r="5" fill="#067567" stroke="none" stroke-width="2"/><text x="25" y="292" font-size="15" fill="#345e94" font-weight="600" text-anchor="start">蓝色为身体位置</text><text x="475" y="292" font-size="15" fill="#ad4528" font-weight="600" text-anchor="end">橙色为固定步长的落点</text></svg><div style="padding:10px 6% 20px;font-size:15px"><label for="ss-offset" style="display:block;font-weight:650">拖动改变骨盆偏差（负值表示落后）</label><input id="ss-offset" type="range" min="-12" max="12" value="-5" step="1" style="width:100%;margin:10px 0;accent-color:#067567;cursor:pointer"><output for="ss-offset" style="display:block;font-variant-numeric:tabular-nums">落后 5 cm，目标相距 35 cm。</output></div><script>(function(){const el=document.getElementById('ss-offset'),scope=el.closest('figure'),output=scope.querySelector('output');function update(){const v=Number(el.value);scope.querySelector('#ss-pelvis').setAttribute('transform','translate('+(7*v)+' 0)');scope.querySelector('#ss-length').setAttribute('x1',160+7*v);output.textContent=(v===0?'正好对齐':(v>0?'超前 ':'落后 ')+Math.abs(v)+' cm')+'　·　目标相距 '+(30-v)+' cm　·　固定走 30 cm 后相差 '+Math.abs(v)+' cm。';}el.addEventListener('input',update);update()})()</script></div><figcaption style="margin-top:.65em;font-size:.88em;color:var(--muted)">沿前进方向的一维示意。绿线终点是固定目标。橙色脚印为方便对照向下错开，读图时只比较横坐标。</figcaption></figure>

试着把滑块从 −5 推到 +5。橙色脚印会从目标左侧跑到右侧，绿色线段则从 35 厘米缩到 25 厘米。这里算出来的是相对目标。至于机器人能否一步够到、是否要先换支撑脚，还要看身体和接触条件。

如果机器人同时转了身，减完位置还要做一次旋转。举个例子，原本正前方的固定目标，在机器人原地向左转了 90 度后，就到了身体右侧。目标没动，控制器需要接收的方向却完全变了。

我把滑块背后的减法扩展到平面上。约定身体坐标的第一项是向前，第二项是向左，单位都是厘米。这段和上面的时间算例 都能独立运行，实际系统还要处理三维姿态和多个身体部位。

~~~python
from math import cos, sin, radians

def body_goal(x, y, yaw_deg):
    # 世界坐标中的目标固定在 (30, 0)
    dx, dy = 30 - x, 0 - y
    a = radians(yaw_deg)
    # 把位移分别投影到身体的前方和左方
    forward = dx * cos(a) + dy * sin(a)
    left = -dx * sin(a) + dy * cos(a)
    return round(forward, 2), round(left, 2)

print(body_goal(-5, 0, 0))  # (35.0, 0.0)
print(body_goal(5, 0, 0))   # (25.0, 0.0)
print(body_goal(0, 0, 90))  # (0.0, -30.0)
~~~

我会用最后一行检查旋转方向。人向左转，原先正前方的台阶就应该在右手边。如果第二项算出了正 30，我会先检查自己是不是把坐标变换的方向写反了。

[官方地形穿越仿真消融](https://nvlabs.github.io/SuperSONIC/) 里，最让我在意的是两行结果之间的差异。

| 轨迹集合 | 无全局目标 | 有全局目标 | 成功率变化 |
| --- | ---: | ---: | ---: |
| 全部 39,262 条 | 97.7% | 99.3% | +1.6 个百分点 |
| 其中 1,024 条长轨迹 | 30.3% | 77.3% | +47.0 个百分点 |

长轨迹只占总数约 2.6%。如果按每条轨迹等权粗算，光是这一小组的改善就能给总成绩贡献约 1.23 个百分点。**只看总分，我很容易低估空间目标的价值。** 这个结果支持长轨迹尤其受益于全局目标，单凭这张表还无法把所有失败都归因于漂移。

## 回到厨房，失败后谁来改？

现在手已经搭到把手上。柜门拉开的一瞬间，阻力变化让身体前倾。全身控制器可以依据最新本体反馈调整关节目标，不必等最上层重新思考整个收纳任务。

如果手在把手旁边抓空，继续维持平衡只能保证机器人站得稳。此时要重新看把手在哪里、手伸到了哪里，再更新接近动作。如果柜门被旁边的椅子挡住，原地多试几次也许没有用，需要重新安排接近方向或任务顺序。

这是我会用来排查问题的分层方法，实际失败可能同时跨越几层。尤其是规划器在日志里发出了「打开」，并不能证明门真的开了。下一步能否放瓶子，还得看门缝是否足够大、手上有没有瓶子、当前站位能不能够到柜子里面。

## 训练顺序，和读架构图的顺序恰好相反

我理解执行过程时从任务往下走，想复现时则会从身体往上搭。

1. **先练身体。** 在 Isaac Lab 中把参考运动和场景配对，用 PPO 训练共享的全身控制器。项目报告约 3,328 小时、144 万段全身运动。这是同一批数据的两种计量。
2. **再从观测学动作。** 用仿真和真机示范训练 System 1。按项目列出的 8,827.9 小时仿真和 1,467.5 小时真机数据计算，仿真约占 85.7%。这说的是数据时长，不能直接当作训练采样权重。
3. **让任务结果参与训练。** 固定 System 0，在仿真中从相同起点和目标尝试多条轨迹，用 GRPO 或 Flow-GRPO 改进感知策略。以流匹配路线为例，放置成功率从 77.7% 升到 96.1%，抓取从 82.7% 升到 86.8%。两项都是仿真结果。
4. **最后接入长程决策。** 让人或智能体选择技能和目标，再根据执行结果推进任务。

读完这一遍，我对「统一策略」的理解具体了一些。导航、上下楼梯和操作可以共享感知动作策略与身体控制能力，长程目标仍然需要组织。下一步我想把视觉和语言都拿掉，看看最底层究竟学到了什么。哪怕已经给出一段完美的参考运动，为什么机器人还需要一个学出来的控制器？

### 我会怎样给三层系统做一次最小测试？

如果只看最终的「瓶子有没有进柜子」，一次失败几乎没法定位。我的做法是固定两端、逐步放开中间的自由度。下面是我设计的排查实验，不是论文里的额外评测结果。

| 固定什么 | 只改变什么 | 我会记录什么 |
| --- | --- | --- |
| 给定同一段参考运动和空间目标 | 在握住把手后施加不同扰动 | 脚有没有滑，手有没有脱离把手，多久恢复稳定 |
| 固定开门技能和初始站位 | 将把手向左或向右移动几厘米 | 夹爪第一次接触的位置，抓空后是否重新对准 |
| 固定下层策略与物体摆放 | 分别让柜门初始为关闭、半开和全开 | 是否跳过多余动作，何时转入取瓶子 |

例如门已经全开，机器人仍执意去拉把手，优先排查任务状态判断就很合理。反过来，如果手能对准把手，一受力双脚就滑，继续调整语言提示可能收效甚微。

资料来源：[SuperSONIC 项目页](https://nvlabs.github.io/SuperSONIC/) · [技术报告](https://nvlabs.github.io/SuperSONIC/SuperSONIC_v0.pdf)

---

[← 系列总览](/supersonic/)　·　[第二章 · 从 SONIC 到 SuperSONIC →](/supersonic/motion-tracking/)
