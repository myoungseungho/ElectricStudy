# ⚡ Electric Study

전기공학의 원리를 **인터랙티브 시뮬레이션**과 **스캐폴딩 QnA**로 배우는 학습 사이트

🔗 **Live Demo**: https://myoungseungho.github.io/ElectricStudy/

---

## 🎯 프로젝트 목표

- 전압, 전류, 저항의 원리를 **3D 시뮬레이션**으로 직접 체험
- 초보자도 이해할 수 있는 **단계별 학습** 제공
- 물리 법칙(옴의 법칙, 키르히호프 법칙)을 **실시간으로 시각화**

---

## 🌟 주요 기능

### 1. 웹 시뮬레이션 (`/simulations`)
- **Three.js 3D 그래픽**으로 전자의 이동 시각화
- **실시간 인터랙티브 조작** (슬라이더로 전압/저항 조절)
- **Chart.js 그래프**로 전류-전압 관계 표시
- **옴의 법칙 자동 계산** (I = V/R, P = VI)

#### 현재 시뮬레이션:
- ⚡ **전압과 전류의 원리** - 전위차부터 LED 발광까지 전 과정 시각화

#### 준비 중:
- 🔋 직렬과 병렬 회로
- ⚙️ 저항과 옴의 법칙
- 🔌 커패시터 충전/방전
- 🧲 전자기 유도
- 🌊 AC vs DC

### 2. QnA 학습 (`/study`)
- 스캐폴딩 방식의 질문-답변
- "왜 정전기는 따끔해?"부터 시작하는 초보자 친화적 설명
- *준비 중*

---

## 🛠️ 기술 스택

- **Frontend**: HTML5, CSS3 (Vanilla)
- **3D Graphics**: Three.js
- **Charts**: Chart.js
- **Hosting**: GitHub Pages
- **Design**: 글래스모피즘 + 그라데이션

---

## 📁 프로젝트 구조

```
ElectricStudy/
├── index.html              # 메인 페이지 (섹션 선택)
├── simulations/            # 웹 시뮬레이션
│   ├── index.html          # 시뮬레이션 목록
│   └── voltage-current/    # 전압-전류 원리
│       └── index.html
└── study/                  # QnA 학습 (준비 중)
    └── index.html
```

---

## 🚀 로컬 실행

```bash
# 레포지토리 클론
git clone https://github.com/myoungseungho/ElectricStudy.git

# 폴더 이동
cd ElectricStudy

# index.html을 브라우저로 열기
# (서버 불필요, 정적 HTML)
```

---

## 📊 GitHub Pages 배포

이 프로젝트는 GitHub Pages로 자동 배포됩니다.

- **URL**: https://myoungseungho.github.io/ElectricStudy/
- **브랜치**: `master` (또는 `main`)
- **용량 제한**: 레포지토리 1GB, 개별 파일 100MB

---

## 🎨 디자인 특징

- 🌈 **그라데이션 배경** - 보라색 계열의 모던한 디자인
- 🪟 **글래스모피즘** - 반투명 블러 효과
- 📱 **반응형** - 모바일/태블릿/PC 모두 지원
- ⚡ **애니메이션** - 부드러운 트랜지션과 호버 효과

---

## 📝 TODO

- [ ] 직렬/병렬 회로 시뮬레이션 추가
- [ ] 커패시터 충전/방전 시뮬레이션
- [ ] QnA 학습 콘텐츠 작성
- [ ] 전자기학 시뮬레이션
- [ ] 모바일 UX 최적화

---

## 👤 Author

**명승호 (Myoung Seung Ho)**

- GitHub: [@myoungseungho](https://github.com/myoungseungho)
- Portfolio: [MSH Portfolio](https://myoungseungho.github.io/MSH_Portfolio/)

---

## 📜 License

MIT License

---

## 🙏 Acknowledgments

- **Three.js** - 3D 시각화
- **Chart.js** - 실시간 그래프
- **Claude Code** - AI 어시스턴트
