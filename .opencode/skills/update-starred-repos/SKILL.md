# awesome-haxlys 스타 레포 업데이트 스킬

haxlys 계정의 GitHub starred 레포를 조회해 `README.md`에 반영합니다.

## 트리거

- "별표한 레포 최신화"
- "README 업데이트"
- "스타 레포 추가"
- "update starred repos"
- "sync stars"

## 워크플로

### 1. GitHub API로 스타 레포 전체 조회

```bash
# GraphQL — 최신 100개 (starredAt 내림차순)
gh api graphql -f query='
query {
  viewer {
    starredRepositories(first: 100, orderBy: {field: STARRED_AT, direction: DESC}) {
      pageInfo { hasNextPage endCursor }
      totalCount
      edges {
        starredAt
        node {
          nameWithOwner
          stargazerCount
          primaryLanguage { name }
          description
        }
      }
    }
  }
}' --jq '
  "총 \(.data.viewer.starredRepositories.totalCount)개",
  (.data.viewer.starredRepositories.edges[] |
    "\(.starredAt[0:10]) | \(.node.stargazerCount)⭐ | \(.node.primaryLanguage.name // "-") | \(.node.nameWithOwner) | \(.node.description // "")")
'
```

> ⚠️ `starredAt`은 REST API 대신 **GraphQL**로만 조회 가능. REST의 `GET /user/starred`는 `starred_at`이 null로 반환됨.

### 2. README에 없는 신규 레포 식별

README의 마지막 업데이트 날짜를 확인하고(`마지막 업데이트: YYYY-MM-DD`), 그 이후 `starredAt`인 레포 중 README에 없는 것만 선별.

README에 이미 있는 레포인지 확인:

```bash
grep "owner/repo" README.md
```

### 3. 신규 레포 분류

README의 19개 카테고리 중 적합한 곳에 배치하고, 하위 분류가 있으면 하위 분류까지 정한다. 아래 표와 README가 다르면 README의 `###`, `####` 제목을 따른다. 분류 기준:

| 카테고리 | 포함 대상 (`하위 분류`: 예시) |
|---|---|
| 자율 AI 에이전트와 AI 비서 | 지시를 받아 스스로 일하는 완성형 에이전트 (openclaw, hermes-agent, deer-flow) |
| AI 코딩 에이전트와 실행 환경 | 코딩 전용 에이전트와 하네스 (opencode, pi, MiMo-Code) |
| AI 코딩 에이전트 운영과 PR 자동화 | `작업 배정과 병렬 실행`: orca, multica, t3code<br>`반복 실행, 코드 리뷰, PR 자동화`: ralph-orchestrator, open-code-review |
| 스펙 기반 개발과 계획 도구 | 스펙이나 계획을 먼저 쓰고 구현하는 도구 (OpenSpec, spec-kit, pdd-kit) |
| 에이전트 스킬, 프롬프트, 운영 가이드 | `스킬 컬렉션 / Awesome 목록`: superpowers, awesome-claude-code<br>`디자인·프론트엔드 스킬`: impeccable, taste-skill<br>`보안·역공학 스킬`: security-audit-skill, reverse-skill<br>`제품·마케팅·금융·리서치 스킬`: pm-skills, finance-skills<br>`프롬프트, 룰, 운영 가이드`: awesome-cursorrules, claude-howto<br>`에이전트 운영/설정`: apm, ECC |
| 멀티 에이전트 프레임워크와 플랫폼 | 여러 에이전트의 협업과 조율 (crewAI, paperclip, ruflo) |
| 에이전트 프레임워크, 하네스, 실행 인프라 | `개발 프레임워크와 하네스`: langchain, agentscope<br>`샌드박스와 실행 런타임`: OpenSandbox, rivet |
| 에이전트 메모리, 컨텍스트, RAG, 코드 인텔리전스 | `에이전트 메모리/상태`: claude-mem, cognee<br>`코드 탐색과 저장소 문서화`: GitNexus, claude-context<br>`문서·데이터 컨텍스트와 RAG`: PageIndex, context7 |
| 모델 추론, 로컬 실행, 파인튜닝, 게이트웨이 | `서빙 엔진과 추론 최적화`: vllm, sglang<br>`로컬·온디바이스 실행`: ollama, MTPLX<br>`모델 훈련과 파인튜닝`: nanochat, Fizgig<br>`게이트웨이/프록시/LLMOps`: litellm, CLIProxyAPI |
| AI 앱, 채팅 UI, 워크플로 빌더 | `워크플로/AI 앱 플랫폼`: dify, n8n<br>`AI 앱 빌더`: dyad, vibesdk<br>`채팅 UI와 Generative UI`: open-webui, CopilotKit |
| MCP, 브라우저/데스크톱 자동화, 에이전트 도구 | `MCP 에코시스템`: servers, typescript-sdk<br>`브라우저/웹 자동화`: agent-browser, stagehand<br>`데스크톱/모바일 제어`: cua, mobile-mcp<br>`에이전트용 CLI`: CLI-Anything, gemini-api-cli |
| 개발 생산성/CLI 도구 | 개발자가 직접 쓰는 도구 (lazygit, x-cmd) |
| 디자인, UI 생성, 프로토타이핑 | 디자인 편집기와 UI 생성 도구 (penpot, open-design). 에이전트에 설치하는 디자인 스킬은 스킬 카테고리에 둠 |
| 프론트엔드, 웹 프레임워크, 앱 라이브러리 | `앱 프레임워크와 빌드 도구`: exact, htmx<br>`UI 컴포넌트, 아이콘, 레이아웃`: react-bits, blueprint<br>`차트와 그래픽`: plotly.js, spark<br>`앱 데이터와 개발 유틸리티`: valibot, wagmi |
| 보안, 평가, 관측성, 품질 | `보안`: deepsec, T3MP3ST<br>`평가/벤치마크`: promptfoo, ProgramBench<br>`관측성`: langfuse, tokscale<br>`앱 테스트와 QA`: midscene, e2e<br>`코드 품질/형식 검증`: react-doctor, ultracite |
| 학습, 연구, Awesome 목록, 참고자료 | `AI·LLM·에이전트 학습과 연구`: llm-course, 12-factor-agents<br>`일반 개발·참고자료`: system-design-primer, public-apis |
| 네이티브, 미디어, 모바일/데스크톱 유틸리티 | `이미지/영상/음성 생성`: diffusers, VibeVoice<br>`영상 편집/녹화`: OpenCut, remotion<br>`네이티브 앱/기기 도구`: scrcpy, omniget |
| 도메인 AI, 금융, 법률, 마케팅 | 특정 업무 분야의 AI와 데이터 (TradingAgents, legalize-kr, open-seo) |
| 클라우드, 컨테이너, 개발 인프라와 프로토콜 | 에이전트 전용이 아닌 인프라 (coolify, container, aws-emulator) |

