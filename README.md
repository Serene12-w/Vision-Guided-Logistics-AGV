<h1 align="center">Gamepad-Controlled Mecanum Logistics Robot</h1>

<p align="center">遥控全向物流搬运车</p>

<p align="center">
  <a href="#简体中文">简体中文</a> ·
  <a href="#english">English</a> ·
  <a href="#团队-team">团队 / Team</a> ·
  <a href="#项目海报-project-poster">海报 / Poster</a>
</p>

<p align="center">
  <img src="docs/images/robot-on-course.jpg" alt="赛场上的物流车 / Robot on the competition course" width="35%">
  <img src="docs/images/robot-overhead.jpg" alt="机械臂和环形物料盘俯视图 / Overhead view of the arm and rotary tray" width="35%">
</p>

## 简体中文

我们是华南理工大学 2024 级机器人工程专业第六组。2026 年春季，我们在《工程创新训练 III（设计与制造）》课上做了这辆小车，带它参加了物流搬运比赛。

比赛时，我们用蓝牙手柄把小车开到物料旁边，夹取前用相机帮忙对准。夹起来的物料先放在车上的料盘里。到了放置区，我们再用手柄瞄准同色靶环，一步步把物料放好。底盘、机械臂、料盘和视觉系统都做成了独立模块。整车硬件成本约为人民币 2,500 元。

### 比赛规则简述

《智能物流搬运比赛规则与评分标准》允许选手使用独立遥控器操作机器人，也允许全自动参赛。

- **任务。** 从支撑柱上拾取物料，运到本队放置区的同色靶环。场上共有 12 件物料，红、绿、蓝各 4 件。
- **赛制。** 初赛每队独立进行两次 8 分钟的比赛，取较高分。1 对 1 淘汰赛分为两个 5 分钟半场，下半场交换出发区，以总分决定胜负。
- **计分。** 从支撑柱拾取并稳定放入车载物料盘，每件得 5 分。正确放置到同色靶环，从内环到外环依次得 20、15、10、5 分。因机器人操作掉落的物料每件扣 2 分。

### 技术设计

- **全向底盘。** 麦克纳姆轮配合悬挂、配重和辅助万向轮，改善车轮接地与车身稳定性。
- **抓取与存储。** 自研三自由度机械臂使用 Z 轴丝杠和径向同步带。环形物料盘设有独立的进料口与出料口，最多可存放 9 件物料。
- **视觉辅助拾取。** 树莓派 5 与广角相机通过 OpenCV 估计物料位置，辅助夹爪对准。物料检测使用 CLAHE、霍夫圆检测、距离变换和移动平均滤波。
- **运动控制与供电。** ESP32 通过自定义串口协议与树莓派交换指令和坐标偏差。九台闭环步进电机共用总线，采用位置、速度、电流三环 PID。自研分电板由 24 V 锂电池供电，提供 24 V 和 12 V 两路输出，集成过流保护和总电源急停。

### 项目文件

- [ESP32 固件](Esp32_code/) · C++、Arduino 与 PlatformIO，控制底盘、机械臂和物料盘，支持蓝牙手柄输入。v3.2.2 支持视觉辅助夹取入仓，放置由手柄逐步确认并手动瞄准，放置参数仍需实车校准。[版本说明](Esp32_code/version/3.2.2.md)
- [树莓派视觉程序](Pi5_code/main.py) · Python、OpenCV、NumPy 与 pySerial。使用 `--no-serial` 可单独调试相机。
- [SolidWorks 模型](Structure/) · 整车、底盘、机械臂及物料盘装配体与零件。[整车装配体](Structure/物流小车_v6.SLDASM)

## English

We're Group 6 from the 2024 Robotics Engineering cohort at South China University of Technology. We built this robot in spring 2026 for the logistics competition in our Engineering Innovation Training III (Design and Manufacturing) course.

On the course, we drive up to an item with a Bluetooth gamepad. The camera helps us line up the gripper for pickup. We carry the items in the onboard tray, then use the gamepad to aim at the matching ring and place each item one step at a time. We built the chassis, arm, tray, and vision system as separate modules. The whole robot cost about CNY 2,500 in hardware.

### Competition Rules at a Glance

The competition rules allow teams to operate their robots with a separate remote controller or run them fully autonomously.

- **Task.** Pick items off their stands and deliver them to matching-color rings in the team's placement zone. The course has 12 items, four each in red, green, and blue.
- **Format.** Each team gets two solo eight-minute qualifying runs and keeps the higher score. Head-to-head elimination matches have two five-minute halves. Teams swap starting zones at halftime, and the higher combined score wins.
- **Scoring.** Picking an item off its stand and depositing it securely in the onboard tray earns 5 points. Correct placement in a matching-color ring earns 20, 15, 10, or 5 points from the innermost to the outermost ring. Drops caused by the robot cost 2 points per item.

### Technical Design

- **Omnidirectional chassis.** Mecanum wheels, suspension, counterweights, and auxiliary ball casters help maintain wheel contact and improve stability.
- **Picking and storage.** The custom three-degree-of-freedom arm uses a lead screw for vertical travel and a timing belt for radial travel. The ring-shaped tray has a dedicated inlet and outlet and holds up to nine items.
- **Vision-assisted pickup.** A Raspberry Pi 5 and a wide-angle camera use OpenCV to estimate item positions and help align the gripper. Item detection uses CLAHE, Hough circle detection, distance transforms, and moving-average filtering.
- **Motion control and power.** An ESP32 exchanges commands and position offsets with the Raspberry Pi over a custom serial protocol. Nine closed-loop stepper motors share a bus and use cascaded position, speed, and current PID loops. A custom power distribution PCB runs from a 24 V lithium battery and provides 24 V and 12 V rails with overcurrent protection and a main power emergency stop.

### Project Files

- [ESP32 firmware](Esp32_code/) · C++, Arduino, and PlatformIO for chassis, arm, and tray control with Bluetooth gamepad input. Firmware v3.2.2 supports vision-assisted pickup and onboard storage. Placement uses step-by-step gamepad confirmation and manual aiming. Placement settings still need calibration on the robot. [Release notes](Esp32_code/version/3.2.2.md)
- [Raspberry Pi vision program](Pi5_code/main.py) · Python, OpenCV, NumPy, and pySerial. Use `--no-serial` to test the camera separately.
- [SolidWorks models](Structure/) · Full robot, chassis, arm, and tray assemblies and parts. [Full robot assembly](Structure/物流小车_v6.SLDASM)

## 团队 Team

- **Zhiqian Xu（徐至谦）** · **组长 / Team Lead**
- 翁嘉盛
- 陆锦阳
- 张睿
- 张欣玥
- 耿可

## 项目海报 Project Poster

[查看 PDF / View PDF](docs/project-poster.pdf)

<details>
<summary>展开海报预览 / Show poster preview</summary>

![项目海报 / Project poster](docs/images/project-poster.jpg)

</details>

## 许可证 License

[GNU General Public License v3.0](LICENSE)
