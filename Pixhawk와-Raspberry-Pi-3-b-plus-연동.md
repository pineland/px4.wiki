* 참조 : http://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html
# 1. 픽스호크와 라즈베리파이(Raspberry Pi 3 b+) 간의 물리적인 선 연결
아래의 그림과 같이 픽스호크의 TELEM2 포트를 라즈베리파이의 Ground, TX 및 RX 핀에 연결한다. 이때 라즈베리파이는 픽스호크로부터 전원을 공급받는다.
  
<img src="http://ardupilot.org/dev/_images/RaspberryPi_Pixhawk_wiring1.jpg" width="600" height="300"/>
  
# 2. 라즈베리파이 설정
## 2.1 운영체제 설치
16GB 이상의 SD 카드를 구입하여 아래의 운영체제 이미지 중에서 한가지를 선택하여 설치한다.
### 2.1.1 <a href="http://ardupilot.org/dev/docs/apsync-intro.html#apsync-intro">APSync</a> 설치
* 윈도우 상에서 firmware.ardupilot.org를 방문하여 "apsync-rpi"로 시작하는 최신 이미지를 다운로드한다.
* 이미지 압축을 푼다.
* <a href="https://sourceforge.net/projects/win32diskimager/">Win32DiskImager</a>를 이용하여 이미지를 SD카드에 굽는다.
* 해당 SD카드를 라즈베리파이에 꼽는다.
### (옵션)2.1.2 Rasbian  버전(RPi 3 b 지원용) 설치
업그레이드 필요
### (옵션)2.1.3 Rasbian Stretch 버전(RPi 3 b+ 지원용) 설치
핫스팟 등 모든 모듈을 일일이 설정 필요

# 3. 픽스호크 설정
픽스호크와 지상국(예: 미션 플래너)을 연결하고 지상국에서 다음의 매개 변수를 설정한다. 미션 플래너의 경우, 상단 메뉴 중 CONFIG/TUNING > Full Parameter List에서 설정할 수 있다.
* SERIAL2_PROTOCOL = 1  ☜ TELEM2(직렬 포트)에서 MAVLink를 활성화한다.
* SERIAL2_BAUD = 921    ☜ 픽스호크가 라즈베리파이와 921600 baud로 통신할 수 있게 한다.
* LOG_BACKEND_TYPE = 3  ☜ APSync를 사용하여 dataflash 로그 파일을 라즈베리파이로 스트리밍하는 경우에 설정한다.
# 4. SSH / Telnet 클라이언트를 사용하여 라즈베리파이에 접속
## 4.1 라즈베리파이를 로컬 네트워크에 연결
다음 방법 중 하나를 사용하여 라즈베리파이를 로컬 네트워크에 연결한다.
### 4.1.1 라즈베리파이 보드에서 USB 동글을 사용
#### 4.1.1.1 Apsync를 사용하는 경우
##### 4.1.1.1.1 WiFi 접속 설정
처음에 부팅하면, 나라가 설정이 안되어 WiFi를 사용하지 못한다라는 메시지가 나온다. WiFi에 연결하는 방법은 다음과 같이 2가지가 있다.
###### 4.1.1.1.1.1 raspi-config > network > WiFi에서 Country, SSID, Password를 입력한다.
###### 4.1.1.1.1.2 /etc/wpa_supplicant/wpa_supplicant.conf 파일에 다음을 넣어준다음, 재부팅한다.  
&nbsp;&nbsp;&nbsp;&nbsp; <table><tr><td>
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev  <br>
country=us  <br>
update_config=1  <br>
network={  <br>
&nbsp;&nbsp;&nbsp;&nbsp;  ssid="AndroidHotspot0507"  <br>
&nbsp;&nbsp;&nbsp;&nbsp;  psk="패스워드"  <br>
&nbsp;&nbsp;&nbsp;&nbsp;  key_mgmt=WPA-PSK  <br>
} </td></tr></table>

##### 4.1.1.1.2 ssh 접속 설정
* raspi-config를 실행하여 5. Interfacing Options > SSH 를 선택 후 SSH server enable에 '예'를 선택한 후 재부팅한다.
* 또는, /boot 디렉토리에 touch 명령어를 사용하여 ssh 파일을 만들어준 후 재부팅한다.
 
### (옵션)4.1.2 라즈베리파이 보드에서 Ethernet 라우터로 Ethernet LAN 케이블을 연결
### (옵션)4.1.3 라즈베리파이와 데스크탑(또는 노트북) 컴퓨터 사이에 Ethernet LAN 케이블을 연결
제어판(설정)의 맨 아래에 "네트워크 및 공유 센터(또는 인터넷)"를 열고 데스크탑이 인터넷에 연결되는 네트워크 연결(WiFi(AndroidHotspot0507))을 클릭하고 속성을 선택한 다음 공유 탭에서 "다른 컴퓨터가 이 컴퓨터의 인터넷 연결을 통해 연결하도록 허용"을 선택한다.

