---
title: 아이들 영어교육 애니메이션 제작 메뉴얼 — Soul Cinema + Higgsfield + Claude
domain: 06-homeschool
type: analysis
created: 2026-04-14
updated: 2026-04-14
sources:
  - "[[raw/06-homeschool/ai-animation-workflow-adil-higgsfield]]"
  - "[[english-content-factory]]"
tags:
  - wiki/06-homeschool
  - animation
  - higgsfield
  - soul-cinema
  - claude-code
  - english-education
  - child1
  - child2
  - child3
---

# 아이들 영어교육 애니메이션 제작 메뉴얼

> Soul Cinema + Higgsfield 2.0 + Claude Code로 **홈스쿨 영어 수업용 애니메이션**을 1-2시간 안에 만드는 완전한 워크플로우.

**핵심 원칙**: Claude가 프롬프트를 쓰고, Higgsfield가 실행하고, Soul Cinema + NanoBan Pro가 시각 재료를 만든다.

---

## 1. 도구 스택

| 도구 | 역할 | 비용 |
|------|------|------|
| **Soul Cinema** | 키프레임 이미지 생성 (스타일 정의) | 0.5 크레딧/배치 |
| **Higgsfield 2.0** | 이미지 → 동영상 (15초 씬 생성) | 크레딧 기반 |
| **NanoBan Pro** | 캐릭터 수정 (머리색, 옷 등) | — |
| **Claude** | 씬 설명 → Higgsfield 프롬프트 자동 변환 | — |

---

## 2. 전체 워크플로우 (8단계)

```
[1] 캐릭터 설계         Soul Cinema → 키프레임 이미지
      ↓
[2] 소품 prop sheet     Claude → 다각도 소품 시트
      ↓
[3] 씬 설명 작성        JP → Claude (15초 씬 서술)
      ↓
[4] 프롬프트 변환       Claude → Higgsfield 정밀 프롬프트
      ↓
[5] 영상 생성           Higgsfield → 15초 씬 영상
      ↓
[6] 캐릭터 보정         NanoBan Pro → 스타일 불일치 수정
      ↓
[7] 연속성 유지         이전 영상 + 프롬프트를 다음 씬에 투입
      ↓
[8] 편집               FCP / 모바일 편집 앱 조합
```

---

## 3. 아이별 적용 — 캐릭터 & 스타일 가이드

각 아이의 학습 레벨과 관심사에 맞는 **애니메이션 스타일**을 고정한다.

### 🟣 Child1 (만9세, 초3) — Narrative Track

| 항목 | 내용 |
|------|------|
| 권장 스타일 | 2D French Graphic Novel, Studio Ghibli watercolor |
| 씬 길이 | 20-30초 (서사 여유) |
| 캐릭터 | 목장 소녀 + 저지소 Daisy |
| 활용 예 | "A Morning at MooMoo Ranch" — 기상→우유 배달→영어 인사 |
| Soul Cinema 프롬프트 기반 | `2D French graphic novel style, young girl on a farm with a jersey cow, warm morning light` |

### 🔵 Child2 (만9세, 쌍둥이) — Independent Drill Track

| 항목 | 내용 |
|------|------|
| 권장 스타일 | Chibi, paper cutout, bright flat design |
| 씬 길이 | 10-15초 (단어 반복 루프) |
| 캐릭터 | Child2 대역 chibi 캐릭터 (비교 금지 — Child1과 다른 디자인) |
| 활용 예 | Vocab 카드 애니메이션 "COW → chibi cow jumps" |
| Soul Cinema 프롬프트 기반 | `chibi style, cute girl character, bright colors, farm vocabulary flashcard` |

### 🟠 Child3 (만7세, 초1) — Phonics Visual Track

