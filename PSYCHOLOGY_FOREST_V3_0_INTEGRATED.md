# 🎬 심리학의숲 Production System V3.0 — Final Integrated
**버전:** V3.0 (V2.2 + v8.8 영상 설계도 통합)
**업데이트:** 2026-05-13
**적용:** 심리학의숲 (사건반장·이숙캠·나솔 사연 분석 숏폼) + 모자무싸 시리즈
**기준:** V2.2 비주얼 + 60자/80자 룰 + v8.8 영상 워크플로우 + Seedance Native Audio

---

## 📋 버전 히스토리

| 버전 | 핵심 보강 |
|---|---|
| V1.0 | 스크래치보드 + T2V 단일 씬 |
| V2.0 | Psycho Komiko 하이브리드 + I2V |
| V2.1 | AI 공시 씬 01만 + 5초 페이드 |
| V2.2 | 세피아·파스텔 4종 MOOD + 시그니처 3종 (루나/오웬/세이지) |
| **V3.0** | **v8.8 영상 워크플로우 흡수 — SPACE ANCHOR + 8패널 시트 + NAR-First + 즉시시작** |

---

# 🎯 V3.0 핵심 원칙 (10가지)

```
[V2.2 계승 — 절대 룰]
1. ⛔ 씬 수 고정 금지 — 대본이 결정 (60자/씬 = 10초)
2. 1씬 드라마 = 60자 이하 (공백 제외) | 작가 = 80자 이하
3. 단어나열 0건 (`re.findall(r'[가-힣]{1,4}\.\s+[가-힣]{1,4}\.')` = 0)
4. 의문문 2 + 평서문 6+ (작가 씬 의문 폭주 금지)
5. 시그니처 캐릭터 1종 고정/영상 + 3영상 연속 같은 시그니처 금지

[v8.8 흡수 — 신규 룰]
6. SPACE ANCHOR — 이미지 프롬프트 최상단 필수 (방위/조명/가구 고정)
7. NAR-First 절대 룰 — KOREAN NARRATION 블록 VIDEO보다 먼저
8. 즉시 시작 룰 — "Build-up/Setup/Beginning" 금지, "already in motion" 사용
9. NAR 속도 정상화 — "unhurried/slow/measured" 금지, K-drama tempo 명시
10. 씬 패키지 한 쌍 의무 — 이미지시트 + I2V 항상 한 쌍 출력
```

---

# 🚨 V3.0 vs V2.2 변경점 요약

| 영역 | V2.2 | V3.0 |
|---|---|---|
| 이미지 프롬프트 순서 | V22_LOCK → MOOD → 환경 → 캐릭터 | **SPACE ANCHOR → CHARACTER ANCHOR → POSITIONS → MOOD → 패널** |
| 패널 구조 | 단일 씬 IMAGE | **3패널 / 4패널 / 8패널 (씬 복잡도별)** |
| I2V 첫 줄 | "MOTION TYPE / CHARACTER MOTION" | **"[CRITICAL AUDIO-VIDEO SYNC]" 헤더** |
| NAR 위치 | I2V 중간부 | **I2V 최상단 (KOREAN NARRATION 블록)** |
| NAR 속도 표현 | "natural" | **"normal K-drama tempo, 5 syllables/sec"** |
| 시작 표현 | "scene begins with" | **"already in motion at 0s"** |
| Same/As Above | 0회 (V2.2 룰) | **0회 + Build-up/Setup도 추가 금지어** |
| 연속성 보장 | 캐릭터 풀묘사 복붙 | **SPACE/CHARACTER/PROP/TIME 4종 CONTINUITY 명시** |

---

# 📐 V3.0 이미지 프롬프트 작성 순서 (확정)

```
[확정 작성 순서 — 모든 씬]
1. SCENE 번호 + 제목 + MOOD
2. [SPACE ANCHOR] ← 가장 먼저 (방 + 가구 위치 + 광원 방향)
3. [V3.0 STYLE LOCK] (Psycho Komiko V2.2)
4. [CHARACTER ANCHORS] ← 외모/의상 풀 묘사 복붙
5. [CHARACTER POSITIONS] ← 방위 고정 ("LEFT/CENTER/RIGHT")
6. [CINEMATOGRAPHY] ← 카메라/렌즈/색감/그레인
7. [MOOD: SEPIA-FRACTURE/MEMORY / PASTEL-DREAM/DUSK]
8. 패널별 PANEL [N]s — SHOT + ACTION + LIGHTING
9. BOTTOM INSTRUCTION TEXT (Grok/Seedance용)
10. [CONTINUITY GUARANTEE — SPACE/CHARACTER/PROP/TIME]
11. QUALITY TAGS + 금지 사항
```

