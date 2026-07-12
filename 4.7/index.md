# Godot 4.7 — 离线文档索引

**目录**: `classes/` (1079 个类, `class_<类名小写>.md`) | `tutorials/` (27 主题) | `getting_started/` (入门指南) | `engine_details/` (引擎详解)

**检索**: 1.定位分组查表(类名→领域) → 2.grep 兜底 → 3.读源文件

---

## 一、类参考 (classes/)

共 1079 个类文件，按功能领域分组。

### 1.1 核心类型 / Variant (built-in types)

| 类名 | 说明 |
|------|------|
| `AABB` | 3D 轴对齐包围盒 |
| `Array` | 动态数组 |
| `Basis` | 3×3 旋转/缩放矩阵 |
| `bool` | 布尔类型 |
| `Callable` | 可调用对象引用 |
| `Color` | RGBA 颜色 |
| `Dictionary` | 字典/哈希表 |
| `float` | 浮点数 |
| `int` | 整数 |
| `NodePath` | 节点路径引用 |
| `PackedByteArray` | 字节数组 |
| `PackedFloat32Array` | 32位浮点数组 |
| `PackedFloat64Array` | 64位浮点数组 |
| `PackedInt32Array` | 32位整数数组 |
| `PackedInt64Array` | 64位整数数组 |
| `PackedStringArray` | 字符串数组 |
| `PackedVector2Array` | Vector2 数组 |
| `PackedVector3Array` | Vector3 数组 |
| `PackedColorArray` | Color 数组 |
| `Plane` | 3D 平面 |
| `Projection` | 4×4 投影矩阵 |
| `Quaternion` | 四元数旋转 |
| `Rect2` | 2D 矩形 (浮点) |
| `Rect2i` | 2D 矩形 (整数) |
| `RID` | 资源 ID 句柄 |
| `Signal` | 信号类型 |
| `String` | 字符串 |
| `StringName` | 驻留字符串 |
| `Transform2D` | 2D 变换矩阵 |
| `Transform3D` | 3D 变换矩阵 |
| `Variant` | 动态类型容器 |
| `Vector2` | 2D 浮点向量 |
| `Vector2i` | 2D 整数向量 |
| `Vector3` | 3D 浮点向量 |
| `Vector3i` | 3D 整数向量 |
| `Vector4` | 4D 浮点向量 |
| `Vector4i` | 4D 整数向量 |

### 1.2 节点层级 (Node Hierarchy)

Godot 的核心继承链：`Object` → `Node` → `CanvasItem` → `Node2D` / `Control`；`Object` → `Node` → `Node3D`

| 类名 | 说明 |
|------|------|
| `Object` | 所有类的根，提供信号/引用/元数据 |
| `RefCounted` | 引用计数基类 (替代 Object 自动管理) |
| `Node` | 所有场景节点的基类，生命周期/父子关系 |
| `CanvasItem` | 2D/UI 绘图基类 |
| `Node2D` | 2D 空间节点基类 |
| `Node3D` | 3D 空间节点基类 |
| `Control` | UI 控件基类 |
| `Resource` | 可序列化资源基类 |

### 1.3 2D 节点

| 类名 | 说明 |
|------|------|
| `Sprite2D` | 2D 精灵显示 |
| `AnimatedSprite2D` | 帧动画精灵 |
| `Area2D` | 2D 检测区域 |
| `CharacterBody2D` | 2D 角色控制器 |
| `RigidBody2D` | 2D 刚体 |
| `StaticBody2D` | 2D 静态体 |
| `AnimatableBody2D` | 2D 可动画体 |
| `Camera2D` | 2D 相机 |
| `TileMap` | 瓦片地图 |
| `TileMapLayer` | 瓦片地图层 |
| `TileSet` | 瓦片集配置 |
| `CanvasLayer` | 渲染层 |
| `CanvasModulate` | 画布颜色调制 |
| `Parallax2D` | 视差滚动 |
| `Path2D` | 2D 曲线路径 |
| `PathFollow2D` | 沿 2D 路径移动 |
| `RemoteTransform2D` | 远程 2D 变换同步 |
| `VisibleOnScreenNotifier2D` | 可见性检测 |
| `RayCast2D` | 2D 射线检测 |
| `ShapeCast2D` | 2D 形状扫描 |
| `CollisionShape2D` | 2D 碰撞形状 |
| `CollisionPolygon2D` | 2D 碰撞多边形 |
| `Line2D` | 2D 线条绘制 |
| `Marker2D` | 2D 位置标记 |
| `AudioStreamPlayer2D` | 2D 音频播放器 |
| `CPUParticles2D` | CPU 粒子 |
| `GPUParticles2D` | GPU 粒子 |
| `Light2D` | 2D 光源 |
| `PointLight2D` | 2D 点光源 |
| `DirectionalLight2D` | 2D 方向光 |
| `NavigationRegion2D` | 2D 导航区域 |
| `NavigationAgent2D` | 2D 导航代理 |

