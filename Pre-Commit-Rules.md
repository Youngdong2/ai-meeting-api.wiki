# Pre Commit Rules

## 개요
커밋 전 자동 검사를 통해 코드 품질을 유지하고 배포 오류를 방지합니다.

## 3단계 검사 프로세스

### Stage 1: Lint-Staged (변경된 파일만)
| 파일 유형 | 검사 내용 |
|----------|----------|
| `*.py` | Ruff 린트 + 포맷팅 |
| `*.json`, `*.md`, `*.yml` | Prettier 포맷팅 |

### Stage 2: Type Check (전체 프로젝트)
```bash
mypy .
```
Python 타입 힌트 검사

### Stage 3: Test (전체 프로젝트)
```bash
pytest
```
테스트 실행 (선택적)

## 필요한 패키지
```bash
uv add --dev ruff mypy pre-commit pytest
```

## pre-commit 설정 파일 (`.pre-commit-config.yaml`)
```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.13.0
    hooks:
      - id: mypy
        additional_dependencies: [django-stubs, djangorestframework-stubs]
```

## 사용 방법

### 설치
```bash
pre-commit install
```

### 수동 실행
```bash
pre-commit run --all-files
```

### 커밋 시
커밋하면 자동으로 검사가 실행됩니다.
긴급 시 우회 (권장하지 않음):
```bash
git commit -m "message" --no-verify
```

## 오류 해결

| 오류 유형 | 해결 명령어 |
|----------|------------|
| Ruff 린트 오류 | `ruff check --fix .` |
| Ruff 포맷 오류 | `ruff format .` |
| Type 오류 | `mypy .` 실행 후 수정 |
| Test 실패 | `pytest -v` 실행 후 수정 |

## 주의사항
`--no-verify` 플래그 사용을 최대한 피해주세요. CI/CD에서 동일한 검사가 실행되어 배포가 실패할 수 있습니다.