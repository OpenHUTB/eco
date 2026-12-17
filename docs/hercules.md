# HERCULES：一个用于异构多​​机器人SLAM、协作感知和探索的开源仿真框架


![type:video](./img/hercules/HERCULES.mp4)
<div class="div" style="text-align: center">
<i>
一款开源的虚幻引擎 5 模拟器，用于在逼真、动态、大规模的环境中模拟异构无人机-无人地面车辆团队。
</i>
</div>





## 腿式机器人：Unitree Go2 四足机器人 + Unitree G1 人形机器人
下一版HERCULES将在无人机/无人地面车辆 (UAV-UGV) 团队中新增腿式平台：Unitree Go2 四足机器人和 Unitree G1 人形机器人。它们均采用 MuJoCo 物理引擎驱动，并运用强化学习运动策略，在虚幻引擎中渲染，同时集成了全套传感器（RGB、深度、实例分割、激光雷达、惯性测量单元、GPS）和 ROS 2 封装。下方预览图采用帧同步录制：每个侧面板显示的是机器人自身板载传感器在同一仿真帧内的数据，与预览画面同步。

![type:video](./img/hercules/go2_g1_walking_together.mp4)
<div class="div" style="text-align: center">
<i>
Go2 + G1 并肩行走，车载传感器实时运行。
每个机器人配备前置摄像头、深度传感器、实例分割器、16 通道激光雷达、惯性测量单元、里程计和 GPS，与澳大利亚内陆地区的电影摄像机逐帧同步。
</i>
</div>



## 摘要
我们推出 HERCULES，一个用于异构多​​机器人自主运行的仿真平台，它使无人地面车辆 (UGV) 和无人机 (UAV) 能够协同探索和理解大规模复杂环境。HERCULES 基于虚幻引擎 5 (UE5) 构建，是 AirSim 的一个高级分支，它提供了一个统一的自主运行流程，支持 UAV 和 UGV 的并发运行、高保真度感知以及大规模环境交互，包括离线轨迹生成、两个平台的运动学可行运动，以及用于数据集采集的互补覆盖和领航-跟随轨迹模式。

一种新型的自主航点跟踪无人地面车辆（UGV）控制器模拟了无人机（UAV）的接口，从而能够开展统一的高级探索和多机器人协同研究。为了验证该模拟器作为基准沙箱的实用性，我们评估了协作式SLAM（ROMAN）和协作式感知（来自DAIR-V2X的多视角3D目标检测基线）领域的最新基线算法。优化的ROS 2封装器和轻量级API使得基于该基础设施无缝开发SLAM、感知和学习算法成为可能。

HERCULES 提供三种代表性环境——沙漠、森林和城市——并支持导入地理参考的真实世界环境，从而能够在稀疏地标、感知混叠和动态障碍物等情况下测试算法。除了标准的 AirSim 和 Cosys-AirSim 传感器套件外，HERCULES还通过基于物理的长波红外 (LWIR) 摄像头和可配置的夜视模式扩展了热成像和弱光传感功能。高级 UE5 资源（例如逼真的智能体、交通、野生动物和动态环境现象，包括火灾、洪水和作物病害传播）通过即插即用的接口提供，用于程序化场景生成。我们的开源代码和数据集为推进异构多机器人 SLAM、感知、规划和探索提供了一个多功能的测试平台。

![](./img/hercules/system_overview.png)


## 环境

HERCULES 包含三个逼真的世界——沙漠、森林和城市——每个世界都经过精心设计，旨在突出不同类型的感知和规划缺陷：稀疏的地标和远距离可视性（沙漠）、重复几何体造成的感知锯齿（森林）以及带有动态物体的密集遮挡（城市）。地理参考的真实世界场景可以通过 Cesium for Unreal 导入。

### 澳大利亚内陆

![type:video](./img/hercules/auskangaroo1.mp4)
<div class="div" style="text-align: center">
<i>
野生动物。 袋鼠野生动物在澳大利亚内陆地区漫游。
</i>
</div>


![type:video](./img/hercules/auskang_uavugv1.mp4)
<div class="div" style="text-align: center">
<i>
无人机 + 无人地面车辆。
一支由不同成员组成的机器人团队正在穿越澳大利亚内陆地区。
</i>
</div>



### 森林

![type:video](./img/hercules/forestdeer1.mp4)
<div class="div" style="text-align: center">
<i>
森林世界中的鹿类野生动物。
</i>
</div>



![type:video](./img/hercules/forestdeer_uavugv1.mp4)
<div class="div" style="text-align: center">
<i>
无人机 + 无人地面车辆。
一支由不同部件组成的机器人队伍正在穿越森林。
</i>
</div>



### 交通

