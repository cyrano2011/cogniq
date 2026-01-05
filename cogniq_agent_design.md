# cogniq Agent System Design Document

> **Version**: 0.1 Draft  
> **Last Updated**: 2025-12-19  
> **Author**: cogniq Team

---

## 1. Overview

### 1.1 Purpose

이 문서는 cogniq 서비스의 핵심인 AI Agent 시스템의 아키텍처, 구성 요소, 상호작용 방식을 정의합니다.

### 1.2 Product Context

cogniq은 20-40세 개인사업자를 위한 **AI 비즈니스 파트너**입니다.

**핵심 가치 제안:**
- 계좌/카드 연동만으로 자동 인사이트 제공
- 사용자 입력 부담 최소화
- "숫자 확인" → "성장 전략 발견"으로 전환

**경쟁 차별점:**
- 캐시노트: 숫자만 보여줌 → cogniq: 왜 그런지, 뭘 해야 하는지 제안
- 삼쩜삼/SSEM: 연 2회 세금신고만 → cogniq: 상시 비즈니스 파트너

### 1.3 Agent Philosophy

```
전통적 AI 챗봇:  사용자 질문 → AI 답변
cogniq Agent:   AI가 먼저 발견 → 맥락 질문 → 성장 전략 제안
```

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         cogniq Platform                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│  │   Data      │    │   Agent     │    │  Delivery   │             │
│  │   Layer     │───▶│   Layer     │───▶│   Layer     │             │
│  └─────────────┘    └─────────────┘    └─────────────┘             │
│        │                  │                   │                     │
│        ▼                  ▼                   ▼                     │
│  ┌───────────────────────────────────────────────────────────┐     │
│  │                    Shared Services                         │     │
│  │  • User Profile  • Memory Store  • Event Bus  • Analytics  │     │
│  └───────────────────────────────────────────────────────────┘     │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     External Integrations                            │
│  • 금융결제원 (계좌 조회)  • 카드사 API  • 홈택스 연동              │
│  • 배달앱 API  • 스마트스토어 API  • PG사 연동                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 Layer Responsibilities

| Layer | 역할 | 주요 컴포넌트 |
|-------|------|--------------|
| **Data Layer** | 데이터 수집, 정제, 저장 | Connector, ETL Pipeline, Data Store |
| **Agent Layer** | 분석, 추론, 의사결정 | Orchestrator, Domain Agents |
| **Delivery Layer** | 사용자 인터페이스 | Report Generator, Chat Interface, Push Notification |

---

## 3. Agent Layer Design

### 3.1 Agent Orchestration Model

```
                    ┌────────────────────┐
                    │   Orchestrator     │
                    │   (Meta Agent)     │
                    └─────────┬──────────┘
                              │
            ┌─────────────────┼─────────────────┐
            │                 │                 │
            ▼                 ▼                 ▼
    ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
    │  Insight      │ │  Tax          │ │  Growth       │
    │  Agent        │ │  Agent        │ │  Agent        │
    └───────────────┘ └───────────────┘ └───────────────┘
            │                 │                 │
            └─────────────────┼─────────────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │   Conversation     │
                    │   Agent            │
                    └────────────────────┘
```

### 3.2 Agent Definitions

#### 3.2.1 Orchestrator (Meta Agent)

**역할:** 전체 Agent 시스템 조율, 태스크 분배, 우선순위 결정

**책임:**
- Agent 간 워크플로우 관리
- 사용자 컨텍스트 기반 적절한 Agent 호출
- 충돌하는 인사이트 조율
- 리포트 생성 트리거 결정

**입력:**
- 사용자 이벤트 (앱 접속, 대화 시작 등)
- 스케줄 트리거 (월간 리포트, 세금 신고 기한 등)
- 데이터 변화 이벤트 (이상 거래 감지 등)

**출력:**
- Agent 태스크 할당
- 최종 사용자 응답 결정

```python
# Pseudo-code
class Orchestrator:
    def process_event(self, event: Event) -> Response:
        context = self.build_context(event)
        
        if event.type == "monthly_report":
            insights = self.insight_agent.analyze(context)
            tax_status = self.tax_agent.check_upcoming(context)
            growth_tips = self.growth_agent.suggest(context)
            return self.compile_report(insights, tax_status, growth_tips)
        
        elif event.type == "user_message":
            intent = self.classify_intent(event.message)
            agent = self.route_to_agent(intent)
            return self.conversation_agent.respond(
                agent.process(context, event.message)
            )
```

---

#### 3.2.2 Insight Agent

**역할:** 데이터 기반 비즈니스 인사이트 발견