**搜索更多 2D 节点** (shape, joint, skeleton 等):
```bash
grep "class_" classes/ | grep -i "2d"
```

### 1.4 3D 节点

| 类名 | 说明 |
|------|------|
| `Sprite3D` | 3D 精灵/广告牌 |
| `AnimatedSprite3D` | 3D 帧动画精灵 |
| `MeshInstance3D` | 3D 网格实例 (最常用 3D 渲染节点) |
| `Area3D` | 3D 检测区域 |
| `CharacterBody3D` | 3D 角色控制器 |
| `RigidBody3D` | 3D 刚体 |
| `StaticBody3D` | 3D 静态体 |
| `VehicleBody3D` | 车辆物理体 |
| `SoftBody3D` | 软体物理 |
| `Camera3D` | 3D 相机 |
| `Path3D` | 3D 曲线路径 |
| `PathFollow3D` | 沿 3D 路径移动 |
| `RemoteTransform3D` | 远程 3D 变换同步 |
| `VisibleOnScreenNotifier3D` | 3D 可见性检测 |
| `RayCast3D` | 3D 射线检测 |
| `ShapeCast3D` | 3D 形状扫描 |
| `CollisionShape3D` | 3D 碰撞形状 |
| `CollisionPolygon3D` | 3D 碰撞多边形 |
| `Marker3D` | 3D 位置标记 |
| `BoneAttachment3D` | 骨骼附着点 |
| `Skeleton3D` | 3D 骨骼 |
| `AudioStreamPlayer3D` | 3D 音频播放器 |
| `CPUParticles3D` | CPU 3D 粒子 |
| `GPUParticles3D` | GPU 3D 粒子 |
| `Light3D` | 3D 光源基类 |
| `OmniLight3D` | 点光源 |
| `SpotLight3D` | 聚光灯 |
| `DirectionalLight3D` | 平行光 |
| `Decal` | 贴花 |
| `FogVolume` | 雾体积 |
| `GridMap` | 3D 网格地图 |
| `NavigationRegion3D` | 3D 导航区域 |
| `NavigationAgent3D` | 3D 导航代理 |
| `WorldEnvironment` | 世界环境设置 |
| `SpringArm3D` | 弹性臂 (第三人称相机) |
| `SkeletonIK3D` | 3D IK 解算器 |
| `Label3D` | 3D 空间文字 |

**搜索更多 3D 节点**:
```bash
grep "class_" classes/ | grep -i "3d"
```

### 1.5 物理系统 (Physics)

| 类名 | 说明 |
|------|------|
| `PhysicsServer2D` | 2D 物理服务器 |
| `PhysicsServer3D` | 3D 物理服务器 |
| `PhysicsDirectSpaceState2D` | 2D 空间状态查询 (射线) |
| `PhysicsDirectSpaceState3D` | 3D 空间状态查询 (射线) |
| `PhysicsMaterial` | 物理材质 (摩擦/弹性) |
| `KinematicCollision2D` | 2D 运动碰撞信息 |
| `KinematicCollision3D` | 3D 运动碰撞信息 |

**碰撞形状 (shapes)**:
- `CircleShape2D`, `RectangleShape2D`, `CapsuleShape2D`, `ConcavePolygonShape2D`, `ConvexPolygonShape2D`, `SegmentShape2D`, `SeparationRayShape2D`, `WorldBoundaryShape2D`
- `BoxShape3D`, `CapsuleShape3D`, `CylinderShape3D`, `SphereShape3D`, `ConcavePolygonShape3D`, `ConvexPolygonShape3D`, `HeightMapShape3D`, `SeparationRayShape3D`, `WorldBoundaryShape3D`

