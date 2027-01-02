# [C++ 게임 개발] 06-03. Rule of Three·Five·Zero — 복사 코드를 지워도 괜찮을까?

앞 편의 Inventory에는 배열을 정리하는 소멸자, 새 배열을 만드는 복사 생성자, 기존 배열을 교체하는 복사 대입 연산자가 있었다. 세 함수를 지우면서도 저장본을 독립적으로 유지하려면 무엇을 바꿔야 할까?

## 직접 복사 코드를 쓰지 않아도 되는 경우

Unity에서 저장할 데이터만 묶으려고 C#의 `struct`를 썼다면 어떨까? 수량 목록을 넣고 구조체를 복사한 뒤 원본에서 물약 한 개를 마셔 보자.

```csharp
using System;
using System.Collections.Generic;

struct Inventory
{
    public List<int> Counts;
}

class Program
{
    static void Main()
    {
        Inventory original = new Inventory { Counts = new List<int> { 5, 2 } };
        Inventory saved = original;
        original.Counts[0]--;
        Console.WriteLine($"{original.Counts[0]} {saved.Counts[0]}");
    }
}
```

출력은 `4 4`다. 두 구조체의 `Counts` 필드에는 같은 목록을 가리키는 참조가 하나씩 들어 있다. 구조체를 복사할 때 그 참조도 복사했으므로, 한쪽에서 목록의 첫 수량을 바꾸면 양쪽에서 4를 읽는다. `Inventory saved = original;` 바로 다음에 `saved.Counts = new List<int>(original.Counts);`를 한 줄 추가하면 정수들을 새 목록에 담게 되어 `4 5`가 나온다.

그렇다면 C++의 `struct`에 벡터를 넣으면 어느 결과가 나올까?

```cpp
#include <iostream>
#include <vector>

struct Inventory {
    std::vector<int> counts;
};

int main() {
    Inventory original{{5, 2}};
    Inventory saved = original;
    original.counts[0] -= 1;
    Inventory restored;
    restored = saved;
    std::cout << original.counts[0] << ' ' << saved.counts[0] << ' '
              << restored.counts[0] << '\n';
}
```

출력은 `4 5 5`다. `std::vector<int>`는 복사할 때 각 정수를 별도 공간에 담는다. 그래서 original에서 하나를 소비해도 saved에는 5개가 남고, saved를 대입한 restored에서도 5개를 읽는다.

[06-01의 포인터 멤버](06-01-멤버별-복사와-소유권.md)까지 떠올리면 복사할 때 확인할 것이 하나 더 보인다. **바깥 객체가 두 개 생긴 뒤에도 안에서 함께 쓰는 데이터가 있는가?** 정수 벡터라면 수량이 두 벌 생긴다. 같은 아이템을 가리키는 포인터를 복사했다면 그 아이템은 여전히 하나다.

## 세 가지 규칙을 선택하는 기준

| 관례 | 검토할 함수 | 적용 상황 |
| --- | --- | --- |
| Rule of Three | 소멸자, 복사 생성자, 복사 대입 | 자원을 직접 정리하는 타입의 복사 의미를 결정할 때 |
| Rule of Five | 위 세 개와 이동 생성자, 이동 대입 | 기존 자원을 넘겨받는 동작까지 설계할 때 |
| Rule of Zero | 위 다섯 함수의 동작을 멤버 타입에 맡긴다. | 멤버 타입이 필요한 정리·복사·이동을 책임질 때 |

이 숫자는 검토 범위를 나타낸다. 파일처럼 복사가 부적절한 자원은 복사 연산을 금지할 수 있다.

앞 편에서 직접 구현한 세 함수가 Rule of Three의 예다. 위의 벡터 버전은 Rule of Zero를 따른다. Inventory에서 직접 작성한 소멸자와 복사·이동 연산은 모두 합쳐 **0개**다. 내부에서는 벡터의 복사와 소멸이 그대로 일어난다.

그렇다면 시작 수량을 정하는 기본 생성자를 직접 써도 될까? 기본 생성자는 [05-02](../05-클래스와-객체의-수명/05-02-default와-기본-구현.md)에서 배운 특수 멤버 함수이지만 위 다섯 개에는 포함되지 않는다. 예를 들어 Inventory 안에 `Inventory() : counts{5, 2} {}`를 추가해도 Rule of Zero를 따른다. 이때는 [05-03에서 본 집합체 조건](../05-클래스와-객체의-수명/05-03-집합체와-초기화.md)이 달라지므로 main의 첫 줄도 `Inventory original{};`로 바꿔야 한다.

