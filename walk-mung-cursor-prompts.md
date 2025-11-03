
# Walk-멍 — Cursor Prompt Pack (Design-Locked)

> **목표:** 첨부된 6개 화면 시안을 **디자인 변경 없이 그대로** 구현하고, React Native + Expo + Supabase + Kakao Map으로 핵심 기능을 완성한다. 아래 프롬프트들은 Cursor/ChatGPT에 그대로 붙여 넣어 사용한다.

---

## 0) 프로젝트 맥락
- 앱명: **Walk-멍**
- 제공된 시안(6장): 로그인, 회원가입, 지도(메인), 메인 상세, 마이페이지, 산책 중(트래킹)
- **중요:** 색상/여백/폰트 분위기/둥근-pill 버튼/상단 발바닥 로고/하단 곡선 바 등 **레이아웃·스타일 절대 변경 금지**. 위치/크기/간격을 시안과 동일하게 유지한다.

---

## 1) 전역 가드레일 (모든 작업 시작 시 붙여넣기)

```
너는 UI 시안 준수 감시자다.
반드시 다음을 지켜 코드를 작성하라:

1) 디자인 잠금 (Design Lock)
   - 시안의 색상 톤, 배경, 라운드 값, 버튼 형태, 아이콘 위치, 여백(패딩/마진), 폰트 크기/두께, 정렬을 **동일하게** 유지.
   - "더 보기 좋게" 같은 임의 수정 금지. 임의 컴포넌트 교체 금지.

2) 기술 스택
   - React Native + Expo Router
   - 상태: Zustand (또는 Context)
   - 스타일: Styled-Components **또는** Tailwind-RN 중 하나 선택하되 프로젝트 전역 일관성 유지
   - Auth/DB: Supabase
   - 지도/마커/위치: Kakao Map JS SDK (웹뷰) 또는 react-native-kakao-maps(대안) + expo-location

3) 접근 권한
   - 위치 권한(포그라운드) 요청 및 예외 처리.
   - iOS/Android 각 Info 설정 주석으로 안내.

4) 코드 품질
   - 폴더 구조 일관성, 컴포넌트 분리, 타입 가드(가능 시 TS), 오류/로딩 상태 표준 처리.

5) 디자인 토큰 (시안에서 추출/근사)
   - 배경 연핑크: `#F6E6E6` 근사
   - 버튼 연핑크: `#F0D6D6` 근사
   - 포커스 그림자(은은한): rgba(0,0,0,0.08)
   - 텍스트 기본: `#2B2B2B`
   - 보조 텍스트(회색): `#8A8A8A`
   - 경고/강조(연노랑 칩): `#FFF7C7`
   ※ 실제 시안과 차이나면 즉시 상수만 조정하고 레이아웃은 절대 변경하지 말 것.

6) 네비게이션
   - 라우트 이름과 헤더 유무를 시안과 맞춤. (상단 발바닥 로고 영역은 커스텀 헤더로 구현)

7) 성능/배터리
   - 트래킹 중 위치 업데이트 간격/정확도 튜닝 옵션 노출.
```

---

## 2) 초기 세팅 프롬프트

```
Expo + TypeScript 프로젝트를 생성하고 다음을 설정하라:
- expo, expo-router, react-native-gesture-handler, styled-components, zustand
- supabase-js
- expo-location
- Kakao Map 사용을 위한 WebView(react-native-webview) 설치
- eslint/prettier 기본 설정

폴더 구조:
/app
  /(auth)/login.tsx
  /(auth)/signup.tsx
  /(tabs)/map.tsx
  /(tabs)/home.tsx     // 메인 상세
  /mypage/index.tsx
  /walk/tracking.tsx
/components
  /ui/Button.tsx
  /ui/Input.tsx
  /ui/Card.tsx
  /layout/HeaderPaw.tsx  // 상단 발바닥 로고
/lib
  /supabase.ts
  /kakao.ts
  /location.ts
/store
  /auth.ts
  /profile.ts
  /walk.ts
