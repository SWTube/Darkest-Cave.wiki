# Part 2. 고급 코드 생성하기
## Chapter 6. 클래스 다루기
### 6.1 클래스 기초: Abstract Data Type
* ADT: 데이터와 데이터를 다루는 연산의 집합

#### ADT가 필요한 예

글꼴, 크기, 폰트 특성 등을 사용해 화면에 출력되는 텍스트를 제어하기 위한 프로그램. ADT로 이런 데이터들과 데이터를 다루는 폰트 루틴들(함수를 의미)을 작성하면 됨

* 폰트의 크기 12로 바꾸기 (실제 높이는 16픽셀)
```
currentFont.size = 16
```

* 라이브러리 루틴들의 집합 이미 있다면
```
currentFont.size = PointsToPixels(12)
```

* 더 구체적인 이름을 사용해줄 수도
```
currentFont.sizeInPixels = PointsToPixels(12)
```

* 폰트 굵게 설정해주기 (flag 값 수정)
```
// bitwise 연산. attribute이라는 값의 오른쪽에서 두번째 비트가 1이면 볼드체가 활성화 될 것
currentFont.attribute = currentFont.attribute or 0x02
```

* 위의 코드 좀 더 명확하게 작성
```
currentFont.attribute = currentFont.attribute or BOLD
```

* 아니면 아예 따로
```
currentFont.bold = true
```

이런 방법들... 대체해야함...

#### ADT 사용 시의 혜택
* **세부적인 구현 사항을 감출 수 있다**. 일명 데이터 은닉.
* **변경이 전체 프로그램에 영향 X**. 폰트가 다양해지면 여기만 고쳐주면 됨
* **인터페이스가 보다 많은 정보를 제공하도록 만들 수 있다**. `currentFont.size = 16`는 이게 픽셀인지 포인트인지 모르니까 모호함. 그래서 유사한 모든 연산을 하나의 ADT로 모아놓으면 포인트/픽셀 형태로 인터페이스 정의하거나 분명하게 구분해줄 수 있음.
* **성능을 향상시키기가 쉽다**. 폰트의 성능 향상시키려면 여기에 정의한 루틴들만 재작성해주면 됨
* **외관상으로 프로그램이 정확하다는 것을 더 잘 알 수 있다**. `currentFont.attribute = currrentFont.attribute or 0x02`은 뭐 구조체 이름 틀릴 수도 있지, 멤버 변수 이름 틀릴 수도 있지, 연산이 틀릴 수도 있지, 값(`0x20`)이 틀릴 수도 있지... 근데 `currentFont.SetBoldOn()` 이런 식으로 쓰면 전자보다 틀릴게 덜함. 그래서 프로그램을 정확하게 짰는지 정확하게 판별 가능.
* **프로그램이 보다 더 스스로를 설명하게 된다**. 실제로 위의 예시에서 전자보다는 후자의 `currentFont.SetBoldOn()`이 더 가독성이 좋음. 뭐 `0x02`를 `BOLD`로 바꾸고 그럴 수도 있어도 저게 더 가독성이 좋음
* **프로그램에 모든 데이터를 넘길 필요가 없다**. `currentFont`를 직접 변경하려면 이 폰트를 다루는 모든 루틴에 값을 전달해야함. 만약 ADT를 사용하면 굳이 그럴 필요 없고, 전역변수로 치환할 필요도 없음. 데이터는 ADT의 멤버 함수들에 의해서만 직접적으로 접근할 수 있음
* **저수준 구현 구조체 대신 실세계의 개체들을 다룰 수 있음**. 뭐 `true`나 `false`로 직접 값을 주는게 아니라 `SetBoldOn()`과 같이 폰트의 관점에서 처리 가능
```
currentFont.SetSizeInPoints(sizeInPoints)
currentFont.SetSizeInPixels(sizeInPixels)
currentFont.SetBoldOn()
currentFont.SetBoldOff()
currentFont.SetItalicOn()
currentFont.SetItalicOff()
currentFont.SetTypeFace(faceName)
```

#### ADT의 더 많은 예
원자로의 냉각 시스템을 제어하는 소프트웨어라면?
```
coolingSystem.GetTemperature()
coolingSystem.SetCirculationRate(rate)
coolingSystem.OpenValve(valveNumber)
coolingSystem.CloseValve(valveNumber)
```

* 추가 예시들:

|선박 제어|믹서|연료 탱크|
|-------|---|-------|
|속력을 설정한다|켠다|탱크를 채운다|
|현재 설정을 얻는다|끈다|탱크를 비운다|
|이전 속력으로 달린다|속력을 설정한다|탱크의 용량을 얻는다|
|사용을 중지한다|"즉석 분쇄"를 시작한다|탱크의 상태를 얻는다|
||"즉석 분쇄"를 중단한다||