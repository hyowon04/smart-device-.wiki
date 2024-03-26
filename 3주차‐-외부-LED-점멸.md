### 준비물
ESP32 , ESP32확장실드 , LED모듈 , 점퍼케이블 , 버튼모듈 , 가변저항 모듈

ESP32 Devkit은
EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39) 제외한
모든 핀을 디지털 출력으로 사용할 수 있다.

![스크린샷 2024-03-20 192613](https://github.com/hyowon04/smart-device-/assets/127283756/c27f1b33-50b2-4629-8434-13c893c84010)

### ESP32의 디지털 출력

준비물 : ESP32, ESP32 확장 실드, led 모듈, 점퍼 케이블

1.회로연결을 해준다.

![스크린샷 2024-03-20 192923](https://github.com/hyowon04/smart-device-/assets/127283756/9b576165-f23d-48b5-91db-3a597beecda9)

2.전체코드

![아두이노 LED 점멸](https://github.com/hyowon04/smart-device-/assets/127283756/98bac0e3-7c96-4c36-98f3-cef54e7392c7)

3.결과 값

https://github.com/hyowon04/smart-device-/assets/127283756/e3cea0a1-4089-4e3c-96ec-bf759023dd6d

여기서 응용버전 으로 느리게 켜고 끄는게 있습니다 하지만 저는 실패를 했는데요 그래도 코드 와 실패작도 보는것이 좋은거 같습니다.

1.전체코드

![아두이노 밝기 조절](https://github.com/hyowon04/smart-device-/assets/127283756/4ffcf161-0103-4b39-8207-3f1ab53a42ab)

2.실패 결과 값

https://github.com/hyowon04/smart-device-/assets/127283756/c1769919-6e27-4697-99b2-6e85adf427cf

### 스위치 입력 받은 ESP32

준비물: ESP32, ESP32 확장 실드, led 모듈, 버튼 모듈, 점퍼 케이블

1.회로연결

![스크린샷 2024-03-20 212925](https://github.com/hyowon04/smart-device-/assets/127283756/cca272f4-05b1-4e1f-a90a-e036a066bd13)

2.전체코드

![아두이노 스위치 불 끄고 키기](https://github.com/hyowon04/smart-device-/assets/127283756/e0adb46b-036c-4614-9525-cdbd47660fba)

3.결과 값

https://github.com/hyowon04/smart-device-/assets/127283756/bf20cbc7-cb98-4c6e-8bc4-7e8194fffc00

### ESP32의 가변저항

준비물 : ESP32, ESP32 확장 실드, led 모듈, 가변 저항 모듈, 점퍼 케이블

1.회로연결

![스크린샷 2024-03-20 213232](https://github.com/hyowon04/smart-device-/assets/127283756/100b47fc-d4cc-4f47-b7ee-1fd97d634547)

2.전체코드

![아두이노 저항조절 불 키고 끄기](https://github.com/hyowon04/smart-device-/assets/127283756/a9488a6b-aed9-4a65-b0e7-e53aef83ea76)

3.결과 값

https://github.com/hyowon04/smart-device-/assets/127283756/12bc4d14-eabb-412e-978a-a1a65d005011

### ESP32 모듈 설명:
ESP32 모듈은 WiFi 및 블루투스 통신 기능을 제공하는 마이크로컨트롤러입니다. 이 모듈은 전원 및 제어 신호를 받아들이고, 프로그래밍 된 코드에 따라 작동합니다

### 저항:
LED와 ESP32 의 디지털 출력 핀 간에 연결되는 저항은 전류를 제한하기 위해 사용됩니다. 이 회로에서는 대략 220옴의 저항을 사용할 수 있습니다.

### 후기
1번을 응용한 곳에서 코드도 맞고 알맞게 했는데 작동을 하지 않아 옆자리 사람 것과 발광led 를 바꿔서 해봤는데 제 esp보드에서만 작동을 하지 않았습니다
이게 보드 문제 인지 뭘 잘못했는지 해결점 을 못 찾은 게 아쉽습니다
