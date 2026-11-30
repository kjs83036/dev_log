# 기술블로그 리서치 정리 v0.1

작성일: 2026-11-30  
상태: 심층 리서치 요청 범위 및 대화에서 논의한 설계 정리 + 별도 공개 자료 보충 조사. Deep Research 최종 보고서 원문은 [DEEP_RESEARCH_ORIGINAL.md](DEEP_RESEARCH_ORIGINAL.md)에 별도로 보존했다. 이 문서는 보충 조사 및 설계 정리이며 원문을 대체하지 않는다.

## 1. 조사 목적
개인 개발·학습 기록을 원본 문서로 축적하고, AI가 사용자 문체로 정리하며, 내용 중복을 피하면서 하루 한 편 정적 기술블로그에 발행하는 운영 방식의 사례와 구현 방안을 조사한다. 사례는 정적 사이트, 개인 원본, AI 작성, 중복 방지, 개인 문체, 일일 자동 발행의 충족 여부를 분리해 판단한다.

## 2. 보충 사례 조사
2026-11-30 공개 검색 결과 및 운영자 설명 기준. 실제 배포 전체 이력, 자동화 코드 실행, 품질 및 중복 판정 성능은 독립 검증하지 않았다.
| 사례 | 확인 가능한 설명 | 미확인/차이 |
|---|---|---|
| [csMACnz — Vibe Coding up a Vibe Blogging Machine](https://blog.csmac.nz/post/vibe-coding-up-a-vibe-blogging-machine/) | 정적 블로그, 하루 한 편 AI 생성 실험, 처음에는 자신의 지식을 선별, GitHub Actions 및 Playwright 활용을 운영자가 설명 | 개인 문체 재현, 장기 중복 검출, 실제 일일 연속 발행은 미검증 |
| [Ken Ashe — Autonomous AI Blog](https://kenashe.vercel.app/building/autonomous-ai-blog/) | AI 뉴스 일일 분석 자동화, 임베딩 기반 관련 글 연결, 장애 경험을 운영자가 설명 | 개인 학습 원본 기반이 아님; 관련 글 연결과 중복 검출은 구별해야 함 |
| [ghost-blogger-repo](https://github.com/knowjoby/ghost-blogger-repo) | README 검색 결과상 공개 AI/ML 자료를 읽어 일일 글을 생성하는 GitHub 기반 에이전트 | 개인 자료 기반 아님; 실제 운영 이력 및 문체 충실도 미검증 |
| [blogBot](https://github.com/phani92/blogBot) | README 검색 결과상 Markdown 생성 및 GitHub Actions 일일 예약 실행 | AI 관점의 글이며 사용자 문체·개인 학습 원본·중복 방지 미확인 |
| [Simon Willison TIL](https://til.simonwillison.net/) / [AI writing policy](https://simonwillison.net/2026/Mar/1/ai-writing/) | 실제 개인 기술 학습 기록 및 운영자의 AI 글쓰기 원칙. 자신의 의견/1인칭 서술은 직접 작성한다는 정책 | 전면 AI 자동 발행 사례가 아님; 진실한 경험 서술 원칙 참고 |
| [Blog-writing-agent-application](https://github.com/adimantamu/Blog-writing-agent-application) | README 검색 결과상 로컬 모델, 선택적 웹 조사, 구성 및 Markdown 저장 | 운영 블로그나 자동 일일 발행 증거 부족 |
가장 가까운 부분 일치 사례는 csMACnz의 일일 실험이다. 이번 보충 검색만으로 모든 조건을 충족하는 사례를 확인하지 못했다. 국내 사례 조사 및 개별 저장소/발행 이력 검증은 추가 필요하다. 사례 부재를 단정하지 않는다.

## 3. 구현 방향
공개 사이트와 운영 자동화 먼저, 지식 관리·AI 생성·고급 품질 검증은 후속 단계로 분리한다. 작성 주체에 의존하지 않는 게시글 입력 계약을 유지한다.

```mermaid
flowchart TD
 R[비공개 원본 기록] --> K[지식 분류 및 검색: 후순위]
 K --> A[주제 선정·중복 검출·문체 적용: 후순위]
 A --> Q[사실·코드·출처 검증: 후순위]
 Q --> M[공통 Markdown 계약]
 H[직접 작성] --> M
 M --> V[형식 검증 및 사람 승인]
 V --> B[비공개 발행 대기열]
 B --> S[예약 실행·발행 원장]
 S --> D[검증된 정적 산출물 배포]
 D --> E[실제 접속 검증]
 E --> F[공개 기술블로그]
 E --> L[이력 및 복구]
 L --> K
```

## 4. 후보 기술 및 참고 자료
다음 링크는 공식 문서 또는 프로젝트 문서의 검토 출발점이다. Astro 콘텐츠 컬렉션은 이번 검색에서 확인했고, 나머지 정책·한도·호환성은 P0에서 다시 확인한다.
| 후보 | 장점 | 확인 과제 |
|---|---|---|
| [Astro](https://docs.astro.build/guides/content-collections/) | 빌드 시 콘텐츠 컬렉션 및 정적 페이지 생성, 구조화된 콘텐츠에 적합 | Markdown 스키마, 자산, 수식·Mermaid |
| [Hugo](https://gohugo.io/documentation/) | 단순 정적 블로그와 빌드 성능에 유리 | 별도 데이터 규격 검증 및 자동화 연결 |
| [Jekyll](https://jekyllrb.com/docs/) | Markdown/GitHub Pages 생태계 | 플러그인 및 빌드 환경 |
| [Next.js static export](https://nextjs.org/docs/app/guides/static-exports) | React 확장성 | 정적 제약과 콘텐츠 검증 부담 |
| [Pagefind](https://pagefind.app/) | 정적 검색 인덱스, 별도 검색 서버 불필요 | 한국어 토큰화 및 실제 검색 성능 |
| [Cloudflare Pages](https://developers.cloudflare.com/pages/) / [Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/) | 정적 CDN 및 검증한 산출물 직접 배포 후보 | 무료 한도, 권한, preview 노출, 롤백 |
| [GitHub Pages](https://docs.github.com/en/pages) | GitHub 기반 정적 호스팅 | 비공개 저장소 지원 플랜 및 노출 정책 |
| [GitHub Actions 이벤트](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) | 예약 및 수동 실행, CI/CD | 지연·누락·토큰 재트리거 제한, 잠금 및 비용 |
| [Google 검색 AI 콘텐츠 안내](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content) | 독자 가치와 품질 중심 운영 참고 | 자동 대량 콘텐츠, 출처 및 투명성 정책 재확인 |

초기 권장 후보: Astro, TypeScript, Markdown, GitHub Actions, Cloudflare Pages. 비용은 무료 우선 검토하되 실제 빌드·예약 실행·스토리지·알림 사용량 및 정책을 확인하기 전 무료 운영을 보장하지 않는다.

## 5. 후순위 설계 가설 (현재 구현하지 않음)
### 지식 관리
원본 파일을 변경하지 않고 원본 ID, 출처, 작성일, 변경 버전, 프로젝트, 공개 허용 여부를 기록한다. Markdown 정규화와 지식 단위 추출을 구분하고 출처 연결을 유지한다. 초기에는 파일 및 메타데이터 검색으로 시작하고 규모가 커지면 전문 검색/SQLite/벡터 인덱스를 비교한다.
### 중복 방지
ID·slug·정규화 본문 해시로 동일 글 차단(1차). 이후 제목·키워드·임베딩으로 후보를 검색하고 글의 핵심 주장/문제/해결책/버전 차이로 실질 중복 판단. 신규 발행, 기존 글 갱신, 관련 글 연결, 보류를 구분한다. 게시 완료 및 예약 대기 글 모두 비교한다. 임계값은 한국어 라벨링 데이터로 검증하고 오탐·미탐 및 신규 지식 누락을 측정한다.
### 문체
사용자가 직접 작성하거나 승인한 샘플만 기준으로 문장 길이, 종결어미, 설명 흐름, 코드·예시 활용, 금지 표현을 스타일 가이드로 정리한다. 프롬프트 및 샘플 기반으로 먼저 실험하고 필요할 때만 파인튜닝을 비교한다. 실제 경험하지 않은 내용을 1인칭으로 작성하지 않는다.
### 품질 관리
원본 근거, 기술 버전, 사실, 실행 가능한 코드, 저작권, 비밀정보 및 개인정보를 검토한다. 코드 실행은 격리 환경에서 검증한다. AI 평가만으로 정확성을 보장하지 않으며 위험한 글은 사람 검토를 요구한다. 글 작성과 검증의 책임을 분리한다. 승인 결과는 콘텐츠 버전에 결합한다.
### 자동화 전략
당일 생성과 발행을 분리하고 사전 승인 대기열을 둔다. 자동 초안 생성 + 사람 승인 방식으로 시작한 뒤 충분한 검증 데이터가 있으면 완전 자동 승인 가능성을 재검토한다. 예약 누락 및 실패 시 동일 작업을 복구하고 중복 발행을 방지한다. 비용 상한, 모델 오류, 일시 중단, 백업, 공개 철회 정책을 운영 계획에 포함한다.

## 6. 추가 조사 및 검증
- Deep Research 원문 보존 완료. 본 문서와 원문의 교차 확인은 후속 검토 대상으로 남긴다.
- 국내외 사례의 실제 사이트 게시 이력, 소스코드, 예약 실행 및 중복 판정 근거 확인.
- 무료 플랜/권한/검색 품질/스케줄 신뢰도 실험.
- 후순위는 1차 운영 데이터를 바탕으로 재설계하며 AI API, 모델, DB, 임계값은 미확정.
상세 일정 및 완료 기준: [개발 계획](PROJECT_PLAN.md).
