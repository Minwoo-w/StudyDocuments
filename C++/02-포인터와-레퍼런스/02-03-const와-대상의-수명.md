# [C++ 게임 개발] 02-03. const와 대상의 수명 — 주소를 고정하면 대상도 계속 살아 있을까?

이번에도 `struct Player { int hp; };`를 사용한다. 처음 선택한 대상을 고정하는 일과 그 대상의 체력을 보호하는 일, 대상이 사라지지 않도록 관리하는 일은 각각 어떻게 표현할까?

## const는 대체 무엇을 못 바꾸게 할까?

처음 포인터 선언에 const가 두 번 등장하는 것을 봤을 때는 왜 같은 말을 반복하는지 궁금했다. 두 대입이 각각 어디에 쓰는지부터 살펴보자.

```cpp
Player a{100};
Player b{30};
Player* ptr = &a;

ptr->hp = 50;  // a 안에 있는 hp를 변경
ptr = &b;      // ptr 안에 있는 주소를 변경
```

첫 줄의 대입을 막을 수도 있고, 다음 줄의 대입을 막을 수도 있다. 이 두 가지를 각각 지정하려면 const가 들어갈 자리가 두 곳 필요하다.

### `const Player*`로 읽는 값은 항상 같을까?

```cpp
Player a{100};
Player b{30};
const Player* reader = &a;

// reader->hp = 50;  // 오류
a.hp = 80;
int before = reader->hp;
reader = &b;
int after = reader->hp;
```

`const Player*`에서 별표 왼쪽의 const는 reader를 통해 Player에 쓸 수 없도록 제한한다. `Player const*`라고 써도 같은 뜻이다.

여기서 before는 **80**이다. reader가 a의 체력을 100으로 기억해 두는 기능은 없다. 원본 a를 수정한 다음 같은 객체의 필드를 다시 읽었기 때문이다. reader에 b의 주소를 새로 넣을 수도 있으므로 after는 **30**이다.

### `Player* const`로 접근하면 체력을 바꿀 수 있을까?

```cpp
Player a{100};
Player b{30};
Player* const fixed = &a;

fixed->hp = 50;     // 가능. a.hp가 50으로 바뀜
// fixed = &b;      // 오류
// fixed = nullptr; // 오류
```

별표 오른쪽에 있는 const는 fixed에 저장된 주소를 고정한다. C#에서 `readonly Player target;`이라는 클래스 필드가 있을 때와 비슷하다. 생성자에서 그 필드를 초기화하고 나면 일반 메서드에서 `target = other;`는 금지되지만, Player가 클래스이고 Hp가 수정 가능한 필드라면 `target.Hp = 50;`은 허용된다.

### `const Player* const`를 쓰면 객체 전체가 잠길까?

```cpp
Player a{100};
const Player* const locked = &a;
Player* writer = &a;

// locked->hp = 10;    // 오류
// locked = nullptr;   // 오류
writer->hp = 25;
int current = locked->hp;  // 25
```

locked에 허용되지 않는 두 대입을 모두 막아도 writer는 여전히 a에 쓸 수 있다. a 자체가 처음부터 `const Player a{100};`이었다면 `Player* writer = &a;`라는 선언부터 허용되지 않는다. 주소를 받는 순간 읽기 전용이라는 조건을 잃게 되기 때문이다.

| p를 선언하는 방법 | `p->hp = 50;` | `p = &b;` |
| --- | --- | --- |
| `Player* p = &a;` | 가능 | 가능 |
| `const Player* p = &a;` | 금지 | 가능 |
| `Player* const p = &a;` | 가능 | 금지 |
| `const Player* const p = &a;` | 금지 | 금지 |

### `const Player&`와 auto를 함께 쓰는 경우

`auto`는 초기값을 바탕으로 컴파일러가 변수의 타입을 추론하도록 한다. 이름 뒤에 어떤 값을 나중에 대입하더라도 선언에서 정한 타입은 유지된다.

참조는 처음 연결한 객체를 계속 가리킨다. 여기에 const를 붙이면 그 이름을 통한 값의 변경도 막는다. 이 차이는 상태 창에 ‘현재 체력’과 ‘피격 전 체력’을 같이 표시할 때 유용하다.

