# 개요

본 문서는 Git Flow 전략을 활용한 branch 규칙에 대한 설명이 포함되어 있습니다.

# 설명

<br>

<p align="center">
<img width="1037" height="447" alt="image" src="https://github.com/user-attachments/assets/9b05d860-270a-42a7-86df-036dbc1b559b" />
</p>

<br>

Git Flow는 대규모 협업 프로젝트에서 안정적인 배포와 효율적인 기능 개발을 지원하기 위한 branch 운영 전략입니다.

다음과 같은 branch를 기반으로 운영됩니다.

### master

- **목적**: 실제 배포 가능한 상태의 코드를 관리
- **특징**: 항상 안정적인 빌드가 가능한 상태여야 하며, 배포 이력은 태그(Tag)로 관리
- **반영 기준**: `release` branch에서 병합

### develop

- **목적**: 차기 배포를 위한 통합 개발 branch
- **특징**: 기능 개발이 완료된 branch(`feature`)를 병합하여 통합 테스트를 진행
- **반영 기준**: feature branch에서 병합, `release` branch로 분기

### feature

- **명명 규칙**: `feature/<feature-name>`
- **목적**: 새로운 기능이나 개선 사항을 독립적으로 개발
- **생성 기준**: `develop` branch에서 분기
- **종료 기준**: 개발 완료 후 `develop` branch로 병합

### release

- **명명 규칙**: `release/<version>`
- **목적**: 배포 준비 단계에서 사용
- **특징**: 버그 수정, 문서 보완, 최종 테스트 수행
- **생성 기준**: `develop` branch에서 분기
- **종료 기준**: `master` 및 `develop` branch에 병합 후 태그 생성

### hotfix

- **명명 규칙**: `hotfix/<version>`
- **목적**: 운영 중 긴급하게 수정해야 하는 버그 대응
- **생성 기준**: `master` branch에서 직접 분기
- **종료 기준**: `master` 및 `develop` branch에 병합 후 태그 생성

# 참조

### Vincent Driessen

- **[A Successful Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/)**