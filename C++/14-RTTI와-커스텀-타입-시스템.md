# [C++ 게임 개발] 14. RTTI와 커스텀 타입 시스템 — 지금 부딪힌 객체는 어떤 타입일까?

충돌 함수는 공통 타입인 Entity를 받는다. 코인을 주웠을 때만 점수를 읽고 싶다면 ‘정확히 Coin인가?’와 ‘Coin으로 다룰 수 있는가?’는 다른 질문이다. Coin을 상속한 BonusCoin이 차이를 보여 준다.

## 실제 타입과 변환 가능성

RTTI는 실행 중 타입 정보를 사용하는 기능이다. 가상 함수가 있는 다형적 타입의 객체를 참조로 받으면 `typeid`로 실제 타입을 확인할 수 있다. `dynamic_cast`는 대상 타입으로 안전하게 변환할 수 있는지 검사한다. C#의 `GetType() == typeof(Coin)`과 `is Coin`을 떠올려 보자.

```cpp
#include <typeinfo>

struct Entity { virtual ~Entity() = default; };
struct Coin : Entity { int value = 10; };
struct BonusCoin : Coin {};

int main() {
    BonusCoin bonus;
    Entity* hit = &bonus;
    bool exact = typeid(*hit) == typeid(Coin);
    Coin* coin = dynamic_cast<Coin*>(hit);
    return !exact && coin && coin->value == 10 ? 0 : 1;
}
```

`typeid(*hit)`의 결과는 BonusCoin에 해당한다. 따라서 exact는 거짓이다. BonusCoin 안에는 공개 상속한 Coin 부분이 있으므로 포인터 변환은 성공한다. `typeid(hit)`라고 쓰면 포인터 표현식 자체의 타입을 묻게 된다.

포인터 변환은 실패 시 nullptr을 반환하고 참조 변환은 `std::bad_cast`를 던진다. 예제는 표준 RTTI를 활성화한 환경을 전제로 한다.

## 타입 표를 직접 만든다면

게임 편집기에서 타입 이름, 부모, 저장할 속성 목록을 조회하고 싶을 수 있다. 아래는 타입 이름과 부모만 기록한 최소 모델이다. `const Type* parent`는 부모 설명을 가리키고 최상위 타입은 부모가 없다. `&`로 비교하는 대상은 동일한 표에 등록한 항목의 주소다.

```cpp
struct Type {
    const char* name;
    const Type* parent;
};

bool IsA(const Type& actual, const Type& wanted) {
    for (const Type* t = &actual; t; t = t->parent) {
        if (t == &wanted) return true;
    }
    return false;
}

int main() {
    const Type entity{"Entity", nullptr};
    const Type coin{"Coin", &entity};
    const Type bonus{"BonusCoin", &coin};
    return IsA(bonus, coin) && !IsA(entity, coin) ? 0 : 1;
}
```

첫 검사는 BonusCoin에서 출발해 한 단계 위 Coin을 찾는다. 반대 방향으로 자식까지 찾지는 않는다. 이 예제는 단일 부모 관계만 표현한다. 실제 객체 메모리의 타입이나 다중 상속의 주소 조정까지 검증하지 않으므로 이 결과만 믿고 임의의 포인터를 변환할 수는 없다.

Unreal에서는 `GetClass()`, `IsA`, `Cast<T>`로 각각 클래스 정보 조회, 계통 확인, 객체 변환을 표현한다. 엔진의 리플렉션은 편집기와 직렬화에서도 속성 정보를 활용한다. 모든 타입에 공통된 행동을 시키는 목적이라면 먼저 가상 함수 하나로 처리할 수 있는지도 살펴보자.

## 생각해 볼 질문

BonusCoin도 수집하고 싶지만 일반 Coin만 통계에 넣고 싶다. 두 조건에 각각 어떤 검사를 쓰면 될까?

[참고한 강의 · 14. RTTI와 커스텀 타입 시스템](https://resonant-exception-448.notion.site/14-RTTI-4417519ce7cb80948becec3a07292dd3)
