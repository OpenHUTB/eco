# Cosys-AirSim：面向复杂工业应用扩展的实时仿真框架

在机器人与自动驾驶领域，仿真框架已成为**算法开发、传感器验证和数据生成不可或缺的基础设施**。商业仿真工具（如Prescan、AVxcelerate、VTD等）功能强大，但往往价格高昂且主要面向 ADAS/AD 场景。对于学术界和中小企业而言，**开源、模块化、可扩展的仿真框架**才是更现实的选择。

近日，安特卫普大学 Cosys-Lab 团队发表了论文《COSYS-AIRSIM: A REAL-TIME SIMULATION FRAMEWORK EXPANDED FOR COMPLEX INDUSTRIAL APPLICATIONS》，系统介绍了他们**对开源 AirSim 框架的深度改造与扩展**。本文将带您快速了解 Cosys-AirSim 的核心贡献与典型应用。



## 一、为什么选择AirSim？

AirSim 最初由微软研究院于2017年开源，专为AI研究设计，支持无人机、地面车辆等多种移动平台，并可基于Unreal Engine渲染高分辨率环境。然而，随着微软于2022年宣布停止对原版AirSim的支持，社区驱动的长期维护框架显得愈发重要。

**和开源孪创社区扩展无人机、水下机器人、通用机器人的技术路线类似**，Cosys-Lab 团队选择 AirSim 作为基础平台，并对其进行了大量**工业级扩展**，最终形成开源项目 Cosys-AirSim。下图展示了 AirSim 框架与 Unreal Engine 的交互关系及主要扩展点：

![虚幻引擎与 AirSim 框架及其子元素之间的软件连接框图。此外，本文讨论的主要扩展列于右侧。](./img/cosys_airsim/diagram.png)

* **API层**：性能优化、新增数据访问命令、全新ROS中间件实现

* **世界仿真**：程序化生成工具、可变更对象、基于对象的实例分割

* **地面车辆仿真**：新增差速驱动车辆模型

* **传感器模型**：改进相机、新增脉冲回波/UWB/Wi-Fi、重写LiDAR

![(a) 增加了差速驱动转向模型车辆，例如 Clearpath Robotics Husky 和 Pioneer P3-DX。(b) 独特的基于对象的实例分割为每个对象分配了唯一的标签和颜色。](./img/cosys_airsim/differential.png)

## 二、传感器模型：从“能用”到“物理准确”

原版AirSim的传感器套件包括相机、气压计、IMU、GPS、磁力计和LiDAR。Cosys-AirSim在保留这些的基础上，重点进行了以下改进：

### 1. LiDAR：完全重写的物理模型

原版LiDAR采用CPU顺序碰撞射线追踪，性能低且缺乏物理准确性。Cosys-AirSim从零设计了基于GPU加速的LiDAR仿真模型，核心特性包括：

* **深度计算**：利用Unreal Engine G-Buffer进行距离估计

* **基于对象的实例分割**：为每个唯一对象分配独特RGB值

* **表面材质与入射角判定**：结合NASA ECOSTRESS光谱库获取反射率

* **传感器能力建模**：最大量程、反射率限制函数等在CPU侧实现

* **降雨影响**：集成Goodin等人的雨衰模型，考虑雨散射系数与测距误差

该模型支持不同表面材质和传感器属性，可实时生成物理准确的LiDAR点云。

## 2. 脉冲回波传感器

脉冲回波（Pulse-Echo）模型支持声学与电磁频谱，通过碰撞射线追踪生成稀疏回波点云。射线在自由空间中传播，受自由空间路径损耗和大气衰减影响（天气仿真可调制衰减），碰撞物体后按镜面反射特性改变方向，接收器根据开口角判断是否捕获回波。

## 3. UWB与Wi-Fi测距传感器
基于射频信号的测距传感器（UWB/Wi-Fi）通过碰撞射线追踪创建稀疏RF信号波模型。与回波传感器不同，这类传感器需要静态锚点作为接收器，锚点可在运行时添加，无需重新编译环境。模型可推导出发射角、到达角、到达时间，并估计路径损耗和相位变化。

## 4. 通用传感器增强

所有传感器可独立于车辆静态放置于环境中。对象可标记为对特定传感器“不可见”，便于针对性训练ML算法。


![传感器语义多层标记](./img/cosys_airsim/1_multi_layer_annotation.jpg)


![地面载具](./img/cosys_airsim/2_ground_vehicles.jpg)

![深度相机传感器](./img/cosys_airsim/3_depth.jpg)

![无人机](./img/cosys_airsim/4_drones.jpg)

![回波传感器](./img/cosys_airsim/5_echo_sensor.jpg)

![实例分割传感器](./img/cosys_airsim/6_instance_segmentation.jpg)

![雷达传感器](./img/cosys_airsim/7_lidar_sensor.jpg)

![目标检测](./img/cosys_airsim/8_object_detection.jpg)


![工程车辆](./img/cosys_airsim/9_skidsteer_vehicles.jpg)


![表面法线传感器](./img/cosys_airsim/10_surface_normals.jpg)


## 三、环境仿真：真实感与可变性兼得

### 1. 真实场景复现

