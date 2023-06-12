#Class 정의
- 클래스는 설계서이고 인스턴스가 실제 작동하게 하는것
- class의 예제 코드
```dart
void main() {
  // 클래스 호출 시 new 생략 가능
  // 기본 constructor 사용 예제
  Idol blackPink = Idol('블랙핑크', ['지수', '제니', '리사', '로제']);
  Idol blackPink2 = Idol('블랙핑크', ['지수', '제니', '리사', '로제']);
  // const instance를 사용 했을 때는 blackPink와 blackPink2가 같은 instance로 취급
  // const를 붙이지 않고 선언 했을 때는 새롭게 인스턴스가 생성되었다고 판단함

  print(blackPink.name);
  print(blackPink.members);
  blackPink.sayHello();
  blackPink.introduce();

  // named constructor 사용 예제
  Idol bts = Idol.fromList([
    ['RM', '진'],
    'bts'
  ]);

  print(bts.name);
  print(bts.members);
  bts.sayHello();
  bts.introduce();
}

class Idol {
  // immutable 프로그래밍
  // Immutability(변경불가성)는 객체가 생성된 이후 그 상태를 변경할 수 없는 디자인 패턴을 의미한다.
  final String name; // final을 통해 변경 불가능하도록 선언
  final List<String> members;

  // 기본 constructor
  // const constructor
  const Idol(this.name, this.members);

  // named constructor
  Idol.fromList(List values)
      : this.members = values[0],
        this.name = values[1];

  void sayHello() {
    // 인사 함수
    print('안녕하세요 ${this.name}입니다.');
  }

  void introduce() {
    // 소개 함수
    print('저희 멤버는 ${this.members}가 있습니다.');
  }
}
```
- class의 getter와 setter
```dart
void main() {
  Idol blackPink = Idol('블랙핑크', ['지수', '제니', '리사', '로제']);  
  print(blackPink.firstMember);
  blackPink.firstMember = '지수1';
  print(blackPink.firstMember);
}

// getter : 데이터를 가져올 때
// setter : 데이터를 설정할 때
class Idol {
  String name;
  List<String> members;
  
  Idol(this.name, this.members);
  
  // getter
  String get firstMember{
    return this.members[0];
  }
  
  // setter
  // 파라미터는 하나만 받을 수 있음
  set firstMember(String name){
    this.members[0] = name;
  }
}

```
- private으로 선언하는 방법
```dart
void main() {
  _Idol blackPink = _Idol('블랙핑크', ['지수', '제니', '리사', '로제']);  
  print(blackPink.firstMember);
  blackPink.firstMember = '지수1';
  print(blackPink.firstMember);
}

// getter : 데이터를 가져올 때
// setter : 데이터를 설정할 때
class _Idol { // _를 써서 class을 선언하면 private로 선언된다.
  String name;
  List<String> members;
  
  _Idol(this.name, this.members);
  
  // getter
  String get firstMember{
    return this.members[0];
  }
  
  // setter
  // 파라미터는 하나만 받을 수 있음
  set firstMember(String name){
    this.members[0] = name;
  }
}

```
- 상속(inheritance)
  -  상속을 받으면 부모 클래스의 모든 속성을 자식 클래스가 부여 받을 수 있음
```dart
void main() {
  print('--------------Idol---------------');
  Idol apink = Idol(name: '에이핑크', membersCount: 5);

  apink.sayName();
  apink.sayMembersCount();
  //apink.sayMale(); 부모클래스로 선언한 apink는 자식 클래스에만 있는 sayMale 함수를 사용하지 못함
  
  print('--------------BoyGroup---------------');
  BoyGroup bts = BoyGroup('BTS', 7);
  bts.sayName(); // 상속 받았던 부모 class의 함수 사용
  bts.sayMembersCount();
  bts.sayMale();
  
  print('--------------GirlGroup---------------');
  GirlGroup redVelvet = GirlGroup('Red Velvet', 5);
  redVelvet.sayName();
  redVelvet.sayMembersCount();
  redVelvet.SayFemale(); // GrilGroup Class에서만 사용할 수 있는 함수

  print('--------------Type Comparison---------------');
  print(apink is Idol); // true
  print(apink is BoyGroup); // false
  print(apink is GirlGroup); // false
  
  print('--------------Type Comparison 2---------------');
  print(bts is Idol); // true
  print(bts is BoyGroup); //true
  print(bts is GirlGroup); // false
  
  print('--------------Type Comparison 2---------------');
  print(redVelvet is Idol); // true
  print(redVelvet is BoyGroup); //false
  print(redVelvet is GirlGroup); // true
}

class Idol {
  String name; // 이름
  int membersCount; // 멤서 숫자

  Idol({
    required this.name,
    required this.membersCount,
  });

  void sayName() {
    print('저는 ${this.name}입니다.');
  }

  void sayMembersCount() {
    print('${this.name}은 ${this.membersCount}명의 멤버가 있습니다.');
  }
}

class BoyGroup extends Idol { // extends로 Idol 상속 받음
  BoyGroup(
    String name,
    int membersCount,
  ): super( // 부모의 변수에 접근하기 위해서는 super를 사용
      name: name, // 부모 class로 값 전달
      membersCount: membersCount, 
    );
  
  void sayMale(){ // 자식 class에서만 함수 선언
    print('저는 남자 아이돌입니다.');
  }
}

class GirlGroup extends Idol { // extends로 Idol 상속 받음
  GirlGroup(
    String name,
    int membersCount,
  ): super( // 부모의 변수에 접근하기 위해서는 super를 사용
      name: name, // 부모 class로 값 전달
      membersCount: membersCount, 
    );
  
  void SayFemale(){
    print('저는 여자 아이돌입니다.');
  }
}
```
  - Method : function(class) 내부에 있는 함수, override : 덮어쓰다(우선시 하다)