---

# 🏠 V3.0 SPACE ANCHOR 표준 템플릿

## 모든 이미지 프롬프트 최상단 필수

```
[SPACE ANCHOR — ALL PANELS IDENTICAL]
Room: [장소 + 크기]
Walls: [색/재질]
Floor: [재질]
Window: [위치 + 광원 방향] ← "LEFT wall, amber light from LEFT"
Furniture: [방위로 명시]
Props on table: [소품 목록]
Character positions: [방위 고정]
Camera facing: [카메라 방향]
```

## 심리학의숲 자주 쓰는 공간 앵커

### A. 루나 카페 (작가 씬 — 인지심리)
```
[SPACE ANCHOR — 루나 카페]
Room: Cozy Korean cafe, medium-small
Walls: warm wood paneling, soft cream paint
Floor: worn dark wood
Window: LEFT wall (large), warm afternoon light from LEFT
Table: CENTER, small round wooden table
Cup: ON table front-left, steaming coffee
Notebook: ON table front-right, open
Bookshelf: RIGHT wall in deep blur
루나: seated CENTER facing camera (3/4 angle)
Camera facing: across table at eye level
```

### B. 오웬 서재 (작가 씬 — 사회심리)
```
[SPACE ANCHOR — 오웬 서재]
Room: Modern Korean professor study, medium
Walls: dark warm wood paneling
Floor: dark wood
Window: RIGHT wall (tall), soft afternoon pastel from RIGHT
Desk: CENTER-LEFT, large wooden desk
Notebook: ON desk open, pen beside
Bookshelf: BACK wall floor-to-ceiling in deep blur
Leather armchair: CENTER where 오웬 sits
오웬: seated CENTER facing camera (3/4 angle)
Camera facing: across desk at eye level
```

### C. 세이지 창가 (작가 씬 — 감정·자기인식)
```
[SPACE ANCHOR — 세이지 창가]
Room: Minimalist Korean living space, small
Walls: pale off-white
Floor: light wood
Window: BEHIND character (large), soft halo backlight
Low table: FRONT, wooden minimalist
Cushion: 세이지 sits cross-legged on it
Plant: LEFT background in soft blur
세이지: seated CENTER facing camera (3/4 angle)
Camera facing: from front at slightly low angle
```

### D. 드라마 씬 — 한국 가정집 거실
```
[SPACE ANCHOR — 한국 가정집 거실]
Room: Korean apartment living room, medium
Walls: pale off-white
Floor: light wood parquet
Window: LEFT wall, afternoon light from LEFT
Sofa: CENTER facing camera, dark fabric
Coffee table: FRONT of sofa, wooden
Dining table: LEFT side with chairs
TV: BACK wall (off or muted program)
Pendant light: above dining area, warm tone
[캐릭터 A]: LEFT of frame
[캐릭터 B]: CENTER-RIGHT
Camera facing: eye level, from dining area toward sofa
```

### E. 드라마 씬 — 시댁 주방
```
[SPACE ANCHOR — 시댁 주방]
Room: Korean traditional home kitchen, medium
Walls: warm wood + tile
Floor: tile gray
Window: RIGHT wall above sink, soft afternoon light from RIGHT
Refrigerator: LEFT wall
Counter: BACK with cooking ingredients
Dining table: CENTER-FRONT with stools
Pendant light: above counter, warm tone
시어머니: BACK-CENTER at counter cooking
며느리: FRONT-LEFT casual posture
Camera facing: from kitchen entrance toward sink
```

### F. 드라마 씬 — 공용 목욕탕
```
[SPACE ANCHOR — 공용 목욕탕]
Room: Korean public bathhouse interior
Walls: white tile, slightly aged
Floor: wet white tile with drainage grooves
Lighting: warm fluorescent overhead + soft steam haze
Shower stations: ROW along LEFT wall (10 stations visible)
Baskets: ON each station bench
Hot pool: BACK in deep blur
Sauna door: FAR RIGHT
Steam: rising softly throughout
A씨 (외지인): CENTER at one shower station
60대 아주머니들: clustered FAR RIGHT or approaching
Camera facing: eye level from bathhouse entrance angle
```

