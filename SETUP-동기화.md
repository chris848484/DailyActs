# 기기 간 동기화 설정 (Firebase)

읽은 표시(체크)가 다른 폰·브라우저에서도 이어지게 하려면 Firebase 프로젝트 하나가 필요합니다.
로그인 없이 **6자리 동기화 코드**로 기기를 연결하는 방식입니다. (무료 등급으로 충분)

설정을 안 하면 앱은 기존처럼 **이 기기 로컬 저장**으로만 동작합니다.

## 1. Firebase 프로젝트 만들기
1. https://console.firebase.google.com 접속 → **프로젝트 추가**
2. 이름(예: `acts-devo`) 입력, 애널리틱스는 꺼도 됨 → 생성

## 2. Firestore 데이터베이스 켜기
1. 왼쪽 메뉴 **빌드 → Firestore Database → 데이터베이스 만들기**
2. 위치는 `asia-northeast3`(서울) 권장
3. **프로덕션 모드**로 시작 (규칙은 4단계에서 설정)

## 3. 익명 로그인 켜기
1. **빌드 → Authentication → 시작하기**
2. **Sign-in method** 탭 → **익명(Anonymous)** → 사용 설정 → 저장

## 4. 보안 규칙 설정
Firestore Database → **규칙(Rules)** 탭에 아래를 붙여넣고 **게시**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /devo/{code} {
      allow read, write: if request.auth != null
        && code.matches('^[A-Z0-9]{6}$');
    }
  }
}
```

> 익명 로그인을 거친 사용자만, 6자리 코드 문서에만 접근할 수 있습니다.
> 코드를 아는 사람은 그 코드의 진행 상태를 읽고 쓸 수 있으니, 코드는 개인적으로만 공유하세요.

## 5. 웹 앱 등록 후 설정값 복사
1. **프로젝트 설정(톱니바퀴) → 일반 → 내 앱 → 웹 앱 추가(</> 아이콘)**
2. 앱 닉네임 입력 → 등록 (Hosting은 선택)
3. 표시되는 `firebaseConfig` 값을 복사

## 6. index.html에 붙여넣기
`index.html` 상단의 `window.FIREBASE_CONFIG` 부분을 복사한 값으로 채웁니다:

```html
<script>
  window.FIREBASE_CONFIG = {
    apiKey: "AIza...",
    authDomain: "acts-devo.firebaseapp.com",
    projectId: "acts-devo",
    storageBucket: "acts-devo.appspot.com",
    messagingSenderId: "1234567890",
    appId: "1:1234567890:web:abcdef..."
  };
</script>
```

저장하면 앱 홈 상단에 **"동기화 켜짐 · 코드"** 바가 나타납니다.

## 사용 방법
- **폰 A**: 앱을 열면 자동으로 코드가 생깁니다(예: `A3K9Q2`). 홈 상단 동기화 바 → **복사**.
- **폰 B / 다른 브라우저**: 동기화 바 → **기기 연결** → 폰 A의 코드 입력 → **연결**.
- 이제 두 기기의 읽은 표시가 실시간으로 같이 움직입니다.
- 서로 다른 날짜를 각자 체크해도 병합되며, 오프라인에서 체크한 것도 다시 연결되면 반영됩니다.

## 배포 (폰에서 접속하려면)
폰에서 열려면 앱이 URL로 접근 가능해야 합니다. 가장 쉬운 방법은 **Firebase Hosting**:

```
npm install -g firebase-tools
firebase login
firebase init hosting     # public 디렉터리를 프로젝트 폴더로 지정, SPA 아니오
firebase deploy
```

또는 GitHub Pages, Netlify 등 어떤 정적 호스팅이든 `index.html` + `devotional-data.js`를 올리면 됩니다.

> 참고: `devotional-data.js`에는 개역개정 본문이 포함됩니다. 공개 배포 전 저작권 확인이 필요합니다.
