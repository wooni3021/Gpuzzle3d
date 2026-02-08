---
name: tower-biome-spec
description: 탑 층별 바이옴 설계, 보스/스토리 이벤트 스케줄, 난이도 커브를 다룰 때 사용. 100층 탑의 전체 구성을 참조하고 설계한다.
user-invocable: true
argument-hint: [floor-range]
---

# 탑 바이옴 & 난이도 스펙

100층 탑의 바이옴 배치, 보스/스토리 스케줄, 난이도 곡선 가이드.

## 바이옴 구성

| 층 범위 | 바이옴 | 테마 | 색감 |
|---------|--------|------|------|
| 1~10 | 석조 지하실 | 탑의 시작, 지하 문명의 잔재 | 회색/갈색 |
| 11~20 | 수정 동굴 | 마법 에너지가 흐르는 동굴 | 파랑/보라 |
| 21~30 | 독 습지 | 오염된 늪지대 | 초록/노랑 |
| 31~40 | 용암 지대 | 화산 활동 지역 | 빨강/주황 |
| 41~50 | 얼음 궁전 | 얼어붙은 고대 궁전 | 하늘/흰색 |
| 51~60 | 기계 공방 | 고대 기술의 유적 | 갈색/금속 |
| 61~70 | 요정 숲 | 마법 생물의 서식지 | 초록/분홍 |
| 71~80 | 심연의 깊이 | 어둠과 공포의 영역 | 검정/보라 |
| 81~90 | 별빛 정원 | 하늘에 가까운 신비로운 공간 | 남색/금색 |
| 91~100 | 왕좌의 탑 | 최종 영역, 진실의 장소 | 흰색/금색 |

## 바이옴 열거형

```csharp
public enum BiomeType
{
    StoneBasement,    // 1~10: 석조 지하실
    CrystalCavern,    // 11~20: 수정 동굴
    PoisonSwamp,      // 21~30: 독 습지
    LavaZone,         // 31~40: 용암 지대
    IcePalace,        // 41~50: 얼음 궁전
    MechaWorkshop,    // 51~60: 기계 공방
    FairyForest,      // 61~70: 요정 숲
    AbyssDepth,       // 71~80: 심연의 깊이
    StarGarden,       // 81~90: 별빛 정원
    ThroneTop         // 91~100: 왕좌의 탑
}
```

## 보스 스케줄

| 층 | 보스 | 바이옴 | 드롭 |
|----|------|--------|------|
| 10 | 석조 골렘 | 석조 지하실 | 희귀 무기/방어구 |
| 20 | 수정 정령 | 수정 동굴 | 마법 재료, 펫 알 |
| 30 | 독안개 히드라 | 독 습지 | 해독 악세서리 |
| 40 | 화염 용사 | 용암 지대 | 영웅 무기 설계도 |
| 50 | 얼음 여왕 | 얼음 궁전 | 전설 방어구 조각 |
| 60 | 기계 거인 | 기계 공방 | 건물 설계도 (시장) |
| 70 | 요정왕 | 요정 숲 | 전설 펫 진화석 |
| 80 | 심연의 눈 | 심연의 깊이 | 영웅 무기 |
| 90 | 별의 수호자 | 별빛 정원 | 전설 악세서리 |
| 100 | ??? (스토리 보스) | 왕좌의 탑 | 엔딩 해금 |

## 스토리 이벤트

| 층 | 이벤트 | 내용 |
|----|--------|------|
| 1 | 프롤로그 완료 | 탑 진입, 고대의 책 발견 |
| 10 | 첫 번째 진실 | 왕족의 음모 단서 발견 |
| 25 | 생존자 발견 | 새로운 마을 주민 구출 |
| 40 | 어머니의 기억 | 세리아(소피아)의 과거 회상 |
| 50 | 중간 전환점 | 왕족의 진짜 목적이 밝혀짐 |
| 60 | 아버지의 유산 | 테리움이 남긴 메시지 발견 |
| 75 | 혈통의 비밀 | 왕족의 피와 지상인의 피의 진정한 의미 |
| 90 | 최후의 선택 | 탑의 진짜 목적과 세계의 비밀 |
| 100 | 엔딩 | 진실을 마주하고 결단 |

## 난이도 커브

### 적 스탯 스케일링

```
기본 HP = baseHP * (1 + floor * 0.15)
기본 ATK = baseATK * (1 + floor * 0.12)
기본 DEF = baseDEF * (1 + floor * 0.10)
```

### 보스 스탯 배율 (일반 몬스터 대비)

| 항목 | 배율 |
|------|------|
| HP | x10 |
| ATK | x3 |
| DEF | x2 |

### 난이도 구간

| 층 범위 | 난이도 | 설명 |
|---------|--------|------|
| 1~10 | 튜토리얼 | 기본 조작 학습, 쉬움 |
| 11~30 | 초중반 | 점진적 난이도 상승, 빌드 학습 |
| 31~50 | 중반 | 빌드 중요, 준비 없이는 어려움 |
| 51~70 | 중후반 | 장비 최적화 필수, 등급 업그레이드 권장 |
| 71~90 | 후반 | 영웅/전설 장비 필요, 높은 플레이어 스킬 요구 |
| 91~100 | 최종 | 최고 난이도, 완벽한 빌드와 스킬 필요 |

## 층별 보상 테이블 구조

```csharp
[CreateAssetMenu(fileName = "NewRewardTable", menuName = "Grpg2dh/Tower/RewardTable")]
public class RewardTableSO : ScriptableObject
{
    [SerializeField] private int _floorRangeMin;
    [SerializeField] private int _floorRangeMax;
    [SerializeField] private RewardEntry[] _rewards;
}

[System.Serializable]
public struct RewardEntry
{
    public ScriptableObject rewardItem;
    public float dropChance;
    public int minAmount;
    public int maxAmount;
}
```

## 절차적 생성 가이드

### 방 타입

```csharp
public enum RoomType
{
    Normal,      // 일반 전투
    Elite,       // 강화 몬스터
    Treasure,    // 보물
    Shop,        // 상점
    Rest,        // 휴식/회복
    Event,       // 랜덤 이벤트
    Boss         // 보스
}
```

### 층별 방 구성 (권장)

| 층 | 방 수 | 필수 방 |
|----|-------|--------|
| 일반 | 5~8 | Normal x3~5, Treasure x1, Rest x1 |
| 보스 층 (x0) | 3~4 | Normal x1~2, Rest x1, Boss x1 |
| 상점 층 (x5) | 5~7 | Normal x2~3, Shop x1, Treasure x1, Rest x1 |

## 참조

- 게임 기획 전체: `Prompts/PLAN.md`
- 아이템 스키마: `/item-data-schema` 스킬
- 게임 시스템 요약: `game-systems-knowledge` 스킬