### G. 드라마 씬 — 나는솔로 빌라 침실
```
[SPACE ANCHOR — 나솔 빌라 침실]
Room: Korean dating-show villa bedroom, medium-small
Walls: pale warm beige
Floor: light wood
Bedside lamp: ON nightstand, warm soft glow
Bed: BACK against wall (twin or queen)
Floor cushions: CENTER where 3 women sit in circle
Door: FAR LEFT (half-open visible)
Dresser: RIGHT wall with cosmetics scattered
영숙: LEFT in circle
옥순: CENTER in circle
정희: RIGHT in circle
Camera facing: eye level from doorway angle (sees open door)
```

---

# 👤 V3.0 CHARACTER ANCHORS — 시그니처 3종 (V2.2 계승)

매 작가 씬에 풀 묘사 복붙 의무. Same/As Above 절대 금지.

### 루나 (인지심리학자)
```
[LUNA CHARACTER LOCK — COPY EVERY SCENE]
CHARACTER: Korean female figure, age 30s feel, slim graceful upright posture,
warm intellectual presence with gentle approachability,
HAIR: shoulder-length dark brown soft wavy hair, slightly tousled,
sometimes tucked behind one ear,
FACE: simplified anime-style face, warm intelligent eyes behind round glasses,
gentle teaching smile reaching eyes, light blush on cheeks,
soft refined features, no heavy makeup,
GLASSES: round metal-frame glasses (subtle scholarly touch),
OUTFIT: cream high-neck turtleneck under soft slate-grey blazer,
slim navy trousers, simple flat shoes,
small golden brain-shape lapel pin (cognitive psychology signature),
HANDS: cradling warm cup, OR holding open notebook, OR gesturing softly,
SKIN: flat warm-pale tone cel-shaded NO gradient,
OUTLINE: bold black 2-3px consistent,
STYLE: Neo-Flat 2D cel-shaded V2.2.
```

### 오웬 (사회심리학자)
```
[OWEN CHARACTER LOCK — COPY EVERY SCENE]
CHARACTER: Korean male figure, mid-40s feel, sturdy presence with quiet authority,
upright relaxed posture conveying calm gravitas,
HAIR: short well-groomed salt-and-pepper black hair, slightly grey at temples,
FACE: simplified anime-style face, calm intelligent dark eyes with kind crow's feet,
gentle wise expression with slight knowing smile, well-defined jawline,
clean-shaven, mature adult features,
OUTFIT: dark navy or charcoal blazer over crisp white shirt,
collar slightly open (no tie — approachable mentor feel),
dark trousers, leather shoes,
small subtle silver lapel pin,
HANDS: holding small open notebook and pen, OR gesturing thoughtfully,
SKIN: flat warm-neutral tone cel-shaded NO gradient,
OUTLINE: bold black 2-3px consistent,
STYLE: Neo-Flat 2D cel-shaded V2.2.
```

### 세이지 (감정·자기인식·관계심리)
```
[SAGE CHARACTER LOCK — COPY EVERY SCENE]
CHARACTER: gender-neutral Korean figure, mid-30s feel,
slim graceful build with introspective presence,
HAIR: medium-length soft brown hair tousled naturally,
FACE: simplified anime-style face, deep curious eyes with kind wisdom,
gentle philosophical expression with quiet certainty,
soft refined features,
OUTFIT: olive-green soft hoodie over slim white t-shirt,
slim trousers, simple sneakers,
small silver pendant on subtle chain,
HANDS: both hands gesture softly when explaining,
SKIN: flat warm-neutral tone cel-shaded NO gradient,
OUTLINE: bold black 2-3px consistent,
STYLE: Neo-Flat 2D cel-shaded V2.2.
```

---

# 🎨 V3.0 MOOD 시스템 (V2.2 계승, 4종)