**关节 (joints)**:
- 2D: `DampedSpringJoint2D`, `GrooveJoint2D`, `PinJoint2D`
- 3D: `ConeTwistJoint3D`, `Generic6DOFJoint3D`, `HingeJoint3D`, `PinJoint3D`, `SliderJoint3D`

**搜索更多物理类**:
```bash
grep "class_" classes/ | grep -iE "physics|shape|joint|collision|body"
```

### 1.6 UI / Control (控件系统)

| 类名 | 说明 |
|------|------|
| `Control` | UI 控件基类 |
| `Button` | 按钮基类 |
| `BaseButton` | 可交互按钮抽象基类 |
| `CheckBox` | 复选框 |
| `CheckButton` | 切换按钮 |
| `MenuButton` | 菜单下拉按钮 |
| `OptionButton` | 选项下拉按钮 |
| `TextureButton` | 纹理按钮 |
| `LinkButton` | 超链接按钮 |
| `Label` | 文本标签 |
| `RichTextLabel` | 富文本标签 |
| `LineEdit` | 单行文本输入 |
| `TextEdit` | 多行文本编辑 |
| `CodeEdit` | 代码编辑器 |
| `ProgressBar` | 进度条 |
| `Slider` | 滑块 (H/V) |
| `SpinBox` | 数字微调框 |
| `ScrollBar` | 滚动条 |
| `Panel` | 面板 |
| `PanelContainer` | 有样式的面板容器 |
| `ColorPicker` | 颜色选择器 |
| `ColorPickerButton` | 颜色选择按钮 |
| `Popup` | 弹出窗口 |
| `PopupMenu` | 弹出菜单 |
| `PopupPanel` | 弹出面板 |
| `Window` | 窗口 |
| `FileDialog` | 文件选择对话框 |
| `AcceptDialog` | 确认对话框 |
| `ConfirmationDialog` | 确认取消对话框 |
| `TabContainer` | 标签页容器 |
| `TabBar` | 标签栏 |
| `Tree` | 树形控件 |
| `ItemList` | 项目列表 |
| `MenuBar` | 菜单栏 |
| `GraphEdit` | 图形编辑器 (可视化脚本) |
| `GraphNode` | 图形节点 |
| `NinePatchRect` | 九宫格纹理 |
| `TextureRect` | 纹理矩形 |
| `TextureProgressBar` | 纹理进度条 |
| `ColorRect` | 纯色矩形 |
| `ReferenceRect` | 参考矩形 |
| `Separator` | 分隔线 |
| `StatusIndicator` | 状态指示器 |
| `VideoStreamPlayer` | 视频播放器 |

**容器 (containers)**:
`AspectRatioContainer`, `BoxContainer`, `CenterContainer`, `FlowContainer`, `FoldableContainer`, `GridContainer`, `HBoxContainer`, `HFlowContainer`, `MaginContainer`, `PanelContainer`, `ScrollContainer`, `SplitContainer`, `SubViewportContainer`, `TabContainer`, `VBoxContainer`, `VFlowContainer`

**StyleBox**:
`StyleBox`, `StyleBoxEmpty`, `StyleBoxFlat`, `StyleBoxLine`, `StyleBoxTexture`

**主题与字体**:
`Theme`, `ThemeDB`, `Font`, `FontFile`, `FontVariation`, `SystemFont`, `LabelSettings`

**搜索更多 UI 类**:
```bash
grep "class_" classes/ | grep -iE "control|button|label|panel|container|menu|dialog|popup|edit|slider|scroll|bar|box|theme|font|style"
```

### 1.7 渲染系统 (Rendering)

