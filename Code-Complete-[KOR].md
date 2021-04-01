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

|리스트|전구|스택|
|-------|---|-------|
|리스트를 초기화한다|켠다|스택을 초기화한다|
|리스트에 항목을 삽입한다|끈다|스택에 항목을 입력한다|
|리스트에서 항목을 제거한다||스택에서 항목을 꺼낸다|
|리스트의 다음 항목을 읽는다||스택의 최상위 항목을 읽는다|

|도움말 화면|메뉴|파일|
|---|---|---|
|도움말 주제를 추가한다|새로운 메뉴를 시작한다|파일을 연다|
|도움말 주제를 제거한다|메뉴를 삭제한다|파일을 읽는다|
|현재 도움말 주제를 설정한다|메뉴 항목을 추가한다|파일에 쓴다|
|도움말 화면을 표시한다|메뉴 항목을 제거한다|현재 파일의 위치를 설정한다|
|도움말 화면을 제거한다|메뉴 항목을 사용한다|파일을 닫는다|
|도움말 색인을 표시한다|메뉴 항목의 사용을 중지한다|현재 파일의 위치를 설정한다|
|이전 화면으로 돌아간다|메뉴를 표시한다||
||메뉴를 감춘다||
||메뉴 선택을 얻는다||

|포인터|엘리베이터|
|---|---|
|새로운 메모리에 대한 포인터를 얻는다|한 층 위로 이동시킨다|
|기존의 포인터로부터 메모리를 정리한다|한 층 아래로 이동시킨다|
|할당된 메모리의 크기를 변경한다|특정한 층으로 이동시킨다|
||현재 층을 보고한다|
||현관 층으로 돌아간다|

* **전형적인 저수준 데이터 형을 저수준 데이터 형이 아닌 ADT로 만들거나 사용하라**.
* **파일과 같은 일반적인 개체들을 ADT로 취급하라**.
* **간단한 항목이라도 ADT로 취급하라**.
* **ADT가 저장되어 있는 매체에 독립적으로 ADT를 참조하라**. 용량이 커서 디스크에 저장된 보험료 테이블이 있다면, 이걸 `RateFile.Read()`와 같이 파일로 접근하기보다는, `rateTable.Read()` 등으로 보험료 테이블과 같은 ADT로 참조하도록.

#### 비 개체 지향 프로그래밍 환경에서 여러 개의 데이터 인스턴스를 ADT로 다루기
* C++은 개체지향이므로 생략

#### ADT와 클래스
ADT는 클래스의 기본 개념에 대한 근간. 클래스는 ADT에 상속과 다형성을 더한 것이라 생각하면 됨.

### 6.3 좋은 클래스 인터페이스
#### 좋은 추상화
* 좋은 추상화를 갖는 클래스 인터페이스 예제
```cpp
class Employee
{
public:
    // public 생성자와 소멸자
    Employee();
    Employee(
        FullName name,
        String address,
        String workPhone,
        String homePhone,
        TaxId taxIdNumber,
        JobClassification jobClass
    );
    virtual ~Employee();
    // public 루틴들
    FullName GetName() const;
    String GetAddress() const;
    String GetWorkPhone() const;
    String GetHomePhone() const;
    TaxId GetTaxIdNumber() const;
    JobClassification GetJobClassfication() const;
    ...
private:
    ...
};
```

* 잘못된 추상화를 갖는 클래스 인터페이스 예제
	```cpp
	class Program
	{
	public:
		...
		// public 루틴들
		void InitializeCommandStack();
		void PushCommand(Command command);
		Command PopCommand();
		void ShutdownCommandStack();
		void InitializeReportFormattig();
		void FormatReport(Report report);
		void PrintReport(Report report);
		void InitializeGlobalData();
		void ShutdownGlobalData();
		...
	private:
		...
	};
	```
	* 명령 스택이나 보고서 루틴, 전역 데이터 간의 연관성 찾기가 어려움...  일관된 추상화를 표현하고 있지 않아 응집력이 떨어짐...
	* 더 나은 버전
		```cpp
		class Program
		{
		public:
			...
			// public 루틴들
			void InitializeUserInterface();
			void ShutdownUserInterface();
			void InitializeReports();
			void ShutdownReports();
			...
		private:
			...
		};
		```
		* 몇 개의 루틴은 더 적절한 다른 클래스로 이동. 몇 개의 루틴들은 `InitializeUserInterface()`와 다른 루틴에서 사용할 `private` 루틴으로 변환