```
[MOOD: SEPIA-FRACTURE] — 갈등/분열/위반 씬
COLOR PALETTE: deep sepia, warm rust, faded gold,
shadow: deep walnut,
ATMOSPHERE: emotional fracture, accent vignetting.

[MOOD: SEPIA-MEMORY] — 회상/시간 회수/약속
COLOR PALETTE: warm sepia, faded ivory, soft umber,
ATMOSPHERE: 35mm film grain, weight of remembered moment.

[MOOD: PASTEL-DREAM] — 작가 씬/통찰/마무리
COLOR PALETTE: dusty rose, soft sage, cream butter,
lavender mist, accent: warm gold,
ATMOSPHERE: gentle scholarly warmth.

[MOOD: PASTEL-DUSK] — 침묵/전환/명상
COLOR PALETTE: muted teal-pastel, dusty peach,
soft slate, pale lilac,
ATMOSPHERE: suspended threshold, quiet contemplation.
```

**골든아워 마무리 룰**: 마지막 작가 씬은 **PASTEL-DREAM — DEEPEST GOLDEN HOUR** (가장 따뜻한 빛).

---

# 🎬 V3.0 패널 구조 (3/4/8패널 선택 룰)

## 기본: 단일 패널 (대부분 씬)

심리학의숲 표준 — 60자/씬 = 10초 = **단일 패널 유지**.

## 3패널 (씬 전환이 분명한 경우)

```
PANEL 1 (0~3s — Establishing): WIDE / FULL BODY 도입
PANEL 2 (3~6s — Detail): MEDIUM-CLOSE 행동 변화
PANEL 3 (6~10s — Climax): CLOSE-UP 감정 절정
```

## 4패널 (감정 변화 3단계 이상 / 다인물 반응)

```
PANEL 1 (0s): 전체 상황
PANEL 2 (2.5s): 소품 클로즈업 또는 말하는 인물
PANEL 3 (5s): 듣는 인물 반응
PANEL 4 (7.5s~10s): 결과 / 여운
```

## 8패널 (6키프레임 + 추가 디테일 — 복잡 씬)

```
Panel 1: 0s   (이미 모션 진행 중 first frame)
Panel 2: 2s   (Early motion)
Panel 3: 4s   (Impact)
Panel 4: 6s   (Peak)
Panel 5: 8s   (Release)
Panel 6: 10s  (Resolution last frame)
Panel 7-8:  추가 디테일 (같은 감정 다른 앵글)
```

**우리 채널 기본 선택**: 심리학의숲 60자/씬 = 단일 패널이 표준. 3패널 이상은 드라마 인용 씬에서만 선택적 사용.

---

# 🎙 V3.0 I2V 프롬프트 표준 구조 (NAR-First)

## 절대 룰: NAR을 VIDEO보다 먼저 배치

```
[1] [CRITICAL AUDIO-VIDEO SYNC INSTRUCTION] 헤더
[2] [KOREAN NARRATION — START AT 0.0s] 블록
[3] [VIDEO — Masterpiece cinematic ...] 블록
[4] [TIMELINE — VISUAL + AUDIO SYNCHRONIZED]
[5] camera movement (한 줄)
[6] lighting (한 줄)
[7] emotional performance (한 줄 — 신체 우회 표현)
[8] color grading + style
[9] 기술 사양 + 비율
[10] NEGATIVE INSTRUCTIONS (오디오 지연 + Same 금지 + Build-up 금지)
```

## I2V 프롬프트 풀 템플릿 (심리학의숲 표준)

