# KUKA Robot Arm Pick-and-Place Simulation

A CoppeliaSim (formerly V-REP) scene for a KUKA robot-arm pick-and-place project. The repository currently contains the scene file `111.ttt`.

## Requirements

- CoppeliaSim installed on your computer. The exact version used to create this scene is not documented; if it does not open, try a compatible CoppeliaSim/V-REP version.

## Run the scene

1. Download `111.ttt` from this repository, or clone the repository.
2. In CoppeliaSim, choose **File → Open scene** and select `111.ttt`.
3. Press **Start simulation** in the toolbar.
4. Press **Stop simulation** to stop; press **Start simulation** again to replay.

You can inspect the scene hierarchy and any attached scripts in CoppeliaSim. No standalone script files are included in this repository.

## Notes

- This is a simulation scene, not a driver or control interface for a physical KUKA robot.
- The repository does not document the simulator version, robot model variant, or task-specific controls.

## 中文说明

这是一个用于 KUKA 机械臂夹取与放置项目的 CoppeliaSim（原 V-REP）场景，文件为 `111.ttt`。

### 运行方法

1. 下载本仓库中的 `111.ttt`，或克隆整个仓库。
2. 在 CoppeliaSim 中选择 **File → Open scene**，打开 `111.ttt`。
3. 点击工具栏中的 **Start simulation** 开始仿真。
4. 点击 **Stop simulation** 停止；再次点击 **Start simulation** 可重新运行。

可以在 CoppeliaSim 中查看场景层级以及附加的脚本。本仓库不包含独立脚本文件。该项目仅用于仿真，不是连接或控制真实 KUKA 机器人的驱动程序。由于尚未记录创建场景所用的软件版本，如果无法打开，请尝试兼容的 CoppeliaSim/V-REP 版本。