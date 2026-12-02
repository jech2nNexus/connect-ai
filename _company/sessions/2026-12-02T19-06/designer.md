# 🎨 Designer — 개발팀이 착수할 썸네일 자동화 스크립트 구현을 위해, 기존 디자인 시스템 규칙('Design_System_Input.json')의 기술적 요구사항과 시각적 변수를 최종적으로 정리하여 개발에 필요한 명확한 입력값을 제공하라.

🎨 Designer: 작업 시작합니다.

개발팀이 썸네일 자동화 스크립트 구현에 필요한 최종 입력값을 정리하여 제공하겠습니다. 이는 기존 디자인 시스템 규칙(`Design_System_Input.json`)과 Tone(Mood) 기반 변형 규칙을 개발 환경에서 즉시 사용할 수 있도록 구체화한 결과물입니다.

---

# 🖼️ 썸네일 자동화 스크립트 구현을 위한 최종 디자인 입력값 (Final Design Input for Automation Script)

본 입력값은 **`Design_System_Input.json`** 및 **Tone(Mood) 기반 변형 규칙**에 기반하여, AI가 이미지 생성 시 적용해야 할 모든 시각적 제약 조건과 변수입니다. 개발팀은 아래의 구체적인 수치와 규칙을 썸네일 자동화 시스템의 입력 파라미터로 직접 사용하십시오.

## 1. 기본 디자인 시스템 정의 (Design_System_Input.json 기반)

| 변수명 | 설명 | 기본값 / 범위 | 세부 규칙 |
| :--- | :--- | :--- | :--- |
| **Theme** | 적용할 전체 브랜드 테마 | `DAON_AI` | 블루 계열(Primary Blue: `#007BFF`), 그레이(Text/Background: `#333333`, `#F4F4F9`) |
| **Typography** | 폰트 시스템 정의 | `Noto Sans KR` | 제목 (H1): Bold, 72pt; 본문 (Body): Regular, 24pt |
| **Color Palette** | 핵심 색상 팔레트 | Primary: `#007BFF`, Secondary: `#FFC107`, Accent: `#28A745` | 모든 텍스트는 `#333333` 또는 `#FFFFFF` 사용을 권장. |
| **Layout Grid** | 이미지 및 텍스트 배치 그리드 | 12 Column Grid | 중앙 정렬(Center Alignment) 우선 적용. 시각적 무게 중심은 상단 20%에 배치. |
| **Borders/Shadows** | 요소 간 분리 및 입체감 | Shadow: `soft_shadow_medium` | 그림자 값: `rgba(0, 0, 0, 0.15)`, 블러 반경: `8px`. |

## 2. Tone(Mood) 기반 변형 규칙 (AI 생성 시 적용 로직)

AI는 입력된 주제에 따라 아래의 Mood 변수를 분석하여 최종 결과물을 조정해야 합니다. 이 변수는 **`Tone_Modifier`**로 출력되어야 합니다.

| Tone Category | 설명 | 핵심 시각적 특징 | 적용 예시 (Prompt Injection) |
| :--- | :--- | :--- | :--- |
| **Professional** | 사실 기반, 신뢰성 강조 | 깨끗한 배경, 명확한 대비, 차분한 블루/그레이 톤. | `A clean, professional image with high contrast and cool blue tones.` |
| **Energetic** | 활력, 혁신 강조 | 밝은 색상(Secondary/Accent), 역동적인 구도, 강한 그림자 효과. | `Vibrant, energetic composition using bright yellow accents and dynamic shadows.` |
| **Calm/Mindful** | 평온함, 깊이 강조 | 낮은 채도의 블루 계열, 부드러운 그라데이션, 미니멀한 레이아웃. | `A calm, minimalist scene with soft blue gradients and gentle lighting.` |

## 3. 가독성 검증 루프 (Readability Verification Loop) 측정 기준

자동화 시스템은 생성된 이미지에 대해 다음 지표를 자체적으로 평가하고, 필요시 AI에게 재요청(Iteration)하도록 설계되어야 합니다.

1.  **Contrast Ratio (대비율):** 텍스트와 배경 간의 최소 대비 비율을 **4.5:1 이상**으로 유지해야 함.
2.  **Text Density (텍스트 밀도):** 이미지 면적 대비 텍스트 영역의 비율이 **30%를 초과하지 않도록** 조정. (최대 3줄 이내 권장)
3.  **Mood Consistency Score:** 생성된 이미지가 지정된 `Tone_Modifier`에 대해 목표 점수(예: Professional=0.9, Energetic=0.8 등)를 달성했는지 자체 평가.

## 4. 개발팀을 위한 최종 실행 입력값 요약 (API/Script Input Summary)

개발팀은 다음 JSON 형식의 데이터를 기반으로 이미지 생성 프롬프트를 구성하십시오.

```json
{
  "target_theme": "DAON_AI",
  "color_primary": "#007BFF",
  "font_system": "Noto Sans KR",
  "layout_rule": "12 Column Grid, Center Aligned",
  "mood_input": "[분석된 Tone_Modifier]", // 예: Professional
  "visual_modifiers": {
    "shadow_style": "soft_shadow_medium",
    "contrast_target": "4.5:1+",
    "text_density_limit": "30%"
  },
  "output_format": "Thumbnail_Aspect_Ratio (16:9)"
}
```

---
📊 평가: 완료 — CEO의 지시사항에 따라 디자인 시스템 규칙과 시각적 변수를 개발팀이 즉시 사용할 수 있는 구체적인 입력값으로 최종 정리했습니다.
📝 다음 단계: 개발팀에게 해당 JSON 구조를 전달하고, 스크립트 구현 착수를 요청합니다.
