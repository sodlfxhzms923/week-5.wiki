# Troubleshooting

## 1. 문서 목적

본 문서는 week-5 프로젝트에서 발생할 수 있는 주요 문제와 해결 방법을 정리한 문서입니다.

GitHub Wiki, ADR, Actions 및 Discussions 사용 중 발생하는 오류를 빠르게 해결하는 것을 목표로 합니다.

## 2. Wiki 페이지가 표시되지 않는 경우

### 문제

GitHub 저장소에서 Wiki 메뉴가 보이지 않거나 페이지에 접근할 수 없습니다.

### 원인

- Wiki 기능이 비활성화되어 있습니다.
- 페이지가 아직 생성되지 않았습니다.
- 페이지 주소가 잘못되었습니다.

### 해결 방법

1. 저장소의 Settings로 이동합니다.
2. General의 Features 항목을 확인합니다.
3. Wikis 기능이 활성화되어 있는지 확인합니다.
4. Wiki 페이지 이름과 링크 주소를 확인합니다.

## 3. Wiki 문서 링크가 작동하지 않는 경우

### 문제

문서에 작성한 링크를 클릭하면 페이지를 찾을 수 없다고 표시됩니다.

### 해결 방법

1. 연결하려는 Wiki 페이지가 실제로 존재하는지 확인합니다.
2. 페이지 제목과 URL이 일치하는지 확인합니다.
3. 공백이 포함된 페이지 이름은 URL에서 하이픈으로 변환되는지 확인합니다.
4. 수정 후 링크가 정상적으로 이동하는지 테스트합니다.

## 4. ADR 파일이 보이지 않는 경우

### 문제

docs/adr 디렉터리 또는 ADR 템플릿을 찾을 수 없습니다.

### 원인

- 디렉터리가 생성되지 않았습니다.
- 작업한 브랜치가 main에 병합되지 않았습니다.
- 파일 경로가 잘못되었습니다.

### 해결 방법

1. 저장소의 Code 탭으로 이동합니다.
2. 현재 브랜치를 확인합니다.
3. docs/adr 경로가 존재하는지 확인합니다.
4. 작업 브랜치에만 파일이 있다면 PR을 생성하고 병합합니다.

## 5. GitHub Actions가 실행되지 않는 경우

### 문제

워크플로우를 추가했지만 자동화가 실행되지 않습니다.

### 원인

- YAML 문법 오류
- 이벤트 트리거 설정 오류
- 저장소의 Actions 권한 설정 문제
- 워크플로우 파일 경로 오류

### 해결 방법

1. Actions 탭에서 실행 기록을 확인합니다.
2. 실패한 워크플로우의 로그를 확인합니다.
3. YAML 들여쓰기와 문법을 확인합니다.
4. on 항목에 올바른 이벤트가 설정되었는지 확인합니다.
5. 필요한 GITHUB_TOKEN 권한이 설정되었는지 확인합니다.

워크플로우 파일은 .github/workflows 디렉터리에 배치해야 합니다.

## 6. 자동 응답이 작성되지 않는 경우

### 문제

Issue를 생성했지만 자동 댓글이 등록되지 않습니다.

### 해결 방법

1. 자동 응답 워크플로우가 활성화되어 있는지 확인합니다.
2. issues.opened 이벤트가 지정되어 있는지 확인합니다.
3. Issues에 대한 쓰기 권한이 있는지 확인합니다.
4. Actions 실행 로그에서 오류를 확인합니다.

## 7. SLA 추적이 동작하지 않는 경우

### 문제

응답 기한이 지난 Issue에 알림이 표시되지 않습니다.

### 해결 방법

1. 예약 실행 설정을 확인합니다.
2. 시간 계산에 사용되는 기준 시간을 확인합니다.
3. Issue의 생성 및 마지막 응답 시간을 확인합니다.
4. GitHub Actions의 실행 기록을 확인합니다.

예약 실행은 지정된 시각보다 늦게 시작될 수 있으므로 일정 지연 가능성을 고려합니다.

## 8. Discussions 메뉴가 보이지 않는 경우

### 문제

저장소에서 Discussions 기능을 찾을 수 없습니다.

### 해결 방법

1. Settings로 이동합니다.
2. General의 Features 항목을 확인합니다.
3. Discussions 기능을 활성화합니다.
4. 저장소의 Discussions 탭이 나타나는지 확인합니다.

## 9. RFC 토론 작성 시 주의 사항

RFC에는 다음 내용을 포함하는 것이 좋습니다.

- 제안 배경
- 현재 문제점
- 제안하는 해결 방법
- 검토한 대안
- 예상 효과 및 단점
- 의견 수렴 결과
- 최종 결정 상태

논의 결과가 확정되면 ADR 문서에 기록할 수 있습니다.

## 10. 관련 Wiki 문서

- [[Getting Started](https://github.com/sodlfxhzms923/week-5/wiki/Getting-Started)](https://github.com/sodlfxhzms923/week-5/wiki/Getting-Started)
- [[Development Guide](https://github.com/sodlfxhzms923/week-5/wiki/Development-Guide)](https://github.com/sodlfxhzms923/week-5/wiki/Development-Guide)
- [[Wiki Home](https://github.com/sodlfxhzms923/week-5/wiki)](https://github.com/sodlfxhzms923/week-5/wiki)

문제를 해결한 후에는 필요한 경우 해당 해결 방법을 본 문서에 추가합니다.