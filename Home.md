# 系统与硬件条件：
系统要求：Ubuntu 18.04.5

CPU要求： 至少8核处理器 （本次使用cpu为 i7-10700）

GPU要求：推荐使用图灵显卡（本次使用显卡为 RTX2060）

内存要求：16G以上
# 强烈建议使用官方文档，本文指令可作为参考且都是出自官方文档
# 前期准备工作与注意事项
1. 全新安装Ubuntu 18.04.5，安装语言为英文版，安装时选择“下载第三方软件”“安装额外驱动”两个选项，这样系统安装完成后，相应的驱动就都安装好了，无需再费事。

2. 根据步骤，安装docker，参考文档：
https://docs.docker.com/engine/install/ubuntu/
```
$ sudo apt-get update

$ sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

$ sudo apt-key fingerprint 0EBFCD88

$ sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

 $ sudo apt-get update
 $ sudo apt-get install docker-ce docker-ce-cli containerd.io
```
测试代码：$ sudo docker run hello-world

3. 根据步骤，安装NVIDIA Docker，参考文档：
https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker
```
$ distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
   && curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - \
   && curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

$ sudo apt-get update
$ sudo apt-get install -y nvidia-docker2
$ sudo systemctl restart docker
$ sudo docker run --rm --gpus all nvidia/cuda:11.0-base nvidia-smi
```

4. 参照教程，配置docker国内镜像加速
https://yeasy.gitbook.io/docker_practice/install/mirror
# Apollo安装步骤 
apollo安装过程请参照百度Apollo官方github文档。https://github.com/ApolloAuto/apollo
```
使用码云下载方法：
在GitHub上创建了Apollo存储库。通过单击Apollo的Github页面右上角的“ Fork”按钮， 然后按照此处的说明进行操作。
git clone https://gitee.com/ApolloAuto/apollo.git
git remote set-url origin git@github.com:YOUR_GITHUB_USERNAME/apollo.git
git remote add upstream https://github.com/ApolloAuto/apollo.git
git remote -v
git pull --rebase upstream master
```
正式安装Apollo：
```
cd apollo
git checkout master
echo "export APOLLO_ROOT_DIR=$(pwd)" >> ~/.bashrc  && source ~/.bashrc
bash docker/scripts/dev_start.sh
bash docker/scripts/dev_into.sh
./apollo.sh build
```
运行Dreamview
```
./scripts/bootstrap.sh start
离线测试指令：
cd docs/demo_guide/
python3 record_helper.py demo_3.5.record
cyber_recorder play -f docs/demo_guide/demo_3.5.record -l
```
# 重启电脑后进入阿波罗步骤
启动docker服务
```
 systemctl start docker
```
启动apollo容器
```
查看容器
docker ps -a
docker start 容器ID
```
命令行cd到Apollo根目录
```
使用此代码进入Apollo
bash docker/scripts/dev_into.sh
```
# 服务器开启dreamview后,可以在其他终端使用浏览器打开dreamview，网址：服务器IP:8888
# 注意事项
1. 当执行cyber_recorder play -f docs/demo_guide/demo_3.5.record -l命令时出现cyber_recorder ：command not found 时执行source cyber/setup.bash，此代码原连接。 

https://github.com/ApolloAuto/apollo/issues/6764#issuecomment-461277032

2. 显卡驱动使用最新版本，否则报错。
# 本次测试未使用汽车，机器人，摄像头等额外硬件
