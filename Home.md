Welcome to the UnityStudy wiki!

## C#의 문법
### Coroutine
### property


## Unity 문법
### Event
### `#if UNITY_EDITOR`
### Multithread
* 기본적으로 singlethread로 동작하는지?
* GameObject들의 Update 호출 순서는?
* Manager를 Singleton으로 자주 사용하게 되는데 multithread 이슈는 없는지?


## Unity 구조
### 별개의 GameObject 간의 상호 작용 방법들
예를 들어 좀비가 사람을 물면 사람이 데미지를 입는 코드를 작성하려고 한다.
어떻게 할 것인가?
* Findobject로 직접 호출
* Event, listner 사용
* Collider 사용

### 부모 자식 관계의 GameObject간의 상호 작용 방법