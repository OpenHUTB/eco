# UnrealCV：将计算机视觉与虚幻引擎连接起来

## 概述

[UnrealCV](https://github.com/unrealcv/unrealcv) 是一个帮助计算机视觉研究者基于虚幻引擎（Unreal Engine, UE）构建虚拟世界的项目。它以插件形式扩展虚幻引擎，在虚幻引擎与外部视觉程序之间架起桥梁，让研究者可以从虚拟场景中获取图像、物体位置、深度等带标注的数据，用于算法的训练和验证。

UnrealCV 主要提供两部分能力：

1. 一套用于与虚拟世界交互的 UnrealCV 命令，可在场景中查询物体、控制相机、获取标注信息。
2. 虚幻引擎与外部程序（例如 PyTorch、TensorFlow）之间的通信，完成数据交互。

## 两种使用方式

UnrealCV 有两种使用方式，适应不同的熟悉程度：

* **使用嵌入了 UnrealCV 的已编译游戏二进制**

    这种方式和运行一个游戏一样简单，不需要掌握虚幻引擎相关知识。

* **把 UnrealCV 插件安装到虚幻引擎中，借助编辑器搭建新的虚拟世界**

## 提供的数据类型

技术示例 RealisticRendering 可以从同一场景生成多种视觉标注数据，用于计算机视觉研究：

* **图像（Image）**：相机视角下的真实感渲染画面。
* **目标掩码（Object Mask）**：物体级别的实例分割标注。
* **深度图（Depth）**：场景中各点到相机的深度信息。
* **表面法向量（Surface Normal）**：物体表面的朝向信息。

![RealisticRendering 示例场景生成的四类视觉数据](./img/unrealcv/homepage_teaser.png)
<div class="div" style="text-align: center">
<i>从同一场景生成的图像、目标掩码、深度图与表面法向量。</i>
</div>

## 新特性

* 支持虚幻引擎 5.2 及更新版本。
* 光流图像采集：通过命令 `vget /camera/[id]/optical_flow [format]` 获取光流图。
* 调用蓝图函数：通过 `vbp [obj_name] [func_name] [arg1] [arg2] ...` 命令，在 Python 中调用任意蓝图函数。
* 服务端与客户端之间在 Linux 下的 RPC 通信，帧率更高、更可靠。
* 一组用于相机控制和物体操作的新命令，更多信息参见命令系统文档。

## UnrealCV 面向 UnrealZoo 的开发

[UnrealCV 面向 UnrealZoo 的开发](https://docs.unrealcv.org/en/latest/unrealcv_plus/index.html)是持续迭代的功能面，在进入通用开源插件之前，会先在 UnrealZoo 中测试。这些功能目前仅在受支持的 UnrealZoo 环境中可用；除非出现在主命令系统文档中，否则不属于开源命令契约的一部分。

运行时 MCP 的公开客户端、示例以及一个智能体技能，可在 [unrealcv-runtime-mcp](https://github.com/lizi-Margin/unrealcv-runtime-mcp) 获取。虚幻引擎 C++ 运行时 MCP 服务端目前尚未开源。

## 安装方法

### 安装服务端（Server）

1. 下载源码，放入某个 C++ 虚幻引擎工程的 Plugin 文件夹。
2. 用 Visual Studio 启动该 C++ 工程，UnrealCV 会在同一时间完成编译；注意 Visual Studio 版本要与所用虚幻引擎版本兼容。
3. 要检查 UnrealCV 是否安装成功，可在控制台（按键盘左上角的反引号键调出控制台）执行 `vget /unrealcv/status`。

### 安装客户端（Client）

只需运行：

```
pip install unrealcv
```

> 提示：更多带 UnrealCV 的预编译虚幻引擎二进制，可在 UnrealZoo 中找到。

## 参考

* [UnrealCV 源码仓库](https://github.com/unrealcv/unrealcv)
* [UnrealCV 官方文档](http://docs.unrealcv.org)
* [入门教程：Getting Started](http://unrealcv.github.io/tutorial/getting_started.html)
