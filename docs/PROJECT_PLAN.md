# 기술블로그 개발 계획 v0.1

작성일: 2026-11-30  
상태: 기획 초안 — 구현 및 기술 실험 미실행

## 1. 목표 및 확정 범위
개발·공부 내용을 문서로 축적하고 AI가 중복 없이 정리하여 사용자 본인의 문체로 하루 한 편 발행하는 정적 기술블로그를 구축한다.
사용자 확정: 정적 웹사이트와 자동화·운영 체계를 최우선으로 완성한다. 지식 관리, AI 포스팅 알고리즘, 콘텐츠 품질 관리는 이후 재검토한다. 후순위 연결을 위한 데이터 규격과 경계만 미리 준비한다.
AI 없이도 사람이 작성한 글을 등록·검토·예약·발행할 수 있어야 한다. 게시할 만한 글이 없으면 억지로 생성하지 않는다(권장 정책).

## 2. 목표 지도
```mermaid
flowchart TD
 P0[기획 및 기술 검증] --> W[정적 웹사이트 P1~P2]
 P0 --> C[공통 게시글 규격]
 C --> W
 C --> O[운영 자동화 P3~P4]
 W --> V[실제 배포·운영 검증 P5]
 O --> V
 V --> G{1차 완료 판정}
 G -->|통과| R[후순위 요구사항 재검토 P6]
 R --> K[지식 관리 P7 잠정]
 K --> A[AI 포스팅 P8 잠정]
 A --> Q[품질 관리 P9 잠정]
 Q --> I[통합 P10 잠정]
```

## 3. 기술 후보 (미확정)
Astro + TypeScript + Markdown/Content Collections, CSS 또는 Tailwind, Shiki, Pagefind, GitHub Actions, Cloudflare Pages Direct Upload, Vitest/Playwright/Lighthouse.
Hugo 및 Next.js 정적 export, GitHub Pages도 비교한다. 한국어 검색, 수식, Mermaid, 배포·스케줄·무료 한도를 실제 확인 후 확정한다. 별도 상시 백엔드와 DB는 초기 범위에서 제외한다.
현재 저장소는 공개 상태이므로 미발행 글, 원본 지식, 내부 운영 정보는 이 저장소에 저장하지 않는다. 비공개 운영 저장소 또는 별도 비공개 저장 경계를 P0에서 결정한다. 공개 범위를 임의 변경하지 않는다.

## 4. 정적 웹사이트 요구사항 초안
| ID | 기능 |
|---|---|
| WEB-01~03 | 메인, 최신순 목록/페이지네이션, Markdown 상세 |
| WEB-04~06 | 카테고리, 태그, 제목·본문·태그 검색 |
| WEB-07~11 | 코드 강조/복사, 자동 목차, 이미지 최적화, LaTeX, Mermaid |
| WEB-12~15 | 다크모드, 반응형, 태그 기반 관련 글, 이전/다음 글 |
| WEB-16~19 | 생성·발행·수정일 구분, SEO/canonical/OG, sitemap, RSS |
| WEB-20~22 | 접근성, 프로젝트 소개, 404 |
페이지 후보: /, /posts/, /posts/:slug/, /categories/, /tags/, /search/, /about/, /projects/, /archive/, /404.html, /rss.xml, /sitemap.xml.
디자인은 기획 인터뷰로 확정한다. 회원가입, 방문자 로그인, 자체 댓글 서버, 관리자 웹 UI, 실시간 DB, AI 챗봇, AI 추천, 번역, 광고는 초기 제외.

## 5. 자동화 및 운영
| ID | 기능 |
|---|---|
| OPS-01~05 | Markdown 등록, 스키마, ID, slug, 동일 본문 해시 검사 |
| OPS-06~09 | 승인, 대기열, 예약 및 수동 발행 |
| OPS-10~12 | 빌드, 배포, 실제 URL 및 게시글 버전 확인 |
| OPS-13~16 | 재시도, 중복 실행 방지, 이력, 운영 알림 |
| OPS-17~20 | 정지/재개, 수정, 철회, 롤백 |
| OPS-21~25 | 백업/복원, 비용, 상태 조회, 비밀 검사, 초안 격리 |

