---
title: English Content Factory — Claude Code + Higgsfield로 아이별 영어 콘텐츠 자동생산
domain: 06-homeschool
type: analysis
created: 2026-04-14
updated: 2026-04-14
sources:
  - "[[higgsfield-integration]]"
  - "[[moomoo-academy-architecture]]"
  - "[[subjects/english/README]]"
  - "[[profiles/child1]]"
  - "[[profiles/child2]]"
  - "[[profiles/child3]]"
tags:
  - wiki/06-homeschool
  - english
  - higgsfield
  - claude-code
  - automation
  - child1
  - child2
  - child3
share_link: https://share.note.sx/13beoloq#SFvY0jlI2DDtClIvWInGCkT+hyTGcQPGGfki3ekfUoo
share_updated: 2026-04-14T15:00:49+09:00
---

# English Content Factory

> 무무목장 홈스쿨링 영어 수업을 위해, **아이별로 레벨·관심사·목장 맥락이 반영된 영어 영상·이미지·오디오 콘텐츠**를 Claude Code 한 줄 프롬프트로 자동 생산하는 시스템.

**결론**: [[higgsfield-integration]]에서 설계한 "한 줄 프롬프트 → 풀 퍼널" 메커니즘을 **교육 콘텐츠 파이프라인**으로 전환 가능. D2C 퍼널이 "인지→신뢰→전환→유지"라면, 영어 교육은 **"도입→반복→적용→평가"** 4단계.

---

## 1. 왜 가능한가 — 동형 구조

| D2C 퍼널 (기존) | 영어 교육 파이프라인 (신규) |
|----------------|---------------------------|
| 엔진 A/B (구독/방문) | 3 학습자 (Child1·Child2·Child3) |
| 5대 콘텐츠 필러 | 6 언어 영역 (Phonics/Vocab/Listen/Speak/Read/Write) |
| 4단계 퍼널 | 4단계 학습 사이클 (Intro→Drill→Apply→Review) |
| 타겟 고객 ICP | 아이별 Profile ([[child1]]/[[child2]]/[[child3]]) |
| 노션 무무_콘텐츠DB | 노션 `영어_학습DB` |
| 스마트스토어 배포 | Gmail(child1/child2/child3@example.com) + FCP·iPad |

→ 같은 엔진, 다른 출력.

---

## 2. 한 줄 프롬프트 예시

```
"이번주 영어 주제: farm animals. Child1·Child2·Child3 각각 레벨에 맞게 패키지 돌려."
"Child3 알파벳 B 집중 복습. 10분 분량."
"Child1 목장 소개 영작 과제 + 발음 체크 영상."
"Child2 오늘 수업 리뷰 카드 3장."
"주말 과제: 외국인 방문객 롤플레이 스크립트 + Child1·Child2·Child3 파트별 영상."
```

---

## 3. 아키텍처 (아이별 × 영역별 × Higgsfield 호출)

```
[JP 한 줄: "이번주 주제 farm animals"]
   │
   ▼
┌──────────────────────────────────────────────────────────┐
│ Claude Code (teacher-moomoo 에이전트)                     │
│  1. 주제 파싱 → 관련 어휘 세트 {cow, calf, milk, hay, barn}│
│  2. 아이별 프로필 로드:                                    │
│     • Child1(만9): 언어강점 → 서사·영작 레벨↑              │
│     • Child2(만9, 쌍둥이): 독립 과제 (비교 금지)           │
│     • Child3(만7): 파닉스 기초, 반복·시각 중심             │
│  3. 목장 연결 앵커: 무무목장 실제 저지소 3두 사진 참조     │
└──────────────────────────────────────────────────────────┘
   │
   ▼
┌─────────── 아이별 병렬 파이프라인 ───────────┐
│                                               │
│  🟣 Child1 (Narrative Track)                  │
│    ├─ /soul: 목장 일러스트 + 영문 캡션 카드   │
│    ├─ /keyframes: "A day at MooMoo Ranch"     │
│    │           스토리보드 6장                 │
│    ├─ /dop: 30초 B-roll + 영문 나레이션       │
│    └─ 영작 과제: "Introduce MooMoo Ranch"     │
│                                               │
│  🔵 Child2 (Independent Drill Track)          │
│    ├─ /soul: Vocab flashcard 10장             │
│    ├─ /speak: 원어민 발음 lipsync 아바타 10컷 │
│    └─ 듣기 퀴즈: ElevenLabs TTS 10문항        │
│                                               │
│  🟠 Child3 (Phonics Visual Track)             │
│    ├─ /soul: B-letter 동물 포스터             │
│    │       (Bear, Bull, Butterfly, Barn)      │
│    ├─ /dop: 3초 루프 애니메이션 × 5           │
│    │       ("B is for Bull" 자막)             │
│    └─ /speak: 아빠 목소리 lipsync 응원카드    │
│                                               │
└───────────────────────────────────────────────┘
   │
   ▼
┌──────────────────────────────────────────────────────────┐
│ 배포 (moomoo-academy 훅)                                  │
│  • Gmail 자동 발송:                                        │
│     child1@example.com / child2@example.com /             │
│     child3@example.com                                     │
│  • iPad AirDrop 용 폴더 (FCP 재생 가능한 MP4)              │
│  • 노션 영어_학습DB 기록:                                  │
│    {date, 주제, 아이, 영역, assets[], 완료여부}           │
│  • 토요일 야외 과제 QR카드 (링크로 영상 연결)             │
└──────────────────────────────────────────────────────────┘
   │
   ▼
┌──────────────────────────────────────────────────────────┐
│ 피드백 루프 (다음주 프롬프트에 반영)                      │
│  • 아이가 어려워한 항목 → 다음주 자동 복습                │
│  • Clova Note 수업 녹음 → 발음 약점 추출 → /speak 개인화 │
└──────────────────────────────────────────────────────────┘
```

