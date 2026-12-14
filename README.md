<div align="center">

![header](https://capsule-render.vercel.app/api?type=venom&color=A6DAF4&height=300&section=header&text=Welcome%&fontColor=FFFFFF&fontSize=90&)
  
# 이태민 | Robotics SW · SLAM

SLAM 개발자를 목표로 로봇의 위치 추정을 공부하고 있습니다.
STM32 펌웨어부터 ROS 2까지 실물 로봇을 만들어 봤고, 지금은 Visual Odometry를 직접 구현하고 있습니다.



## Projects

### 단안 Visual Odometry 직접 구현 `시작 단계`
EuRoC 데이터셋, C++
- 목표: 특징점 추적, 2-view 초기화, PnP를 구현하고 ATE와 처리 시간 측정

### [단안 카메라 + IMU 자율주행 로봇](https://github.com/10-min/mono_imu_autonomous_robot) `보류 (VO 구현 후 재개)`
Raspberry Pi 5 + STM32F103, ROS 2 Jazzy
- Pi 5에서 ORB-SLAM3(단안+IMU) 평가: EuRoC V1_01 3회, 처리 시간 평균 32ms, ATE RMSE 3.7~4.0cm (SE3)
- Camera Module 3 640×480 30Hz, 5분간 프레임 누락 0

### [Autobot: ROS 2 실내 자율주행 로봇](https://github.com/10-min/autobot)
2D LiDAR, IMU, wheel odometry, Nav2. 기구, 하드웨어, 소프트웨어 직접 제작 · [데모 영상](https://youtu.be/d7foac82g7I)

### [Tangerbot: 감귤 운송 로봇](https://github.com/10-min/ros2-tangerbot) `팀 프로젝트`
담당: ArUco 기반 로봇 위치 추정, 경로 생성, 자율주행/장애물 회피, ROS 2 통신 설계, User GUI

## Skills
- **Language**: C++, Python, C
- **Robotics**: ROS 2, Nav2, Gazebo, OpenCV
- **Embedded**: STM32 HAL, FreeRTOS, Raspberry Pi

## Contact
🌐 [My Blog](https://10-min-e.tistory.com/)

📧 taemin5315@gmail.com

