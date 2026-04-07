# IsaacLab安装指南

[TOC]

# 0 准备
- Isaac Lab：release/2.2.0
- Isaac Sim：5.0.0
- NVIDIA Driver version：580.65.06
- 显卡：RTX3090ti
- 内存：32GB
- CPU：i9-13900K
- 系统：Ubuntu 24.04.3

[官方文档：Isaac Sim Requirements](https://docs.isaacsim.omniverse.nvidia.com/5.0.0/installation/requirements.html#isaac-sim-short-requirements)

> PS：下属操作默认在Ubuntu24.04.3系统上操作，Ubuntu24.04安装过程不作介绍。
# 1.准备安装文件
1. 下载NVIDIA驱动580.65.06
   
   [Linux x64 (AMD64/EM64T) Display Driver 580.65.06 | Linux 64-bit](https://uk.download.nvidia.com/XFree86/Linux-x86_64/580.65.06/NVIDIA-Linux-x86_64-580.65.06.run)
2. 打开[Isaac Sim下载链接](https://docs.isaacsim.omniverse.nvidia.com/5.0.0/installation/download.html)，下载Linux版本Isaac Sim独立安装包、Isaac Sim运行环境检查工具和完整资产；
   ![alt text](教程0：IsaacLab安装指南/image.png)
   下载完成后，将有如下文件
   ```shell
   # Isaac Sim 独立安装包
   isaac-sim-standalone-5.0.0-linux-x86_64.zip
   # Isaac Sim 运行环境检查工具
   isaac-sim-comp-check-5.0.0-linux-x86_64.zip
   # Isaac Sim资产包
   isaac-sim-assets-complete-5.0.0.zip.001
   isaac-sim-assets-complete-5.0.0.zip.002
   isaac-sim-assets-complete-5.0.0.zip.003
   ```
3. 下载Isaac Lab
   ```shell
   git clone https://github.com/isaac-sim/IsaacLab.git
   cd IsaacLab
   git checkout release/2.2.0
   ```

# 2.安装显卡驱动
1. 打开终端
    ```shell
    cd /path/to/NVIDIA-Linux-x86_64-580.65.06.run
    chmod +x NVIDIA-Linux-x86_64-580.65.06.run
    sudo ./NVIDIA-Linux-x86_64-580.65.06.run
    ```
2. 根据提示安装即可，安装完成后，输入如下命令检查安装是否成功
   ```shell
   nvidia-smi
   ```
   显示如下内容即安装成功
   ![alt text](教程0：IsaacLab安装指南/image-1.png)

# 3.检查主机是否支持Isaac Sim运行
1. 打开终端

   ```shell
   # 切换到isaac-sim-comp-check-5.0.0-linux-x86_64.zip所在目录
   cd /path/to/isaac-sim-comp-check-5.0.0-linux-x86_64.zip
   # 解压
   unzip -d isaac-sim-comp-check-5.0.0-linux-x86_64 isaac-sim-comp-check-5.0.0-linux-x86_64.zip
   # 切换到解压文件目录
   cd isaac-sim-comp-check-5.0.0-linux-x86_64
   # 运行Isaac Sim 检查工具
   ./omni.isaac.sim.compatibility_check.sh
   ```

   ![image-20260205145619602](/home/tk/Documents/isaac-lab-study-note/教程0：IsaacLab安装指南/image-20260205145619602.png)

   其中绿色（优秀）、浅绿色（良好）、橙色（足够，建议增加）和红色（不足/不支持）。

   [官方文档:Isaac Sim Compatibility Checker](https://docs.isaacsim.omniverse.nvidia.com/5.0.0/installation/install_workstation.html#isaac-sim-compatibility-checker)

2. 如果CPU governor不是Performance，可以通过下述步骤调整（可选）

   打开终端

   ```shell
   sudo apt update
   sudo apt install cpufrequtils
   sudo vim /etc/default/cpufrequtils
   # 在文件中添加下述内容
   GOVERNOR="performance"
   
   # 重启
   /etc/init.d/cpufrequtils restart
   ```

   重新运行检查工具即可看到已修改为Performance。

   ![image-20260205150755714](/home/tk/Documents/isaac-lab-study-note/教程0：IsaacLab安装指南/image-20260205150755714.png)

# 4. 安装Isaac Sim

1. 在home目录创建isaacsim文件夹

   ```bash
   mkdir -p ~/isaacsim
   ```

2. 将isaac-sim-5.0解压到isaacsim文件夹

   ```bash
   cd /path/to/isaac-sim-standalone-5.0.0-linux-x86_64.zip
   unzip isaac-sim-standalone-5.0.0-linux-x86_64.zip -d ~/isaacsim
   ```

3. 切换到isaacsim文件夹，执行如下命令

   ```bash
   cd ~/isaacsim
   ./post_install.sh
   ```

4. 使用如下命令运行Isaac Sim 应用选择器

   ```bash
   ./isaac-sim.selector.sh
   ```

   ![image-20260304084238349](/home/tk/Documents/isaac-lab-study-note/教程0：IsaacLab安装指南/image-20260304084238349.png)

5. 点击START运行选中的Isaac App，等待Isaac Sim初始化完成，预计需要5-10分钟。

   ![image-20260304084423715](/home/tk/Documents/isaac-lab-study-note/教程0：IsaacLab安装指南/image-20260304084423715.png)

6. 如命令行没出现任何报错，即安装成功。

   ![image-20260304084441600](/home/tk/Documents/isaac-lab-study-note/教程0：IsaacLab安装指南/image-20260304084441600.png)

7. 设置环境变量

   ```bash
   vim ~/.bashrc
   # 文件末尾添加如下内容
   # isaac sim 5_0
   export ISAACSIM_PATH="${HOME}/isaacsim"
   export ISAACSIM_PYTHON_EXE="${ISAACSIM_PATH}/python.sh"
   ```



# 5. 安装Isaac Lab

1. 克隆IsaacLab仓库

   ```bash
   cd ~
   git clone https://github.com/isaac-sim/IsaacLab.git
   cd IsaacLab
   git checkout release/2.2.0
   ```

2. 创建与Isaac Sim的软链接

   ```bash
   ln -s ${ISAACSIM_PATH} _isaac_sim
   ```

3. 设置Python环境，如果使用Isaac Sim自带的Python环境，则可以跳过该步骤，建议设置一个单独的Python环境供Isacc Lab使用。

   - [安装Anaconda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html)

   ```bash
   cd IsaacLab
   # Option 1: Default environment name 'env_isaaclab'
   ./isaaclab.sh --conda  # or "./isaaclab.sh -c"
   # Option 2: Custom name
   ./isaaclab.sh --conda my_env  # or "./isaaclab.sh -c my_env"
   ```

4. 安装IsaacLab

   ```bash
   cd IsaacLab
   conda activate env_isaaclab # or "conda activate my_env"
   sudo apt install cmake build-essential
   ./isaaclab.sh --install
   ```

   **由于网络原因，可能一次安装不成功，多执行几次./isaaclab.sh --install命令即可成功安装。**

5. 验证安装是否成功

   ```bash
   python scripts/tutorials/00_sim/create_empty.py
   ```

   如果出现如下窗口，且命令窗口无报错，即安装成功。

   ![image-20260306170444894](/home/tk/Documents/isaac-lab-study-note/教程0：IsaacLab安装指南/image-20260306170444894.png)

6. 测试训练

   ```bash
   ./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py --task=Isaac-Velocity-Rough-Anymal-C-v0 --headless
   # 使用--headless 参数时，不显示UI，训练更快。
   ```


# 6 安装ROS2

> 由于系统为Ubuntu24.04，所以只能安装ROS2 Jazzy