수량 칸이 몇 개인지는 `counts.size()`로 알아낼 수 있다. 별도의 `count` 멤버까지 두면 벡터를 수정할 때마다 두 수치를 일치시켜야 할 책임이 생긴다.

## 복사할 수 없다면 이동은 가능할까?

저장본처럼 두 벌이 필요한 경우도 있지만 전투 서버 연결처럼 같은 자원을 두 소유자가 동시에 닫으면 곤란한 경우도 있다. 정수 하나를 단독 소유하는 작은 타입으로 이동 후 누가 몇 번 ID를 갖는지 확인해 보자.

```cpp
#include <iostream>
#include <memory>
#include <utility>

class Ticket {
    std::unique_ptr<int> id;

public:
    explicit Ticket(int value) : id{std::make_unique<int>(value)} {}
    Ticket(const Ticket&) = delete;
    Ticket& operator=(const Ticket&) = delete;
    Ticket(Ticket&&) noexcept = default;
    Ticket& operator=(Ticket&&) noexcept = default;
    ~Ticket() = default;

    bool HasId() const { return id != nullptr; }
    int IdOr(int fallback) const { return id ? *id : fallback; }
};

int main() {
    Ticket lobby{7};
    // Ticket copy = lobby;  // 복사 금지
    Ticket battle = std::move(lobby);
    Ticket result{8};
    result = std::move(battle);
    std::cout << lobby.HasId() << ' ' << battle.HasId() << ' '
              << result.HasId() << '\n';
    std::cout << result.IdOr(-1) << '\n';
}
```

```text
0 0 1
7
```

첫 줄에서 ID가 남은 객체는 result 하나다. 그런데 result는 원래 8을 갖고 있었다. `IdOr(-1)`은 ID가 있으면 그 값을, 비어 있으면 -1을 돌려준다. 두 번째 줄의 7을 보고 lobby에서 출발한 값이 result까지 옮겨 왔음을 확인했다. `std::make_unique<int>(7)`은 값이 7인 정수의 소유권을 반환한다. `std::unique_ptr`는 그 소유권을 단독으로 관리한다.

- `= delete`로 선언한 두 함수는 호출할 수 없다. 동적 메모리를 해제하는 `delete p`와 쓰임이 다르다.
- `Ticket&&`를 받는 두 함수가 이동 생성자와 이동 대입 연산자다. `std::move`는 기존 객체를 이동 연산에 넘길 수 있게 표현한다. 실제 소유권 이전은 여기서 기본 생성된 이동 함수가 멤버의 이동 연산을 호출할 때 일어난다.
- result는 대입 전에 갖고 있던 8의 공간을 정리하고 7의 소유권을 받는다. 원래 소유자가 비었다고 말할 수 있는 이유는 이 멤버가 `unique_ptr`이기 때문이다. 모든 타입에서 이동 후 같은 결과를 기대할 수는 없다.

### 다섯 줄을 전부 지워 보면

위 클래스에서 복사 두 줄, 이동 두 줄, 소멸자 한 줄을 **모두** 지우고 다시 실행해도 결과는 같다. `unique_ptr`가 복사를 허용하지 않으므로 이를 멤버로 가진 Ticket의 암시적 복사도 사용할 수 없다. 이동은 멤버가 제공해 준다.

그렇다면 소멸자 `~Ticket() = default;` 한 줄만 다시 넣으면 어떨까? 사용자가 소멸자를 선언하면 컴파일러는 이동 생성자와 이동 대입 연산자를 암시적으로 선언하지 않는다. 이 예제에서는 복사로 대체할 수도 없어서 이동 코드가 컴파일되지 않는다. [05-02의 기본 구현](../05-클래스와-객체의-수명/05-02-default와-기본-구현.md)을 읽을 때 선언 자체가 갖는 효과도 살펴봐야 하는 이유다.

