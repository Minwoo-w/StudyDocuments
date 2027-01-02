# [C++ 게임 개발] 05-04. `explicit` — 정수가 어떻게 객체로 변환될까?

`ShowHealth(100);`을 호출했는데 화면에 체력을 표시하기도 전에 생성자가 실행된다. 매개변수가 `Health` 객체를 요구할 때 정수 하나가 어떻게 그 자리에 들어갈 수 있을까?

## `explicit`이 없으면 정수 100이 어떻게 Health가 될까?

`Health(int limit)`이라는 생성자가 있다고 하자. C#에서 이 생성자 하나만 작성한 경우라면 Health를 받는 메서드에 100을 바로 전달할 수 없다. C++에서는 어떤 일이 벌어질까?

```cpp
#include <iostream>

class Health {
    int current;
public:
    Health(int limit) : current{limit} {
        std::cout << "Health created\n";
    }
    int Get() const { return current; }
};

void ShowHealth(const Health& hp) {
    std::cout << hp.Get() << '\n';
}

int main() {
    ShowHealth(100);
}
```

ShowHealth는 읽기 전용 Health 참조를 받는다. 그런데 호출부에 Health를 직접 만든 줄이 없는데도 다음 두 줄이 출력된다.

```text
Health created
100
```

컴파일러는 인자 100의 타입인 int에서 매개변수가 요구하는 Health로 가는 변환 경로를 찾는다. 이때 `Health(int)`를 사용할 수 있어 **임시 Health 객체를 생성하고 그 객체에 참조를 연결**한다. 이 호출에서는 임시 객체가 세미콜론까지 살아 있다가 파괴된다. `ShowHealth(Health{100});`처럼 읽으면 그동안 보이지 않던 생성 시점이 드러난다.

## `explicit`을 붙이면 어떤 코드가 달라질까?

이번에는 생성자 선언 앞에 `explicit`을 붙이고, 출력문을 덜어 낸 뒤 여러 호출 형태를 비교한다. 이 키워드는 생성자를 통한 암시적 변환을 제한한다. 타입을 직접 지정해 Health를 만드는 코드는 그대로 쓸 수 있다.

```cpp
class Health {
    int current;
public:
    explicit Health(int limit) : current{limit} {}
    int Get() const { return current; }
};

int ReadHealth(const Health& hp) {
    return hp.Get();
}

int main() {
    Health a{100};
    Health b(100);
    // Health c = 100;
    // Health d = {100};
    Health e = Health{100};
    Health f = a;

    // ReadHealth(100);

    return ReadHealth(Health{100}) == 100 ? 0 : 1;
}
```

| 표현 | `Health(int)` | `explicit Health(int)` | 이유 |
| --- | --- | --- | --- |
| `Health a{100};` | 가능 | 가능 | 타입을 지정한 직접 목록 초기화 |
| `Health b(100);` | 가능 | 가능 | 직접 초기화 |
| `Health c = 100;` | 가능 | 불가 | int에서 Health로 암시적 변환이 필요 |
| `Health d = {100};` | 가능 | 불가 | 복사 목록 초기화에서 explicit 생성자가 선택되면 오류 |
| `Health e = Health{100};` | 가능 | 가능 | 오른쪽에서 이미 Health를 직접 만듦 |
| `Health f = a;` | 가능 | 가능 | 같은 타입의 복사 생성자를 사용 |
| `ReadHealth(100)` | 가능 | 불가 | 호출자가 정수만 전달 |
| `ReadHealth(Health{100})` | 가능 | 가능 | 호출자가 Health를 직접 생성 |

이 표에서 특히 눈에 띄는 두 줄은 `Health a{100};`과 `Health d = {100};`이다. 둘 다 중괄호를 썼지만 두 번째는 복사 목록 초기화다. 반대로 `Health e = Health{100};`에는 등호가 있어도 허용된다. 등호 유무만 외우기보다 **정수가 Health로 바뀌는 위치에 직접 생성하겠다는 표현이 있는지**를 살펴보면 이해하기 쉽다.

위 코드에서 `Health f = a;`가 가능한 이유도 같다. 복사를 제한하고 싶다면 `Health(const Health&) = delete;`로 복사 생성자를 따로 금지해야 한다. 복사 대입은 또 다른 연산이다.

### 매개변수가 두 개여도 문제가 될까?

`Health(int current, int maximum = 100)`처럼 뒤쪽 매개변수에 기본값이 있으면 정수 하나로도 생성할 수 있다. 이 경우도 explicit이 없으면 `ReadHealth(30)`에서 임시 객체가 만들어질 수 있다.

`Health(int current, int maximum)`처럼 두 인자가 모두 필요한 생성자에도 explicit이 의미가 있다. `ReadHealth({30, 100})`처럼 목록을 넘기는 호출을 제한하면서 `ReadHealth(Health{30, 100})`은 허용할 수 있다. 이때 30이 현재 체력이고 100이 최대 체력이라는 해석은 생성자 설계가 정한다.

### C#의 explicit과 이름이 같은데 역할도 같을까?

