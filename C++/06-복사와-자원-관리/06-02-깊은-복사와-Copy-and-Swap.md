# [C++ 게임 개발] 06-02. 깊은 복사와 Copy-and-Swap — 복사에 실패하면 기존 물약은 남을까?

새로 불러올 인벤토리에 물약 다섯 개, 현재 인벤토리에 한 개가 있다. 다섯 개를 복사하던 도중 메모리를 확보하지 못했다. 실패 안내를 닫았을 때 원래 가지고 있던 한 개는 그대로일까?

## 먼저 비우고 다시 채우면?

두 슬롯을 가진 인벤토리의 복사 대입 연산자를 다음 순서로 작성한다고 가정해 보자. 아래는 실패 원인을 읽기 위한 코드 조각이다.

```cpp
// 잘못된 대입 순서
delete[] counts;
counts = new int[2]{other.counts[0], other.counts[1]};
```

두 가지 조건을 따로 대입해 봤다.

1. `bag = bag;`이라면 `other`도 바로 bag이다. 첫 줄에서 원본을 지우고 둘째 줄에서 그 원본을 읽는다.
2. 다른 인벤토리를 대입해도 `new`가 실패해 `std::bad_alloc` 예외를 던지면 둘째 줄의 대입은 완료되지 않는다. 첫 줄에서 해제한 주소가 counts에 남아 있다.

`if (this == &other) return *this;`를 맨 앞에 붙이면 첫 번째 문제는 피할 수 있다. 두 번째 문제를 해결하려면 **실패할 수 있는 작업을 먼저 끝내고 나서 기존 상태를 교체**해야 한다.

## 복사본을 하나 더 만드는 이유

배열을 직접 소유하는 과정을 보려고 일부러 두 칸도 동적으로 할당했다. 아래 프로그램 전체를 한 파일로 빌드한다.

```cpp
#include <iostream>
#include <new>
#include <utility>

class Inventory {
    int* counts;

public:
    explicit Inventory(int potions) : counts{new int[2]{potions, 2}} {}

    ~Inventory() {
        delete[] counts;
    }

    Inventory(const Inventory& other)
        : counts{new int[2]{other.counts[0], other.counts[1]}} {}

    void Swap(Inventory& other) noexcept {
        std::swap(counts, other.counts);
    }

    Inventory& operator=(const Inventory& other) {
        Inventory temp(other);
        Swap(temp);
        return *this;
    }

    void Drink() { if (counts[0] > 0) --counts[0]; }
    int Potions() const { return counts[0]; }
};

int main() {
    Inventory saved{5};
    Inventory copy = saved;
    copy.Drink();
    std::cout << saved.Potions() << ' ' << copy.Potions() << '\n';

    Inventory current{1};
    current = saved;
    current.Drink();
    current = current;
    std::cout << saved.Potions() << ' ' << current.Potions() << '\n';
}
```

```text
5 4
5 4
```

복사 생성자는 새 배열을 할당해 두 정수를 복사한다. 첫 줄의 출력에서 copy가 물약을 마셔도 saved에는 다섯 개가 남았다. 복사 대입도 이 생성자를 다시 쓴다. `current = saved;` 한 줄에만 집중해 보자.

| 시점 | saved | current | temp |
| --- | --- | --- | --- |
| 진입 | A에 5개 | B에 1개 | 아직 없음 |
| `Inventory temp(other);` | A에 5개 | B에 1개 | C에 5개 |
| `Swap(temp);` | A에 5개 | C에 5개 | B에 1개 |
| 함수 복귀 | A에 5개 | C에 5개 | 소멸하며 B 해제 |

A, B, C는 서로 다른 배열이다. `std::swap`은 여기서 포인터 두 개의 값만 교환한다. temp가 기존 공간 B를 넘겨받으므로 함수에서 나갈 때 B를 한 번 정리한다. 이 패턴을 **Copy-and-Swap**이라고 한다.

자기 대입에서도 temp를 만들 때까지 원래 배열을 건드리지 않는다. 그래서 마지막 `current = current;` 뒤에 수량이 유지된다. 다만 배열의 주소까지 유지되는 것은 아니다. 기존 원소를 가리키던 포인터는 다시 얻어야 한다.

## 할당 실패를 직접 재현하면?

컴퓨터의 메모리를 소진하지 않고도 실패 경로를 확인할 수 있다. 위 클래스의 복사 생성자와 main만 다음 두 블록으로 각각 교체한다. 복사 생성자를 만들 때 항상 예외를 던지는 실험용 코드다.

