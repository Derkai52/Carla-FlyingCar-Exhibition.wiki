本示例默认提供飞行汽车载具的材质渲染及动画部分，也可以使用Blend或UE自行实现。
除本示例外，可参考官方文档[导入自定义车辆](https://carla.readthedocs.io/en/latest/tuto_A_add_vehicle/#bind-and-model-the-vehicle) 

* 注意：以下所有操作，记得多按Ctrl + S 保存，或点击编译按钮

## 1、导入资源文件
1、在已发布的 [releases](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/releases) 版本中寻找合适的版本并下载其中的 `Assets_Content.zip` 并解压

- 注意：资源文件一共包含两个文件夹，其中 `Rotationcycle` 是有旋翼桨叶旋转动画的飞行汽车，`Spread` 是带旋翼展开动画的飞行汽车。上述文件已在 UE4.62 版本中编辑好，可以直接进行导入。

2、复制 `Rotationcycle` 文件夹和 `Spread` 文件夹至 `carla/Unreal/CarlaUE4/Content` 目录下以正确加载资源文件。

导入成功后如下图所示，在UE编辑器中内容浏览器下可以看到上述文件夹和对应资源文件：

![导入资源文件夹.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/0.png)

## 2、生成骨骼碰撞形体
![生成骨骼碰撞形体.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/1.png)
![删除多余骨骼碰撞形体.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/2.png)
![设置轮子形体属性.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/3.png)
![设置车辆形体属性.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/4.png)

## 3、创建动画蓝图
![创建动画蓝图.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/5.png)
![创建动画蓝图.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/6.png)
![重命名动画蓝图.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/7.png)
![从其他车辆复制蓝图组件.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/8.png)
![粘贴蓝图组件.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/9.png)

## 4、创建静态网格体及碰撞
![创建静态网格体.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/10.png)
![重命名静态网格体.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/11.png)

## 5、添加车辆蓝图
![添加车辆蓝图.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/12.png)
![添加车辆蓝图.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/13.png)
![添加车辆蓝图.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/14.png)

## 6、添加车轮蓝图
![添加车辆蓝图.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/15.png)
![设置前轮属性.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/16.png)
![设置后轮属性.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/17.png)

## 7、设置车辆属性
![设置车辆属性.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/18.png)
![设置车辆属性.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/19.png)
![设置车辆属性.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/20.png)

## 8、添加调用接口
![设置车辆属性.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/21.png)
![设置车辆属性.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/22.png)

## 启动Carla服务器
点击 `运行` 按钮，稍等片刻即可运行
![设置车辆属性.png](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/blob/main/doc_images/ue_run.png)
