---
name: unity-csharp
description: Unity C# 코드를 작성하거나 수정할 때 사용. 코딩 컨벤션, 네임스페이스, 폴더 구조, 디자인 패턴 가이드를 제공한다.
user-invocable: false
---

# Unity C# 코딩 가이드

이 프로젝트의 Unity C# 코드 작성 시 아래 규칙을 따른다.

## 네임스페이스

```
Grpg2dh                    // 루트
Grpg2dh.Tower              // 탑 시스템
Grpg2dh.Village            // 마을 시스템
Grpg2dh.Combat             // 전투 시스템
Grpg2dh.Character          // 캐릭터/클래스
Grpg2dh.Pet                // 펫 시스템
Grpg2dh.Item               // 아이템/장비
Grpg2dh.UI                 // UI 시스템
Grpg2dh.Data               // ScriptableObject, 데이터 정의
Grpg2dh.Utils              // 유틸리티
```

## 폴더 구조

```
Assets/
├── Scripts/
│   ├── Tower/             // 탑 탐험 관련
│   ├── Village/           // 마을 시스템
│   ├── Combat/            // 전투 로직
│   ├── Character/         // 플레이어, 클래스
│   ├── Pet/               // 펫 시스템
│   ├── Item/              // 아이템, 장비
│   ├── UI/                // UI 컨트롤러
│   ├── Data/              // ScriptableObject 정의
│   └── Utils/             // 헬퍼, 확장 메서드
├── ScriptableObjects/     // SO 에셋 인스턴스
├── Prefabs/
├── Sprites/
├── Animations/
├── Scenes/
└── Resources/
```

## 네이밍 컨벤션

| 대상 | 규칙 | 예시 |
|------|------|------|
| 클래스/구조체 | PascalCase | `PlayerController`, `TowerManager` |
| 인터페이스 | I + PascalCase | `IDamageable`, `IInteractable` |
| 공개 메서드 | PascalCase | `TakeDamage()`, `Initialize()` |
| 비공개 메서드 | PascalCase | `CalculateStats()` |
| 공개 프로퍼티 | PascalCase | `Health`, `MaxHealth` |
| 비공개 필드 | _camelCase | `_currentHealth`, `_moveSpeed` |
| SerializeField 필드 | _camelCase + [SerializeField] | `[SerializeField] private float _moveSpeed;` |
| 상수 | PascalCase | `MaxFloorCount`, `DefaultDamage` |
| 열거형 | PascalCase (단수) | `ItemGrade`, `ClassType` |
| 열거형 값 | PascalCase | `ItemGrade.Legendary` |
| ScriptableObject | SO 접미사 | `WeaponDataSO`, `PetDataSO` |
| MonoBehaviour | 역할 접미사 | `PlayerController`, `TowerManager`, `VillageBuilder` |

## 디자인 패턴

### ScriptableObject 데이터 패턴
- 게임 데이터는 ScriptableObject로 정의 (SO 접미사)
- `[CreateAssetMenu]` 어트리뷰트 필수
- 불변 데이터와 런타임 데이터 분리

```csharp
[CreateAssetMenu(fileName = "NewWeapon", menuName = "Grpg2dh/Items/Weapon")]
public class WeaponDataSO : ScriptableObject
{
    [Header("기본 정보")]
    [SerializeField] private string _weaponName;
    [SerializeField] private ItemGrade _grade;

    public string WeaponName => _weaponName;
    public ItemGrade Grade => _grade;
}
```

### Singleton 패턴 (Manager 클래스)
- 전역 매니저에만 사용 (남용 금지)
- `GameManager`, `AudioManager`, `SaveManager` 등

```csharp
public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    private void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }
        Instance = this;
        DontDestroyOnLoad(gameObject);
    }
}
```

### 이벤트 기반 통신
- 시스템 간 결합도를 낮추기 위해 C# 이벤트/UnityEvent 사용
- `System.Action` 또는 커스텀 이벤트 버스 활용

```csharp
public static class GameEvents
{
    public static event Action<int> OnFloorCleared;
    public static event Action<ItemDataSO> OnItemAcquired;
    public static event Action OnPlayerDeath;

    public static void FloorCleared(int floor) => OnFloorCleared?.Invoke(floor);
}
```

### 컴포넌트 분리 원칙
- 하나의 MonoBehaviour = 하나의 책임
- 큰 시스템은 매니저 + 핸들러로 분리
- 예: `CombatManager` (관리) + `DamageHandler` (데미지 계산) + `HitEffectHandler` (이펙트)

## 코드 스타일

```csharp
using UnityEngine;
using Grpg2dh.Data;

namespace Grpg2dh.Combat
{
    /// <summary>
    /// 플레이어 전투 컨트롤러. 입력 처리 및 공격 실행을 담당한다.
    /// </summary>
    public class PlayerCombatController : MonoBehaviour
    {
        [Header("설정")]
        [SerializeField] private float _attackCooldown = 0.5f;
        [SerializeField] private WeaponDataSO _equippedWeapon;

        [Header("참조")]
        [SerializeField] private Animator _animator;

        private float _lastAttackTime;

        public void Attack()
        {
            if (Time.time - _lastAttackTime < _attackCooldown) return;

            _lastAttackTime = Time.time;
            _animator.SetTrigger("Attack");
            // 데미지 로직
        }
    }
}
```

## 주의사항

- `Update()`에서 무거운 로직 금지 → 코루틴 또는 이벤트 기반 사용
- `GetComponent<T>()`는 `Awake()`에서 캐싱
- `string` 비교는 `Animator` 파라미터 등에서 해시 사용 (`Animator.StringToHash`)
- 매직 넘버 금지 → 상수 또는 SO 데이터 사용
- `[RequireComponent]` 어트리뷰트로 의존성 명시