| 类名 | 说明 |
|------|------|
| `RenderingServer` | 渲染服务器 (渲染 API 核心) |
| `RenderingDevice` | 渲染设备 (Vulkan/D3D12) |
| `RenderingDevice` 附属 | RD 相关配置类 (见下方列表) |
| `Viewport` | 视口 |
| `SubViewport` | 子视口 |
| `Window` | 窗口 (显示输出) |
| `Camera3D` | 3D 相机 |
| `Camera2D` | 2D 相机 |
| `CameraAttributes` | 相机属性 (DOF/曝光) |
| `Environment` | 后处理环境 (天空/雾/SSAO/Glow) |
| `Sky` | 天空资源 |
| `LightmapGI` | 光照贴图 GI |
| `LightmapperRD` | RD 光照烘焙器 |
| `VoxelGI` | 体素 GI |
| `ReflectionProbe` | 反射探针 |
| `Decal` | 贴花 |
| `FogVolume` | 雾体积 |
| `Compositor` | 合成器 |
| `CompositorEffect` | 合成器效果 |
| `Occluder3D` | 遮挡剔除体 |
| `RenderSceneBuffers` | 场景渲染缓冲 |
| `RenderSceneData` | 场景渲染数据 |
| `RenderData` | 渲染数据 |

**RD (RenderingDevice) 配置类**:
`RDAttachmentFormat`, `RDFramebufferPass`, `RDPipelineColorBlendState`, `RDPipelineDepthStencilState`, `RDPipelineMultisampleState`, `RDPipelineRasterizationState`, `RDSamplerState`, `RDShaderFile`, `RDShaderSource`, `RDShaderSPIRV`, `RDTextureFormat`, `RDTextureView`, `RDUniform`, `RDVertexAttribute`, `FramebufferCacheRD`, `UniformSetCacheRD`

**材质**:
`Material`, `BaseMaterial3D`, `StandardMaterial3D`, `ORMMaterial3D`, `ShaderMaterial`, `FogMaterial`, `PhysicalSkyMaterial`, `ProceduralSkyMaterial`, `PanoramaSkyMaterial`, `PlaceholderMaterial`

**纹理**:
`Texture`, `Texture2D`, `Texture3D`, `TextureLayered`, `ImageTexture`, `CompressedTexture2D`, `CompressedCubemap`, `AtlasTexture`, `CurveTexture`, `GradientTexture1D`, `GradientTexture2D`, `MeshTexture`, `NoiseTexture2D`, `NoiseTexture3D`, `PlaceholderTexture2D`, `ViewportTexture`, `CameraTexture`, `DPITexture`

**渲染相关搜索**:
```bash
grep "class_" classes/ | grep -iE "render|texture|material|shader|mesh|camera|viewport|light|gi|sky|fog|decal|occluder|compositor"
```

### 1.8 资源 (Resources)

| 类名 | 说明 |
|------|------|
| `Resource` | 可序列化资源基类 |
| `ResourceLoader` | 资源加载器 |
| `ResourceSaver` | 资源保存器 |
| `ResourcePreloader` | 资源预加载器 |
| `ResourceFormatLoader` | 自定义资源格式加载 |
| `ResourceImporter` | 资源导入器基类 |
| `PackedScene` | 打包场景 (`.tscn`) |
| `Mesh` | 网格基类 |
| `ArrayMesh` | 数组网格 |
| `ImporterMesh` | 导入网格数据 |
| `ImmediateMesh` | 即时模式网格 |
| `MeshLibrary` | 网格库 (GridMap 用) |
| `Curve` | 1D 曲线 |
| `Curve2D` | 2D 曲线 |
| `Curve3D` | 3D 曲线 |
| `Gradient` | 渐变 |
| `SpriteFrames` | 精灵帧集合 |
| `Animation` | 动画资源 |
| `AnimationLibrary` | 动画库 |
| `Shape2D`/`Shape3D` | 碰撞形状资源 |

**搜索更多资源类**:
```bash
grep "class_" classes/ | grep -iE "resource|import|loader|saver"
```

### 1.9 音频 (Audio)

| 类名 | 说明 |
|------|------|
| `AudioServer` | 音频服务器 (音频系统核心) |
| `AudioBusLayout` | 音频总线布局 |
| `AudioStream` | 音频流基类 |
| `AudioStreamPlayer` | 音频流播放器 (非位置) |
| `AudioStreamPlayer2D` | 2D 位置音频 |
| `AudioStreamPlayer3D` | 3D 位置音频 |
| `AudioStreamPlaylist` | 播放列表 |
| `AudioStreamRandomizer` | 随机音频流 |
| `AudioStreamSynchronized` | 多轨同步 |
| `AudioStreamPolyphonic` | 多音音频流 |
| `AudioStreamInteractive` | 交互式音频 |
| `AudioStreamMicrophone` | 麦克风输入 |
| `AudioListener2D` | 2D 听者 |
| `AudioListener3D` | 3D 听者 |
| `AudioEffect` | 音频效果基类 |