```cpp
Inventory(const Inventory&) : counts{nullptr} {
    throw std::bad_alloc{};
}
```

```cpp
int main() {
    Inventory saved{5};
    Inventory current{1};
    try {
        current = saved;
    } catch (const std::bad_alloc&) {
        std::cout << "failed " << current.Potions() << ' '
                  << saved.Potions() << '\n';
    }
}
```

출력은 `failed 1 5`다. `throw`가 실행되면 정상 진행을 멈추고, 이 예외를 처리할 `catch`로 제어가 넘어간다. 이번에는 temp의 생성이 완료되지 않아서 `Swap`에 도달하지 못했다. **대입 대상인 current가 한 개를 그대로 갖고 있다.** 이처럼 연산에 실패해도 이전 상태를 보존하는 성질을 강한 예외 보장이라고 한다.

`noexcept`는 함수 밖으로 예외를 내보내지 않겠다는 약속이다. 여기서 교환이 안전한 이유는 정수 포인터 두 개를 교환할 때 예외가 발생하지 않기 때문이다. 예외를 던지는 코드에 표시만 붙이면 밖으로 예외가 나가려는 순간 프로그램이 종료된다.

복사 생성자에서 여러 자원을 순서대로 할당하는 경우도 생각해 보자. 완성되지 못한 객체 자체의 소멸자는 실행되지 않는다. 이미 생성이 끝난 멤버는 정리되므로, 각 자원을 RAII 멤버가 맡게 하면 중간 실패 처리도 단순해진다.

## 모든 복사 대입에 이 방식을 쓸까?

현재 배열의 용량이 충분해도 위 코드는 새 배열을 만들고 기존 배열을 해제한다. 두 칸이 항상 고정이라면 `std::array<int, 2>`, 슬롯 수가 달라진다면 `std::vector<int>`를 멤버로 쓰는 편이 간단하다.

---

## 빠른 복습 · 깊은 복사와 Copy-and-Swap

### 1. 두 인벤토리의 수량을 따로 바꾸려면

깊은 복사는 새 배열을 만들고 원소를 복사한다. 복사본에서 물약을 마시면 원본에는 5개, 복사본에는 4개가 남는다. 대입에서는 받는 쪽이 이미 소유한 배열도 정리해야 한다.

### 2. `current = saved;`의 처리 순서

![복사 후 current는 B, temp는 C를 소유한다. 교환 후 current가 C를 갖고 temp가 B를 해제한다. saved의 A는 유지된다.](images/06-02-copy-and-swap.png)

대입 연산자의 매개변수 `other`는 저장본 `saved`를 가리킨다.

| 단계 | current | temp |
| --- | --- | --- |
| 시작 | 기존 배열 B에 1개 | 아직 없음 |
| `Inventory temp(other);` | B에 1개 유지 | 저장본 A를 복사한 새 배열 C에 5개 |
| `Swap(temp);` | C에 5개 | B에 1개 |
| 함수 복귀 | C를 계속 소유 | 소멸자가 B를 해제 |

`saved`는 계속 A를 소유한다. 자기 대입도 원본이 살아 있을 때 먼저 복사하므로 수량은 유지된다. 기존 원소 주소는 달라질 수 있다.

### 3. 복사가 실패하면

먼저 지우면 자기 대입에서 원본을 잃고 할당 실패 시 기존 값도 잃는다. 위 순서에서는 복사 도중 예외가 나면 교환 전에 멈춰 **current 1개, saved 5개**가 남는다. 예외를 던지지 않는 교환 덕분에 강한 예외 보장이 성립한다.

`noexcept`는 예외가 밖으로 나가지 않는다는 약속이다. Copy-and-Swap은 기존 공간을 재사용할 수 있어도 새 배열을 만드는 비용이 든다.

---

## 참고 자료

- [C++ 프로그래밍 강의 · 06. 복사와 자원 관리](https://resonant-exception-448.notion.site/06-Rule-of-3-5-0-4417519ce7cb8025ac64ef481bca60b7)
- [Microsoft Learn · 예외 안전성 설계](https://learn.microsoft.com/en-us/cpp/cpp/how-to-design-for-exception-safety?view=msvc-170)
- [C++ Core Guidelines · 교환 함수와 예외](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-swap-fail)

[← 06-01. 멤버별 복사와 소유권](06-01-멤버별-복사와-소유권.md) · [전체 목차](../../README.md) · [06-03. Rule of Three·Five·Zero →](06-03-Rule-of-Three-Five-Zero.md)