* **클래스 인터페이스에서 일관된 추상화 수준을 표현한다**.
	* 각각의 클래스는 오직 하나의 ADT만을 구현해야
	* 추상화 수준이 뒤섞인 클래스 인터페이스
		```cpp
		class EmployeeCensus: public ListContainer
		{
		public:
			...
			// public routines
			void AddEmployee(Employee employee);
			void RemoveEmployee(Employee employee);
			// 이 루틴들의 추상화는 '직원' 수준
			
			Employee NextItemInList();
			Employee FirstItem();
			Employee LastItem();
			// 이 루틴들의 추상화는 '목록' 수준
		private:
			...
		};
		```
		* 두 개의 ADT, `Employee`와 `ListContainer`를 표현하고 있음. 컨테이너 클래스가 사용되고 있다는 사실을 추상회에 포함해야하나?
	* 추상화 수준이 일관성 있는 클래스 인터페이스
		```cpp
		class EmployeeCensus
		{
		public:
			...
			// public 루틴
			void AddEmployee(Employee employee);
			void RemoveEmployee(Employee employee);
			Employee NextEmployee();
			Employee FirstEmployee();
			Employee LastEmployee();
			// 이 루틴들의 추상화는 '직원' 수준
			...
		private:
			ListContainer mEmployeeList;
			// 클래스가 ListContainer 라이브러리를 사용한다는 사실이 감추어져있음
			...
		};
		```
* **클래스가 구현하고 있는 추상화가 무엇인지 확실하게 이해해야**.
	* 어떤 클래스들은 서로 비슷해서 어떤 추상화를 구현하는지 좀 주의를 기울여야함
* **서로 반대되는 기능을 갖는 서비스 쌍(pair)을 제공하라**.
	* 불을 켰으면 끄고, 리스트에 추가했으면 제거하고, 메뉴를 활성화했으면, 비활성화해야
	* 물론 불필요하게 막 만들어서는 안되지만, 한 번 정도는 생각해봐야
* **관련 없는 정보를 다른 클래스로 이동시켜라**.
	* 한 클래스에서 만약 A 함수들은 A 데이터만 다루고 B 함수들은 B 데이터만 다루고 있다면 클래스 A, B 둘로 나눠야
* **가능하다면, 인터페이스를 의미론적이기보다는 프로그래밍적으로 만들어라**.
	* 프로그래밍적 부분: 데이터형과 컴파일러에 의해서 실행될 수 있는 인터페이스의 특성들
	* 의미론적 부분: 인터페이스가 어떻게 사용될 것인지에 대한 가정들
		* 컴파일러에 의해 실행 불가
		* "RoutineA는 RoutineB보다 먼저 호출되어야해!"
		* "dataMember1이 RoutineA에 전달되기 전에 초기화되어 있지 않으면 RoutineA랑 충돌할거야!"
		* 주석 같은 걸로 설명해야하지만, 인터페이스들은 최대한 문서에 적게 의존해야...
	* 컴파일러에 의해 실행될 수 없는 부분은 잘못 사용될 수 있는 부분
	* Assert 같은 걸로 의미론적인 인터페이스 요소들을 프로그래밍적인 인터페이스 요소로 변환해야함
* **수정 시 인터페이스의 추상화가 손상되는 것을 조심**.
	* 유지 보수 중에 추상화가 손상되고 있는 클래스 인터페이스 예시
		```cpp
		class Employee
		{
		public:
			...
			// public 루틴들
			FullName GetName() const;
			String GetAddress() const;
			String GetWorkPhone() const;
			...
			bool IsJobClassificationValid(JobClassification jobClass);
			bool IsZipCodeValid(Address address);
			bool IsPhoneNumberValid(PhoneNumber phoneNumeber);
			
			SqlQuery GetQueryToCreateNewEmployee() const;
			SqlQuery GetQueryToModifyEmployee() const;
			SqlQuery GetQueryToRetrieveEmployee() const;
			...
		private:
			...
		};
				
		```
		* 분명 추상화해놨던게 연관성 뚜렷하지 않은 짬뽕 함수가...
		* 직원의 우편변호 / 전화번호 / 업무 분류 확인하거나 검사하는 루틴에는 논리적인 연관성이...
		* SQL 쿼리 노출하는 루틴들은 `Employee` 추상화 수준보다 더 로우레벨이라...
