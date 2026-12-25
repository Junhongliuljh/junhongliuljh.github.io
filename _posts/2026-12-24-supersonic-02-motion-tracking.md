---
layout: post
title: "SuperSONIC 02｜从 SONIC 到 SuperSONIC，为什么要学动作跟踪？"
description: "我从一次半蹲追踪三个角度，看看人体动作怎样变成机器人参考，为什么跟得越准也未必越该照抄，以及一段动作如何变成训练信号。"
author: Junhong Liu
date: 2026-12-24 16:20:00 +0800
permalink: /supersonic/motion-tracking/
tags: [SuperSONIC, 具身智能, 强化学习]
---

[系统学习 SuperSONIC · 系列目录](/supersonic/)　/　第 2 章

把一段下蹲动作从头放到尾，站立、屈膝、停住、起身，每一帧都很自然。现在我把播放进度停在半蹲那一帧，问一个具体的问题，**画面已经静止，电机还要不要出力？**

自己蹲一下就有答案。停在半空往往比继续蹲到底还费劲。录像给了我膝盖弯曲的角度，却没有直接告诉我，此刻要用多大力气才能托住身体。

[第一章](/supersonic/architecture/)里，视觉策略把一段运动交给 System 0。这一章我暂时把相机拿掉，直接把一段好动作交给机器人。先看看 SONIC 是怎样让身体跟上参考的，再回到 SuperSONIC，看看多了一扇门以后，跟踪问题发生了什么变化。

## 一、如果奖励里写着「保持直立」

如果只教机器人走路，我会奖励它跟上目标速度、躯干保持直立、左右脚交替支撑，再惩罚过大的动作变化。现在加一个要求，让它弯腰去捡地上的瓶子。之前那项「保持直立」的奖励，恰好在阻止它俯身。

当然可以针对不同任务改权重。麻烦在于，再加上跑步、侧移、挥拳和从地面起身，我就得反复把自己对动作的理解翻译成奖励函数。很多要求甚至很难写清楚。下蹲到一半时，躯干究竟应该前倾多少？这取决于脚的位置、下蹲速度和身体比例。

