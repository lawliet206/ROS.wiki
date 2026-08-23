# ROS 两轮差速自主移动机器人 Wiki

> **ROS Noetic + ESP32 + J1900 + LiDAR 的两轮差速自主移动机器人平台**
> 三机分布式架构：PC（SLAM/导航/视觉）←WiFi→ J1900（雷达/相机采集）←USB→ ESP32（电机 PID/编码器里程计/IMU）

本 Wiki 与仓库主文档同步维护（以 [README.md](https://github.com/lawliet206/ROS/blob/main/README.md) 和 [docs/](https://github.com/lawliet206/ROS/tree/main/docs) 为权威来源）。

## 页面导航

| 页面 | 内容 |
|------|------|
| [System-Architecture](System-Architecture) | 三机系统架构：数据流、TF 树、节点/launch 清单、安全机制 |
| [Setup-Guide](Setup-Guide) | 完整部署手册：环境安装、网络、接线、首次上电、FAQ |
| [Project-Status](Project-Status) | 组件状态矩阵、测试覆盖、已知限制、路线图 |

## 快速链接

- 仓库主页：[github.com/lawliet206/ROS](https://github.com/lawliet206/ROS)（[English](https://github.com/lawliet206/ROS/blob/main/README.en.md) / [简体中文](https://github.com/lawliet206/ROS/blob/main/README.md)）
- 变更记录：[CHANGELOG.md](https://github.com/lawliet206/ROS/blob/main/CHANGELOG.md)
- 贡献指南：[CONTRIBUTING.md](https://github.com/lawliet206/ROS/blob/main/CONTRIBUTING.md)
- 行为准则：[CODE_OF_CONDUCT.md](https://github.com/lawliet206/ROS/blob/main/CODE_OF_CONDUCT.md)
- 安全策略：[SECURITY.md](https://github.com/lawliet206/ROS/blob/main/SECURITY.md)
- 硬件采购清单：[docs/硬件采购清单.md](https://github.com/lawliet206/ROS/blob/main/docs/硬件采购清单.md)
- 最新版本：[Releases](https://github.com/lawliet206/ROS/releases)

## 核心功能一览

- 🗺️ **SLAM 建图**：S9 雷达（AA55 协议逆向）+ gmapping
- 🧭 **自主导航**：AMCL 定位 + move_base + TEB 局部规划
- 🎯 **多点巡航**：一键启动 + YAML 巡航点 + 循环执行
- 🚶 **人体跟随**：视觉定方向 + 雷达定距离，三态融合状态机
- 🔗 **EKF 融合**：robot_localization（编码器里程计 + MPU6050 IMU）
- 🎮 **仿真环境**：Gazebo 空房间 + 差速插件 + 同款导航栈

## 测试与 CI

- 61 例纯逻辑回归测试（无需 ROS/硬件，`tests/conftest.py` 提供替身）
- GitHub Actions 三路验证：静态检查 / 纯 Python 测试 / ROS Noetic 容器 catkin_make + pytest
- 所有 CI 结果均为真实测试结果，见 [Actions](https://github.com/lawliet206/ROS/actions)