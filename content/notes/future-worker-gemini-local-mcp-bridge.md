---
title: "브라우저 속 Gemini에게 내 로컬 개발 환경을 안전하게 열어주는 법 — Future Worker"
description: "웹 Gemini(Custom apps)를 macOS·Windows 로컬 코드베이스에 연결해 탐색·패치·테스트·Visual QA까지 수행하는 오픈소스 MCP 브리지, Future Worker의 설계와 사용법을 소개합니다."
date: 2026-12-09
tags:
  - MCP
  - Gemini
  - 로컬AI
  - 개발환경
  - VisualQA
  - AI에이전트
---

![Gemini 웹에서 Tailscale Funnel·OAuth 게이트웨이·MCP 백엔드를 거쳐 로컬 코드베이스와 Google Drive Visual QA로 연결되는 Future Worker 전체 아키텍처](../attachments/future-worker-gemini-local-mcp-bridge/future-worker-architecture.webp)

웹 브라우저에서 Gemini와 설계를 토론하다 보면 늘 같은 벽에 부딪힙니다. 대화는 꽤 깊은 곳까지 왔는데, 정작 내 컴퓨터 안의 실제 코드와 테스트 결과를 보여주려면 파일을 일일이 복사해 붙여 넣어야 합니다. 그렇다고 로컬 터미널 에이전트에 모든 셸 권한을 통째로 맡기자니, 내가 보지 않는 사이에 엉뚱한 파일을 덮어쓰거나 명령을 실행할까 봐 마음이 편치 않습니다.

**Future Worker**는 바로 이 지점에서 출발한 오픈소스(MIT) 로컬 MCP 브리지입니다. 웹 Gemini의 `Custom apps` 기능을 내 macOS·Windows 로컬 프로젝트와 연결해, 브라우저 안에서 코드를 직접 탐색·분석·수정하고, 빌드와 테스트를 돌리며, 실제 렌더링된 화면을 캡처해 **Visual QA**까지 마칠 수 있게 해 줍니다.

---

## 한눈에 보는 전체 구조

Future Worker는 외부에서 접근하는 관문과 실제 로컬 파일을 다루는 백엔드를 깔끔하게 분리합니다. 복잡한 리버스 프록시 서버를 따로 세울 필요 없이 **Tailscale Funnel**로 1분 만에 HTTPS 종단점을 열 수 있고, 이미 Cloudflare Tunnel이나 Caddy·Nginx 같은 HTTPS 프록시가 있다면 그대로 `127.0.0.1:8798`에 물릴 수도 있습니다.

핵심 경계는 세 가지입니다.

1. **인증 게이트웨이(`gateway/`)**: 루프백에서만 대기하며 OAuth 2.0 베어러 토큰과 10분 유효의 1회용 설정 키를 검증합니다. 인증 상태는 프로젝트 폴더 바깥의 별도 디렉터리에 격리됩니다.
2. **MCP 백엔드(`src/`)**: 여러 프로젝트를 동시에 연결하는 다중 워크스페이스, ripgrep 기반 구조화 검색, 파일 읽기·원자적 패치, Git 영향 분석, 체크포인트 롤백, 비동기 작업 큐를 담당합니다.
3. **Visual QA 엔진(`src/visualQa/`)**: Playwright 내장 웹 어댑터나 프로젝트 스크립트로 화면을 캡처하고, WebP 정규화·픽셀 변화율(`diffRatio`)·콘솔/오버플로 감사(`runtimeAudit`) 결과를 `rclone`으로 Google Drive 비공개 폴더에 게시합니다.

---

## "일단 다 열어두고 보자"를 거부하는 안전장치

로컬 브리지를 만들 때 가장 신경 쓴 부분은 기능의 화려함보다 **사고가 나기 어려운 기본값**입니다.

### 1. 4단계 최소 권한 모델

