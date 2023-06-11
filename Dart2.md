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