**책임:**
- 매출/지출 패턴 분석
- 이상치 탐지 (급격한 변화, 누락 등)
- 트렌드 식별 (성장/하락, 계절성 등)
- 벤치마크 비교 (업종 평균 대비)

**분석 카테고리:**

| 카테고리 | 분석 항목 | 출력 예시 |
|----------|----------|----------|
| **매출 분석** | 일/주/월 매출 추이, 성장률 | "이번 달 매출 850만원, 전월 대비 +12%" |
| **객단가** | 평균 결제 금액, 변화 추이 | "객단가 6.7만원, 최근 3개월 상승 추세" |
| **고객 패턴** | 구매 빈도, 재구매율 | "상위 10% 고객이 매출 40% 기여" |
| **비용 구조** | 고정비/변동비, 카테고리별 | "원재료비 비중 35%, 업종 평균 30% 대비 높음" |
| **현금흐름** | 입출금 타이밍, 자금 여유 | "25일 카드 대금 결제 전 잔고 부족 예상" |

**Insight 우선순위 로직:**

```python
class InsightAgent:
    def prioritize_insights(self, insights: List[Insight]) -> List[Insight]:
        """
        우선순위 기준:
        1. Urgency (긴급성): 즉시 행동 필요 여부
        2. Impact (영향도): 비즈니스 영향 크기
        3. Actionability (실행 가능성): 구체적 액션 제안 가능 여부
        4. Novelty (신규성): 이전에 알려준 적 없는 정보
        """
        scored = []
        for insight in insights:
            score = (
                insight.urgency * 0.4 +
                insight.impact * 0.3 +
                insight.actionability * 0.2 +
                insight.novelty * 0.1
            )
            scored.append((score, insight))
        
        return [i for _, i in sorted(scored, reverse=True)]
```

---

#### 3.2.3 Tax Agent

**역할:** 세금 관련 정보 제공, 신고 가이드, 절세 분석

**책임:**
- 세금 신고 일정 관리 및 알림
- 예상 세액 계산
- 공제 항목 자동 탐색
- 신고서 검증 및 오류 탐지

**핵심 기능:**

| 기능 | 설명 | 트리거 |
|------|------|--------|
| **일정 알림** | 부가세/종소세 신고 기한 리마인더 | D-30, D-14, D-7, D-3, D-1 |
| **예상 세액** | 현재 데이터 기반 세금 추정 | 월간 리포트, 사용자 요청 |
| **공제 탐색** | 놓치기 쉬운 공제 항목 발견 | 종소세 시즌, 데이터 분석 시 |
| **신고 가이드** | 단계별 신고 프로세스 안내 | 신고 기간 시작 시 |

**세금 캘린더:**

```python
TAX_CALENDAR = {
    "vat_1": {  # 부가가치세 1기
        "period": ("01-01", "06-30"),
        "deadline": "07-25",
        "reminders": [-30, -14, -7, -3, -1]
    },
    "vat_2": {  # 부가가치세 2기
        "period": ("07-01", "12-31"),
        "deadline": "01-25",
        "reminders": [-30, -14, -7, -3, -1]
    },
    "income_tax": {  # 종합소득세
        "period": ("01-01", "12-31"),
        "deadline": "05-31",
        "reminders": [-60, -30, -14, -7, -3, -1]
    },
    "withholding": {  # 원천세 (직원 있는 경우)
        "period": "monthly",
        "deadline": "10th",
        "reminders": [-5, -3, -1]
    }
}
```

---

#### 3.2.4 Growth Agent

**역할:** 비즈니스 성장 전략 제안

**책임:**
- 성장 기회 발견
- 구체적 액션 아이템 제안
- 실행 결과 추적 및 피드백
- 업종별 맞춤 전략 제공

**성장 전략 프레임워크:**