처음 연결할 때는 기본값인 `1`(읽기 전용)로 시작해, 필요할 때만 단계를 높입니다. 권한 조합과 프로젝트 경로는 상태 디렉터리의 `instance.json`에 고정되므로, 실행 도중 슬쩍 권한을 올릴 수 없습니다.

![읽기 전용에서 편집·이미지, Safe Bash, Full Bash로 이어지는 Future Worker 4단계 권한 및 안전 모델](../attachments/future-worker-gemini-local-mcp-bridge/future-worker-permission-model.webp)

|  단계   | 모드                          | 허용 범위                                                                                                     | CLI 플래그                     |
| :-----: | :---------------------------- | :------------------------------------------------------------------------------------------------------------ | :----------------------------- |
| **`1`** | **읽기 전용** _(기본)_        | 워크스페이스 조회, 트리·검색·`inspect_workspace`, 배치/아웃라인 `read`, `git` 읽기, `load_skill`              | _(기본)_                       |
| **`2`** | **편집 + 이미지**             | `write` / `edit` / 다중 파일 `apply_patch`, 체크포인트 롤백, 로컬 이미지 검사(`view_image` / `inspect_image`) | `--write --images`             |
| **`4`** | **편집 + 이미지 + Safe Bash** | `2`의 모든 기능 + 허용 목록(빌드·테스트·린트·타입체크) 명령만 실행 _(임의 셸 차단)_                           | `--write --images --bash-safe` |
| **`3`** | **편집 + 이미지 + Full Bash** | `2`의 모든 기능 + 로컬 계정 권한으로 일반 셸 명령 및 스크립트 실행                                            | `--write --images --bash-full` |

### 2. SHA-256 사전 검증과 체크포인트 롤백

파일을 수정할 때는 반드시 직전에 읽은 파일의 **SHA-256 해시**를 함께 제출해야 합니다. AI가 코드를 읽고 고민하는 사이에 사람이 편집기에서 파일을 고쳤다면, 충돌을 감지하고 덮어쓰기를 즉시 막습니다.

여기에 `--checkpoint-dir`을 켜 두면 모든 보호된 파일 변경이 저널로 기록됩니다. 결과가 마음에 들지 않으면 `checkpoint_list`로 이력을 보고, `checkpoint_restore`의 드라이런 미리보기를 확인한 뒤 안전하게 되돌릴 수 있습니다.

---

## 실제로 무엇을 할 수 있나

단순히 파일을 읽고 쓰는 수준을 넘어, 실제 개발 루프에 맞춘 도구들이 들어 있습니다.

- **코드베이스 구조 파악**: `inspect_workspace`로 언어·엔트리포인트·심볼·의존성 지도를 한 번에 뽑고, `search`로 텍스트뿐 아니라 `symbol`, `references`, `impact`까지 구조화해 찾습니다.
- **Git 변경 영향 분석**: `git` 도구 하나로 `status`, `diff`, `log`, `impact`를 묶어 조회해 현재 작업 중인 변경이 어디까지 영향을 주는지 바로 짚어 냅니다.
- **자동 화면 검사(Visual QA)**: 프론트엔드 코드를 고친 뒤 `run_visual_qa`를 돌리면 데스크톱·모바일 뷰포트를 WebP로 캡처하고, 이전 결과 대비 픽셀 변화율과 콘솔 에러·가로 오버플로 여부를 리포트로 뽑아 Google Drive에 올립니다. Gemini가 그 결과를 직접 보며 UI 깨짐을 잡는 루프가 완성됩니다.
- **선택형 멀티 에이전트 확장(Opt-in)**: 기본 비활성화 상태로 제공되는 확장 설정을 붙이면, 독립 읽기 전용 리뷰를 요청하는 **Codex Debate**, 구현 계획을 로컬 Codex 워커에 위임하고 후보 diff 검토 후 전용 브랜치에 커밋·푸시하는 **Codex Tasks**, 오프라인 격리 VM에서 검증 프리셋을 돌리는 **VM 실행기**까지 확장할 수 있습니다.

---

## 웹 Gemini에서 잘 쓰는 요령: Chat 모드 vs Task 모드

