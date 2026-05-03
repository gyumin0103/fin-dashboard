# AGI 금융 대시보드

AI 기반 실시간 금융 분석 대시보드 — 자연어로 주식/암호화폐를 분석하고, 실시간 차트와 투자 스코어를 한눈에 확인하세요.

## 아키텍처

```
┌─────────────────────────────────────────────────────────┐
│  Frontend (Next.js + Tailwind CSS)                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ Chart    │ │ Query    │ │ Score    │ │ Market   │   │
│  │ Widget   │ │ Widget   │ │ Widget   │ │ Overview │   │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘   │
│       │ WebSocket   │ REST      │ REST       │ WS      │
└───────┼─────────────┼───────────┼────────────┼──────────┘
        │             │           │            │
┌───────┼─────────────┼───────────┼────────────┼──────────┐
│  Backend (FastAPI)  │           │            │           │
│  ┌──────────────────┴───────────┴────────────┴────────┐ │
│  │  REST API Proxy  │  WebSocket Server               │ │
│  └────────┬─────────┴──────────┬──────────────────────┘ │
│           │                    │                         │
│  ┌────────┴────────┐  ┌───────┴────────┐                │
│  │ AGI Core        │  │ Market Data    │                │
│  │ (NL Parser,     │  │ (yfinance,     │                │
│  │  Scoring,       │  │  ccxt)         │                │
│  │  Watchdog)      │  │                │                │
│  └─────────────────┘  └────────────────┘                │
└─────────────────────────────────────────────────────────┘
```

## 기술 스택

| 레이어 | 기술 |
|--------|------|
| 프론트엔드 | Next.js, Tailwind CSS, react-grid-layout, lightweight-charts, zustand |
| 백엔드 | Python 3.x, FastAPI, Uvicorn |
| 데이터 | yfinance, ccxt (Binance), pandas |
| AGI/LLM | OpenAI API (호환 인터페이스), Strict JSON Mode |

## 빠른 시작

### 백엔드
```bash
cd backend
pip install -r requirements.txt
python run.py
```
서버가 `http://localhost:8000`에서 실행됩니다.

### 프론트엔드
```bash
cd frontend
npm install
npm run dev
```
브라우저에서 `http://localhost:3000`을 엽니다.

## 주요 기능

- **자연어 질의**: "애플 주가 3개월치 캔들차트로 띄워줘" 같은 자연어 입력
- **실시간 시세**: WebSocket 기반 실시간 가격 스트리밍
- **AGI 스코어링**: 기술적/재무/수급/거시 4개 카테고리 0~100점 분석
- **충돌 중재**: 보조지표 간 신호 충돌 시 가중치 기반 의사결정
- **커스텀 레이아웃**: Drag & Drop 4-Grid 대시보드, Smart Focus (더블 클릭 확대)
- **BYOK**: 사용자가 직접 API Key를 관리 (서버 저장 없음)