```
[CRITICAL AUDIO-VIDEO SYNC INSTRUCTION — READ FIRST]
This is a 10-second Korean psychology shorts scene with Korean narration. 
Audio narration MUST begin at EXACTLY 0.0 seconds — the FIRST SYLLABLE of 
the narrator's voice must be audible at frame 1, NOT at 0.5s, NOT at 1s. 
Audio and video are synchronized at frame 1. 
There is NO opening silence. NO music intro. NO breath-in pause.

[KOREAN NARRATION — START AT 0.0s — NORMAL CONVERSATIONAL SPEED]
A Korean [female/male] narrator in [her/his] [N]s speaks Korean at NORMAL 
K-drama narration tempo — like a real K-drama documentary or audiobook 
narrator. Speed: approximately 5 Korean syllables per second 
(normal conversational pace). 
NOT slow. NOT dragging. NOT meditative. NOT thoughtful pauses. 
Natural quick Korean rhythm like 〈나의 아저씨〉 narration style.

Voice quality: [low/mid] [alto/baritone] register, [warm/cool] [husky/clear] 
timbre with emotional weight, slight [감정] underneath but NOT slow. 
The emotion is in the WEIGHT of the voice, NOT in the SPEED.

She/He says these exact words at normal Korean speed, beginning at frame 1:
"[NAR 텍스트 — 구두점만으로 호흡 제어]"

⛔ NOT slow. ⛔ NOT meditative. ⛔ NOT dragging. ⛔ NOT theatrical.
✅ Normal K-drama narration tempo.

[VIDEO — Masterpiece cinematic exactly 10-second Korean indie drama scene]
@Image1 as the exact first frame at 0s 
(start video immediately from this image, motion already in progress).
Psycho Komiko Hybrid V2.2 style — flat 2D cel-shaded character meets 
photoreal environment, sepia-pastel atmosphere, 9:16 vertical.

[TIMELINE — VISUAL + AUDIO SYNCHRONIZED]
At 0.0s — VISUAL: [캐릭터] already [동사-ing] (motion already in progress). 
  AUDIO at 0.0s: narrator's first syllable "[첫 글자]" audible.
At 3.3s — VISUAL: [중간 행동]. 
  AUDIO at 3.3s: "[중간 단어 시점]".
At 10s — VISUAL: [종결 행동]. 
  AUDIO at [N]s: final word "[마지막 단어]" lands, brief silence after.

[CAMERA MOVEMENT]
Camera [already dollying in / slow pan right / locked-off] at 0s, 
continuing smoothly through 10 seconds, ONE primary move only.

[LIGHTING]
[MOOD-specific lighting from SPACE ANCHOR direction]
Soft chiaroscuro emphasizing [emotional core].

[EMOTIONAL PERFORMANCE — 신체 우회 표현]
[감정을 직접 표정으로 X — 손/어깨/숨/시선으로 우회 표현]
예: 분노 → 손이 컵 손잡이를 천천히 더 세게 쥠.
예: 슬픔 → 눈물이 아니라 시선이 아래로 떨어진 후 어깨가 한번 들썩임.

[COLOR + STYLE]
ARRI ALEXA 35 + Leica Summilux-C 85mm T1.4, 
ARRI Log-C3 slightly desaturated [SEPIA-FRACTURE/PASTEL-DREAM] palette,
16mm film grain 8%, K-drama film tone (〈나의 아저씨〉 reference).

[SFX]
[0~3s]: [환경음] + [행동음]
[3~6s]: [디테일 사운드]
[6~10s]: [감정 강조 사운드]
⛔ NO BGM. NO music. NO soundtrack. SFX + voice only.

[NEGATIVE INSTRUCTIONS]
⛔ NO opening silence — narrator's voice MUST start at 0.0s with first frame.
⛔ NO audio delay — voice cannot start at 0.5s or 1s.
⛔ NO breath-in before speaking.
⛔ NO build-up, NO setup, NO opening pause, NO beginning. 
   Motion already in progress at frame 0.
⛔ NO slow narration. NO meditative pace. NO dragging.
⛔ NO BGM. NO music. NO subtitles. NO English text visible.
⛔ NO "Same as previous" / "Identical to above" / "Scene N 참조" — 
   matte description fully expanded.
⛔ NO CGI look. NO plastic skin. NO oversaturated colors.
⛔ Avoid jitter, bent limbs, deformed faces.
✅ Maintain exact appearance from reference image.
✅ Consistent character throughout, no drift.

--ar 9:16
```

---

# 📜 V3.0 대본 작성 룰 (V2.2 계승 + v8.7 NAR 속도 룰)

## 1. 글자수 룰 (V2.2 계승)

```
드라마 씬: 60자 이하/씬 (공백 제외)
작가 씬:   80자 이하/씬 (의문문 2 + 평서문 6+)
침묵 씬:   30~50자 [침묵] 마커 명시
전체 합계: 700~800자 (10초/씬 기준)

검증 코드:
import re
char_count = len(re.sub(r'\s', '', script))  # 공백 제외
sentence_blocks = re.findall(r'[가-힣]{1,4}\.\s+[가-힣]{1,4}\.', script)
# 단어나열 0건 필수
```

## 2. NAR 페이싱 — 구두점만으로 제어 (v8.7+v8.9)

