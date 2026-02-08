---
name: item-data-schema
description: 아이템/장비 ScriptableObject 스키마를 설계하거나 데이터를 정의할 때 사용. SO 템플릿, 등급 스케일링, JSON 포맷 가이드를 제공한다.
user-invocable: true
argument-hint: [item-type]
---

# 아이템 데이터 스키마 가이드

아이템/장비 관련 ScriptableObject 설계와 데이터 정의를 위한 가이드.

## ScriptableObject 기본 템플릿

### 무기 (WeaponDataSO)

```csharp
[CreateAssetMenu(fileName = "NewWeapon", menuName = "Grpg2dh/Items/Weapon")]
public class WeaponDataSO : ScriptableObject
{
    [Header("기본 정보")]
    [SerializeField] private string _id;
    [SerializeField] private string _displayName;
    [SerializeField] private string _description;
    [SerializeField] private Sprite _icon;
    [SerializeField] private ItemGrade _grade;

    [Header("전투 스탯")]
    [SerializeField] private float _baseDamage;
    [SerializeField] private float _attackSpeed;
    [SerializeField] private float _criticalChance;
    [SerializeField] private float _criticalMultiplier;

    [Header("제한")]
    [SerializeField] private ClassType _classRestriction;
    [SerializeField] private int _requiredFloor;

    [Header("특수 효과")]
    [SerializeField] private string _specialEffectId;
    [SerializeField] private float _specialEffectValue;

    // Properties
    public string Id => _id;
    public string DisplayName => _displayName;
    public ItemGrade Grade => _grade;
    public float BaseDamage => _baseDamage;
    public float AttackSpeed => _attackSpeed;
    public ClassType ClassRestriction => _classRestriction;
}
```

### 방어구 (ArmorDataSO)

```csharp
[CreateAssetMenu(fileName = "NewArmor", menuName = "Grpg2dh/Items/Armor")]
public class ArmorDataSO : ScriptableObject
{
    [Header("기본 정보")]
    [SerializeField] private string _id;
    [SerializeField] private string _displayName;
    [SerializeField] private string _description;
    [SerializeField] private Sprite _icon;
    [SerializeField] private ItemGrade _grade;

    [Header("방어 스탯")]
    [SerializeField] private float _baseDefense;
    [SerializeField] private float _magicResistance;
    [SerializeField] private float _healthBonus;

    [Header("장착 슬롯")]
    [SerializeField] private ArmorSlot _slot;

    [Header("세트")]
    [SerializeField] private string _setId;
}

public enum ArmorSlot
{
    Head,
    Body,
    Legs,
    Feet
}
```

### 악세서리 (AccessoryDataSO)

```csharp
[CreateAssetMenu(fileName = "NewAccessory", menuName = "Grpg2dh/Items/Accessory")]
public class AccessoryDataSO : ScriptableObject
{
    [Header("기본 정보")]
    [SerializeField] private string _id;
    [SerializeField] private string _displayName;
    [SerializeField] private string _description;
    [SerializeField] private Sprite _icon;
    [SerializeField] private ItemGrade _grade;

    [Header("부가 스탯")]
    [SerializeField] private StatModifier[] _statModifiers;
}

[System.Serializable]
public struct StatModifier
{
    public StatType statType;
    public ModifierType modifierType;
    public float value;
}

public enum StatType
{
    Health, Mana, Attack, Defense,
    MagicResistance, CriticalChance, CriticalMultiplier,
    AttackSpeed, MoveSpeed, DodgeChance
}

public enum ModifierType
{
    Flat,       // +10
    Percent     // +10%
}
```

### 소비 아이템 (ConsumableDataSO)

```csharp
[CreateAssetMenu(fileName = "NewConsumable", menuName = "Grpg2dh/Items/Consumable")]
public class ConsumableDataSO : ScriptableObject
{
    [Header("기본 정보")]
    [SerializeField] private string _id;
    [SerializeField] private string _displayName;
    [SerializeField] private string _description;
    [SerializeField] private Sprite _icon;
    [SerializeField] private ItemGrade _grade;

    [Header("효과")]
    [SerializeField] private ConsumableEffect _effect;
    [SerializeField] private float _effectValue;
    [SerializeField] private float _duration;
    [SerializeField] private int _maxStackSize;
}

public enum ConsumableEffect
{
    HealHP, HealMana, BuffAttack, BuffDefense,
    BuffSpeed, BuffCritical, Revive, Teleport
}
```

## 등급 스케일링

### 기본 스탯 배율

| 등급 | 배율 | 추가 효과 |
|------|------|----------|
| 일반 | 1.0x | 없음 |
| 고급 | 1.5x | 부가 스탯 1개 |
| 희귀 | 2.25x | 부가 스탯 2개 + 고유 효과 |
| 영웅 | 3.4x | 부가 스탯 3개 + 강화 고유 효과 |
| 전설 | 5.0x | 부가 스탯 4개 + 전설 고유 효과 |

### 등급별 드롭률 (기본)

| 등급 | 드롭률 |
|------|--------|
| 일반 | 50% |
| 고급 | 30% |
| 희귀 | 15% |
| 영웅 | 4% |
| 전설 | 1% |

### 등급 업그레이드 비용

| 대상 등급 | 필요 재료 수 | 골드 비용 |
|----------|-------------|----------|
| 일반 → 고급 | 재료 x5 | 500G |
| 고급 → 희귀 | 재료 x10 | 2,000G |
| 희귀 → 영웅 | 재료 x20 + 희귀 재료 x5 | 10,000G |
| 영웅 → 전설 | 재료 x50 + 영웅 재료 x10 | 50,000G |

## 아이템 ID 규칙

```
{카테고리}_{서브타입}_{번호}

예시:
weapon_sword_001     // 검 #001
weapon_axe_001       // 도끼 #001
weapon_staff_001     // 지팡이 #001
weapon_bow_001       // 활 #001
armor_head_001       // 머리 방어구 #001
armor_body_001       // 몸통 방어구 #001
accessory_ring_001   // 반지 #001
consumable_potion_001 // 포션 #001
material_ore_001     // 광석 재료 #001
```

## JSON 내보내기 포맷

밸런싱 데이터 관리를 위한 JSON 포맷:

```json
{
  "id": "weapon_sword_001",
  "displayName": "견습생의 검",
  "grade": "Common",
  "baseDamage": 10.0,
  "attackSpeed": 1.0,
  "criticalChance": 0.05,
  "criticalMultiplier": 1.5,
  "classRestriction": "Warrior",
  "requiredFloor": 0,
  "specialEffect": null
}
```