---

## 4. 아이별 자동 개인화 원칙

### 🟣 Child1 (만9세, 초3, 언어 강점)
- **레벨 상향**: 문장→단락, 단어→이야기
- **서사 프레임**: 주제를 항상 "MooMoo Ranch story"로 맥락화
- **경고**: Child2와 **비교 금지** (프로필 명시) → 산출물에 이름 대신 역할로 표기
- **Higgsfield 호출**: `/keyframes`(스토리), `/dop`(영화형 B-roll), `/soul`(영작 카드)

### 🔵 Child2 (만9세, 쌍둥이, 독립 학습자)
- **별도 트랙**: Child1과 같은 주제라도 **다른 형식**으로 출력
- **반복·드릴 선호 가정**: flashcard, 듣기 퀴즈 비중↑
- **Higgsfield 호출**: `/soul`(플래시카드), `/speak`(발음 아바타)

### 🟠 Child3 (만7세, 유치~초1)
- **파닉스 우선**: 알파벳·음가·단어 시작음
- **시각·반복 중심**: 3초 루프 애니메이션, 큰 글씨, 색감 강조
- **감정 연결**: 아빠/엄마 목소리 응원 (lipsync)
- **Higgsfield 호출**: `/soul`(포스터), `/dop`(짧은 루프), `/speak`(가족 목소리)

---

## 5. 구체 산출물 예시 — "farm animals" 주간 패키지

| 아이 | 산출물 | 도구 | 크레딧 |
|------|--------|------|--------|
| Child1 | "A Morning with Daisy the Jersey" 30초 영상 | `/keyframes`+`/dop` | ~10 |
| Child1 | 영작 템플릿 카드 3장 | `/soul` | ~3 |
| Child2 | Vocab flashcard 10장 (cow, calf, milk…) | `/soul` | ~10 |
| Child2 | 발음 아바타 10컷 (각 단어별) | `/speak` | ~15 |
| Child3 | "B is for Bull" 포스터 5종 | `/soul` | ~5 |
| Child3 | 3초 루프 애니 × 5 (동물 움직임) | `/dop` | ~8 |
| Child3 | 아빠 목소리 응원 카드 1장 | `/speak` | ~2 |
| 전체 | Clova Note 대본 + SRT 자막 | ElevenLabs/외부 | — |

**주간 총 비용**: ~53 크레딧 ≈ **$2.65** (월 4회 ≈ $10.6 / 월)

→ [[그로우빗-벤치마크]]의 외주 영어 콘텐츠 월 수십~수백만원 vs 자체 생성 **월 1만원대**.

---

## 6. 목장 맥락 = 교육 차별점

일반 영어교재는 "apple, orange"로 시작하지만, 우리 아이들은 **매일 저지소와 사는 아이들**이다:

- Cow = 매일 보는 **Daisy** (실제 개체명)
- Barn = 매일 가는 **축사**
- Milk = 매일 마시는 **A2 저지우유**
- Hay = 매일 만지는 **건초**

→ Higgsfield `/soul`에 실제 목장 사진을 reference로 넣어 **우리 목장의 Daisy 일러스트**가 교재가 된다. 학습 전이율 자체가 다르다.

---

## 7. 안전·윤리 체크리스트

- [ ] **아이 얼굴 업로드**: `/soul-id` 학습 여부 JP 명시 승인 필수 (초상권)
- [ ] **산출물 외부 유출 방지**: 노션 영어_학습DB는 private, 공유 URL 금지
- [ ] **AI 발음 ≠ 원어민 대체**: 보조자료로만 사용, 실제 대화 연습 별도
- [ ] **NSFW 필터**: Higgsfield 응답 `NSFW` 상태 발생 시 자동 폐기 + JP 알림
- [ ] **스크린타임 관리**: 주당 총 영상 시간 상한 (ex. 20분) 노션에 기록

---

## 8. MVP 구현 계획

1. **노션 DB 생성**: `영어_학습DB` 스키마 설계
   ```
   {주차, 주제, 아이, 영역, 산출물URL[], 난이도, 소요시간, 완료, 반응}
   ```
2. **스킬 확장**: `~/.claude/skills/teacher-moomoo/` 에 `english_content_factory.py` 추가
3. **아이별 레퍼런스 이미지 라이브러리**:
   - `~/Pictures/MooMoo/english-refs/` 에 Daisy, 축사, 우유컵 등 프롬프트용 참조 이미지
4. **발송 파이프라인**:
   - Gmail MCP → `{child1,child2,child3}@example.com` 자동 발송 (월·수 17시 트리거와 연동)
5. **첫 주제 테스트**: "farm animals" 패키지로 3명 동시 생산 → JP 리뷰 → 반복
6. **피드백 수집**: 수업 후 아이별 반응 → 노션 기록 → 다음주 자동 난이도 조정

---

## 9. 교차참조

- [[higgsfield-integration]] — 이 팩토리의 엔진 레이어
- [[moomoo-academy-architecture]] — 전체 홈스쿨링 운영 아키텍처
- [[subjects/english/README]] — 초3 영어 과목 위키 (주제·영역 매핑)
- [[profiles/child1]] · [[profiles/child2]] · [[profiles/child3]] — 개인화 소스
- [[마케팅-아키텍처-V1]] — 동형 구조 (퍼널↔학습 사이클)
- 관련 스킬: `teacher-moomoo`, `moomoo-academy`
