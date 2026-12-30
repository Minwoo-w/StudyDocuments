# [C++ 게임 개발] 11. Value Category와 Move — std::move를 호출했는데 원본이 그대로인 이유

이름에 move가 들어가니 호출 즉시 데이터가 이동할 것 같다. 하지만 어떤 함수에 넘기는지에 따라 원본이 전혀 달라지지 않을 수도 있다.

## 변수의 타입과 식의 값 범주

`std::string`은 타입이다. **값 범주**는 그 객체를 가리키는 식을 어떻게 사용할 수 있는지 나타낸다. 이름을 쓴 `name`은 lvalue, 새 문자열을 만드는 `std::string{"A"}`는 prvalue, 기존 객체를 이동에 쓸 수 있도록 표현한 `std::move(name)`은 xvalue다. 뒤의 두 범주가 rvalue에 속한다.

고정된 타입에서 `const T&`는 읽기 전용 참조이고 `T&&`는 rvalue 참조다. 같은 이름의 후보가 있으면 어떤 함수가 선택되는지 살펴보자.

```cpp
#include <string>
#include <utility>

int Inspect(const std::string&) { return 1; }
int Inspect(std::string&&) { return 2; }

int main() {
    std::string name{"Rook"};
    int a = Inspect(name);
    int b = Inspect(std::move(name));
    bool unchanged = name == "Rook";
    std::string saved = std::move(name);
    name = "Bishop";
    return a == 1 && b == 2 && unchanged && saved == "Rook" ? 0 : 1;
}
```

Inspect는 번호만 돌려준다. 두 번째 함수가 선택돼도 name은 Rook이다. 반면 saved를 만드는 줄에서는 문자열의 **이동 생성자**가 호출된다. 이미 존재하는 saved에 대입하면 이동 대입 연산자가 후보가 된다. 이동한 뒤 표준 문자열은 유효하지만 구체적인 내용은 보장되지 않는다. 새 값을 대입하는 것은 가능하다.

## 이동이 복사보다 항상 저렴할까?

큰 버퍼를 소유한 타입은 주소와 크기를 넘겨 원소 전체의 복사를 피할 수 있다. 작은 문자열은 객체 내부의 짧은 버퍼를 사용할 수도 있다. 또 `std::move`를 const 객체에 적용하면 const가 남으므로 일반적인 `T&&` 이동 생성자가 받아들이지 못해 복사가 선택될 수 있다.

`noexcept`는 예외가 함수 밖으로 나가지 않는다는 약속이다. vector가 재할당할 때 이동 중 예외가 나면 이미 옮긴 원소를 복구하기 어렵다. 복사가 가능하고 이동이 예외를 던질 수 있으면 복사가 선택될 수 있다.

## 반환과 전달은 다르다

함수의 반환 타입이 `T`라면 `return T{};`는 결과 객체를 직접 만든다. 이름 있는 지역 객체의 `return result;`도 컴파일러가 결과 위치에 직접 만들 수 있다(NRVO). `return std::move(result);`처럼 바꾸면 이 최적화 조건을 잃는다.

한편 타입 T를 추론하는 `template<class T> void Send(T&& x)`에서 x는 전달 참조다. 이름 x를 그대로 쓰면 lvalue이므로 처음 받은 범주를 유지하려면 `std::forward<T>(x)`로 넘긴다. Unreal에서 보이는 `MoveTemp`도 이동을 허용하는 의도를 드러낸다.

## 생각해 볼 질문

두 번째 Inspect 안에서 다른 함수에 매개변수 이름을 그대로 넘기는 경우와 std::move를 붙이는 경우, 어느 오버로드가 선택될까?

[참고한 강의 · 11. Value Category와 Move](https://resonant-exception-448.notion.site/11-Value-Category-Move-4417519ce7cb80fba4f6d55a99450d70)