* **인터페이스 추상화와 어긋나는 `public` 멤버 추가하지 말라**.
	* 어떤 루틴을 추가할 때, "이 루틴이 기존의 인터페이스가 제공하는 추상화와 일관성이 있는가?"라는 질문을 해야
* **추상화와 응집도를 함께 고려하라**.
	* 좋은 추상화를 제공하는 클래스 인터페이스는 일반적으로 강한 응집도를 보임

#### 좋은 캡슐화
* **클래스와 멤버에 대한 접근성 최소화**.
	* 만약 어떤 규칙이 `public`, `protected`, `private` 중 어디에 넣을지 고민된다면 걍 최고로 엄격한 수준 선택하는게 맞음.
	* 제일 중요한 건 "인터페이스 추상화의 무결성을 가장 잘 유지하는 것은 무엇인가?"임
	* 노출시켜도 추상화와 일관되면 노출시켜도 큰 문제는 안되긴 할 것.
* **멤버 데이터를 `public`으로 노출하지 말라**.
	```cpp
	// Point.h
	float GetX();
	void SetX(float x);
	```
	* 이러면 내부 구현이 `float x`인지, `Point` 클래스가 `double`로 저장하고 `float`으로 변환하는지, 이 값들을 달나라에 저장하고 우주에 있는 인공위성이 쏴주는지 모른다
* **내부의 세부적인 구현 사항들을 클래스의 인터페이스에 입력하지 않는다**.
	* 클래스의 세부적인 구현 사항들을 노출하고 있는 예제
		```cpp
		class Employee
		{
		public:
			...
			Employee(
				FullName name,
				String address,
				String workPhone,
				String homePhone,
				TaxId taxIdNumber,
				JobClassification jobClass
			);
			...
			FullName GetName() const;
			String GetAddress() const;
			...
		private:
			String mName;
			String mAddress;
			int mJobClass;
			...
		};
		```
		* 클래스의 헤더 파일에 `private` 선언부를 포함시키는게 캡슐화에 크게 위반 안되는 것처럼 보이지만, 프로그래머 입장에서는 세부적이 ㄴ구현 사항들이 다 보이는 것
		* Scott Meyers의 Effective C++의 Item 34번에 의하면 클래스 구현부와 클래스 인터페이스를 분리하라고 함
	* 클래스의 세부적인 구현 사항들을 감추고 있는 예제
		```cpp
		class Employee
		{
		public:
			...
			Employee(
				FullName name,
				String address,
				String workPhone,
				String homePhone,
				TaxId taxIdNumber,
				JobClassification jobClass
			);
			...
			FullName GetName() const;
			String GetAddress() const;
			...
		private:
			EmployeeImplementation* mImplementation;
			// 세부적인 구현 사항들이 이 포인터 내부에 감추어져 있음
			...
		};
		```
	* 역자: 좀 극단적인 데이터 은닉의 예시 아닌가? ㅋㅋ...
* **클래스의 사용자들을 추측하지 말라**.
	* 클래스는 클래스 인터페이스의 계약대로 설계되고 구현되어야
	* 인터페이스 문서 외의 것은 어떻게 사용하고 어떻게 사용하지 않을지에 대한 추측도 해서는 안됨
	* 이런 주석은 사용자를 지나치게 인식하고 있는 것:
		```cpp
		// x, y, z 값이 0.0으로 초기화되면 DerivedClass가 잘못되기 때문에
		// x, y, z를 1.0으로 초기화한다.
		```
* **`friend` 클래스를 피하라**.
	* State 패턴은 몰라도 일반적으로는 한 번에 생각해야하는 코드의 양도 늘리고, 복잡성을 증가시킴
* **루틴이 `public` 루틴만 사용한다고 해서 `public`에 놓지 말라**.
	* `public`만 사용한다는게 중요한게 아니라, 그 루틴을 노출하는게 인터페이스에 의해서 표현된 추상화와 일관성이 있는지가 중요
* **코드를 작성할 때의 편의성보다 읽을 때의 편의성을 추구해야**.
	* 코드는 작성하는 시간보다 읽는 시간이 훨씬 길다