```cpp
Player a{100};
const Player& view = a;
auto snapshot = view;
auto& live = view;

a.hp -= 25;
// snapshot.hp는 100, live.hp는 75
```

`auto`로 값을 받을 때는 이 예제에서 가장 바깥쪽 const가 제거되어 snapshot의 타입은 Player가 된다. `auto&`로 받으면 원본에 붙은 제한을 유지하므로 live의 타입은 `const Player&`다. `snapshot.hp = 10;`은 별도 객체의 수정이다. `live.hp = 10;`은 원본을 읽기 전용 경로로 수정하려는 시도라 거부된다.

## `Player* const`와 `Player&`는 결국 같은 기능일까?

처음부터 a와 연결해 둔다면 둘 다 체력 수정은 가능하고 대상으로 b를 다시 지정할 수 없다. 실제로 같은 명령으로 컴파일되는 예도 확인했다. 그래도 함수가 호출자에게 요구하는 조건까지 같아지는 것은 아니다.

```cpp
Player a{100};
Player b{30};

Player* const ptr = &a;
Player& ref = a;

*ptr = b;  // a에 b의 값을 대입
ref = b;   // 역시 a에 b의 값을 대입
```

| 구분 | `Player* const ptr` | `Player& ref` |
| --- | --- | --- |
| 처음에 대상 없음 표현 | `nullptr`로 초기화 가능 | 유효한 대상 필요 |
| 체력에 접근 | `ptr->hp` | `ref.hp` |
| 객체 전체에 대입 | `*ptr = b;` | `ref = b;` |
| 변수 이름 앞에 `&` 사용 | `&ptr`는 포인터 자체의 주소 | `&ref`는 a의 주소 |
| 연결 대상 변경 | const 때문에 주소 재대입 금지 | 참조의 바인딩 규칙 때문에 금지 |

함수 선언으로 보면 차이가 더 선명하다. 아래 두 함수는 모두 대상의 체력을 10 올린다. 첫 번째 함수의 호출자는 반드시 Player를 제공해야 한다. 두 번째는 선택된 대상이 없어도 호출할 수 있고, 그때는 아무 일도 하지 않는다고 정했다.

```cpp
struct Player { int hp; };

void Heal(Player& player) {
    player.hp += 10;
}

void HealIfSelected(Player* const player) {
    if (player == nullptr) return;
    player->hp += 10;
}

int main() {
    Player a{100};
    Heal(a);                  // 110
    HealIfSelected(&a);       // 120
    HealIfSelected(nullptr);  // 그대로 120
    return a.hp == 120 ? 0 : 1;
}
```

`HealIfSelected`는 주소를 값으로 받는다. 호출자가 가진 포인터 변수와 함수 안의 매개변수는 별개의 변수다. 따라서 `Player* player`라고 선언해 함수 안에서 `player = nullptr;`를 실행해도 호출자가 보관한 주소는 그대로다. `Player* const player`는 함수 안에서 그 지역 복사본마저 다른 주소로 바꾸지 못하게 한다.

[01-01](../01-빌드와-링크/01-01-선언과-빌드-과정.md)의 오버로딩과 연결하면 재미있는 차이가 있다. 값으로 받는 매개변수의 맨 바깥 const는 함수 타입을 구분할 때 제외한다. 아래 두 선언은 같은 함수를 가리킨다.

```cpp
void HealIfSelected(Player* player);
void HealIfSelected(Player* const player);
```

반면 `Player*`와 `const Player*`는 가리키는 객체를 수정할 수 있는지가 다르므로 서로 다른 오버로드를 선언할 수 있다.

## `Player* const`를 nullptr로 초기화하면 어디에 쓸까?

`Player* const target = nullptr;`이라고 직접 적으면 target은 끝까지 비어 있다. 나중에 적을 선택할 슬롯이라면 `Player* target = nullptr;`이 더 알맞다.

그런데 ‘나중에 대상을 고른다’는 말에는 두 상황이 섞여 있다. **변수를 만든 후 대상을 바꾸는 경우**도 있고, **변수를 만드는 순간 검색 결과가 결정되는 경우**도 있다.

게임에서 ID로 플레이어를 찾아 한 번만 회복시키는 상황을 생각해 보자. 아래의 `FindPlayer`는 예제를 작게 유지하기 위해 ID 7인 플레이어 한 명만 찾는다. `&hero`는 호출자가 넘긴 실제 Player의 주소다.

