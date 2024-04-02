# Storybook으로 UI개발

## Stroybook style을 tailwind로 적용하기

### 내 프로젝트 폴더 구조

<img width="180" alt="폴더구조" src="https://github.com/nara04040/New_Cloth_Shoppingmall/assets/83911617/10fad621-526e-438e-8a57-5d0ea64af70e">


<br><br>


위와 같은 폴더구조에서 storybook에서 tailwind를 적용할려면 다음과 같습니다.
- tailwind를 import한 global.css 파일을 storybook/preview 파일에 import한다.
- import 위치를 맞춰준다.

<br>

![image](https://github.com/nara04040/New_Cloth_Shoppingmall/assets/83911617/605a5b0f-c733-4500-b747-35bea9bcc222)


<br>
<br>

### Button UI 개발
<br>

<img width="610" alt="스크린샷 2024-04-02 오후 4 56 04" src="https://github.com/nara04040/New_Cloth_Shoppingmall/assets/83911617/4387dd4c-2db8-46f8-8d08-e88adc429a84">

<br>

Figma로 정리해 본 Button은 총 4가지 유형이였습니다.
- 선택 Button
  - outline이 존재함
  - background가 inherit이다
  - color가 두 가지이다.
   - 34373B , B3B8C1
- 주문하기 Button
  - outline이 존재하지 않는다.
  - border-radius값이 6이다.
  - background가 black이다.
  - text-color가 white이다.
- 구매하기 Button
  - outline이 존재하지 않는다.
  - border-radius값이 6이다.
  - background가 red이다.
  - text-color가 white이다.

첫 형태는 이렇게 구성을 해보았으며 다음 단계로 스토리북을 구현해보았습니다.

<img width="993" alt="스크린샷 2024-04-02 오후 5 03 07" src="https://github.com/nara04040/New_Cloth_Shoppingmall/assets/83911617/acb491ce-dea0-45f6-aebd-0190211dd6df">

#### 고쳐볼 점
- [ ] Button UI를 호출했을 때 각각의 스타일 정보를 넘기는 방향이 아닌 "구매하기"버튼이라면 props로 "purchase"만 넘기면 형태가 렌더링 나오는 형식으로 바꿔보기
- [ ] color의 primary와 secondary의 값의 의미를 더 명확하게 정의하기


<br><br>

### CategoryBar UI 개발


