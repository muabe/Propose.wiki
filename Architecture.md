# Architecture

---

![아키텍쳐](https://github.com/muabe/Propose/blob/master/images/ac.png)
<br><br>
### Android SDK

---

Propose는 Android SDK기반 위에 개발된 라이브러리 입니다.<br>
<br>
<br>

### Propose Layer

---

Propose를 사용하는 개발자가 접근할 최전방인 인터페이스이며 여기서 모든 Motion의 등록 및 설정을 할수 있습니다.<br>
모션의 상태 조회, 이벤트 리스너 등록,  Motion과 Animation을 조합하고 등록할수 있는 전반적인 개발 인터페이스를 제공합니다.<br>
<br>
<br>

### Native Touch Controller Layer

---

안드로이드에서는 Touch에 대해 Native 원시 좌표를 받아올수 있습니다. 하지만 원시 좌표는 멀티터치의 3D좌표 표현에서 있어서 아직 미흡합니다.(초기 안드로이드 1.1버전 touch모듈을 지금까지 사용중)<br>
이런문제를 해결하기 위해 Native Touch Controller는 최상단 윈도우의 좌표를 뽑아 절대 좌표로 변환하여<br>
멀티터치의 3D좌표를 표현할 수 있게 해줍니다.<br>
또한 tap,drag,fling 등으로 각 제스쳐를 분리하여 이벤트를 기능을 제공합니다.<br>
이와같이 Native Touch Controller는 원시 Touch 좌표를 Motion이 인식할수 있는<br>
좌표 변환과 터치 인터페이스를 제공합니다.<br>
<br>
<br>

### Motion Layer

---

Motion Layer에서는 사용자의 Interection(Touch,Gesture 등)에 따라 움직이는 View를 표현해주는 구현체입니다.<br>
Touch Controller에서 얻어온 좌표 및 인터페이스를 이용하여 Motion을 정의합니다.<br>
Motion Layer에서 하는일은 크게 Actor, Animtion, Gesture, Touch Engine 4가지로 나뉩니다.
- **Actor**<br>
  Motion에 대한 정의로 Move(드래그), Rub(문지르기) 처럼 행동에 대한 내용을 정의하고  여러개로 조합이 가능합니다.<br>
- **Animation API**<br>
  말그대로 안드로이드에서 순수 제공하는 Api를 말하며 여러개의 애니메이션을 조합할수 있다.<br>
- **Gesture**<br>
  Fling(손가락 튕기기) 등처럼 사용자의 터치후 터치를 때었을때 발생되는 동작 패턴을 말하며<br> 
  Goole Touch UX에서 정의된 사용자 Gesture를 말합니다. Gesture는 옵션형태로 On/Off로 사용되며 On이 되었을때 해당 Gesture에 따른 Interection을 표현합니다.<br>
  ex)fling시 view가 미끄러지듯이 이동함
- **Motion Engine**<br>
  사용자의 Interaction에 따른 touch 좌표를 정의된 Actor와 Animation에 맞춰 화면상의 Motion을 표현합니다.<br>
  touch 좌표 Actor의 value값으로 변환 하고 이를 Animation의 value값으로 <br>
  변환해주는 역할을하며 최종적으로 화면에 움직이는 View를 뿌려주게 됩니다.<br>