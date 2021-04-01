# Part 2. 고급 코드 생성하기
## Chapter 6. 클래스 다루기
### 6.1 클래스 기초: Abstract Data Type
* ADT: 데이터와 데이터를 다루는 연산의 집합

#### ADT가 필요한 예

글꼴, 크기, 폰트 특성 등을 사용해 화면에 출력되는 텍스트를 제어하기 위한 프로그램.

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
