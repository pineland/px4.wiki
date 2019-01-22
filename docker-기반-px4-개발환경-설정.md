* 참고 : https://px4.io/developer-guide/

# 1. Prerequisites
### 1.1 docker 설치 및 환경설정 : [참조](docs.docker.com/installation/)

# 2. 적당한 docker 이미지 다운로드
    $ docker pull <Container name>

* Conainer 리스트  
    
Container | Description
|:-------:|:-------------|
px4-dev-base | Base setup common to all containers
px4-dev-nuttx | NuttX toolchain
px4-dev-simulation | NuttX toolchain + simulation (jMAVSim, Gazebo)
px4-dev-ros | NuttX toolchain, simulation + ROS (incl. MAVROS)
px4-dev-raspi | Raspberry Pi toolchain
px4-dev-snapdragon | Qualcomm Snapdragon Flight toolchain
px4-dev-clang | Clang tools
px4-dev-nuttx-clang | Clang and NuttX tools

# 3. Container 내에서 빌드할 PX4 source code 다운로드
    $ mkdir src
    $ cd src
    $ git clone https://github.com/PX4/Firmware.git
    $ cd Firmware 

# 4. docker 실행
    $ xhost +        # enable access to xhost from the container
    $ docker run -it --privileged \
      --env=LOCAL_USER_ID="$(id -u)" \
      -v /home/pineland/src:/src:rw \
      -e DISPLAY=:0.0 \
      -v /tmp/.X11-unix:/tmp/.X11-unix:ro \
      -p 14556:14556/udp \
      --name=px4_container px4-dev-ros:latest /bin/bash

# 5. Container 내에서 gazebo 실행
    $ cd /src/Firmware    
    $ make px4_sitl_default gazebo