![type:video](./img/hercules/citycarspeds1.mp4)
<div class="div" style="text-align: center">
<i>
城市世界中的车辆交通。
</i>
</div>


![type:video](./img/hercules/city_uavugv1.mp4)
<div class="div" style="text-align: center">
<i>
无人机 + 无人地面车辆。
一支由不同机器人组成的队伍正在城市中穿行。
</i>
</div>


## 概述

* **集成式异构自主控制栈。** 我们重新设计了 AirSim/Cosys-AirSim 的 SimMode 层，实现了无人机 (UAV) 和无人地面车辆 (UGV) 在单个仿真会话中的并发操作，从而解决了之前限制每个会话只能使用单一车辆类型的根本性物理引擎冲突。此外，统一的航点级命令接口、自主 UGV 控制器、端到端规划流程以及协同的多机器人传感器数据记录，使得大规模户外异构实验成为可能。

* **新增传感器模式和动态环境。** Cosys -AirSim 中没有的两种新型传感器：基于普朗克定律光谱辐射的长波红外热像仪和采用经验光度传递的夜视仪。参数化的动态环境模块（野火蔓延、洪水淹没、作物病害传播）和动态智能体蓝图（MetaHuman 行人、VehicleAI 交通、AnimalAI 野生动物）会在运行时更新共享世界状态。

* **开放基准测试和可复现版本。** 提供可直接运行的协作式 SLAM (ROMAN) 和多视图 3D 目标检测 (DAIR-V2X 风格基线) 评估套件、以标准格式（KITTI 风格布局、ROS 2 bag）导出同步多模态数据的数据集收集管道，以及针对现有自主系统栈直接集成而优化的性能优化 ROS 2 封装器。


## 多模态数据集

HERCULES 为异构机器人团队导出时间同步的多模态数据。每个仪表盘都显示每个机器人在我们某个环境中沿覆盖轨迹或领队-跟随轨迹捕获的 RGB、深度、语义分割和 LiDAR 数据流。

![type:video](./img/hercules/City_Block.mp4)
<div class="div" style="text-align: center">
<i>
</i>
</div>


**城市街区。**
城市街区序列——无人机-无人地面车辆团队中每个机器人的 RGB、深度、语义分割和 LiDAR。

![type:video](./img/hercules/Australia_Center.mp4)
<div class="div" style="text-align: center">
<i>
澳大利亚——中心报道。
澳大利亚内陆地区，中心覆盖轨迹——团队的 RGB、深度、语义和 LiDAR 流。
</i>
</div>


![type:video](./img/hercules/Australia_Perimeter.mp4)
<div class="div" style="text-align: center">
<i>
澳大利亚——周边覆盖。
澳大利亚内陆地区，周边覆盖轨迹——团队使用 RGB、深度、语义和 LiDAR 流。
</i>
</div>


![type:video](./img/hercules/Forest.mp4)
<div class="div" style="text-align: center">
<i>
森林。
森林序列——团队中每个机器人的 RGB、深度、语义分割和 LiDAR 数据。
</i>
</div>



## 协作式 SLAM

Hecules 使用两架无人机和两辆无人地面车辆，在城市街区​​序列上对 ROMAN 协同 SLAM 进行了基准测试。每台机器人运行 LIO-SAM 里程计，并使用开放集 ROMAN 对象地图；机器人间的闭环通过 CLIPPER 进行成对注册。

### 实时地图

![type:video](./img/hercules/V2.4.C-Drone1-LiveMapping.mp4)
<div class="div" style="text-align: center">
<i>
无人机1号——实时测绘。
无人机 1 的实时轨迹、相机姿态和物体地图（城市街区）。
</i>
</div>


![type:video](./img/hercules/V2.4.C-Drone2-LiveMapping.mp4)
<div class="div" style="text-align: center">
<i>
无人机2——实时测绘。
无人机 2 实时轨迹、相机姿态和物体地图（城市街区）。
</i>
</div>


![type:video](./img/hercules/V2.4.C-Husky1-LiveMapping.mp4)
<div class="div" style="text-align: center">
<i>
UGV 1 — 实时测绘。
Husky 1 实时轨迹、相机姿态和物体地图（城市街区）。
</i>
</div>


![type:video](./img/hercules/V2.4.C-Husky2-LiveMapping.mp4)
<div class="div" style="text-align: center">
<i>
UGV 2 — 实时地图。
Husky 2 实时轨迹、相机姿态和物体地图（城市街区）。
</i>
</div>


![type:video](./img/hercules/V2.4.C-Drone1-FinalMapViz.mp4)
<div class="div" style="text-align: center">
<i>
无人机1号——最终地图。
无人机 1 LIO-SAM 最终地图，带有 ROMAN 对象地图（城市街区）。
</i>
</div>


