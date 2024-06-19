# Json
*  직렬화: 데이터를 저장하거나 전송하기 위해 특정 형식으로 변환하는 과정
* 직렬화된 JSON 문자열은 네트워크를 통해 전송하거나 파일로 저장할 수 있다.
> 자바스크립트 객체를 JSON 문자열로 변환하는 것이 직렬화

*  역직렬화: JSON 문자열을 다시 데이터 구조(객체, 배열 등)로 변환하는 과정
>   네트워크를 통해 받은 JSON 데이터를 프로그래밍 언어에서 사용할 수 있는 객체로 변환

# Arduinojson 라이브러리
> https://arduinojson.org/v6/assistant/#/ 로 이동

<img width="671" alt="화면 캡처 2024-06-19 162527" src="https://github.com/hyowon04/smart-device-/assets/127283756/fc267217-c9c8-4616-8a60-a887f6b4ffad">

* 설정! (필요한 버퍼 크기 계산)

<img width="266" alt="화면 캡처 2024-06-19 162614" src="https://github.com/hyowon04/smart-device-/assets/127283756/5629ce6b-77c1-48ac-a236-86ae105caaee">

### 코드입력(JSON 문서에서 토큰 값 출력)

<img width="479" alt="화면 캡처 2024-06-19 162823" src="https://github.com/hyowon04/smart-device-/assets/127283756/c912277f-0d5e-49de-ac93-2ac7ea6781e0">

### 결과

<img width="308" alt="화면 캡처 2024-06-19 162919" src="https://github.com/hyowon04/smart-device-/assets/127283756/0ff6245e-2fa0-4693-a39f-766d13b39d02">

### 코드입력(ArduinoJson 라이브러리를 사용하여 JSON 객체를 구성, 직렬화)

<img width="506" alt="화면 캡처 2024-06-19 163202" src="https://github.com/hyowon04/smart-device-/assets/127283756/222664ff-1e15-420a-8394-24eab4e92fe8">

### 결과

<img width="661" alt="화면 캡처 2024-06-19 163030" src="https://github.com/hyowon04/smart-device-/assets/127283756/9b2b59aa-342c-4203-a8a6-a993d892eaf8">

### 코드입력(챕터 11의 코드 중, Access token을 요청하는 코드를 Json Library를 활용하도록 수정)

<img width="534" alt="화면 캡처 2024-06-19 163420" src="https://github.com/hyowon04/smart-device-/assets/127283756/c5ce818c-b94c-40ab-82e7-e27f1034e42d">
<img width="463" alt="화면 캡처 2024-06-19 163433" src="https://github.com/hyowon04/smart-device-/assets/127283756/bd8f8171-b099-48ff-9b83-98198a824464">
<img width="479" alt="화면 캡처 2024-06-19 163454" src="https://github.com/hyowon04/smart-device-/assets/127283756/b9a41ec3-d848-409d-a355-8c3b12006430">
<img width="644" alt="화면 캡처 2024-06-19 163508" src="https://github.com/hyowon04/smart-device-/assets/127283756/ff6b1083-72e8-4e89-98b5-33937675cf9a">

### 결과

<img width="401" alt="화면 캡처 2024-06-19 163621" src="https://github.com/hyowon04/smart-device-/assets/127283756/e2ed6d0f-5caf-4fef-a8c8-1f0fb6b00f16">
