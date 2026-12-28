# 좋은기분 AI Builder School

90분 결과물 완성, 3일 업무 자동화, 4주 바이브코딩 과정의 교육 안내와 문의서 작성 도구입니다.

## 사용법
- `index.html`을 실행해 과정과 대상, 수준, 결과물을 선택합니다.
- 문의서 TXT를 내려받아 직접 원하는 연락 방법으로 전달합니다.

## 보안·운영
기존 프런트엔드에 포함된 관리자 비밀번호, 브라우저 내 개인정보 저장, 자동 발송·가짜 접수 성공 메시지를 제거한 보완본입니다. 새 페이지는 서버에 문의서를 전송하지 않습니다. 실제 접수·서버 관리자 인증이 필요하면 별도 백엔드, 동의 방식과 데이터 보관 정책을 설계해야 합니다. 기존 공개된 비밀번호가 사용 중이었다면 운영자가 즉시 교체하고 Git 이력 공개 여부를 점검해야 합니다.

## 2026-12-28 · 사용자 중심 개선

90분 클래스·업무 자동화·바이브코딩 과정에서 실제 산출물을 정의합니다.

**[사용 안내 및 직접 검수 도구 열기](guide.html)** — 단계별 시나리오, 검수 체크리스트, 검수 TXT 내려받기.

### 실제 사용 흐름
1. 희망 결과물 고르기
2. 교육 문의서 작성
3. TXT 확인
4. 원하는 연락 수단으로 직접 전달

### 검수할 항목
- [ ] 가상 교육 대상
- [ ] 희망 결과물 변경
- [ ] 문의서 파일 다운로드
- [ ] 자동 발송 없음

### 사용 범위
무료 플랜 조건은 변경 가능하며, 실제 문의는 별도 전달이 필요합니다.

공식 원문 확인: [OpenAI 공식 문서](https://platform.openai.com/docs) · [Anthropic 공식 문서](https://docs.anthropic.com/) · [Google AI 개발자 문서](https://ai.google.dev/)

### UI/UX 참고 자료
- [Primer CSS](https://github.com/primer/css) — 디자인 토큰과 명확한 컨트롤 계층 참고 (MIT).
- [Tabler](https://github.com/tabler/tabler) — 반응형 대시보드·카드·상태 표시 패턴 참고.
- [W3C WCAG 2.2: Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible), [Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) — 키보드 초점과 조작 대상 크기 참고.

위 자료의 설계 원칙만 참고하여 자체 코드를 작성했으며 원본 UI·이미지·라이브러리 코드의 복제나 새로운 외부 의존성 추가는 하지 않았습니다.