```
┌─────────────────────────────────────────────────────────────┐
│                  Growth Strategy Framework                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   1. Identify       2. Diagnose       3. Prescribe          │
│   ───────────       ───────────       ─────────────          │
│   "무엇이 변했나"   "왜 그런가"       "어떻게 할까"          │
│                                                              │
│   • 매출 변화        • 맥락 질문       • 구체적 액션         │
│   • 고객 패턴        • 외부 요인       • 우선순위 제안       │
│   • 비용 구조        • 내부 요인       • 예상 효과           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**성장 제안 예시:**

| 발견 | 맥락 질문 | 제안 |
|------|----------|------|
| 주말 매출 40% 증가 | "주말에 특별히 한 게 있나요?" | "이 전략을 평일에도 적용해보세요" |
| 특정 상품 판매 급증 | "이 상품 관련 홍보를 하셨나요?" | "연관 상품 번들 구성 추천" |
| 재구매율 하락 | "최근 고객 피드백에서 특이점 있나요?" | "리텐션 캠페인 3가지 제안" |

---

#### 3.2.5 Conversation Agent

**역할:** 사용자와의 자연어 대화 인터페이스

**책임:**
- 사용자 메시지 이해 및 의도 분류
- 다른 Agent 결과를 자연스러운 대화로 변환
- 대화 맥락 유지
- 적극적 질문을 통한 정보 수집

**대화 스타일 가이드:**

```
✓ DO:
- "이번 달 매출이 12% 올랐어요! 혹시 새로 시도한 게 있으세요?"
- "다음 주가 부가세 신고 마감인데, 준비 상태 체크해드릴까요?"
- "객단가가 조금 낮아졌는데, 할인 프로모션 하셨나요?"

✗ DON'T:
- "무엇을 도와드릴까요?" (수동적)
- "데이터 분석 결과..." (딱딱함)
- "~하시기 바랍니다" (명령조)
```

**Intent Classification:**

| Intent | 예시 | 라우팅 |
|--------|------|--------|
| `insight_query` | "이번 달 매출 어때?" | Insight Agent |
| `tax_query` | "부가세 언제까지야?" | Tax Agent |
| `growth_advice` | "매출 올리려면 어떻게?" | Growth Agent |
| `general_chat` | "안녕" | Conversation Agent (직접 처리) |
| `action_request` | "리포트 보여줘" | Orchestrator → 해당 Agent |

---

## 4. Data Pipeline

### 4.1 Data Source Integration

```
┌─────────────────────────────────────────────────────────────────┐
│                      Data Sources                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │   은행      │  │   카드사    │  │  PG/정산    │             │
│  │   계좌      │  │   매출      │  │  서비스     │             │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘             │
│         │                │                │                     │
│         ▼                ▼                ▼                     │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                    Connector Hub                        │    │
│  │  • 금융결제원 API  • 카드사 API  • 쿠팡/배민 API        │    │
│  │  • 스마트스토어 API  • 토스/PG API                       │    │
│  └────────────────────────────────────────────────────────┘    │
│                              │                                  │
│                              ▼                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                    ETL Pipeline                         │    │
│  │  1. Extract: Raw 데이터 수집                            │    │
│  │  2. Transform: 정규화, 분류, 태깅                       │    │
│  │  3. Load: 분석용 데이터베이스 저장                      │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Data Model

```sql
-- 핵심 테이블 구조

-- 거래 내역 (정규화된 형태)
CREATE TABLE transactions (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    source VARCHAR(50),          -- 'bank', 'card', 'pg', 'marketplace'
    source_id VARCHAR(100),      -- 원본 시스템 ID
    
    type VARCHAR(20),            -- 'income', 'expense'
    amount DECIMAL(15,2),
    currency VARCHAR(3) DEFAULT 'KRW',
    
    category VARCHAR(50),        -- 자동 분류된 카테고리
    description TEXT,
    
    transacted_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

-- 사용자 비즈니스 프로필
CREATE TABLE business_profiles (
    user_id UUID PRIMARY KEY,
    business_type VARCHAR(50),   -- '요식업', '소매업', '서비스업' 등
    business_start_date DATE,
    tax_type VARCHAR(20),        -- '일반', '간이', '면세'
    employee_count INTEGER DEFAULT 0,
    
    -- 벤치마크용 메타데이터
    industry_code VARCHAR(10),
    region VARCHAR(50)
);

-- Agent 메모리 (대화 맥락, 이전 인사이트 등)
CREATE TABLE agent_memory (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    agent_type VARCHAR(50),
    memory_type VARCHAR(50),     -- 'insight_delivered', 'user_context', 'action_taken'
    content JSONB,
    created_at TIMESTAMP DEFAULT NOW(),
    expires_at TIMESTAMP
);
```

### 4.3 Transaction Classification

