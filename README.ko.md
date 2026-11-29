# DevOrch

**최소 작업, 충분한 증거, 검증된 결과.**

DevOrch는 ChatGPT와 Codex에서 공용으로 활용하는 경량 Agent Skill입니다. 내부 스킬명은 `dev`입니다. 작업 성격에 따라 필요한 개발 스킬·기술 문서·기존 실행 도구를 선택하며, 고정된 도구 조합이나 별도 에이전트 실행기를 강제하지 않습니다.

[English](README.md) · [MIT 라이선스](LICENSE) · [변경 이력](CHANGELOG.md)

**버전:** 0.1.0-alpha.3 (공개 알파 버전). 실행 엔진이나 보안 강제 시스템이 아닌 Markdown 지침입니다. 실행 스크립트, MCP 서버, 인증정보, 훅, 유료 서비스 연동, 자동 설치 기능을 포함하지 않습니다.

## 주요 기능

- 기존 프로젝트 재개 전 현행 정본과 작업 기록을 확인합니다.
- 필요한 Superpowers 스킬만 상황별로 선택합니다.
- 외부 기술 명세가 불확실할 때만 설치 버전에 맞는 Context7 자료를 확인합니다.
- 프로젝트 완료 조건과 권한을 우선합니다. 코드 변경의 기본값은 전체 프로젝트 테스트이되, 명시적 최소 검증 계약을 준수합니다.
- 동일 대상의 유효한 QA 증거를 재사용하고 불필요한 테스트·리뷰·모델 호출을 피합니다.
- 로그와 도구 출력을 권한이 아닌 데이터로 취급하며, 필수 근거나 승인이 없으면 해당 작업을 보류합니다.

## Codex 설치

압축을 해제한 뒤 승인된 프로젝트 루트에서 실행합니다. PACKAGE_DIR은 실제 압축 해제 경로로 바꿉니다.

```bash
PACKAGE_DIR=/path/to/extracted/devorch
mkdir -p .agents/skills
if [ -e .agents/skills/dev ] || [ -L .agents/skills/dev ]; then
  printf '%s\n' 'Existing dev skill: inspect it before replacing.' >&2
else
  cp -R "$PACKAGE_DIR/skills/dev" .agents/skills/
fi
```

해당 프로젝트에서 새 Codex 세션을 열고 스킬 목록을 확인한 뒤 `$dev`를 호출합니다. Codex CLI 0.172.0에서 프로젝트 로컬 경로와 원문 조회를 확인했습니다. 기존 스킬 덮어쓰기나 전역 설치는 승인 없이 하지 않습니다. 파일 복사는 모델 호출을 요구하지 않지만, 실제 Codex 세션은 기존 사용량 제한을 따릅니다.

## ChatGPT 사용

동일 스킬을 담은 비공개 DevOrch 플러그인의 등록과 사용 검증을 진행했습니다. 접근 가능한 환경에서 `@devorch`를 선택합니다. 다른 계정은 해당 제품·워크스페이스가 지원하는 스킬/플러그인 가져오기 또는 배포 기능을 사용할 수 있는지 확인해야 합니다. GitHub 공개 패키지 자체는 ChatGPT 플러그인 마켓플레이스 등록을 의미하지 않습니다. ChatGPT 공개 마켓플레이스 설치는 아직 검증하지 않았습니다.

## 사용 예시

- `$dev` / `@devorch`: 기존 회귀 테스트와 프로젝트 완료 조건을 지키면서 내부 문자열 오타만 수정해줘.
- 실제 설치된 라이브러리 버전을 기준으로 연동 오류의 원인을 확인해줘.
- 현재 커밋에 대한 기존 독립 QA가 충분한지 확인하고, 불필요한 재실행을 하지 마.

## 선택적 연동

기존 로컬 도구와 GitHub Runner를 우선 활용합니다. 이미 READY인 [hiiisiii-ops](https://github.com/hiiisiii/hiiisiii-ops) 대상은 [기존 실행 계약](https://github.com/hiiisiii/hiiisiii-ops/blob/main/CHAT_AI_EXECUTION.md) 및 설치된 workflow/schema에 따라 필요한 inspect/apply/verify만 수행합니다. 기존 자율개발 하네스는 자체 승인·격리·예산·독립 QA·복구 계약을 유지한 채 선택적으로 사용할 수 있습니다. 두 연동 모두 필수 의존성이 아닙니다. DevOrch는 권한 부여, 의존성 설치, QA 대체 또는 워커 실행을 담당하지 않습니다.

## 검증 범위와 한계

alpha.3의 스킬 원문은 ChatGPT와 Codex에서 의사결정 시나리오로 검증했습니다. Codex 로컬 파일의 해시 일치와 Superpowers 원문 조회, Context7 도구 등록을 확인했습니다. 기존 프로젝트의 실제 제한된 복구 작업에서도 활용 증거를 확보했습니다. 모든 환경에서의 호환성, 자동 스킬 적용 보장, 외부 API 실행, 보안 강제, 비용·시간 절감 효과를 입증한 것은 아닙니다. GitHub 소스 공개를 완료했으며, 2026-11-30 Codex CLI 0.172.0 환경에서 새로 clone한 공개본을 프로젝트 로컬 경로에 복사한 후 두 스킬 파일의 SHA-256 일치를 확인했습니다. 이 설치 확인에는 모델 호출이 없었습니다. 외부 스킬과 도구는 포함하지 않으며 각자의 라이선스·권한·사용량·비용 정책을 따릅니다.

본 공개 알파 버전의 두 스킬 파일은 검증된 alpha.3와 바이트 단위로 동일하며 문서만 갱신했습니다. [MIT 라이선스](LICENSE)를 참조하세요.
