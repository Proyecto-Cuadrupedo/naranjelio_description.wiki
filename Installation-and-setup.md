# Installation and Setup

## System Requirements

- Ubuntu 24.04
- ROS 2 Jazzy
- Gazebo Harmonic (included with ros-jazzy-ros-gz-sim)

## 1. Install ROS 2 Jazzy
```bash
sudo apt update && sudo apt install -y curl gnupg lsb-release
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) \
  signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
  http://packages.ros.org/ros2/ubuntu \
  $(. /etc/os-release && echo $UBUNTU_CODENAME) main" \
  | sudo tee /etc/apt/sources.list.d/ros2.list
sudo apt update
sudo apt install -y ros-jazzy-desktop
```

## 2. Install Dependencies
```bash
sudo apt install -y \
  ros-jazzy-xacro \
  ros-jazzy-robot-state-publisher \
  ros-jazzy-joint-state-publisher \
  ros-jazzy-joint-state-publisher-gui \
  ros-jazzy-rviz2 \
  ros-jazzy-ros-gz-sim \
  ros-jazzy-ros-gz-bridge \
  ros-jazzy-ros2-control \
  ros-jazzy-ros2-controllers \
  ros-jazzy-controller-manager \
  ros-jazzy-gz-ros2-control \
  ros-jazzy-ros2cli \
  ros-jazzy-ros2launch \
  ros-jazzy-ros2run \
  ros-jazzy-ros2controlcli
```

## 3. Clone the Workspace
```bash
git clone https://github.com/Proyecto-Cuadrupedo/Naranjelio_ws.git
cd Naranjelio_ws/src
git clone https://github.com/Proyecto-Cuadrupedo/naranjelio_description.git
git clone https://github.com/Proyecto-Cuadrupedo/naranjelio_simulation.git
cd ..
```

## 4. Workspace Dependency Fixes

The `altimu10v5` package requires a README file that is missing from the repo:
```bash
touch ~/Naranjelio_ws/build/altimu10v5/README.rst
```

The `comms` package requires its resource file:
```bash
mkdir -p ~/Naranjelio_ws/src/Movimiento/naranjelio_ws/src/comms/resource
touch ~/Naranjelio_ws/src/Movimiento/naranjelio_ws/src/comms/resource/comms
```

## 5. Build
```bash
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash
```

To avoid sourcing manually every time, add to your `.bashrc`:
```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
echo "source ~/Naranjelio_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```