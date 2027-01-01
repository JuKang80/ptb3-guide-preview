# PTB-3 인지실험 입문 가이드북

MATLAB / Psychtoolbox-3(PTB-3) 인지심리학 입문자를 위한 정적 인터랙티브 웹 가이드북 프로토타입입니다. 바로 열기: https://jukang80.github.io/ptb3-guide-preview/

## 주요 기능

- **입문 홈 ([`index.html`](index.html))**: 1분 Quickstart 뼈대, 1시행 핵심 5단계, 목적별 함수 온톨로지 요약, 미니 체험을 한 화면에서 안내합니다.
- **A. 실험 조립실 ([`a-pipeline.html`](a-pipeline.html))**: SRT · Stroop · 2AFC · Visual Search 프리셋을 노드 캔버스에서 편집하고, 블록별 코드 카드와 전체 순수 PTB-3 `.m` 스크립트를 생성합니다.
- **B. 온톨로지 맵 ([`b-ontology.html`](b-ontology.html))**: 90개 노드·753개 연결 지식 그래프에서 목적·개념·함수·함정 간 관계와 동시 출현 패턴을 탐색합니다.
- **C. 대표 인지과제 역설계실 ([`c-paradigms.html`](c-paradigms.html))**: Stroop, Posner 단서 과제, Visual Search (L/T)의 자극을 실시간으로 체험하고 시행 단계별 PTB-3 코드를 대조합니다.
- **D. 핵심 48함수 사전 ([`d-reference.html`](d-reference.html))**: 인지실험에 자주 쓰는 48개 PTB-3 함수의 인자 구조, 사용 패턴, Before/After 예시를 정리했습니다.
- **외부 의존 없는 정적 실행**: 별도 빌드나 외부 CDN 없이 정적 파일만으로 동작하며, 모든 예제는 순수 PTB-3 기준으로 작성했습니다.

## 폴더 구조

```text
.
├── index.html          # 입문 홈 (Quickstart · 핵심 5단계 · 진입 안내)
├── a-pipeline.html     # A. 비주얼 실험 조립실 (노드 캔버스 · 코드 생성)
├── b-ontology.html     # B. 온톨로지 지식 그래프 맵
├── c-paradigms.html    # C. 대표 인지과제 역설계실
├── d-reference.html    # D. 핵심 48함수 사전
├── assets/theme.css    # 공통 스타일시트
├── data/               # 온톨로지·프리셋·과제·함수 사전 JSON 데이터
└── llms.txt            # AI 에이전트용 사이트 안내 인덱스
```

## 한계 및 주의사항

- 이 저장소의 웹 시뮬레이션과 생성 코드는 학습·설계 보조용입니다. 본 실험 전에는 반드시 로컬 MATLAB + PTB-3 환경에서 `VBLSyncTest`와 공식 문서(`help <함수명>`)로 타이밍과 동작을 교차 확인하세요.
- Psychtoolbox 공식 안내 기준으로 macOS 26/27은 OS 버그 때문에 사용이 권장되지 않으며, PTB-3 3.0.20 이후 버전은 14일 무료 체험 후 유료 라이선스 키가 필요합니다.
- 웹 페이지 내부의 요약 설명과 코드 예시는 모든 OS·하드웨어 조합에서 실기 동작을 보장하지 않습니다.

## 출처 및 라이선스

- **원본 문서·번역·온톨로지 SSOT**: [JuKang80/ptb3-demos-ko](https://github.com/JuKang80/ptb3-demos-ko)
  - 출처 및 경계: [ATTRIBUTION.md](https://github.com/JuKang80/ptb3-demos-ko/blob/main/ATTRIBUTION.md)
  - 라이선스 원문: [License.txt](https://github.com/JuKang80/ptb3-demos-ko/blob/main/License.txt)
- **Psychtoolbox-3 공식 문서**: [https://psychtoolbox.org/docs/Psychtoolbox](https://psychtoolbox.org/docs/Psychtoolbox) (확인일: 2027-01-01)
- **라이선스**: Psychtoolbox-3 원본 라이선스(MIT 주축 및 컴포넌트별 개별 라이선스)를 따릅니다.