```
✅ 올바른 NAR 입력:
"수술이 끝나고 회복실에서 정신을 차린 날, 남편에게서 문자가 왔다. 이혼하자."
→ , = 0.2초 호흡
→ . = 0.4초 호흡
→ AI가 한국어 자연 리듬으로 읽음

⛔ 절대 금지 (시간 분배):
"0.0s~4.0s: 수술이 끝나고... / 4.0s~4.3s: brief breath / ..."
→ AI가 억지 침묵 삽입 → 느려짐

⛔ 절대 금지 (속도 늦추는 단어):
"unhurried" "slow" "measured" "thoughtful pauses" 
"meditative" "weighty" "deliberate" "contemplative"

✅ 권장 (정상 속도):
"normal K-drama narration tempo"
"5 Korean syllables per second"
"like 〈나의 아저씨〉 narration style"
"The emotion is in the WEIGHT, NOT in the SPEED."
```

## 3. 즉시 시작 룰 (v8.5)

```
⛔ 금지 단어 (시작 지연 원인):
"Build-up" / "Setup" / "Beginning" / "starts slow" / "scene opens with"

✅ 권장 표현:
"already in motion at 0s"
"motion already in progress"
"mid-action"
"continuing from"

예시:
❌ "0~3s: 김지수 lies in bed, then her hand moves toward phone"
✅ "0s: 김지수 already lying in bed, right index finger ALREADY sliding 
   toward phone (motion continues from before frame 0)"
```

---

# 🚫 V3.0 절대 금지어 통합 리스트

## 본문(IMAGE+I2V) 자동 검증 0회 필수

```python
import re

def validate_v3(content):
    forbidden = {
        # V2.2 계승
        'same': r'\bsame\b',
        'as above': r'\bas above\b',
        'Scene 참조': r'Scene \d+ 참조',
        '동일': r'동일\s*(?:참조|적용)',
        
        # v8.5 추가 (즉시 시작)
        'Build-up': r'\bBuild-up\b',
        'Setup': r'\bSetup\b',
        'Beginning': r'\bBeginning\b',
        
        # v8.7 추가 (NAR 속도)
        'unhurried': r'\bunhurried\b',
        'meditative': r'\bmeditative\b',
        'thoughtful pauses': r'thoughtful pauses?',
        'contemplative narrator': r'contemplative\s+narr',
        
        # 메타 지시 제외
    }
    
    # 메타 지시 제거 후 본문만 검사
    clean = re.sub(r'NEVER USE "SAME"', '', content)
    clean = re.sub(r'Same/As Above 절대 금지[^\n]*', '', clean)
    clean = re.sub(r'⛔[^\n]*', '', clean)  # 금지 표시 줄 제거
    
    violations = {}
    for name, pattern in forbidden.items():
        matches = re.findall(pattern, clean, re.IGNORECASE)
        if matches:
            violations[name] = len(matches)
    
    return violations  # {} = 통과
```

---

# 🔄 V3.0 연속성 보장 4종 (이미지 프롬프트 마지막)

```
모든 이미지 프롬프트 마지막에 필수:

⛔ SPACE CONTINUITY: All panels IDENTICAL room layout —
   same wall positions, same furniture, same window location,
   same lighting direction. NO room variations between panels.
   
⛔ CHARACTER CONTINUITY: Characters stay in designated positions
   unless panel description explicitly states movement.
   
⛔ PROP CONTINUITY: Props remain consistent unless explicitly moved.
   
⛔ TIME CONTINUITY: Same time of day lighting throughout.
```

---

# ✅ V3.0 풀패키지 출력 체크리스트

