# 视觉引导智能物流搬运车 | Vision-Guided Logistics AGV

[简体中文](#简体中文) · [English](#english)

<p align="center">
  <img src="1.jpg" alt="物流搬运车实物照片一 / Robot prototype photo 1" width="48%">
  <img src="2.jpg" alt="物流搬运车实物照片二 / Robot prototype photo 2" width="48%">
</p>

## 简体中文

这是华南理工大学 2026 年春季《工程创新训练 III（设计与制造）》物流车比赛项目，由 2024 级机器人工程专业第六组设计和制作。小车将全向移动、视觉识别、夹取和车载物料存取集成在同一平台上。底盘、机械臂、物料盘和视觉系统采用模块化设计，海报记录的整车硬件成本约为人民币 2,500 元。

### 系统设计

- **底盘**采用麦克纳姆轮实现全向移动，并通过悬挂、配重和辅助万向轮改善各轮接地与车身稳定性。
- **抓取与存储**采用自研三自由度机械臂，Z 轴由丝杠驱动，径向轴由同步带驱动。单一进料口、单一出料口的环形物料盘最多可存放 9 件物料。
- **视觉**由树莓派 5 搭配广角相机运行 OpenCV。物料检测结合 CLAHE、霍夫圆检测、距离变换和移动平均滤波。放置靶标检测使用形态学梯度、同心圆聚类和环形 HSV 采样。
- **电控**由 ESP32 协调底盘、机械臂和物料盘，经自定义串口协议与树莓派交换指令和坐标偏差。九台闭环步进电机共用一条总线，采用位置、速度、电流三环 PID。自研分电板由 24 V 锂电池供电，提供 24 V 和 12 V 两路输出，并集成过流保护和总电源急停。

### 仓库内容

- [ESP32 固件](Esp32_code/) 使用 C++、Arduino 和 PlatformIO，包含底盘控制、蓝牙手柄输入和任务调度。当前版本支持视觉对准后夹取入仓，出仓放置由手柄逐步确认并手动瞄准。放置参数仍需实车校准。详见 [v3.2.2 更新记录](Esp32_code/version/3.2.2.md)。
- [树莓派视觉程序](Pi5_code/main.py) 使用 Python、OpenCV 和 NumPy 检测物料与靶标，通过 pySerial 与 ESP32 通信，支持 `--no-serial` 相机调试模式。
- [SolidWorks 机械设计](Structure/) 包含整车、底盘、机械臂及物料盘装配体和零件，可从 `Structure/物流小车_v6.SLDASM` 打开整车装配体。

## English

This smart logistics AGV was designed and built by Group 6 of the 2024 Robotics Engineering cohort at South China University of Technology for the Spring 2026 Engineering Innovation Training III (Design and Manufacturing) logistics robot competition. The robot integrates omnidirectional motion, computer vision, gripping, and onboard material storage. The chassis, arm, tray, and vision system are modular. The project poster reports a total hardware cost of approximately CNY 2,500.

### System Design

- **Chassis.** Mecanum wheels provide omnidirectional movement. Suspension, counterweights, and auxiliary ball casters help maintain wheel contact and improve stability.
- **Picking and storage.** The custom three-degree-of-freedom arm uses a lead screw for vertical travel and a timing belt for radial travel. A ring-shaped tray with one inlet and one outlet stores up to nine items.
- **Vision.** A Raspberry Pi 5 and wide-angle camera run two OpenCV detection pipelines. Item detection combines CLAHE, Hough circle detection, distance transforms, and moving-average filtering. Placement-target detection uses morphological gradients, concentric-circle clustering, and ring-shaped HSV sampling.
- **Electronics and control.** An ESP32 coordinates the chassis, arm, and tray and exchanges commands and position offsets with the Raspberry Pi over a custom serial protocol. Nine closed-loop stepper motors share a bus and use cascaded position, speed, and current PID loops. The custom power distribution PCB takes power from a 24 V lithium battery, provides 24 V and 12 V rails, and integrates overcurrent protection and a main power emergency stop.

### Repository Contents

- [ESP32 firmware](Esp32_code/) uses C++, Arduino, and PlatformIO for chassis control, Bluetooth gamepad input, and task coordination. The current firmware uses vision to align and pick items for storage. Retrieval and placement require step-by-step gamepad confirmation and manual aiming. Placement settings still need calibration on the robot. See the [v3.2.2 release notes](Esp32_code/version/3.2.2.md).
- [Raspberry Pi vision program](Pi5_code/main.py) uses Python, OpenCV, and NumPy to detect items and placement targets, and pySerial to communicate with the ESP32. The `--no-serial` flag enables camera testing without the ESP32 connection.
- [SolidWorks mechanical design](Structure/) includes the full robot, chassis, arm, and tray assemblies and parts. Open `Structure/物流小车_v6.SLDASM` for the full assembly.

## 项目海报 | Project Poster

[查看公开版 PDF / View public PDF](Poster-public.pdf)

![项目海报，含视觉流程、分电板和机械装配图 / Project poster showing the vision pipeline, power distribution PCB, and mechanical assemblies](Poster-public-preview.jpg)

## 许可证 | License

本项目采用 GNU GPL v3.0 许可证。This project is licensed under the GNU GPL v3.0. [LICENSE](LICENSE)