| 항목 | 내용 |
|------|------|
| 권장 스타일 | Stop motion clay, low-poly, big bold colors |
| 씬 길이 | 3-8초 루프 (파닉스 반복) |
| 캐릭터 | 동물 캐릭터 (해당 알파벳 동물) |
| 활용 예 | "B is for BULL" — 점토 황소가 B 글자 옆에서 움직임 |
| Soul Cinema 프롬프트 기반 | `claymation style, bold colorful bull character, big letter B, simple background` |

---

## 4. 씬 제작 단계별 상세 메뉴얼

### Step 1 — 캐릭터 키프레임 만들기

**도구**: Soul Cinema  
**목표**: 반복 사용할 주인공 이미지 확보

```
Soul Cinema 프롬프트 공식:
[스타일 키워드], [캐릭터 설명], [배경/환경], [감정/동작]

예시 (Child3용):
"claymation style, cute 7-year-old boy, colorful farm background, laughing and pointing at a cow"
```

**팁**:
- **Enhancer 켜기** → 단순 프롬프트도 풍성하게 확장됨
- 배치 4장 생성 후 가장 좋은 1장 선택
- 표정·머리색·옷이 캐릭터 일관성의 핵심

---

### Step 2 — 소품 Prop Sheet 만들기

**도구**: Claude → NanoBan Pro  
**목표**: 씬마다 등장할 소품(단어 카드, 알파벳 블록 등)의 다각도 시트

**Claude 프롬프트 템플릿**:

```
다음 이미지 스타일에 맞는 prop sheet를 만들어줘.
소품: [영어 단어 카드 / 알파벳 블록 / 책 / 우유병 등]
스타일: [chibi / claymation / 2D graphic novel]
필요 각도: 정면, 측면, 45도, 뒤에서, 손에 든 상태
추가: 재질 분석, 색상 팔레트, 텍스처 설명
```

**왜 중요한가**: Higgsfield는 소품을 모든 방향에서 알아야 씬 전체에서 일관성을 유지한다.

---

### Step 3 — 씬 설명 작성

**도구**: JP 직접 작성 또는 Claude 보조  
**형식**: 15초 이내, 행동 중심 서술

**씬 설명 템플릿**:

```
씬 번호: [N]
스타일: [claymation / chibi / 2D graphic novel]
장소: [목장 / 교실 / 숲 / 우주]
영어 학습 목표: [단어: COW / 표현: "This is a..." / 파닉스: B 음가]
행동 서술 (15초):
  - 시작: [캐릭터 등장 방식]
  - 중간: [핵심 영어 표현 등장 시점]
  - 끝: [마무리 / 다음 씬으로 연결]
자막: [영어 단어/문장 표시 방식]
```

**샘플 (Child3, B 파닉스)**:

```
씬: Child3 chibi가 뛰어서 들어옴. 큰 B 글자 블록이 땅에 있음.
    황소(BULL)가 블록 옆에서 나타나며 "B!" 하고 외침.
    Child3이 황소 코를 만지며 "B is for BULL" 따라말함.
    황소와 Child3이 함께 웃으며 씬 끝.
자막: 하단 중앙 크게 "B = BULL" (빨간 글씨)
```

---

### Step 4 — Claude로 Higgsfield 프롬프트 변환

**도구**: Claude  
**목표**: 씬 설명 → Higgsfield 최적화 프롬프트

**Claude에게 보내는 메시지 구조**:

```
[이전 씬 프롬프트] + [이전 씬 영상] + [새 씬 키프레임] 첨부 후:

"위 씬 다음에 이어지는 새 씬이야.
스타일과 캐릭터 일관성을 유지하면서
아래 내용을 Higgsfield 프롬프트로 변환해줘.
씬 설명: [Step 3에서 작성한 내용]
길이: 15초
카메라: [클로즈업 / 와이드 / 추적 등 지정]"
```

**Claude 출력 예시**:

```
[Higgsfield prompt]
Claymation style animation. A cute chibi boy runs into frame from the left.
A large clay letter B block sits center-frame. A cheerful clay bull emerges
from behind the block. The bull says "B!" in a speech bubble. The boy reaches
out and touches the bull's nose, laughing. Text overlay at bottom: "B = BULL"
in bold red. Warm, bright lighting. Duration: 15 seconds. Camera: slight zoom
out to reveal both characters together at the end.
```

