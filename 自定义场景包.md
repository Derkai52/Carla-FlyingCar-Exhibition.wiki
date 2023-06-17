* 注意：以下所有操作，记得多按Ctrl + S 保存，或点击编译按钮

## 导入资源文件
1、在已发布的 [releases](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/releases) 版本中寻找合适的版本并下载其中的 `Assets_Content.zip` 并解压

- 注意：资源文件一共包含两个文件夹，其中 `Rotationcycle` 是有旋翼桨叶旋转动画的飞行汽车，`Spread` 是带旋翼展开动画的飞行汽车。上述文件已在 UE4.62 版本中编辑好，可以直接进行导入。

2、复制 `Rotationcycle` 文件夹和 `Spread` 文件夹至 `carla/Unreal/CarlaUE4/Content` 目录下以正确加载资源文件。

导入成功后如下图所示，在UE编辑器中内容浏览器下可以看到上述文件夹和对应资源文件：

![导入资源文件夹.png]()

2、为飞行汽车添加蓝图和参数，参考 [Wiki](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/wiki)

其中材质渲染及动画部分本示例默认提供，也可以使用Blend或UE自行实现。
除本示例外，可参考官方文档[导入自定义车辆](https://carla.readthedocs.io/en/latest/tuto_A_add_vehicle/#bind-and-model-the-vehicle) 
