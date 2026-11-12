# Development Guide

## 1. 문서 목적

본 문서는 week-5 프로젝트의 개발 및 협업 규칙을 정리한 문서입니다.

프로젝트의 일관성을 유지하고, GitHub의 다양한 협업 기능을 효율적으로 활용하기 위한 기준을 제공합니다.

## 2. 프로젝트 구조

프로젝트는 다음과 같은 디렉터리 구조를 목표로 합니다.

```text
week-5/
├── README.md
├── docs/
│   └── adr/
│       ├── README.md
│       ├── ADR_TEMPLATE.md
│       └── 0001-use-github-wiki.md
└── .github/
    └── workflows/
        ├── auto-response.yml
        ├── sla-tracking.yml
        └── weekly-summary.yml
```

위 구조 중 ADR 및 워크플로우 파일은 이후 작업 단계에서 추가할 예정입니다.

## 3. 브랜치 관리 규칙

- `main`: 기본 브랜치로 안정적인 작업 결과를 관리합니다.
- `feature/*`: 새로운 기능이나 자동화 구성을 개발합니다.
- `docs/*`: Wiki 이외의 저장소 문서를 추가하거나 수정합니다.
- `fix/*`: 오류를 수정합니다.

가능하면 새로운 작업은 별도의 브랜치에서 진행한 후 Pull Request를 통해 병합합니다.

## 4. 커밋 메시지 규칙

Conventional Commits 형식을 사용합니다.

형식: `type: description`

주요 커밋 유형:

- `feat`: 기능 추가
- `fix`: 오류 수정
- `docs`: 문서 수정
- `chore`: 설정 변경
- `ci`: GitHub Actions 관련 변경

예시:

- `docs: add ADR template`
- `ci: add weekly summary workflow`
- `fix: correct workflow configuration`

## 5. ADR 작성 규칙

기술적인 의사결정은 `docs/adr/` 디렉터리에 기록합니다.

각 ADR에는 다음 항목을 포함합니다.

1. 제목 및 상태
2. 기술 결정의 배경
3. 검토한 대안
4. 최종 결정
5. 결정 이유
6. 예상되는 영향

ADR의 상태는 Proposed, Accepted, Superseded 등으로 구분합니다.

## 6. GitHub Actions 관리

프로젝트에서는 다음 세 가지 자동화 워크플로우를 설계합니다.

### 자동 응답

새로운 Issue가 생성되면 안내 댓글을 작성하는 기능입니다.

### SLA 추적

Issue 생성 후 일정 시간 동안 응답이 없을 경우 확인이 필요함을 표시하는 기능입니다.

### 주간 요약

일주일 동안 생성되거나 처리된 Issue 및 PR 현황을 요약하는 기능입니다.

자동화 워크플로우는 테스트 후 사용하도록 합니다.

## 7. GitHub Discussions 활용

Discussions는 프로젝트에 대한 질문과 개선 사항을 논의하는 공간입니다.

주요 카테고리:

- Announcements: 프로젝트 공지
- Q&A: 질문 및 답변
- Ideas: 개선 아이디어
- RFC: 기술 변경 제안 및 검토

중요한 기술 변경은 RFC 토론을 거쳐 ADR에 기록할 수 있습니다.

## 8. 관련 Wiki 문서

- [[Getting Started](https://github.com/sodlfxhzms923/week-5/wiki/Getting-Started)](https://github.com/sodlfxhzms923/week-5/wiki/Getting-Started)
- [[Troubleshooting](https://github.com/sodlfxhzms923/week-5/wiki/Troubleshooting)](https://github.com/sodlfxhzms923/week-5/wiki/Troubleshooting)
- [[Wiki Home](https://github.com/sodlfxhzms923/week-5/wiki)](https://github.com/sodlfxhzms923/week-5/wiki)

프로젝트를 처음 사용하는 경우 Getting Started를 확인하고, 문제가 발생하면 Troubleshooting 문서를 참고합니다.