```python
class TransactionClassifier:
    """
    거래 내역 자동 분류 시스템
    """
    
    CATEGORIES = {
        "income": [
            "sales",           # 매출
            "service_fee",     # 서비스 수익
            "refund_received", # 환불 수령
            "other_income"     # 기타 수익
        ],
        "expense": [
            "cogs",            # 매출원가 (원재료, 상품)
            "rent",            # 임대료
            "utilities",       # 공과금
            "labor",           # 인건비
            "marketing",       # 마케팅비
            "supplies",        # 소모품비
            "tax_payment",     # 세금 납부
            "other_expense"    # 기타 비용
        ]
    }
    
    def classify(self, transaction: Transaction) -> str:
        """
        분류 로직:
        1. Rule-based: 특정 패턴 매칭 (예: "배민정산" → sales)
        2. ML-based: 설명 텍스트 기반 분류
        3. User feedback: 사용자 수정 학습
        """
        # 1. Rule-based matching
        if rule_match := self.apply_rules(transaction):
            return rule_match
        
        # 2. ML classification
        ml_result = self.ml_classifier.predict(transaction.description)
        
        # 3. Confidence threshold
        if ml_result.confidence > 0.8:
            return ml_result.category
        else:
            return self.request_user_confirmation(transaction, ml_result)
```

---

## 5. Report Generation

### 5.1 Monthly Report Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                    월간 비즈니스 리포트                          │
│                    2025년 11월                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  📊 핵심 지표 요약                                               │
│  ────────────────                                                │
│  매출: 850만원 (+12% ▲)                                         │
│  지출: 520만원 (+5% ▲)                                          │
│  순이익: 330만원 (+24% ▲)                                       │
│                                                                  │
│  💡 이번 달 발견                                                 │
│  ────────────────                                                │
│  1. 주말 매출이 평일 대비 40% 높아요                            │
│     → 주말에 특별히 한 게 있나요?                               │
│                                                                  │
│  2. 객단가가 6.7만원으로 상승했어요                             │
│     → 신메뉴/신상품 효과일 수 있어요                            │
│                                                                  │
│  ⏰ 다가오는 일정                                                │
│  ────────────────                                                │
│  • 12/10: 11월 원천세 신고 마감 (해당 시)                       │
│  • 01/25: 부가가치세 2기 신고 마감                               │
│                                                                  │
│  🚀 성장 제안                                                    │
│  ────────────────                                                │
│  "주말 매출이 높은 이유를 파악해서                               │
│   평일에도 적용해보면 어떨까요?"                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Report Generation Flow

```python
class ReportGenerator:
    def generate_monthly_report(self, user_id: str, month: str) -> Report:
        # 1. 데이터 수집
        transactions = self.data_layer.get_transactions(user_id, month)
        profile = self.data_layer.get_business_profile(user_id)
        
        # 2. 각 Agent 분석 결과 수집
        insights = self.insight_agent.analyze(transactions, profile)
        tax_info = self.tax_agent.get_upcoming(user_id)
        growth_tips = self.growth_agent.suggest(insights)
        
        # 3. 리포트 컴파일
        report = Report(
            summary=self.compile_summary(transactions),
            insights=self.prioritize_insights(insights, max_count=3),
            tax_calendar=tax_info,
            growth_suggestion=growth_tips[0] if growth_tips else None
        )
        
        # 4. 개인화 (이전 리포트와 비교, 중복 제거)
        report = self.personalize(report, user_id)
        
        return report
```

---

## 6. Memory & Personalization

### 6.1 Memory Types

| Memory Type | 저장 기간 | 용도 |
|-------------|----------|------|
| **Session Memory** | 대화 세션 동안 | 대화 맥락 유지 |
| **Short-term Memory** | 30일 | 최근 인사이트, 사용자 반응 |
| **Long-term Memory** | 영구 | 사용자 선호, 비즈니스 특성 |

### 6.2 Personalization Signals

```python
class PersonalizationEngine:
    """
    사용자별 맞춤화를 위한 신호 수집 및 활용
    """
    
    SIGNALS = {
        # 명시적 신호 (사용자가 직접 제공)
        "explicit": [
            "business_type",      # 업종
            "preferences",        # 설정한 선호도
            "feedback",           # 좋아요/싫어요
        ],
        
        # 암시적 신호 (행동에서 추론)
        "implicit": [
            "engagement",         # 어떤 인사이트에 반응했는지
            "usage_pattern",      # 앱 사용 패턴
            "question_topics",    # 자주 묻는 질문 주제
        ]
    }
    
    def personalize_insight(self, insight: Insight, user_id: str) -> Insight:
        user_profile = self.get_user_profile(user_id)
        
        # 1. 이미 전달한 인사이트 필터링
        if self.already_delivered(insight, user_id):
            return None
        
        # 2. 사용자 관심사 기반 우선순위 조정
        insight.priority = self.adjust_priority(insight, user_profile)
        
        # 3. 톤/스타일 맞춤화
        insight.message = self.adapt_tone(insight.message, user_profile)
        
        return insight
```

---

## 7. Technical Stack

### 7.1 Recommended Stack

