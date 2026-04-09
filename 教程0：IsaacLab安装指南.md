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
   ![alt text](./教程0：IsaacLab安装指南/image.png)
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
   ![alt text](./教程0：IsaacLab安装指南/image-1.png)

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

   ![image-20260205145619602](./教程0：IsaacLab安装指南/image-20260205145619602.png)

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

   ![image-20260205150755714](./教程0：IsaacLab安装指南/image-20260205150755714.png)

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

   ![image-20260304084238349](./教程0：IsaacLab安装指南/image-20260304084238349.png)

5. 点击START运行选中的Isaac App，等待Isaac Sim初始化完成，预计需要5-10分钟。

   ![image-20260304084423715](./教程0：IsaacLab安装指南/image-20260304084423715.png)

6. 如命令行没出现任何报错，即安装成功。

   ![image-20260304084441600](./教程0：IsaacLab安装指南/image-20260304084441600.png)

7. 设置环境变量

   ```bash
   vim ~/.bashrc
   # 文件末尾添加如下内容
   # isaac sim 5_0
   export ISAACSIM_PATH="${HOME}/isaacsim"
   export ISAACSIM_PYTHON_EXE="${ISAACSIM_PATH}/python.sh"
   ```



# 5. 配置Isaac Sim Assets

> 参考：[Setup Tips->Assets](https://docs.isaacsim.omniverse.nvidia.com/5.0.0/installation/install_faq.html#setup-tips)

1. 在Home目录创建isaacsim_assets文件夹。

   ```bash
   mkdir ~/isaacsim_assets
   ```

2. 将Isaac Sim Assets解压到isaacsim_assets文件夹。

   ```bash
   cd path/to/isaac-sim-assets-complete-5.0.0.zip.001
   cat isaac-sim-assets-complete-5.0.0.zip.001 isaac-sim-assets-complete-5.0.0.zip.002 isaac-sim-assets-complete-5.0.0.zip.003 > isaac-sim-assets-complete-5.0.0.zip
   unzip "isaac-sim-assets-complete-5.0.0.zip" -d ~/isaacsim_assets
   ```

3. 编辑isaacsim.exp.base.kit

   ```bash
   cd ~/isaacsim/apps
   vim isaacsim.exp.base.kit
   ```

   将下列内容粘贴到文件中

   ```
   [settings]
   persistent.isaac.asset_root.default = "/home/<username>/isaacsim_assets/Assets/Isaac/5.0"
   
   exts."isaacsim.asset.browser".folders = [
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Robots",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/People",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/IsaacLab",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Props",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Environments",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Materials",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Samples",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Sensors",
   ]
   
   exts."isaacsim.gui.content_browser".folders = [
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Robots",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/People",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/IsaacLab",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Props",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Environments",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Materials",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Samples",
       "/home/<username>/isaacsim_assets/Assets/Isaac/5.0/Isaac/Sensors",
   ]
   ```

   将上面的`<username>`替换为实际的用户名，保存退出即可。

4. 或者使用以下命令运行Isaac Sim使用本地资产。

   ```bash
   ./isaac-sim.sh --/persistent/isaac/asset_root/default="/home/<username>/isaacsim_assets/Assets/Isaac/5.0"
   ```

   `<username>`根据实际情况修改。

5. 在Isaac Sim App的菜单栏选择Window->Browsers->Isaac Sim Assets，即可在Isaac Sim Assets窗口查看到本地资产。

   ![image-20260409112917263](./教程0：IsaacLab安装指南/image-20260409112917263.png)

# 6. 安装Isaac Lab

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

   ![image-20260306170444894](./教程0：IsaacLab安装指南/image-20260306170444894.png)

6. 测试训练

   ```bash
   ./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py --task=Isaac-Velocity-Rough-Anymal-C-v0 --headless
   # 使用--headless 参数时，不显示UI，训练更快。
   ```


# 6 安装ROS2

> 由于系统为Ubuntu24.04，所以只能安装ROS2 Jazzy

参考官网教程安装：[ROS2 Jazzy Ubuntu安装步骤](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html#ubuntu-deb-packages)

# 附：Isaac-Sim网盘下载链接

Isaac-Sim
https://www.alipan.com/s/4yzzuUk14wS
提取码: gs50
点击链接保存，或者复制本段内容，打开「阿里云盘」APP ，无需下载极速在线查看，视频原画倍速播放。

![image-20260408092445754](./教程0：IsaacLab安装指南/image-20260408092445754.png)

