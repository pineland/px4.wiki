실제 Pixhawk 하드웨어가 있는 경우, Firmware build(Cross compile) 하기위한 환경 구성이 필요하다.

# 1. User에게 시리얼 포트 연결 권한을 주도록 하기 위해 dialout 그룹에 지정한다. 
sudo usermod -a -G dialout $USER  
; 이제 매번 펌웨어 업로드 할때마다 관리자 권한을 추가 안해도 된다.  
# 2. 우분투에서 관리하는 시리얼 포트 관리를 제거한다.  
sudo apt-get remove modemmanager  

# 3. ARM계열의 Pixhawk에 맞춰 컴파일 할 수 있도록 크로스 컴파일 환경을 만들어준다.  
sudo add-apt-repository ppa:terry.guo/gcc-arm-embedded -y  
sudo apt-get update  
sudo apt-get install python-serial openocd \  
    flex bison libncurses5-dev autoconf texinfo build-essential libftdi-dev libtool zlib1g-dev python-empy gcc-arm-none-eabi -y  

# 4. 빌드  
make px4fmu-v2_default