| Layer | Technology | 선택 이유 |
|-------|------------|----------|
| **Agent Framework** | LangGraph / CrewAI | Multi-agent orchestration, State management |
| **LLM** | Claude 3.5 Sonnet / GPT-4o | Cost-performance balance, Tool calling |
| **Vector Store** | Pinecone / Weaviate | Agent memory, Semantic search |
| **Database** | PostgreSQL + TimescaleDB | Transaction data, Time-series 분석 |
| **Message Queue** | Redis Streams / Kafka | Event-driven agent triggering |
| **Backend** | FastAPI (Python) | ML 생태계 호환, Agent 통합 |
| **Frontend** | React Native / Flutter | Cross-platform mobile |

### 7.2 LLM Usage Strategy

```python
LLM_CONFIG = {
    # 실시간 대화 - 속도 중시
    "conversation": {
        "model": "claude-3-5-haiku",
        "max_tokens": 500,
        "temperature": 0.7
    },
    
    # 분석 및 인사이트 - 품질 중시
    "analysis": {
        "model": "claude-3-5-sonnet",
        "max_tokens": 2000,
        "temperature": 0.3
    },
    
    # 세금 계산 - 정확도 중시
    "tax_calculation": {
        "model": "claude-3-5-sonnet",
        "max_tokens": 1000,
        "temperature": 0.1  # 거의 deterministic
    }
}
```

---

## 8. MVP Scope

### 8.1 Phase 1: Core MVP (8주)

**목표:** 핵심 가치 검증 - "연동만 하면 인사이트"

**포함:**
- [ ] 계좌 1개 연동 (오픈뱅킹)
- [ ] 기본 거래 분류
- [ ] Insight Agent (기본 버전)
  - 매출/지출 요약
  - 간단한 트렌드 분석
- [ ] 월간 리포트 (간소화 버전)
- [ ] 기본 대화 인터페이스

**제외 (Phase 2로 이동):**
- Tax Agent (알림만 포함, 계산 제외)
- Growth Agent
- 복수 계좌/카드 연동
- 홈택스 연동

### 8.2 Success Metrics

| Metric | Target | 측정 방법 |
|--------|--------|----------|
| **연동 완료율** | 70%+ | 가입 → 연동 완료 |
| **리포트 열람율** | 60%+ | 리포트 발송 → 열람 |
| **인사이트 반응율** | 30%+ | 인사이트 → 대화/액션 |
| **주간 리텐션** | 50%+ | W1 → W2 복귀 |
| **NPS** | 40+ | 월간 서베이 |

---

## 9. Security & Compliance

### 9.1 Data Security

- **암호화**: 전송 중 (TLS 1.3), 저장 시 (AES-256)
- **접근 제어**: Role-based access, Audit logging
- **개인정보**: 마이데이터 가이드라인 준수

### 9.2 금융 규제

| 규제 | 요구사항 | 대응 |
|------|---------|------|
| **마이데이터** | 본인신용정보관리업 | 라이선스 취득 또는 제휴 |
| **전자금융업** | 해당 시 등록 필요 | 정보 제공만 → 비해당 확인 |
| **개인정보보호법** | 동의, 안전조치 | ISMS 인증 검토 |

---

## 10. Open Questions

### 10.1 Product

1. **데이터 최소 기간**: 의미있는 인사이트를 위한 최소 데이터 기간은?
2. **업종별 차별화**: MVP에서 업종 구분 필요한가, 범용으로 갈 것인가?
3. **무료/유료 경계**: 어떤 기능까지 무료로 제공할 것인가?

### 10.2 Technical

1. **LLM 비용 최적화**: Agent 호출당 비용 목표는?
2. **실시간 vs 배치**: 인사이트 생성 주기는?
3. **오픈뱅킹 한계**: 조회 가능 데이터 범위 및 주기 제약은?

---

## Appendix

### A. Competitor Agent Comparison

| Feature | cogniq | 캐시노트 캐시니 | 삼쩜삼 AI |
|---------|--------|----------------|----------|
| 자동 인사이트 | ✓ | △ (제한적) | ✗ |
| 적극적 질문 | ✓ | ✗ | ✗ |
| 성장 전략 제안 | ✓ | ✗ | ✗ |
| 세금 계산 | ✓ | ✗ | ✓ |
| 대화형 분석 | ✓ | △ | ✗ |

### B. Reference Documents

- [cogniq IR 문서](./cogniq_IR_개인사업자_세금신고.md)
- [마이데이터 가이드라인](https://www.fss.or.kr)
- [오픈뱅킹 API 명세](https://www.openbanking.or.kr)