C#에서 int를 받는 생성자를 작성하면 `new Health(100)`으로 생성할 수 있다. 정수에서 Health로 가는 변환을 추가로 제공하려면 타입에 변환 연산자를 정의한다.

```csharp
public class Health
{
    public int Current { get; private set; }

    public Health(int limit) { Current = limit; }

    public static explicit operator Health(int value)
    {
        return new Health(value);
    }
}

class Program
{
    static void Main()
    {
        Health a = new Health(100);
        Health b = (Health)100;
        // Health c = 100;
    }
}
```

위 C# 코드에서 `(Health)100`을 가능하게 한 부분은 `explicit operator Health`다. 이 연산자를 `implicit operator Health`로 바꾸면 `Health c = 100;`도 가능하다.

| 의도 | C# | C++ |
| --- | --- | --- |
| 값을 받아 객체를 직접 만든다 | `new Health(100)` | `Health{100}` |
| 정수의 자동 변환을 허용한다 | `implicit operator Health`를 정의 | 이 예제의 `Health(int)` 생성자를 제공 |
| 호출부에서 변환 의도를 표시하게 한다 | 생성자만 제공하거나 필요하면 `explicit operator`도 정의 | 생성자에 `explicit` 지정 |

체력, 마나, 경험치가 모두 int라면 `ReadHealth(mana)`도 정수 하나로 Health를 만들 수 있는 한 컴파일될 수 있다. 생성자에 explicit을 붙이면 호출부에서 `Health{mana}`라고 적어야 한다. 이 표기가 마나를 체력으로 쓰는 논리 오류까지 검사하지는 않지만, 리뷰할 때 어떤 변환을 의도했는지 드러낸다. 음수나 최대치 초과를 막는 규칙은 별도로 구현해야 한다.

## 두 규칙을 한 클래스에 적용하면

[05-01의 체력 예제](05-01-클래스와-생성자.md)에 최대 체력은 최소 1이라는 조건을 추가했다. maximum은 생성 후 바뀌지 않도록 const로 선언하고, current는 보정된 maximum에서 시작한다.

```cpp
class Health {
    const int maximum;
    int current;
public:
    explicit Health(int limit)
        : maximum{limit > 0 ? limit : 1}, current{maximum} {}

    int Get() const { return current; }
};

int main() {
    Health normal{100};
    Health corrected{-5};
    return normal.Get() == 100 && corrected.Get() == 1 ? 0 : 1;
}
```

`Health corrected{-5};`에서 explicit이 허용하는 것은 호출부에 타입을 적어 직접 생성한 부분이다. -5가 1이 된 것은 maximum의 초기화 식 때문이다. 마지막으로 current가 1을 읽을 수 있는 이유는 maximum이 먼저 선언되어 있기 때문이다.

---

## 빠른 복습 · 정수를 Health로 바꿀 수 있는 곳

### 1. 생성자가 호출된 이유

`ShowHealth(100)`을 호출했더니 `Health created` 다음에 `100`이 찍혔다. 매개변수는 `const Health&`다. `Health(int)`에 `explicit`이 없어 정수로 임시 객체를 만든 뒤 참조를 연결할 수 있었다.

### 2. explicit Health(int)를 선언한 경우

![explicit Health(int)가 있으면 ReadHealth에 정수 100만 넘길 수 없다. Health를 직접 생성한 경우 const Health 참조에 연결된다.](images/05-04-explicit-conversion.png)

| 호출 또는 초기화 | 결과 | 이유 |
| --- | --- | --- |
| `Health a{100};`, `Health b(100);` | 가능 | 직접 생성한다. |
| `Health c = 100;`, `ReadHealth(100)` | 불가 | 정수의 암시적 변환이 필요하다. |
| `Health d = {100};` | 불가 | 복사 목록 초기화에서 explicit 생성자가 선택된다. |
| `ReadHealth(Health{100})`, `Health e = Health{100};` | 가능 | 이미 Health를 만들었다. |

`Health f = a;`처럼 기존 객체를 복사하는 일은 복사 생성자가 담당한다. 두 인자를 받는 생성자도 `explicit`이면 `ReadHealth({30, 100})`처럼 목록만 넘기는 호출을 막을 수 있다.

### 3. C#에서 쓰던 explicit과 비교하기

C#의 `explicit operator Health`는 `(Health)100` 같은 명시적 변환을 정의한다. C++ 생성자의 `explicit`은 해당 생성자를 어떤 초기화에 사용할 수 있는지 제한한다.

`Health corrected{-5};`에서 -5를 1로 보정한 것은 `maximum`의 초기화 식이다. `explicit`은 입력값의 범위를 검사하지 않는다.

---

## 참고 자료

- [참고한 강의 · 05. 클래스와 객체의 수명](https://resonant-exception-448.notion.site/05-4417519ce7cb80ce8bcff070de077284)
- [C++ 표준 초안 · 변환 생성자와 explicit](https://eel.is/c++draft/class.conv.ctor)
- [Microsoft Learn · C# 사용자 정의 변환 연산자](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/user-defined-conversion-operators)

[← 05-03. 집합체](05-03-집합체와-초기화.md) · [전체 목차](../../README.md) · [05-05. friend와 접근 권한 →](05-05-friend와-접근-권한.md)