* **캡슐화의 의미론적인 위반을 매우, 매우 주의하라**.
	* 문법적인 오류만 피한다고 끝이 아님. 사실 이거 피해도 또 새로운 오류들을 만나는 급행열차 프리패스 티켓 얻은거임 ㅋㅋ.
	* 클래스의 사용자가 의미론적으로 캡슐화를 망가뜨릴 수 있는 몇가지 예시들:
		* 클래스 A의 `InitializeOperations()` 루틴을 호출하지 않는다. 왜냐면 클래스 A의 `PerformFirstOperation()` 루틴이 `InitializeOperations()` 루틴을 자동으로 호출하는 것을 알고 있기 때문
		* `employee.Retrieve(database)` 함수를 호출하기 전에 `database.Connect()` 루틴을 호출하지 않는다. 왜냐면 전자 함수 호출할 때 데이터베이스에 연결 안되어있으면 자동으로 연결해주는 것을 알고 있기 때문
		* 클래스 A의 `Terminate()` 루틴을 호출하지 않는다. 왜냐면 클래스 A의 `PerformFinalOperation()` 루틴이 이미 호출되었다는 것을 알고 있기 때문
		* `ObjectA`에 의해 생성된 `ObjectB`에 대한 포인터나 참조를 `ObjectA`가 영역을 벗어난 후에도 사용한다. 왜냐면 `ObjectA`가 `ObjectB`를 정적 공간에 보관해서 `ObjectB`는 계속해서 접근할 수 있다는 것을 알고 있기 때문
		* `ClassA.MAXIMUM_ELEMENTS` 대신 클래스 B의 MAXIMUM_ELEMENTS 상수를 사용. 왜냐면 두 상수는 값이 같음을 알고 있기 때문.
	* 이 예제들의 문제:
		* 클라이언트 코드가 클래스의 `public` 인터페이스에 의존하지 않고 `private` 구현에 의존하고 있다는 점
		* 올바른 반응은 클래스 인터페이스 파일 / 문서를 보고 클래스를 사용하는 것 (역자: cppreference 처럼)
* **지나치게 밀접한 결합을 주의한다**.
	* 결합은 느슨할 수록 좋다. (역자: decoupling이라 부름)
	* 일반적인 지침들:
		* 클래스와 멤버의 접근성을 최소화
		* `friend` 클래스는 밀접하게 결합되기 때문에 피하라
		* 파생 클래스가 기본 클래스와 느슨하게 연결되도록, 기본 클래스의 데이터를 `protected`보다 `private`으로 선언하라
		* 클래스의 `public` 인터페이스에서 멤버 데이터를 노출하지 말라
		* 캡슐화의 의미론적 위반을 경계하라
		* "데미테르의 법칙"을 준수하라
### 6.3 설계와 구현 문제
#### 포함("has a" 관계)
* **포함을 통해서 "has a"를 구현**.
	* `Employee` "has a" `ID`
* **최후의 수단으로 `private` 상속을 통해서 "has a"를 구현**.
	* 조상 클래스와 지나치게 밀접한 관계
	* 캡슐화 위반
	* 설계상의 오류일 수도
* **약 7개 이상의 데이터 멤버들을 포함하는 클래스를 주의**.
	* "7±2"라는 숫자는 개인이 다른 작업을 수행할 때 기억할 수 있는 개별적인 항목의 수
	* 역자: 이건 좀 개소리일 수도

#### 상속("is a" 관계)
* 결정사항들:
	* 각 멤버 함수들에 대해 함수가 파생 클래스에서 보일 것인지? 기본 구현을 포함할 것인지? 오버라이딩이 가능한지?
	* 각 데이터 멤버(변수, 상수, 열거형 등)들이 파생 클래스에서 보일 것인지?
* **`public` 상속을 통해서 "is a"를 구현**.
	* 기본 클래스는 파생 클래스가 어떻게 작동할 것인지 예측하고 파생 클래스가 작동할 수 있는 방법에 제약을 가해야
	* 파생 클래스가 기본 클래스에 정의된 인터페이스 계약을 완벽하게 따르지 않으면 상속은 올바른 구현 기법이 아님
