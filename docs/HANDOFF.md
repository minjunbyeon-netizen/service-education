# HANDOFF - 2026-06-24 16:41

## 완료
- [x] 홈페이지 제작 교육 자료 세트 작성 (노코드 커리큘럼·HTML 단계별 step1~5·강사 진행표·수강안내 A4)
- [x] AI 홈페이지 클래스 모집안내 **라이트 버전** 제작 — 사용자 선호 = 밝은 종이 스타일(흰 sheet·딥그린 #2f5d50)
- [x] 신규 공개 repo `service-education` 생성 + GitHub Pages 배포
- [x] KNN건물 장소 문구 3곳 전부 삭제
- [x] 모바일 레퍼런스(`reference/study/responsive-web-design.md`) 대조 + 실측 검증 (360/390/768/1024px)
- [x] 768px 태블릿 가로넘침(26px) 수정 — 종이 폭 `min(210mm,100%)` + clamp() 유체 여백
- [x] 인라인 SVG 파비콘 추가 (favicon 404 경고 제거)

## 공개 주소 (라이브)
- **메인(= AI 클래스 모집 라이트):** https://minjunbyeon-netizen.github.io/service-education/
- 수강안내(4주): …/service-education/수강안내_홈페이지만들기_4회.html
- GitHub repo: https://github.com/minjunbyeon-netizen/service-education (public, branch `main`)
- 배포 방식: push → GitHub Pages 자동 빌드(약 30~60초). `index.html` 이 모집 라이트 페이지 사본.

## 진행중
- (없음 — 모든 작업 커밋·푸시 완료, working tree clean)

## 대기 (다음 세션 후보)
- [ ] '신청하기' 버튼 → 카톡 오픈채팅·네이버폼/구글폼 링크 연결 (현재 CTA 링크 미연결)
- [ ] 폰 실기기 최종 확인 (테스트 폰 = Galaxy S22, mobile-mcp)
- [ ] 강사 소개·후기(testimonial) 섹션 추가
- [ ] 다크 버전(`모집안내_AI홈페이지클래스.html`)은 온라인 랜딩용으로 보존 — 종이/배포용은 라이트가 정본

## 결정사항 / 주의
- **정본 = 라이트 버전.** 다크 버전은 미사용(보존만). 편집은 `모집안내_AI홈페이지클래스_라이트.html` → 수정 후 반드시 `cp`로 `index.html` 동기화 후 커밋(둘이 같은 내용이어야 함).
- education 폴더는 dev-root(`C:\dev`)에서 `services/` gitignore 대상이라 **자체 독립 repo**(`.git` 있음). dev-root 커밋과 무관.
- 디자인 = 사용자 선호 밝은 종이(A4 sheet). 자간 음수·Pretendard·이모지 금지·SVG 체크 아이콘 규칙 준수 상태.
- 파비콘은 data URI 인라인 SVG(딥그린 사각+흰 체크). 별도 파일 없음.

## 다음 세션 권장 첫 프롬프트
`/resume`