반대로 [06-02](06-02-깊은-복사와-Copy-and-Swap.md)에서 `int*`로 배열을 직접 소유한 Inventory에 이동을 덧붙이면서 무심코 `= default`를 쓰면 주소만 복사되고 이전 소유자의 포인터가 저절로 비워지지 않는다. [이동](../11-Value-Category와-Move.md)을 직접 구현한다면 넘겨주는 쪽의 상태와 받는 쪽의 기존 자원도 정리해야 한다. Ticket은 이 처리를 [스마트 포인터](../13-스마트-포인터.md)에 맡겼다.

## 처음의 저장본에 어떤 정보를 남길까?

아이템 정의를 여러 인벤토리가 공유하면서 수량만 따로 저장할 수도 있다. 그 경우에는 안정적인 아이템 ID와 개수를 복사하면 된다. 반면 강화 단계처럼 각 아이템마다 변하는 값이 있다면 그 상태까지 따로 기록해야 한다. 정수 두 칸은 예제의 해법이었고, 복사의 범위는 **저장 이후에 무엇이 독립적으로 바뀌어야 하는가**로 결정했다.

Unreal에서도 수량처럼 값인 데이터는 `USTRUCT`와 `TArray`로 관리할 수 있다. UObject 자체를 복제하는 요구와 그 객체를 가리키는 포인터를 복사하는 요구는 구분해야 한다.

---

## 빠른 복습 · 자원 관리 함수와 소유권 이동

### 1. 구조체를 복사한 뒤 수량을 줄이면

원본과 저장본을 모두 5개로 시작해 원본에서 하나를 소비한다.

| 수량 필드 | 원본 / 저장본 | 이유 |
| --- | --- | --- |
| C# `struct`의 `List<int>` | 4 / 4 | 목록 참조를 복사한다. |
| C#에서 목록도 새로 복사 | 4 / 5 | 정수들을 새 목록에 담는다. |
| C++ `std::vector<int>` | 4 / 5 | 벡터가 각 정수를 복사한다. |

포인터를 담은 벡터는 주소를 복사한다. 저장 후 독립적으로 바뀌어야 할 수량과 공유해도 되는 아이템 정의를 구분한다.

### 2. 직접 관리할 연산을 고르는 기준

- **Three** — 자원을 직접 해제한다면 소멸자, 복사 생성자, 복사 대입을 함께 검토한다.
- **Five** — 소유권을 옮길 때 이동 생성자와 이동 대입까지 검토한다. 복사를 금지할 수도 있다.
- **Zero** — 멤버가 자원을 관리하면 위 다섯 함수를 직접 작성하지 않아도 된다. 일반 기본 생성자를 작성할 수 있다.

### 3. Ticket의 ID는 어디에 남을까?

![lobby의 ID 7이 battle로 이동한 뒤 result로 넘어간다. result가 원래 소유하던 ID 8은 정리된다. 마지막에는 result만 7을 갖는다.](images/06-03-move-ticket.png)

`std::move`는 이동 연산을 선택할 수 있게 하고 실제 소유권은 `unique_ptr`의 이동 연산이 넘긴다. `lobby → battle → result`로 옮기면 앞의 둘은 비고 result는 기존 8을 정리하고 **7**을 갖는다.

이 Ticket은 다섯 함수를 모두 생략해도 복사는 금지되고 이동은 가능하다. 소멸자만 `= default`로 선언하면 암시적 이동이 막힌다. 원시 포인터의 기본 이동은 주소를 복사하므로 원래 포인터가 저절로 비지 않는다.

---

## 참고 자료

- [C++ 프로그래밍 강의 · 06. 복사와 자원 관리](https://resonant-exception-448.notion.site/06-Rule-of-3-5-0-4417519ce7cb8025ac64ef481bca60b7)
- [Microsoft Learn · C# 값 타입과 참조 타입 필드](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types)
- [C++ Core Guidelines · 기본 연산과 자원 관리](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-zero)
- [C++20 표준 초안 · 생성](https://timsong-cpp.github.io/cppwp/n4861/class.copy.ctor) · [대입](https://timsong-cpp.github.io/cppwp/n4861/class.copy.assign)

[← 06-02. 깊은 복사와 Copy-and-Swap](06-02-깊은-복사와-Copy-and-Swap.md) · [전체 목차](../../README.md) · [07-01. 좌표의 덧셈과 대입 →](../07-연산자-오버로딩/07-01-좌표의-덧셈과-대입.md)
