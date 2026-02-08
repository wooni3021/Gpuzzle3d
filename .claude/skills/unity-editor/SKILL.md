---
name: unity-editor
description: Unity Editor MCP 도구를 사용하여 Unity 에디터를 자동화할 때 사용. GameObject 관리, Scene 조작, Asset 생성, Play Mode 테스트 등의 워크플로우를 안내한다.
user-invocable: false
allowed-tools: mcp__unity-editor-mcp__*
---

# Unity Editor MCP 활용 가이드

Unity Editor MCP를 통해 Unity 에디터를 코드 없이 직접 제어할 수 있다.

## 전제 조건

- Unity 에디터가 **실행 중**이어야 한다
- Unity 프로젝트에 `unity-editor-mcp` 패키지가 설치되어 있어야 한다
- 에디터가 **foreground** 상태에서만 MCP가 정상 작동한다

## 도구 카테고리

### 1. GameObject 관리
- 생성, 삭제, 복제, 이동, 회전, 스케일 조작
- 컴포넌트 추가/제거
- 계층구조(Hierarchy) 탐색

### 2. Scene 관리
- Scene 열기, 저장, 새 Scene 생성
- Scene 내 오브젝트 검색
- Scene 뷰 카메라 조작

### 3. Asset 관리
- Asset 생성 (Material, ScriptableObject 등)
- Asset 검색, 임포트 설정
- Prefab 생성 및 수정

### 4. Script 관리
- C# 스크립트 생성 및 수정
- 컴파일 상태 확인
- 어셈블리 정보 조회

### 5. Play Mode
- Play/Stop/Pause 제어
- 런타임 데이터 조회
- 디버그 로그 확인

### 6. UI 자동화
- Canvas, UI 요소 생성
- 레이아웃 설정

### 7. 에디터 제어
- Inspector 값 변경
- 에디터 프리퍼런스 조회/설정
- Console 로그 확인

## 주요 워크플로우

### 새 기능 구현 흐름

```
1. Write/Edit 도구로 C# 스크립트 작성
2. MCP로 컴파일 상태 확인
3. MCP로 Prefab 또는 GameObject 생성
4. MCP로 컴포넌트 추가 및 설정
5. MCP로 Scene에 배치
6. MCP로 Play Mode 실행하여 테스트
7. 결과 확인 후 Play Mode 종료
```

### ScriptableObject 에셋 생성

```
1. Write 도구로 SO 클래스 작성
2. MCP로 컴파일 확인
3. MCP로 SO 에셋 인스턴스 생성
4. MCP로 필드 값 설정
```

### Prefab 워크플로우

```
1. MCP로 빈 GameObject 생성
2. MCP로 필요한 컴포넌트 추가 (SpriteRenderer, Collider2D 등)
3. MCP로 값 설정 (스프라이트, 크기, 레이어 등)
4. MCP로 Prefab으로 저장
```

## 자주 쓰는 도구 조합 패턴

### 패턴 A: 캐릭터 프리팹 생성
1. GameObject 생성 → SpriteRenderer 추가 → Animator 추가 → Rigidbody2D 추가 → BoxCollider2D 추가 → 커스텀 스크립트 추가 → Prefab 저장

### 패턴 B: UI 화면 구성
1. Canvas 생성 → Panel 추가 → Text/Button/Image 배치 → 레이아웃 설정 → 이벤트 연결

### 패턴 C: 테스트 실행
1. Scene 저장 → Play Mode 진입 → 로그 확인 → Play Mode 종료

## 주의사항

- **에디터가 반드시 열려있어야** MCP 도구가 작동한다
- Play Mode 중에는 Scene 저장 불가
- 대량 작업 시 `AssetDatabase.Refresh()` 호출이 필요할 수 있다
- Prefab 수정 시 원본 Prefab에 반영하려면 Apply 단계가 필요하다
- 에디터 MCP 연결이 끊어진 경우 Unity 에디터를 재시작해야 할 수 있다
