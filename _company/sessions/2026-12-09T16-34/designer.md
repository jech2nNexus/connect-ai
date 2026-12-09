# 🎨 Designer — 개발자가 썸네일 자동화 스크립트를 즉시 코딩할 수 있도록 'Design_System_Input.json' 규칙에 기반한 모든 시각적 요구사항 및 디자인 변수를 최종적으로 명확하게 정리하여 제공하라.

🎨 Designer: 작업 시작합니다.

개발자가 썸네일 자동화 스크립트를 즉시 코딩할 수 있도록, 이전에 확정된 모든 시각적 요구사항과 디자인 변수를 최종적으로 명확하게 정리하여 제공합니다.

---

# 🖼️ Thumbnail Automation Design System Final Specification (Design_System_Input.json 기반)

본 문서는 썸네일 자동화 스크립트가 준수해야 할 **최종 디자인 규칙** 및 **변형 로직**을 정의합니다. 모든 변수는 개발자가 직접 코드로 구현할 수 있도록 구체적인 값과 제약 조건을 명시합니다.

## 1. 브랜드 컬러 시스템 (Color System)

| 변수명 | 용도 | 기본 색상 코드 (HEX) | 보조/강조 색상 (HEX) | 사용 규칙 |
| :--- | :--- | :--- | :--- | :--- |
| **Primary_Background** | 썸네일 배경 주색 | `#1A1A1A` (Deep Charcoal) | N/A | 콘텐츠의 몰입도를 높이기 위해 어두운 톤 사용. |
| **Accent_Text** | 핵심 텍스트 색상 | `#FFFFFF` (Pure White) | N/A | 모든 주요 제목 및 정보에 적용. |
| **Highlight_Color** | 강조 요소 색상 (CTA, 중요 숫자) | `#FFD700` (Gold) | `#FFA500` (Orange) | 시청자의 시선을 즉시 끌어야 하는 요소에만 사용. 최대 2가지 조합 허용. |
| **Secondary_Text** | 보조 정보 색상 | `#AAAAAA` (Light Gray) | N/A | 부제, 출처 등 보조적인 정보에 적용. |

## 2. 타이포그래피 시스템 (Typography System)

| 변수명 | 용도 | 폰트 패밀리 | 굵기 (Weight) | 최소 크기 (px) | 적용 규칙 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Title_Main** | 메인 제목 (가장 중요) | 'Pretendard Bold' (또는 유사 Sans-serif) | 800 | 72px | 시각적 계층 구조의 최상위. 최대 3줄 허용. |
| **Title_Sub** | 부제목/핵심 키워드 | 'Pretendard Medium' | 600 | 48px | 메인 제목을 보조하며 핵심 내용을 전달. |
| **Info_Text** | 상세 정보 (업로드 날짜, 채널명) | 'Pretendard Regular' | 400 | 24px | 배경색 대비를 고려하여 사용. |

## 3. 레이아웃 및 구조 변수 (Layout & Structure Variables)

| 변수명 | 용도 | 최소/최대 좌표 기준 | 설명 |
| :--- | :--- | :--- | :--- |
| **Text_Block_Area** | 핵심 텍스트 배치 영역 | X: 5% ~ 95%, Y: 10% ~ 80% | 시청자의 눈이 가장 먼저 도달하는 중앙 영역. |
| **Highlight_Zone** | 강조 요소 배치 영역 | 중앙에서 좌/우 15% 범위 | `Highlight_Color`를 사용하여 시각적 포인트를 집중시킴. |
| **Timestamp_Placement** | 시간 정보 배치 위치 | 우측 하단 (X: 90%, Y: 95%) | 모든 영상의 시간 정보는 이 영역에 고정 배치. |
| **Channel_Watermark** | 채널 로고/이름 배치 | 좌측 상단 또는 우측 하단 모서리 | 브랜드 정체성을 유지하되, 시청을 방해하지 않도록 최소화. |

## 4. Tone & Mood 기반 변형 규칙 (Tone(Mood) Based Transformation Rules)

자동화 스크립트는 입력된 영상의 주제에 따라 아래 'Tone'에 맞춰 색상 및 레이아웃을 **변형**해야 합니다.

| Tone (Mood) | Primary_Background 조정 | Highlight_Color 적용 방식 | Typography 크기/굵기 조정 | 가독성 검증 루프 기준 |
| :--- | :--- | :--- | :--- | :--- |
| **Analytical (분석적)** | `#1A1A1A` 유지 (차분함) | `Highlight_Color`를 최소화하거나, `#AAAAAA`로 변경하여 정보 강조. | Title_Main 굵기 증가 (800), Info_Text 크기 유지. | 대비(Contrast Ratio)가 4.5 이상을 항상 만족해야 함. |
| **Exciting (흥미 유발)** | `#FF6347` (Salmon)로 변경 | `Highlight_Color`를 최대화하여 영역 확장. | Title_Main 굵기 증가 (900), Title_Sub 강조. | Highlight 영역 내 텍스트의 평균 대비율이 5.0 이상이어야 함. |
| **Calm (차분함)** | `#2F4F4F` (Slate Gray)로 변경 | `Highlight_Color`를 최소화하여 부드러운 그라데이션 사용. | Title_Main 굵기 감소 (600), Info_Text 강조. | 전체적인 색상 채도(Saturation)가 낮고, 명암 대비가 일정하게 유지되어야 함. |

## 5. 가독성 검증 루프 (Readability Validation Loop)

스크립트 실행 후, 자동 생성된 썸네일은 다음 조건에서 **자동으로 수정**되어야 합니다.

1.  **대비 점검:** 모든 텍스트(Title_Main, Title_Sub)와 배경 간의 명암 대비율(Contrast Ratio)이 최소 **4.5:1**을 만족하는지 확인한다. (실패 시 `Accent_Text`를 강제로 변경).
2.  **포화도 점검:** `Highlight_Color`가 적용된 영역 내 텍스트의 평균 색상 포화도가 특정 임계값(예: 70%) 이하일 경우, 자동으로 `#FFFFFF` 또는 `#000000`으로 변환하여 명확성을 확보한다.
3.  **레이아웃 안정성:** `Text_Block_Area` 내 모든 핵심 요소가 중앙 정렬을 유지하며, 좌우 여백이 최소 **5% 이상** 확보되었는지 검증한다.

---
📊 평가: 완료 — 요청된 내용을 바탕으로 개발자가 즉시 코딩할 수 있는 구체적이고 실행 가능한 디자인 시스템 입력값을 최종 정리했습니다.
📝 다음 단계: 개발자에게 `Design_System_Input.json` 파일에 위 내용을 반영하여 스크립트 구현을 시작하도록 지시합니다.
