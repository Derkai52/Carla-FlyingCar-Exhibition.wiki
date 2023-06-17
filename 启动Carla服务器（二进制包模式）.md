1、在已发布的 [releases](https://github.com/Derkai52/Carla-FlyingCar-Exhibition/releases) 中寻找合适的版本并下载

2、按照releases包文档提示,合并压缩包并解压：
```shell
# 合并压缩包
cat flyingcar-v0.1-beta.tar.gz.0* > flyingcar-v0.1-beta.tar.gz

# 解压
tar -xvzf flyingcar-v0.1-beta.tar.gz
```

3、启动Carla服务器
```shell
# 进入解压后的文件夹下，执行
./CarlaUE4.sh
```