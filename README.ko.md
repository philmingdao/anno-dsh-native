![Anno for DeepSeek Harness](./assets/cover.jpg)

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt.md">Português</a> · <a href="README.th.md">ไทย</a>
</p>

# Anno for DeepSeek Harness (네이티브)

`@philmingdao/anno-dsh-native`는 [Anno](https://github.com/philmingdao/anno)의 DeepSeek Harness 네이티브 통합을 독립적으로 유지하는 저장소입니다. Anno 메인 저장소는 공유 MCP, 호스트 중립 Skill, 여러 에이전트용 배포를 담당하고, 이 저장소는 DeepSeek 전용 구현, 호환성, 릴리스와 지원 주기를 담당합니다.

로컬 검토 서버, 영구 세션 저장소, 6개의 `html_review_*` 도구가 Harness 프로세스 안에서 실행됩니다. MCP 계층, 하위 `npx` 프로세스나 별도 서버가 필요하지 않습니다.

## DeepSeek Harness로 개발

이 플러그인 자체가 DeepSeek Harness를 사용해 개발되고 검증되었습니다. DSH의 Cordis 프로필 구성, 도구 레지스트리, 시스템 프롬프트 확장, fiber 수명 주기와 `agent.followup`을 직접 사용합니다. [`dsh-plugin`](https://github.com/topics/dsh-plugin) topic을 통해 DSH 검색 도구에서도 찾을 수 있습니다.

## 주요 기능

- `127.0.0.1`에만 바인딩되는 로컬 검토 서버
- 원본을 덮어쓰지 않고 버전이 지정된 결과 생성
- 기본적으로 `~/.anno/sessions`에 세션 영구 저장
- 6개의 `html_review_*` 도구를 네이티브 등록
- 제출된 검토를 `agent.followup`으로 원래 대화에 전달

## 요구 사항

- DeepSeek Harness `>=0.1.0-rc.6 <0.2.0`
- Node.js 22 이상

## 설치

npm scoped package가 공개되기 전에는 GitHub에서 직접 설치합니다.

```sh
dsh plugin --profile web add github:philmingdao/anno-dsh-native
dsh web
```

소스 체크아웃에서 설치:

```sh
git clone https://github.com/philmingdao/anno-dsh-native.git
cd anno-dsh-native
npm test
dsh plugin --profile web add "$(pwd)"
```

## 사용

Harness에 HTML 파일을 열거나 검토하도록 요청하세요. 플러그인은 로컬 검토 URL을 열고 제출된 전체 검토를 원래 에이전트 대화로 돌려보냅니다. 에이전트는 handoff를 인수해 검증된 독립형 HTML을 생성하고 등록합니다.

## 관련 프로젝트

- [Anno](https://github.com/philmingdao/anno): 메인 프로젝트, 공유 MCP, Skill, 기타 에이전트 통합
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness): 이 플러그인을 개발하고 실행하는 네이티브 런타임

## 라이선스

MIT
