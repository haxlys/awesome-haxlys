# Awesome Haxlys

haxlys 계정에서 2025년 이후 별표한 레포 중, AI 개발과 에이전트 워크플로 관점에서 다시 볼 만한 레포를 정리한 목록입니다.
기준: GitHub starred API 조회 결과를 바탕으로 정리했습니다. 2025년 이후 별표 목록은 347개이고, README 선별 목록에는 344개를 담았습니다.

**마지막 업데이트: 2026-12-24**

## 빠른 탐색

- [자율 AI 에이전트와 AI 비서 (10)](#자율-ai-에이전트와-ai-비서-10)
- [AI 코딩 에이전트와 실행 환경 (14)](#ai-코딩-에이전트와-실행-환경-14)
- [AI 코딩 에이전트 운영과 PR 자동화 (20)](#ai-코딩-에이전트-운영과-pr-자동화-20)
- [스펙 기반 개발과 계획 도구 (7)](#스펙-기반-개발과-계획-도구-7)
- [에이전트 스킬, 프롬프트, 운영 가이드 (46)](#에이전트-스킬-프롬프트-운영-가이드-46)
- [멀티 에이전트 프레임워크와 플랫폼 (9)](#멀티-에이전트-프레임워크와-플랫폼-9)
- [에이전트 프레임워크, 하네스, 실행 인프라 (13)](#에이전트-프레임워크-하네스-실행-인프라-13)
- [에이전트 메모리, 컨텍스트, RAG, 코드 인텔리전스 (20)](#에이전트-메모리-컨텍스트-rag-코드-인텔리전스-20)
- [모델 추론, 로컬 실행, 파인튜닝, 게이트웨이 (31)](#모델-추론-로컬-실행-파인튜닝-게이트웨이-31)
- [AI 앱, 채팅 UI, 워크플로 빌더 (14)](#ai-앱-채팅-ui-워크플로-빌더-14)
- [MCP, 브라우저/데스크톱 자동화, 에이전트 도구 (29)](#mcp-브라우저데스크톱-자동화-에이전트-도구-29)
- [개발 생산성/CLI 도구 (4)](#개발-생산성cli-도구-4)
- [디자인, UI 생성, 프로토타이핑 (6)](#디자인-ui-생성-프로토타이핑-6)
- [프론트엔드, 웹 프레임워크, 앱 라이브러리 (27)](#프론트엔드-웹-프레임워크-앱-라이브러리-27)
- [보안, 평가, 관측성, 품질 (31)](#보안-평가-관측성-품질-31)
- [학습, 연구, Awesome 목록, 참고자료 (18)](#학습-연구-awesome-목록-참고자료-18)
- [네이티브, 미디어, 모바일/데스크톱 유틸리티 (22)](#네이티브-미디어-모바일데스크톱-유틸리티-22)
- [도메인 AI, 금융, 법률, 마케팅 (9)](#도메인-ai-금융-법률-마케팅-9)
- [클라우드, 컨테이너, 개발 인프라와 프로토콜 (14)](#클라우드-컨테이너-개발-인프라와-프로토콜-14)

## 목록

### 자율 AI 에이전트와 AI 비서 (10)

- 2026-11-10 - [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) (⭐ 33,219) - TypeScript - 봇마다 모델, 클라우드 컴퓨터, 연결 앱을 갖는 채팅형 AI 봇 팀 — 오픈소스 Grok Bot 대안
- 2026-11-08 - [elie222/rakazo](https://github.com/elie222/rakazo) (⭐ 12,510) - TypeScript - 봇마다 메모리, 루틴, 전용 컴퓨터를 갖는 셀프호스팅 Grok Bot 대안
- 2026-06-05 - [tastyeffectco/sandboxd](https://github.com/tastyeffectco/sandboxd) (⭐ 1,012) - Go - 예약 작업과 웹 탐색을 수행하고 필요하면 앱도 만드는 셀프호스팅 AI 에이전트 환경
- 2026-04-28 - [najmuzzaman-mohammad/gawkbot](https://github.com/najmuzzaman-mohammad/gawkbot) (⭐ 1,620) - Go - 업무를 설명하면 이를 대신할 봇과 마이크로앱을 만들어 로컬에서 실행하는 오픈소스 Grok Bot 대안
- 2026-04-13 - [letta-ai/letta-code](https://github.com/letta-ai/letta-code) (⭐ 4,064) - TypeScript - 경험에 따라 기억과 스킬을 갱신하며 CLI와 메신저에서 동작하는 상태 유지형 에이전트 하네스
- 2026-04-01 - [Companion-Inc/feynman](https://github.com/Companion-Inc/feynman) (⭐ 10,268) - TypeScript - 논문과 웹을 조사해 근거 있는 연구 요약을 만드는 오픈소스 AI 연구 에이전트
- 2026-03-25 - [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) (⭐ 275,834) - Python - 지속적으로 성장하도록 설계된 AI 에이전트
- 2026-03-15 - [understudy-ai/understudy](https://github.com/understudy-ai/understudy) (⭐ 470) - TypeScript - GUI, 브라우저, 셸, 메시징 앱을 조작하는 로컬 자율 컴퓨터 사용 에이전트
- 2026-03-12 - [bytedance/deer-flow](https://github.com/bytedance/deer-flow) (⭐ 86,749) - Python - 조사, 코딩, 제작을 수행하는 장기 작업용 슈퍼 에이전트 하네스
- 2026-01-28 - [openclaw/openclaw](https://github.com/openclaw/openclaw) (⭐ 396,698) - TypeScript - 개인 데이터 소유를 지향하는 크로스플랫폼 AI 어시스턴트

### AI 코딩 에이전트와 실행 환경 (14)

- 2026-09-12 - [vastsa/PI-Desktop](https://github.com/vastsa/PI-Desktop) (⭐ 8,724) - TypeScript - Electron + Rust 호스트 코어 + pi 에이전트 하네스 기반 로컬 우선 AI 코딩 에이전트 데스크톱
- 2026-08-20 - [vercel-labs/fx](https://github.com/vercel-labs/fx) (⭐ 4,410) - Zig - Unix 스타일 코딩 에이전트
- 2026-06-13 - [XiaomiMiMo/MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) (⭐ 13,803) - TypeScript - 세션이 바뀌어도 프로젝트 기억을 유지하는 터미널 코딩 에이전트
- 2026-06-02 - [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) (⭐ 41,313) - Rust - 오픈소스 커뮤니티 기반 에이전트 하네스
- 2026-06-01 - [code-yeongyu/lazycodex](https://github.com/code-yeongyu/lazycodex) (⭐ 4,026) - TypeScript - Codex용 에이전트 하네스 — 프로젝트 메모리, 계획, 실행, 검증 완료까지
- 2026-05-26 - [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) (⭐ 35,872) - Go - 터미널, 데스크톱, 브라우저, 에디터용 코딩 에이전트 (보관됨, 2026-11-12 유지보수 종료)
- 2026-05-20 - [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) (⭐ 41,894) - TypeScript - 해시 기반 편집, LSP, 브라우저, 서브에이전트를 포함한 터미널용 AI 코딩 에이전트
- 2026-05-19 - [gi-dellav/zerostack](https://github.com/gi-dellav/zerostack) (⭐ 1,806) - Rust - 메모리 사용량과 성능을 최적화한 Rust 기반 미니멀 코딩 에이전트
- 2026-05-11 - [proxysoul/Empryo](https://github.com/proxysoul/Empryo) (⭐ 1,697) - TypeScript - 코드 그래프 기반 코드 인텔리전스와 멀티 에이전트 코딩 도구
- 2026-04-01 - [ultraworkers/claw-code](https://github.com/ultraworkers/claw-code) (⭐ 194,132) - Rust - 에이전트가 스스로 유지보수하는 Rust 코딩 에이전트 전시 프로젝트 — 실사용 제품 아님
- 2026-03-16 - [earendil-works/pi](https://github.com/earendil-works/pi) (⭐ 129,103) - TypeScript - 확장형 코딩 에이전트 CLI와 통합 LLM API, 에이전트 런타임, TUI 라이브러리 모음
- 2026-01-26 - [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) (⭐ 71,636) - TypeScript - Pi 포크(senpi) 위에서 여러 모델로 작업을 나눠 처리하는 에이전트 하네스(OmO)
- 2025-12-04 - [anomalyco/opencode](https://github.com/anomalyco/opencode) (⭐ 235,775) - Rust - 오픈소스 코딩 에이전트
- 2025-05-05 - [CodeWebChat/CWC](https://github.com/CodeWebChat/CWC) (⭐ 1,409) - TypeScript - 챗봇 자동 입력, API 요청, CLI 호출을 함께 쓰는 VS Code용 AI 코딩 확장

### AI 코딩 에이전트 운영과 PR 자동화 (20)

#### 작업 배정과 병렬 실행 (12)

- 2026-11-30 - [open-inspect/background-agents](https://github.com/open-inspect/background-agents) (⭐ 3,597) - TypeScript - Slack, GitHub PR, Linear에서 작업을 맡기는 오픈소스 백그라운드 코딩 에이전트 시스템
- 2026-11-02 - [leepokai/Codync](https://github.com/leepokai/Codync) (⭐ 2,790) - Rust - 내 컴퓨터의 Claude Code, Codex 등 코딩 에이전트에 휴대폰으로 메시지를 보내 일을 맡기는 앱
- 2026-07-10 - [traycerai/traycer](https://github.com/traycerai/traycer) (⭐ 1,917) - TypeScript - 에이전틱 코딩을 위한 Nerve Center
- 2026-06-26 - [stablyai/orca](https://github.com/stablyai/orca) (⭐ 209,049) - TypeScript - 여러 코딩 에이전트를 워크트리 단위로 병렬 운용하는 ADE
- 2026-05-05 - [pingdotgg/t3code](https://github.com/pingdotgg/t3code) (⭐ 110,163) - TypeScript - Codex, Claude, OpenCode용 미니멀 코딩 에이전트 GUI
- 2026-04-13 - [multica-ai/multica](https://github.com/multica-ai/multica) (⭐ 61,586) - Go - 코딩 에이전트를 팀원처럼 배정하고 추적하는 관리형 에이전트 플랫폼
- 2026-03-26 - [jonwiggins/optio](https://github.com/jonwiggins/optio) (⭐ 1,166) - TypeScript - 작업에서 병합 PR까지 AI 코딩 에이전트 워크플로를 오케스트레이션하는 도구
- 2026-03-19 - [langchain-ai/open-swe](https://github.com/langchain-ai/open-swe) (⭐ 11,351) - Python - 이슈 조사, 구현, 검증, PR 제출을 이어 주는 오픈소스 소프트웨어 팩토리 Robin
- 2026-03-17 - [OrchestratorInc/agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) (⭐ 16,157) - TypeScript - 병렬 코딩 에이전트를 계획, 실행, 리뷰, 충돌 해결까지 오케스트레이션하는 도구
- 2026-03-08 - [openai/symphony](https://github.com/openai/symphony) (⭐ 28,611) - Elixir - 자율 구현 실행을 격리해 팀이 코딩 에이전트 작업을 관리하도록 돕는 도구
- 2026-02-21 - [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) (⭐ 29,304) - Swift - AI 코딩 에이전트 알림과 세로 탭을 지원하는 macOS 터미널
- 2026-01-05 - [gastownhall/gastown](https://github.com/gastownhall/gastown) (⭐ 19,194) - Go - 멀티 에이전트 작업 공간 관리자

#### 반복 실행, 코드 리뷰, PR 자동화 (8)

- 2026-06-16 - [nkzw-tech/codiff](https://github.com/nkzw-tech/codiff) (⭐ 1,529) - TypeScript - 로컬 변경과 PR을 데스크톱이나 터미널에서 검토하는 diff 뷰어
- 2026-06-08 - [kunchenguid/no-mistakes](https://github.com/kunchenguid/no-mistakes) (⭐ 9,449) - Go - git push 한 번으로 별도 워크트리에서 검토, 테스트하고 PR과 CI 수정까지 처리하는 도구
- 2026-06-05 - [alibaba/open-code-review](https://github.com/alibaba/open-code-review) (⭐ 60,556) - Go - 알리바바 규모에서 검증된 오픈소스 코드 리뷰 도구 — 정적 파이프라인 + LLM 에이전트
- 2026-03-25 - [mikeyobrien/ralph-orchestrator](https://github.com/mikeyobrien/ralph-orchestrator) (⭐ 3,237) - Rust - 자율 AI 에이전트 반복 작업을 오케스트레이션하는 구현체
- 2026-03-15 - [davebcn87/pi-autoresearch](https://github.com/davebcn87/pi-autoresearch) (⭐ 8,586) - JavaScript - pi 코딩 에이전트를 위한 자율 실험과 최적화 루프 확장
- 2026-02-03 - [backnotprop/plannotator](https://github.com/backnotprop/plannotator) (⭐ 17,760) - TypeScript - 에이전트의 계획, 스펙, diff, PR에 주석을 달아 피드백을 보내는 로컬 검토 도구
- 2026-01-22 - [agrimsingh/ralph-wiggum-cursor](https://github.com/agrimsingh/ralph-wiggum-cursor) (⭐ 495) - Shell - 새 컨텍스트로 같은 프롬프트를 반복 실행하는 Ralph 기법의 Cursor 구현
- 2025-09-19 - [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) (⭐ 10,416) - TypeScript - GitHub PR과 이슈에서 Claude Code를 실행하는 자동화 액션

### 스펙 기반 개발과 계획 도구 (7)

- 2026-12-23 - [githubnext/pdd-kit](https://github.com/githubnext/pdd-kit) (⭐ 926) - TypeScript - 코딩 에이전트가 명세를 쓰고 코드가 이를 만족하는지 증명하게 하는 증명 기반 개발(PDD) 키트
- 2026-12-23 - [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) (⭐ 7,174) - TypeScript - Claude Code, Codex, Cursor 등에서 AI-DLC 개발 절차를 실행하는 워크플로 모음
- 2026-11-14 - [shadcn/improve](https://github.com/shadcn/improve) (⭐ 12,348) - 상위 모델로 코드베이스를 감사하고, 저렴한 모델이 실행할 구현 계획을 작성하는 스킬
- 2026-05-01 - [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) (⭐ 77,722) - TypeScript - AI 코딩 어시스턴트를 위한 스펙 기반 개발 도구
- 2026-04-30 - [gszhangwei/open-spdd](https://github.com/gszhangwei/open-spdd) (⭐ 830) - Go - SPDD용 AI 코딩 어시스턴트 명령 템플릿 관리자
- 2026-03-26 - [ossature/ossature](https://github.com/ossature/ossature) (⭐ 203) - Python - 스펙을 바탕으로 LLM이 코드를 단계별로 생성하게 하는 빌드 시스템
- 2026-03-22 - [github/spec-kit](https://github.com/github/spec-kit) (⭐ 156,735) - Python - 스펙 기반 개발을 시작하기 위한 GitHub 도구 모음

### 에이전트 스킬, 프롬프트, 운영 가이드 (46)

#### 스킬 컬렉션 / Awesome 목록 (13)

- 2026-06-04 - [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) (⭐ 26,547) - TypeScript - Claude Code, Codex, Cursor 등을 위한 Compound Engineering 공식 플러그인
- 2026-05-15 - [google/skills](https://github.com/google/skills) (⭐ 27,192) - Python - Google 제품과 기술을 다루는 에이전트 스킬 모음
- 2026-04-25 - [mattpocock/skills](https://github.com/mattpocock/skills) (⭐ 356,474) - Shell - 실무 엔지니어링에 바로 쓰기 좋은 에이전트 스킬 모음
- 2026-04-25 - [cloudflare/skills](https://github.com/cloudflare/skills) (⭐ 3,771) - Shell - Cloudflare에서 에이전트가 개발 작업을 수행하도록 돕는 스킬 모음
- 2026-04-11 - [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (⭐ 126,537) - JavaScript - AI 코딩 에이전트를 위한 프로덕션급 엔지니어링 스킬 모음
- 2026-04-04 - [anthropics/skills](https://github.com/anthropics/skills) (⭐ 211,432) - Python - Anthropic의 공개 Agent Skills 저장소
- 2026-03-29 - [garrytan/gstack](https://github.com/garrytan/gstack) (⭐ 145,590) - TypeScript - 코드 리뷰, 브라우저 QA, PR 생성을 역할별 명령으로 실행하는 코딩 에이전트 스킬 모음
- 2026-03-12 - [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) (⭐ 177,666) - Shell - 여러 전문 역할의 AI 에이전트 페르소나와 설치 스크립트 모음
- 2026-02-16 - [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) (⭐ 54,775) - Python - 여러 AI 코딩 도구에서 설치 가능한 대규모 에이전트 스킬 모음
- 2026-02-04 - [obra/superpowers](https://github.com/obra/superpowers) (⭐ 343,037) - Shell - 에이전트형 개발 방법론과 스킬 프레임워크
- 2026-01-16 - [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) (⭐ 36,306) - JavaScript - Vercel의 공식 에이전트 스킬 모음
- 2026-01-07 - [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) (⭐ 82,158) - Python - Claude AI 워크플로를 커스터마이즈하기 위한 스킬과 자료 모음
- 2026-01-07 - [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) (⭐ 60,644) - Python - Claude Code 스킬, 훅, 명령, 오케스트레이터, 앱, 플러그인 모음

#### 디자인·프론트엔드 스킬 (10)

- 2026-08-27 - [tt-a1i/archify](https://github.com/tt-a1i/archify) (⭐ 113,779) - JavaScript - 아이디어, 계획, 코드베이스를 아름다운 인터랙티브 다이어그램으로 변환하는 에이전트 스킬
- 2026-08-23 - [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (⭐ 130,318) - Rust - AI 하네스의 디자인 능력을 높이는 디자인 언어
- 2026-07-28 - [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) (⭐ 23,649) - Python - 참조 이미지의 객체를 코드 전용 절차적 3D Three.js 모델로 재구성 — 토큰 효율적 이미지→3D
- 2026-05-27 - [greensock/gsap-skills](https://github.com/greensock/gsap-skills) (⭐ 20,382) - AI 코딩 에이전트가 GSAP 애니메이션을 정확히 쓰도록 돕는 공식 스킬 모음
- 2026-05-27 - [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (⭐ 133,052) - JavaScript - AI가 더 나은 UI/프론트엔드 취향으로 결과물을 만들도록 돕는 디자인 스킬
- 2026-05-23 - [LazywebHQ/lazyweb-skill](https://github.com/LazywebHQ/lazyweb-skill) (⭐ 473) - TypeScript - 실제 디자인 근거를 찾아 AI 코딩 에이전트에 전달하는 Lazyweb 스킬
- 2026-05-22 - [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) (⭐ 31,478) - 최신 웹 플랫폼 API와 접근성, 성능 패턴을 AI 에이전트에 주입하는 가이드 스킬
- 2026-04-24 - [jakubkrehel/make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better) (⭐ 4,706) - Markdown - 인터페이스를 더 자연스럽게 만드는 디자인 디테일 기반 에이전트 스킬
- 2026-04-14 - [Cocoon-AI/architecture-diagram-generator](https://github.com/Cocoon-AI/architecture-diagram-generator) (⭐ 7,792) - HTML - 시스템 아키텍처 다이어그램을 HTML/SVG로 생성하는 Claude AI 스킬
- 2026-03-20 - [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (⭐ 168,935) - Python - 전문적인 UI/UX 제작을 돕는 AI 디자인 스킬

#### 보안·역공학 스킬 (4)

- 2026-09-20 - [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (⭐ 89,913) - JavaScript - 독립 검증된 머신 리더블 결과를 내는 코딩 에이전트용 다단계 보안 감사 스킬
- 2026-08-30 - [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) (⭐ 46,743) - PowerShell - 리버스 엔지니어링/침투 테스트/보안 연구 스킬 라우터 팩 — AI 자동 라우팅, 도구체인 부트스트랩, 자기 진화 지식베이스
- 2026-05-27 - [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) (⭐ 38,077) - Python - MITRE ATT&CK, NIST CSF 등 보안 프레임워크에 매핑한 AI 에이전트용 사이버보안 스킬 모음
- 2026-04-20 - [SimoneAvogadro/android-reverse-engineering-skill](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) (⭐ 8,972) - Shell - Claude Code에서 안드로이드 앱 역공학을 돕는 스킬

#### 제품·마케팅·금융·리서치 스킬 (5)

- 2026-12-01 - [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) (⭐ 12,306) - Shell - App Store와 Google Play 심사 거절 요인을 제출 전에 점검하는 플레이북과 에이전트 스킬
- 2026-05-19 - [himself65/finance-skills](https://github.com/himself65/finance-skills) (⭐ 3,724) - JavaScript - AI 금융 분석과 트레이딩을 위한 에이전트 스킬 모음
- 2026-04-04 - [ericosiu/ai-marketing-skills](https://github.com/ericosiu/ai-marketing-skills) (⭐ 3,992) - Python - 마케팅 자동화와 성장 실험을 위한 AI 스킬 모음
- 2026-04-01 - [phuryn/pm-skills](https://github.com/phuryn/pm-skills) (⭐ 28,936) - 제품 관리 흐름을 위한 에이전트 스킬, 명령, 플러그인 모음
- 2026-03-29 - [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) (⭐ 87,191) - Python - 최근 30일 자료를 조사해 근거 있는 요약을 만드는 AI 에이전트 스킬

#### 프롬프트, 룰, 운영 가이드 (7)

- 2026-06-16 - [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (⭐ 219,014) - JavaScript - AI 에이전트를 가장 게으른 시니어 개발자처럼 생각하게 만드는 스킬
- 2026-04-20 - [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) (⭐ 54,494) - 여러 AI 시스템의 시스템 프롬프트와 투명성 자료를 모은 저장소
- 2026-04-15 - [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (⭐ 242,930) - LLM 코딩 실패 패턴을 줄이기 위한 Claude Code 행동 지침
- 2026-04-01 - [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) (⭐ 75,529) - HTML - Claude Code를 에이전트형 엔지니어링에 활용하는 실전 가이드
- 2026-01-07 - [luongnv89/claude-howto](https://github.com/luongnv89/claude-howto) (⭐ 48,103) - Python - Claude Code 기본부터 고급 에이전트까지 예제로 설명하는 가이드
- 2025-11-28 - [addyosmani/gemini-cli-tips](https://github.com/addyosmani/gemini-cli-tips) (⭐ 2,353) - Gemini CLI 사용 팁 모음
- 2025-03-14 - [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) (⭐ 41,269) - JavaScript - Cursor AI 에디터 동작을 개선하는 규칙 파일 모음

#### 에이전트 운영/설정 (7)

- 2026-09-12 - [Tencent/teamai-cli](https://github.com/Tencent/teamai-cli) (⭐ 6,101) - TypeScript - 모든 팀을 AI 네이티브로 만드는 CLI
- 2026-06-11 - [luongnv89/asm](https://github.com/luongnv89/asm) (⭐ 981) - TypeScript - AI 코딩 에이전트를 위한 유니버셜 스킬 매니저
- 2026-05-27 - [affaan-m/ECC](https://github.com/affaan-m/ECC) (⭐ 327,609) - JavaScript - Claude Code, Codex, OpenCode, Cursor용 에이전트 하네스 성능 최적화 시스템
- 2026-04-06 - [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) (⭐ 128,509) - Go - 30개 이상 에이전트의 응답과 도구 출력을 압축해 토큰을 줄이는 스킬과 로컬 프록시
- 2026-03-19 - [microsoft/apm](https://github.com/microsoft/apm) (⭐ 4,652) - Python - AI 에이전트 패키지 관리자
- 2026-01-08 - [alinaqi/maggy](https://github.com/alinaqi/maggy) (⭐ 714) - Python - Claude Code 설정 키트에서 확장된 자율 AI 엔지니어링 작업 환경
- 2025-11-11 - [diet103/claude-code-infrastructure-showcase](https://github.com/diet103/claude-code-infrastructure-showcase) (⭐ 10,056) - TypeScript - 스킬 자동 활성화, 훅, 에이전트를 포함한 Claude Code 인프라 예시

### 멀티 에이전트 프레임워크와 플랫폼 (9)

- 2026-10-28 - [openbot-hub/openbot](https://github.com/openbot-hub/openbot) (⭐ 19,104) - TypeScript - Codex, Claude Code, Gemini, Grok을 한 팀으로 운영하는 로컬 우선 데스크톱 작업 공간
- 2026-07-23 - [block/buzz](https://github.com/block/buzz) (⭐ 38,213) - Rust - 사람과 AI 에이전트가 같은 방에서 협업하는 셀프호스팅 작업 공간
- 2026-06-22 - [sympozium-ai/sympozium](https://github.com/sympozium-ai/sympozium) (⭐ 688) - Go - 멀티 에이전트 협업을 위한 조정 계층
- 2026-05-06 - [ruvnet/ruflo](https://github.com/ruvnet/ruflo) (⭐ 85,087) - TypeScript - Claude와 Codex 연동을 지원하는 멀티 에이전트 오케스트레이션 플랫폼
- 2026-04-18 - [lobehub/lobehub](https://github.com/lobehub/lobehub) (⭐ 86,886) - TypeScript - 에이전트 팀 구성과 협업을 지원하는 AI 작업 공간
- 2026-03-30 - [paperclipai/paperclip](https://github.com/paperclipai/paperclip) (⭐ 124,033) - TypeScript - 업무용 에이전트를 관리하는 오픈소스 앱
- 2026-03-29 - [microsoft/autogen](https://github.com/microsoft/autogen) (⭐ 62,042) - Python - 에이전트형 AI 애플리케이션을 만드는 프로그래밍 프레임워크 (보관됨)
- 2026-03-19 - [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) (⭐ 62,201) - Python - 역할 기반 자율 에이전트들이 협업하도록 만드는 프레임워크
- 2026-02-18 - [klawsh/klaw.sh](https://github.com/klawsh/klaw.sh) (⭐ 635) - Go - AI 에이전트를 kubectl 스타일로 다루는 오케스트레이션 도구

### 에이전트 프레임워크, 하네스, 실행 인프라 (13)

#### 개발 프레임워크와 하네스 (7)

- 2026-12-17 - [AgnesAI-Labs/agnes-harness](https://github.com/AgnesAI-Labs/agnes-harness) (⭐ 5,106) - TypeScript - 모델, 도구, 업무 시스템을 플러그인으로 연결하는 현장 배포(FDE)용 에이전트 하네스
- 2026-10-22 - [google-research/harness2](https://github.com/google-research/harness2) (⭐ 33,125) - Python - 모델 가중치는 고정한 채 하네스를 재귀적으로 개선하는 에이전트 프레임워크
- 2026-08-15 - [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) (⭐ 299,544) - TypeScript - DeepSeek 하네스: 모든 것은 플러그인이다
- 2026-06-22 - [kagent-dev/kagent](https://github.com/kagent-dev/kagent) (⭐ 4,815) - Go - Kubernetes/클라우드 네이티브 환경을 위한 agentic AI 프레임워크
- 2026-06-22 - [withastro/flue](https://github.com/withastro/flue) (⭐ 8,750) - TypeScript - 샌드박스 기반 에이전트 프레임워크
- 2026-03-29 - [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) (⭐ 37,953) - Python - 관찰하고 이해하며 신뢰할 수 있는 에이전트를 만들고 실행하는 프레임워크
- 2026-03-10 - [langchain-ai/langchain](https://github.com/langchain-ai/langchain) (⭐ 151,136) - Python - 에이전트 엔지니어링을 위한 프레임워크

#### 샌드박스와 실행 런타임 (6)

- 2026-11-10 - [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) (⭐ 18,601) - Go - AI 에이전트를 위한 안전하고 확장 가능한 샌드박스 런타임
- 2026-10-30 - [rivet-dev/rivet](https://github.com/rivet-dev/rivet) (⭐ 7,099) - Rust - 에이전트마다 상태와 SQLite를 가진 액터를 띄우는 고밀도 워크로드 오케스트레이터
- 2026-10-30 - [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) (⭐ 8,052) - TypeScript - 컨테이너 없이 OS 수준에서 파일 시스템과 네트워크 접근을 제한하는 경량 샌드박스
- 2026-09-04 - [exoharness/exo](https://github.com/exoharness/exo) (⭐ 1,771) - Rust - Markdown으로 정의한 에이전트를 샌드박스에서 API로 호스팅하는 오픈소스 에이전트 런타임
- 2026-06-25 - [astrid-runtime/astrid](https://github.com/astrid-runtime/astrid) (⭐ 10,273) - Rust - WebAssembly 캡슐을 권한별로 격리해 에이전트와 서비스를 실행하는 런타임 — 독립 OS가 목표
- 2026-05-26 - [google/ax](https://github.com/google/ax) (⭐ 15,406) - Go - Google의 오픈소스 분산 에이전트 런타임

### 에이전트 메모리, 컨텍스트, RAG, 코드 인텔리전스 (20)

#### 에이전트 메모리/상태 (6)

- 2026-10-09 - [aerovato/operator-memory](https://github.com/aerovato/operator-memory) (⭐ 547) - TypeScript - 코딩 에이전트용 자기 개선 컨텍스트 엔진
- 2026-04-28 - [alash3al/stash](https://github.com/alash3al/stash) (⭐ 773) - Go - AI 에이전트의 에피소드, 사실, 작업 맥락을 저장하는 영속 메모리 레이어
- 2026-04-11 - [garrytan/gbrain](https://github.com/garrytan/gbrain) (⭐ 34,632) - TypeScript - 여러 에이전트가 출처가 달린 기억을 공유하는 Markdown 기반 메모리 시스템
- 2026-04-08 - [MemPalace/mempalace](https://github.com/MemPalace/mempalace) (⭐ 61,126) - Python - 오픈소스 AI 메모리 시스템
- 2026-03-15 - [topoteretes/cognee](https://github.com/topoteretes/cognee) (⭐ 34,158) - Python - AI 에이전트를 위한 메모리 제어 계층과 Graph RAG 도구
- 2026-01-11 - [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) (⭐ 123,996) - TypeScript - 에이전트 세션을 압축해 이후 세션에 맥락으로 주입하는 영속 컨텍스트 도구

#### 코드 탐색과 저장소 문서화 (8)

- 2026-07-04 - [langchain-ai/openwiki](https://github.com/langchain-ai/openwiki) (⭐ 18,458) - TypeScript - 코드베이스용 에이전트 문서를 작성하고 유지하는 CLI
- 2026-05-30 - [KnowifyLab/Understand-Anything](https://github.com/KnowifyLab/Understand-Anything) (⭐ 97,504) - TypeScript - 코드를 인터랙티브 지식 그래프로 변환 — Claude Code, Codex, Cursor, Copilot 지원
- 2026-04-28 - [abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus) (⭐ 49,291) - TypeScript - 코드베이스를 지식 그래프로 색인해 MCP, CLI, 웹 탐색기로 제공하는 도구
- 2026-04-21 - [zilliztech/claude-context](https://github.com/zilliztech/claude-context) (⭐ 12,795) - TypeScript - Claude Code와 코딩 에이전트에 코드베이스 검색 맥락을 제공하는 MCP 도구
- 2026-04-14 - [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph) (⭐ 33,280) - Python - Claude Code가 필요한 코드만 읽도록 코드베이스 지식 그래프를 만드는 도구
- 2026-04-04 - [dmtrKovalenko/fff](https://github.com/dmtrKovalenko/fff) (⭐ 11,367) - Rust - AI 에이전트와 Neovim을 위한 빠르고 정확한 파일 검색 도구
- 2026-01-08 - [marcoaapfortes/Mantic.sh](https://github.com/marcoaapfortes/Mantic.sh) (⭐ 551) - TypeScript - AI 에이전트를 위한 구조적 코드 검색 엔진
- 2025-12-15 - [aidenybai/react-grab](https://github.com/aidenybai/react-grab) (⭐ 7,793) - TypeScript - 에이전트가 사용할 수 있도록 UI 요소를 복사하는 도구

#### 문서·데이터 컨텍스트와 RAG (6)

- 2026-06-25 - [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) (⭐ 11,480) - Python - 웹 파싱 대신 화면 픽셀 기반 검색을 지향하는 멀티모달 RAG 도구
- 2026-06-11 - [Kaelio/ktx](https://github.com/Kaelio/ktx) (⭐ 1,663) - TypeScript - 데이터 및 분석 에이전트를 위한 실행 컨텍스트 레이어
- 2026-06-02 - [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) (⭐ 82,531) - Python - LLM에 보내기 전 도구 출력, 로그, RAG 청크를 압축하는 라이브러리, 프록시, MCP 서버
- 2026-05-07 - [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) (⭐ 41,423) - Python - 벡터 DB 없이 문서를 색인하고 추론 기반 RAG를 돕는 도구
- 2026-03-31 - [chrisryugj/kordoc](https://github.com/chrisryugj/kordoc) (⭐ 3,384) - TypeScript - HWP, PDF, 오피스 문서를 Markdown으로 바꾸고 HWPX 공문서도 만드는 라이브러리, CLI, MCP 서버
- 2025-10-22 - [upstash/context7](https://github.com/upstash/context7) (⭐ 66,892) - TypeScript - LLM과 AI 코드 에디터에 최신 코드 문서를 제공하는 플랫폼

### 모델 추론, 로컬 실행, 파인튜닝, 게이트웨이 (31)

#### 서빙 엔진과 추론 최적화 (7)

- 2026-11-07 - [ekzhang/resin](https://github.com/ekzhang/resin) (⭐ 489) - Python - 추론 엔진을 만들기 위한 실험적 라이브러리
- 2026-09-03 - [perplexityai/pplx-garden](https://github.com/perplexityai/pplx-garden) (⭐ 962) - Rust - 추론 기술을 위한 Perplexity 오픈소스 가든
- 2026-07-20 - [LMCache/LMCache](https://github.com/LMCache/LMCache) (⭐ 12,685) - Python - LLM을 가장 빠른 KV 캐시 레이어로 가속
- 2026-06-02 - [0xSojalSec/airllm](https://github.com/0xSojalSec/airllm) (⭐ 3,115) - Jupyter Notebook - 8GB VRAM에서 405B LLM을 실행하는 경량 추론 엔진
- 2026-05-27 - [sgl-project/sglang](https://github.com/sgl-project/sglang) (⭐ 40,158) - Python - 대규모 언어 모델과 멀티모달 모델을 위한 고성능 서빙 프레임워크
- 2026-05-09 - [vllm-project/vllm](https://github.com/vllm-project/vllm) (⭐ 99,479) - Python - LLM 추론과 서빙을 위한 고성능 엔진
- 2026-03-13 - [microsoft/BitNet](https://github.com/microsoft/BitNet) (⭐ 42,941) - C++ - 1비트 LLM을 위한 공식 추론 프레임워크

#### 로컬·온디바이스 실행 (14)

- 2026-12-24 - [erfanzar/inferrax](https://github.com/erfanzar/inferrax) (⭐ 482) - Rust - Apple Silicon용 Rust + Metal 추론/서빙 엔진 — 95B MoE 모델을 약 23GiB RAM으로 실행
- 2026-11-24 - [incoai/splash](https://github.com/incoai/splash) (⭐ 4,878) - C++ - 모델에 맞춰 설계한 Apple Silicon용 로컬 추론 엔진
- 2026-09-28 - [ashhart/TensorFold](https://github.com/ashhart/TensorFold) (⭐ 2,854) - Zig - Metal과 CUDA를 위한 LLM 추론 엔진
- 2026-08-12 - [antirez/h3.c](https://github.com/antirez/h3.c) (⭐ 3,150) - C - Mac용 MiniMax H3 추론 엔진
- 2026-07-21 - [Neywa-Labs/nativ](https://github.com/Neywa-Labs/nativ) (⭐ 1,650) - Swift - Mac 네이티브 로컬 AI — MLX 모델 채팅, 서빙, 모니터링, 연결을 한 macOS 앱에서
- 2026-07-10 - [dgrauet/mlx-forge](https://github.com/dgrauet/mlx-forge) (⭐ 20) - Python - Apple MLX용 ML 모델 변환, 양자화, 분할, 검증
- 2026-07-01 - [youssofal/MTPLX](https://github.com/youssofal/MTPLX) (⭐ 3,058) - Python - Apple Silicon에서 Qwen 등 로컬 모델을 MTP로 가속하는 C++/Metal 추론 엔진
- 2026-05-13 - [raullenchai/Rapid-MLX](https://github.com/raullenchai/Rapid-MLX) (⭐ 4,291) - Python - Apple Silicon에서 빠르게 로컬 LLM을 실행하는 OpenAI 호환 엔진
- 2026-05-09 - [antirez/ds4](https://github.com/antirez/ds4) (⭐ 25,268) - C - Metal과 CUDA에서 DeepSeek 계열 모델을 로컬 추론하는 엔진
- 2026-05-07 - [ollama/ollama](https://github.com/ollama/ollama) (⭐ 191,244) - Go - 다양한 LLM을 로컬에서 쉽게 실행하는 도구
- 2026-04-11 - [nicedreamzapp/claude-code-local](https://github.com/nicedreamzapp/claude-code-local) (⭐ 3,729) - Python - Mac, Linux, Windows에서 Claude Code를 로컬 모델로 실행하는 서버
- 2026-04-07 - [kessler/gemma-gem](https://github.com/kessler/gemma-gem) (⭐ 976) - TypeScript - 브라우저 WebGPU에서 Gemma 모델을 온디바이스로 실행하는 도구
- 2026-03-23 - [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) (⭐ 41,894) - Rust - 내 하드웨어에서 실행 가능한 모델과 제공자를 찾는 CLI
- 2025-01-24 - [sauravpanda/BrowserAI](https://github.com/sauravpanda/BrowserAI) (⭐ 1,455) - TypeScript - 브라우저 안에서 로컬 LLM을 실행하는 도구

#### 모델 훈련과 파인튜닝 (3)

- 2026-12-05 - [metal-rl/MetalRL](https://github.com/metal-rl/MetalRL) (⭐ 24) - Python - MLX와 Metal 기반 Apple Silicon용 RLVR 강화학습 프레임워크
- 2026-07-25 - [shootthesound/Fizgig](https://github.com/shootthesound/Fizgig) (⭐ 913) - Python - Klein 9B, Krea 2 등 이미지/비디오/음악 모델용 LoRA·파인튜닝 스튜디오
- 2026-03-13 - [karpathy/nanochat](https://github.com/karpathy/nanochat) (⭐ 61,503) - Python - 작은 비용으로 ChatGPT 유사 시스템을 구현하는 학습 프로젝트

#### 게이트웨이/프록시/LLMOps (7)

- 2026-07-23 - [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) (⭐ 19,201) - TypeScript - Codex와 Claude Code용 유니버설 프로바이더 프록시 — 어떤 LLM이든 Codex CLI/App/SDK, Claude Code에서 사용
- 2026-06-22 - [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) (⭐ 61,219) - Go - 여러 AI 코딩 CLI를 OpenAI/Gemini/Claude 호환 API로 감싸는 프록시
- 2026-04-24 - [ENTERPILOT/GoModel](https://github.com/ENTERPILOT/GoModel) (⭐ 1,493) - Go - 여러 LLM 제공자를 OpenAI 호환 API로 묶는 Go 기반 AI 게이트웨이
- 2026-04-18 - [tensorzero/tensorzero](https://github.com/tensorzero/tensorzero) (⭐ 11,704) - Rust - LLM 게이트웨이, 관측성, 평가, 최적화를 통합한 LLMOps 플랫폼 (보관됨)
- 2026-04-11 - [BerriAI/litellm](https://github.com/BerriAI/litellm) (⭐ 65,642) - Python - 여러 LLM API를 OpenAI 형식으로 호출하는 SDK와 프록시 서버
- 2026-04-11 - [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) (⭐ 95,986) - TypeScript - 여러 AI 제공자를 단일 엔드포인트로 묶고 자동 대체와 압축을 지원하는 게이트웨이
- 2026-03-13 - [automazeio/vibeproxy](https://github.com/automazeio/vibeproxy) (⭐ 3,417) - Swift - Claude Code와 ChatGPT 구독을 AI 코딩 도구에서 쓰게 해주는 macOS 메뉴바 앱

### AI 앱, 채팅 UI, 워크플로 빌더 (14)

#### 워크플로/AI 앱 플랫폼 (5)

- 2026-10-10 - [cloudflare/cloudflare-os](https://github.com/cloudflare/cloudflare-os) (⭐ 12,201) - TypeScript - Cloudflare Workers 기반 에이전트 워크스페이스 — 문서 작성, 앱 빌드, 회사 맥락 기반 에이전트 실행
- 2026-06-22 - [BuilderIO/agent-native](https://github.com/BuilderIO/agent-native) (⭐ 7,889) - TypeScript - 에이전트 네이티브 애플리케이션을 만들기 위한 프레임워크
- 2026-03-21 - [langgenius/dify](https://github.com/langgenius/dify) (⭐ 163,623) - Python - 에이전트형 워크플로 개발을 위한 프로덕션 지향 플랫폼
- 2026-03-10 - [langflow-ai/langflow](https://github.com/langflow-ai/langflow) (⭐ 157,464) - Python - AI 에이전트와 워크플로를 만들고 배포하는 시각적 플랫폼
- 2026-01-07 - [n8n-io/n8n](https://github.com/n8n-io/n8n) (⭐ 215,270) - TypeScript - AI 기능을 포함한 공정 코드 기반 워크플로 자동화 플랫폼

#### AI 앱 빌더 (3)

- 2026-08-23 - [dyad-sh/dyad](https://github.com/dyad-sh/dyad) (⭐ 22,686) - TypeScript - 파워 유저를 위한 로컬 오픈소스 AI 앱 빌더 — v0/Lovable/Replit/Bolt 대안
- 2026-06-29 - [firecrawl/open-lovable](https://github.com/firecrawl/open-lovable) (⭐ 29,110) - TypeScript - 웹사이트를 클론해 현대적인 React 앱으로 재생성하는 도구
- 2025-12-10 - [cloudflare/vibesdk](https://github.com/cloudflare/vibesdk) (⭐ 5,516) - TypeScript - Cloudflare 스택 위에서 바이브 코딩 플랫폼을 만드는 오픈소스 SDK

#### 채팅 UI와 Generative UI (6)

- 2026-11-07 - [vercel-labs/json-render](https://github.com/vercel-labs/json-render) (⭐ 20,201) - TypeScript - 미리 정의한 컴포넌트 카탈로그 안에서 AI가 UI를 생성하게 하는 Generative UI 프레임워크
- 2026-06-04 - [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) (⭐ 23,876) - TypeScript - AG-UI: 에이전트-유저 인터랙션 프로토콜 — 프론트엔드 앱에 에이전트 연결
- 2026-06-04 - [CopilotKit/CopilotKit](https://github.com/CopilotKit/CopilotKit) (⭐ 39,395) - TypeScript - 에이전트 & Generative UI를 위한 프론트엔드 스택 — React, Angular, Mobile, Slack
- 2026-03-09 - [open-webui/open-webui](https://github.com/open-webui/open-webui) (⭐ 161,904) - Svelte - Ollama와 OpenAI API 등을 지원하는 사용자 친화 AI 인터페이스
- 2025-11-05 - [assistant-ui/assistant-ui](https://github.com/assistant-ui/assistant-ui) (⭐ 13,755) - TypeScript - AI 채팅 인터페이스를 만들기 위한 TypeScript/React 라이브러리
- 2025-05-27 - [ibelick/prompt-kit](https://github.com/ibelick/prompt-kit) (⭐ 3,223) - TypeScript - AI 앱 인터페이스를 위한 접근성 높은 컴포넌트 빌딩 블록

### MCP, 브라우저/데스크톱 자동화, 에이전트 도구 (29)

#### MCP 에코시스템 (6)

- 2026-10-26 - [Pomerado/pomerado](https://github.com/Pomerado/pomerado) (⭐ 1,885) - TypeScript - API가 없는 웹사이트도 MCP 연동으로 바꿔주는 도구
- 2026-02-27 - [getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP) (⭐ 6,685) - TypeScript - iOS와 macOS 개발을 위한 Xcode 빌드 MCP 서버와 CLI
- 2026-01-22 - [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) (⭐ 93,140) - TypeScript - Model Context Protocol 서버 모음
- 2025-05-18 - [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) (⭐ 99,539) - MCP 서버를 모은 목록
- 2025-03-27 - [modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) (⭐ 13,981) - TypeScript - MCP 서버와 클라이언트를 위한 공식 TypeScript SDK
- 2025-03-26 - [AgentDeskAI/browser-tools-mcp](https://github.com/AgentDeskAI/browser-tools-mcp) (⭐ 7,348) - TypeScript - Cursor 등 MCP 호환 IDE에서 브라우저 로그를 확인하는 도구

#### 브라우저/웹 자동화 (12)

- 2026-12-01 - [citrolabs/ego-lite](https://github.com/citrolabs/ego-lite) (⭐ 29,576) - JavaScript - 로그인된 브라우저 상태를 AI 에이전트와 공유하는 자동화용 브라우저
- 2026-08-29 - [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) (⭐ 11,212) - TypeScript - 작업을 방해하지 않고 실제 로그인 브라우저를 AI 에이전트가 쓰게 하는 CLI + 확장
- 2026-07-21 - [KnockOutEZ/wigolo](https://github.com/KnockOutEZ/wigolo) (⭐ 5,742) - TypeScript - AI 코딩 에이전트용 로컬 우선 웹 검색, 본문 수집, 크롤링 MCP 서버 — 수집은 API 키 불필요
- 2026-07-09 - [tiliondev/fortress](https://github.com/tiliondev/fortress) (⭐ 841) - Python - 스크래퍼와 브라우저 에이전트 차단을 막는 스텔스 Chromium 엔진 — 한 줄 변경
- 2026-07-01 - [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) (⭐ 123,290) - Python - 에이전트가 Twitter, Reddit, YouTube, GitHub 등 웹 자료를 읽고 검색하게 해주는 CLI
- 2026-06-10 - [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura) (⭐ 43,051) - Rust - AI 에이전트와 웹 스크래핑을 위한 헤드리스 브라우저
- 2026-04-03 - [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) (⭐ 56,759) - Rust - AI 에이전트를 위한 브라우저 자동화 CLI
- 2026-03-25 - [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) (⭐ 33,763) - JavaScript - 웹사이트를 CLI로 바꾸고 로그인된 Chrome을 자동화하는 에이전트용 도구
- 2026-03-15 - [lightpanda-io/browser](https://github.com/lightpanda-io/browser) (⭐ 43,813) - Zig - AI와 자동화를 위해 설계된 경량 헤드리스 브라우저
- 2026-03-10 - [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) (⭐ 110,427) - Python - 단일 요청부터 대규모 크롤링까지 처리하는 적응형 웹 스크래핑 프레임워크
- 2026-01-07 - [browserbase/stagehand](https://github.com/browserbase/stagehand) (⭐ 26,409) - TypeScript - 브라우저 에이전트를 만들기 위한 SDK
- 2025-04-29 - [magnitudedev/browser-agent](https://github.com/magnitudedev/browser-agent) (⭐ 4,172) - TypeScript - 비전 우선 방식의 오픈소스 브라우저 에이전트

#### 데스크톱/모바일 제어 (8)

- 2026-12-23 - [lymvista/DeskDive](https://github.com/lymvista/DeskDive) (⭐ 5,957) - Rust - AI 모델에 화면 관찰과 마우스/키보드 제어를 제공하는 Rust 네이티브 데스크톱 제어 도구
- 2026-12-10 - [vercel-labs/screen-relay](https://github.com/vercel-labs/screen-relay) (⭐ 555) - C++ - 사람과 AI 에이전트가 함께 보고 조작하는 저지연 데스크톱 스트리밍 도구
- 2026-12-01 - [trycua/cua](https://github.com/trycua/cua) (⭐ 36,957) - Rust - 컴퓨터 사용 에이전트를 위한 오픈소스 드라이버, 크로스 OS 샌드박스, 벤치마크
- 2026-10-23 - [google/artemis](https://github.com/google/artemis) (⭐ 19,467) - Python - 자연어 지시로 실제 Android 기기를 조작하는 자동화 도구 — MCP 연동 지원
- 2026-10-05 - [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) (⭐ 11,551) - TypeScript - iOS, Android, 에뮬레이터/시뮬레이터, 실기기 자동화용 모바일 MCP 서버
- 2026-06-26 - [google-gemini/gemini-android-computer-use-quickstart](https://github.com/google-gemini/gemini-android-computer-use-quickstart) (⭐ 95) - Python - Gemini 기반 Android 컴퓨터 사용 에이전트를 빠르게 시작하는 예제
- 2026-05-27 - [microsoft/CUAWright](https://github.com/microsoft/CUAWright) (⭐ 6,120) - Python - 코딩 모델로 브라우저와 Ubuntu 데스크톱 작업을 자동화하는 에이전트 프레임워크
- 2026-05-06 - [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) (⭐ 29,507) - Rust - 운영체제 접근성 트리로 데스크톱 앱을 제어하는 에이전트용 CLI

#### 에이전트용 CLI (3)

- 2026-11-23 - [google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli) (⭐ 5,669) - Go - 코딩 에이전트와 스크립트에서 Gemini API를 쓰게 하는 실험적 CLI
- 2026-04-27 - [googleworkspace/cli](https://github.com/googleworkspace/cli) (⭐ 32,904) - Rust - Drive, Gmail, Calendar 등 Google Workspace를 다루는 CLI
- 2026-03-15 - [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) (⭐ 75,656) - Python - 소프트웨어를 에이전트가 다루기 쉬운 CLI 형태로 만드는 도구

### 개발 생산성/CLI 도구 (4)

- 2026-08-22 - [alltuner/git-sprout](https://github.com/alltuner/git-sprout) (⭐ 28) - Rust - 디스크 블록을 공유해 git worktree add를 대체하는 드롭인 도구
- 2026-01-08 - [x-cmd/x-cmd](https://github.com/x-cmd/x-cmd) (⭐ 4,785) - Awk - AI 에이전트와 함께 쓰기 좋은 셸 확장 도구
- 2025-11-27 - [requestly/requestly](https://github.com/requestly/requestly) (⭐ 6,772) - 비공개 소스 Requestly API 클라이언트의 이슈와 로드맵을 모은 커뮤니티 저장소
- 2025-11-11 - [jesseduffield/lazygit](https://github.com/jesseduffield/lazygit) (⭐ 84,661) - Go - Git 명령을 터미널 UI로 쉽게 다루는 도구

### 디자인, UI 생성, 프로토타이핑 (6)

- 2026-06-06 - [NomaDamas/slides-grab](https://github.com/NomaDamas/slides-grab) (⭐ 1,246) - HTML - Claude Code / Codex에서 슬라이드를 생성하는 하네스 + 에디터 + 린터
- 2026-05-03 - [nexu-io/open-design](https://github.com/nexu-io/open-design) (⭐ 113,330) - TypeScript - 로컬 우선 방식의 오픈소스 AI 디자인 및 프로토타이핑 도구
- 2026-04-27 - [penpot/penpot](https://github.com/penpot/penpot) (⭐ 63,718) - Clojure - 디자인과 코드 협업을 위한 오픈소스 디자인 도구
- 2026-04-04 - [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (⭐ 145,346) - 코딩 에이전트가 UI를 맞춰 만들 수 있도록 DESIGN.md 예시를 모은 목록
- 2026-03-15 - [open-pencil/open-pencil](https://github.com/open-pencil/open-pencil) (⭐ 11,042) - TypeScript - AI 네이티브 오픈소스 디자인 편집기
- 2026-01-28 - [vibeflowing-inc/vibe_figma](https://github.com/vibeflowing-inc/vibe_figma) (⭐ 854) - TypeScript - Figma 디자인을 React 코드로 변환하는 도구

### 프론트엔드, 웹 프레임워크, 앱 라이브러리 (27)

#### 앱 프레임워크와 빌드 도구 (8)

- 2026-12-16 - [vercel-labs/tui](https://github.com/vercel-labs/tui) (⭐ 975) - TypeScript - TypeScript로 작성해 네이티브 실행 파일로 컴파일하는 터미널 앱 라이브러리
- 2026-11-16 - [anomalyco/textjs](https://github.com/anomalyco/textjs) (⭐ 320) - TypeScript - 브라우저 콘솔에 렌더링하는 앱을 만드는 React 프레임워크
- 2026-11-11 - [expo/exact](https://github.com/expo/exact) (⭐ 6,423) - Rust - 웹, iOS, Android, 데스크톱 앱을 만드는 Rust 기반 에이전트 네이티브 앱 프레임워크
- 2026-05-09 - [vercel-labs/native](https://github.com/vercel-labs/native) (⭐ 7,894) - Zig - TypeScript와 Native 마크업으로 네이티브 데스크톱 앱을 만드는 실험적 SDK
- 2025-05-29 - [AlexSergey/rockpack](https://github.com/AlexSergey/rockpack) (⭐ 1,140) - TypeScript - SSR, 번들링, 린팅 등을 포함한 경량 React 앱 설정 도구
- 2025-04-22 - [fastify/fastify-vite](https://github.com/fastify/fastify-vite) (⭐ 1,130) - TypeScript - Fastify와 Vite를 연동하는 플러그인
- 2025-02-24 - [TanStack/cli](https://github.com/TanStack/cli) (⭐ 1,306) - TypeScript - TanStack 앱 생성과 문서 검색, JSON 출력을 지원하는 CLI
- 2025-01-21 - [bigskysoftware/htmx](https://github.com/bigskysoftware/htmx) (⭐ 49,711) - JavaScript - HTML만으로 강력한 상호작용을 구현하는 웹 도구

#### UI 컴포넌트, 아이콘, 레이아웃 (7)

- 2026-09-20 - [syabro/neat-annotations](https://github.com/syabro/neat-annotations) (⭐ 1,203) - HTML - 웹페이지에 손그림풍 화살표와 메모를 넣는 CSS 라이브러리
- 2026-09-04 - [Jakubantalik/Libraries.dev](https://github.com/Jakubantalik/Libraries.dev) (⭐ 5,624) - TypeScript - AI 에이전트를 위한 고품질 UI 라이브러리 모음 — Border beam, Orbs, Metal 등
- 2026-06-10 - [vorpus/performativeUI](https://github.com/vorpus/performativeUI) (⭐ 950) - TypeScript - AI 스타트업풍 디자인을 풍자한 React 컴포넌트 모음
- 2026-05-23 - [chenglou/pretext](https://github.com/chenglou/pretext) (⭐ 51,236) - TypeScript - 빠르고 정확한 텍스트 측정과 레이아웃 계산을 위한 라이브러리
- 2026-01-26 - [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) (⭐ 54,956) - JavaScript - 기억에 남는 웹사이트를 위한 애니메이션 React 컴포넌트 모음
- 2025-12-20 - [pqoqubbw/icons](https://github.com/pqoqubbw/icons) (⭐ 8,417) - TypeScript - 정교하게 만든 애니메이션 아이콘 모음
- 2025-11-12 - [palantir/blueprint](https://github.com/palantir/blueprint) (⭐ 22,311) - TypeScript - 웹용 React UI 툴킷

#### 차트와 그래픽 (6)

- 2026-08-28 - [vercel-labs/vgpu](https://github.com/vercel-labs/vgpu) (⭐ 2,929) - TypeScript - 브라우저와 Node에서 같은 코드로 동작하는 TypeScript WebGPU 라이브러리
- 2026-07-31 - [ganapativs/microcharts](https://github.com/ganapativs/microcharts) (⭐ 209) - TypeScript - LLM과 인간을 위한 React 워드 사이즈 차트 — 106개 차트 타입, 런타임 의존성 없음
- 2026-07-30 - [microsoft/flint-chart](https://github.com/microsoft/flint-chart) (⭐ 4,662) - TypeScript - AI 에이전트가 간단한 차트 스펙으로 표현력 좋은 차트를 만들게 하는 시각화 언어
- 2026-06-16 - [sparkjsdev/spark](https://github.com/sparkjsdev/spark) (⭐ 4,182) - TypeScript - Three.js용 3D Gaussian Splatting 렌더러
- 2026-06-10 - [HarryStevens/geometric](https://github.com/HarryStevens/geometric) (⭐ 1,108) - JavaScript - 기하학 연산을 위한 JavaScript 라이브러리
- 2026-06-04 - [plotly/plotly.js](https://github.com/plotly/plotly.js) (⭐ 18,435) - JavaScript - 오픈소스 JavaScript 차트 라이브러리 — Plotly와 Dash의 기반

#### 앱 데이터와 개발 유틸리티 (6)

- 2026-07-08 - [QuadDepo/env.style](https://github.com/QuadDepo/env.style) (⭐ 246) - TypeScript - 환경별로 파비콘 색을 바꿔 탭을 구분하게 하는 Next.js/Vite 도구
- 2026-06-10 - [rocicorp/mono](https://github.com/rocicorp/mono) (⭐ 3,473) - TypeScript - 클라이언트와 서버 데이터를 동기화하는 Zero와 Replicache 모노레포
- 2026-05-27 - [franciscop/brownies](https://github.com/franciscop/brownies) (⭐ 2,561) - TypeScript - 쿠키, localStorage, sessionStorage, DB 저장소를 다루는 작은 브라우저 저장소 라이브러리
- 2026-05-13 - [open-circle/valibot](https://github.com/open-circle/valibot) (⭐ 9,188) - TypeScript - 구조화된 데이터를 검증하는 모듈형 타입 안전 스키마 라이브러리
- 2026-01-18 - [ultroned/xray-react](https://github.com/ultroned/xray-react) (⭐ 188) - JavaScript - UI 요소를 클릭해 로컬 IDE의 소스 코드 위치를 여는 React 레이아웃 디버깅 도구
- 2025-02-04 - [wevm/wagmi](https://github.com/wevm/wagmi) (⭐ 6,770) - TypeScript - Ethereum 앱을 위한 반응형 프리미티브

### 보안, 평가, 관측성, 품질 (31)

#### 보안 (5)

- 2026-07-06 - [elder-plinius/T3MP3ST](https://github.com/elder-plinius/T3MP3ST) (⭐ 7,553) - TypeScript - 멀티 에이전트 기반 자율 레드팀 플랫폼
- 2026-06-05 - [anthropics/defending-code-reference-harness](https://github.com/anthropics/defending-code-reference-harness) (⭐ 8,105) - Python - 위협 모델링, 스캐닝, 트라이지, 패칭을 위한 보안 스킬 하네스
- 2026-05-30 - [Hack-with-Github/Awesome-Hacking](https://github.com/Hack-with-Github/Awesome-Hacking) (⭐ 128,998) - 해커, 펜테스터, 보안 연구자를 위한 다양한 awesome 목록 모음
- 2026-05-13 - [vercel-labs/deepsec](https://github.com/vercel-labs/deepsec) (⭐ 8,770) - TypeScript - 코딩 에이전트로 코드베이스 보안 취약점을 찾는 보안 하네스
- 2025-06-01 - [tiagozip/cap](https://github.com/tiagozip/cap) (⭐ 8,798) - JavaScript - 개인정보 보호를 우선하는 셀프호스팅 CAPTCHA

#### 평가/벤치마크 (7)

- 2026-12-23 - [NousResearch/hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution) (⭐ 6,125) - Python - Hermes Agent의 스킬, 도구 설명, 프롬프트를 개선하고 회귀를 점검하는 연구 툴킷
- 2026-11-23 - [google-deepmind/gbench](https://github.com/google-deepmind/gbench) (⭐ 356) - Python - Gemma 등 오픈 웨이트 LLM의 품질, 서빙 성능, 출시 준비도를 평가하는 벤치마크 하네스
- 2026-09-28 - [wbopan/tastebench](https://github.com/wbopan/tastebench) (⭐ 49) - Python - 실제 의사결정 지점에서 LLM 에이전트의 장기 판단을 측정하는 벤치마크
- 2026-05-27 - [strangeloopcanon/benchbench](https://github.com/strangeloopcanon/benchbench) (⭐ 9) - Python - 강한 모델도 쉽게 풀지 못하는 벤치마크를 모델이 직접 만들고 평가하는 실험 하네스
- 2026-05-08 - [facebookresearch/ProgramBench](https://github.com/facebookresearch/ProgramBench) (⭐ 999) - Python - 언어 모델이 프로그램을 처음부터 재구성할 수 있는지 평가하는 벤치마크
- 2026-03-11 - [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) (⭐ 28,788) - TypeScript - 프롬프트, 에이전트, RAG를 테스트하고 보안 점검하는 도구
- 2025-08-30 - [privatenumber/minification-benchmarks](https://github.com/privatenumber/minification-benchmarks) (⭐ 1,628) - TypeScript - JavaScript 미니파이어들의 성능을 비교하는 벤치마크

#### 관측성 (4)

- 2026-04-23 - [junhoyeo/tokscale](https://github.com/junhoyeo/tokscale) (⭐ 6,084) - Rust - 여러 AI 코딩 도구의 토큰 사용량을 추적하는 CLI
- 2026-04-20 - [langfuse/langfuse](https://github.com/langfuse/langfuse) (⭐ 39,002) - TypeScript - LLM 관측성, 평가, 프롬프트 관리, 데이터셋을 다루는 LLM 엔지니어링 플랫폼
- 2026-02-23 - [robinebers/openusage](https://github.com/robinebers/openusage) (⭐ 4,749) - Swift - AI 구독과 사용량을 추적해 낭비를 줄이는 오픈소스 도구
- 2026-01-08 - [tobilg/ai-observer](https://github.com/tobilg/ai-observer) (⭐ 313) - Go - AI 코딩 어시스턴트를 위한 로컬 관측성 도구

#### 앱 테스트와 QA (5)

- 2026-12-06 - [jchiatt/react-chaos](https://github.com/jchiatt/react-chaos) (⭐ 620) - TypeScript - React 앱에 카오스 엔지니어링을 적용하는 테스트 도구
- 2026-11-12 - [github/scientist](https://github.com/github/scientist) (⭐ 7,812) - Ruby - 핵심 코드 경로를 안전하게 리팩터링하기 위한 Ruby 라이브러리
- 2026-10-10 - [e2e-inc/e2e](https://github.com/e2e-inc/e2e) (⭐ 15,356) - TypeScript - 자연어 단계와 로케이터를 함께 쓰는 웹·모바일·데스크톱 E2E 테스트 프레임워크
- 2026-01-28 - [web-infra-dev/midscene](https://github.com/web-infra-dev/midscene) (⭐ 16,065) - TypeScript - 화면을 보고 조작하는 비전 기반 웹·모바일·데스크톱 E2E 테스트 프레임워크
- 2025-12-20 - [cloudflare/telescope](https://github.com/cloudflare/telescope) (⭐ 309) - TypeScript - 브라우저별 웹 성능 지표와 로딩 관측 데이터를 수집하는 테스트 도구

#### 코드 품질/형식 검증 (10)

- 2026-12-24 - [kitten/react-tla](https://github.com/kitten/react-tla) (⭐ 171) - JavaScript - TLA+ 모델로 React 코드의 버그를 찾는 검증 도구
- 2026-12-04 - [praveenperera/warpspec](https://github.com/praveenperera/warpspec) (⭐ 90) - Rust - GPU와 멀티코어 CPU에서 실행하는 TLA+ 모델 체커
- 2026-11-07 - [aidenybai/tla-ts](https://github.com/aidenybai/tla-ts) (⭐ 1,540) - TLA - TypeScript 코드를 TLA+로 변환해 형식 검증하는 도구
- 2026-10-10 - [haydenbleasel/ultracite](https://github.com/haydenbleasel/ultracite) (⭐ 3,410) - TypeScript - 제로 설정 고집적 린터/포매터
- 2026-09-20 - [thedaviddias/Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist) (⭐ 75,073) - MDX - 인간과 AI 에이전트를 위한 현대 웹 개발 필수 체크리스트
- 2026-08-17 - [dmmulroy/anti-slop](https://github.com/dmmulroy/anti-slop) (⭐ 6,808) - TypeScript - 근거 부족한 TypeScript/JavaScript 패턴을 거부하는 Oxlint 규칙 모음
- 2026-06-05 - [nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect) (⭐ 1,953) - TypeScript - 불필요한 React Effect를 잡아 더 간단하고 빠른 코드로 만드는 ESLint 플러그인
- 2026-03-04 - [millionco/react-doctor](https://github.com/millionco/react-doctor) (⭐ 15,356) - TypeScript - 에이전트가 작성한 React 코드의 문제를 잡는 도구
- 2026-01-07 - [aidenybai/react-scan](https://github.com/aidenybai/react-scan) (⭐ 21,885) - TypeScript - React 성능 문제를 스캔하고 수정하는 도구
- 2025-11-03 - [3ru/eslint-plugin-baseline-js](https://github.com/3ru/eslint-plugin-baseline-js) (⭐ 238) - TypeScript - JavaScript Baseline 준수를 검사하는 ESLint 플러그인

### 학습, 연구, Awesome 목록, 참고자료 (18)

#### AI·LLM·에이전트 학습과 연구 (11)

- 2026-11-27 - [eelbaz/Recursive-Self-Improving-Loopers](https://github.com/eelbaz/Recursive-Self-Improving-Loopers) (⭐ 669) - Python - Looped MoE 모델의 루프 제어 가중치를 스스로 개선하는 재귀적 자기 개선 연구
- 2026-06-30 - [humanlayer/12-factor-agents](https://github.com/humanlayer/12-factor-agents) (⭐ 27,792) - TypeScript - 프로덕션용 LLM 에이전트 소프트웨어를 설계하기 위한 12가지 원칙
- 2026-06-25 - [astrid-runtime/book](https://github.com/astrid-runtime/book) (⭐ 7,442) - Perl - Astrid OS 커널, 캡슐, ABI, 보안 모델을 설명하는 공식 참고서
- 2026-06-22 - [FareedKhan-dev/train-llm-from-scratch](https://github.com/FareedKhan-dev/train-llm-from-scratch) (⭐ 13,684) - Python - 데이터 다운로드부터 텍스트 생성까지 LLM 학습 과정을 따라가는 실습 자료
- 2026-06-19 - [owainlewis/awesome-artificial-intelligence](https://github.com/owainlewis/awesome-artificial-intelligence) (⭐ 16,987) - Python - AI 강의, 책, 논문, 자료를 모은 큐레이션 목록
- 2026-05-27 - [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) (⭐ 84,026) - Python - AI 엔지니어링을 처음부터 배우고 만들어보는 실습형 학습 자료
- 2026-04-27 - [microsoft/PhiCookBook](https://github.com/microsoft/PhiCookBook) (⭐ 3,913) - Jupyter Notebook - Microsoft Phi 계열 소형 언어 모델을 시작하기 위한 예제와 가이드
- 2026-04-18 - [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) (⭐ 125,895) - Jupyter Notebook - 생성형 AI 개발을 시작하기 위한 입문 강의 자료
- 2026-03-20 - [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) (⭐ 81,970) - Python - Claude Code형 에이전트 하네스를 Python으로 처음부터 만드는 학습 자료
- 2026-03-20 - [mlabonne/llm-course](https://github.com/mlabonne/llm-course) (⭐ 85,933) - LLM을 배우기 위한 로드맵과 Colab 자료
- 2026-01-06 - [nibzard/awesome-agentic-patterns](https://github.com/nibzard/awesome-agentic-patterns) (⭐ 5,141) - HTML - 에이전트형 AI 패턴과 참고 자료를 모은 목록

#### 일반 개발·참고자료 (7)

- 2026-08-14 - [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm) (⭐ 34,949) - Rust - X의 For You 피드 추천 알고리즘 공개 코드
- 2026-07-28 - [liquidslr/system-design-notes](https://github.com/liquidslr/system-design-notes) (⭐ 30,042) - System Design Interview 책의 노트
- 2026-05-24 - [google/eng-practices](https://github.com/google/eng-practices) (⭐ 23,267) - Google의 엔지니어링 실무와 코드 리뷰 원칙을 정리한 문서 (보관됨)
- 2026-04-28 - [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) (⭐ 570,820) - Markdown - 기술을 직접 다시 만들어보며 프로그래밍을 익히는 학습 자료 모음
- 2026-04-27 - [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) (⭐ 381,326) - Python - 대규모 시스템 설계와 면접 준비를 위한 학습 자료
- 2026-03-13 - [public-apis/public-apis](https://github.com/public-apis/public-apis) (⭐ 506,126) - Python - 무료 공개 API를 모은 목록
- 2025-02-25 - [e18e/e18e](https://github.com/e18e/e18e) (⭐ 782) - JavaScript - JavaScript 생태계의 의존성 정리와 성능 개선을 위한 커뮤니티 프로젝트

### 네이티브, 미디어, 모바일/데스크톱 유틸리티 (22)

#### 이미지/영상/음성 생성 (10)

- 2026-12-17 - [huggingface/diffusers](https://github.com/huggingface/diffusers) (⭐ 35,184) - Python - 이미지, 비디오, 오디오 생성을 위한 PyTorch 디퓨전 모델 라이브러리
- 2026-08-20 - [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) (⭐ 134,868) - Python - 완전 로컬 ElevenLabs 대안 — 음성 클로닝, 음성 디자인, 비디오 더빙, 받아쓰기, 전사, 오디오북 제작
- 2026-07-10 - [Blaizzy/mlx-video](https://github.com/Blaizzy/mlx-video) (⭐ 347) - Python - Mac MLX에서 이미지·비디오·오디오 생성 모델 추론/파인튜닝 패키지
- 2026-07-10 - [mflux-community/mflux](https://github.com/mflux-community/mflux) (⭐ 2,768) - Python - Mac에서 이미지 생성·편집 모델을 실행하는 Apple MLX 구현 모음
- 2026-07-10 - [Acelogic/LTX-2-MLX](https://github.com/Acelogic/LTX-2-MLX) (⭐ 119) - Python - LTX-2.0과 2.3 영상 생성 모델의 Apple MLX 구현
- 2026-07-09 - [nkxx188/ComfyUI-Krea2-StyleTransfer](https://github.com/nkxx188/ComfyUI-Krea2-StyleTransfer) (⭐ 261) - Python - 학습 없이 참조 이미지의 스타일을 Krea2 결과물에 입히는 ComfyUI 노드
- 2026-05-31 - [meituan-longcat/LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) (⭐ 9,988) - Python - AI 대형 모델 기반 비디오 생성 도구
- 2026-05-27 - [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) (⭐ 150,596) - Python - AI 대형 모델로 짧은 영상을 한 번에 생성하는 자동화 도구
- 2026-04-27 - [microsoft/VibeVoice](https://github.com/microsoft/VibeVoice) (⭐ 57,905) - Python - 오픈소스 음성 AI 프로젝트
- 2026-03-29 - [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) (⭐ 101,546) - Python - 단일 이미지로 실시간 얼굴 교체 영상을 만드는 도구

#### 영상 편집/녹화 (6)

- 2026-11-11 - [paulirish/chrome-capture](https://github.com/paulirish/chrome-capture) (⭐ 600) - TypeScript - Chrome 탭의 영상과 소리를 최대 120fps, 2160p로 캡처하는 도구
- 2026-05-31 - [webadderallorg/Recordly](https://github.com/webadderallorg/Recordly) (⭐ 38,851) - TypeScript - 편집 기술 없이도 세련된 데모 비디오 제작 — Mac, Windows, Linux
- 2026-05-12 - [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut) (⭐ 100,962) - TypeScript - 오픈소스 영상 편집 앱
- 2026-04-18 - [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (⭐ 113,078) - TypeScript - HTML로 영상을 렌더링하는 에이전트 친화 도구
- 2026-04-01 - [siddharthvaddem/openscreen](https://github.com/siddharthvaddem/openscreen) (⭐ 40,032) - TypeScript - 구독이나 워터마크 없이 제품 데모 영상을 만드는 오픈소스 도구 (보관됨)
- 2026-01-25 - [remotion-dev/remotion](https://github.com/remotion-dev/remotion) (⭐ 81,235) - TypeScript - React로 영상을 프로그래밍 방식으로 만드는 도구

#### 네이티브 앱/기기 도구 (6)

- 2026-10-22 - [kksimp/Mac.apk](https://github.com/kksimp/Mac.apk) (⭐ 4,732) - Java - Apple Silicon Mac에서 Android 앱을 네이티브로 실행하는 도구
- 2026-09-12 - [omacom/omarchy](https://github.com/omacom/omarchy) (⭐ 48,972) - Shell - DHH가 만든 Linux 배포판
- 2026-06-30 - [textbee/textbee](https://github.com/textbee/textbee) (⭐ 3,471) - TypeScript - 안드로이드폰을 SMS 게이트웨이로 바꾸는 오픈소스 도구
- 2026-06-11 - [tonhowtf/omniget](https://github.com/tonhowtf/omniget) (⭐ 15,085) - Rust - 미디어·강의 다운로드와 에이전트용 로컬 MCP 서버를 제공하는 데스크톱 앱
- 2026-05-15 - [ruvnet/RuView](https://github.com/ruvnet/RuView) (⭐ 110,239) - Rust - 일반 WiFi 신호로 실시간 공간 인식, 생체 신호, 존재 감지를 수행하는 도구
- 2026-05-13 - [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) (⭐ 159,003) - C - 안드로이드 기기 화면을 표시하고 제어하는 도구

### 도메인 AI, 금융, 법률, 마케팅 (9)

- 2026-06-29 - [google-research/timesfm](https://github.com/google-research/timesfm) (⭐ 36,629) - Python - 시계열 예측을 위한 Google Research의 파운데이션 모델
- 2026-06-29 - [virattt/dexter](https://github.com/virattt/dexter) (⭐ 28,111) - TypeScript - 깊이 있는 금융 리서치를 수행하는 자율 에이전트
- 2026-06-27 - [every-app/open-seo](https://github.com/every-app/open-seo) (⭐ 31,323) - TypeScript - Semrush/Ahrefs 대안을 지향하는 오픈소스 SEO 분석 도구
- 2026-06-06 - [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) (⭐ 76,992) - Python - AI 기반 구직 신청 프레임워크 — Claude Code로 이력서 맞춤화, 자기소개서 작성, 면접 준비
- 2026-05-19 - [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) (⭐ 43,237) - Python - 개인 트레이딩 에이전트를 지향하는 LLM 기반 금융 자동화 프로젝트
- 2026-05-15 - [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) (⭐ 50,605) - Python - 금융 시장 데이터를 위한 파운데이션 모델 프로젝트
- 2026-04-11 - [legalize-kr/legalize-kr](https://github.com/legalize-kr/legalize-kr) (⭐ 1,570) - 대한민국 법령을 Markdown과 Git 커밋으로 관리하는 저장소
- 2026-03-20 - [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) (⭐ 127,211) - TypeScript - 기업, 시장, 리스크를 조사하는 LLM 기반 금융 리서치 CLI
- 2026-03-20 - [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) (⭐ 65,265) - Python - AI 에이전트 팀으로 헤지펀드 의사결정을 실험하는 프로젝트

### 클라우드, 컨테이너, 개발 인프라와 프로토콜 (14)

- 2026-11-16 - [libracoder/kiri](https://github.com/libracoder/kiri) (⭐ 18,895) - Rust - Docker Desktop을 대체하는 Rust 기반 경량 컨테이너 런타임 — macOS, Windows, Linux 지원
- 2026-11-14 - [aws/aws-emulator](https://github.com/aws/aws-emulator) (⭐ 11,121) - Rust - AWS API를 로컬에서 에뮬레이션하는 도구
- 2026-08-29 - [tailscale/tailcat](https://github.com/tailscale/tailcat) (⭐ 12,619) - Go - Tailscale 컨트롤 플레인 없이 두 기기를 암호화 터널로 잇는 netcat 방식 도구
- 2026-08-12 - [denoland/celld](https://github.com/denoland/celld) (⭐ 6,435) - 셀프호스티드 분산 Durable Objects — workerd에 통합되며 릴리스 종료 (보관됨)
- 2026-08-01 - [ciram-co/selfhost-buzz](https://github.com/ciram-co/selfhost-buzz) (⭐ 73) - Shell - Buzz 릴레이를 Tailscale 사설망에서 직접 호스팅하는 스크립트
- 2026-07-31 - [coollabsio/coolify](https://github.com/coollabsio/coolify) (⭐ 68,633) - PHP - Vercel/Heroku/Netlify 대안 셀프호스팅 PaaS — 정적 사이트, DB, 풀스택 앱, 360+ 원클릭 서비스
- 2026-06-24 - [HQarroum/docker-android](https://github.com/HQarroum/docker-android) (⭐ 8,028) - Shell - Android 에뮬레이터를 서비스처럼 실행하는 Docker 이미지
- 2026-06-18 - [EpicGames/lore](https://github.com/EpicGames/lore) (⭐ 9,537) - Rust - 차세대 오픈소스 버전 관리 시스템
- 2026-06-11 - [apple/container](https://github.com/apple/container) (⭐ 52,781) - Swift - macOS에서 경량 가상머신으로 Linux 컨테이너를 생성하고 실행하는 도구
- 2026-01-31 - [mmarinovic/React2AWS](https://github.com/mmarinovic/React2AWS) (⭐ 437) - TypeScript - React 컴포넌트처럼 AWS 인프라를 작성하는 도구
- 2026-01-22 - [punkpeye/pipenet](https://github.com/punkpeye/pipenet) (⭐ 536) - TypeScript - 로컬 서버를 즉시 공개 인터넷에 노출하는 도구
- 2026-01-06 - [huseyinbabal/taws](https://github.com/huseyinbabal/taws) (⭐ 2,271) - Rust - AWS 리소스를 터미널에서 확인하고 관리하는 TUI
- 2025-11-01 - [dabit3/x402-starter-kit](https://github.com/dabit3/x402-starter-kit) (⭐ 180) - TypeScript - x402 v2 결제 프로토콜로 유료 API를 만드는 스타터킷
- 2025-10-30 - [Dhaiwat10/x402-sovereign](https://github.com/Dhaiwat10/x402-sovereign) (⭐ 62) - TypeScript - x402 결제 facilitator를 직접 호스팅하기 위한 도구

## 메모

- 별표 날짜는 GitHub GraphQL API의 `starredAt` 기준입니다.
- star 수는 README 업데이트 당시 GitHub API의 `stargazerCount` 기준입니다.
- 카테고리는 최종 선별을 돕기 위한 작업 분류이며, 레포 성격이 바뀌면 다시 조정할 수 있습니다.
