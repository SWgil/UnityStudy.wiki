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
### [Serializable]
private 멤버 변수를 inspector 상에서 노출 및 편집 가능하게 하기 위해서 사용
### [HideInInspector]
반대로 public 멤버 변수를 inspector 상에서 숨기기 위해서 사용

### null check


## Unity 구조
### 별개의 GameObject 간의 상호 작용 방법들, 의존성을 갖는 방법들
예를 들어 좀비에 사람이 닿으면 사람이 데미지를 입는 코드를 작성하려고 한다.
어떻게 할 것인가?
* Findobject로 직접 호출
* Event, listner 사용
* Collider 사용
```c#
// Collider에 isTrigger가 체크 되어있지 않는 other gameobject와 충돌한 경우 호출되는 함수
private void OnCollisionEnter(Collider other)
{
  // 충돌한 other gameobject 및 component를 가져올 수 있기 때문에
  // other object에 직접 의존하지 않고 데미지를 주는 코드를 작성 할 수 있음
  LivingEntity livingEntity = collision.gameObject.GetComponent<LivingEntity>()

  if (livingEntity != null) livingEntity.hurt();
}
```

### 부모 자식 관계의 GameObject간의 상호 작용 방법
### Singleton obejct (ex) Manager)와 Gameobject간의 상호 작용 방법
```c#
// Singleton에 직접 접근해서 호출. Singleton class의 public method를 잘 정의해서 캡슐화하는게 중요
// 어떤 gameobject에서 어떤 singleton에 접근할 지 일관성 있는 패턴으로 정의
UIManager.Instance.UpdateLifeText(lifeRemains);
```

### State 구조

## Unity 형상 관리
### 충돌을 최소화 하면서 unity scene을 관리하는 방법
* 테스트용 scene은 각자 관리한다?
* 애초에 테스트용 scene은 stage하지 않는다?