**音频效果 (AudioEffect)**:
`AudioEffectAmplify`, `AudioEffectBandLimitFilter`, `AudioEffectBandPassFilter`, `AudioEffectCapture`, `AudioEffectChorus`, `AudioEffectCompressor`, `AudioEffectDelay`, `AudioEffectDistortion`, `AudioEffectEQ`, `AudioEffectFilter`, `AudioEffectHardLimiter`, `AudioEffectHighPassFilter`, `AudioEffectHighShelfFilter`, `AudioEffectLimiter`, `AudioEffectLowPassFilter`, `AudioEffectLowShelfFilter`, `AudioEffectNotchFilter`, `AudioEffectPanner`, `AudioEffectPhaser`, `AudioEffectPitchShift`, `AudioEffectRecord`, `AudioEffectReverb`, `AudioEffectSpectrumAnalyzer`, `AudioEffectStereoEnhance`

### 1.10 动画系统 (Animation)

| 类名 | 说明 |
|------|------|
| `AnimationPlayer` | 动画播放器 (通用/属性动画) |
| `AnimationTree` | 动画树 (混合/状态机) |
| `AnimationMixer` | 动画混合器 |
| `Animation` | 动画资源 |
| `AnimationLibrary` | 动画库 |
| `AnimationNode` | 动画树节点基类 |
| `AnimationNodeBlendTree` | 混合树 |
| `AnimationNodeStateMachine` | 状态机 |
| `AnimationNodeBlendSpace1D` | 1D 混合空间 |
| `AnimationNodeBlendSpace2D` | 2D 混合空间 |
| `AnimationNodeTransition` | 过渡节点 |
| `AnimationNodeTimeScale` | 时间缩放节点 |
| `AnimationNodeOneShot` | 一次性播放节点 |
| `AnimationRootNode` | 动画树根节点 |
| `Tween` | 程序化补间动画 |

**搜索更多动画类**:
```bash
grep "class_" classes/ | grep -iE "animation|tween|skeleton|bone|ik"
```

### 1.11 输入处理 (Input)

| 类名 | 说明 |
|------|------|
| `Input` | 输入单例 (轮询输入) |
| `InputEvent` | 输入事件基类 |
| `InputEventAction` | 操作事件 (最常用) |
| `InputEventKey` | 键盘事件 |
| `InputEventMouse` | 鼠标基类 |
| `InputEventMouseButton` | 鼠标按键 |
| `InputEventMouseMotion` | 鼠标移动 |
| `InputEventJoypadButton` | 手柄按键 |
| `InputEventJoypadMotion` | 手柄摇杆 |
| `InputEventGesture` | 手势 |
| `InputEventScreenTouch` | 触屏触摸 |
| `InputEventScreenDrag` | 触屏拖拽 |
| `InputEventMagnifyGesture` | 缩放手势 |
| `InputEventPanGesture` | 平移手势 |
| `InputEventMIDI` | MIDI 事件 |
| `InputEventShortcut` | 快捷键事件 |
| `InputMap` | 输入映射 |
| `Shortcut` | 快捷键定义 |
| `ActionMapEditor` | (Editor 中使用) | |

### 1.12 数学 / 几何 (Math)

| 类名 | 说明 |
|------|------|
| `AABB` | 3D 包围盒 |
| `Basis` | 3×3 旋转矩阵 |
| `Plane` | 3D 平面 |
| `Projection` | 4×4 投影矩阵 |
| `Quaternion` | 四元数 |
| `Transform2D` | 2D 变换 |
| `Transform3D` | 3D 变换 |
| `Vector2`/`Vector2i`/`Vector3`/`Vector3i`/`Vector4`/`Vector4i` | — | 向量 |
| `Rect2`/`Rect2i` | — | 矩形 |
| `Geometry2D` | 2D 几何工具 |
| `Geometry3D` | 3D 几何工具 |
| `Curve`/`Curve2D`/`Curve3D` | — | 曲线 |
| `Noise` | 噪声基类 |
| `FastNoiseLite` | 高性能噪声 |
| `RandomNumberGenerator` | 随机数生成器 |
| `Expression` | 表达式解析器 |
| `SurfaceTool` | 模型表面构造工具 |
| `MeshDataTool` | 网格数据访问 |

