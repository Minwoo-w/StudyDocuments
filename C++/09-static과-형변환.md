# [C++ 게임 개발] 09. static과 형변환 — 처치 횟수는 누가 기억하고 타입은 누가 확인할까?

두 플레이어의 처치 횟수가 항상 함께 증가한다. 점수를 기록한 함수에 `static`을 썼다면 먼저 선언 위치를 확인한다. 같은 키워드가 수명과 공유 범위에 서로 다른 영향을 준다.

## static을 읽는 네 위치

| 위치 | 효과 |
| --- | --- |
| 함수 안 지역 변수 | 실행이 선언에 처음 도달할 때 필요한 초기화를 수행하고 다음 호출에도 값을 유지한다. |
| 네임스페이스 범위의 함수·변수 | 내부 연결을 가져 그 번역 단위에서만 같은 이름으로 연결된다. |
| 클래스 데이터 멤버 | 객체마다 따로 두지 않고 클래스가 공유한다. |
| 클래스 멤버 함수 | this가 없다. 특정 객체에 접근하려면 객체를 전달받아야 한다. |

C#의 정적 필드와 메서드는 표의 아래 두 경우에 가깝다. C++의 함수 안 static은 함수 호출이 끝나도 상태가 유지된다.

```cpp
struct Score {
    int personal{};
    inline static int total{};
    static int NextId() {
        static int last{};
        return ++last;
    }
    void Kill() {
        ++personal;
        ++total;
    }
};

int main() {
    Score a, b;
    a.Kill();
    b.Kill();
    b.Kill();
    int first = Score::NextId();
    int second = Score::NextId();
    return a.personal == 1 && b.personal == 2 && Score::total == 3
        && first == 1 && second == 2 ? 0 : 1;
}
```

`inline static`은 공유 변수를 클래스 정의 안에서 초기화할 수 있게 한다. 게임을 재시작해 객체만 새로 만들면 personal은 0부터 시작하지만 total과 last는 이전 값을 유지할 수 있다. Unreal에서는 월드나 게임 인스턴스에 맞춘 수명이 필요할 때 해당 서브시스템을 고려할 수 있다.

## 캐스트가 확인하는 범위

형변환은 한 타입으로 표현한 값을 다른 타입으로 다루는 작업이다. `static_cast<float>(1) / 2`는 먼저 1을 실수로 바꿔 0.5를 얻는다. `static_cast<float>(1 / 2)`는 정수 계산이 끝난 0을 변환한다.

| 문법 | 확인할 조건 |
| --- | --- |
| `static_cast<T>(x)` | 허용된 명시적 변환인지 컴파일 시 검사한다. 기반 포인터에서 내려갈 때 실제 파생 타입을 검사하지 않는다. |
| `dynamic_cast<Scout*>(unit)` | 다형적 기반에서 실제 객체와 호환되는지 확인한다. 실패하면 포인터는 nullptr, 참조 변환은 std::bad_cast 예외다. |
| `const_cast<T*>(p)` | const 같은 한정자를 바꾼다. 처음부터 const였던 객체에 쓰면 정의되지 않은 동작이다. |
| `reinterpret_cast<T*>(p)` | 저수준 주소 변환을 표현한다. 변환이 허용돼도 그 타입으로 읽을 수 있다는 보장은 없다. |

Scout에서 Unit으로 올라가는 공개 상속 변환은 보통 암시적으로 된다. 반대로 여러 종류의 Unit 중 Scout만 찾을 때는 C#의 `as`처럼 실패를 처리할 수 있는 변환이 필요하다. Unreal의 UObject 계열에서는 엔진의 `Cast<T>`를 만난다.

## 생각해 볼 질문

한 판이 끝날 때 Score 객체만 전부 교체했다. 다음 판에서 어떤 값이 이어지고, 어느 값에 별도의 초기화가 필요할까?

[참고한 강의 · 09. static과 형변환](https://resonant-exception-448.notion.site/09-static-4417519ce7cb80aca69ff63262c5419f)