```
[대본 단계 (SCRIPT_TEXT.md)]
□ 글자수 700~800자 (공백 제외)
□ 드라마 씬 60자 이하
□ 작가 씬 80자 이하 / 의문 2 평서 6+
□ 단어나열 0건
□ NAR 텍스트 구두점만 (시간 분배 0건)
□ 학술 1차 출처 정확

[FINAL.md 단계 (IMAGE + I2V)]
□ SPACE ANCHOR 매 씬 최상단 있음
□ V3.0 STYLE LOCK 포함
□ CHARACTER LOCK 풀 묘사 (Same/As Above 0회)
□ CHARACTER POSITIONS 방위 명시
□ MOOD 1종 명시 (SEPIA-FRACTURE/MEMORY / PASTEL-DREAM/DUSK)
□ I2V CRITICAL AUDIO-VIDEO SYNC 헤더 (최상단)
□ KOREAN NARRATION 블록 VIDEO보다 먼저
□ "5 Korean syllables per second" / "normal K-drama tempo"
□ "already in motion" / "motion already in progress"
□ TIMELINE에 VISUAL + AUDIO 통합
□ ⛔ NO build-up / setup / opening pause
□ ⛔ NO slow / unhurried / meditative
□ ⛔ NO Same / As Above / Scene XX 참조
□ ⛔ NO BGM / music / subtitles
□ 시그니처 1종 고정 (영상 전체) — 3영상 연속 같은 시그니처 X
□ AI 공시 V2.1 (씬 01만, 5초 후 페이드)
□ 연속성 4종 보장 문구 (SPACE/CHARACTER/PROP/TIME)
□ 9:16 vertical 명시

[SEO.md 단계]
□ 제목 3안 (충격 인용 + 학술 권위 + 자기동일시)
□ 영상 설명 (학술 출처 + 소재 출처)
□ 해시태그 15개
□ 썸네일 3안 (V2.2 비주얼 + 한글 카피)
□ 자체 평가 130점 — 진짜 냉정 (95+ 통과)
□ 댓글 폭발 요소 5가지

[outputs 디렉토리]
□ 처음부터 영문/숫자만 (한글 디렉토리명 X)
□ 예: EP9_TopicName / EPNum_ConceptName
□ 파일 내용 한글 UTF-8 OK
```

---

# 🎯 V3.0 작업 흐름 — 처음부터 끝까지

```
1. 소재 검색 (web_search)
   - 사건반장/이숙캠/나솔 최근 1~2주 화제 사연
   - 댓글 폭발 검수 5요소
   - 정치 민감 / 미성년자 / 폭력 회피

2. 학술 매칭 (web_search)
   - 1차 출처 검증 (Annual Review / JSP / BJSP 등)
   - 키워드 연관 X → 정확 정의 매칭 O

3. 대본 작성 (Python 검증)
   - 60자/80자 룰
   - 단어나열 0건
   - 의문 2 평서 6+
   - 시그니처 1종 (전회와 다르게 로테이션)

4. FINAL.md 자동 생성 (Python build script)
   - SPACE ANCHOR 매 씬 삽입
   - CHARACTER LOCK 풀 묘사 복붙
   - 시그니처별 NAR 블록 풀스펙
   - 절대 금지어 0회 자동 검증

5. SEO.md 자동 생성
   - 제목 3안 + 썸네일 3안
   - 자체 평가 130점

6. outputs 복사 (영문 디렉토리만)
   - present_files 호출

7. 사용자 피드백 → 메모리 즉시 저장
```

---

# 📊 V3.0 통합 메모리 룰 (이미 저장된 것 + 신규)

```
[기존 메모리 — 유지]
- 60자/80자 룰 (드라마/작가)
- 단어나열 0건 (re.findall 검증)
- 시그니처 1종 고정, 3영상 연속 금지
- Same/As Above/Scene XX 참조 0회
- V2.2 비주얼 (세피아·파스텔 4종 MOOD)
- AI 공시 V2.1 (씬 01만, 5초 페이드)
- 학술 1차 출처 정확 매칭
- outputs 영문 디렉토리만
- 피드백 받으면 메모리 즉시 저장

[V3.0 신규 메모리 — 저장 필요]
- SPACE ANCHOR 이미지 최상단 필수
- I2V NAR-First 구조 (KOREAN NARRATION 블록 VIDEO보다 먼저)
- NAR 속도 정상 ("normal K-drama tempo, 5 syl/sec")
- 즉시 시작 ("already in motion", Build-up 금지)
- 4종 CONTINUITY (SPACE/CHARACTER/PROP/TIME)
- 패널 선택 — 단일(기본) / 3 / 4 / 8 (씬 복잡도별)
```

---

# 🎬 V3.0 적용 시점

- 2026.5.13 이후 모든 EP에 적용
- EP9부터 V3.0 표준
- EP1~EP8 (V2.2)은 그대로 유지 (이미 outputs 배포)
- 모자무싸 시리즈 후속, 사건반장 시리즈 EP6+ 등 신규 작업은 V3.0