### 1.13 网络 / 多人游戏 (Networking)

| 类名 | 说明 |
|------|------|
| `MultiplayerAPI` | 多人 API 核心 |
| `SceneMultiplayer` | 场景多人复制 |
| `MultiplayerSpawner` | 多人出生点管理器 |
| `MultiplayerSynchronizer` | 属性同步 |
| `SceneReplicationConfig` | 复制配置 |
| `MultiplayerPeer` | 网络传输层基类 |
| `ENetMultiplayerPeer` | ENet 传输 |
| `WebSocketMultiplayerPeer` | WebSocket 传输 |
| `WebRTCMultiplayerPeer` | WebRTC 传输 |
| `OfflineMultiplayerPeer` | 离线/本地多人 |
| `HTTPClient` | HTTP 客户端 |
| `HTTPRequest` | HTTP 请求节点 |
| `WebSocketPeer` | WebSocket 端 |
| `WebRTCPeerConnection` | WebRTC 连接 |
| `DTLSServer` | DTLS 安全传输 |
| `TCPServer` | TCP 服务器 |
| `UDPServer` | UDP 服务器 |
| `UPNP` | 端口转发 |
| `IP` | IP 地址工具 |

### 1.14 文件 / IO

| 类名 | 说明 |
|------|------|
| `FileAccess` | 文件读写 |
| `DirAccess` | 目录操作 |
| `ConfigFile` | INI 配置文件 |
| `JSON` | JSON 解析 |
| `JSONRPC` | JSON-RPC |
| `XMLParser` | XML 解析 |
| `Marshalls` | 二进制序列化 |
| `Crypto` | 加密工具 |
| `CryptoKey` | 密钥 |
| `HashingContext` | 哈希上下文 |
| `HMACContext` | HMAC 上下文 |
| `X509Certificate` | X.509 证书 |
| `ZIPPacker` | ZIP 打包 |
| `ZIPReader` | ZIP 解压 |
| `PCKPacker` | PCK 打包 |
| `ResourceUID` | 资源 UID |
| `Image` | 图像处理 |

### 1.15 引擎单例 / 全局 (Engine Singletons)

| 类名 | 说明 |
|------|------|
| `Engine` | 引擎配置 |
| `OS` | 操作系统接口 |
| `ProjectSettings` | 项目设置 (含所有配置键) |
| `DisplayServer` | 显示/窗口管理 |
| `Time` | 时间相关 (与 `@GlobalScope` 配合) |
| `Performance` | 性能监视器 |
| `Input` | 输入处理 |
| `InputMap` | 输入映射 |
| `TranslationServer` | 翻译服务器 |
| `TextServerManager` | 文本服务管理 |
| `IP` | IP 解析 |
| `JavaClassWrapper` | Android JNI |
| `JavaScriptBridge` | Web JS 桥 |
| `WorkerThreadPool` | 工作线程池 |
| `ClassDB` | 类反射数据库 |
| `@GDScript` | GDScript 内置函数 |
| `@GlobalScope` | 全局作用域常量/枚举/函数 (重要！) |
| `EngineDebugger` | 引擎调试器 |

