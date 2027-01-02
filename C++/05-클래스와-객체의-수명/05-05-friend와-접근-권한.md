# [C++ 게임 개발] 05-05. friend와 접근 권한 — private인 체력을 외부 함수가 어떻게 읽을까?

앞 편에서 Health를 생성할 때 최대 체력을 보정했다. 이번 실험에서는 체력 70, 최대 체력 100으로 시작하도록 Health를 새로 정의한다. 캐릭터가 회복 물약을 마시면 최대 체력까지만 채워야 한다. 그런데 디버그 창에서도 현재 체력과 최대 체력을 나란히 보여 주고 싶다. 출력 함수 하나를 위해 두 필드를 모두 `public`으로 바꿔야 할까?

## 밖에서 요청할 일부터 정하면

```cpp
#include <iostream>

class Health {
    int current{70};
    int maximum{100};

public:
    void Heal(int amount) {
        if (amount <= 0) return;
        int missing = maximum - current;
        current += amount < missing ? amount : missing;
    }

    friend void Print(const Health& hp);
};

void Print(const Health& hp) {
    std::cout << hp.current << '/' << hp.maximum << '\n';
}

int main() {
    Health hero;
    Print(hero);
    hero.Heal(80);
    Print(hero);
    // hero.current = 150;  // 접근 불가
}
```

```text
70/100
100/100
```

hero는 체력이 30만큼 부족하다. `amount < missing ? amount : missing`은 요청량과 부족한 양 중 작은 쪽을 고른다. 물약을 쓰는 코드는 그 계산을 모르고도 `hero.Heal(80)`을 호출할 수 있다.

반면 Print는 두 필드의 이름을 직접 사용한다. `friend void Print(const Health& hp);` 한 줄을 지우고 빌드하면 MSVC에서 `C2248`이 발생한다. `class`의 첫 부분은 기본적으로 `private`이라 외부 함수가 접근할 수 없기 때문이다.

## 클래스 안에 선언했는데 왜 `hero.Print()`로 부를 수 없을까?

`friend` 선언은 지정한 함수에 비공개 멤버를 사용할 권한을 준다. 위의 Print는 여전히 클래스 밖에 속하는 일반 함수다. `this`가 없으므로 어느 객체를 출력할지 `Print(hero)`처럼 인자로 넘겼다. 반면 `hero.Heal(80)`을 실행하는 동안 Heal에는 호출 대상 hero를 가리키는 `this`가 있다.

`friend`는 접근을 허용하고 `const Health&`는 이 매개변수를 통해 할 수 있는 일을 제한한다. 그래서 Print에서 `hp.current`를 읽을 수 있어도 `hp.current = 150;`을 쓸 수는 없다. `Print(Health&)`를 따로 정의하면 매개변수 타입이 달라 별개의 함수다. 이 함수에는 위의 권한이 주어지지 않는다.

선언을 `private:` 아래로 옮기면 어떻게 될까? 친구로 지정한 사실은 그대로다. Print를 호출하는 코드가 친구가 되는 것도 아니다. `main`에서는 여전히 `hero.current`에 접근할 수 없다.

## 다른 클래스에도 같은 권한을 줄 수 있을까?

같은 이름을 쓰는 별도 예제다. 게임을 저장할 때 현재 체력과 최대 체력의 차이를 기록한다.

```cpp
class Health {
    int current{70};
    int maximum{100};
    friend class SaveData;
};

class SaveData {
public:
    int Missing(const Health& hp) const {
        return hp.maximum - hp.current;
    }
};

int main() {
    Health hero;
    SaveData save;
    return save.Missing(hero) == 30 ? 0 : 1;
}
```

여기서는 SaveData의 멤버 함수들이 Health 내부에 접근할 수 있다. 순서를 거꾸로 읽지 않도록 **권한을 주는 쪽이 자기 클래스 안에 친구를 선언한다**고 기억했다.

| 관계 | Health의 비공개 멤버에 접근할 수 있을까? |
| --- | --- |
| Health가 친구로 지정한 SaveData | 가능 |
| SaveData가 친구로 지정한 다른 클래스 | 그 선언만으로는 불가 |
| SaveData를 상속한 클래스의 새 멤버 함수 | 상속만으로는 불가 |

반대 방향도 자동으로 열리지 않는다. Health에서 SaveData의 비공개 데이터를 읽으려면 SaveData 쪽에서 별도로 허용해야 한다.

## 어디까지 공개할까?

여러 화면에서 부족한 체력을 묻는다면 Health에 `int Missing() const`를 두는 편이 자연스럽다. 현재 체력을 저장하는 방식을 바꿔도 계산은 Health 안에서 고칠 수 있다. 반대로 내부 표현을 함께 관리해야 하는 출력 함수 하나만 있다면 그 함수에만 권한을 주는 선택도 가능하다.

캡슐화의 효과는 외부 코드가 지켜야 할 규칙을 줄이는 데서 드러난다. 회복 규칙이 바뀌었을 때 물약, 휴식, 레벨업 코드마다 상한 처리를 찾아 고쳐야 한다면 공개 범위를 다시 생각해 볼 만하다.

---

## 빠른 복습 · 회복을 요청하는 권한과 필드를 읽는 권한

### 1. Health가 지키는 규칙

체력이 70/100일 때 `hero.Heal(80)`은 부족한 30만 더한다. 물약마다 상한을 계산하지 않아도 되는 이유는 **Health가 체력 변경 규칙을 관리하기 때문**이다.

### 2. friend가 허용하는 일

![외부에서 current를 직접 바꿀 수 없다. 공개 함수 Heal은 값을 수정하고 친구 함수 Print는 const Health 참조를 통해 읽는다.](images/05-05-friend-access.png)

| 호출 | 접근할 수 있는 이유 |
| --- | --- |
| `hero.Heal(80)` | 멤버 함수라 `this`로 hero의 비공개 필드에 접근한다. |
| `Print(hero)` | Health가 이 외부 함수를 친구로 지정했다. `this`가 없어 대상을 인자로 받는다. |
| `save.Missing(hero)` | `friend class SaveData;`로 접근을 허용했다. 별도 예제에서 70/100의 부족분 30을 반환한다. |

`Print`의 친구 선언을 지우면 `current`와 `maximum`을 읽는 줄에서 MSVC 오류 `C2248`이 난다. 호출법은 여전히 `Print(hero)`다. `friend`가 비공개 필드 접근을 허용하고 `const Health&`가 그 경로를 통한 수정을 막는다.

### 3. 권한이 닿는 범위

친구 관계는 자동으로 서로에게 생기지 않는다. 친구의 친구나 파생 클래스의 새 멤버에도 권한이 전달되지 않는다. 내부 표현을 알아야 하는 함수에만 권한을 주면 필드가 바뀔 때 수정할 코드가 줄어든다.

---

## 참고 자료

- [참고한 강의 · 05. 클래스와 객체의 수명](https://resonant-exception-448.notion.site/05-4417519ce7cb80ce8bcff070de077284)
- [C++20 표준 초안 · 친구 선언](https://timsong-cpp.github.io/cppwp/n4861/class.friend)
- [C++20 표준 초안 · 멤버 접근 제어](https://timsong-cpp.github.io/cppwp/n4861/class.access)

[← 05-04. `explicit`](05-04-explicit과-형-변환.md) · [전체 목차](../../README.md) · [05-06. 객체의 수명 →](05-06-객체의-수명.md)
