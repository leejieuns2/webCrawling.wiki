## Process List
### 1. AWS Login 
- [AWS Login Page 바로가기](https://signin.aws.amazon.com/signin?redirect_uri=https%3A%2F%2Fconsole.aws.amazon.com%2Fconsole%2Fhome%3Ffromtb%3Dtrue%26hashArgs%3D%2523%26isauthcode%3Dtrue%26nc2%3Dh_ct%26src%3Dheader-signin%26state%3DhashArgsFromTB_us-east-1_76155802aca76818&client_id=arn%3Aaws%3Asignin%3A%3A%3Aconsole%2Fcanvas&forceMobileApp=0&code_challenge=BxtJOnkRW2z8kJWGXHmpyzktriHOSP1NFX2iZoVpx-M&code_challenge_method=SHA-25)
- 공용으로 사용하는 아이디 및 비밀번호, pem 파일 등 유출 시 과금이나 개인정보 유출 위험이 있는 정보들은 Git이나 공개적인 공간에 절대 올리지 말 것 !!
- 특히 AWS 서버의 경우 Git에서 정보를 해킹하여 코인 채굴 등에 사용하는 사례가 빈번하므로 특히 주의. 엄청난 과금 폭탄 우려가 있음.
- 운영자들끼리만 공유할 것을 권장.

### 2. AWS EC2 Instance 생성
- 현 서버는 EC2 프리티어 내에서 운영되는 서버이므로 프리티어 운영이 가능한 OS를 사용해야 함.
- 파이썬 코드 내에서 window OS에서만 실행 가능한 모듈을 사용하므로 `Microsoft Windows Server` 로 AMI 선택 권장.
- 생성 시 또 설정해야 할 사항은 없으나 마지막으로 키 페어 선택에서 기존에 사용하던 키 사용 or 새로운 키 파일 생성 선택.
- 키 파일의 경우 분실 시 인스턴스를 새로 생성하는 불상사가 생길 수 있으므로 사용하는 키 파일 관리에 조심해야 함.

### 3. AWS Services >> [Billing](https://console.aws.amazon.com/billing/home?region=ap-northeast-2#/)
- 프리티어 사용량 확인 및 과금 정보 확인 가능  
  (프리티어 내에서 작동되는 것은 이미 확인되었으므로 프리티어 사용량 이상이 요구될 경우 무언가 문제가 생겼을 가능성 높음.)
- 혹시 모르니 가끔 들어가서 과금되는 사항이 없는지 체크 요망

### 4. 생성된 인스턴스 접속
- EC2 페이지 >> 사용하고 있는 인스턴스 클릭 >> 연결 >> RDP 클라이언트 선택 >> 원격 데스크톱 파일 다운로드
- 다운로드 된 원격 데스크톱 파일 실행 시 Window 내 원격 데스크톱 연결 시스템이 자동적으로 실행됨.
- 암호 : 암호 가져오기 클릭 후 가지고 있는 pem 파일 불러오기(Browse) >> 암호 해독 !

### 5. 서버 GUI 환경 접속 후 필요한 소프트웨어 설치 + Git clone 진행
- `필요한 소프트웨어` : python (version check -> 모듈 호환 문제로 기존 인스턴스와 동일한 파이썬 버전 설치 권장), git(+ git bash), kakaotalk
- 처음에 python 코드 내에서 사용하는 파이썬 모듈이 정상적으로 설치되어 코드가 정상적으로 실행 되는지 꼭 확인할 것!!
- 설치 후 git bash command 로 현 레포지토리 clone 받아 서버에 local 저장.

### 6. 카카오톡 로그인 후 python 기본 쉘 실행하여 코드 백그라운드 실행.
- 절대 서버 전원 끄지 말고 그냥 원격 데스크톱 연결만 종료할 것.
- 가끔 프로그램 실행이 종료되는 경우가 있었으므로 그때마다 Process 4-6번 반복하여 프로그램 재실행 및 코드 수정 후에도 같은 방법으로 서버 관리 진행하면 됨.