![type:video](./img/hercules/V2.4.C-Drone2-FinalMapViz.mp4)
<div class="div" style="text-align: center">
<i>
无人机2号——最终地图。
Drone 2 LIO-SAM 最终地图，带有 ROMAN 对象地图（城市街区）。
</i>
</div>


![type:video](./img/hercules/V2.4.C-Husky1-FinalMapViz.mp4)
<div class="div" style="text-align: center">
<i>
UGV 1 — 最终地图。
Husky 1 LIO-SAM 最终地图，带有 ROMAN 对象地图（城市街区）。
</i>
</div>


![type:video](./img/hercules/V2.4.C-Husky2-FinalMapViz.mp4)
<div class="div" style="text-align: center">
<i>
UGV 2 — 最终地图。
Husky 2 LIO-SAM 最终地图，带有 ROMAN 对象地图（城市街区）。
</i>
</div>


![type:video](./img/hercules/V2.4.C-Husky1Husky2-Alignment.mp4)
<div class="div" style="text-align: center">
<i>
闭环对齐。
ROMAN 环闭合：UGV1 和 UGV2 子图成对对齐（CLIPPER）。
</i>
</div>


## 传感器与现象

除了继承的 Cosys-AirSim 传感器套件外，HERCULES 还增加了基于物理的长波红外 (LWIR) 和夜视 (NVG) 摄像头，以及三类动态环境现象，这些现象会在运行时更新共享的世界状态。

### 新型传感器模式

![](./img/hercules/nvg.png)

夜视仪 (NVG)

![](./img/hercules/lwir.png)

长波红外热成像


### 动态环境现象

![type:video](./img/hercules/forestfire1.mp4)
<div class="div" style="text-align: center">
<i>
野火蔓延。
模拟森林环境中野火蔓延。
</i>
</div>


![type:video](./img/hercules/caltech_fire_1drone_night.mp4)
<div class="div" style="text-align: center">
<i>
帕萨迪纳消防局。
从夜间飞行的无人机上看到的帕萨迪纳 Cesium 3D 模型，火势正在蔓延。
</i>
</div>


![type:video](./img/hercules/Atlanta_hercules_flooding_demo1.mp4)
<div class="div" style="text-align: center">
<i>
亚特兰大洪水。
亚特兰大 Cesium 3D 模型上的洪水淹没情况。
</i>
</div>


![type:video](./img/hercules/jungleenv_flooding_1.mp4)
<div class="div" style="text-align: center">
<i>
丛林洪水。
茂密丛林环境中的洪水淹没。
</i>
</div>


![](./img/hercules/phenom_cropdisease.png)

作物病害。
农作物病害在农业区域的传播（仍然存在）。


## 协作感知

HERCULES 支持 V2X 式协同感知，其中 车辆侧代理（例如在人行道上行驶的无人地面车辆）和 基础设施侧代理（例如从高空俯瞰的无人机）从互补的视角观察同一城市路口。每个代理都会导出时间同步的 RGB 和 LiDAR 数据流，从而提供协同检测和融合方法所依赖的重叠多视角覆盖。

### 协作式 RGB 视图

![type:video](./img/hercules/cp_rgb_sidebyside.mp4)
<div class="div" style="text-align: center">
<i>
车辆侧和基础设施侧 RGB。
从人行道上的车辆侧无人地面车辆（左）和上方基础设施侧无人机（右）拍摄的城市共享十字路口的同步 RGB 图像。
</i>
</div>


![type:video](./img/hercules/cp_lidar_vehicle.mp4)
<div class="div" style="text-align: center">
<i>
车辆侧激光雷达。
从车辆侧无人地面车辆 (UGV) 沿人行道行驶时获得的 LiDAR 点云。
</i>
</div>


![type:video](./img/hercules/cp_lidar_infra.mp4)
<div class="div" style="text-align: center">
<i>
基础设施侧激光雷达
来自基础设施侧无人机的激光雷达点云数据。
</i>
</div>


![](./img/hercules/cp_collage_vehicle_rgb.png)

车辆侧面 RGB。
车辆侧无人地面车辆的 RGB 相机对序列进行采样。

![](./img/hercules/cp_collage_vehicle_lidar.png)

车辆侧激光雷达。
车辆侧面无人地面车辆的激光雷达对序列进行了采样。


![](./img/hercules/cp_collage_vehicle_rgb.png)

基础设施侧 RGB。
基础设施侧无人机的 RGB 相机对序列进行采样。


![](./img/hercules/cp_collage_infra_lidar.png)

基础设施侧激光雷达。
基础设施侧无人机的激光雷达对序列进行了采样。


## 参考

* [HERCULES](https://github.com/lunarlab-gatech/HERCULES)


