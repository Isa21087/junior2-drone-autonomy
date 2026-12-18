
<p align="right">
  <b>English</b> | <a href="./README.es.md">Español</a>
</p>

# 🚁 Drone Autonomy Project — RAS Junior 2

![Status](https://img.shields.io/badge/Status-Development_paused-fab387?style=flat-square)
![ROS2](https://img.shields.io/badge/ROS_2-Jazzy-cba6f7?style=flat-square)
![PX4](https://img.shields.io/badge/PX4-SITL-89b4fa?style=flat-square)
![Gazebo](https://img.shields.io/badge/Gazebo-Harmonic-a6e3a1?style=flat-square)

A collaborative extracurricular robotics project developed by Isabella and Felipe as part of Junior 2 at the IEEE Robotics and Automation Society (RAS).

## Project Status

Development is currently paused. This repository preserves the configurations, documentation and experimental evidence obtained during the simulation and sensor integration stages.

The complete autonomous mission was not implemented.

## 🎯 Initial Objective

Apply the robotics simulation and sensor integration workflow to the X500 drone:

```
Robot description → TF/RViz → Gazebo → Sensors → Bridge → ROS 2
```

The autonomous mission was planned for later stages of the project.

## ✅ Previously Verified Progress

- PX4 SITL launches the X500 drone in Gazebo.
- LiDAR, camera and IMU sensors publish data.
- ROS 2 receives sensor information through configured bridges.
- Reusable YAML configurations and ROS 2 launch files were implemented.

### Recorded Sensor Measurements

| Sensor | Observed frequency |
| --- | --- |
| Camera | Approximately 18.6 Hz |
| IMU | Approximately 233.8 Hz |
| LiDAR | Approximately 30.3 Hz |

The recorded camera resolution was 1280 × 960 pixels.

Tests used two separate X500 variants. A custom combined model was not completed.

## 📡 ROS 2 Topics

- `/scan`
- `/camera/image_raw`
- `/camera/camera_info`
- `/imu`

## 📋 Pending Work

- Custom URDF/Xacro description.
- TF and RViz configuration.
- Saved Gazebo world.
- Unified launch configuration.
- Combined drone model.
- Validation of ROS 2 integration with the PX4 autopilot.
- Autonomous mission implementation.

Sensor communication through `ros_gz_bridge` does not establish that autopilot integration or autonomous flight has been completed.

## 🛠️ Technologies

- ROS 2 Jazzy
- PX4 SITL
- Gazebo Harmonic
- ros_gz_bridge
- Python launch files
- YAML
- CMake
- colcon

## 📂 Repository Structure

```
junior2-drone-autonomy/
├── docs/
├── evidence/
├── junior2_drone_gz/
│   ├── config/
│   ├── launch/
│   ├── CMakeLists.txt
│   └── package.xml
├── README.md
└── README.es.md
```

## 📖 Documentation

The original project documentation is available in Spanish:

1. [Installation and onboarding guide](docs/01_instalacion_y_guia_felipe.md)
2. [Bridge execution](docs/02_ejecucion_bridges.md)
3. [Historical test records](docs/03_registro_de_pruebas.md)
4. [Shared work plan](docs/04_plan_de_trabajo.md)
5. [Decisions and pending tasks](docs/05_decisiones_y_pendientes.md)

See the installation guide for environment setup and project-specific dependencies.

## 🤝 Collaboration

The team worked through shared technical areas. Each task involved implementation, reproduction and review, with responsibilities exchanged between members.

---

Development paused — IEEE Robotics and Automation Society.
