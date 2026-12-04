# 병원비패스 (MediPass)

2026 비 마이 에이전트(Be My Agent) 공모전 출품 프로젝트입니다.  
건강보험심사평가원(HIRA) 4대 공식 OpenAPI(`ykiho` 단일 키 조인) + 카카오 로컬/VWorld + 결정론적 4세대 실손보험 할증 손익분기 엔진을 결합한 **Stateless Streamable HTTP Remote MCP 서버**입니다.

## 빠른 시작

```powershell
# 1. 의존성 설치
uv sync

# 2. 환경변수 설정 (.env.example 복사 후 API 키 입력)
Copy-Item .env.example .env

# 3. Phase 0 외부 API 실통신 검증
uv run python scripts/verify_apis.py

# 4. 테스트 및 린트 실행
uv run pytest
uv run ruff check .

# 5. 로컬 서버 실행 (/mcp + /api/v1/* + /healthz)
uv run uvicorn medipass.adapters.api_server:app --reload --port 8080
```

## Google Cloud Run 배포 (서울 리전 · 상시 1인스턴스)

```powershell
gcloud run deploy medipass-mcp `
  --source . `
  --region asia-northeast3 `
  --min-instances 1 `
  --max-instances 3 `
  --allow-unauthenticated
```