상태: DRAFT → REVIEW → APPROVED → QUEUED → PUBLISHING → PUBLISHED. 실패는 FAILED, 공개 철회는 WITHDRAWN. 승인 해시는 본문과 발행에 영향을 주는 메타데이터 및 자산을 포함하는 불변 버전에 결합한다. 변경 시 재승인.
잠정 정책: Asia/Seoul 오전 9시, 신규 글 하루 최대 한 편, 예약일 우선 및 FIFO, 승인 글만, 7~14편 대기 권장, 3편 미만 알림, 소진 시 건너뜀, 제한 재시도, 누락일 자동 보충 없음, 수정은 신규 발행 수량 제외.
정확한 발행 시각·수동 예외·알림 채널·비용 한도는 인터뷰에서 결정한다.

### 발행 처리
1. 공통 실행 잠금 및 일자별 발행 슬롯 확인. 미완료 작업이 있으면 동일 작업부터 복구.
2. 승인된 예약 대상 선택, ID/해시/승인/예약일 검증.
3. 배포 전 게시글 ID, 승인 해시, 한국 날짜, 실행 ID, 대상 커밋을 내구성 있는 비공개 원장에 기록.
4. 공개 대상만 빌드하고 테스트한 dist를 명시적으로 배포.
5. 실제 운영 URL에서 ID 및 버전 확인 후 완료 기록.
6. 실패 시 이전 운영 버전 보존 또는 안전한 복구; 배포 후 원장 기록 실패 시 실제 배포 버전과 대조하여 동일 작업 재개.
예약 및 수동 발행, 운영 배포는 동일 잠금 경계를 사용한다. GitHub Actions 예약 지연·누락, 토큰에 의한 후속 워크플로 미실행, 원장 저장 경쟁을 P0에서 검증한다. CI, preview, publish, deploy, health check, recovery는 목적별 분리하되 공통 로직 재사용.
철회 시 페이지·검색·RSS·사이트맵에서 제외한다. 이미 외부에 복제된 콘텐츠 제거는 보장할 수 없다.

## 6. 후순위 연결 계약
공개 Markdown front matter 예시:
```yaml
schemaVersion: 1
id: post-000001
slug: example-post
title: 예시 게시글
description: 요약
category: python
tags: [Python]
createdAt: "2026-11-30T12:00:00+09:00"
publishedAt: null
updatedAt: null
```
발행 시 publishedAt 필수. ID 불변, slug 변경 정책 별도 정의. 비공개 운영 메타데이터: postId, status, authoringMethod, approval.contentHash/approvedAt, schedule.scheduledAt, provenance.sourceIds, generation.model/promptVersion/styleVersion. queued 상태에는 유효한 승인 필수. 스키마 단일 기준 및 버전 관리.
현재는 ID/slug/동일 본문 검사만 구현하고 의미 기반 중복, 임베딩, RAG, LLM, 문체 학습, 코드 실행 검증은 후순위로 둔다. 모의 AI Markdown도 동일 등록 인터페이스를 통과해야 한다.

## 7. 구조 초안
- docs/: 계획, 요구사항, 아키텍처, 기술검증, 운영, 목표·결정 기록
- src/components, layouts, pages, styles, content/posts: 공개 사이트 및 발행 콘텐츠
- schemas/: 공통 규격
- scripts/validate, publish, operations: 운영 코드
- tests/unit, integration, e2e: 검증
- .github/workflows/: CI/CD
- public/: 공개 자산만; dist/: 배포 산출물
- editorial/drafts, queue, metadata, history: 비공개 운영 영역(공개 저장소 외부)
원본 지식도 비공개 영역에 분리한다. 공개 저장소 Git 이력이나 preview, 로그, artifact로 초안이 새지 않도록 검증한다.

