# 🎨 Designer — 개발자(developer)가 즉시 코딩을 시작할 수 있도록 'Design_System_Input.json' 규칙에 기반한 썸네일 자동화 스크립트 구현에 필요한 모든 시각적 요구사항 및 디자인 변수를 최종적으로 명확히 정리하여 제공하라.

🎨 Designer: 작업 시작합니다.

개발자(developer)가 즉시 코딩을 시작할 수 있도록 'Design_System_Input.json' 규칙에 기반한 썸네일 자동화 스크립트 구현에 필요한 모든 시각적 요구사항 및 디자인 변수를 최종적으로 정리하여 제공합니다.

---

## 🖼️ 썸네일 자동화 시스템: 최종 디자인 시스템 입력값 (Design\_System\_Input.json 기준)

이 데이터는 `Tone(Mood)`와 `가독성 검증 루프` 측정 기준을 완벽하게 반영하여, AI가 생성할 썸네일의 시각적 변형 규칙 및 제약 조건을 정의합니다. 개발자는 이 구조를 기반으로 자동화 스크립트를 구현해야 합니다.

### 1. 기본 디자인 시스템 규칙 (Design\_System\_Input.json)

| 변수명 | 설명 | 값/규칙 | 적용 범위 |
| :--- | :--- | :--- | :--- |
| **Base_Aspect_Ratio** | 최종 썸네일의 권장 비율 | `16:9` (가로형) 또는 `9:16` (세로형) | 전체 포맷 |
| **Primary_Color** | 브랜드의 주 색상 (텍스트/배경) | `#007BFF` (DAON Blue) | 텍스트, 강조 요소 |
| **Secondary_Color** | 보조 색상 (강조/대비) | `#FFC107` (Accent Yellow) | CTA 버튼, 하이라이트 |
| **Background_Palette** | 배경에 사용 가능한 색상 팔레트 | `['#1E1E1E', '#2C3E50', '#4A698F']` (다크 모드 톤) | 이미지 배경 영역 |
| **Font_Family_Primary** | 제목(Title)에 사용될 메인 폰트 | `'Noto Sans KR', sans-serif` | 주요 텍스트 |
| **Font_Family_Secondary** | 부제(Subtitle)에 사용될 보조 폰트 | `'Noto Sans KR', sans-serif` | 보조 텍스트 |
| **Text_Hierarchy** | 텍스트 계층 구조 | `H1: 72pt`, `H2: 48pt`, `Body: 24pt` | 크기 및 중요도 정의 |
| **Layout_Rule_A** | 정보 배치 규칙 A (좌측 정렬) | Title Left, Subtitle Bottom Right | 시각적 레이아웃 좌표 기준 |
| **Layout_Rule_B** | 정보 배치 규칙 B (중앙 강조) | Title Center, Subtitle Centered | 중앙 집중형 디자인 기준 |

### 2. Tone(Mood) 기반 변형 규칙

AI는 다음 `Tone`에 따라 이미지의 색상, 대비, 구도를 자동으로 변형해야 합니다.

| Tone/Mood | Primary\_Color 변형 | Background\_Palette 조정 | Contrast\_Level (대비 수준) | 구도(Composition) 강조점 |
| :--- | :--- | :--- | :--- | :--- |
| **Informative** | `#007BFF` 유지 | 어두운 톤 (`#1E1E1E` 중심) | High (85% 이상) | 중앙 정렬, 명확한 분리선 |
| **Exciting** | `#FFC107` 강조 | 밝은 톤 (`#FFFFFF` 또는 `#F0F0F0`) | Medium-High (70% 이상) | 역동적인 대각선 구도, 움직임 표현 |
| **Calm/Reflective** | `#4A698F` 중심 | 차분한 블루/그레이 톤 | Low-Medium (50% ~ 70%) | 여백(Negative Space) 극대화, 수평선 강조 |

### 3. 가독성 검증 루프 측정 기준 (Readability Validation Loop)

자동 생성된 썸네일이 목표로 하는 시각적 품질을 달성했는지 검증하는 핵심 지표입니다.

1.  **Contrast Ratio Check:** Primary Text 대비 Background의 최소 비율은 **4.5:1** 이상을 유지해야 함. (Tone에 따라 조정 가능)
2.  **Text Density Score:** 썸네일 내 텍스트 밀도를 측정하여, 정보 과부하를 방지하는 데 사용. 목표 점수는 **0.6** 이하.
3.  **Focal Point Alignment:** 핵심 정보(Title)가 이미지의 시각적 중심에서 **±10% 이내**에 위치해야 함. (Layout\_Rule_A/B 적용 확인)
4.  **Color Harmony Check:** 사용된 색상 조합이 `Background_Palette` 내에서 **3가지 이하**로 제한되어야 하며, 주요 컬러는 `Primary_Color` 또는 `Secondary_Color` 중 하나여야 함.

### 4. 최종 개발 지침 (Developer's Action Items)

1.  **입력 변수 매핑:** AI가 생성한 모든 시각 정보는 위 표의 **[1. 기본 디자인 시스템 규칙]**과 **[2. Tone(Mood) 기반 변형 규칙]**을 참조하여 픽셀 및 색상 값으로 변환되어야 합니다.
2.  **레이아웃 적용:** `Layout_Rule_A` 또는 `Layout_Rule_B` 중 하나를 선택하거나, AI가 컨텍스트에 따라 최적의 레이아웃을 결정하도록 프롬프트를 설계해야 합니다.
3.  **검증 루프 통합:** 생성된 이미지의 최종 결과물에 대해 **[3. 가독성 검증 루프]**의 4가지 기준(Contrast, Density, Focal Point, Harmony)이 충족되는지 자체적으로 검토하는 로직을 내재화해야 합니다.

---
📊 평가: 완료 — CEO의 요구사항에 따라 개발자가 즉시 코딩을 시작할 수 있도록 모든 시각적 요구사항과 변수를 명확하게 정리하여 제공했습니다.
📝 다음 단계: 썸네일 자동화 스크립트 구현을 위한 실제 코드를 작성하고, 위에서 정의된 변수들을 입력값으로 사용하는 테스트 환경을 구축합니다.
