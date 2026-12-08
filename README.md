<h1 align="center">Gamepad-Controlled Mecanum Logistics Robot</h1>

<p align="center">遥控全向物流搬运车</p>

<p align="center">
  <a href="#简体中文">简体中文</a> ·
  <a href="#english">English</a> ·
  <a href="#团队-team">团队 / Team</a> ·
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

我们是华南理工大学 2024 级机器人工程专业第六组。2026 年春季，我们为《工程创新训练 III（设计与制造）》的物流搬运比赛做了这辆小车。赛场上有 12 件物料，红、绿、蓝各 4 件。我们要把它们从支撑柱搬到本队放置区的同色靶环。

我们用蓝牙手柄开车，麦克纳姆轮让小车能直接横移到支撑柱旁。拾取时，树莓派 5 从相机画面算出物料的位置偏差，ESP32 据此调整三自由度机械臂的转角和伸出量。物料夹起来后要在车上的料盘里放稳，才算拾取得分，每件 5 分。我们的环形料盘最多装 9 件，可以带着多件物料一起回放置区。

到了放置区，料盘把物料逐件送到出料口。我们用手柄方向键微调夹爪的位置，对准靶环后分步确认下降和松爪。同色靶环从内到外分别得 20、15、10、5 分，因机器人操作掉落一件扣 2 分。整车硬件成本约为人民币 2,500 元。

### 技术设计

我们把底盘、机械臂、料盘和视觉系统做成了四个模块。

- **底盘。** 悬挂、配重和辅助万向轮用来改善车轮接地和车身稳定性。
- **机械臂与料盘。** Z 轴用丝杠升降，径向用同步带驱动。料盘把进料口和出料口分开。
- **视觉辅助拾取。** 广角相机配合 OpenCV 做物料检测，用 CLAHE 改善对比度，以霍夫圆检测找圆心，检测不到时用距离变换，再用移动平均平滑坐标。
- **运动控制与供电。** ESP32 通过自定义串口协议与树莓派交换指令和坐标偏差。九台闭环步进电机共用总线，采用位置、速度、电流三环 PID。自研分电板由 24 V 锂电池供电，提供 24 V 和 12 V 两路输出，集成过流保护和总电源急停。

### 赛制

比赛允许遥控或全自动参赛。初赛每队单独跑两场，每场 8 分钟，取较高分。1 对 1 淘汰赛打两个 5 分钟半场，中场互换出发区，以两个半场的总分决定胜负。

### 项目文件

- [ESP32 固件](Esp32_code/) · C++、Arduino 与 PlatformIO，控制底盘、机械臂和物料盘，支持蓝牙手柄输入。v3.2.2 支持视觉辅助夹取入仓，放置由手柄逐步确认并手动瞄准，放置参数仍需实车校准。[版本说明](Esp32_code/version/3.2.2.md)
- [树莓派视觉程序](Pi5_code/main.py) · Python、OpenCV、NumPy 与 pySerial。使用 `--no-serial` 可单独调试相机。
- [SolidWorks 模型](Structure/) · 整车、底盘、机械臂及物料盘装配体与零件。[整车装配体](Structure/物流小车_v6.SLDASM)

## English

We're Group 6 from the 2024 Robotics Engineering cohort at South China University of Technology. We built this robot in spring 2026 for the logistics competition in our Engineering Innovation Training III (Design and Manufacturing) course. The field has 12 items on stands, four each in red, green, and blue. Our job is to move them into matching-color rings in our placement zone.

We drive with a Bluetooth gamepad, and the Mecanum wheels let us slide sideways up to a stand. During pickup, the Raspberry Pi 5 calculates the item's position offset from the camera image. The ESP32 uses that offset to adjust the angle and reach of our three-degree-of-freedom arm. A pickup earns 5 points once the item is sitting securely in the onboard tray. Our rotary tray holds up to nine items, so we can take several back in one trip.

At the placement zone, the tray feeds items out one at a time. We use the direction buttons on the gamepad to line up the gripper over a ring, then confirm lowering and release one step at a time. The matching-color rings are worth 20, 15, 10, or 5 points from the center out. Each drop caused by the robot costs 2 points. The whole robot cost about CNY 2,500 in hardware.

### Technical Design

We designed the chassis, arm, tray, and vision system as separate modules.

- **Chassis.** Suspension, counterweights, and auxiliary ball casters help maintain wheel contact and improve stability.
- **Arm and tray.** A lead screw drives vertical travel and a timing belt drives radial travel. The tray has separate ports for loading and dispensing.
- **Vision-assisted pickup.** A wide-angle camera feeds OpenCV. We use CLAHE for contrast, Hough circle detection to find the item center, and a distance transform as a fallback. A moving average smooths the coordinates.
- **Motion control and power.** An ESP32 exchanges commands and position offsets with the Raspberry Pi over a custom serial protocol. Nine closed-loop stepper motors share a bus and use cascaded position, speed, and current PID loops. A custom power distribution PCB runs from a 24 V lithium battery and provides 24 V and 12 V rails with overcurrent protection and a main power emergency stop.

### Match Format

Teams can enter with remote control or fully autonomous operation. Each team gets two solo eight-minute qualifying runs and keeps the higher score. Head-to-head elimination matches have two five-minute halves. Teams switch starting zones at halftime, and the higher combined score wins.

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

## 许可证 License

[GNU General Public License v3.0](LICENSE)

## 实物照片 Robot Photos

<p align="center">
  <img src="docs/images/robot-on-course.jpg" alt="赛场上的物流车 / Robot on the competition course" width="35%">
  <img src="docs/images/robot-overhead.jpg" alt="机械臂和环形物料盘俯视图 / Overhead view of the arm and rotary tray" width="35%">
</p>