## 8. 단계별 작업 및 완료 기준
| 단계 | 작업 | 완료 기준 |
|---|---|---|
| P0 | 기획 인터뷰, 요구사항, 디자인, 운영 정책, 아키텍처, 규격, 기술 실험, 저장소 규칙 | 확정/잠정 구분 및 실험 결과에 따른 선택 |
| P1 | Astro 초기화, 스키마, 공통 레이아웃, 메인/목록/상세, 분류, 반응형, 로컬 빌드 | Markdown 추가만으로 페이지 생성 |
| P2 | 검색, 코드, 수식, 다이어그램, 목차, 다크모드, 관련 글, 아카이브, 소개, SEO/RSS, 접근성, 성능 | PC·모바일 핵심 기능 정상 |
| P3 | 등록, 검증, 상태, 승인, 대기열, 수동 발행, 수정/철회, 이력 | 페이지 코드 수정 없이 글 생명주기 처리 |
| P4 | CI/CD, 예약, 잠금, 재시도, 배포 검증, 알림, 상태, 긴급 정지, 롤백, 백업 | 무인 발행과 실패 복구 |
| P5 | 운영 도메인/HTTPS, E2E, 연속 발행, 장애, 노출, 비용, 운영 매뉴얼 | G1 통과 |
| P6~P10 | 후순위 재검토 및 지식 관리/AI/품질/통합(잠정) | 1차 완료 후 별도 결정 |

### P0 기술 실험
SP-01 Astro Markdown 정적 빌드; SP-02 코드/LaTeX/Mermaid; SP-03 Pagefind 한국어 검색; SP-04 비공개 운영 원본과 공개 배포; SP-05 예약 및 수동 실행; SP-06 초안 격리; SP-07 실패 복구; SP-08 1,000편 빌드/검색; SP-09 무료 정책 및 예상 사용량. 전부 NOT_RUN.

## 9. 검증 기준
| ID | 검증 |
|---|---|
| TC-01~06 | 정상 등록, 필수값/날짜 오류 차단, ID/slug/본문 중복 차단 |
| TC-07~09 | 미승인 차단, 승인 후 변경 재승인, 미래 예약 미발행 |
| TC-10~13 | 하루 한 편, 중복 스케줄, 수동/예약 충돌, 대기열 소진 |
| TC-14~16 | 빌드 실패 기존 사이트 보존, 배포 실패 복구, 배포 직후 원장 실패 복구 |
| TC-17~20 | 수정 URL 유지, 철회, 초안 격리, 비밀 차단 |
| TC-21~23 | 모바일, 코드/수식/다이어그램, 한국어 검색 |
| TC-24~27 | 긴급 중단, 롤백, 백업 복원, 모의 AI 문서 연동 |
잠정 목표: 모바일 Lighthouse 90+, LCP 2.5초 이하(측정 환경 명시), 샘플 1,000편, 실제 7일 연속 예약 발행, 중복·미공개 노출 0건. 모든 테스트 NOT_RUN.

## 10. G1 완료 관문 및 다음 작업
- [ ] 운영 URL과 PC/모바일, 검색·분류·본문·코드·수식·다이어그램·RSS·SEO 정상
- [ ] 등록·승인·일일 발행·중복 방지·재시도·알림·수정·철회·롤백·백업 복구 검증
- [ ] 실제 7일 연속 예약 발행 확인
- [ ] 공통 규격, 비공개 격리, 발행 이력, 원본 연결 ID, 모의 AI 연동 검증
- [ ] 개발 및 운영 문서 정리
다음 작업: 정적 웹사이트 기획 인터뷰 → 운영 기획 인터뷰 → 상세 요구사항 → 아키텍처 → 기술검증 → 구현.
후순위는 실제 작성 비용, 자료 출처, 분류 적합성, 반복 주제, 문체, 오류, 운영 개입, AI 비용을 검토하여 다시 계획한다.
문서 후보: REQUIREMENTS.md, ARCHITECTURE.md, TECHNICAL_VALIDATION.md, OPERATIONS.md, GOALS.md, DECISIONS.md, AGENTS.md. 필요한 시점에만 생성한다.
참고: [리서치 정리](RESEARCH.md).
