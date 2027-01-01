# AGENTS.md (ptb3-guide-preview)

- 전체 레포 공통 문서 원칙 SSOT: https://github.com/JuKang80/wiki/blob/main/AGENTS.md
- 순수 PTB-3(`Screen` 등) 코드만 사용한다(`PsychMetal` 및 외부 CDN 의존 금지).
- 모든 MATLAB 예시·생성 코드는 `Matlab_study_KNU` 쉬운 변수명(`window`, `windowRect`, `centerX`, `centerY`, `escKey`, `reactionTime` 등)을 사용한다.
- UI에 내부 검수 배지/배너(`실기 검증 전`, `요약본(미검증)`), `초보자 추천값` 같은 뉘앙스, 장황한 라이선스·온톨로지 TMI 문구를 절대 넣지 않는다.
- 대표 과제(`c-paradigms.html`)는 페이지 진입 시 자동 실행을 금지하고(명시적 시작 버튼 사용), 키 입력은 한글 IME와 무관하게 `e.code`로 처리한다.
- 수정 후 `node --check` 및 Headless Chrome 콘솔 에러 0건·가로 넘침 0px 검증을 필수로 수행한다.