### 4. 기존 레포 star 수 최신화

```bash
# 스타한 레포 전체의 현재 이름과 star 수
gh api graphql --paginate -f query='
query($endCursor: String) {
  viewer {
    starredRepositories(first: 100, after: $endCursor) {
      pageInfo { hasNextPage endCursor }
      nodes { nameWithOwner stargazerCount }
    }
  }
}' --jq '.data.viewer.starredRepositories.nodes[] | "\(.nameWithOwner)|\(.stargazerCount)"' > /tmp/star_counts.txt

# README에는 있지만 스타 목록에 없는 레포: 이름이나 주소가 바뀌었거나 스타를 해제한 것
grep -oE '^- [0-9-]{10} - \[[^]]+' README.md | sed 's/.*\[//' | sort -u > /tmp/repo_names.txt
cut -d'|' -f1 /tmp/star_counts.txt | sort | comm -23 /tmp/repo_names.txt - \
  | xargs -I{} sh -c 'n=$(gh api "repos/$1" --jq .full_name 2>/dev/null) || n="조회 실패"; echo "$1 -> $n"' _ {}
```

두 번째 명령에 새 이름이 나오면 README의 주소를 먼저 새 이름으로 고친다. 이름이 그대로 나오면 스타를 해제했거나 다른 레포가 그 주소를 쓰는 것이고, `조회 실패`는 삭제됐거나 비공개로 바뀐 것이다. 두 경우는 직접 확인한다.

그 후 README에서 정규식 `(⭐ [0-9,]+)`를 새 값으로 치환.

### 5. README 편집 규칙

**엔트리 형식** (기존 형식 엄격 유지):
```markdown
- YYYY-MM-DD - [owner/repo](https://github.com/owner/repo) (⭐ 123,456) - Language - 한국어 설명
```

- 언어가 `Unknown`이거나 없는 경우: `- 한국어 설명` (언어 생략)
- 날짜는 `starredAt`의 `YYYY-MM-DD`
- star 수는 `stargazers_count`를 천 단위 콤마로 포맷
- 설명은 한국어, 레포 description을 참고해 1줄로 작성

**변경해야 할 항목**:
1. 헤더: `마지막 업데이트: YYYY-MM-DD`, 총 스타 수
2. 빠른 탐색: 카테고리별 카운트와 앵커 링크
3. 각 섹션 헤더: `### 카테고리 (새 카운트)`와 `#### 하위 분류 (새 카운트)`
4. 기존 엔트리: star 수 최신화
5. 신규 엔트리: 날짜 내림차순 삽입 (각 섹션 또는 하위 섹션 첫 줄에 최신 날짜)

### 6. 검증

```bash
# 엔트리 총 개수 확인
grep -c 'github\.com/' README.md

# 중복 체크
grep -o 'github\.com/[^)]*' README.md | sort | uniq -d

# 앵커와 섹션 카운트 일치 확인
grep -E '^#{3,4} ' README.md
grep '^- \[' README.md | head -20
```

## 메모

- 이 스킬은 GraphQL API를 사용하므로 `gh` 인증 필요 (`gh auth status`)
- `starred_at`이 null인 항목은 GraphQL 쿼리에서 `starredAt`이 없음을 의미하므로 필터
- star 수는 실시간 스냅샷이므로 세션마다 다를 수 있음
- 카테고리 분류가 어려운 레포는 기존 README의 유사 레포 참고