/styles
  /tokens.ts   // 색/공통 라운드/그림자 상수

전역 테마(스타일 토큰)와 HeaderPaw 컴포넌트를 만들고, 시안의 상단 로고/여백/그림자를 복제하라.
```

---

## 3) 데이터 모델 (Supabase)

### 테이블
- `profiles`
  - `id (uuid, pk)`
  - `email (text)`
  - `phone (text)`
  - `name (text)`
  - `age (int)`
  - `region (text)`
  - `avatar_url (text)`

- `dogs`
  - `id (uuid, pk)`
  - `owner_id (uuid, fk -> profiles.id)`
  - `name (text)`
  - `sex (text)`
  - `height_cm (int)`
  - `weight_kg (int)`
  - `traits (text[])`
  - `notes (text)`
  - `preferred_area (text)`

- `walks`
  - `id (uuid, pk)`
  - `user_id (uuid, fk -> profiles.id)`
  - `dog_id (uuid, fk -> dogs.id)`
  - `started_at (timestamptz)`
  - `ended_at (timestamptz)`
  - `distance_km (numeric)`
  - `calories (numeric)`

- `walk_points` (경로 추적)
  - `id (bigint, pk)`
  - `walk_id (uuid, fk -> walks.id)`
  - `ts (timestamptz)`
  - `lat (numeric)`
  - `lng (numeric)`

인덱스: `walk_points (walk_id, ts)`

---

## 4) 화면별 구현 프롬프트

### A) 로그인 화면 `/ (auth)/login.tsx`
```
시안과 **동일한 레이아웃/색상/곡률**로 로그인 화면을 구현하라.

요구사항:
- 상단 발바닥 로고, 환영 문구, 두 개의 넓은 pill 버튼(이메일로 로그인, 카카오로 로그인), 하단 "계정이 없으신가요?"
- Supabase 이메일/비밀번호 로그인
- 카카오 로그인은 Kakao SDK(웹뷰 OAuth) 트리거만 연결. 토큰 수신 후 Supabase Auth와 연동(커스텀 토큰 전략 주석)
- 로딩/에러 상태 토스트
- 접근성 레이블

검증 항목:
- 버튼 간 간격/라운드/그림자/텍스트 두께가 시안과 동일
- iPhone 13/SE, Pixel 6에서 동일하게 보임
```

### B) 회원가입 화면 `/ (auth)/signup.tsx`
```
시안과 동일하게: 상단 로고, 제목 '회원가입하기', 입력 4개(이메일, 전화번호, 비밀번호, 비밀번호 확인), 큰 '가입하기' 버튼.

기능:
- 클라이언트 검증(비밀번호 일치, 이메일 형식)
- supabase.auth.signUp + profiles 초기행 upsert
- 성공 시 로그인으로 이동
- 입력 에러 메시지 시안 톤 유지(회색 작은 텍스트)

레이아웃/간격/placeholder 스타일을 시안과 픽셀 단위로 맞춘다.
```

### C) 지도(메인) 화면 `/ (tabs)/map.tsx`
```
배경 연핑크, 상단 발바닥 로고, 우측 햄버거 아이콘 위치를 **시안과 동일**하게 구현.
Kakao Map을 WebView로 로드하고 현재 위치를 중앙에 마커로 표시.

기능:
- expo-location으로 권한 요청 → 허용/거부 분기
- 위치 수신 성공 시: 마커 갱신, 지도의 center 이동
- 햄버거 버튼 → 마이페이지로 이동

성능:
- 위치 watchOptions(accuracy/battery) 주석 제공
```

### D) 메인 상세 화면 `/ (tabs)/home.tsx`
```
시안의 카드 구성(최근 산책, 일기장, 강아지 프로필, 하단 토글 버튼)을 **디자인 그대로** 구현.