```cpp
struct Player { int hp; };

Player* FindPlayer(int id, Player& hero) {
    if (id == 7) return &hero;
    return nullptr;
}

bool TryHeal(int id, Player& hero) {
    Player* const target = FindPlayer(id, hero);
    if (!target) return false;

    target->hp += 10;
    return true;
}

int main() {
    Player hero{60};
    bool first = TryHeal(7, hero);
    bool second = TryHeal(9, hero);
    return first && !second && hero.hp == 70 ? 0 : 1;
}
```

| 호출 | 해당 호출에서 target의 초기값 | 회복 후 체력 | 반환값 |
| --- | --- | ---: | --- |
| `TryHeal(7, hero)` | hero의 주소 | 70 | true |
| `TryHeal(9, hero)` | nullptr | 70 | false |

첫 호출에서 만든 target은 함수가 끝날 때 수명을 다한다. 두 번째 호출에서는 새 지역 변수가 만들어진다. `const`는 한 번의 호출 안에서 주소가 고정된다는 뜻이며, 실행 전에 어느 주소가 들어올지 정해 놓을 필요는 없다.

반대로 ‘현재 선택된 플레이어’를 여러 프레임에 걸쳐 보관하고 클릭할 때마다 대상을 교체한다면 주소 재대입이 필요한 상황이다. 이때는 일반 포인터나 엔진에서 제공하는 적절한 참조 타입을 선택한다.

### nullptr만 확인하면 안전할까?

위의 FindPlayer가 반환한 주소를 사용해도 됐던 이유는 hero를 main이 소유하고 있었기 때문이다. TryHeal이 실행되는 동안 hero가 계속 살아 있었다. 만약 검색 함수 안에 임시 플레이어를 만들었다면 상황이 달라진다.

```cpp
Player* selected = nullptr;
{
    Player temporary{100};
    selected = &temporary;
}  // temporary의 수명이 여기서 끝난다.

// selected->hp를 읽으면 정의되지 않은 동작
```

**정의되지 않은 동작**은 C++에서 프로그램의 동작을 보장하지 않는 경우다. 예전 체력이 우연히 그대로 보이는 경우도 있으므로 한 번의 출력만으로 유효성을 판단할 수 없다.

객체의 수명이 끝났는데 그 객체를 가리키던 주소가 남아 있는 포인터를 **댕글링 포인터**라고 한다. 지역 객체의 수명이 끝난다고 해서 모든 포인터 변수에 nullptr이 자동 대입되지는 않는다. `if (selected)`만으로 객체의 생존을 확인할 수 없는 이유다. 참조 역시 대상보다 오래 남으면 같은 문제가 생긴다.

C#에서는 일반적으로 접근 가능한 강한 참조가 객체를 GC 수거 대상으로부터 지킨다. C++의 일반 포인터와 위 예제의 참조에는 그런 수명 관리 기능이 없다. 주소를 고정하는 `Player* const`도 가리키는 객체의 수명까지 고정하지는 않는다.

### Unity에서 쓰던 `if (target)`은 무엇을 확인했을까?

Unity에서 카메라가 선택한 몬스터를 바라보게 만들 때를 떠올려 보자. 인스펙터에서 `target`에 몬스터의 `Transform`을 연결하고 매 프레임 다음 코드를 실행한다.

```csharp
// MonoBehaviour의 필드와 메서드
public Transform target;

void Update()
{
    if (!target) return;
    transform.LookAt(target);
}
```

여기서 `Transform`은 `UnityEngine.Object`를 상속한다. Unity가 정의한 `bool` 변환은 엔진 쪽 객체가 여전히 존재하는지도 확인한다. 그래서 C# 쪽 참조가 남아 있어도 엔진 쪽 대상이 이미 파괴됐다면 위 함수는 돌아간다. `target == null`에도 Unity가 정의한 비교 규칙이 적용된다. 일반 C# 클래스에 이 동작이 자동으로 생기지는 않는다.

앞의 `TryHeal`도 `if (!target)`을 썼다. 여기서 `target`은 C++의 `Player*`다. 이 검사는 검색 결과가 널 포인터인지 알려 준다. 검색에 성공한 뒤 안전하게 체력을 바꿀 수 있었던 근거는 **호출하는 동안 main의 hero가 살아 있다는 사실**이다.

