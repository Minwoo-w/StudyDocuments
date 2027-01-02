# [C++ 게임 개발] 05-02. `= default` — 컴파일러는 무엇을 대신 구현해 줄까?

앞 편의 Health에서 `Health() = default;` 한 줄만 지워 보자. 멤버에 기본값이 있어도 `Health normal{};`을 만들 수 있을까? 비교를 위해 수정 전 코드를 다시 가져왔다.

```cpp
class Health {
    int maximum{100};
    int current{maximum};

public:
    Health() = default;
    Health(int limit) : maximum{limit} {}
    int Get() const { return current; }
};

int main() {
    Health normal{};
    Health boss{300};
    return normal.Get() == 100 && boss.Get() == 300 ? 0 : 1;
}
```

## `Health()`를 통째로 지우면 어떻게 될까?

기본 생성자는 인자 없이 호출할 수 있는 생성자다. 생성자를 하나도 선언하지 않으면 컴파일러가 기본 생성자를 암시적으로 선언한다. 위 클래스에는 `Health(int limit)`이 있으므로 `Health()`를 지우면 `Health normal{};`은 컴파일되지 않는다. `Health boss{300};`은 여전히 가능하다. C# 클래스에서도 매개변수가 있는 생성자만 작성하면 `new Health()`를 호출할 수 없다.

**멤버의 기본값과 인자 없이 호출할 수 있는 생성자의 존재는 별개다.**

예를 들어 `Health(int limit = 100)`처럼 매개변수에 기본값을 주면 이 생성자도 인자 없이 호출할 수 있다. 이 경우 기존 `Health()`까지 남겨 두면 `Health normal{};`에서 두 생성자 중 하나를 고를 수 없어 컴파일 오류가 난다.

## `= default`는 정확히 무엇을 해주는 걸까?

위 Health 예제에서 `Health() = default;`를 `Health() {}`로 바꿔도 `normal.Get()`은 100을 반환한다. 그렇다면 굳이 `= default`를 사용하는 이유는 무엇일까?

| 작성 방법 | 의미 |
|---|---|
| `Health() = default;` | 컴파일러에 기본 구현을 요청한다. |
| `Health() {}` | 개발자가 빈 본문으로 직접 구현한다. |
| `Health();` | 선언만 하고 구현은 별도로 작성한다. |

`Health();`처럼 선언만 남겨 두고 어디에도 정의하지 않으면 `Health normal{};`을 사용한 프로그램은 일반적으로 링크 단계에서 실패한다.

C++에는 컴파일러가 정해진 규칙에 따라 자동으로 구현할 수 있는 함수들이 있다. `= default`는 이러한 함수의 기본 구현을 사용하겠다는 의미다. 복사 생성자를 보면 그 차이가 더 분명해진다.

### 복사 생성자에서의 `= default`

복사 생성자는 기존 객체를 이용해 새로운 객체를 생성할 때 사용하는 생성자다.

전투를 시작할 때 체력과 마나는 100, 50이었다. 전투 도중에 저장하면 현재 수치인 30, 10이 남을까? 아래 프로그램을 한 번 실행한 다음 복사 생성자 한 줄만 바꿔 보자.

```cpp
#include <iostream>

class Player {
public:
    int health{100};
    int mana{50};

    Player() = default;
    Player(const Player& other) = default;
};

int main() {
    Player a;
    a.health = 30;
    a.mana = 10;

    Player b = a;
    std::cout << b.health << ' ' << b.mana << '\n';
}
```

```text
30 10
```

C#에서 Player가 클래스라면 `Player b = a;`를 작성했을 때 두 변수가 같은 객체를 참조한다. 위 C++ 예제에서는 복사 생성자가 호출되어 별개의 객체가 생성된다.

그렇다면 컴파일러는 어떻게 복사할 값을 알고 있을까?

```cpp
Player(const Player& other) = default;
```

컴파일러는 매개변수의 타입과 함수의 선언 형식을 통해 복사 생성자임을 판단한다. `other`는 원본 객체를 가리키는 매개변수 이름이므로 생략해도 된다. 컴파일러는 Player에 어떤 멤버가 있는지 알고 있으므로 원본의 각 멤버로 새 객체의 같은 멤버를 초기화한다.

이 예제의 복사 동작을 직접 구현하면 다음과 같다.

```cpp
Player(const Player& other)
    : health{other.health},
      mana{other.mana}
{
}
```

이후 `int level{1};`이라는 멤버를 추가하더라도 `= default`를 사용한 복사 생성자는 해당 멤버까지 자동으로 복사한다.

이 예제의 `int`는 값이 복사된다. 포인터 멤버가 있다면 주소가 복사되므로 두 포인터가 같은 객체를 가리킬 수 있다.

### 빈 본문으로 직접 구현하면 어떻게 될까?

```cpp
Player(const Player& other) {}
```

처음 프로그램의 `Player(const Player& other) = default;` 한 줄을 위 코드로 교체하고 같은 `main()`을 실행했더니 이번에는 `100 50`이 출력됐다.

