<h1 align="center">Vision-Guided Logistics AGV</h1>

<p align="center">视觉引导智能物流搬运车</p>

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

华南理工大学 2026 年春季《工程创新训练 III（设计与制造）》物流车比赛项目，由 2024 级机器人工程专业第六组设计和制作。小车用视觉定位物料，靠全向底盘和机械臂完成夹取与搬运，并在车上暂存物料。底盘、机械臂、物料盘和视觉系统采用模块化设计，海报记录的整车硬件成本约为人民币 2,500 元。

### 技术设计

- **全向底盘。** 麦克纳姆轮配合悬挂、配重和辅助万向轮，改善车轮接地与车身稳定性。
- **抓取与存储。** 自研三自由度机械臂使用 Z 轴丝杠和径向同步带。环形物料盘设有独立的进料口与出料口，最多可存放 9 件物料。
- **视觉识别。** 树莓派 5 与广角相机运行两条 OpenCV 检测流程。物料检测使用 CLAHE、霍夫圆检测、距离变换和移动平均滤波。放置靶标检测使用形态学梯度、同心圆聚类和环形 HSV 采样。
- **运动控制与供电。** ESP32 通过自定义串口协议与树莓派交换指令和坐标偏差。九台闭环步进电机共用总线，采用位置、速度、电流三环 PID。自研分电板由 24 V 锂电池供电，提供 24 V 和 12 V 两路输出，集成过流保护和总电源急停。

### 项目文件

- [ESP32 固件](Esp32_code/) · C++、Arduino 与 PlatformIO，控制底盘、机械臂和物料盘，支持蓝牙手柄输入。v3.2.2 支持视觉辅助夹取入仓，放置由手柄逐步确认并手动瞄准，放置参数仍需实车校准。[版本说明](Esp32_code/version/3.2.2.md)
- [树莓派视觉程序](Pi5_code/main.py) · Python、OpenCV、NumPy 与 pySerial。使用 `--no-serial` 可单独调试相机。
- [SolidWorks 模型](Structure/) · 整车、底盘、机械臂及物料盘装配体与零件。[整车装配体](Structure/物流小车_v6.SLDASM)

## English

Group 6 of the 2024 Robotics Engineering cohort at South China University of Technology designed and built this AGV for the Spring 2026 Engineering Innovation Training III (Design and Manufacturing) logistics robot competition. It locates items with computer vision, picks them with a robotic arm, and transports them in an onboard tray. The chassis, arm, tray, and vision system are modular. The project poster reports a total hardware cost of approximately CNY 2,500.

### Technical Design

- **Omnidirectional chassis.** Mecanum wheels, suspension, counterweights, and auxiliary ball casters help maintain wheel contact and improve stability.
- **Picking and storage.** The custom three-degree-of-freedom arm uses a lead screw for vertical travel and a timing belt for radial travel. The ring-shaped tray has a dedicated inlet and outlet and holds up to nine items.
- **Vision.** A Raspberry Pi 5 and wide-angle camera run two OpenCV detection pipelines. Item detection uses CLAHE, Hough circle detection, distance transforms, and moving-average filtering. Placement-target detection uses morphological gradients, concentric-circle clustering, and ring-shaped HSV sampling.
- **Motion control and power.** An ESP32 exchanges commands and position offsets with the Raspberry Pi over a custom serial protocol. Nine closed-loop stepper motors share a bus and use cascaded position, speed, and current PID loops. A custom power distribution PCB runs from a 24 V lithium battery and provides 24 V and 12 V rails with overcurrent protection and a main power emergency stop.

### Project Files

- [ESP32 firmware](Esp32_code/) · C++, Arduino, and PlatformIO for chassis, arm, and tray control with Bluetooth gamepad input. Firmware v3.2.2 supports vision-guided picking and storage. Placement uses step-by-step gamepad confirmation and manual aiming. Placement settings still need calibration on the robot. [Release notes](Esp32_code/version/3.2.2.md)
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
