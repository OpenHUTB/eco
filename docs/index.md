title: 主页



# [OpenHUTB 生态](https://github.com/OpenHUTB/eco)

欢迎使用 OpenHUTB 模拟器同类型的相关仓库，作为合并特性的备选或设计的参考。





- [简介](#introduction)
    - [PhysX](./physx.md)
    - [hercules](./hercules.md)
    - [Cosys-AirSim](./Cosys-AirSim.md)
    - [UnrealZoo](./unrealzoo.md)
    - [ProjectAirSim](./ProjectAirSim.md)
    - [UNav-Sim](./UNav-Sim.md)
    - [SimWorld](./SimWorld.md)
    - [ProjectAirSim](./ProjectAirSim.md)
    - [Gym-UnrealCV](./Gym-UnrealCV.md)
    - [UnrealCV](./UnrealCV.md)
- [引擎](#table)
    - [有限元 - 机器学习在仿真结果预测中的部分应用](./fem.md)
    - [OpenCourant](./OpenCourant.md)
    
    

---


## 1. 简介 <span id="introduction"></span>

### 1.1 [__部署方法__](./deploy.md) <span id="deploy"></span>


### 1.1 [__mkdocs简介__](./mkdocs.md) <span id="mkdocs"></span>

* mermaid 图表渲染支持

```mermaid
graph LR
    K[键盘输入] -->|pynput 监听| T[drone_ros_teleop 键盘发布节点]
    T -->|/drone/cmd_vel Twist 10 Hz| B[drone_ros_node 桥接控制节点]
    B -->|AirSim RPC 41451| A[Windows 宿主机 AirSim 模拟器]
```

* [播放视频](videos.md) <span id="videos"></span>

* 显示图片 
```
![](./img/action_page.jpg)
```

![](./img/action_page.jpg)

* [VS Code 实时预览](./preview.md)

## 2. 表格 <span id='table'></span>

### 普通表格

| 命令  | 描述 |
|-------|--------|
| `make help`     | 打印所有可用的命令。  |

### 跨越多行和多列

```text
+---------+----------+------+
| 控制方案|    值    | 动作 |
+=========+==========+======+
|         |   `[0]`  |向前走|
+         +----------+------+
|  离散   |   `[1]`  |向后走|
+  (`0`)  +----------+------+
|         |  `[2]`   | 右转 |
+         +----------+------+
|         |   `[3]`  | 左转 |
+---------+----------+------+
|   连续  | `forward_speed`,|
|  (`1`)  |   `rot_speed`   |
+---------+----------+------+
```
渲染为：

+---------+----------+------+
| 控制方案|    值    | 动作 |
+=========+==========+======+
|         |   `[0]`  |向前走|
+         +----------+------+
|  离散   |   `[1]`  |向后走|
+  (`0`)  +----------+------+
|         |  `[2]`   | 右转 |
+         +----------+------+
|         |   `[3]`  | 左转 |
+---------+----------+------+
|   连续  | `forward_speed`,|
|  (`1`)  |   `rot_speed`   |
+---------+----------+------+

```text
+-------+----------+------+
| Table Headings   | Here |
+-------+----------+------+
| Sub   | Headings | Too  |
+=======+==========+======+
| cell  | column spanning |
+ spans +----------+------+
| rows  | normal   | cell |
+-------+----------+------+
| multi | cells can be    |
| line  | *formatted*     |
|       | **paragraphs**  |
| cells |                 |
| too   |                 |
+-------+-----------------+
```

渲染为：

+-------+----------+------+
| Table Headings   | Here |
+-------+----------+------+
| Sub   | Headings | Too  |
+=======+==========+======+
| cell  | column spanning |
+ spans +----------+------+
| rows  | normal   | cell |
+-------+----------+------+
| multi | cells can be    |
| line  | *formatted*     |
|       | **paragraphs**  |
| cells |                 |
| too   |                 |
+-------+-----------------+

## 3. 列表 <span id='list'></span>

与 GitHub 的预览效果一致，列表前不需要空行，可以直接写在段落后面（由 `hooks.py` 中的 `on_page_markdown` 在构建时自动补上空行）：

```text
支持的图片格式：
- PNG
- JPG

安装步骤：
1. 安装 Python 3.8+
2. 安装依赖
```

渲染为：

支持的图片格式：
- PNG
- JPG

安装步骤：
1. 安装 Python 3.8+
2. 安装依赖





___

如果对文档中的任何问题可以在[问题](https://github.com/OpenHUTB/templte/issues)或[公众号](https://mp.weixin.qq.com/s/Fxfh98b-UEpJhbINDjroJQ)页面讨论或者提交 [拉取请求](https://github.com/OpenHUTB/.github/blob/master/CONTRIBUTING.md) 直接修改文档。

## 参考文献