## 4.2 라즈베리파이의 IP 주소를 정한다.
### 4.2.1 라즈베리파이의 터미널 화면에 액세스 할 수 있는 경우 (예: 화면, 키보드, 마우스가 연결된 경우) 
/sbin/ifconfig 명령을 사용하여 정한다.
### (옵션)4.2.2 Ethernet 라우터에 웹 인터페이스가 있는 경우 연결된 모든 장치의 IP 주소가 표시 될 수 있다.
  
## 4.3 <a href="http://www.putty.org/">PuTTY</a>를 이용하여 라즈베리파이에 접속한다.

# 5. 라즈베리파이에 필요한 패키지 설치
## 5.1 인터넷 연결상태 점검
`$ ping google.com 또는 ping 173.194.126.196`
## 5.2 패키지 설치
### 5.2.1 python 2.x
`$ sudo apt-get update`  
`$ sudo apt-get install screen python-wxgtk2.8 python-matplotlib python-opencv python-pip python-numpy python-dev libxml2-dev libxslt-dev python-lxml`  
`$ sudo pip install future`  
`$ sudo pip install pymavlink`  
`$ sudo pip install mavproxy` 
### 5.2.2 python 3.x 
* 참조 : https://ardupilot.github.io/MAVProxy/html/getting_started/download_and_installation.html
`$ sudo apt-get update`  
`$ sudo apt-get install python3-dev python3-opencv python3-wxgtk3.0 python3-pip python3-matplotlib python3-pygame python3-lxml python3-yaml libxml2-dev`  
`$ sudo pip install Pypi`
`$ sudo pip install MAVProxy`  
`$ echo "export PATH=$PATH:$HOME/.local/bin" >> ~/.bashrc`  
`$ sudo adduser apsync dialout`  

# 6. 직렬 포트 환경설정
## 6.1 직렬 포트의 OS 제어 비활성화
Raspberry Pi 구성 유틸리티(raspi-config)를 사용하여 아래와 같이 설정한다.  
`sudo raspi-config`  
5. Interfacing Options > P6. Serial 에 접속 후, serial login shell은 disable하고 serial interface은 enable한다음 재부팅한다. 
## 6.2 블루투스 모듈 비활성화
Raspberry Pi 3B +의 경우, 블루투스 모듈이 uart 직렬 포트를 점유하여 통신하고 있기 때문에 블루투스를 stop해야 정상적으로 uart를 사용할 수 있다. 이를 위해서 다음의 사항을 실행한다.
### 6.2.1 /boot/config.txt 끝에 아래 사항을 추가
&nbsp;&nbsp;&nbsp;&nbsp; <table><tr><td> 
dtoverlay = pi3-disable-bt <br>
enable_uart = 1
</td></tr></table>

### 6.2.2 블루투스가 Serial을 사용하지 않도록 disable
`sudo systemctl disable hciuart`  
`sudo reboot now`  
### 6.2.3 콘솔정보를 serial로 나가는 것을 중지
/boot/cmdline.txt의 내용을 다음과 같이 편집한다.  
&nbsp;&nbsp;&nbsp;&nbsp; <table><tr><td> dwc_otg.lpm_enable=0 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait quiet splash plymouth.ignore-serial-consoles </td></tr></table>
##### <참고> /boot/cmdline.txt (부트로더 설정파일)의 옵션들 
라즈베리파이가 부팅될 때 콘솔의 외관을 바꾸거나 로딩할 커널을 지정하는 등의 리눅스 커널에 전달되는 옵션들을 담고 있는 파일.  
* dwg_otg.lpm_enable : 라즈베리파이의 USB 컨트롤러로 하여금 OTG(On-The-Go) 모드를 비활성화하도록한다. 운영체제의 적절한 지원 없이 해당 기능이 활성화 되면 문제가 발생할 수 있어 대부분의 라즈베리파이 리눅스 배포판들은 이 모드를 비활성화(0) 한다.
* console : tty1 장치를 생성한다. 이 장치는 라즈베리파이가 부팅될 때 보게 되는 텍스트가 가득찬 화면이다.
* root : 리눅스 커널에게 시스템이 동작하는데 필요한 모든 파일들과 디렉터리들을 담고 있는 루트 파일 시스템이 어디에 있는지를 알려준다. 기본 데비안 배포판의 경우 루트파일 시스템은 SD 카드의 두 번째 파티션(디바이스 mmcblk0p2)으로 지정되어 있다.
* rootfstype : 커널에게 루트 파일 시스템의 파티션 포맷을 알려준다. 데비안 배포판이 사용하는 EXT4 파일 시스템을 지정해주었다.
* elevator : 사용할 I / O 스케줄러를 지정한다. elevator = deadline은 커널이 모든 I/O 작업에 최종 기한을 적용하여 Request starvation을 방지한다는 의미이다.
* quiet : 부팅하는 동안 각종 메시지들이 화면에 보여지지 안는다.
* splash : 부팅시 Plymouth(리눅스용 boot splash) 모듈을 통해 splash 화면을 사용하도록 한다.
* plymouth.ignore-serial-consoles: 일반적으로 Plymouth 모듈이 활성화되면 직렬 메시지가 나타날 수 있는 직렬 콘솔에 부팅 메시지가 나타나지 않는다.
  
