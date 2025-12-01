# 개요

본 문서는 [Conventional Commits 1.0.0](https://www.conventionalcommits.org/) 사양을 기반으로 한 프로젝트의 **커밋 메시지 표준 규칙**을 정의합니다.

모든 커밋은 해당 규칙을 준수해야 하며, 이를 통해 **자동화 도구**(버전 관리, CHANGLOG 생성, 릴리즈 태깅 등)와의 호환성을 보장합니다.

# 설명

## 형식

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

- **`type`**: 변경의 유형
- **`scope`**: 변경 범위 (선택 사항, 소문자 사용 권장)
- **`description`**: 변경 요약 (72자 이내, 마침표 없이 작성)
- **`body`**: 변경 이유와 상세 설명 (선택 사항)
- **`footer`**: 이슈 참조 및 **Breaking Change** 명시 (선택 사항)

## 규칙

### Type

- **`Feature`**: 사용자에게 노출되는 새로운 기능 추가
- **`Fix`**: 사용자에게 노출되는 버그 수정
- **`Docs`**: 문서 관련 변경 (README, Wiki, 주석 등)
- **`Style`**: 코드 의미에 영향을 주지 않는 변경 (Formatting, 세미콜론(;) 등)
- **`Refector`**: 버그 수정이나 기능 추가가 아닌 코드 구조 개선
- **`Test`**: 테스트 코드 추가 또는 보완
- **`Build`**: 빌드 시스템 또는 외부 의존성 변경 (예: Gradle, npm, Unity Addressables 등)
- **`CI/CD`**: CI/CD 환경 및 설정 변경
- **`Chore`**: 기타 유지보수 작업 (코드 변경 없음)
- **`Revert`**: 이전 커밋 되돌리기

### Breaking Change

호환성을 깨뜨리는 변경 사항은 반드시 `BREAKING CHANGE` 키워드를 `footer` 또는 `body`에 명시해야 한다.

```
BREAKING CHANGE: <description>
```

### Footer

- 관련 이슈 또는 참조를 기재
- `Closes #123`, `Fixes #45`, `Refs #67`와 같은 키워드 사용

```
Fix(payment): correct rounding error on currency conversion

Closes #432
```

## 예시

```
Feature(user): add profile image upload API

- implement file upload endpoint
- validate image size and format
- update database schema for profile image

Closes #101
```

```
Fix(ui): correct navbar alignment on mobile devices

- adjust CSS flex properties
- tested on Chrome, Safari, and Firefox

Refs #202
```

```
Refactor(auth): simplify token validation logic

BREAKING CHANGE: legacy token parser has been removed
```

# 금지 사항

- 모호한 메시지 (update code, fix bug, work done 등) 작성 금지
- 여러 가지 변경 사항을 하나의 커밋에 혼합 금지 (원자적 커밋 원칙 준수)
- `description` 끝에 마침표(.) 사용 금지
- `type`은 위의 목록에 작성되어 있는 형식, `scope`는 반드시 소문자로 작성

# 참조

### Netlify

- **[Conventional Commits 1.0.0](https://www.conventionalcommits.org/)**