# Walk-멍

반려견 산책 추적 및 관리 앱

## 기술 스택

- React Native + Expo
- TypeScript
- Expo Router
- Zustand (상태 관리)
- Styled Components
- Supabase (인증/데이터베이스)
- Kakao Map (지도)
- Expo Location (위치 서비스)

## 시작하기

### 1. 의존성 설치

```bash
npm install
```

### 2. 환경 변수 설정

`.env` 파일을 생성하고 다음 변수를 설정하세요:

```
EXPO_PUBLIC_SUPABASE_URL=your_supabase_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 3. 앱 실행

```bash
npm start
```

### 4. Kakao Map 설정

`lib/kakao.ts` 파일에서 `KAKAO_APP_KEY`를 실제 Kakao App Key로 교체하세요.

## 프로젝트 구조

```
/app
  /(auth)         # 인증 화면 (로그인, 회원가입)
  /(tabs)         # 탭 네비게이션 (지도, 메인)
  /mypage         # 마이페이지
  /walk           # 산책 관련 화면
/components
  /layout         # 레이아웃 컴포넌트
  /ui             # UI 컴포넌트
/lib              # 유틸리티 함수
/store            # Zustand 스토어
/styles           # 디자인 토큰
```

## Supabase 데이터베이스 스키마

프로젝트는 다음 테이블을 사용합니다:

- `profiles` - 사용자 프로필
- `dogs` - 강아지 정보
- `walks` - 산책 기록
- `walk_points` - 산책 경로 포인트

자세한 스키마는 `walk-mung-cursor-prompts.md` 파일을 참고하세요.