그렇다면 다음 프레임까지 선택을 기억하려면 어떻게 할까? 플레이어가 사라질 수 있는 게임이라면 선택할 때 고유 ID를 저장하고, 회복할 때 현재 목록에서 그 ID로 다시 찾는 방법이 있다. 이미 퇴장했다면 검색이 실패해서 회복을 건너뛴다. 같은 ID를 곧바로 다른 플레이어에게 재사용하면 엉뚱한 대상을 찾을 수 있으니 ID를 언제 재사용할지도 정해야 한다. [벡터가 저장 공간을 다시 확보하면](../03-메모리-구조와-스택·힙/03-02-벡터의-용량과-재할당.md) 같은 플레이어의 데이터도 다른 주소에 놓일 수 있다.

Unreal에서 여러 프레임 동안 특정 UObject를 관찰만 하고 싶다면 `TWeakObjectPtr`를 볼 수 있다. 약한 참조는 객체의 수명을 연장하지 않는다. 사용 시점에 `IsValid()`로 확인하거나 `Get()`으로 얻은 포인터가 유효한지 검사한다. 일반 C++에서 이미 수명이 끝난 객체의 주소를 임의로 검사하는 동작과는 구분해야 한다.

검색 결과를 안전하게 쓰려면 포인터가 `nullptr`인지 확인하고, 그 주소를 사용하는 동안 대상이 살아 있다는 근거도 있어야 한다.

---

## 빠른 복습 · 수정 권한과 대상의 수명

### 1. const가 막는 대입

![const Player 포인터로는 체력을 수정할 수 없지만 주소를 바꿀 수 있다. Player를 가리키는 상수 포인터로는 체력을 수정할 수 있지만 주소를 바꿀 수 없다.](images/02-03-const-paths.png)

| 선언 | `p->hp = 50;` | `p = &b;` |
| --- | --- | --- |
| `Player* p = &a;` | 가능 | 가능 |
| `const Player* p = &a;` | 금지 | 가능 |
| `Player* const p = &a;` | 가능 | 금지 |
| `const Player* const p = &a;` | 금지 | 금지 |

별표 왼쪽은 **그 경로를 통한 대상 수정**, 오른쪽은 **포인터에 저장한 주소 변경**을 막는다. `const Player& view = a;`에서 `auto copy = view;`는 복사본, `auto& live = view;`는 원본을 읽는 별칭이다.

### 2. 대상이 꼭 필요한가?

`Heal(Player&)`에는 유효한 객체가 필요하다. `HealIfSelected(Player* const)`는 `nullptr`도 받을 수 있다. 함수에 복사한 주소를 고정해도 원본 체력은 바꿀 수 있다.

### 3. 다음 프레임에도 사용할 수 있는가?

객체가 사라져도 그 주소가 자동으로 `nullptr`로 바뀌지 않는다. 이런 **댕글링 포인터**로 객체를 읽으면 동작이 정의되지 않는다.

`target`이 `UnityEngine.Object` 계열일 때 Unity의 `if (target)`은 엔진 객체의 존재까지 검사한다. C++ 일반 포인터의 널 검사만으로는 수명을 알 수 없다. 대상이 사라질 수 있다면 고유 ID로 다시 찾고 사용하는 동안 누가 대상을 유지하는지 확인한다.

---

## 참고 자료

- [C++ 프로그래밍 강의 · 02. 포인터와 레퍼런스](https://resonant-exception-448.notion.site/02-4417519ce7cb80c5b3acfdad199c2024)
- [C++ 표준 초안 · 참조와 저장 공간](https://eel.is/c++draft/dcl.ref)
- [Unity · Object의 bool 변환](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Object-operator_Object.html) · [null 비교](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Object-operator_eq.html)
- [Epic Games · Unreal Engine의 객체 포인터](https://dev.epicgames.com/documentation/en-us/unreal-engine/object-pointers-in-unreal-engine)

[← 02-02. 주소의 크기와 참조](02-02-주소의-크기와-참조.md) · [전체 목차](../../README.md) · [02-04. 배열과 원소 수 →](02-04-배열과-원소-수.md)