| 복사 생성자 | b.health | b.mana |
|---|---:|---:|
| `Player(const Player& other) = default;` | 30 | 10 |
| `Player(const Player& other) {}` | 100 | 50 |

빈 본문으로 작성한 생성자에서는 `other`의 값을 어디에도 사용하지 않는다. 따라서 앞서 배운 멤버 초기화 규칙에 따라 선언 옆에 작성한 초기값이 사용된다.

> `= default`는 컴파일러가 해당 함수에 대해 C++에서 정해 놓은 기본 동작을 구현하도록 요청하는 문법이다.

다음과 같은 일반 생성자에는 사용할 수 없다.

```cpp
Player(int health) = default; // 컴파일 오류
```

매개변수와 멤버의 이름이 같아도 둘을 연결하는 규칙은 없으므로 개발자가 직접 구현해야 한다.

기본 생성자와 복사 생성자는 **특수 멤버 함수**에 속한다. 소멸자, 복사 대입 연산자, 이동 생성자, 이동 대입 연산자도 이 그룹에 속한다. 객체가 자원을 직접 소유한다면 [멤버별 복사](../06-복사와-자원-관리/06-01-멤버별-복사와-소유권.md)만으로도 각 객체가 자원을 안전하게 관리할 수 있는지 확인해야 한다.

### 참고｜기본 생성자의 `= default`와 `{}`는 완전히 동일할까?

멤버에 별도의 초기값이 없다면 객체 생성 방식에 따라 차이가 발생할 수 있다.

```cpp
class Player {
public:
    int health;

    Player() = default;
};
```

위 생성자를 `Player() {}`로 변경했을 때의 `health` 값을 비교하면 다음과 같다.

| 객체 생성 방식 | `Player() = default;` | `Player() {}` |
|---|---|---|
| `Player player;` | 초기화되지 않음 | 초기화되지 않음 |
| `Player player{};` | 0 | 초기화되지 않음 |

C++20에서 함수 내부의 일반 지역 객체를 기준으로 한다. `Player player{};`는 여기서 **값 초기화**를 수행한다. 최초 선언에 `= default`를 쓴 쪽은 기본 생성자를 호출하기 전에 객체를 0으로 초기화한다. 직접 본문을 작성한 `Player() {}` 쪽은 이 단계를 건너뛴다.

두 방식 모두에서 체력을 0으로 시작하려면 멤버 선언 시 초기값을 명시하면 된다.

```cpp
int health{0};
```

---

## 빠른 복습 · 기본 구현과 빈 본문

### 1. 기본 생성자가 없어지는 경우

기본 생성자는 인자 없이 호출할 수 있다. `Health(int limit)`만 선언하면 컴파일러는 기본 생성자를 따로 선언하지 않는다. 인자 없이도 만들려면 `Health() = default;`로 요청하거나 `limit`에 기본값을 줄 수 있다.

`Health();`만 쓰면 선언만 남는다. 이 생성자를 호출하면 정의가 필요하다.

### 2. 복사 생성자 한 줄의 차이

![원본의 현재 체력과 마나 30과 10은 기본 복사 생성자로 복사된다. 직접 작성한 빈 복사 생성자에서는 선언 옆의 초기값 100과 50이 쓰인다.](images/05-02-copy-constructor.png)

선언 옆의 체력과 마나는 100, 50이고 저장 시점의 수치는 30, 10이다. `Player b = a;`에서 어떤 값이 남을까?

| 복사 생성자 | b의 체력과 마나 | 이유 |
| --- | --- | --- |
| `Player(const Player&) = default;` | 30, 10 | 원본의 각 멤버로 초기화한다. |
| `Player(const Player&) {}` | 100, 50 | 원본을 쓰지 않아 선언 옆의 초기값이 적용된다. |

`= default`는 이런 특수 멤버 함수의 기본 구현을 요청한다. 일반 생성자 `Player(int)`의 동작을 자동으로 만들어 주지는 않는다.

### 3. 빈 중괄호가 항상 0을 보장할까?

초기값 없는 `int health;`만 가진 지역 객체를 `Player p{};`로 만들면 첫 선언에 `Player() = default;`를 쓴 경우는 0, `Player() {}`를 쓴 경우는 미초기화다. `Player p;`는 둘 다 미초기화다. 항상 0으로 시작하려면 `int health{0};`로 적는다.

---

## 참고 자료

- [참고한 강의 · 05. 클래스와 객체의 수명](https://resonant-exception-448.notion.site/05-4417519ce7cb80ce8bcff070de077284)
- [C++ 표준 초안 · 기반 클래스와 멤버의 초기화 순서](https://eel.is/c++draft/class.base.init)
- [C# 언어 사양 · 클래스와 인스턴스 생성자](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)

[← 05-01. 클래스와 생성자](05-01-클래스와-생성자.md) · [전체 목차](../../README.md) · [05-03. 집합체 →](05-03-집합체와-초기화.md)
