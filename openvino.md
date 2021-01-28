# 安装cuda和cudnn：
版本要求：cuda-10.2，cudnn8
## 1.按装cuda-10.2：
（1）下载地址：
https://developer.nvidia.com/cuda-10.2-download-archive?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=runfilelocal

（2）安装：

指令：
```
sudo sh cuda_<version>.run  //在安装界面中取消驱动下载
```
（3）环境配置：
```
sudo vim ~/.bashrc
$ export PATH=/usr/local/cuda-10.1/bin:/usr/local/cuda-10.2/NsightCompute-2019.5.0${PATH:+:${PATH}}
$ export LD_LIBRARY_PATH=/usr/local/cuda-10.2/lib64\
                         ${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
source ~/.bashrc
```
## 2.按装cudnn8：
（1）下载地址：
https://developer.nvidia.com/rdp/cudnn-download

 (2) 配置cudnn：
```
sudo cp cuda/include/* /usr/local/cuda-10.1/include
sudo cp cuda/lib64/libcudnn* /usr/local/cuda-10.1/lib64
sudo chmod a+r /usr/local/cuda-10.1/include/cudnn.h 
sudo chmod a+r /usr/local/cuda-10.1/lib64/libcudnn*
```
 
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
