
# Monorepo에서 Husky 활용하기

작성자: 채종민

## Husky란

Husky는 Git hooks를 쉽게 관리할 수 있게 해주는 도구이다. Git hooks는 Git 작업 과정에서 특정 이벤트(commit, push 등)가 발생할 때 자동으로 실행되는 스크립트이다. Husky를 사용하면 이러한 hooks를 프로젝트의 package.json에서 설정하고 관리할 수 있어 팀 전체가 동일한 Git hooks 설정을 공유하기 쉬워진다.

주요 사용 사례로는 코드 커밋 전에 린트 검사, 타입 체크, 테스트 실행 등이 있으며, 이를 통해 코드 품질을 유지하고 문제가 있는 코드가 저장소에 들어가는 것을 방지할 수 있다.

```bash
pnpm add --save-dev husky
pnpm exec husky init
```

## Lint-staged란

Lint-staged는 Git의 staged 상태에 있는 파일들에 대해서만 린터(ESLint, Prettier 등)를 실행하는 도구이다. 모든 파일이 아닌 커밋하려는 파일만 검사하므로 대규모 프로젝트에서도 빠른 린팅이 가능하다.

Lint-staged는 주로 Husky의 pre-commit hook과 함께 사용되어, 커밋하기 전에 staged 상태의 파일만 린트 검사를 하고 필요시 자동으로 수정한다.

```bash
pnpm add --save-dev lint-staged
```

## Monorepo에서 각각의 프로젝트에서 Lint-staged 적용하는 법

Monorepo에서 각 패키지마다 별도의 lint-staged 설정을 적용하는 방법은 크게 두 가지가 있다:

### 1. 루트 레벨에서 경로 패턴 사용

루트의 package.json에서 glob 패턴을 사용하여 각 프로젝트 디렉토리의 파일에 다른 규칙을 적용할 수 있다:

루트 package.json
```json
{
  "lint-staged": {
    "apps/web/**/*.{js,ts,tsx}": ["eslint --fix", "prettier --write"],
    "apps/mobile/**/*.{js,ts,tsx}": ["eslint --fix --config apps/mobile/.eslintrc"],
    "packages/**/*.{js,ts}": ["eslint --fix", "prettier --write"]
  }
}
```

### 2. 패키지별 독립 설정 파일 사용 (권장)

Monorepo 루트 레벨에 lint-staged를 설치하고, 각 패키지 디렉토리에 별도의 설정 파일을 추가하는 방법이다. 이 방식은 다음과 같은 이점이 있다:

- lint-staged는 항상 staged 파일과 가장 가까운 설정 파일을 사용한다
- 각 패키지에 독립적인 설정을 적용할 수 있다
- 설정이 다른 패키지로 "유출"되는 것을 방지한다

예를 들어, `packages/frontend/.lintstagedrc.json`과 `packages/backend/.lintstagedrc.json` 파일이 있는 monorepo에서 `packages/frontend/` 내부의 staged 파일(.lintstagedrc.json)은 오직 frontend 설정만 적용되고, backend 설정은 적용되지 않는다.

주의사항: lint-staged는 각 staged 파일과 가장 가까운 설정을 발견하는데, 해당 설정에 일치하는 glob 패턴이 없더라도 그 설정을 사용한다. 모든 lint-staged 설정 파일은 서로 독립되고 분리된 것으로 간주해야 한다.

## 내 프로젝트에서의 예시

현재 프로젝트에서는 패키지별 독립 설정 파일 방식을 이미 적용하고 있다:

1. **Husky 설정**:
   - pre-commit hook에서 `pnpm lint-staged`를 실행하도록 설정했다.
   - 이를 통해 커밋 전에 staged 파일들에 대해 자동으로 린트 검사를 수행한다.

2. **패키지별 Lint-staged 설정**:
   - `apps/web/.lintstagedrc.json` 파일을 추가.
   - web에만 있는 tailwind 린트 설정을 적용

apps/web/.lintstagedrc.json
   ```json
   {
     "*.{js,json,css,ts,tsx,md,mdx}": "prettier --write",
     "!(pnpm-lock).{yml,yaml}": "prettier --write",
     "*.{js,ts,tsx}": "eslint --fix"
   }
   ```
   - 이 설정은 web 패키지 내에서만 적용되며, 다른 패키지에는 영향을 주지 않는다.
   - JavaScript, TypeScript, React 파일에는 ESLint와 Prettier를 적용한다.
   - YAML 파일에는 pnpm-lock.yaml을 제외하고 Prettier 포맷팅을 적용한다.

3. **설정의 이점**:
   - 각 패키지는 독립적인 lint-staged 설정을 가지므로, 패키지별로 다른 린트 규칙을 적용할 수 있다.
   - 예를 들어, web 패키지와 mobile 패키지가 서로 다른 ESLint 설정을 사용해야 할 경우에도 쉽게 대응할 수 있다.
   - 한 패키지의 설정 변경이 다른 패키지에 영향을 주지 않는다.

이러한 방식으로 Monorepo에서 Husky와 lint-staged를 활용하면 각 패키지의 특성에 맞는 코드 품질 관리가 가능하며, 프로젝트 전체의 일관성도 유지할 수 있다.