下图展示了真实仓库与室外环境同仿真环境的对比。团队特别关注光照条件和表面材质，使仿真环境能够服务于ML模型迁移学习等对细节要求高的应用。

![上排是真实仓库与户外环境，下排是其在仿真中的对应场景，两者形成对照](./img/cosys_airsim/comparion.png)


### 2. 可变更对象
为支持导航与SLAM算法验证，Cosys-AirSim引入了多种可变更对象：

* **状态可变对象**：门、窗可处于开/关/中间状态

* **随机化仓储**：托盘堆叠方式、货架内容每次运行可不同

* **可消耗/人机交互对象**：咖啡杯、食品、扫帚、锥桶等可随机放置

* **移动actor**：行人、叉车、其他AGV可按路点导航或沿样条线运动

* **机械运动**：机械臂、传送带等

所有随机化基于单一种子值，确保系统确定性。下图展示了路径跟随行人、随机堆叠托盘、传送带、机械臂和门等示例。

![在环境中创建的可变对象示例包括：沿路径移动的人、随机堆叠的托盘和货架、传送带、机械臂以及门。](./img/cosys_airsim/changeable.png)

### 3. 程序化生成

测试SLAM算法鲁棒性需要多环境变体。Cosys-AirSim支持在运行时向环境添加对象列表（墙体、货架、托盘等），由外部工具生成带约束的对象位置列表。下图展示了一个程序化生成的仓库环境及其简化表示——灰色为墙体，红色为货架（填充高度表示1m至5m），蓝/绿/青色为RF锚点和基准标记。该简化位图可直接作为ML算法输入。

![程序化生成的仓库环境示例。(a) 展示了在外部可视化器/编辑器中的简化视图，其中灰色表示墙壁；红色表示托盘货架，其 1 米至 5 米的高度由方块的填充程度表示；蓝色、绿色和青色分别用于表示射频锚点和基准标记。b) 是同一环境在 Cosys-AirSim 中的呈现。](./img/cosys_airsim/procedurally.png)

## 四、典型工业应用

### 1. 理想传感器放置
UWB/Wi-Fi锚点、ArUco/QR码等基准标记的放置位置直接影响定位算法性能。结合程序化生成环境与ML算法，可将环境表示为位图输入，快速评估定位误差并迭代优化传感器布局，学习环境与传感器放置规则之间的关系。

### 2. 相机迁移学习
SLAM算法依赖环境特征估计相机位移，但动态物体的独立运动会导致定位误差。Cosys-AirSim支持全景分割将对象分为静态、可移动、动态三类（下图），从而丢弃动态特征、对可移动对象赋予短期定位权重、对静态对象赋予长期定位权重。

![在传感器数据的物体分割中使用的不同物体类别，用于改进基于物体的定位算法。通过掩膜掉动态物体，导航将更加稳定。](./img/cosys_airsim/categories.png)


为让ML模型“即插即用”，团队利用仿真环境生成大量合成数据预训练模型，再部署到真实环境收集标注数据微调。Unreal marketplace丰富的资产使环境构建廉价高效。

### 3. LiDAR点云标注

室内LiDAR标注数据集稀缺且人工标注成本高昂。Cosys-AirSim可快速生成物理准确的带标注LiDAR数据集，用于训练语义分割神经网络。下图展示了LiDAR扫描及其标注版本。相比户外数据集（受益于自动驾驶研究），室内环境多样性更高，仿真方案优势明显。

![](./img/cosys_airsim/lidar.png)

### 4. 自主导航与SLAM
Schouten等人利用Cosys-AirSim验证了脉冲回波雷达传感器在车辆控制器和SLAM算法开发中的适用性——在仿真中重建真实办公室环境，对比真实差速驱动AGV与仿真对应物的导航与SLAM表现。

## 五、总结与展望

Cosys-AirSim在开源AirSim基础上实现了：

* **传感器层面**：物理准确的LiDAR、脉冲回波、UWB/Wi-Fi模型，改进相机畸变

* **环境层面**：真实场景复现、可变更对象、程序化生成

* **框架层面**：ROS中间件新实现、差速驱动车辆、基于对象的实例分割（突破255类限制）

所有贡献均可在AirSim实时仿真系统中运行，并已在开源仓库发布。论文最后指出，当前状态与未来计划将继续围绕社区驱动的长期支持展开。

对于从事 SLAM、自主导航、传感器建模和工业数字孪生的研究者和工程师而言，Cosys-AirSim 和 OpenHUTB 都提供了一个值得关注的开源仿真平台。


**关注我们，不错过每一篇机器人仿真与开源技术干货——星标公众号，我们下期见！**


## 参考

* Jansen W., Verreycken E., Schenck A., Huebel N., Steckel J., Blanquart J.-E., Verhulst C. COSYS-AIRSIM: A REAL-TIME SIMULATION FRAMEWORK EXPANDED FOR COMPLEX INDUSTRIAL APPLICATIONS. arXiv:2303.13381v3 [cs.RO], 2023.

* 开源仓库：Cosys-Lab (2022) Cosys-AirSim：https://github.com/Cosys-Lab/Cosys-AirSim

* [fab](https://www.fab.com/listings/24c451fb-82dd-4754-ab03-af474f4c7512)


