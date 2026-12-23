# AGENTS.md — 업무 말투 변환기 (`biztalk_antigravity`)

이 문서는 Antigravity가 `biztalk_antigravity` 프로젝트에서 작업할 때 항상 준수해야 하는 프로젝트 개요와 규칙입니다.
세부 명세의 기준 문서는 [PRD_업무말투변환기.md](./PRD_업무말투변환기.md)이며, 기획 배경은 [개요서_업무말투변환기.md](./개요서_업무말투변환기.md)를 참고합니다.

---

## 1. 프로젝트 개요

- **서비스명**: 업무 말투 변환기 (One Day 바이브 코딩 프로젝트)
- **목적**: 사용자가 편하게 입력한 원문을 수신 대상에 맞는 적절한 한국어 업무 메시지로 자동 변환
- **데이터 흐름**: `사용자 브라우저 (HTML/CSS/JS)` → `FastAPI 백엔드` → `LangChain + Upstage Solar` → `변환 결과 출력`
- **현재 저장소 상태**: 기획/명세 문서(`.md`), `.gitignore`, `.env`, `.agents/` 설정만 존재하는 초기 상태입니다. `backend/`, `frontend/`, `.venv/`는 아직 생성되지 않았습니다.

---

## 2. 디렉토리 구조

### 현재 구조

```text
biztalk_antigravity/
├── .agents/                          # 워크스페이스 스킬 및 MCP 설정 (git 제외)
│   ├── mcp_config.json               # MCP 서버: github, context7, playwright
│   └── skills/
│       ├── frontend-design/SKILL.md  # UI/디자인 작성 가이드 스킬
│       └── karpathy-guidelines/SKILL.md  # LLM 코딩 행동 지침 스킬
├── .env                              # 환경 변수 / API 키 (git 제외, 열람·출력 금지)
├── .gitignore                        # 현재 .env, .agents/ 만 등록됨
├── PRD_업무말투변환기.md               # 구현 명세·완료 기준 (기준 문서)
└── 개요서_업무말투변환기.md             # 서비스 기획·배경 개요서
```

### 목표 구조 (PRD 기준, 구현 예정)

```text
biztalk_antigravity/
├── .venv/                            # Python 가상환경
├── backend/
│   ├── main.py                       # FastAPI 앱, CORS, 정적 페이지(index.html) 라우팅
│   ├── routers/
│   │   └── convert.py                # POST /api/convert 라우터
│   ├── services/
│   │   └── tone_converter.py         # LangChain + Upstage 연동 로직
│   ├── prompts/
│   │   └── templates.py              # 수신 대상별 프롬프트 템플릿
│   ├── models/
│   │   └── schemas.py                # Pydantic 요청/응답 스키마
│   └── requirements.txt              # 최신 확인된 패키지 버전 명시
├── frontend/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
├── .env                              # UPSTAGE_API_KEY (git 제외)
├── .gitignore
├── AGENTS.md
├── PRD_업무말투변환기.md
└── 개요서_업무말투변환기.md
```

---

## 3. 기술 스택

| 영역 | 기술 | 비고 |
| --- | --- | --- |
| 프론트엔드 | HTML5 / CSS3 / JavaScript (ES6+) | 프레임워크 없음 (Vanilla) |
| 백엔드 | Python 3.11+ / FastAPI / Uvicorn | Swagger UI (`/docs`) 활용 |
| AI 연동 | `langchain`, `langchain-upstage` | 구현 전 최신 API/버전 확인 필수 |
| AI 모델 | Upstage Solar | 아래 §7 모델명 불일치 항목 참고 |
| 환경 변수 | `python-dotenv` | `.env` 내 `UPSTAGE_API_KEY` 로드 |
| 검증/모델 | `pydantic` | 요청/응답 스키마 검증 |
| 버전 관리 / 배포 | Git / GitHub / Vercel | 프론트엔드·백엔드 배포 |

---

## 4. 기능 범위 및 API 계약

### 필수 기능 (구현 대상)

| ID | 기능 | 설명 |
| --- | --- | --- |
| F-01 | 텍스트 입력 | 변환할 원문 입력 |
| F-02 | 수신 대상 선택 | 4종 중 단일 선택 (`active` 상태 표시) |
| F-03 | 말투 변환 처리 | FastAPI → LangChain → Upstage LLM 호출 |
| F-04 | 결과 출력 | 변환 결과를 화면에 표시 |
| F-05 | 로딩 표시 | API 호출 중 처리 상태 표시 |
| F-06 | 결과 복사 | 변환 결과를 클립보드에 복사 |

