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
### 2.1.2 Rasbian  버전(RPi 3 b 지원용) 설치
업그레이드 필요
### 2.1.3 Rasbian Stretch 버전(RPi 3 b+ 지원용) 설치
핫스팟 등 모든 모듈을 일일이 설정 필요

# 3. 픽스호크 설정
픽스호크와 지상국(예: 미션 플래너)을 연결하고 지상국에서 다음의 매개 변수를 설정한다. 미션 플래너의 경우, 상단 메뉴 중 CONFIG/TUNING > Full Parameter List에서 설정할 수 있다.
* SERIAL2_PROTOCOL = 1  ☜ TELEM2(직렬 포트)에서 MAVLink를 활성화한다.
* SERIAL2_BAUD = 921    ☜ 픽스호크가 라즈베리파이와 921600 baud로 통신할 수 있게 한다.
* LOG_BACKEND_TYPE = 3  ☜ APSync를 사용하여 dataflash 로그 파일을 라즈베리파이로 스트리밍하는 경우에 설정한다.
# 4. SSH / Telnet 클라이언트를 사용하여 라즈베리파이에 접속
<a href="http://www.putty.org/">PuTTY</a>를 이용하여 라즈베리파이에 접속한다.