[SONIC](https://arxiv.org/html/2511.07820v1) 把这个问题换了个问法。既然数据里已经有一段自然的下蹲动作，能不能让参考动作随时间给出目标？同一套跟踪误差，换一段参考，就可以用来练习起身或侧移。这个统一的训练任务叫 **Motion Tracking，参考运动跟踪**。

这种做法把一部分难题转到了数据里。假如我希望机器人弯腰的同时抬起右手，参考里就需要有这样的配合。参考动作可以在第一秒要求躯干前倾，第二秒又要求它慢慢回来。同一个跟踪目标，在两个时间点给出的方向恰好相反。

我会把参考理解成一条随时间移动的标尺。要让这条标尺好用，至少要先做两件事。它得适合这台机器人的身体，还得能判断机器人偏出去以后，下一步有没有往回赶。

## 二、人的动作，怎样变成 G1 的参考？

先看用人体动作构造机器人参考轨迹的这条路径。假设动捕记录了一个人用两秒钟完成站立、下蹲、起身。把他的膝角原样搬给 G1，即使每个角度都在关节允许的范围内，机器人的脚也可能穿过地面。两者的大腿和小腿长度不同，关节轴、自由度和运动范围也有差异。

动作重定向（Motion Retargeting）要在机器人的身体结构约束下，找到一段尽量保留原动作特征的轨迹。我会重点看三个地方。脚在支撑期有没有滑动，骨盆下降时手和躯干的相对关系是否合理，前后两帧能否平滑衔接。

### 腿短了 15%，误差会出在哪里？

我把一条腿简化成两根一样长的杆。为了方便心算，髋离地 80 厘米，大腿和小腿各 50 厘米，两段在竖直方向各投影 40 厘米，水平方向则一前一后各伸出 30 厘米。这样脚踝正好回到髋的正下方，也刚好接触地面。

<figure id="ss-2.1" style="margin:1.8em 0 2em;line-height:1.65"><div style="border-radius:13px;background:#f5f8f5;color:#173b38;overflow:hidden;border:1px solid #c9dad4"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 325" role="img" aria-label="照搬关节角，为什么脚会悬空？" style="width:100%;max-width:640px;display:block;margin:auto;font-family:system-ui,'PingFang SC',sans-serif"><text x="22" y="34" font-size="16" fill="#067567" font-weight="700" text-anchor="start">图 2.1</text><text x="86" y="34" font-size="19" fill="#173b38" font-weight="700" text-anchor="start">照搬关节角，为什么脚会悬空？</text><path d="M22 51H478" stroke="#c4d5d0" stroke-width="1" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="91" y="83" font-size="17" fill="#173b38" font-weight="700" text-anchor="middle">人体参考</text><text x="247" y="83" font-size="17" fill="#ad4528" font-weight="700" text-anchor="middle">照搬角度</text><text x="408" y="83" font-size="17" fill="#067567" font-weight="700" text-anchor="middle">调整姿态</text><path d="M23 108H478" stroke="#c4d5d0" stroke-width="1.4" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="4 5"/><rect x="22" y="268" width="456" height="9" rx="2" fill="#cfdbd6"/><g opacity="1"><path d="M62 108l60 80l-60 80h22" stroke="#173b38" stroke-width="8" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="62" cy="108" r="8" fill="#ffffff" stroke="#173b38" stroke-width="3"/><circle cx="122" cy="188" r="7" fill="#ffffff" stroke="#173b38" stroke-width="3"/><circle cx="62" cy="268" r="5" fill="#ffffff" stroke="#173b38" stroke-width="2"/></g><g opacity="1"><path d="M219 108l51 68l-51 68h22" stroke="#ad4528" stroke-width="8" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="219" cy="108" r="8" fill="#ffffff" stroke="#ad4528" stroke-width="3"/><circle cx="270" cy="176" r="7" fill="#ffffff" stroke="#ad4528" stroke-width="3"/><circle cx="219" cy="244" r="5" fill="#ffffff" stroke="#ad4528" stroke-width="2"/></g><g opacity="1"><path d="M387 108l28.722813232690143 80l-28.722813232690143 80h22" stroke="#067567" stroke-width="8" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="387" cy="108" r="8" fill="#ffffff" stroke="#067567" stroke-width="3"/><circle cx="415.72281323269016" cy="188" r="7" fill="#ffffff" stroke="#067567" stroke-width="3"/><circle cx="387" cy="268" r="5" fill="#ffffff" stroke="#067567" stroke-width="2"/></g><path d="M201 244H191V268H201" stroke="#ad4528" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="178" y="261" font-size="15" fill="#ad4528" font-weight="700" text-anchor="middle">12</text><text x="92" y="302" font-size="16" fill="#4b6364" font-weight="600" text-anchor="middle">每段 50 cm</text><text x="247" y="302" font-size="16" fill="#4b6364" font-weight="600" text-anchor="middle">每段 42.5 cm</text><text x="408" y="302" font-size="16" fill="#4b6364" font-weight="600" text-anchor="middle">每段 42.5 cm</text></svg></div><figcaption style="margin-top:.65em;font-size:.88em;color:var(--muted)">二维连杆模型。虚线是相同的髋部高度，地面固定。中图脚踝悬空 12 厘米。为便于计算，我忽略了脚底厚度。</figcaption></figure>

把两根杆各缩短 15%，角度保持不动。每段向下的投影只剩 40 × 0.85 = 34 厘米，两段合起来 68 厘米，于是脚踝离地 **80 − 68 = 12 厘米**。

右图里我把膝盖伸直了一些。每段腿仍然长 42.5 厘米，竖直投影恢复到 40 厘米，水平方向只剩约 14.4 厘米。现在脚能着地，膝盖却没原来弯得那么深。另一种做法是保留膝角，把髋降低 12 厘米，那样手够到的高度也会改变。两种方案都满足脚落地，选哪种要看接下来是站稳、够把手，还是准备起跳。

实际重定向比这道几何题多了一层时间关系。若左脚在连续十帧里承担支撑，我希望它在世界坐标中的接触点基本不动。把每一帧分开调到看起来都像原动作，连着播放时却有可能出现脚在地上往后滑的现象。

### 我会怎样检查一段重定向结果？

我会先让画面里的地面固定不动，给左右脚掌各画一条轨迹。支撑脚离开地面以后当然可以向前走，所以整段都要求脚不动会把正常迈步也罚掉。下面这段检查只看同一只脚连续支撑的区间，假定脚掌平放，记录的是同一个接触点。

~~~python
# 教学算例，脚底接触点在世界坐标中的水平位置，单位 cm
x = [10, 10.2, 10.4, 22, 35, 35.1]
stance = [True, True, True, False, True, True]
slip = 0
for t in range(1, len(x)):
    if stance[t - 1] and stance[t]:
        slip += abs(x[t] - x[t - 1])
print(round(slip, 1))  # 0.5
~~~

从 10.4 到 22，再到 35，数字变化最大，恰好是这只脚离地再落地的过程。把这两段剔除，剩下的累计水平移动只有 0.5 厘米。如果脚掌在滚动、支撑点从脚跟移到了脚尖，还要更仔细地定义比较的是哪个接触点。这个算例只是检查轨迹的一种办法。

如果把重定向的结果存成数组，我会用下面这几个量来理解它。这里是示意，T 代表帧数，N 代表选取的身体部位数。

| 参考量 | 形状示例 | 它能回答的问题 |
| --- | --- | --- |
| 根节点位置与四元数 | T × 3、T × 4 | 骨盆在哪儿，朝向哪里？ |
| 关节角与角速度 | 各 T × 29 | 膝盖弯了多少，正在屈还是伸？ |
| 身体关键点位置 | T × N × 3 | 脚、手和躯干如何配合？ |

到这里，我可以把一段参考画成动画，也能检查脚有没有明显穿地。但要是把脚下的摩擦改小，动画还会照常播放，真实的脚可能已经滑了。这就是从几何轨迹走到物理控制时，必须补上的一步。

## 三、同一帧参考，遇到两种身体状态

我让两台机器人从同一个站姿下蹲，在膝盖弯到 0.80 弧度的那一刻，轻轻推其中一台的背。刚受力时，两张照片可能几乎没有差别。再往后几十毫秒，一台仍然稳稳蹲着，另一台的躯干却有向前倒的趋势。

如果参考角度表直接决定下一条指令，两台机器人的目标仍然相同。把当前关节角、角速度、身体朝向等反馈交给全身策略，它就有机会重新协调踝、膝、髋，必要时暂时偏离原来的动作。

这里还有一个容易忽略的细节。关节级 PD 控制器本身就有反馈。真正缺少的是**根据全身状态，实时改写各关节目标的能力**。只看某一个膝盖的角度误差，很难知道整个身体是不是正要向前倒。

### 参考角是 0.80，为什么指令可能是 0.93？

我用一个简化的数值例子说明。假设某一瞬间，参考膝角和实测膝角都等于 0.80 弧度，角速度为零。忽略前馈和其他补偿，关节 PD 可以写成下面这样。

我把公式拆成两笔账。比例项是刚度乘以「指令角 − 实测角」，阻尼项是阻尼系数乘以「目标角速度 − 实测角速度」。这里把目标角速度设为零。

若指令也给 0.80，比例项、阻尼项都为零。可机器人半蹲时，即使膝盖不动，电机也可能需要持续出力来抵抗重力。假设这个关节沿正方向需要 13 N·m，刚度取 100 N·m/rad，那么指令就要给到 **0.80 + 13 / 100 = 0.93 弧度**。

这些数字是我为说明原理选的，并非 G1 的实测参数。这个例子最有意思的地方是，**参考动作已经跟得很准，指令却仍然可以和参考有差别。** 如果把参考角当作策略必须逐点拟合的动作标签，这部分出力就很难解释了。

<figure id="ss-2.4" style="margin:2em 0"><div style="background:#f2f7f5;border-radius:14px;color:#193f3b;padding:10px"><svg style="width:100%;display:block" viewBox="0 0 500 249" role="img" aria-label="一次下蹲，我会记录三个角度" font-family="sans-serif" font-size="16" fill="#193f3b" text-anchor="middle"><text x="250" y="30" font-weight="bold" font-size="18">对照　一次下蹲，我会记录三个角度</text><rect x="10" y="53" width="148" height="44" rx="9" fill="#dae7f7"/><text x="84" y="81" fill="#193f3b">参考角  0.80</text><text x="173" y="81" fill="#193f3b">→</text><rect x="188" y="53" width="302" height="44" rx="9" fill="#fff"/><text x="339" y="81" fill="#193f3b">这一帧希望膝盖弯到哪里？</text><rect x="10" y="111" width="148" height="44" rx="9" fill="#fae6cb"/><text x="84" y="139" fill="#193f3b">指令角  0.93</text><text x="173" y="139" fill="#193f3b">→</text><rect x="188" y="111" width="302" height="44" rx="9" fill="#fff"/><text x="339" y="139" fill="#193f3b">为了托住身体，发什么目标？</text><rect x="10" y="169" width="148" height="44" rx="9" fill="#d4ebe4"/><text x="84" y="197" fill="#193f3b">实测角  0.80</text><text x="173" y="197" fill="#193f3b">→</text><rect x="188" y="169" width="302" height="44" rx="9" fill="#fff"/><text x="339" y="197" fill="#193f3b">传感器读到的膝角是多少？</text><text x="250" y="237" fill="#193f3b">跟踪误差为零，电机仍可输出正力矩。</text></svg></div><figcaption style="margin-top:8px;font-size:.92em">同一时刻的三个值，单位为弧度。这里用静止半蹲举例，参数由我假设。</figcaption></figure>

<figure id="ss-2.2" style="margin:1.8em 0 2em;line-height:1.65"><div style="border-radius:13px;background:#f5f8f5;color:#173b38;overflow:hidden;border:1px solid #c9dad4"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 351" role="img" aria-label="膝盖暂时不动，电机也能出力" style="width:100%;max-width:640px;display:block;margin:auto;font-family:system-ui,'PingFang SC',sans-serif"><text x="22" y="34" font-size="16" fill="#067567" font-weight="700" text-anchor="start">图 2.2</text><text x="86" y="34" font-size="19" fill="#173b38" font-weight="700" text-anchor="start">膝盖暂时不动，电机也能出力</text><path d="M22 51H478" stroke="#c4d5d0" stroke-width="1" fill="none" stroke-linecap="round" stroke-linejoin="round" /><text x="250" y="78" font-size="15" fill="#4b6364" font-weight="550" text-anchor="middle">固定实测角，角速度为零，刚度为 100 N·m/rad</text><rect x="52" y="159" width="396" height="9" rx="4" fill="#d3ded9"/><path d="M250 129V214" stroke="#173b38" stroke-width="1.8" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="4 4"/><text x="250" y="112" font-size="16" fill="#173b38" font-weight="650" text-anchor="middle">实测角 0.80</text><text x="52" y="195" font-size="15" fill="#4b6364" font-weight="500" text-anchor="middle">0.60</text><text x="448" y="195" font-size="15" fill="#4b6364" font-weight="500" text-anchor="middle">1.00</text><rect id="pd-span" x="250" y="158" width="128.7" height="11" rx="5" fill="#067567"/><g id="pd-cmd" transform="translate(378.7 0)"><path d="M0 142V185" stroke="#067567" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round" /><circle cx="0" cy="163" r="8" fill="#ffffff" stroke="#067567" stroke-width="4"/></g><text x="250" y="239" font-size="16" fill="#4b6364" font-weight="550" text-anchor="middle">目标角与实测角之差（rad）</text><rect x="24" y="261" width="452" height="68" rx="9" fill="#d7eee6"/><text x="250" y="303" font-size="21" font-weight="700" text-anchor="middle" fill="#173b38" id="pd-eq">100 × (0.93 − 0.80) = 13 N·m</text></svg><div style="padding:10px 6% 20px;font-size:15px"><label for="ss-pd" style="display:block;font-weight:650">拖动改变指令角（0.60 至 1.00 弧度）</label><input id="ss-pd" type="range" min="0.6" max="1" value="0.93" step="0.01" style="width:100%;margin:10px 0;accent-color:#067567;cursor:pointer"><output for="ss-pd" style="display:block;font-variant-numeric:tabular-nums">当前指令 0.93 rad，力矩为 +13 N·m。</output></div><script>(function(){const el=document.getElementById('ss-pd'),scope=el.closest('figure'),output=scope.querySelector('output');function update(){const v=Number(el.value);const tau=Math.round((v-0.8)*100),x=250+tau*9.9,bar=scope.querySelector('#pd-span');bar.setAttribute('x',Math.min(x,250));bar.setAttribute('width',Math.abs(tau)*9.9);bar.setAttribute('fill',tau<0?'#ad4528':'#067567');scope.querySelector('#pd-cmd').setAttribute('transform','translate('+x+' 0)');scope.querySelector('#pd-eq').textContent='100 × ('+v.toFixed(2)+' − 0.80) = '+tau+' N·m';output.textContent='指令角 '+v.toFixed(2)+' rad　·　'+(tau===0?'比例项为零':tau<0?'力矩沿负方向':'力矩沿正方向')+'　·　与示例所需的 +13 N·m 相差 '+Math.abs(13-tau)+' N·m。';}el.addEventListener('input',update);update()})()</script></div><figcaption style="margin-top:.65em;font-size:.88em;color:var(--muted)">单关节静态算例。滑块改变的是控制器给出的指令角，图中把实测角固定下来，只计算这一瞬间的比例项。</figcaption></figure>

我会先把指令角拉到 0.80，再拉到 0.93，最后试试 0.67。三个点对应 0、+13 和 −13 N·m。后两次偏差大小相同，出力方向相反。图上保持不动的实测角，在真实闭环里会随着运动不断更新。

把相同的角度放回运动过程里，出力还会受速度影响。以下代码可以独立运行。试着先遮住最后一列，只根据速度的正负，猜一猜哪种情况下电机给出的正向力矩更大。

~~~python
def pd(q_cmd, q_actual, dq_actual):
    kp, kd = 100.0, 2.0
    p = kp * (q_cmd - q_actual)  # 角度差产生的力矩
    d = kd * (0 - dq_actual)    # 抑制当前运动
    return p, d, p + d

for speed in (0, 1, -1):
    p, d, torque = pd(0.93, 0.80, speed)
    print(f"{speed:+d}  {p:+.0f}  {d:+.0f}  {torque:+.0f}")

# 速度   P    D   总力矩（N·m）
# +0   +13  +0   +13
# +1   +13  -2   +11
# -1   +13  +2   +15
~~~

看第二行，阻尼在往回拉，合力矩仍然为正。把指令角改为 0.80 再跑一次，比例项就消失了。此时同样是 +1 rad/s，电机给出的力矩变成了 −2 N·m。至于关节接下来加速还是减速，还得把重力、接触力等一起算进去。

我会在这里停一下，区分两个反馈回路。关节 PD 管的是本关节离指令还有多远、动得有多快。全身策略管的是眼下应该把一组指令改成什么样，才能在维持平衡的同时继续下蹲。即使膝角一模一样，踝关节已经接近极限和双脚都踩得很稳，留给身体的选择也不同。

## 四、训练时，究竟拿什么和参考比较？

如果我用参考角监督指令角，前面的例子会遇到一个矛盾。给出 0.93 的指令恰好托住了身体，损失却会要求它往 0.80 靠。一旦回到 0.80，提供支撑的那部分比例力矩又没了。

SONIC 的思路是让控制器试着发出指令，再让物理仿真算出身体真正去了哪里。跟参考比较的是运动结果。为了把这个顺序写清楚，下面用关节目标表示策略输出，把动作表示的解码过程并进策略函数。

~~~python
# 伪代码。每个环境可以跟踪不同的动作片段。
for t in range(horizon):
    goal = encode_motion(reference, t)
    q_cmd = policy(proprioception(state), goal)
    next_state = simulate_with_pd(state, q_cmd)
    reward = tracking_score(next_state, reference[t + 1])
    reward -= control_penalty(state, q_cmd, next_state)
    buffer.add(state, goal, q_cmd, reward, next_state)
    state = next_state

ppo.update(buffer)
~~~

<figure id="ss-2.3" style="margin:1.8em 0 2em;line-height:1.65"><div style="border-radius:13px;background:#f5f8f5;color:#173b38;overflow:hidden;border:1px solid #c9dad4"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 494" role="img" aria-label="一次跟踪训练，有两条反馈路径" style="width:100%;max-width:640px;display:block;margin:auto;font-family:system-ui,'PingFang SC',sans-serif"><text x="22" y="34" font-size="16" fill="#067567" font-weight="700" text-anchor="start">图 2.3</text><text x="86" y="34" font-size="19" fill="#173b38" font-weight="700" text-anchor="start">一次跟踪训练，有两条反馈路径</text><path d="M22 51H478" stroke="#c4d5d0" stroke-width="1" fill="none" stroke-linecap="round" stroke-linejoin="round" /><rect x="20" y="72" width="211" height="58" rx="9" fill="#e1ebf6"/><text x="125.5" y="98" font-size="18" fill="#345e94" font-weight="700" text-anchor="middle">参考运动</text><text x="125.5" y="120" font-size="15" fill="#345e94" font-weight="500" text-anchor="middle">下蹲到哪一步？</text><rect x="269" y="72" width="211" height="58" rx="9" fill="#e1ebf6"/><text x="374.5" y="98" font-size="18" fill="#345e94" font-weight="700" text-anchor="middle">本体观测</text><text x="374.5" y="120" font-size="15" fill="#345e94" font-weight="500" text-anchor="middle">现在蹲到了哪里？</text><path d="M125 130V148H375V130" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path d="M250 148L250 162" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(250 168) rotate(90)" d="M0 0L-9 -4L-9 4Z" fill="#345e94"/><rect x="125" y="169" width="250" height="54" rx="9" fill="#d7eee6"/><text x="250" y="193" font-size="18" fill="#173b38" font-weight="700" text-anchor="middle">控制策略 π</text><text x="250" y="215" font-size="15" fill="#173b38" font-weight="500" text-anchor="middle">输出关节目标角</text><path d="M250 223L250 248" stroke="#067567" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(250 254) rotate(90)" d="M0 0L-9 -4L-9 4Z" fill="#067567"/><rect x="125" y="255" width="250" height="56" rx="9" fill="#d7eee6"/><text x="250" y="280" font-size="18" fill="#173b38" font-weight="700" text-anchor="middle">PD 与物理仿真</text><text x="250" y="302" font-size="15" fill="#173b38" font-weight="500" text-anchor="middle">施加力矩，产生接触和运动</text><path d="M250 311L250 337" stroke="#067567" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(250 343) rotate(90)" d="M0 0L-9 -4L-9 4Z" fill="#067567"/><rect x="125" y="344" width="250" height="53" rx="9" fill="#d7eee6"/><text x="250" y="367.5" font-size="18" fill="#173b38" font-weight="700" text-anchor="middle">下一时刻的实际状态</text><text x="250" y="389.5" font-size="15" fill="#173b38" font-weight="500" text-anchor="middle">和对应时刻的参考比较</text><path d="M375 368H461V143H416" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="5 4"/><path d="M416 143L416 136" stroke="#345e94" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(416 130) rotate(-90)" d="M0 0L-9 -4L-9 4Z" fill="#345e94"/><text x="418" y="248" font-size="16" fill="#345e94" font-weight="650" text-anchor="middle">每步</text><text x="418" y="270" font-size="16" fill="#345e94" font-weight="650" text-anchor="middle">反馈</text><path d="M250 397L250 417" stroke="#ad4528" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(250 423) rotate(90)" d="M0 0L-9 -4L-9 4Z" fill="#ad4528"/><rect x="91" y="424" width="318" height="54" rx="9" fill="#fae4d6"/><text x="250" y="448" font-size="18" fill="#ad4528" font-weight="700" text-anchor="middle">奖励与采样记录 → PPO</text><text x="250" y="470" font-size="15" fill="#ad4528" font-weight="500" text-anchor="middle">积累一批经验，再更新策略参数</text><path d="M91 451H38V195H110" stroke="#ad4528" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="5 4"/><path d="M110 195L119 195" stroke="#ad4528" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" /><path transform="translate(125 195) rotate(0)" d="M0 0L-9 -4L-9 4Z" fill="#ad4528"/><text x="81" y="249" font-size="16" fill="#ad4528" font-weight="650" text-anchor="middle">训练时</text><text x="81" y="271" font-size="16" fill="#ad4528" font-weight="650" text-anchor="middle">更新</text></svg></div><figcaption style="margin-top:.65em;font-size:.88em;color:var(--muted)">蓝色回路更新观测，橙色回路更新参数。图中「实际状态」指仿真执行后实际达到的状态。部署固定策略时保留观测闭环，无需运行 PPO。</figcaption></figure>

图里有两种变化。背上挨了轻轻一推，下一步的动作立即改变，这时策略参数可以完全不变，因为输入已经变了。积累了许多次受扰后的轨迹，训练程序才根据这些经验更新参数。只有后一个过程在改变以后面对类似情形时的反应方式。

### 晚对齐一帧，哪台机器人表现更好？

我把上面那行跟踪打分单独拿出来。假设参考膝角在一步里从 0.80 增大到 0.85。执行完之后，甲到了 0.84，乙到了 0.81。日志里的两个数组长度一样，如果从头一项一项相减，会不会就够了？

~~~python
reference = [0.80, 0.85]
t = 0
for actual in (0.84, 0.81):
    # actual 是执行完这一步以后的实测角
    aligned = abs(actual - reference[t + 1])
    stale = abs(actual - reference[t])
    print(f"{actual:.2f}  {aligned:.2f}  {stale:.2f}")

# 实测角  对齐误差  错帧误差（弧度）
# 0.84   0.01     0.04
# 0.81   0.04     0.01
~~~

这次连排名都反过来了。对照 0.85，蹲到 0.84 的那台更好。对照 0.80，几乎没动的那台反而占优。所以我读到 `t + 1` 时，会先确认仿真器返回的状态对应哪个时刻。这里用单个关节的绝对误差演示时间对齐，完整奖励还要考虑全身运动。

[论文第 3 节](https://arxiv.org/html/2511.07820v1#S3) 把根节点的位置和朝向、身体各部分相对根节点的位姿、线速度和角速度都纳入跟踪奖励，同时惩罚动作突变、关节越限和不希望发生的接触。训练时还会改变摩擦、质心等条件，并施加扰动，让策略有机会学会从偏差中恢复。

如果按 50 Hz 举例，10 秒动作就有 500 次比较机会。一次下蹲失败，可以沿时间回看它从什么时候开始偏离。相比最后只拿到一个「站起来了没有」的结果，这种反馈密得多。

反过来，还有一种情况容易漏掉。机器人整段运动都比参考慢一个控制步，单帧看起来很像，接触时序却错开了。单独看平均误差不一定显眼。要复现开门，我会额外对齐手刚碰到把手、夹爪闭合和门扇开始转动这几个事件。它们能帮我区分「动作幅度偏了」和「动作来迟了」。

## 五、为什么要用这么多不同的动作？

训练一个下蹲，我可以不断改变推力、地面和起始姿势。但如果参考库里一直只有双脚平行的深蹲，控制器很少有机会练到左脚在前、右手向外够东西时的重心转移。两种方式都能增加训练样本，增加的经验却不同。

| 我改变的东西 | 期待它多学会一点什么 | 还不能据此判断什么 |
| --- | --- | --- |
| 同一参考下的初始偏差和外力 | 动作做偏以后如何恢复 | 能否执行完全不同的参考 |
| 参考库里的姿态和动作组合 | 面对新动作时如何协调全身 | 能否自己挑对任务 |
| 控制器容量、并行采样规模 | 能否更充分地拟合和探索 | 换到真机是否一定成功 |

SONIC 的 [图 2 和第 2.1 节](https://arxiv.org/html/2511.07820v1#S2.SS1) 比较了约 120 万到 4,200 万参数的模型、40 万帧到 1 亿帧的动作数据，以及 8、32、128 张 GPU 的训练配置。测试使用未用于训练的 AMASS 子集，共 1,602 段、约 9 小时。在这些实验范围内，三方面扩展都有收益，扩大动作数据带来的改善最明显。

我更关注测试集究竟考了什么。一个控制器能跟上没见过的转身动作，就有机会让遥操作、手柄规划器和视觉动作模型共同复用这项能力。至于什么时候该转身、该朝哪扇门走，单靠这项测试还判断不了。

这里最吸引我的是参考接口的复用。假设上层先后给出「向右转身」和「弯腰」两段动作，底层已经在许多转身和下蹲里练过怎么转移重心。上层就可以把更多精力放在该朝哪个方向、在什么时刻弯下去。真正需要验证的是，两段动作交接时，前一段留下的姿态是不是后一段能接住的。

## 六、从蹲得像，到碰得到把手

我把同一段下蹲放在三个场景里。第一处是空地，蹲稳再站起来就够了。第二处有一把椅子，臀部接触椅面以后，身体可以把一部分重量交给椅子。第三处是一个矮柜，蹲到位还得把手对上把手。身体姿态相似，允许发生的接触和任务完成的条件却不同。

现在把第三处的机器人向左移五厘米。假如手和躯干的相对关系保持得很好，手也会一起向左移。我要是只播放骨架动画，可能很满意。把柜子画回来，才发现手从把手旁边擦过去了。

SONIC 的奖励已经包含根节点误差，所以把它概括成「只管姿势」也不够准确。我理解 [SuperSONIC](https://nvlabs.github.io/SuperSONIC/) 的推进有两处。它显式提供与场景对齐的身体目标，还让机器人在配对的物理场景里练习。门把手要压到能解锁，脚要落在真正能支撑身体的踏面上。前者给控制器纠偏的依据，后者让错误接触产生实际后果。

所以，回到开头的问题，我会把复现工作拆成两个验收实验。先在不同扰动下复现同一段下蹲，检验控制器能否恢复平衡。然后固定动作、改变机器人和把手的相对位置，分别记录手腕轨迹误差和开门成功率。**如果第一项很好、第二项很差，我下一步会先检查目标在什么坐标系里，以及门锁有没有被正确模拟。**

下一章就从第二项实验往下走。让门锁真的卡住门扇以后，策略怎样从一次「手已经到了，门却没开」的尝试里学到东西？

---

[← 第一章 · 整体架构](/supersonic/architecture/)　·　[返回系列目录](/supersonic/)　·　[第三章 · System 0 的训练 →](/supersonic/system-0-training/)
