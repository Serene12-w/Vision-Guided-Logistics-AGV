<h1 align="center">Gamepad-Controlled Mecanum Logistics Robot</h1>

<p align="center">遥控全向物流搬运车</p>

<p align="center">
  <a href="#简体中文">简体中文</a> |
  <a href="#english">English</a> |
  <a href="#团队-team">团队 / Team</a> |
  <a href="#实物照片-robot-photos">实物照片 / Photos</a>
</p>

## 项目海报 Project Poster

<p align="center">
  <a href="docs/project-poster.pdf">
    <img src="docs/images/project-poster.jpg" alt="项目海报 / Project poster" width="60%">
  </a>
  <br>
  <a href="docs/project-poster.pdf">查看完整海报 PDF / View full poster PDF</a>
</p>

## 简体中文

我们是华南理工大学 2024 级机器人工程专业第六组。2026 年春季，我们为《工程创新训练 III（设计与制造）》的物流搬运比赛做了这辆小车。整车硬件成本约为人民币 2,500 元。

### 车辆设计

我们把底盘、机械臂、料盘和视觉系统做成了四个模块。

- **底盘。** 我们用蓝牙手柄开车，麦克纳姆轮让小车能直接横移。悬挂、配重和辅助万向轮用来改善车轮接地和车身稳定性。
- **机械臂与料盘。** 三自由度机械臂用丝杠升降、用同步带伸缩。环形料盘设有独立的进料口和出料口，最多装 9 件物料，放置时逐件出料。我们用手柄方向键瞄准，再按键分步确认下降和松爪。
- **视觉辅助拾取。** 树莓派 5 用广角相机和 OpenCV 找到物料，通过自定义串口协议把位置偏差发给 ESP32，由 ESP32 调整机械臂的转角和伸出量。图像用 CLAHE 改善对比度，先用霍夫圆检测找圆心，检测不到时用距离变换，再用移动平均平滑坐标。
- **运动控制与供电。** 九台闭环步进电机共用总线，采用位置、速度、电流三环 PID。自研分电板由 24 V 锂电池供电，提供 24 V 和 12 V 两路输出，集成过流保护和总电源急停。

### 比赛规则

- **任务。** 场上有 12 件物料，红、绿、蓝各 4 件。各队从支撑柱上取料，运到本队放置区的同色靶环。
- **赛制。** 比赛允许遥控或全自动参赛。初赛每队单独跑两场，每场 8 分钟，取较高分。1 对 1 淘汰赛打两个 5 分钟半场，中场互换出发区，以两个半场的总分决定胜负。
- **计分。** 从支撑柱夹取并在车载料盘里放稳，每件得 5 分。正确放入同色靶环，从内到外分别得 20、15、10、5 分。因机器人操作掉落一件扣 2 分。

### 项目文件

- [ESP32 固件](Esp32_code/) 用 C++ 编写，采用 Arduino 框架，通过 PlatformIO 构建。固件接收蓝牙手柄输入，控制底盘、机械臂和物料盘。v3.2.2 支持视觉辅助夹取入仓。放置时用手柄手动瞄准并逐步确认，参数仍需实车校准。[版本说明](Esp32_code/version/3.2.2.md)
- [树莓派视觉程序](Pi5_code/main.py) 用 Python 编写，依赖 OpenCV、NumPy 和 pySerial。使用 `--no-serial` 可单独调试相机。
- [SolidWorks 模型](Structure/) 包含整车、底盘、机械臂及物料盘的装配体与零件。[整车装配体](Structure/物流小车_v6.SLDASM)

## English

We're Group 6 from the 2024 Robotics Engineering cohort at South China University of Technology. We built this robot in spring 2026 for the logistics competition in our Engineering Innovation Training III (Design and Manufacturing) course. The whole robot cost about CNY 2,500 in hardware.

### Robot Design

We designed the chassis, arm, tray, and vision system as separate modules.

- **Chassis.** We drive with a Bluetooth gamepad, and the Mecanum wheels let us move sideways. Suspension, counterweights, and auxiliary ball casters help maintain wheel contact and keep the chassis stable.
- **Arm and tray.** Our three-degree-of-freedom arm uses a lead screw for vertical travel and a timing belt for radial travel. The rotary tray holds up to nine items, with separate ports for loading and dispensing. It feeds items out one at a time. We aim with the gamepad's direction buttons and confirm lowering and release one step at a time.
- **Vision-assisted pickup.** A Raspberry Pi 5 processes images from a wide-angle camera with OpenCV and sends position offsets to the ESP32 over a custom serial protocol. The ESP32 uses those offsets to adjust the arm's angle and reach. We use CLAHE for contrast, Hough circle detection to find the item center, and a distance transform as a fallback. A moving average smooths the coordinates.
- **Motion control and power.** Nine closed-loop stepper motors share a bus and use cascaded position, speed, and current PID loops. A custom power distribution PCB runs from a 24 V lithium battery and provides 24 V and 12 V rails with overcurrent protection and a main power emergency stop.

### Competition Rules

- **Task.** The field has 12 items on stands, four each in red, green, and blue. Teams pick them up and deliver them to matching-color rings in their placement zones.
- **Format.** Teams can compete with remote control or fully autonomous operation. Each team gets two solo eight-minute qualifying runs and keeps the higher score. Head-to-head elimination matches have two five-minute halves. Teams switch starting zones at halftime, and the higher combined score wins.
- **Scoring.** Picking an item off its stand and setting it securely in the onboard tray earns 5 points. A correct placement in a matching-color ring earns 20, 15, 10, or 5 points from the center out. Each drop caused by the robot costs 2 points.

### Project Files

- The [ESP32 firmware](Esp32_code/) uses C++ and the Arduino framework and builds with PlatformIO. It reads the Bluetooth gamepad and controls the chassis, arm, and tray. Version 3.2.2 supports vision-assisted pickup and onboard storage. During placement, we aim and confirm each step with the gamepad. The placement settings still need calibration on the robot. [Release notes](Esp32_code/version/3.2.2.md)
- The [Raspberry Pi vision program](Pi5_code/main.py) uses Python, OpenCV, NumPy, and pySerial. Run it with `--no-serial` to test the camera on its own.
- The [SolidWorks models](Structure/) include assemblies and parts for the robot, chassis, arm, and tray. [Full robot assembly](Structure/物流小车_v6.SLDASM)

## 团队 Team

- **Zhiqian Xu（徐至谦）**（组长 / Team Lead）
- Jiasheng Weng（翁嘉盛）
- Jinyang Lu（陆锦阳）
- Rui Zhang（张睿）
- Xinyue Zhang（张欣玥）
- Ke Geng（耿可）

## 许可证 License

[GNU General Public License v3.0](LICENSE)

## 实物照片 Robot Photos

<p align="center">
  <img src="docs/images/robot-on-course.jpg" alt="赛场上的物流车 / Robot on the competition course" width="35%">
  <img src="docs/images/robot-overhead.jpg" alt="机械臂和环形物料盘俯视图 / Overhead view of the arm and rotary tray" width="35%">
</p>
