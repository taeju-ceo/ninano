# 니나노 앱 — Vercel 배포 가이드

## 📦 폴더 구조
```
ninanao/
├── public/
│   ├── index.html       ← 앱 진입 HTML
│   ├── manifest.json    ← PWA 설정
│   ├── icon-192.png     ← 앱 아이콘
│   └── icon-512.png     ← 앱 아이콘 (큰 사이즈)
├── src/
│   ├── index.js         ← React 진입점
│   └── App.jsx          ← 니나노 앱 본체
├── package.json
├── vercel.json
└── README.md
```

---

## 🚀 배포 방법 (5분 완성)

### 1단계 — GitHub에 업로드
1. [github.com](https://github.com) 가입 (무료)
2. 오른쪽 상단 **+** → **New repository**
3. 이름: `ninanao` 입력 → **Create repository**
4. 화면 안내에 따라 이 폴더 전체를 업로드
   - "uploading an existing file" 링크 클릭 → 폴더 드래그 앤 드롭 → **Commit**

### 2단계 — Vercel에 배포
1. [vercel.com](https://vercel.com) 접속 → GitHub 계정으로 로그인
2. **Add New → Project** 클릭
3. GitHub에서 `ninanao` 저장소 선택 → **Import**
4. 설정 변경 없이 **Deploy** 클릭
5. 1~2분 후 완료! 🎉

> 배포 완료 후 `https://ninanao.vercel.app` 형태의 링크가 생성됩니다.
> (이미 사용 중이면 `ninanao-demo` 등 다른 이름 사용)

---

## 📱 홈 화면에 추가하는 방법 (사용자에게 전달)

### 아이폰 (iOS Safari)
1. Safari에서 링크 열기
2. 하단 공유 버튼 (□↑) 탭
3. **"홈 화면에 추가"** 선택
4. 이름 확인 후 **추가** 탭

### 안드로이드 (Chrome)
1. Chrome에서 링크 열기
2. 우상단 메뉴 (⋮) 탭
3. **"앱 설치"** 또는 **"홈 화면에 추가"** 선택
4. **설치** 탭

---

## 💡 팁
- Vercel은 **무료 플랜**으로 충분합니다 (월 100GB 대역폭)
- GitHub에 코드를 수정해서 올리면 **자동으로 재배포**됩니다
- 커스텀 도메인 연결도 Vercel에서 무료로 가능합니다

---

문의: help@ninanao.kr