* **상속을 위해서 설계하고 설명. 그렇지 않다면 상속을 금지**.
	* 상속은 프로그램 복잡하게 만들기 때문에 위험한 기법
	* 상속되기 위해서 설계되지 않으면 non virtual, final로
* **Liskov 치환 원리(LSP: Liskov Substitution Principle)를 따르라**.
	* 기본 클래스의 정확히 특수화된 버전이 아니라면 상속받아서는 안된다는 주장
	1. 부모 클래스의 개체를 사용하는 코드 A가 있음
	2. 나중에 자식 클래스의 개체를 거기에 대신 사용함 (치환)
	3. 이때 A가 아무 문제 없이 작동해야함
		* 즉, 부모가 할 수 있으면 자식도 다 할 수 있어야 함
		* 물론, 100% 이렇게 되지는 않음. 쉽지 않다.
		* 그래도 상속 관계가 깊고 복잡하면 지켜주는 게 실수를 막아줌
	* 이유:
		* 모든 자식을 알기 전에 부모를 완벽히 추상화하기 어려움
		* 자식을 추가할 때 부모의 동작을 바꾸는 일이 꽤 있음
	* 추상화란:
		* 부모 만들고 자식 만드는 과정이 아님
		* 자식을 먼저 만든 후 자식 간의 공통점을 찾아 추상 클래스를 만드는 것
		* 자식을 추가하면 또 다른 공통점을 찾아 추상 클래스를 수정
		* **이런 과정을 여러 번 반복하는 것**
* **상속을 받고 싶을 때에만 상속을 받도록 하라**.

||오버라이드 기능|오버라이드 불가능|
|---|---|---|
|구현: 기본 제공|오버라이드 가능한 함수|오버라이드 불가능한 함수|
|구현: 기본 제공되지 않음|오버라이드 가능한 추상 함수|사용되지 않음(함수를 정의하지도 않고 오버라이드도 불가능한 것은 말도 안됨)|

	* 상속 함수들은 다음과 같은 세 가지 기본 형태:
		* 오버라이드 가능한 추상 함수는 파생 클래스가 함수의 인터페이스를 상속받지만 구현부는 상속받지 않는다는 것을 의미
		* 오버라이드 가능한 함수는 파생 클래스가 함수의 인터페이스의 기본 구현을 상속받으며 기본 구현을 오버라이드할 수 있다는 것을 의미
		* 오버라이드가 불가능한 함수는 파생 클래스가 함수의 인터페이스와 기본 구현을 상속받지만, 함수의 구현을 오버라이드할 수 없다는 것을 의미
* **오버라이드가 불가능한 멤버 함수를 "오버라이드"하지 말라**.
	* access modifier를 사용한 트릭
* **공통적으로 사용되는 인터페이스, 데이터, 행위(behavior)를 상속 트리에서 가능한 가장 높은 곳으로 이동**.
	* 얼마나 높아야? 추상화를 기준.
* **인스턴스가 하나 뿐인 클래스를 의심**.
	* 단일 인스턴스는 설계가 개체를 클래스로 잘못 알고 있음을 암시
	* 새로운 클래스 대신 개체를 생성할 수 있는지 고려
	* 파생 클래스가 별개의 클래스로서가 아니라 데이터로 표현될 수 있는지?
	* 싱글턴 패턴이 이 지침의 예외 중 하나
* **파생 클래스가 하나 뿐인 기본 클래스를 의심**.
	* 이건 프로그래머가 "너무 앞서 나가서 설계"한 것
	* "언젠가는 구현될지도 모르는" 기본 클래스의 추가적인 계층 설계가 아니라, 가능한 현재의 작업을 분명하고 직관적이며 단순하게 만들어야함
* **함수를 오버라이드하고 파생된 함수 내부에서는 아무것도 하지 않는 클래스들을 의심**.
	* 일반적으로 기본 클래스의 설계에 오류가 있는 것임
	* 여러 문제점들:
		* 인터페이스의 의미를 변경함으로써 추상화(인터페이스 계약)를 위반
		* 다른 파생 클래스들로 확장했을 때 걷잡을 수 없게됨
			* 말하지 않는 고양이? 쥐를 잡지 않는 고양이?
		* 유지 보수하기 어려운 코드가 됨. 조상 클래스의 인터페이스와 행위가 지손 클래스의 행위에 대해 거의 또는 완전히 아무 것도 의미하지 않기 때문