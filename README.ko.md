# DevOrch

**작업에 맞는 개발 스킬을, 필요한 순간에.**

DevOrch는 개발 작업의 성격에 따라 실행 방식을 조율하는 ChatGPT·Codex용 Agent Skill입니다. 간단한 버그 수정부터 복잡한 외부 연동까지 Superpowers, Context7, 기존 프로젝트 도구를 필요한 만큼 조합합니다.

[English](README.md) · [변경 이력](CHANGELOG.md) · [MIT 라이선스](LICENSE)

## 왜 DevOrch인가?

Superpowers는 디버깅과 테스트 주도 개발 등의 개발 방법론을 제공하고, Context7은 외부 라이브러리와 API에 관한 기술 문서를 제공합니다. DevOrch는 **어떤 스킬과 도구를 언제 사용하고, 어떤 조건에서 작업을 완료할지** 판단하도록 돕습니다.

- 문제에 맞춰 스킬과 도구를 선택합니다.
- 프로젝트의 요구사항과 완료 조건을 따릅니다.
- 기존 테스트, 개발 도구, 실행 워크플로를 재사용합니다.
- 설치된 의존성 버전에 맞는 기술 문서를 확인합니다.
- 유효한 검증 증거를 재사용하고 남은 필수 검증을 수행합니다.

## 작동 방식

```mermaid
flowchart TD
    A[개발 요청] --> B[프로젝트와 완료 조건 확인]
    B --> C[관련 스킬 및 도구 선정]
    C --> D[원인 분석 또는 구현]
    D --> E[결과 검증]
    E --> F{완료 조건 충족?}
    F -->|충족| G[완료 보고]
    F -->|추가 작업 승인 범위 내| C
    F -->|근거 또는 권한 부족| H[차단 사유 보고]
```

### 작업별 동적 스킬 조합

| 개발 상황 | 스킬 및 도구 조합 예시 |
| --- | --- |
| 간단한 코드 수정 | TDD + 기존 테스트 러너 |
| 원인 불명의 오류 | Systematic Debugging |
| 라이브러리 연동 오류 | Systematic Debugging + 버전별 Context7 + TDD |
| 신규 기능 설계 | Brainstorming + Writing Plans |
| 기존 QA 결과 평가 | Verification Before Completion + 기존 QA 기록 |

위 조합은 예시입니다. DevOrch는 작업 진행 상황에 따라 스킬과 도구를 조정하고 프로젝트의 필수 검증 조건을 따릅니다.

## 설치 방법

### Codex

DevOrch 저장소를 복제합니다.

```bash
git clone --depth 1 https://github.com/hiiisiii/DevOrch.git
```

대상 프로젝트의 루트에서 `dev` 스킬을 설치합니다. `SOURCE`는 실제 복제한 디렉터리 경로로 지정합니다.

```bash
SOURCE=/path/to/DevOrch
mkdir -p .agents/skills
if [ ! -e .agents/skills/dev ] && [ ! -L .agents/skills/dev ]; then
  cp -R "$SOURCE/skills/dev" .agents/skills/
else
  printf '%s\n' 'A dev skill already exists. Review it before updating.' >&2
fi
```

해당 프로젝트에서 새 Codex 세션을 열고 `$dev`를 호출합니다.

### ChatGPT

스킬 생성 기능을 지원하는 계정에서 다음 순서로 등록합니다.

1. **플러그인 → 스킬 → 만들기**를 엽니다.
2. **채팅으로 만들기**를 선택하고 [SKILL.md](skills/dev/SKILL.md)와 [decision-rules.md](skills/dev/references/decision-rules.md)를 제공합니다. 두 파일의 내용과 `references/` 디렉터리 구조를 유지하여 `dev` 스킬로 등록하도록 요청합니다.
3. 스킬을 검토하고 설치한 뒤 채팅에서 `dev` 스킬을 사용하도록 요청합니다.

DevOrch를 플러그인으로 등록한 경우에는 `@devorch`를 선택합니다.

지원되는 등록 방법은 [ChatGPT 스킬 공식 안내](https://help.openai.com/ko-kr/articles/20001066-skills-in-chatgpt)를 참고하세요.

## 사용 예시

Codex에서는 요청 앞에 `$dev`를 붙이고, ChatGPT에서는 등록한 스킬을 활용합니다.

- **버그 수정:** 이 회귀 오류의 원인을 분석하고 기존 테스트를 활용해 최소한으로 수정해줘.
- **외부 연동:** 설치된 라이브러리 버전의 API 시그니처를 확인하고 연동 오류를 해결해줘.
- **기능 개발:** 기존 아키텍처와 완료 조건을 지키면서 기능을 구현해줘.
- **QA:** 현재 커밋의 QA 증거가 완료 조건을 충족하는지 확인해줘.
- **작업 재개:** 현행 프로젝트 지침을 확인하고 다음 필수 작업부터 진행해줘.

## 사용 조건

Agent Skills를 지원하는 환경이 필요합니다. Superpowers와 Context7은 선택적 연동 도구이므로 필요한 경우 별도로 설치합니다. DevOrch는 현재 환경에서 사용 가능한 개발 도구를 활용합니다.

## 라이선스

[MIT](LICENSE)
