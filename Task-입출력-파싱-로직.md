# 기존 방식

- 사용자가 직접 호출한 경우
    - context를 할당
    - kwargs를 할당
    - 남은 인자에 대해 순서대로 args를 할당
- 이전 `Runnable`에서 넘겨받은 경우
    - context를 할당
    - kwargs를 할당 (사실상 무의미)
    - 남은 인자가 하나면 이전 output을 그대로 할당
    - 남은 인자가 여러 개고, 이전 output이 매핑 타입이면 키워드 매칭 시도
    - 남은 인자가 여러 개고, 이전 output이 iterable 타입이면 순서대로 매칭

# 새로운 방식 고안

`Task`의 `input_config`와 `output_config`를 완전히 없애고 기본적으로 type hint로만 모든 정보를 전달하는 방식을 사용한다.

## 함수 파라미터

### 일반 입력

이전 `Runnable`의 출력으로부터 파라미터 값을 세팅하고 싶을 때는 다음과 같이 입력한다.

- `param: Ann[type, key]` 형태로 type hint를 작성한다.
- `param: type` 혹은 `param: Ann[type]`형태로 작성 시 내부적으로는 `param: Ann[type, 'param']`과 동일하게 취급한다.
- 아무런 타입 hint가 없으면 `Ann[Any, 'param']`과 동일하게 취급한다.

이전 `Runnable`이 `Group`이고 여러 개의 출력이 존재할 때, 이를 선택하기 위해서 `key`가 사용된다. 하나의 출력에 배정된 파라미터들은 다음의 규칙에 의해 값이 할당된다.

1. 파라미터가 하나일 때, 출력이 `Mapping` 타입이고 `key`가 존재하면 해당 `key`에 해당하는 값을 할당하고, `Mapping` 타입이 아니거나 `key`가 존재하지 않으면 출력 전체를 그대로 할당한다.
2. 파라미터가 여러 개일 때, 출력이 `Mapping` 타입이면 `key`를 통해 출력을 unpacking 한다.
3. 파라미터가 여러 개일 때, 출력이 `Mapping` 타입은 아니지만 `Iterable` 이면 unpacking 하여 순서대로 할당한다.

### Context

`Context`로부터 파라미터 값을 세팅하고자 할 때는 다음과 같이 입력한다.

- `param: Ctx[type, key]` 형태로 type hint를 작성한다.
- `param: Ctx[type]` 형태로 작성 시, `param: Ctx[type, 'param']`과 동일하게 취급한다.

Context에서 `key`를 통해 값을 조회한다. `key`에 해당하는 값이 없고, default 값도 없으면 pydantic error가 반환된다.

### Key

파라미터에서 사용되는 `key`는 `[]` 연산자에 사용될 수 있는 것이라면 무엇이든 관계없다. 다만 `[]` 연산자를 지원하는 타입에 따라 `key`에 걸리는 제한사항이 달라질 수 있다. 만약 `key`를 recursive하게 적용하여 값을 적용하고 싶다면 `K[key1, key2, ...]`와 같이 사용가능하다. `K[key1]`는 `key1`과 동일하다.

`K[key1, key2, ...]`와 같이 여러 key를 설정할 경우 순서대로 한번씩 사용된다. 어떤 형태로든 한번 사용된 key가 다시 사용되지 않는다. 예를 들어, `Group`의 출력 중 하나를 선택하는데 `key1`이 사용되었다면, 해당 출력을 파싱할 때는 `key2`부터 사용된다. 

## 함수 반환값

함수의 반환값 역시 type hint를 통해 관련 정보를 전달한다. 입력 형식은 다음과 같다.

- `def fn(...) -> Ann[type]` 혹은 `def fn(...) -> type` 형태로 type hint를 작성한다.

파라미터와 다르게 `key`는 사용되지 않으며 설령 입력한다고 해도 무시한다. `Group`의 경우와 같이 여러 `Runnable`의 출력이 있는 경우에는 각 `Runnable`의 `id`를 key로 하는 dictionary 형태로 반환한다.