> **`: 重要类！全局常量 (PI, TAU, 错误码等)、全局枚举、全局函数都在这里。

### 1.16 导航 (Navigation)

| 类名 | 说明 |
|------|------|
| `NavigationServer2D` | 2D 导航服务器 |
| `NavigationServer3D` | 3D 导航服务器 |
| `NavigationRegion2D` | 2D 导航区域 |
| `NavigationRegion3D` | 3D 导航区域 |
| `NavigationAgent2D` | 2D 导航代理 |
| `NavigationAgent3D` | 3D 导航代理 |
| `NavigationObstacle2D` | 2D 导航障碍物 |
| `NavigationObstacle3D` | 3D 导航障碍物 |
| `NavigationMesh` | 导航网格资源 |
| `NavigationPolygon` | 2D 导航多边形 |
| `AStar2D` | 2D A* 寻路 |
| `AStar3D` | 3D A* 寻路 |
| `AStarGrid2D` | 2D 网格 A* 寻路 |

### 1.17 XR (VR/AR/MR)

| 类名 | 说明 |
|------|------|
| `XRServer` | XR 服务器 |
| `XRInterface` | XR 接口基类 |
| `MobileVRInterface` | 移动 VR |
| `WebXRInterface` | WebXR |
| `XROrigin3D` | XR 原点 |
| `XRCamera3D` | XR 相机 |
| `XRController3D` | XR 控制器 |
| `XRNode3D` | XR 追踪节点 |
| `XRAnchor3D` | XR 锚点 |
| `OpenXR*` | OpenXR 相关 (30+ 个类) |

**搜索 XR 类**:
```bash
grep "class_" classes/ | grep -iE "xr|openxr|webxr"
```

### 1.18 着色器 (Shaders / VisualShader)

| 类名 | 说明 |
|------|------|
| `Shader` | 着色器资源 (.gdshader) |
| `ShaderMaterial` | 着色器材质 |
| `ShaderInclude` | 着色器 include |
| `ShaderGlobalsOverride` | 全局着色器参数覆盖 |
| `VisualShader` | 可视化着色器 |
| `VisualShaderNode` | 可视化着色器节点基类 |

VisualShader 有 100+ 个子节点类，按功能分：输入/输出、常量、参数、纹理、数学、粒子等。检索模式：
```bash
grep "class_visualshader" classes/
```

### 1.19 编辑器 (Editor, 仅编辑器模式可用)

| 类名 | 说明 |
|------|------|
| `EditorPlugin` | 编辑器插件基类 |
| `EditorInterface` | 编辑器接口 |
| `EditorInspector` | 检视面板 |
| `EditorInspectorPlugin` | 检视面板插件 |
| `EditorFileSystem` | 编辑器文件系统 |
| `EditorExportPlugin` | 导出插件 |
| `EditorImportPlugin` | 导入插件 |
| `EditorNode3DGizmoPlugin` | 3D Gizmo 插件 |
| `EditorResourcePreview` | 资源预览 |
| `EditorSettings` | 编辑器设置 |
| `EditorScript` | 编辑器内脚本工具 |
| `EditorSelection` | 编辑器选中状态 |
| `EditorUndoRedoManager` | 撤销/重做 |
| `EditorVCSInterface` | 版本控制接口 |
| `ScriptEditor` | 脚本编辑器 |
| `ScriptCreateDialog` | 新建脚本对话框 |

**搜索编辑器类**:
```bash
grep "class_editor" classes/
```

### 1.20 类文件命名规则

所有类文件命名格式: `classes/class_<类名小写>.md`

检索示例:
```bash
# 精确查找
ls classes/class_renderingdevice.md

# 模糊搜索类名
ls classes/ | grep "noise"
ls classes/ | grep "tween"

