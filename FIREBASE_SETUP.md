# Firebase 설정 가이드

## Step 1: Firebase 프로젝트 생성

1. [Firebase 콘솔](https://console.firebase.google.com/)에 Google 계정으로 로그인
2. **"프로젝트 추가"** 클릭
3. 프로젝트 이름 입력 (예: `timing-game-class`)
4. Google 애널리틱스는 **비활성화** → **"프로젝트 만들기"**

## Step 2: Realtime Database 생성

1. 좌측 메뉴에서 **"빌드" → "Realtime Database"** 선택
2. **"데이터베이스 만들기"** 클릭
3. 위치 선택: `asia-northeast3` (서울) 권장
4. **"테스트 모드에서 시작"** 선택 → **"사용 설정"**

> ⚠️ 테스트 모드는 30일 후 만료됩니다. 이후에는 규칙을 수정해야 합니다.

## Step 3: 웹 앱 등록

1. 프로젝트 개요 페이지에서 **`</>`** (웹) 아이콘 클릭
2. 앱 닉네임 입력 (예: `timing-game-web`)
3. **"앱 등록"** 클릭
4. 표시되는 `firebaseConfig` 객체를 복사

## Step 4: 설정 적용

`firebase-config.js` 파일을 열고 아래 형식으로 교체:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "your-project.firebaseapp.com",
  databaseURL: "https://your-project-default-rtdb.firebaseio.com",
  projectId: "your-project",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

## Step 5: 사용 방법

1. 교사는 `index.html`을 웹 서버로 실행 (로컬 또는 호스팅)
2. 학생들에게 `student.html` 주소 공유
3. 학생들은 이름 입력 후 게임 참여!

---

### 간단한 로컬 서버 실행 (선택사항)

Python이 설치되어 있다면:
```bash
cd "d:\Onedrive\[★2023~년]\학급운영\게임\100분의1초"
python -m http.server 8000
```

그 후 브라우저에서:
- 교사: `http://localhost:8000/index.html`
- 학생: `http://localhost:8000/student.html`