실제로 써 보면 Gemini 웹의 두 모드를 나눠 쓰는 것이 체감 차이가 큽니다.

- **Chat 모드**: `inspect_workspace`와 `git` 도구로 코드베이스를 함께 뜯어보며 아키텍처를 토론하거나, 버그 원인을 좁히고 코드 리뷰를 받을 때 가장 쾌적합니다.
- **Task 모드**: 여러 파일을 동시에 수정하고, `npm run build`와 `npm test`가 통과할 때까지 반복하며, 마지막에 `run_visual_qa`로 화면까지 검수하는 긴 자율 루프에 잘 맞습니다.

![Gemini Task 모드에서 분석·SHA-256 원자적 패치·Safe Bash 빌드·Playwright WebP 캡처·Google Drive 시각 검증으로 순환하는 자율 UI 수정 루프](../attachments/future-worker-gemini-local-mcp-bridge/future-worker-visual-qa-loop.webp)

예를 들어 Task 모드에서 이런 식으로 맡길 수 있습니다.

```text
@future-worker
모바일 뷰포트에서 내비게이션 바가 가로로 넘치는 문제를 수정해 줘.
수정 후 npm run build를 확인하고, run_visual_qa로 데스크톱/모바일 캡처를 Google Drive에 게시해서
가로 오버플로(runtimeAudit)가 0건인지 검증한 뒤 결과 링크를 공유해 줘.
```

---

## 5분 만에 시작하기

Node.js 24 이상과 Tailscale(MagicDNS·HTTPS Certificates·Funnel 활성화), 그리고 `Custom apps` 메뉴가 열린 Gemini 계정이 있으면 바로 시작할 수 있습니다.

```sh
git clone https://github.com/tteggu87/future-worker.git
cd future-worker
```

1. macOS는 `Future Worker.command`, Windows는 `Future Worker.bat`를 실행합니다. 의존성 설치와 빌드가 자동으로 진행됩니다.
2. 연결할 프로젝트 폴더 경로와 권한 단계(처음에는 `1` 읽기 전용 추천), 공개 포트(기본 `443`)를 선택합니다.
3. Gemini 웹의 **Settings → Connected Apps → Custom apps**에서 런처가 출력한 MCP URL(`/mcp` 포함)을 입력하고, Gemini가 보여 주는 **OAuth redirect URI**를 런처에 붙여 넣습니다.
4. 런처가 발급한 Client ID·Client secret과 1회용 설정 키(10분 유효)를 입력하면 연결이 끝납니다.

사용을 마치면 런처 창에서 `Ctrl+C`를 누르기만 하면 로컬 서버와 Tailscale Funnel이 함께 깔끔하게 닫힙니다.

---

## 도입 전에 알아둘 경계

편리한 도구일수록 한계를 분명히 알고 써야 합니다.

- **Full Bash(`3`)는 샌드박스가 아닙니다**: 로컬 서비스 계정의 파일시스템·네트워크 권한 그대로 실행되므로 신뢰하는 프로젝트에서만 열어야 합니다. 일상적인 빌드·테스트 확인이라면 **Safe Bash(`4`)**로 충분합니다.
- **데이터 반출 범위를 의식해야 합니다**: Gemini로 돌아가는 응답에는 소스 코드, 이미지, 실행 로그가 포함됩니다. 연결된 Google 계정이 봐도 되는 프로젝트만 등록하세요.
- **상태 파일은 반드시 프로젝트 바깥에**: OAuth 상태 디렉터리, `rclone.conf`, Visual QA 및 확장 설정 파일은 저장소 외부의 비공개 경로에 보관해야 합니다.

웹 채팅창의 긴 문맥과 로컬 개발 환경의 실행력을 안전하게 잇고 싶다면, [Future Worker GitHub 저장소](https://github.com/tteggu87/future-worker)에서 읽기 전용(`1`) 모드부터 가볍게 붙여 보시는 것을 추천합니다.
