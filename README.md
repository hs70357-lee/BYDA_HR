# BYDA 인사평가

BYDA 임직원 전용 인사평가 도구. GitHub Pages(정적 페이지)로 배포하고, 로그인과 데이터 저장은 Firebase(Google 로그인 + Firestore)를 씁니다.
`@bydasensor.com` 회사 Google 계정만 로그인할 수 있습니다.

## 처음 한 번 설정

1. **Firebase 프로젝트 만들기**: https://console.firebase.google.com 에서 새 프로젝트를 만듭니다(Analytics는 꺼도 됩니다).
2. **웹 앱 등록**: 프로젝트 설정 → 내 앱 → 웹(`</>`)을 추가하고, 표시되는 `apiKey`, `authDomain`, `projectId`, `appId` 값을 `index.html`의 `FB_CONFIG`에 넣습니다.
3. **로그인 켜기**: Authentication → 로그인 방법 → **Google** 사용 설정.
4. **허용 도메인 추가**: Authentication → 설정 → 승인된 도메인에 `hs70357-lee.github.io` 추가.
5. **DB 만들기**: Firestore Database → 데이터베이스 만들기(프로덕션 모드, 위치 `asia-northeast3` 서울).
6. **보안 규칙 적용**: Firestore → 규칙 탭에 `firestore.rules` 내용을 붙여넣고 게시.
7. **인사 관리자 지정**: Firestore → 데이터에서 컬렉션 `admins`, 문서 ID를 관리자 회사 이메일(소문자, 예: `hr@bydasensor.com`)로 만듭니다. 필드는 아무거나 하나(예: `on: true`).
   여러 명이면 문서를 여러 개 만듭니다.

## GitHub Pages 배포

저장소 Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `/ (root)` → Save.
몇 분 뒤 https://hs70357-lee.github.io/BYDA_HR/ 에서 열립니다.

## 사용 순서

1. 관리자가 로그인 → **기본 설정으로 시작**.
2. 직원들에게 주소를 공유하고 한 번씩 로그인하게 합니다(로그인해야 대상자 검색에 이름이 나옵니다).
3. 관리자가 **인사 관리 → 대상자 관리**에서 직원과 1차 평가자를 등록합니다.

## 권한 요약

| 누가 | 볼 수 있는 것 |
|---|---|
| 직원 | 본인 자기평가, 본인이 쓴 1차 평가 |
| 관리자(`admins`) | 모든 평가, 최종 등급, 설정 |

팀장은 팀원의 자기평가 제출 여부만 보고 내용은 볼 수 없습니다.
