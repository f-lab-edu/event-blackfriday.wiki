# 목차
1. [[Git Flow: 현재 사용 중인 전략](https://claude.ai/chat/82d2cf47-9dae-4858-93c2-3fd04d1c6582#1-git-flow-%ED%98%84%EC%9E%AC-%EC%82%AC%EC%9A%A9-%EC%A4%91%EC%9D%B8-%EC%A0%84%EB%9E%B5)](#1-git-flow-현재-사용-중인-전략)
2. [[GitHub Flow: 대안적 전략](https://claude.ai/chat/82d2cf47-9dae-4858-93c2-3fd04d1c6582#2-github-flow-%EB%8C%80%EC%95%88%EC%A0%81-%EC%A0%84%EB%9E%B5)](#2-github-flow-대안적-전략)
3. [[결론 및 제안](https://claude.ai/chat/82d2cf47-9dae-4858-93c2-3fd04d1c6582#3-%EA%B2%B0%EB%A1%A0-%EB%B0%8F-%EC%A0%9C%EC%95%88)](#3-결론-및-제안)

## 1. Git Flow: 현재 사용 중인 전략

> **브랜치 구조**: `feature` → `develop` → `main`  
> **배포 주기**: 대규모 기능이 모이거나 특정 마일스톤에 도달했을 때 `main`에 머지 후 배포

Git Flow는 복잡한 프로젝트에서 안정적인 배포를 위해 여러 브랜치를 활용하는 전략입니다. 주요 브랜치는 `main`, `develop`, `feature`, `release`, `hotfix` 등이 있으며, 현재 프로젝트에서는 다음과 같은 흐름으로 관리하고 있습니다.

```mermaid
graph LR;
    subgraph Git_Flow
        feature1["Feature Branch 1"] --> PR1["PR Review"] --> develop["Develop Branch"];
        feature2["Feature Branch 2"] --> PR2["PR Review"] --> develop;
        develop --> note1["통합 & 테스트 후 main에 머지"];
        note1 --> main["Main Branch"];
        main --> production["Production 서버"];
    end
```

### 장점

- **기능 통합과 안정성**: develop 브랜치에서 여러 feature를 미리 통합하여 충돌이나 버그를 사전에 발견하고 해결할 수 있습니다.
- **대규모 기능 단위 배포**: 여러 기능을 한 번에 main으로 머지해 배포하므로, 주요 버전이나 릴리즈 노트 단위로 관리하기 용이합니다.

### 단점

- **브랜치 구조가 복잡**: feature, develop, main 외에도 release, hotfix 등을 추가로 사용할 경우 관리가 어려워질 수 있습니다.
- **dev 환경 부재**: 별도의 Dev/Staging 환경이 없을 경우, develop 브랜치에서의 테스트가 제한적입니다.

## 2. GitHub Flow: 대안적 전략

> **브랜치 구조**: `feature` → `main`  
> **배포 주기**: 기능이 완성될 때마다 main에 머지하고, CI/CD를 통해 자동 배포

GitHub Flow는 단순하고 유연한 브랜칭 모델로, **지속적인 배포(CI/CD)**와 빠른 피드백을 지향합니다. 주로 웹 애플리케이션이나 빠른 배포 사이클이 필요한 프로젝트에 적합하며, 구조는 다음과 같습니다.

```mermaid
graph LR;
    subgraph GitHub_Flow["GitHub Flow"]
        feature1["Feature Branch 1"] --> PR1["PR Review"] --> main["Main Branch"];
        feature2["Feature Branch 2"] --> PR2["PR Review"] --> main;
        main --> production["Production 서버"];
    end
```

### 장점

- **단순한 브랜치 구조**: main과 feature 브랜치만 사용하므로 관리가 용이하고, 소규모·개인 프로젝트에서도 빠르게 적용할 수 있습니다.
- **빠른 배포 & 지속적 통합**: 작은 단위의 변경 사항을 자주 병합해, main이 항상 최신 상태를 유지합니다. CI/CD 파이프라인 연동 시, PR 머지 후 자동 배포가 가능해집니다.

### 단점

- **배포 빈도 증가**: 기능이 자주 배포되는 만큼, 테스트 프로세스가 미흡하면 불안정성이 커질 수 있습니다.
- **버전 관리 어려움**: 큰 기능 단위로 구분하기보다는 작은 단위로 계속 머지하므로, 특정 기능만 롤백하거나 버전을 구분하기가 까다로울 수 있습니다.

## 3. 결론 및 제안

### 개인(소규모) 프로젝트

- GitHub Flow를 도입하여 빠른 피드백과 자동 배포(CI/CD)에 집중하는 것이 효율적입니다.
- 백엔드 서버에서 잦은 수정이 예상된다면, 작은 단위로 머지 → 자동 배포 → 실 서버 확인 프로세스를 구축하기 쉽습니다.

### 대규모 프로젝트, 별도 QA 환경 필요 시

- Git Flow를 사용하면 안정성과 기능 통합 테스트에 유리합니다.
- develop 브랜치에서 충분한 테스트를 진행한 뒤, 안정화된 버전을 main으로 배포할 수 있습니다.