```dart
void main() {
  TimesTwo tt = TimesTwo(2);

  print(tt.calculate());
  
  TimesFour tf = TimesFour(2);
  
  print(tf.calculate());
}

class TimesTwo {
  final int number;

  TimesTwo(
    this.number,
  );

  int calculate() {
    return number * 2;
  }
}

class TimesFour extends TimesTwo { // TimesTwo 상속
  TimesFour(
    int number,
  ) : super(number);
  
  @override // @override를 함수 Method 위에 붙여주면 override를 할 수 있다.
  int calculate() {
    return super.calculate() * 2;
    // super의 method의 결과값을 바로 가져올 수 있다.
  }
}

```
  - static : instance에 귀속되지 않고 class에 귀속된다.
```dart
void main() {
  Employee nahyun = Employee('나현');
  Employee nahyun2 = Employee('나현2');
  
  nahyun.name = '나현3'; // name이라는 변수는 인스턴스에 종속되어 값을 변경하면 인스턴스별로 값 할당이 됨
  nahyun.pirntNameAndBuilding();
  nahyun2.pirntNameAndBuilding();
  
  Employee.building = '오투타워'; // static 변수에 값을 할당하면
  
  nahyun.pirntNameAndBuilding(); 
  nahyun2.pirntNameAndBuilding();
  // class에 종속되어 모든 인스턴스가 같은 값을 사용한다.
  
  Employee.printBuilding();
}

class Employee {
  static String? building; // static변수 선언
  String name;
  
  Employee(
    this.name,
  );
  
  void pirntNameAndBuilding() {
    print('제 이름은 $name 입니다. $building 건물에서 근무하고 있습니다.');
  }
  
  static void printBuilding() {
    print('저는 $building 건물에서 근무중입니다.');
  }
}
  - interface
```dart
void main() {
  BoyGroup bts = BoyGroup('bts');
  GirlGroup redVelvet = GirlGroup('redVelvet');
  //IdolInterface test = IdolInterface('test'); 오류 코드

  bts.sayName();
  redVelvet.sayName();
}

abstract class IdolInterface { 
  // abstract를 쓰면 interface class를 인스턴스로 만들 수 있도록 막을 수 있다.
  // 인터페이스 선언
  String name;

  IdolInterface(this.name);

  void sayName();
}

class BoyGroup implements IdolInterface {
  // implements로 interface를 넣는다.
  String name; // implements를 한 순간 interface에 있는 name 변수 선언이 강제된다

  BoyGroup(this.name);

  void sayName() {
    // 함수 또한 마찬가지
    print('제 이름은 $name 입니다.');
  }
}

class GirlGroup implements IdolInterface {
  // implements로 interface를 넣는다.
  String name; // implements를 한 순간 interface에 있는 name 변수 선언이 강제된다

  GirlGroup(this.name);

  void sayName() {
    // 함수 또한 마찬가지
    print('제 이름은 $name 입니다.');
  }
}
```
  - Generic : 타입을 외부에서 받을 때 사용
```dart
void main() {
  Lecture<String, String> lecture1 = Lecture('123', 'lecture1'); 
  // 인스턴스를 선언할 때 제너릭에 넣을 타입을 넣어준다.
  Lecture<int, String> lecture2 = Lecture(123, 'lecture2');
  
  lecture1.printIdType();
  lecture2.printIdType();
  
}

class Lecture<T, X> { // class옆에 제너릭으로 받을 타입을 받아서 쓸 수 있다.
  final T id;
  final X name;
  
  Lecture(this.id, this.name);
  
  void printIdType() {
    print(id.runtimeType);
  }
}
```