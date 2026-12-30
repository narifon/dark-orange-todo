# 할 일 목록 — PC · 모바일 실시간 동기화 가이드

이 폴더(`todo-sync-app`)는 **다크 오렌지 투두리스트 앱**에 **Firebase Firestore + Google 로그인 실시간 자동 동기화**를 연결한 완성형 웹앱(PWA)입니다.  
무료 요금제(Spark)만으로도 개인 사용에 충분합니다.

## 구성 파일
- `index.html` — 투두리스트 앱 본체 (실시간 동기화, 드래그 앤 드롭, JSON 백업 포함)
- `firebase-config.js` — Firebase 프로젝트 설정값을 붙여넣는 파일
- `firestore.rules` — 본인 계정만 데이터를 읽고 쓸 수 있게 막는 보안 규칙
- `manifest.webmanifest` / `icon.svg` — PC·모바일 홈 화면 설치(앱 아이콘)용

---

## 설정 방법 (약 5분)

### 1단계. Firebase 프로젝트 만들기
1. [Firebase 콘솔](https://console.firebase.google.com)에 Google 계정으로 로그인합니다.
2. **프로젝트 만들기**를 눌러 원하는 이름(예: `my-todo-app`)으로 생성합니다. (Google 애널리틱스는 꺼도 됩니다.)

### 2단계. Google 로그인 켜기
1. 왼쪽 메뉴 **빌드 → Authentication** → **시작하기**
2. **로그인 방법** 탭 → **Google** 선택 → **사용 설정** 켜기 → 이메일 선택 → **저장**

### 3단계. Firestore 데이터베이스 만들기 & 보안 규칙 적용
1. 왼쪽 메뉴 **빌드 → Firestore Database** → **데이터베이스 만들기** (위치: `asia-northeast3 (서울)` 추천)
2. **규칙** 탭으로 이동해 [`firestore.rules`](./firestore.rules) 내용을 그대로 붙여넣고 **게시**합니다.

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

### 4단계. 웹 앱 설정값(`firebaseConfig`) 붙여넣기
1. Firebase 콘솔 왼쪽 위 톱니바퀴 → **프로젝트 설정** → 아래 **내 앱**에서 **`</>` (웹)** 아이콘 클릭
2. 앱 닉네임 입력 후 **앱 등록** → 화면에 표시되는 `firebaseConfig` 값을 복사합니다.
3. [`firebase-config.js`](./firebase-config.js) 파일의 `window.FIREBASE_CONFIG = { ... };` 부분에 붙여넣고 저장합니다.

### 5단계. 무료 웹 주소로 올리기 (PC·모바일 접속용)
> Google 로그인은 `file://` 대신 `https://` 웹 주소에서 동작합니다.

- **가장 쉬운 방법 — Netlify Drop**: [app.netlify.com/drop](https://app.netlify.com/drop)에 이 폴더(`todo-sync-app`)를 통째로 끌어다 놓으면 바로 `https://xxxx.netlify.app` 주소가 생성됩니다.
- **또는 GitHub Pages / Vercel / Firebase Hosting** 중 편한 곳에 올려도 동일하게 동작합니다.
- 배포 후 생성된 도메인(`xxxx.netlify.app` 등)을 Firebase 콘솔 **Authentication → Settings → 승인된 도메인**에 **도메인 추가**로 등록하세요.

---

## 사용 방법
1. PC와 모바일에서 배포된 주소로 접속해, 상단 **`로컬` / `로그인 필요`** 배지를 클릭합니다.
2. **Google 로그인**으로 같은 계정으로 로그인하면 즉시 **`동기화됨`**(주황 점)으로 바뀌며 실시간 연동이 시작됩니다.
3. 모바일(Safari/Chrome) 메뉴의 **홈 화면에 추가**를 누르면 네이티브 앱처럼 아이콘으로 열 수 있습니다.
4. 만약 이전에 로컬로 쓰던 목록이 있다면 동기화 모달의 **현재 기기 목록 업로드** 버튼으로 한 번에 클라우드로 올릴 수 있습니다.
