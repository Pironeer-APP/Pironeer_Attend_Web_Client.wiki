웹 사이트 빌드 과정에 대한 설명글입니다.

# 로컬 환경 구축

## Server / Client

출석 웹 서버와 클라이언트 환경을 모두 설정합니다. 디버깅 시 로컬 윕 서버가 필요하므로 해당 방식으로 구축하는 것을 권장합니다.

```bash
cd {YOUR_REPOSITORY_PATH}
mkdir server
cd server
git clone https://github.com/Pironeer-APP/Pironeer_Attend_Web.git .
npm install

cd ..

mkdir client
git clone git clone https://github.com/Pironeer-APP/Pironeer_Attend_Web_Client.git .
npm install
```

## Client Only

```bash
cd {YOUR_REPOSITORY_PATH}
git clone https://github.com/Pironeer-APP/Pironeer_Attend_Web_Client.git

cd Pironeer_Attend_Web_Client
npm install
npm start
```

# 웹사이트 실행

현재 서버와 클라이언트 모두 3000 포트를 사용하고 있습니다. 따라서 서버를 먼저 실행해주시고, 이후 클라이언트를 실행해주시면 됩니다. 로컬 환경에서 서버는 3000포트, 클라이언트는 3001 포트에서 작동할 수 있도록 해주세요.

```bash
cd server
npm start
```

```bash
cd client
npm start
## ~~ y/n 등의 질문 나타남. -> y 선택 시 3001 포트로 호스팅
```

# 패키지 버전 호환 문제가 발생했을 때

패키지 버전을 업그레이드해야 할 때는 requirements.txt 문서를 참고해주세요. 현재 설치된 메인 패키지를 작성해놓았으니 패키지 버전이 꼬였을 때 해당 문서를 참고하시면 됩니다.

### 2024/08/24 기준 requirements.txt

```bash
npm install jwt-decode
npm install react-modal
npm install react-spinners
npm install styled-components framer-motion
npm install bcryptjs
```