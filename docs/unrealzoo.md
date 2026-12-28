# UnrealZoo：为具身人工智能丰富逼真的虚拟世界


![type:video](./img/unrealzoo/UnrealZoo.mp4)
<div class="div" style="text-align: center">
<i>
迈向人机和谐社会
</i>
</div>
<br>

![](./img/unrealzoo/overview.png)

## 概述

[UnrealZoo](https://github.com/UnrealZoo/unrealzoo-gym) 是一个基于虚幻引擎和虚幻 CV 构建的开放具身人工智能平台。它结合了**照片级真实感的虚拟世界**、**多样化的可操控身体**以及**丰富的交互功能**，并提供预构建的环境、Python API 和 Gym 接口。研究人员可以开发和评估用于视觉导航、主动视觉跟踪以及跨场景异构多智能体协作的智能体。

UnrealZoo+ 在此基础上扩展了 MuJoCo 机器人物理引擎、用于工具型智能体的运行时 MCP、多模态观测（例如 LiDAR 和占用网格）以及智能体、相机和环境的运行时自定义功能。它还支持兼容的预编译 PAK 资源和外部 3D 高斯散射 (3DGS) 内容，使用户能够将自己的世界融入到这些工作流程中。


## 特性

* MuJoCo 机器人物理

    运行 Go1 运动和视觉跑酷，或探索使用 MuJoCo 物理和虚幻渲染观察的 Micro Duck 控制。

![type:video](./img/unrealzoo/mujoco.mp4)
<div class="div" style="text-align: center">
<i>
迈向人机和谐社会
</i>
</div>
<br>


* 运行时 MCP 代理

    将 MCP 兼容代理连接到正在运行的场景，以进行能力发现、场景检查和任务控制。

![type:video](./img/unrealzoo/mcp.mp4)
<div class="div" style="text-align: center">
<i>
运行时 MCP 代理
</i>
</div>
<br>


* 多模态感知

    将激光雷达、占用栅格、全景和共享内存观测结果结合到具身感知和数据工作流程中。

![type:video](./img/unrealzoo/lidar.mp4)
<div class="div" style="text-align: center">
<i>
多模态感知
</i>
</div>
<br>


* 运行时代理自定义

    切换无人机外观，探索社交动画，并在支持 3D 导航的软件包中使用 3D 导航。

![type:video](./img/unrealzoo/drone.mp4)
<div class="div" style="text-align: center">
<i>
运行时代理自定义
</i>
</div>
<br>


* 相机控制和拍摄

    通过 UnrealCV+ 探索电影级聚焦、MQRC（Movie Quality Render Component，电影质量渲染组件）、采集传输和录制工作流程。

![type:video](./img/unrealzoo/camera.mp4)
<div class="div" style="text-align: center">
<i>
运行时代理自定义
</i>
</div>
<br>


* 丰富的场景

    虚幻引擎商城提供的照片级真实环境涵盖室内、城市和自然环境。

![type:video](./img/unrealzoo/island.mp4)
<div class="div" style="text-align: center">
<i>
丰富的场景
</i>
</div>
<br>


* 丰富身体

    通过共享代理界面控制人、动物、无人机、车辆和机器人。

![type:video](./img/unrealzoo/human.mp4)
<div class="div" style="text-align: center">
<i>
人类
</i>
</div>
<br>


* 丰富互动

    探索不同可玩角色的运动、攀爬、物体互动和其他动作。

![type:video](./img/unrealzoo/climb_ladder.mp4)
<div class="div" style="text-align: center">
<i>
爬梯子
</i>
</div>
<br>



## 面向代理的 gym 界面


* 具身视觉导航

    利用视觉观察，在各种虚拟场景中导航至目标。

![type:video](./img/unrealzoo/climb_ladder.mp4)
<div class="div" style="text-align: center">
<i>
具身视觉导航
</i>
</div>
<br>


* 具身视觉追踪

    通过主动感知和相机控制，始终将移动目标保持在视野中。

![type:video](./img/unrealzoo/tracking.mp4)
<div class="div" style="text-align: center">
<i>
具身视觉导航
</i>
</div>
<br>


* 异构多智能体协作

    协调具有互补主体和观点的异质主体。

![type:video](./img/unrealzoo/cooperation.mp4)
<div class="div" style="text-align: center">
<i>
异构多智能体协作
</i>
</div>
<br>

在下载指南中选择 Windows、Linux 或 macOS 软件包以及 ModelScope / Hugging Face 镜像：https://unrealzoo.site/doc/getting-started/。



## 参考

* [UnrealZoo 中文文档](https://unrealzoo.site/doc/zh/)