# 搜索文件内容（查找 API 关键词）
grep -l "compute_shader" classes/*.md
grep -l "RID" classes/*.md
```

---

## 二、教程 (tutorials/)

按主题划分，共 27 个子目录。

| 目录 | 说明 | 关键文件 |
|------|------|----------|
| `2d/` | 2D 渲染/移动/瓦片/粒子/变换 | `introduction_to_2d.md`, `2d_movement.md`, `using_tilemaps.md`, `2d_sprite_animation.md`, `particle_systems_2d.md`, `custom_drawing_in_2d.md` |
| `3d/` | 3D 渲染/光源/后处理/网格/LOD | `introduction_to_3d.md`, `lights_and_shadows.md`, `environment_and_post_processing.md`, `using_gridmaps.md`, `standard_material_3d.md`, `occlusion_culling.md` |
| `animation/` | 动画系统教程 | `introduction.md`, `animation_tree.md`, `2d_skeletons.md`, `creating_movies.md` |
| `assets_pipeline/` | 资产导入管线 | `import_process.md`, `importing_images.md`, `importing_3d_scenes/` |
| `audio/` | 音频系统 | `audio_buses.md`, `audio_streams.md`, `audio_effects.md`, `text_to_speech.md` |
| `best_practices/` | 最佳实践 | `project_organization.md`, `scene_organization.md`, `data_preferences.md` |
| `editor/` | 编辑器使用 | `command_line_tutorial.md`, `customizing_editor.md`, `project_settings.md`, `using_the_web_editor.md` |
| `export/` | 导出到各平台 | `exporting_for_windows.md`, `exporting_for_android.md`, `exporting_for_web.md`, `exporting_for_visionos.md` |
| `i18n/` | 国际化/本地化 | `internationalizing_games.md`, `localization_using_gettext.md`, `pseudolocalization.md` |
| `inputs/` | 输入处理 | `input_examples.md`, `inputevent.md`, `controllers_gamepads_joysticks.md`, `controller_features.md` |
| `io/` | 文件读写/存档 | `saving_games.md`, `runtime_file_loading_and_saving.md`, `background_loading.md`, `binary_serialization_api.md` |
| `math/` | 数学/向量/矩阵 | `vector_math.md`, `matrices_and_transforms.md`, `interpolation.md`, `random_number_generation.md` |
| `migrating/` | 版本迁移指南 | `upgrading_to_godot_4.7.md`, `upgrading_to_godot_4.6.md`, `upgrading_to_godot_4.5.md` |
| `navigation/` | 导航系统 | `navigation_introduction_3d.md`, `navigation_using_navigationagents.md`, `navigation_using_navigationmeshes.md` |
| `networking/` | 网络/多人 | `high_level_multiplayer.md`, `http_request_class.md`, `websocket.md` |
| `performance/` | 性能优化 | `general_optimization.md`, `cpu_optimization.md`, `gpu_optimization.md`, `thread_safe_apis.md`, `using_servers.md` |
| `physics/` | 物理系统 | `physics_introduction.md`, `kinematic_character_2d.md`, `ragdoll_system.md`, `using_jolt_physics.md` |
| `platform/` | 平台特定 | 含 android/, ios/, linux/, web/ 子目录 |
| `plugins/` | 编辑器插件 | `editor/` 子目录 |
| `rendering/` | 渲染管线 | `renderers.md`, `viewports.md`, `compositor.md`, `multiple_resolutions.md` |
| `scripting/` | 脚本语言 | `gdscript/`, `c_sharp/`, `gdextension/`, `debug/` 等子目录 |
| `shaders/` | 着色器 | `introduction_to_shaders.md`, `compute_shaders.md`, `shader_reference/`, `screen-reading_shaders.md`, `your_first_shader/` |
| `ui/` | UI 系统 | `gui_containers.md`, `gui_skinning.md`, `control_node_gallery.md`, `size_and_anchors.md`, `gui_using_theme_editor.md` |
| `xr/` | XR 开发 | `introducing_xr_tools.md`, `basic_xr_locomotion.md`, `openxr_hand_tracking.md`, `setting_up_xr.md` |
| `troubleshooting.md` | 常见问题排查 | |

---

## 三、入门指南 (getting_started/)

按学习顺序排列。

| 目录 | 说明 |
|------|------|
| `introduction/` | Godot 设计理念、编辑器初览 |
| `step_by_step/` | 节点/场景/脚本/信号 核心概念 |
| `first_2d_game/` | 2D 游戏完整教程 (7 步) |
| `first_3d_game/` | 3D 游戏完整教程 (9 步) |

---

## 四、引擎详解 (engine_details/)

| 目录 | 说明 |
|------|------|
| `architecture/` | 引擎架构概览 |
| `class_reference/` | 类参考说明 |
| `development/` | 引擎开发相关 |
| `editor/` | 编辑器实现细节 |
| `engine_api/` | 引擎内部 API |
| `file_formats/` | 文件格式规范 |

---

## 五、快速检索命令参考

```bash
# 列出所有类名
cd docs/engine-reference/godot/4.7 && ls classes/ | sed 's/class_//' | sed 's/\.md//' | sort

# 按关键词搜索类
ls classes/ | grep -i "关键词"

# 搜索特定 API（在文件内容中）
grep -rn "method_name" classes/
grep -rn "property_name" classes/
grep -rn "signal_name" classes/
grep -rn "enum_name" classes/

# 搜索教程
grep -rn "关键词" tutorials/

# 同时搜索类和教程
grep -rn "关键词" classes/ tutorials/ getting_started/ engine_details/
```

---

> 文档版本: Godot 4.7 · 文件总数: 1079 类 + 27 教程主题 + 4 入门指南 + 6 引擎详解目录