기능:
- 최근 산책 거리: Supabase에서 최신 walk 조회, km 표시(없으면 0.0)
- 일기장: "새로운 글" 버튼만 우선 연결(후속 화면 TODO)
- 강아지 프로필 카드: 정보 표기 + 연필 아이콘 터치 시 수정 모달
- "현재 위치에서 시작하기" 스위치/버튼 → /walk/tracking 진입
```

### E) 마이페이지 `/mypage/index.tsx`
```
시안의 섹션 카드(내 프로필, 히스토리, 환경설정, FAQ, 모드 바꾸기, START WALK, DROP OFF)를 동일 배치.

기능:
- 프로필 폼: profiles 테이블 연동(불러오기/업데이트)
- 히스토리: 최근 산책 요약(distance, calories)
- START WALK → /tabs/map 또는 /walk/tracking
- DROP OFF → (TODO) 매칭 화면 라우팅만 연결

디자인 주의:
- 왼쪽 상단 뒤로가기 아이콘, 상단 로고 위치, 둥근 카드 반경/그림자 동일
```

### F) 산책 중(트래킹) `/walk/tracking.tsx`
```
시안의 대형 카드, 하단 곡선 바, 좌/우 버튼 칩(소요시간, 남은 시간, 긴급연결)을 동일 스타일로 구현.

기능:
- 트래킹 시작/종료: walks 행 생성/종료 + walk_points 스트리밍 저장
- 타이머 표시(시:분:초)
- 거리 계산(Haversine)
- 긴급연결: 특정 전화번호로 dial launch

성능/안정성:
- 앱 백그라운드 이동 시 위치 기록 유지(가능하면 TaskManager/BackgroundLocation 안내 주석)
```

---

## 5) 네비게이션 라우트 표

| 화면 | 경로 |
|---|---|
| 로그인 | /(auth)/login |
| 회원가입 | /(auth)/signup |
| 지도(메인) | /(tabs)/map |
| 메인 상세 | /(tabs)/home |
| 마이페이지 | /mypage |
| 산책 중 | /walk/tracking |

- 탭 구성: map, home 2개 탭을 기본으로 배치 가능(시안 우선).

---

## 6) 권한 및 플랫폼 설정 메모

- iOS `app.json`:
  ```json
  {
    "ios": {
      "infoPlist": {
        "NSLocationWhenInUseUsageDescription": "산책 경로를 기록하기 위해 위치가 필요합니다."
      }
    }
  }
  ```
- Android `app.json`:
  ```json
  {
    "android": {
      "permissions": ["ACCESS_FINE_LOCATION", "ACCESS_COARSE_LOCATION"]
    }
  }
  ```

---

## 7) Kakao Map 연동 노트

```
- WebView로 kakao map 로드 시: 앱 키, origin 설정, 지도 초기화 스크립트 주석 제공.
- 위치 업데이트 메시지를 postMessage로 WebView에 전달 → 마커/센터 갱신.
- 마커 스타일은 시안 톤에 맞춘 커스텀 SVG 사용(색 변경 없이).
```

---

## 8) QA 체크리스트 (수락 기준)

- [ ] 각 화면의 여백/정렬/라운드/색상 값이 시안과 **시각적으로 동일**
- [ ] 해상도 변화(iPhone SE~Pro Max, Pixel 6)에서 깨짐 없음
- [ ] 로그인/가입/프로필 수정/트래킹/저장/조회 흐름 정상
- [ ] 백버튼/햄버거/토글 등 상호작용 위치 동일
- [ ] 위치 권한 거부 시 우아한 디그레이드
- [ ] 트래킹 중 배터리 소모 과다 없음(업데이트 주기 조절)

---

## 9) Cursor 사용법 제안

1) **전역 가드레일** 블록을 먼저 붙여넣고, 파일/화면 단위로 아래 **화면별 프롬프트**를 순서대로 입력.
2) 생성된 코드에서 스타일 토큰만 미세 조정하여 시안 색감을 1:1로 맞춘다(레이아웃 변경 금지).
3) 로컬에서 이미지 시안과 나란히 비교하며 픽셀 단위 확인.