---

### Step 5 — Higgsfield로 영상 생성

**입력**: 
1. Higgsfield 프롬프트 (Claude 변환본)
2. 키프레임 이미지 (Soul Cinema 생성본) — 스타일 레퍼런스
3. 이전 씬 영상 (2번째 씬부터) — 연속성 유지

**설정 권장**:
- 씬당 15초 이하
- 1회 생성 → 검토 → 수정 후 재생성 (크레딧 절약)

**자주 쓰는 스타일 키워드**:

| 스타일 | 키워드 |
|--------|--------|
| 종이 컷아웃 | `paper cutout animation, soft textures` |
| 치비 | `chibi style, anime chibi, big eyes, small body` |
| 클레이메이션 | `claymation, clay texture, stop motion feel` |
| 2D 그래픽노블 | `2D French graphic novel, ink lines, flat colors` |
| 수채화 | `watercolor animation, Studio Ghibli style` |
| 로우폴리 | `low poly 3D, geometric shapes, bright flat lighting` |

---

### Step 6 — NanoBan Pro로 캐릭터 보정

**언제 사용**: Soul Cinema 결과물에서 캐릭터 세부 사항이 다를 때

**사용 프롬프트 패턴**:
```
"swap the hair color to [색]"
"put him/her in [옷 설명]"
"change the eye color to [색]"
"make the character look younger/older"
```

**주의**: 새로 생성하지 말고 **기존 이미지 편집**으로 접근 → 스타일 유지하며 크레딧 절약

---

### Step 7 — 연속성 유지 (핵심 기술)

**문제**: 씬마다 스타일이 달라도 캐릭터는 같아야 함  
**해법**: 매 씬 Claude 입력에 **이전 씬 영상 + 이전 프롬프트** 포함

```
씬 N 생성 시 Claude에게 보내는 자료:
1. 씬 1 키프레임 이미지 (캐릭터 레퍼런스)
2. 씬 N-1 Higgsfield 프롬프트
3. 씬 N-1 생성 영상
4. 새 씬 N 스타일 키프레임
5. 씬 N 설명
```

→ Claude가 포탈 효과, 캐릭터 의상, 소품을 이전 씬과 자동 연결

---

## 5. 영어 학습 씬 유형별 프롬프트 뱅크

### 5-1. 파닉스 (알파벳 음가)

```
씬 구조: 알파벳 → 동물 등장 → 발음 → 따라말하기
예: B → Bull, C → Cow, D → Dog, M → Milk

Soul Cinema 기반:
"claymation style, giant letter [B], 
 cute [bull] character next to it, 
 bold colorful farm background, child character pointing"

영상에 반드시 포함:
- 글자 크게 (화면 1/3 크기)
- 단어 자막 (큰 글씨, 선명한 색)
- 캐릭터가 입 모양을 보여주는 장면
```

### 5-2. Vocabulary (단어 학습)

```
씬 구조: 물체 등장 → 영어 단어 레이블 → 간단 문장
예: 우유 → "This is milk" → "I drink milk"

Soul Cinema 기반:
"[스타일], [물체] with a label card showing '[단어]',
 bright clean background, educational style"

영상에 반드시 포함:
- 단어 카드 클로즈업
- 발음 기호 또는 음절 분리 (op-tion-al)
- 문장 자막 (천천히 페이드인)
```

### 5-3. 간단 대화 (Speaking)

```
씬 구조: 두 캐릭터 → 말풍선 대화 → 따라말하기 pause
예: Child1 캐릭터 + 외국인 방문객

Soul Cinema 기반:
"[스타일], two characters facing each other,
 speech bubbles with text, warm friendly setting"

대화 스크립트 (15초 기준):
- 3-4 줄 이하
- 한 쪽이 말하면 다른 쪽이 반응
- 마지막 3초: 화면 멈춤 + "Your turn!" 자막
```

