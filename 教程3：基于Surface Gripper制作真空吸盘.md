# 教程3：基于Surface Gripper制作真空吸盘

[TOC]

# 1 构建真空吸盘模型

1. 打开Isaac Sim

   ```bash
   cd path/to/isaacsim
   ./isaac-sim.sh
   ```

   ![image-20260509104124097](./教程3：基于Surface Gripper制作真空吸盘/image-20260509104124097.png)

2. 在Stage中选中World，右键选择Clear Default Prim，将World取消默认Prim

   ![image-20260509104430804](./教程3：基于Surface Gripper制作真空吸盘/image-20260509104430804.png)

3. 在Stage中创建一个Xform。

   ![image-20260509104619559](./教程3：基于Surface Gripper制作真空吸盘/image-20260509104619559.png)

4. 选中Xform，右键选择Set as Default Prim，将Xform设置为Default Prim。

   ![image-20260509104742907](./教程3：基于Surface Gripper制作真空吸盘/image-20260509104742907.png)

5. 给Xform添加刚体和碰撞属性。

   ![image-20260509105327533](./教程3：基于Surface Gripper制作真空吸盘/image-20260509105327533.png)

6. 选中Xform，右键Create->Mesh->Cylinder，创建两个圆柱体，分别命名为Mount和Tube。

   ![image-20260509105905688](./教程3：基于Surface Gripper制作真空吸盘/image-20260509105905688.png)

7. 按照如下参数设置Mount和Tube的变换参数

   | Mesh名称 | Translate | Orientation | Scale          |
   | -------- | --------- | ----------- | -------------- |
   | Mount    | 0,0,0.005 | 0,0,0       | 0.07,0.07,0.01 |
   | Tube     | 0,0,0.06  | 0,0,0       | 0.01,0.01,0.1  |

   ![image-20260509110706857](./教程3：基于Surface Gripper制作真空吸盘/image-20260509110706857.png)

8. 选中Xform，右键Create->Mesh->Cube，创建一个立方体，命名为Tip，并修改变换参数如下

   ![image-20260509110929216](./教程3：基于Surface Gripper制作真空吸盘/image-20260509110929216.png)

9. 至此真空吸盘模型搭建完成。

# 2 添加D6关节和驱动器

1. 选中Xform，Create->Xform，创建一个Xform，命名为Suction_Cup，将坐标系移动到Tip表面。

   ![image-20260509111508597](./教程3：基于Surface Gripper制作真空吸盘/image-20260509111508597.png)

2. 选中Suction_Cup，右键Create->Physics->Joint->D6 Joint，创建一个D6关节，并重命名为suction_cup_joint。

   ![image-20260509111949753](./教程3：基于Surface Gripper制作真空吸盘/image-20260509111949753.png)

3. 选中suction_cup_joint，将Body0设置为/Xform/Suction_Cup，取消Body1

   ![image-20260511113249720](./教程3：基于Surface Gripper制作真空吸盘/image-20260511113249720.png)

4. 修改suction_cup_joint的Limit属性

   | 属性               | Low Limit | Hight Limit |
   | ------------------ | --------- | ----------- |
   | X Axis Rotation    | -5.0      | 5.0         |
   | Y Axis Rotation    | -5.0      | 5.0         |
   | Z Axis Rotation    | -1.0      | 1.0         |
   | X Axis Translation | 0         | 0           |
   | Y Axis Translation | 0         | 0           |
   | Z Axis Translation | 0         | 0.01        |

   ![image-20260509114643349](./教程3：基于Surface Gripper制作真空吸盘/image-20260509114643349.png)

5. 选中suction_cup_joint，右键添加如下驱动器。

   ![image-20260509113718720](./教程3：基于Surface Gripper制作真空吸盘/image-20260509113718720.png)

6. 修改驱动器参数如下

   | 驱动器             | Damping | Stiffness |
   | ------------------ | ------- | --------- |
   | X Axis Rotation    | 100     | 1000      |
   | Y Axis Rotation    | 100     | 1000      |
   | Z Axis Rotation    | 100     | 1000      |
   | Z Axis Translation | 100     | 1000      |

7. 选中Xform，右键Create->Isaac->Robots->Surface Gripper，添加Isaac Sim内置的表面吸附器Surface Gripper到真空吸盘模型。

   ![image-20260509115000059](./教程3：基于Surface Gripper制作真空吸盘/image-20260509115000059.png)

8. 选中Surface Gripper，设置属性如下

   ![image-20260509115400632](./教程3：基于Surface Gripper制作真空吸盘/image-20260509115400632.png)

9. 支持真空吸盘模型关节和驱动器添加完成。

# 3 为真空吸盘模型添加质量

1. 选中Xform，添加Mass属性。

   ![image-20260509115652376](./教程3：基于Surface Gripper制作真空吸盘/image-20260509115652376.png)

2. 设置Mass属性如下，质量Mass可根据实际情况调整，此处设置为1.5Kg。

   ![image-20260509115959216](./教程3：基于Surface Gripper制作真空吸盘/image-20260509115959216.png)

3. 至此正空吸盘模型已可以使用，点击保存即可在别的Stage中导入使用。

# 4 为真空吸盘配置表面材质（可选）

1. 选中Xform，右键Create->Scope，创建一个Scope，命名为Looks。

   ![image-20260509142440904](./教程3：基于Surface Gripper制作真空吸盘/image-20260509142440904.png)

2. 选中Looks，右键Create->Material->USD Preview Surface，创建3个USD表面材质，分别命名为Mount_Surface、Tube_Surface和Tip_Surface。

   ![image-20260509142902657](./教程3：基于Surface Gripper制作真空吸盘/image-20260509142902657.png)

3. 根据个人喜好，给每一个材质的Material and Shader->Displacement,Surface->DiffuseColor设置颜色。

   ![image-20260509143237270](./教程3：基于Surface Gripper制作真空吸盘/image-20260509143237270.png)

4. 分别给Mount、Tube和Tip三个Mesh设置对应的材质。

   ![image-20260509143423373](./教程3：基于Surface Gripper制作真空吸盘/image-20260509143423373.png)

5. 至此真空吸盘制作完成。

   ![image-20260511154122925](./教程3：基于Surface Gripper制作真空吸盘/image-20260511154122925.png)

# 修正

**需将Surface Gripper拖动到Xform节点下，前面漏掉了这一步。或者点击Xform右键创建Surface Gripper也可。**

# 参考

- [Surface Gripper Extension](https://docs.isaacsim.omniverse.nvidia.com/5.0.0/robot_simulation/ext_isaacsim_robot_surface_gripper.html#surface-gripper-extension)