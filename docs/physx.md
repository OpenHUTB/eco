# PhysX：机器人和自动驾驶的开源多物理场底座
对工厂、城市乃至整个世界进行数字孪生建模涉及复杂的仿真，这些仿真必须精确地复制物体和系统的物理行为，而这正是构建物理人工智能的基础，进而驱动下一代自主系统。PhysX® 是一款功能强大的开源多物理场 SDK，可为机器人和自动驾驶汽车应用提供可扩展的仿真和建模功能。

![](./img/physx/physX.gif)

基于 PhysX 模拟机器人将螺母拧到螺栓上的过程。

## PhysX 的主要优势

* 开源

PhysX 是完全开源的，可以免费使用并与其他开发者分享作品，同时也可以将创新成果贡献给社区。

* 统一 

在统一的求解器框架下，对具有双向耦合相互作用的 FEM 软体、布料、粒子和流体进行模拟。

* 可伸缩

可在各种平台上运行，从移动 CPU 到高端 GPU，GPU API 通过 NVIDIA Isaac™ Lab 支持端到端强化学习

* 准确

通过强大的碰撞检测、堆叠和连接功能增强了仿真稳定性，同时还支持动量守恒和陀螺力。


## PhysX 功能

![type:video](./img/vehicle-dynamics.mp4)
<div class="div" style="text-align: center">
<i>
车辆动力学。
研究多体相互作用在重力等外力作用下的运动。PhysX 提供经业界验证的可扩展刚体模拟，支持 CPU 和 GPU。
</i>
</div>


![type:video](./img/physx/soft-bodies.mp4)
<div class="div" style="text-align: center">
<i>
软体动力学。有限元法（FEM）模拟软体可以建立精确高效的弹性可变形体模型。
</i>
</div>


![type:video](./img/physx/ColibriPath1200.mp4)
<div class="div" style="text-align: center">
<i>
SDF 对撞机。PhysX 采用了一种新的基于符号距离场的碰撞表示方法，无需凸分解即可模拟齿轮和凸轮等非凸形状。
</i>
</div>


![type:video](./img/physx/CCT.mp4)
<div class="div" style="text-align: center">
<i>
角色控制器。PhysX 中的运动学角色控制器允许虚拟化身在模拟世界中导航，并支持静态和动态模拟的身体。
</i>
</div>


![type:video](./img/physx/particles_1a.webm)
<div class="div" style="text-align: center">
<i>
基于位置的动力学。基于位置的动力学提供了一个灵活的框架，用于模拟各种现象，包括液体、颗粒材料、布料、刚体、可变形体等等。
</i>
</div>


![type:video](./img/physx/custom-geometry.mp4)
<div class="div" style="text-align: center">
<i>
自定义几何图形。利用各种内置几何体和灵活的回调机制，允许在模拟中使用自定义几何体类型。
</i>
</div>


![type:video](./img/physx/nvidia-physx-sdk-blast.mp4)
<div class="div" style="text-align: center">
<i>
断裂与破坏。Blast 是 PhysX 中提供的破坏和破碎库，旨在实现高性能、可扩展性和灵活性。
</i>
</div>


![type:video](./img/physx/nvidia-physx-sdk-smoke-fire.mp4)
<div class="div" style="text-align: center">
<i>
烟雾与火焰。Flow 能够实现逼真的可燃流体、烟雾和火焰模拟。Flow 是 PhysX SDK 的一部分。
</i>
</div>


![type:video](./img/physx/rigid-bodies.mp4)
<div class="div" style="text-align: center">
<i>
刚体动力学。分析重力等外力作用下的多体动力学。PhysX 提供可扩展的刚体仿真，支持 CPU 和 GPU，并拥有经行业验证的卓越性能。
</i>
</div>


![](./img/physx/nvidia-physx-scene-query.jpg)

场景查询。使用 PhysX 射线投射、重叠和扫描功能，通过可自定义的过滤，在模拟环境中进行空间查询。


![type:video](./img/physx/joint.mp4)
<div class="div" style="text-align: center">
<i>
关节。利用一系列常用的内置关节类型，并通过灵活的回调机制在 PhysX 中支持自定义关节。
</i>
</div>


![type:video](./img/physx/articulation.mp4)
<div class="div" style="text-align: center">
<i>
简化的坐标关节。简化的坐标关节可以对刚体树进行线性时间、保证无关节误差的模拟。
</i>
</div>

<br>

## PhysX 实现

| 功能  | CPU | GPU |
|-------|--------| --------|
| 车辆动力学     | ✓  |   |
| 软体动力学（有限元法）     |   |  ✓ |
| 烟雾和火焰 - PhysX 流     |   | ✓  |
| 场景查询     | ✓  |   |
| 刚体动力学     | ✓  |  ✓ |
| 简化的坐标关节     | ✓  | ✓ |
| 角色控制器     | ✓  |   |
| PBD（液体/布料/充气/形状匹配）     |   |  ✓ |
| 关节     | ✓  | ✓  |
| 断裂与破坏 - PhysX 爆炸     | ✓  | ✓  |
| 自定义几何图形     | ✓  |   |
| 角色控制器     | ✓  |   |



## 参考

* [physx-sdk](https://developer.nvidia.com/physx-sdk)
