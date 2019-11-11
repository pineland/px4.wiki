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
처음에 부팅하면, 나라가 설정이 안되어 WiFi를 사용하지 못한다라는 메시지가 나온다. 이때, /etc/wpa_applicant.conf 파일에 다음을 넣어준다음, 재부팅한다.  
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
`$ sudo apt-get update`  
`$ sudo apt-get install screen python-wxgtk2.8 python-matplotlib python-opencv python-pip python-numpy python-dev libxml2-dev libxslt-dev python-lxml`  
`$ sudo pip install future`  
`$ sudo pip install pymavlink`  
`$ sudo pip install mavproxy`  

# 6. 직렬 포트의 OS 제어 비활성화
Raspberry Pi 구성 유틸리티(raspi-config)를 사용한다.
`sudo raspi-config`  
Interfacing Options > Serial  
serial login shell은 disable하고 serial interface은 enable한다.  