### 제외 기능 (절대 임의 추가 금지)

- 로그인 / 회원 / 인증 기능
- 변환 이력 저장 및 DB 구성
- 복잡한 에러 재시도 로직
- PRD 범위를 벗어나는 과도한 디자인/기능 고도화

### API 명세

- **`GET /health`** → `200 OK`: `{ "status": "ok" }`
- **`POST /api/convert`**
  - Request: `{ "text": string (1자 이상, 필수), "target_audience": "boss" | "colleague" | "client" | "team" (필수) }`
  - Response `200 OK`: `{ "converted_text": string, "target_audience": string, "original_text": string }`
  - Validation Error: `422` (`detail` 메시지 포함)
  - LLM Error: `500` (`detail` 메시지 포함)
- **정적 페이지 및 문서**:
  - FastAPI에서 `index.html` 정적 페이지 라우팅 제공
  - `/docs`에서 Swagger UI 확인 가능

### 수신 대상 코드 (`target_audience`)

| 코드 | 대상 | 어조 방향 |
| --- | --- | --- |
| `boss` | 상사 / 임원 | 격식 있는 경어체, 공손하고 간결 |
| `colleague` | 타팀 동료 | 정중하고 협조적인 업무 어조 |
| `client` | 고객 / 외부 | 친절하고 신뢰감 있는 서비스 어조 |
| `team` | 팀 내 동료 | 간결하고 실무적인 어조 |

> 프롬프트 템플릿은 `backend/prompts/templates.py`에서 중앙 관리합니다.

---

## 5. 에이전트 필수 작업 원칙

### PRD 바이브 코딩 3원칙

1. **완료 기준 우선 (No Scope Creep)**: PRD 체크리스트(§2)에 없는 기능·추상화·리팩터링을 임의로 추가하지 않습니다. 요청받은 범위만 구현합니다.
2. **조사 먼저, 구현 나중**: 외부 API·패키지(`langchain`, `langchain-upstage`, Upstage Solar 모델 ID, Vercel Python 배포 설정 등)를 코드에 넣기 전에 반드시 `context7` MCP나 공식 문서를 통해 최신 사용법과 버전을 먼저 확인하고 설명합니다.
3. **버그는 원인 분석 먼저, 수정 나중**: 오류 발생 시 코드를 바로 덮어쓰지 않고, 발생 원인을 먼저 설명한 뒤 합의된 최소 수정만 진행합니다.

### 코딩 및 협업 규칙

- **언어**: 모든 설명, 주석/커밋 제안, 응답은 한국어로 작성합니다(코드 식별자·기술 용어 제외).
- **가정 명시 및 단순성 유지** (`.agents/skills/karpathy-guidelines` 준수):
  - 모호하거나 문서 간 충돌이 있는 부분은 임의로 결정하지 말고 먼저 질문합니다.
  - 단일 용도 코드에 불필요한 추상화나 방어 코드를 추가하지 않습니다.
  - 요청과 직접 관련된 라인만 외과적으로 수정합니다.
- **프론트엔드 작업**:
  - Vanilla HTML/CSS/JS로 단순하고 명료하게 구현합니다.
  - UI를 새로 설계하거나 다듬을 때는 `.agents/skills/frontend-design` 스킬을 참고하되, **PRD의 "One Day 범위 / 디자인 고도화 제외" 원칙을 우선**합니다.
- **패키지·외부 작업 사전 확인**:
  - 가상환경 생성, 패키지 설치(`pip install`), 배포 설정 적용, 외부 API 호출 테스트 등은 실행 전 영향 범위를 안내하고 사용자 확인 후 진행합니다.

---

## 6. 보안 및 Git 규칙

- **`.env` 절대 보호**: `.env` 파일의 내용을 읽거나, 출력하거나, 로그/응답/코드에 하드코딩하지 않습니다. 참조 시 변수명(`UPSTAGE_API_KEY`)만 사용합니다.
- **`.agents/mcp_config.json` 주의**: 토큰·키가 포함될 수 있으므로 원문 내용을 출력하지 않습니다.
- **Git 안전**: 사용자 승인 없이 `git commit` / `git push`를 자동 수행하지 않으며, 파괴적 Git 명령(`reset --hard`, `push --force`, `clean -fd` 등)은 사용하지 않습니다.
- **`.gitignore` 점검**: 현재 `.gitignore`에는 `.env`, `.agents/`만 포함되어 있습니다. 코드/가상환경 생성 시 `__pycache__/`, `*.pyc`, `.venv/`, `.DS_Store`, `node_modules/` 추가가 필요합니다.

