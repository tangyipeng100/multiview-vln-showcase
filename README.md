# PureVision VLN｜多目纯视觉语言导航

[English](README.en.md)

这是一个持续更新的多目纯视觉视觉语言导航展示项目。系统通过视觉观测与自然语言指令，在真实空间中完成跨区域通行、语义目标寻找和结构化环境通过。

通过少量场景级示范数据进行适配，系统即可学习空间关系、语言目标与连续行动之间的对应，并在新指令与相近环境中展现实用的理解与迁移能力。

## 当前内容

- [跨楼层取水果](https://tangyipeng100.github.io/multiview-vln-showcase/#fruit-delivery)：机器人从办公室乘电梯、穿过闸机和广场到达前台，工作人员装好水果后，机器人将水果带回办公区。
- [室外语义指令与目标点导航](https://tangyipeng100.github.io/multiview-vln-showcase/#outdoor-semantic-goal)：两次均按“沿右侧道路前行，在目标点停下”选路，分别前往绿篱旁和楼旁的目标点。
- 室内跨区域通行：客厅到厨房。
- 长程任务验证：从卧室区域出发，连续转向、穿过玻璃门并选择路径，分别前往客厅沙发和曲线楼梯下的花艺目标；附完整长指令与加速真机回放。
- 长指令与场景约束：经过中国移动文化墙，选择透出暖黄色灯光的无框门洞，经过电梯后前往棕色皮沙发。[观看案例](https://tangyipeng100.github.io/multiview-vln-showcase/#culture-wall-sofa)
- 超过 80 米的长程任务：经过楼梯下的绿植寻找黄色椅子，以及穿过两道木门前往绿灯闸机。[观看案例](https://tangyipeng100.github.io/multiview-vln-showcase/#long-horizon-over-80m)
- 室内外贯通：穿过左侧玻璃门，沿室外左侧路径前往自动玻璃门。[观看案例](https://tangyipeng100.github.io/multiview-vln-showcase/#indoor-outdoor)
- 单目进出门：5 段夜间真机回放，包含 3 段经玻璃主入口进门和 2 段出门。[观看案例](https://tangyipeng100.github.io/multiview-vln-showcase/#monocular-doorway)
- 室内外长程任务：从广场经过桥下通道进入室内，前往白色前台，展示室外、阴影与室内之间的光线变化。[观看案例](https://tangyipeng100.github.io/multiview-vln-showcase/#underpass-indoor)
- 同一路线的夜间 DAgger 对照。上方加入 DAgger 数据训练后进门并到达白色前台，下方使用白天室外数据训练的原模型未能进门。对照后接完整夜间回放。[观看夜间对照](https://tangyipeng100.github.io/multiview-vln-showcase/#underpass-indoor-night)
- 少样本室内外导航：使用 10 条采集数据微调，展示强光与室内外亮度变化条件下，从室内楼梯经闸机、玻璃门走向室外井盖附近的真机案例。[观看案例](https://tangyipeng100.github.io/multiview-vln-showcase/#few-shot-indoor-outdoor)
- 少样本室外到室内导航：使用 13 条数据微调，从室外穿过左侧玻璃入口，前往室内雨伞架附近。[观看案例](https://tangyipeng100.github.io/multiview-vln-showcase/#few-shot-outdoor-indoor)
- 复杂地形长程任务：从卫生间区域出发，寻找黑黄交通锥、走上木板并继续前往第二块木板，展示逐步延长的语义指令与真实地形通行。
- 语义目标寻找：床、木制衣柜、饮水机。其中饮水机包含开灯与未开灯两种测试场景；模型仅使用开灯场景数据训练。
- 结构化通行：穿越闸机。
- 未训练复合指令：执行“前往客厅区域并寻找长白桌”，同时组合跨区域通行与语义找物。该条目记录一次真机执行，不将单个案例扩展解释为全部未见指令均已验证。
- 精确找物探索：使用同一指令在两个场景中寻找白色小型毛绒玩具。运动趋势朝向目标，但小目标近距离 STOP 尚不稳定；目标尺度和场景纹理的影响仍需更多数据验证。
- 电梯交互：进入电梯、驶出电梯，以及根据左右电梯门开启状态生成方向选择轨迹。新增强光与镜面反射条件下的出梯视频；其中一个案例的红色标志点完全过曝、无法辨认，机器狗未能到达标志点旁。左右选择视频仅验证视觉判断和轨迹选择，未执行移动。当前真机统计仍为进电梯 `10/11`、出电梯 `7/10`，新增展示视频未单独重算该统计。

## 长程任务验证

[观看真机回放](https://tangyipeng100.github.io/multiview-vln-showcase/#long-horizon)

> 离开卧室区域并左转。穿过玻璃门。右转后直行，然后穿过右侧敞开的玻璃门。再次右转，继续直行。穿过玻璃门。在客厅区域的沙发前停下。

> Exit the bedroom area and turn left. Go through the glass door. Turn right and go straight, then pass through the open glass door on your right. Turn right again, keep walking straight. Go through the glass door. Stop in front of the sofa in the living room area.

> Exit the bedroom area and turn left. Go through the glass door. Turn left, and find the large flower arrangement with red anthuriums and purple orchids under the curved staircase.

> Exit the bedroom area and turn left. Go through the glass door. choose the path on your left, and find the large flower arrangement with red anthuriums and purple orchids under the curved staircase.

室内外贯通指令：

> Walk out of the glass door on your left, choose the path on your left, and walk to the automatic glass door.

> 从左侧的玻璃门走出，选择左侧的路径，走到自动玻璃门前。

超过 80 米的长程任务指令：

> Turn left, walk to the green plant under the staircase and turn right, keep going straight, and find the yellow chair ahead.

> Turn right, keep going straight, pass under the staircase, continue straight, go through the wooden door, keep moving forward, pass through the second wooden door ahead, and stop in front of the green-lit turnstile.

## 仿真评测

新增四段 Real2Sim 评测回放：模型使用真实场景数据训练，在 InteriaGS 仿真场景中评测，覆盖卧室、卫生间、客厅和厨房之间的目标导航。[观看 Real2Sim 案例](https://tangyipeng100.github.io/multiview-vln-showcase/#real2sim)

真机结果之后提供 7 条代表性闭环仿真评测视频，覆盖室外草地绕行/穿越、室内跨区域导航、精确 STOP，以及起始朝向偏转 ±75° 时的恢复能力。仿真视频与真机录像在页面中分区展示，并标注 SPL、终点误差和碰撞数。

这些视频是模型训练完成后的在线闭环评测记录，不是训练样本。模型持续预测局部航点与 STOP，控制器执行预测结果。

## 项目时间线

- **2026-12-30**：新增跨楼层取水果真机视频和两段同时遵循路线指令与目标点的室外回放。
- **2026-12-18**：新增玻璃主入口的单目进出门真机回放。
- **2026-12-03**：新增夜间进门的上下对照，并接上加入 DAgger 数据后的完整路线回放。
- **2026-12-02**：新增从室外广场穿越桥下通道、经玻璃门到白色前台的白天和夜间真机回放。夜间回放记录了加入 DAgger 数据后进门并到达前台的过程。
- **2026-11-24**：新增使用 13 条数据微调的室外到室内真机导航案例，目标是室内雨伞架。
- **2026-11-20**：新增使用 10 条采集数据微调的室内外贯通真机案例，展示强光和亮度变化条件下的少样本表现。
- **2026-11-11**：新增四段真实场景数据训练、InteriaGS 仿真评测的 Real2Sim 室内跨区域导航回放。
- **2026-11-04**：新增经过文化墙、暖光无框门和电梯，前往棕色皮沙发的长程任务真机回放。
- **2026-10-29**：新增两条行走距离超过 80 米的长程真机任务，分别寻找黄色椅子和前往绿灯闸机。
- **2026-10-29**：新增选择左侧路径寻找楼梯下花艺的长程任务，以及从室内穿过玻璃门、沿室外路径前往自动玻璃门的真机案例。
- **2026-10-28**：新增三段复杂地形长程任务真机回放，依次展示寻找黑黄交通锥、走上木板和继续前往第二块木板。[观看案例](https://tangyipeng100.github.io/multiview-vln-showcase/#complex-terrain)
- **2026-10-27**：补充第二条长程多步骤导航真机案例，目标为曲线楼梯下由红色火鹤与紫色兰花组成的大型花艺。
- **2026-10-26**：新增长程多步骤导航真机案例，展示从卧室区域出发、连续转向与穿门、前往客厅沙发的任务过程，附完整中英文指令。
- **2026-10-12**：新增两段室外强光与电梯镜面反射条件下的出梯真机视频；其中一段因红色标志点完全过曝不可辨认，机器狗未能到达目标旁。
- **2026-10-10**：新增一条未在训练数据中出现的跨区域找物复合指令真机案例；补充一条实际进电梯视频，以及两条驶出电梯并在厅外红色标记附近停靠的视频。
- **2026-10-09**：新增两段小目标精确找物跨场景对照视频、电梯进出统计和一条补充进梯执行视频。
- **2026-10-08**：新增弱开门线索下进入电梯的真机案例。摄像头仅能看到较小的开门区域，机器人仍生成进入轨迹并完成进梯。
- **2026-09-30**：新增电梯交互场景，包括进电梯、出电梯和左右电梯门选择。
- **2026-09-29**：首批真机与仿真结果上线，包括跨区域通行、语义找物、闸机通过、明暗环境测试和闭环仿真评测。

## 在线页面

GitHub Pages：`https://tangyipeng100.github.io/multiview-vln-showcase/`

页面和视频会随着项目进展持续更新。
