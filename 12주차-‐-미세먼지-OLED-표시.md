# 미세먼지 공공데이터 활용 신청 

## 가입 및 로그인
### 공공데이터 활용하기 위해서는 아이디가 있어야 합니다. 가입 및 로그인합니다 미세먼지 공공데이터 활용 신청 공공 데이터 활용 공공데이터(https://www.data.go.kr/) 접속!

<img width="566" alt="스크린샷 2024-05-29 141012" src="https://github.com/hyowon04/smart-device-/assets/127283756/ec790723-075a-4f32-9535-5bb0b8b815b6">


## 미세먼지 데이터 검색
### 한국환경공단_에어코리아_대기오염정보”라는 Open API 데이터를 활용

<img width="786" alt="스크린샷 2024-05-29 141027" src="https://github.com/hyowon04/smart-device-/assets/127283756/3ec3607a-6277-4e6b-b675-f3fcd54bbc6b">

## 활용신청
### 오픈 API 상세 화면에서 활용신청 버튼을 클릭

<img width="872" alt="스크린샷 2024-05-29 141223" src="https://github.com/hyowon04/smart-device-/assets/127283756/bc5f1767-c985-4393-b8d0-304bbcb2305b">

### 활용 목적을 입력

<img width="457" alt="스크린샷 2024-05-29 141240" src="https://github.com/hyowon04/smart-device-/assets/127283756/1c2ca29c-d523-4fb6-97f9-e2f5d36ac3b6">

### 라이센스 표기 동의 후, 활용신청 버튼을 클릭합니다. 이 챕터에서는 “측정소별 실시간 측정정보 조회”를 활용

<img width="473" alt="스크린샷 2024-05-29 141355" src="https://github.com/hyowon04/smart-device-/assets/127283756/6e31fb91-7b46-4dd3-899f-f82cadc9a64e">

## 인증키 복사해 두기
### 승인이 완료되면 “일반 인증키”가 발급된 것을 확인할 수 있습니다. 이 값은 ESP32에서 활용하게 되므로 복사

<img width="695" alt="스크린샷 2024-05-29 141407" src="https://github.com/hyowon04/smart-device-/assets/127283756/b4130cea-cfa4-4d01-952b-51ceac60cb92">

## 데이터 미리 보기
### 이 챕터에서는 <pm10Value>,<dataTime>, <pm10Grade>를 활용할 예정

<img width="717" alt="스크린샷 2024-05-29 141609" src="https://github.com/hyowon04/smart-device-/assets/127283756/f41003e2-ff6e-4415-a8d4-016c9f19d5cf">

### 1.“ 측정소별 실시간 측정정보조회” 미리 보기를 클릭
### 2.“serviceKey”에 복사해 둔일반 인증키를 붙여 넣기
### 3.numOfRows는 100에서 1로변경
### 4.미리 보기 버튼을 클릭

<img width="422" alt="스크린샷 2024-05-29 141622" src="https://github.com/hyowon04/smart-device-/assets/127283756/a0e70618-d9b4-4d1c-ae18-0615f0a3b084">

## 이미지 준비하기
### OLED LCD size가 128×32이므로 아이콘은 32×32로 준비합니다. 각각의 파일로 저장

<img width="827" alt="스크린샷 2024-05-29 141902" src="https://github.com/hyowon04/smart-device-/assets/127283756/c590ac79-e820-45f0-869c-6b1a74a9b755">

## images.h 파일 만들기
### 아두이노 IDE 스케치 editor 창에서 새 탭을 선택합니다. 파일이름을 “images.h”로 정하기

<img width="896" alt="스크린샷 2024-05-29 142026" src="https://github.com/hyowon04/smart-device-/assets/127283756/22f896d7-3ae5-4d03-a765-62317d8b394c">

## 회료연결 

<img width="493" alt="스크린샷 2024-05-29 142642" src="https://github.com/hyowon04/smart-device-/assets/127283756/eb063252-bf8d-4e4f-877b-007df3390f3e">

## 프로젝트 코드 1

<img width="666" alt="스크린샷 2024-05-29 142813" src="https://github.com/hyowon04/smart-device-/assets/127283756/24527690-2cba-490f-abaa-ab1fa4fe716e">
<img width="425" alt="스크린샷 2024-05-29 142827" src="https://github.com/hyowon04/smart-device-/assets/127283756/07e6c683-c46b-4c14-9d57-56c33fa4b2cd">

## 실행결과(1):

![KakaoTalk_20240529_144032604](https://github.com/hyowon04/smart-device-/assets/127283756/0e3377d8-e9eb-4edf-9b23-3b020b7b2ef0)

## 프로젝트 코드 2

<img width="767" alt="스크린샷 2024-05-29 143016" src="https://github.com/hyowon04/smart-device-/assets/127283756/27b788a9-354e-428b-9d21-461667ccd01b">
<img width="664" alt="스크린샷 2024-05-29 143041" src="https://github.com/hyowon04/smart-device-/assets/127283756/ed9a0eb3-2368-413f-8532-ae99d9cb3bf1">
<img width="568" alt="스크린샷 2024-05-29 143054" src="https://github.com/hyowon04/smart-device-/assets/127283756/6ef8fa26-3917-4d9d-944f-de45141ad4a2">
<img width="533" alt="스크린샷 2024-05-29 143104" src="https://github.com/hyowon04/smart-device-/assets/127283756/17d298e6-4e52-4e38-b721-db6c18efba04">
<img width="502" alt="스크린샷 2024-05-29 143117" src="https://github.com/hyowon04/smart-device-/assets/127283756/f9201469-4ebe-42c7-a0b9-0886bae318f4">
<img width="274" alt="스크린샷 2024-05-29 143126" src="https://github.com/hyowon04/smart-device-/assets/127283756/e5e9e326-8835-4ed8-ae55-1aa900851a2a">

## 실행경과(2):