### 5-4. 목장 맥락 스토리

```
씬 구조: 무무목장 배경 → 실제 소/닭/작물 → 영어 서술
예: "Daisy the Jersey gives us milk every morning"

Soul Cinema 기반 (실제 사진 업로드 활용):
키프레임 생성 시 → 실제 무무목장 사진 + 스타일 지정
"Ghibli watercolor style, [업로드된 목장 사진과 유사한] 
 jersey cow in morning mist, Korean countryside farm"

교육 포인트:
- 실제 장소명 영어로 반복 (MooMoo Ranch, Daisy, the barn)
- 아이가 매일 보는 것 = 어휘 전이율 최고
```

---

## 6. 주간 패키지 제작 루틴

```
월요일 (기획, 30분):
  JP → "이번주 주제: [farm animals / body parts / colors]"
  Claude → 아이별 3개 씬 설명 자동 생성

화요일 (생성, 60-90분):
  Soul Cinema → 각 씬 키프레임 (배치 × 3)
  NanoBan Pro → 캐릭터 보정
  Higgsfield → 씬별 영상 생성

수요일 (검토 + 배포):
  JP → 영상 검토
  FCP or 모바일 앱 → 자막 추가 / 편집
  Gmail MCP → 아이별 발송
```

**주간 크레딧 예산 (3아이 × 3씬)**:

| 항목 | 크레딧 |
|------|--------|
| Soul Cinema 키프레임 (9 × 0.5) | ~5 |
| Higgsfield 씬 생성 (9 × 3-4) | ~30 |
| NanoBan Pro 보정 (평균 3회) | ~6 |
| **합계** | ~41 크레딧 ($2.05/주) |

---

## 7. 빠른 시작 체크리스트

**처음 시작할 때 한 번만 하면 되는 것**:

- [ ] 아이별 캐릭터 키프레임 1장씩 생성 + 저장 (`~/Pictures/MooMoo/english-refs/child1_char.png` 등)
- [ ] 목장 소품 Prop Sheet 생성 (우유병, 소, 건초, 단어카드 등)
- [ ] Soul Cinema 계정 크레딧 확인
- [ ] Higgsfield 계정 설정 (7일 무료 체험 활용)
- [ ] Claude Code에 `teacher-moomoo` 스킬 로드

**매주 반복**:

- [ ] 주제 선정 → 씬 설명 3개 (아이별 1개)
- [ ] 키프레임 → Higgsfield → 영상
- [ ] 자막 추가 → 배포

---

## 8. 트러블슈팅

| 문제 | 원인 | 해결 |
|------|------|------|
| 캐릭터 외모가 씬마다 달라짐 | 이전 영상을 Higgsfield에 미포함 | 반드시 이전 씬 영상 + 프롬프트 함께 입력 |
| 자막이 안 보임 | 영상 배경색과 자막색 충돌 | 검은 테두리 + 흰색 자막 or 단색 자막 박스 |
| 씬이 15초 넘어감 | 씬 설명이 너무 많은 행동 | 행동 2-3개로 제한 |
| 스타일이 너무 성인향 | Higgsfield 기본 설정 | 프롬프트에 `children's animation style, G-rated` 추가 |
| 크레딧 빨리 소진 | 반복 재생성 | 프롬프트 사전 검토 후 1회 생성이 원칙 |

---

## 9. 교차참조

- [[english-content-factory]] — 전체 영어 콘텐츠 자동화 시스템 (이 메뉴얼의 상위 아키텍처)
- [[moomoo-academy-architecture]] — 무무아카데미 전체 운영 구조
- [[profiles/child1]] · [[profiles/child2]] · [[profiles/child3]] — 아이별 학습 프로필
- [[subjects/english/README]] — 영어 과목 위키 (주제 매핑)
- `raw/06-homeschool/ai-animation-workflow-adil-higgsfield.md` — 원본 소스