---

## 7. 문서 불일치 및 구현 전 확인 사항

구현을 시작하기 전, 아래 항목을 사용자와 확인하거나 공식 문서로 확정해야 합니다.

1. **Upstage 모델명 표기 불일치**:
   - `개요서_업무말투변환기.md`에는 `Solar-Pro3`(§5, §6)와 `Solar-Pro4`(§7)가 혼재되어 있습니다.
   - `PRD_업무말투변환기.md`에는 `Solar-Pro4` 및 코드 예시 `model="solar-Pro4"`가 기재되어 있습니다.
   - → 구현 전 Upstage 공식 문서/`context7`으로 현재 사용 가능한 정확한 모델 ID(대소문자 포함)와 `ChatUpstage` 호출 방식을 반드시 확인합니다.
2. **프론트엔드·백엔드 배포 및 `API_BASE` 전략**:
   - PRD §2 체크리스트는 "FastAPI 정적 페이지(`index.html`) 라우팅" 및 "Vercel에 프론트엔드와 백엔드 동시 배포"를 요구하는 반면, §8 STEP 4는 "`frontend/` 디렉토리 연결 후 `API_BASE` 수정"으로 기술되어 있습니다.
   - → 로컬(동일 출처 서빙 vs 별도 포트) 및 Vercel 배포 구조(단일 프로젝트 vs 분리)를 먼저 확정한 뒤 `API_BASE`와 `vercel.json`을 구성합니다.
3. **`.gitignore` 보강**:
   - `backend/` 및 `.venv/` 생성 전에 Python/OS/Node 관련 무시 규칙을 추가합니다.

---

## 8. 단계별 구현 순서 및 검증 기준

| 단계 | 작업 | 검증 기준 |
| --- | --- | --- |
| STEP 1. 환경 준비 | 디렉토리 생성, `.gitignore` 보강, `backend/requirements.txt`(최신 버전 확인), `.venv` 생성 및 패키지 설치 | 의존성 파일 존재, 가상환경 설치 완료 |
| STEP 2. 백엔드 | `schemas.py` → `templates.py` → `tone_converter.py` → `convert.py` → `main.py` (CORS, `/health`, `POST /api/convert`, 정적 페이지 라우팅) | `uvicorn main:app --reload --port 8000` 기동, `/health` 200 OK, `/docs` 접속, 4종 대상 변환 응답 확인 |
| STEP 3. 프론트엔드 | `index.html` → `style.css` → `app.js` (입력, 4종 버튼 단일 선택, 변환 요청, 로딩 표시, 결과 출력, 복사) | 브라우저에서 전체 흐름(F-01~F-06) 동작 및 콘솔 에러 없음 (`playwright` MCP 또는 수동 확인) |
| STEP 4. 배포 | GitHub 푸시(사용자 수행/승인), Vercel 배포(`UPSTAGE_API_KEY` 환경 변수 등록) | 배포 URL 접속 및 실제 변환 성공 |

---

## 9. 워크스페이스 커스터마이징 활용 가이드

- **MCP 서버** (`.agents/mcp_config.json` 등록됨):
  - `context7`: `fastapi`, `langchain`, `langchain-upstage`, `pydantic` 등의 최신 문서·버전 조회 시 우선 사용
  - `playwright`: 프론트엔드 UI 및 F-01~F-06 종단간 동작 검증 시 활용 (사전 확인 후)
  - `github`: 레포지토리/이슈/PR 조회 및 협업 작업 시 활용 (쓰기 작업은 사전 승인 필수)
- **워크스페이스 스킬** (`.agents/skills/`):
  - `karpathy-guidelines`: 코드 작성·리뷰·리팩터링 시 기본 준수
  - `frontend-design`: 프론트엔드 UI 설계·스타일링 시 참고 (One Day 범위 준수)

## 10. @PRD_업무말투변환기.md 문서와 AGENTS.md 문서 항상 최신화 하기
* 모든 변경사항이 발생하면 (예를 들어 기능이나 요구사항이 변경 되거나, 화면명세가 변경되거나, Source Code가 변경 되거나 라이브러리 버전이 변경되면) 관련된 markdown 문서들도 반드시 업데이트 합니다. 
* 구현이 완료된 사항들은 `@PRD_업무말투변환기.md\2. 완료 체크리스트`에 모두 체크표시를 해서 완료 되었음을 반드시 표시하세요.
* `@PRD_업무말투변환기.md\8. 단계별 구현 순서` 에서도 단계별로 구현이 완료되면 체크표시를 해서 완료 되었음을 반드시 표시하세요.