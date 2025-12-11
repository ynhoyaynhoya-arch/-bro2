# Deployment Guide 🚀

Korean Food Order Gacha RPG v3.0 GitHub Pages 배포 가이드

## 📋 목차

- [빠른 배포](#-빠른-배포)
- [상세 배포 가이드](#-상세-배포-가이드)
- [커스텀 도메인 설정](#-커스텀-도메인-설정)
- [문제 해결](#-문제-해결)

---

## ⚡ 빠른 배포

**5분만에 배포 완료!** 서버 설정이나 복잡한 빌드 과정이 필요 없습니다.

### 1. 저장소 준비
```bash
# Option A: Fork this repository
1. 이 저장소의 "Fork" 버튼 클릭
2. 자신의 GitHub 계정으로 복사

# Option B: Create new repository
1. GitHub에서 새 저장소 생성
2. index.html 파일 업로드
```

### 2. GitHub Pages 활성화
```bash
1. 저장소 → Settings 탭 클릭
2. 왼쪽 메뉴에서 "Pages" 클릭
3. Source: "Deploy from a branch" 선택
4. Branch: "main" 선택
5. Folder: "/ (root)" 선택
6. "Save" 버튼 클릭
```

### 3. 접속 확인
```
5-10분 후 다음 URL에서 게임 실행:
https://your-username.github.io/repository-name/

예시: https://jay123.github.io/korean-food-rpg/
```

**🎮 배포 완료! 링크를 공유하여 다른 사람들도 즐길 수 있습니다.**

---

## 📖 상세 배포 가이드

### Step 1: GitHub 저장소 생성

#### 옵션 A: Fork 사용 (추천)
```bash
1. 이 저장소의 "Fork" 버튼 클릭
2. Repository name 변경 (선택사항):
   - korean-food-rpg
   - my-food-game
   - food-order-game 등

3. "Create fork" 클릭
4. 자동으로 모든 파일이 복사됨
```

#### 옵션 B: 새 저장소 생성
```bash
1. GitHub에서 "New repository" 클릭
2. Repository name 입력:
   - korean-food-rpg (권장)
   - food-game
   - 원하는 이름

3. Public/Private 선택:
   - Public: 누구나 접근 가능 (권장)
   - Private: GitHub Pro 계정 필요

4. "Create repository" 클릭
```

### Step 2: 파일 업로드 (옵션 B 사용 시)

#### 웹 인터페이스 사용
```bash
1. "uploading an existing file" 클릭
2. index.html 파일 드래그 앤 드롭
3. 추가 문서 파일들 업로드 (선택사항):
   - README.md
   - CHANGELOG.md
   - FEATURES.md

4. Commit 메시지 작성: "Add Korean Food Order RPG v3.0"
5. "Commit changes" 클릭
```

#### Git 명령어 사용
```bash
git clone https://github.com/your-username/repository-name.git
cd repository-name

# 파일 복사 후
git add .
git commit -m "Add Korean Food Order RPG v3.0"
git push origin main
```

### Step 3: GitHub Pages 설정

#### 상세 설정 과정
```bash
1. 저장소 메인 페이지에서 "Settings" 탭 클릭
2. 왼쪽 사이드바에서 "Pages" 메뉴 찾기
3. Source 섹션에서:
   - "Deploy from a branch" 선택
   - Branch: "main" (또는 "master") 선택
   - Folder: "/ (root)" 선택

4. "Save" 버튼 클릭
5. 상단에 초록색 체크마크와 함께 URL 표시:
   "Your site is published at https://username.github.io/repo-name/"
```

#### 배포 상태 확인
```bash
1. Actions 탭에서 배포 진행 상황 확인
2. 초록색 체크마크가 나타나면 배포 완료
3. 보통 2-10분 정도 소요
```

### Step 4: 접속 테스트

#### 기본 URL 패턴
```
https://your-username.github.io/repository-name/

실제 예시:
- https://jay123.github.io/korean-food-rpg/
- https://alice.github.io/food-game/
- https://developer99.github.io/my-rpg/
```

#### 테스트 항목
```bash
✅ 게임 로딩 확인
✅ 직업 선택 화면 표시
✅ 포인트 시스템 동작
✅ 무기 뽑기 기능
✅ 로컬스토리지 저장/로드
✅ 모바일 반응형 디자인
```

---

## 🌐 커스텀 도메인 설정

GitHub Pages에서 자신만의 도메인을 사용할 수 있습니다.

### 도메인 구매 및 설정
```bash
1. 도메인 구매 (예: my-food-rpg.com)
2. DNS 설정에서 다음 추가:
   - A record: 185.199.108.153
   - A record: 185.199.109.153  
   - A record: 185.199.110.153
   - A record: 185.199.111.153
   
3. CNAME record: www.my-food-rpg.com → your-username.github.io
```

### GitHub 설정
```bash
1. 저장소 Settings → Pages
2. Custom domain에 도메인 입력: my-food-rpg.com
3. "Save" 클릭
4. "Enforce HTTPS" 체크 (권장)
5. DNS 전파 대기 (최대 24시간)
```

---

## 🎯 배포 최적화

### 파일 구조 권장사항
```
repository-name/
├── index.html          # 메인 게임 파일 (필수)
├── README.md           # 프로젝트 설명 (권장)
├── CHANGELOG.md        # 버전 히스토리 (선택)
├── FEATURES.md         # 기능 설명 (선택)
├── LICENSE            # 라이센스 (선택)
└── assets/           # 에셋 폴더 (향후 확장용)
    ├── images/
    ├── sounds/
    └── data/
```

### SEO 최적화
```html
<!-- index.html에 추가 권장 -->
<meta name="description" content="Korean Food Order Gacha RPG - 무료 웹 게임">
<meta name="keywords" content="게임, RPG, 가챠, 음식, 한국">
<meta property="og:title" content="Korean Food Order Gacha RPG">
<meta property="og:description" content="직업 시스템과 무기 뽑기가 있는 재미있는 웹 게임">
<meta property="og:url" content="https://your-username.github.io/repository-name/">
<meta property="og:type" content="website">
```

### 성능 최적화
```bash
✅ 단일 HTML 파일 구조로 로딩 시간 최소화
✅ CSS/JS 인라인으로 HTTP 요청 감소
✅ localStorage 사용으로 서버 요청 불필요
✅ 모바일 최적화로 모든 기기에서 부드러운 실행
```

---

## ❗ 문제 해결

### 일반적인 문제들

#### 1. 페이지가 로딩되지 않을 때
```bash
문제: 404 Error 또는 빈 페이지

해결책:
✅ GitHub Pages 설정 확인 (Settings → Pages)
✅ 파일명이 정확히 "index.html"인지 확인
✅ 브라우저 캐시 삭제 (Ctrl+F5)
✅ 2-10분 대기 후 다시 접속
✅ Actions 탭에서 배포 상태 확인
```

#### 2. 저장 기능이 작동하지 않을 때
```bash
문제: 게임 데이터가 저장되지 않음

해결책:
✅ 브라우저가 localStorage를 지원하는지 확인
✅ 시크릿 모드에서는 저장 안될 수 있음
✅ 브라우저 설정에서 쿠키/로컬 데이터 허용 확인
✅ 다른 브라우저에서 테스트
```

#### 3. 모바일에서 화면이 깨질 때
```bash
문제: 모바일에서 UI가 올바르게 표시되지 않음

해결책:
✅ 브라우저 새로고침
✅ 화면 회전 후 다시 회전
✅ 브라우저 캐시 삭제
✅ 다른 모바일 브라우저 사용 (Chrome, Safari, Firefox)
```

#### 4. GitHub Pages 빌드 실패
```bash
문제: Actions에서 배포가 실패함

해결책:
✅ 파일 인코딩이 UTF-8인지 확인
✅ HTML 문법 오류 확인 (W3C Validator 사용)
✅ 파일 크기가 100MB 이하인지 확인
✅ 저장소가 Public인지 확인
```

### 고급 문제 해결

#### 커스텀 도메인 문제
```bash
문제: 커스텀 도메인이 작동하지 않음

해결책:
1. DNS 설정 재확인
2. DNS 전파 시간 대기 (최대 24시간)
3. nslookup 명령어로 DNS 확인:
   nslookup your-domain.com

4. GitHub Pages 설정 재확인
5. HTTPS 설정 확인
```

#### 성능 문제
```bash
문제: 게임이 느리게 실행됨

해결책:
✅ 브라우저 메모리 사용량 확인
✅ 다른 탭 닫기
✅ 브라우저 재시작
✅ localStorage 초기화 (설정에서)
✅ 하드웨어 가속 활성화
```

---

## 📞 지원 및 도움

### 문서 참고
- **README.md**: 게임 소개 및 기본 사용법
- **FEATURES.md**: 전체 기능 상세 가이드
- **CHANGELOG.md**: 버전별 변경사항

### 커뮤니티 지원
```bash
GitHub Issues: 버그 리포트 및 기능 요청
GitHub Discussions: 일반적인 질문 및 토론
Wiki: 자주 묻는 질문 (FAQ)
```

### 직접 지원
```bash
이메일: support@your-domain.com
Discord: 커뮤니티 서버 링크
Twitter: @your-handle
```

---

## 🎉 배포 완료!

축하합니다! Korean Food Order Gacha RPG v3.0이 성공적으로 배포되었습니다.

### 다음 단계
```bash
✅ 링크 공유하여 친구들과 함께 플레이
✅ 게임 커스터마이징 (메뉴, 작업 추가)
✅ 피드백 수집 및 개선사항 적용
✅ 새로운 기능 추가 고려
✅ 커뮤니티 구축
```

### 성공 사례 공유
여러분의 배포 경험을 공유해 주세요! 
- 스크린샷, 커스터마이징 사례
- 배포 과정에서 겪은 문제와 해결책
- 게임에 대한 피드백과 개선 아이디어

---

*Happy Deploying! 🚀 게임을 즐기시고, 궁금한 점이 있으면 언제든 문의해 주세요.*