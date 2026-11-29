# DevOrch

**AI 코딩 어시스턴트를 위한 적응형 개발 워크플로.**

DevOrch는 작업에 적합한 개발 스킬과 도구를 선택하는 경량 Agent Skill입니다. ChatGPT와 Codex에서 활용할 수 있으며, Superpowers와 Context7 등 기존 도구를 필요한 경우에만 조합합니다. 고정된 도구 구성이나 별도의 에이전트 실행기가 필요하지 않습니다.

[English](README.md) · [MIT 라이선스](LICENSE) · [변경 이력](CHANGELOG.md)

버전: `0.1.0-alpha.3`

## 주요 기능

- **동적 스킬 선정:** 작업에 따라 설계, 디버깅, TDD, 완료 검증에 필요한 스킬을 선택합니다.
- **버전 기반 기술 조사:** 외부 API나 라이브러리 명세가 불확실하면 설치 버전에 맞는 Context7 자료를 활용합니다.
- **프로젝트 중심 실행:** 기존 프로젝트 지침, 완료 조건, 승인 범위를 우선합니다.
- **최소 변경:** 불필요한 인프라를 추가하지 않고 기존 도구, 테스트, 실행 워크플로를 재사용합니다.
- **근거 기반 완료 판단:** 유효한 QA 증거를 재사용하고 아직 필요한 검증만 수행합니다.

## 작동 방식

```mermaid
flowchart TD
    A[개발 요청] --> B[프로젝트 요구사항 확인]
    B --> C[필요한 스킬과 도구 선정]
    C --> D[기존 실행 경로 활용]
    D --> E[완료 조건 검증]
    E --> F[결과 또는 차단 사유 보고]
```

Superpowers는 개발 방법론을 제공하고, Context7은 필요한 경우 버전별 기술 자료를 제공합니다. DevOrch는 작업에 맞게 활용을 조율하며 두 도구가 없더라도 기존 도구를 사용할 수 있습니다.

## Codex 설치

저장소를 복제합니다.

```bash
git clone https://github.com/hiiisiii/DevOrch.git
```

대상 프로젝트 루트에서 스킬을 복사합니다. SOURCE는 실제 복제 경로로 바꿉니다.

```bash
SOURCE=/path/to/DevOrch
mkdir -p .agents/skills
if [ ! -e .agents/skills/dev ] && [ ! -L .agents/skills/dev ]; then
  cp -R "$SOURCE/skills/dev" .agents/skills/
else
  printf '%s\n' 'A dev skill already exists. Inspect it before replacing.' >&2
fi
```

해당 프로젝트에서 새 Codex 세션을 시작하고 `$dev`를 호출합니다.

## ChatGPT 사용

계정 또는 워크스페이스에서 지원하는 스킬·플러그인 생성 기능을 통해 스킬을 가져옵니다. 스킬 원본은 [skills/dev](skills/dev/)에 있습니다. DevOrch가 등록되어 사용 가능한 환경에서는 `@devorch`를 선택합니다.

이 GitHub 저장소는 ChatGPT 마켓플레이스 등록 페이지가 아닙니다.

## 사용 예시

| 작업 | 요청 예시 |
| --- | --- |
| 오류 수정 | 실패 원인을 분석하고 필요한 최소 수정만 진행해줘. |
| 외부 연동 | 설치된 라이브러리 버전의 API를 확인한 후 연동 오류를 수정해줘. |
| 기능 개발 | 기존 아키텍처와 완료 조건을 준수해 기능을 구현해줘. |
| QA | 현재 커밋의 기존 QA 증거가 완료 조건을 충족하는지 확인해줘. |
| 작업 재개 | 현행 프로젝트 지침을 확인하고 다음 필수 작업부터 진행해줘. |

Codex에서는 요청 앞에 `$dev`를 붙이고, ChatGPT에서는 등록된 `@devorch`를 선택해 사용합니다.

## 사용 조건

- Agent Skills 또는 이에 준하는 스킬 등록을 지원하는 환경이 필요합니다.
- Superpowers와 Context7은 선택적 연동 도구이며 패키지에 포함되지 않습니다. 사용 가능하고 필요한 경우에 활용합니다.
- DevOrch는 실행 엔진이 아닌 스킬 지침입니다. 기존 실행 도구를 활용하며 추가 권한을 부여하지 않습니다.

## 라이선스

[MIT](LICENSE)
