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

## (옵션) 2-1. H/W accelerated OPENGL 지원을 위해 이미지 추가 빌드
* Gazebo와 같은 3D 그래픽 프로그램을 실행할 경우, H/W accelerated OPENGL 지원을 위해 이미지를 추가 빌드해야한다.
* 참고 : http://gernotklingler.com/blog/howto-get-hardware-accelerated-opengl-support-docker/
#### 2-1.1 build & run 모듈 다운로드 
    $ git clone https://github.com/gklingler/docker3d
#### 2-1.2 그래픽 드라이버 다운로드
##### 2-1.2.1 nvidia 홈페이지에서 공식 드라이버 다운로드 (호스트에 nvidia 카드가 있는 경우)
    * nvidia 홈페이지에서 Linux 용 nvidia 드라이버(호스트에 설치된 버전과 같은 버전)을 다운로드
    * 호스트에 nvidia 카드 이외의 그래픽 카드가 설치된 경우에는 위 참고 사이트 참조할 것
##### 2-1.2.2 드라이버를 작업디렉토리로 이동하고 빌드관련 스크립트 수정
    $ mv ./NVIDIA-Linux-x86_64-384.130.run ./docker3d/ubuntuWithNvidiaDriver/.
    $ cd ./docker3d/ubuntuWithNvidiaDriver
    $ vi ./build.sh                     # 빌드되는 이미지명 수정 및 다운로드 받은 Driver 명으로 수정
      IMAGE_NAME=ubuntu_with_nvidia_driver   ->   IMAGE_NAME=px4io/px4-dev-ros:support_hw_accelerated_opengl
      NVIDIA-Linux-x86_64-337.12.run   ->   NVIDIA-Linux-x86_64-384.130.run
    $ vi ./Dockerfile                     # 2번에서 다운로드 받은 이미지 명으로 수정, NVIDIA 드라이버 실행 전 kmod 설치명령어 추가
      FROM ubuntu   ->    FROM px4io/px4-dev-ros:latest
                    ->    RUN apt-get install -y kmod
    $ ./build.sh         # px4-dev-ros:latest 기반 H/W accelerated OPENGL 지원을 위한 이미지를 빌드
    $ docker images      # px4io/px4-dev-ros:support_hw_accelerated_opengl 이 생성된 것을 확인할 수 있다.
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
      --name=px4_container px4io/px4-dev-ros:support_hw_accelerated_opengl /bin/bash

# 5. Container 내에서 SITL 실행
    $ cd /src/Firmware    
    $ make px4_sitl_default gazebo