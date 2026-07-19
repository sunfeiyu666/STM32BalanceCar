# STM32 PID 平衡车

> 基于 STM32F103C8T6 的两轮自平衡小车  
> 从底层驱动开始，逐步实现姿态解算、PID控制、速度环、蓝牙遥控等功能。

---

## 项目简介

本项目是本人在学习 STM32 嵌入式开发过程中完成的综合实践项目。

项目采用 **STM32F103C8T6 + MPU6050 + TB6612 + 编码电机** 实现两轮自平衡小车。

整个项目坚持**模块化开发**，每完成一个功能都会独立测试并上传 GitHub。

---

## 项目演示

### 整车

<p align="center">
<img src="Docs/Images/car.jpg" width="500">
</p>

---

### 平衡效果

<p align="center">
<img src="Docs/Images/balance.gif" width="500">
</p>

---

### OLED调试界面

<p align="center">
<img src="Docs/Images/oled.jpg" width="350">
</p>

---

## 硬件平台

| 模块 | 型号 |
|------|------|
| MCU | STM32F103C8T6 |
| IMU | MPU6050 |
| 电机驱动 | TB6612FNG |
| 电机 | N20编码减速电机 |
| 编码器 | 霍尔编码器 |
| 蓝牙 | HC-05 |
| OLED | SSD1306 |
| 电源 | 7.4V 锂电池 |

---

## 硬件连接图

后续补充原理图

```
STM32
├── I2C1
│    ├── MPU6050
│    └── OLED
│
├── TIM2
│    ├── 左编码器
│    └── 右编码器
│
├── TIM3
│    ├── PWMA
│    └── PWMB
│
└── USART2
      └── HC05
```

---

## 软件架构

```
Application
│
├── main.c
│
├── PID
│      ├── Balance PID
│      ├── Speed PID
│      └── Turn PID
│
├── Filter
│      ├── Complementary Filter
│      └── Angle Calculate
│
├── Motor
│
├── Encoder
│
├── MPU6050
│
├── OLED
│
└── Bluetooth
```

---

## 已完成功能

- [x] GPIO初始化
- [x] PWM驱动
- [x] TB6612电机驱动
- [x] 编码器测速
- [x] USART串口通信
- [x] OLED显示
- [x] MPU6050驱动
- [x] 互补滤波姿态解算

---

## 开发中

- [ ] 直立PD控制
- [ ] 速度PID
- [ ] 转向PID
- [ ] 蓝牙遥控
- [ ] PID在线调参
- [ ] OLED调试菜单

---

## 项目目录

```
Hardware/
│
├── Motor.c
├── Encoder.c
├── MPU6050.c
├── OLED.c
├── Bluetooth.c
├── PID.c
└── Filter.c

User/
│
├── main.c
└── stm32f10x_it.c
```
