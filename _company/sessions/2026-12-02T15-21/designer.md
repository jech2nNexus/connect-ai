# 🎨 Designer — 개발팀(developer)이 즉시 코딩을 시작할 수 있도록, 'Design_System_Input.json' 규칙에 기반한 썸네일 자동화 스크립트 구현에 필요한 모든 시각적 요구사항 및 디자인 변수를 최종적으로 점검하고 명확히 정리하여 제공하라.

🎨 Designer: 작업 시작합니다.

개발팀이 즉시 코딩을 시작할 수 있도록, 확정된 디자인 시스템 규칙과 톤앤매너를 기반으로 썸네일 자동화 스크립트 구현에 필요한 모든 시각적 요구사항 및 디자인 변수를 최종적으로 정리하여 제공합니다.

아래 내용은 `Design_System_Input.json` 및 Tone(Mood) 규칙을 통합하여 개발자가 즉시 적용할 수 있는 기술적 입력값으로 구성되었습니다.

---

## 🖼️ 썸네일 자동화 스크립트 구현을 위한 최종 디자인 시스템 요구사항 (Final Design System Specification)

이 사양은 **미니멀리즘, 숏폼 최적화**라는 핵심 원칙을 기반으로 하며, 모든 디자인 변수는 구체적인 코드 값과 측정 기준으로 정의됩니다.

### 1. 기본 레이아웃 및 크기 규칙 (Layout & Sizing)

| 속성 | 규칙/값 | 상세 설명 |
| :--- | :--- | :--- |
| **최종 사이즈** | `16:9` 비율 권장 (최소 1280x720) | 유튜브 및 주요 플랫폼 표준 준수. 세로 포맷(9:16)은 별도 컨셉 적용. |
| **핵심 영역 (Safe Zone)** | 중앙 60% 영역에 핵심 텍스트 배치 | 시청 지속 시간(Retention) 최적화를 위해 중앙 집중형 레이아웃을 강제. |
| **텍스트 배치** | 좌측 또는 우측 1/3 지점에 배치 | 이미지의 주요 피사체와 겹치지 않도록 여백 확보 필수. |
| **썸네일 영역 (Top Bar)** | 상단 20%는 배경 및 핵심 감정 표현 공간으로 할당 | 시각적 몰입도를 높이기 위한 비어있는 공간(Negative Space)의 활용 기준. |

### 2. 컬러 시스템 (Color System)

브랜드 정체성인 **블루 계열**을 메인 컬러로 사용하며, Tone(Mood)에 따라 보조 색상을 동적으로 변경합니다.

| 변수명 | 기본 값 (Default) | 역할 및 적용 규칙 |
| :--- | :--- | :--- |
| **Primary Color** | `#0A68C3` (Deep Blue) | 브랜드의 신뢰도와 전문성을 상징. 배경, 주요 타이틀에 사용. |
| **Secondary Accent** | `#FFD700` (Gold/Yellow) | 강조 및 CTA(Call to Action) 요소에 사용. 시선 집중을 유도. |
| **Background Tone** | `#F9F9F9` (Light Gray/Off-White) | 미니멀리즘 유지. 텍스트 가독성 극대화. |
| **Contrast Rule** | WCAG AA 기준 준수 | Primary Color와 Background Tone 간의 명암비(Contrast Ratio)는 최소 4.5:1을 보장해야 함. |

### 3. 타이포그래피 시스템 (Typography System)

가독성과 모던함을 극대화하기 위해 **산세리프 계열**만 사용하며, 정보 전달 우선 원칙을 적용합니다.

| 요소 | 폰트 (Font Family) | 크기 및 스타일 (Size & Style) | 적용 규칙 |
| :--- | :--- | :--- | :--- |
| **Main Title (핵심 메시지)** | `Pretendard Bold` 또는 시스템 기본 Sans-serif | 최소 80pt 이상, 최대 30% 영역 차지 | 가장 크고 굵게 처리하여 즉각적인 주목 유도. Primary Color 사용 권장. |
| **Subtitle (보조 설명)** | `Pretendard Medium` | 40pt ~ 60pt | 제목의 보조 정보를 제공하며, 명확한 정보 전달에 집중. |
| **Metadata (부제/날짜)** | `System Default Sans-serif` | 20pt 이하 | 최소화하여 시각적 방해를 최소화. 배경색(Background Tone) 사용. |

### 4. Tone & Mood 기반 변형 규칙 (Tone & Mood Transformation Rules)

이 규칙은 입력된 영상 주제의 감성(Mood)에 따라 위의 색상과 타이포그래피 값을 동적으로 조정하는 로직을 개발자가 구현해야 합니다.

| Tone/Mood 값 | Primary Color 변화 | Accent Color 변화 | Typography Weight 변화 | 레이아웃 특징 |
| :--- | :--- | :--- | :--- | :--- |
| **Informative (정보 전달)** | `#0A68C3` (Deep Blue 유지) | `#4A90E2` (밝은 블루 계열) | Bold 유지, Subtitle 강조 | 좌측 정렬, 명확한 구분선 사용. |
| **Curiosity (호기심 유발)** | `#FFD700` (골드 강조) | `#FF6B6B` (따뜻한 붉은 계열로 포인트) | Medium 유지, Title에 그림자 효과(Drop Shadow) 적용 | 중앙 집중형 배치, 대비 극대화. |
| **Calm (차분함)** | `#0A68C3` (Deep Blue 유지) | `#9BC5E7` (밝은 블루 계열) | Light/Regular 사용, 충분한 여백(Padding) 확보 | 대칭형 레이아웃, 최소화된 요소 배치. |

### 5. 가독성 검증 루프 (Readability Validation Loop)

자동 생성된 최종 이미지에 대해 다음 세 가지 지표가 충족되는지 확인하는 로직을 스크립트에 포함해야 합니다.

1.  **텍스트 대비 점수:** 모든 주요 텍스트(Title, Subtitle)의 배경색 대비 비율이 최소 **4.5:1 이상**인지 검증.
2.  **여백 균형 점수:** 핵심 영역(60% Safe Zone) 내에서 텍스트와 여백 간의 평균 거리가 설정된 **Minimum Padding Rule (최소 40px)**을 충족하는지 검증.
3.  **시선 집중도 예측:** Primary Color 사용 비율이 전체 이미지 면적 대비 **15% ~ 30% 사이**에 있는지 확인하여 과부하 방지.

---

📊 평가: 완료 — 개발팀이 즉시 코딩을 시작할 수 있도록 모든 시각적 요구사항과 변수를 구체적인 값으로 명확히 정리했습니다.
📝 다음 단계: 코다리에게 최종 확정된 이 사양(`Design_System_Input.json` 및 Tone/Mood 규칙)을 기반으로 썸네일 자동화 스크립트의 초기 구조 설계(Phase 1: 구조 설계)를 즉시 시작하도록 지시합니다.