그 외의 옵션들은 일반 리눅스와 동일하다.  
# 7. 연결 테스트
## 7.1 관련 파일 owner confirm
권한으로 인한 오류 방지를 위해 다음 명령을 입력하면 모든 파일이 해당 계정(Pi)에 속하도록 한다.
&nbsp;&nbsp;&nbsp;&nbsp; <table><tr><td> 
sudo chown -R pi /home/pi </td></tr></table>

## 7.2 MAVProxy start & ARMING_CHECK
라즈베리파이와 픽스호크를 ON 시킨 다음, 라즈베리파이에서 아래와 같이 실행한다.  
`sudo -s mavproxy.py --master=/dev/ttyAMA0 --baudrate 921600 --aircraft MyCopter`  

MAVProxy가 시작되면, 다음 명령을 입력하여 ARMING_CHECK 매개 변수 값을 표시 할 수 있어야 한다.  
&nbsp;&nbsp;&nbsp;&nbsp; <table><tr><td> 
param show ARMING_CHECK <br>
param set ARMING_CHECK 0 <br>
arm throttle  </td></tr></table>

# 8. MAVProxy가 항상 실행되도록 환경구성
 /etc/rc.local 파일의 마지막 'exit 0' 앞에 아래의 내용을 추가해준다.  
&nbsp;&nbsp;&nbsp;&nbsp; <table><tr><td> 
date <br>
echo $PATH <br>
PATH=$PATH:/bin:/sbin:/usr/bin:/usr/local/bin <br>
export PATH <br>
cd <br>
screen -d -m -s /bin/bash mavproxy.py --master=/dev/ttyAMA0 --baudrate 57600 --aircraft MyCopter <br>
) > /tmp/rc.log 2>&1  </td></tr></table>
  
라즈베리파이가 Pixhawk에 연결될 때마다 아래의 3개의 파일이 /home/pi/MyCopter/logs/YYYY-MM-DD 디렉토리에 생성된다.  
* mav.parm : Pixhawk의 모든 매개 변수 값이 있는 텍스트 파일
* flight.tlog : 미션 플래너 (및 기타 여러 도구)를 사용하여 열 수 있는 드론의 고도, 자세 등을 포함한 텔레메트리 로그
* flight.tlog.raw : 위에서 언급 한 .tlog의 모든 데이터와 Pixhawk으로부터 받은 다른 직렬 데이터 (시작 문자열 또는 디버그 출력과 같은 비 MAVLink 형식 메시지를 포함 할 수 있음)
  
자동으로 시작된 MAVProxy 응용 프로그램에 연결하려면 라즈베리파이에 로그인하여 다음을 실행한다.
&nbsp;&nbsp;&nbsp;&nbsp; <table><tr><td> 
sudo screen -x  </td></tr></table>
# 9. 라즈베리파이에 DroneKit 설치
Linux에 DroneKit 설치에 대한 최신 지침은 <a href="http://python.dronekit.io/guide/quick_start.html#installation">DroneKit-Python 설명서</a>에 있다. 여기의 정보는 요약 정보이며 최신 정보가 아닐 수 있다.
  
DroneKit-Python dependancies (대부분 MAVProxy를 설치할 때 이미 설치됨)을 설치하고 MAVProxy가 시작될 때 DroneKit을 로드하도록 다음을 실행한다.
&nbsp;&nbsp;&nbsp;&nbsp; <table><tr><td> 
sudo apt-get install python-pip python-dev python-numpy python-opencv **python-serial python-pyparsing** python-wxgtk2.8 libxml2-dev libxslt-dev  <br>
sudo pip install droneapi  <br>
echo "module load droneapi.module.api" >> ~/.mavinit.scr </td></tr></table>

그런 다음 DroneKit 스크립트가있는 위치에서 MAVProxy 터미널을 열고 예제를 시작한다.
&nbsp;&nbsp;&nbsp;&nbsp; <table><tr><td> 
MANUAL> api start vehicle_state.py </td></tr></table>

만일 droneapi 모듈이 로드되지 않았다는 경고가 표시되면 MAVProxy에서 수동으로 수행 할 수 있다.
&nbsp;&nbsp;&nbsp;&nbsp; <table><tr><td> 
MANUAL> module load droneapi.module.api </td></tr></table>

