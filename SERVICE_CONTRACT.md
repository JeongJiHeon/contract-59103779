# 구글 캘린더 작성 에이전트 서비스 계약서

## 문서 정보
- **문서 버전**: 1.0.0
- **작성일**: 2025-10-29
- **서비스명**: CalendarAgent Pro
- **문서 목적**: 구글 캘린더 작성 에이전트 어플리케이션의 전체 시스템 설계 및 개발 요구사항 명세

---

## 1. 서비스 개요

### 1.1 서비스 설명
**CalendarAgent Pro**는 자연어 처리를 활용하여 사용자의 일정을 지능적으로 관리하는 AI 기반 구글 캘린더 작성 에이전트 어플리케이션입니다. 사용자는 자연어로 일정을 입력하면 AI 에이전트가 이를 분석하여 자동으로 구글 캘린더에 이벤트를 생성, 수정, 삭제할 수 있습니다.

### 1.2 비즈니스 목표
- 일정 관리에 소요되는 시간을 **70% 이상 단축**
- 자연어 기반 직관적 인터페이스를 통한 사용자 경험 향상
- 구글 캘린더와의 완벽한 통합으로 기존 워크플로우 유지
- AI 기반 일정 추천 및 충돌 감지로 생산성 향상

### 1.3 타겟 사용자
- **개인 사용자**: 바쁜 일정을 효율적으로 관리하고자 하는 직장인, 프리랜서
- **팀 관리자**: 팀원들의 일정을 조율하고 회의를 스케줄링하는 관리자
- **이벤트 기획자**: 다수의 이벤트를 관리하는 전문가

### 1.4 핵심 기능
- ✅ **자연어 일정 입력**: "내일 오후 3시에 김대리님과 회의 잡아줘"
- ✅ **지능형 일정 분석**: 시간, 참석자, 장소 자동 추출
- ✅ **일정 충돌 감지**: 겹치는 일정 자동 확인 및 대안 제시
- ✅ **반복 일정 생성**: "매주 월요일 오전 9시 팀 미팅"
- ✅ **일정 조회 및 수정**: 기존 일정 검색 및 업데이트
- ✅ **다국어 지원**: 한국어, 영어, 일본어
- ✅ **스마트 알림**: 사용자 패턴 학습 기반 알림 설정

---

## 2. 시스템 아키텍처

### 2.1 전체 아키텍처 다이어그램

```mermaid
graph TB
    subgraph "Client Layer"
        A[Web Application<br/>React + TypeScript]
        B[Mobile App<br/>React Native]
    end
    
    subgraph "API Gateway Layer"
        C[API Gateway<br/>Kong/Nginx]
    end
    
    subgraph "Application Layer"
        D[Backend API<br/>FastAPI]
        E[AI Agent Service<br/>LangChain]
    end
    
    subgraph "Integration Layer"
        F[Google Calendar API<br/>OAuth2.0]
    end
    
    subgraph "Data Layer"
        G[(PostgreSQL<br/>User & Event Data)]
        H[(Redis<br/>Cache & Sessions)]
        I[(Vector DB<br/>Pinecone/Weaviate)]
    end
    
    subgraph "External Services"
        J[OpenAI GPT-4]
        K[Google Calendar]
    end
    
    A --> C
    B --> C
    C --> D
    D --> E
    D --> G
    D --> H
    E --> F
    E --> J
    E --> I
    F --> K
```

### 2.2 컴포넌트 분류

| 컴포넌트 | 역할 | 기술 스택 |
|---------|------|----------|
| **Frontend Web** | 사용자 인터페이스 제공 | React 18.2+, TypeScript 5.0+, TailwindCSS 3.3+ |
| **Frontend Mobile** | 모바일 앱 인터페이스 | React Native 0.72+, TypeScript 5.0+ |
| **Backend API** | 비즈니스 로직 및 데이터 처리 | FastAPI 0.104+, Python 3.11+ |
| **AI Agent** | 자연어 처리 및 일정 생성 | LangChain 0.1+, OpenAI GPT-4 |
| **Database** | 데이터 영속성 | PostgreSQL 15+, Redis 7+ |
| **Vector DB** | 의미적 검색 및 컨텍스트 저장 | Pinecone/Weaviate |

### 2.3 기술 스택 상세

#### Frontend
```yaml
Framework: React 18.2.0
Language: TypeScript 5.0+
Styling: TailwindCSS 3.3+, Headless UI
State Management: Zustand 4.4+
API Client: Axios 1.5+, TanStack Query 5.0+
Form Handling: React Hook Form 7.47+, Zod 3.22+
UI Components: Radix UI, shadcn/ui
Date Handling: date-fns 2.30+
Routing: React Router 6.16+
Testing: Vitest, React Testing Library
```

#### Backend
```yaml
Framework: FastAPI 0.104+
Language: Python 3.11+
ORM: SQLAlchemy 2.0+
Migration: Alembic 1.12+
Validation: Pydantic 2.4+
Authentication: python-jose, passlib
Task Queue: Celery 5.3+, Redis
Testing: pytest 7.4+, pytest-asyncio
Code Quality: ruff, black, mypy
```

#### Agent
```yaml
Framework: LangChain 0.1+
LLM: OpenAI GPT-4-turbo
Embeddings: OpenAI text-embedding-3-small
Tools: Google Calendar API, Custom Tools
Memory: ConversationBufferMemory
Vector Store: Pinecone/Weaviate
```

### 2.4 인프라 요구사항

```yaml
Production Environment:
  Compute:
    - Frontend: Vercel / AWS CloudFront + S3
    - Backend: AWS ECS Fargate (2 vCPU, 4GB RAM) x 3 instances
    - Agent Service: AWS ECS Fargate (4 vCPU, 8GB RAM) x 2 instances
  
  Database:
    - PostgreSQL: AWS RDS (db.t3.medium)
    - Redis: AWS ElastiCache (cache.t3.medium)
    - Vector DB: Pinecone Standard Plan
  
  Networking:
    - Load Balancer: AWS ALB
    - CDN: CloudFront
    - DNS: Route53
  
  Monitoring:
    - Application: DataDog / New Relic
    - Logging: AWS CloudWatch / ELK Stack
    - Error Tracking: Sentry
```

---

## 3. 컴포넌트 사양

### 3.1 Frontend 사양

#### 3.1.1 페이지 구조

```
/
├── /auth
│   ├── /login              # 로그인 페이지
│   ├── /signup             # 회원가입 페이지
│   └── /callback           # OAuth 콜백
├── /dashboard              # 대시보드 (메인 페이지)
├── /calendar               # 캘린더 뷰
├── /chat                   # AI 에이전트 채팅
├── /events
│   ├── /                   # 이벤트 목록
│   ├── /:id                # 이벤트 상세
│   └── /create             # 이벤트 생성
├── /settings
│   ├── /profile            # 프로필 설정
│   ├── /calendar           # 캘린더 연동 설정
│   └── /notifications      # 알림 설정
└── /help                   # 도움말
```

#### 3.1.2 핵심 컴포넌트 구조

```typescript
src/
├── components/
│   ├── chat/
│   │   ├── ChatInterface.tsx          # 채팅 메인 인터페이스
│   │   ├── MessageList.tsx            # 메시지 목록
│   │   ├── MessageInput.tsx           # 메시지 입력
│   │   └── SuggestedActions.tsx       # 추천 액션 버튼
│   ├── calendar/
│   │   ├── CalendarView.tsx           # 캘린더 뷰
│   │   ├── EventCard.tsx              # 이벤트 카드
│   │   ├── DatePicker.tsx             # 날짜 선택기
│   │   └── TimeSlotPicker.tsx         # 시간대 선택기
│   ├── events/
│   │   ├── EventList.tsx              # 이벤트 목록
│   │   ├── EventForm.tsx              # 이벤트 폼
│   │   ├── EventDetail.tsx            # 이벤트 상세
│   │   └── ConflictResolver.tsx       # 충돌 해결 UI
│   └── common/
│       ├── Layout.tsx                 # 레이아웃
│       ├── Header.tsx                 # 헤더
│       ├── Sidebar.tsx                # 사이드바
│       └── LoadingSpinner.tsx         # 로딩 스피너
├── hooks/
│   ├── useAuth.ts                     # 인증 훅
│   ├── useChat.ts                     # 채팅 훅
│   ├── useEvents.ts                   # 이벤트 훅
│   └── useCalendar.ts                 # 캘린더 훅
├── stores/
│   ├── authStore.ts                   # 인증 상태
│   ├── chatStore.ts                   # 채팅 상태
│   └── eventStore.ts                  # 이벤트 상태
├── services/
│   ├── api.ts                         # API 클라이언트
│   ├── auth.ts                        # 인증 서비스
│   └── websocket.ts                   # WebSocket 클라이언트
└── utils/
    ├── dateFormatter.ts               # 날짜 포맷팅
    ├── validators.ts                  # 유효성 검사
    └── constants.ts                   # 상수
```

#### 3.1.3 상태 관리 전략

```typescript
// Zustand 스토어 예시
interface AuthState {
  user: User | null;
  isAuthenticated: boolean;
  token: string | null;
  login: (credentials: LoginCredentials) => Promise<void>;
  logout: () => void;
  refreshToken: () => Promise<void>;
}

interface ChatState {
  messages: Message[];
  isLoading: boolean;
  sendMessage: (content: string) => Promise<void>;
  clearMessages: () => void;
}
```

#### 3.1.4 API 통합 패턴

```typescript
// TanStack Query를 사용한 API 통합
export const useEvents = () => {
  return useQuery({
    queryKey: ['events'],
    queryFn: async () => {
      const response = await api.get('/events');
      return response.data;
    },
    staleTime: 5 * 60 * 1000, // 5분
  });
};

export const useCreateEvent = () => {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: async (eventData: CreateEventInput) => {
      const response = await api.post('/events', eventData);
      return response.data;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['events'] });
    },
  });
};
```

### 3.2 Backend 사양

#### 3.2.1 프로젝트 구조

```
backend/
├── app/
│   ├── api/
│   │   ├── v1/
│   │   │   ├── endpoints/
│   │   │   │   ├── auth.py           # 인증 엔드포인트
│   │   │   │   ├── events.py         # 이벤트 엔드포인트
│   │   │   │   ├── chat.py           # 채팅 엔드포인트
│   │   │   │   └── calendar.py       # 캘린더 엔드포인트
│   │   │   └── api.py                # API 라우터
│   ├── core/
│   │   ├── config.py                 # 설정
│   │   ├── security.py               # 보안 유틸리티
│   │   └── dependencies.py           # 의존성
│   ├── models/
│   │   ├── user.py                   # 사용자 모델
│   │   ├── event.py                  # 이벤트 모델
│   │   └── conversation.py           # 대화 모델
│   ├── schemas/
│   │   ├── user.py                   # 사용자 스키마
│   │   ├── event.py                  # 이벤트 스키마
│   │   └── chat.py                   # 채팅 스키마
│   ├── services/
│   │   ├── auth_service.py           # 인증 서비스
│   │   ├── event_service.py          # 이벤트 서비스
│   │   ├── calendar_service.py       # 캘린더 서비스
│   │   └── agent_service.py          # 에이전트 서비스
│   ├── db/
│   │   ├── base.py                   # DB 베이스
│   │   ├── session.py                # DB 세션
│   │   └── init_db.py                # DB 초기화
│   └── main.py                       # 앱 진입점
├── alembic/                          # 마이그레이션
├── tests/                            # 테스트
├── requirements.txt                  # 의존성
└── Dockerfile                        # 컨테이너 이미지
```

#### 3.2.2 데이터베이스 스키마

```python
# PostgreSQL 스키마 정의
from sqlalchemy import Column, Integer, String, DateTime, Boolean, ForeignKey, Text, Enum
from sqlalchemy.orm import relationship
from sqlalchemy.dialects.postgresql import UUID, JSONB
import uuid
from datetime import datetime

class User(Base):
    __tablename__ = "users"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    email = Column(String(255), unique=True, nullable=False, index=True)
    hashed_password = Column(String(255), nullable=False)
    full_name = Column(String(255))
    is_active = Column(Boolean, default=True)
    is_verified = Column(Boolean, default=False)
    google_calendar_connected = Column(Boolean, default=False)
    google_refresh_token = Column(Text, nullable=True)
    timezone = Column(String(50), default="Asia/Seoul")
    language = Column(String(10), default="ko")
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    events = relationship("Event", back_populates="user", cascade="all, delete-orphan")
    conversations = relationship("Conversation", back_populates="user", cascade="all, delete-orphan")

class Event(Base):
    __tablename__ = "events"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    user_id = Column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=False)
    google_event_id = Column(String(255), unique=True, index=True)
    title = Column(String(500), nullable=False)
    description = Column(Text)
    location = Column(String(500))
    start_time = Column(DateTime, nullable=False, index=True)
    end_time = Column(DateTime, nullable=False)
    all_day = Column(Boolean, default=False)
    recurrence_rule = Column(String(500))  # RRULE format
    attendees = Column(JSONB, default=list)  # List of email addresses
    status = Column(Enum('confirmed', 'tentative', 'cancelled', name='event_status'), default='confirmed')
    reminder_minutes = Column(Integer, default=30)
    color_id = Column(String(10))
    metadata = Column(JSONB, default=dict)  # Additional metadata
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    synced_at = Column(DateTime)  # Last sync with Google Calendar
    
    # Relationships
    user = relationship("User", back_populates="events")
    
    # Indexes
    __table_args__ = (
        Index('idx_user_start_time', 'user_id', 'start_time'),
        Index('idx_user_status', 'user_id', 'status'),
    )

class Conversation(Base):
    __tablename__ = "conversations"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    user_id = Column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=False)
    title = Column(String(500))
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    user = relationship("User", back_populates="conversations")
    messages = relationship("Message", back_populates="conversation", cascade="all, delete-orphan")

class Message(Base):
    __tablename__ = "messages"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    conversation_id = Column(UUID(as_uuid=True), ForeignKey("conversations.id"), nullable=False)
    role = Column(Enum('user', 'assistant', 'system', name='message_role'), nullable=False)
    content = Column(Text, nullable=False)
    metadata = Column(JSONB, default=dict)  # Tool calls, function results, etc.
    created_at = Column(DateTime, default=datetime.utcnow)
    
    # Relationships
    conversation = relationship("Conversation", back_populates="messages")
    
    # Indexes
    __table_args__ = (
        Index('idx_conversation_created', 'conversation_id', 'created_at'),
    )
```

#### 3.2.3 인증 및 권한 부여

```python
# JWT 기반 인증
from datetime import datetime, timedelta
from jose import JWTError, jwt
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

SECRET_KEY = "your-secret-key"  # 환경 변수에서 로드
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30
REFRESH_TOKEN_EXPIRE_DAYS = 7

def create_access_token(data: dict) -> str:
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire, "type": "access"})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def create_refresh_token(data: dict) -> str:
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(days=REFRESH_TOKEN_EXPIRE_DAYS)
    to_encode.update({"exp": expire, "type": "refresh"})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def verify_token(token: str) -> dict:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except JWTError:
        raise ValueError("Invalid token")
```

#### 3.2.4 캐싱 전략

```python
# Redis 캐싱
import redis
import json
from functools import wraps

redis_client = redis.Redis(host='localhost', port=6379, db=0, decode_responses=True)

def cache_result(expire_seconds: int = 300):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            cache_key = f"{func.__name__}:{str(args)}:{str(kwargs)}"
            
            # Try to get from cache
            cached = redis_client.get(cache_key)
            if cached:
                return json.loads(cached)
            
            # Execute function
            result = await func(*args, **kwargs)
            
            # Store in cache
            redis_client.setex(cache_key, expire_seconds, json.dumps(result))
            return result
        return wrapper
    return decorator

# 사용 예시
@cache_result(expire_seconds=600)
async def get_user_events(user_id: str, start_date: str, end_date: str):
    # DB 쿼리 실행
    pass
```

#### 3.2.5 백그라운드 작업

```python
# Celery 태스크 정의
from celery import Celery

celery_app = Celery('calendar_agent', broker='redis://localhost:6379/0')

@celery_app.task
def sync_google_calendar(user_id: str):
    """구글 캘린더와 동기화"""
    # 1. 구글 캘린더에서 이벤트 가져오기
    # 2. 로컬 DB와 비교
    # 3. 변경사항 업데이트
    pass

@celery_app.task
def send_event_reminder(event_id: str):
    """이벤트 알림 전송"""
    # 1. 이벤트 정보 조회
    # 2. 사용자 설정 확인
    # 3. 알림 전송 (이메일, 푸시 등)
    pass

# 주기적 태스크
@celery_app.task
def cleanup_old_conversations():
    """오래된 대화 정리"""
    # 30일 이상 된 대화 삭제
    pass
```

### 3.3 AI Agent 사양

#### 3.3.1 에이전트 아키텍처

```python
from langchain.agents import AgentExecutor, create_openai_functions_agent
from langchain.chat_models import ChatOpenAI
from langchain.memory import ConversationBufferMemory
from langchain.tools import Tool
from langchain.prompts import ChatPromptTemplate, MessagesPlaceholder

class CalendarAgent:
    def __init__(self, user_id: str, google_credentials: dict):
        self.user_id = user_id
        self.llm = ChatOpenAI(
            model="gpt-4-turbo-preview",
            temperature=0,
            max_tokens=2000
        )
        
        # 메모리 설정
        self.memory = ConversationBufferMemory(
            memory_key="chat_history",
            return_messages=True
        )
        
        # 도구 설정
        self.tools = self._setup_tools(google_credentials)
        
        # 프롬프트 설정
        self.prompt = self._setup_prompt()
        
        # 에이전트 생성
        self.agent = create_openai_functions_agent(
            llm=self.llm,
            tools=self.tools,
            prompt=self.prompt
        )
        
        self.agent_executor = AgentExecutor(
            agent=self.agent,
            tools=self.tools,
            memory=self.memory,
            verbose=True,
            max_iterations=5
        )
    
    def _setup_tools(self, google_credentials: dict) -> list[Tool]:
        """에이전트 도구 설정"""
        return [
            Tool(
                name="create_event",
                description="구글 캘린더에 새로운 이벤트를 생성합니다. 필수 파라미터: title, start_time, end_time. 선택 파라미터: description, location, attendees",
                func=self._create_event
            ),
            Tool(
                name="search_events",
                description="특정 기간의 이벤트를 검색합니다. 파라미터: start_date, end_date, query(선택)",
                func=self._search_events
            ),
            Tool(
                name="update_event",
                description="기존 이벤트를 수정합니다. 파라미터: event_id, 수정할 필드들",
                func=self._update_event
            ),
            Tool(
                name="delete_event",
                description="이벤트를 삭제합니다. 파라미터: event_id",
                func=self._delete_event
            ),
            Tool(
                name="check_availability",
                description="특정 시간대의 일정 가능 여부를 확인합니다. 파라미터: start_time, end_time",
                func=self._check_availability
            ),
            Tool(
                name="suggest_meeting_time",
                description="참석자들의 일정을 고려하여 회의 시간을 제안합니다. 파라미터: attendees, duration, preferred_date_range",
                func=self._suggest_meeting_time
            )
        ]
    
    def _setup_prompt(self) -> ChatPromptTemplate:
        """에이전트 프롬프트 설정"""
        system_message = """당신은 사용자의 구글 캘린더를 관리하는 AI 어시스턴트입니다.

**역할:**
- 사용자의 자연어 요청을 분석하여 적절한 캘린더 작업을 수행합니다
- 일정 생성, 수정, 삭제, 조회를 지원합니다
- 일정 충돌을 감지하고 대안을 제시합니다
- 친절하고 명확한 한국어로 응답합니다

**지침:**
1. 사용자의 의도를 정확히 파악합니다
2. 불명확한 정보는 사용자에게 질문합니다
3. 작업을 수행하기 전에 중요한 작업은 확인을 받습니다
4. 일정 충돌이 있으면 반드시 알립니다
5. 작업 결과를 명확히 설명합니다

**현재 시간:** {current_time}
**사용자 타임존:** {timezone}
**선호 언어:** {language}
"""
        
        return ChatPromptTemplate.from_messages([
            ("system", system_message),
            MessagesPlaceholder(variable_name="chat_history"),
            ("human", "{input}"),
            MessagesPlaceholder(variable_name="agent_scratchpad")
        ])
    
    async def process_message(self, message: str) -> dict:
        """사용자 메시지 처리"""
        # 현재 컨텍스트 추가
        context = {
            "current_time": datetime.now().isoformat(),
            "timezone": "Asia/Seoul",  # 사용자 설정에서 가져오기
            "language": "ko"
        }
        
        # 에이전트 실행
        result = await self.agent_executor.ainvoke({
            "input": message,
            **context
        })
        
        return {
            "response": result["output"],
            "actions_taken": result.get("intermediate_steps", [])
        }
```

#### 3.3.2 자연어 이해 (NLU) 패턴

```python
# 날짜/시간 추출 예시
import re
from datetime import datetime, timedelta
import dateparser

class DateTimeExtractor:
    """자연어에서 날짜와 시간 추출"""
    
    RELATIVE_PATTERNS = {
        "오늘": 0,
        "내일": 1,
        "모레": 2,
        "다음주": 7,
        "이번주": 0
    }
    
    WEEKDAY_MAP = {
        "월요일": 0, "월": 0,
        "화요일": 1, "화": 1,
        "수요일": 2, "수": 2,
        "목요일": 3, "목": 3,
        "금요일": 4, "금": 4,
        "토요일": 5, "토": 5,
        "일요일": 6, "일": 6
    }
    
    def extract(self, text: str) -> dict:
        """날짜와 시간 추출"""
        result = {
            "start_time": None,
            "end_time": None,
            "all_day": False,
            "confidence": 0.0
        }
        
        # dateparser 사용
        parsed = dateparser.parse(
            text,
            languages=['ko', 'en'],
            settings={
                'TIMEZONE': 'Asia/Seoul',
                'RETURN_AS_TIMEZONE_AWARE': True
            }
        )
        
        if parsed:
            result["start_time"] = parsed
            result["confidence"] = 0.8
        
        # 시간 범위 추출 (예: "3시부터 5시까지")
        time_range = re.search(r'(\d{1,2})시(?:부터|~)?.*?(\d{1,2})시', text)
        if time_range:
            start_hour = int(time_range.group(1))
            end_hour = int(time_range.group(2))
            
            if result["start_time"]:
                result["start_time"] = result["start_time"].replace(hour=start_hour, minute=0)
                result["end_time"] = result["start_time"].replace(hour=end_hour, minute=0)
                result["confidence"] = 0.9
        
        return result

class IntentClassifier:
    """의도 분류"""
    
    INTENT_PATTERNS = {
        "create_event": [
            r"(일정|이벤트|미팅|회의).*(만들|생성|추가|잡)",
            r"(예약|스케줄).*해줘",
        ],
        "search_events": [
            r"(일정|이벤트).*(확인|조회|검색|찾)",
            r"언제.*있",
        ],
        "update_event": [
            r"(일정|이벤트).*(수정|변경|바꿔)",
        ],
        "delete_event": [
            r"(일정|이벤트).*(삭제|취소|지워)",
        ]
    }
    
    def classify(self, text: str) -> str:
        """의도 분류"""
        for intent, patterns in self.INTENT_PATTERNS.items():
            for pattern in patterns:
                if re.search(pattern, text):
                    return intent
        return "unknown"
```

#### 3.3.3 대화 흐름 설계

```mermaid
stateDiagram-v2
    [*] --> 초기상태
    초기상태 --> 의도파악: 사용자 입력
    
    의도파악 --> 일정생성: create_event
    의도파악 --> 일정조회: search_events
    의도파악 --> 일정수정: update_event
    의도파악 --> 일정삭제: delete_event
    
    일정생성 --> 정보수집: 필수 정보 부족
    정보수집 --> 일정생성: 정보 획득
    일정생성 --> 충돌확인: 시간대 확인
    
    충돌확인 --> 대안제시: 충돌 발견
    충돌확인 --> 생성확인: 충돌 없음
    
    대안제시 --> 사용자선택: 대안 제시
    사용자선택 --> 생성확인: 시간 선택
    
    생성확인 --> 구글캘린더: 사용자 확인
    구글캘린더 --> 완료: 생성 성공
    
    일정조회 --> 결과표시: 검색 실행
    결과표시 --> 완료
    
    일정수정 --> 구글캘린더: 수정 실행
    일정삭제 --> 구글캘린더: 삭제 실행
    
    완료 --> [*]
```

#### 3.3.4 에이전트 통합 인터페이스

```python
# FastAPI 엔드포인트
from fastapi import APIRouter, Depends, WebSocket
from typing import AsyncGenerator

router = APIRouter()

@router.post("/chat/message")
async def send_message(
    message: str,
    conversation_id: str | None = None,
    current_user: User = Depends(get_current_user)
):
    """채팅 메시지 전송"""
    # 1. 대화 세션 확인 또는 생성
    if not conversation_id:
        conversation = create_conversation(current_user.id)
        conversation_id = conversation.id
    
    # 2. 사용자 메시지 저장
    save_message(conversation_id, "user", message)
    
    # 3. 에이전트 처리
    agent = CalendarAgent(
        user_id=current_user.id,
        google_credentials=current_user.google_credentials
    )
    result = await agent.process_message(message)
    
    # 4. 응답 저장
    save_message(conversation_id, "assistant", result["response"], 
                 metadata={"actions": result["actions_taken"]})
    
    return {
        "conversation_id": conversation_id,
        "response": result["response"],
        "actions": result["actions_taken"]
    }

@router.websocket("/chat/ws")
async def websocket_chat(
    websocket: WebSocket,
    token: str,
    conversation_id: str | None = None
):
    """WebSocket 채팅 (실시간 스트리밍)"""
    await websocket.accept()
    
    # 인증
    user = verify_websocket_token(token)
    if not user:
        await websocket.close(code=4001)
        return
    
    try:
        while True:
            # 메시지 수신
            message = await websocket.receive_text()
            
            # 에이전트 처리 (스트리밍)
            agent = CalendarAgent(user.id, user.google_credentials)
            
            async for chunk in agent.stream_message(message):
                await websocket.send_json({
                    "type": "chunk",
                    "content": chunk
                })
            
            await websocket.send_json({"type": "done"})
    
    except Exception as e:
        await websocket.close(code=1011)
```

---

## 4. 데이터 모델

### 4.1 엔티티 관계 다이어그램 (ERD)

```mermaid
erDiagram
    USER ||--o{ EVENT : "has"
    USER ||--o{ CONVERSATION : "has"
    CONVERSATION ||--o{ MESSAGE : "contains"
    USER ||--o{ NOTIFICATION : "receives"
    EVENT ||--o{ EVENT_ATTENDEE : "has"
    
    USER {
        uuid id PK
        string email UK
        string hashed_password
        string full_name
        boolean is_active
        boolean is_verified
        boolean google_calendar_connected
        text google_refresh_token
        string timezone
        string language
        timestamp created_at
        timestamp updated_at
    }
    
    EVENT {
        uuid id PK
        uuid user_id FK
        string google_event_id UK
        string title
        text description
        string location
        timestamp start_time
        timestamp end_time
        boolean all_day
        string recurrence_rule
        jsonb attendees
        enum status
        integer reminder_minutes
        string color_id
        jsonb metadata
        timestamp created_at
        timestamp updated_at
        timestamp synced_at
    }
    
    CONVERSATION {
        uuid id PK
        uuid user_id FK
        string title
        timestamp created_at
        timestamp updated_at
    }
    
    MESSAGE {
        uuid id PK
        uuid conversation_id FK
        enum role
        text content
        jsonb metadata
        timestamp created_at
    }
    
    NOTIFICATION {
        uuid id PK
        uuid user_id FK
        uuid event_id FK
        enum type
        string title
        text content
        boolean is_read
        timestamp scheduled_at
        timestamp sent_at
        timestamp created_at
    }
    
    EVENT_ATTENDEE {
        uuid id PK
        uuid event_id FK
        string email
        string name
        enum response_status
        boolean is_organizer
    }
```

### 4.2 데이터 검증 규칙

```python
from pydantic import BaseModel, Field, validator, EmailStr
from datetime import datetime
from typing import Optional, List
from enum import Enum

class EventStatus(str, Enum):
    CONFIRMED = "confirmed"
    TENTATIVE = "tentative"
    CANCELLED = "cancelled"

class AttendeeResponseStatus(str, Enum):
    ACCEPTED = "accepted"
    DECLINED = "declined"
    TENTATIVE = "tentative"
    NEEDS_ACTION = "needsAction"

class CreateEventSchema(BaseModel):
    title: str = Field(..., min_length=1, max_length=500, description="이벤트 제목")
    description: Optional[str] = Field(None, max_length=5000, description="이벤트 설명")
    location: Optional[str] = Field(None, max_length=500, description="장소")
    start_time: datetime = Field(..., description="시작 시간")
    end_time: datetime = Field(..., description="종료 시간")
    all_day: bool = Field(False, description="종일 이벤트 여부")
    recurrence_rule: Optional[str] = Field(None, max_length=500, description="반복 규칙 (RRULE)")
    attendees: List[EmailStr] = Field(default_factory=list, description="참석자 이메일 목록")
    reminder_minutes: int = Field(30, ge=0, le=40320, description="알림 시간 (분)")
    color_id: Optional[str] = Field(None, pattern="^[0-9]{1,2}$", description="색상 ID")
    
    @validator('end_time')
    def end_after_start(cls, v, values):
        if 'start_time' in values and v <= values['start_time']:
            raise ValueError('종료 시간은 시작 시간보다 나중이어야 합니다')
        return v
    
    @validator('start_time', 'end_time')
    def not_in_past(cls, v):
        if v < datetime.now():
            raise ValueError('과거 시간으로 일정을 생성할 수 없습니다')
        return v
    
    class Config:
        json_schema_extra = {
            "example": {
                "title": "팀 주간 회의",
                "description": "주간 스프린트 리뷰 및 계획",
                "location": "회의실 A",
                "start_time": "2025-11-01T14:00:00+09:00",
                "end_time": "2025-11-01T15:00:00+09:00",
                "attendees": ["john@example.com", "jane@example.com"],
                "reminder_minutes": 30
            }
        }

class UpdateEventSchema(BaseModel):
    title: Optional[str] = Field(None, min_length=1, max_length=500)
    description: Optional[str] = Field(None, max_length=5000)
    location: Optional[str] = Field(None, max_length=500)
    start_time: Optional[datetime] = None
    end_time: Optional[datetime] = None
    all_day: Optional[bool] = None
    recurrence_rule: Optional[str] = Field(None, max_length=500)
    attendees: Optional[List[EmailStr]] = None
    status: Optional[EventStatus] = None
    reminder_minutes: Optional[int] = Field(None, ge=0, le=40320)
    color_id: Optional[str] = Field(None, pattern="^[0-9]{1,2}$")
    
    @validator('end_time')
    def end_after_start(cls, v, values):
        if v and 'start_time' in values and values['start_time'] and v <= values['start_time']:
            raise ValueError('종료 시간은 시작 시간보다 나중이어야 합니다')
        return v

class EventResponseSchema(BaseModel):
    id: str
    title: str
    description: Optional[str]
    location: Optional[str]
    start_time: datetime
    end_time: datetime
    all_day: bool
    recurrence_rule: Optional[str]
    attendees: List[dict]
    status: EventStatus
    reminder_minutes: int
    color_id: Optional[str]
    created_at: datetime
    updated_at: datetime
    synced_at: Optional[datetime]
    
    class Config:
        from_attributes = True
```

### 4.3 인덱스 전략

```sql
-- 성능 최적화를 위한 인덱스

-- User 테이블
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_active ON users(is_active) WHERE is_active = true;

-- Event 테이블
CREATE INDEX idx_events_user_start ON events(user_id, start_time);
CREATE INDEX idx_events_user_status ON events(user_id, status);
CREATE INDEX idx_events_google_id ON events(google_event_id);
CREATE INDEX idx_events_date_range ON events(start_time, end_time);

-- 복합 인덱스 (자주 사용되는 쿼리)
CREATE INDEX idx_events_user_date_status ON events(user_id, start_time, status);

-- Message 테이블
CREATE INDEX idx_messages_conversation_created ON messages(conversation_id, created_at);

-- 전문 검색 (Full-text search)
CREATE INDEX idx_events_title_fts ON events USING gin(to_tsvector('korean', title));
CREATE INDEX idx_events_description_fts ON events USING gin(to_tsvector('korean', description));

-- 부분 인덱스 (활성 이벤트만)
CREATE INDEX idx_events_active ON events(user_id, start_time) 
WHERE status = 'confirmed' AND end_time > NOW();
```

---

## 5. API 사양

### 5.1 API 엔드포인트 목록

#### 5.1.1 인증 API

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/v1/auth/register` | 회원가입 | No |
| POST | `/api/v1/auth/login` | 로그인 | No |
| POST | `/api/v1/auth/refresh` | 토큰 갱신 | Yes (Refresh Token) |
| POST | `/api/v1/auth/logout` | 로그아웃 | Yes |
| GET | `/api/v1/auth/me` | 현재 사용자 정보 | Yes |
| POST | `/api/v1/auth/google/connect` | 구글 계정 연동 | Yes |
| DELETE | `/api/v1/auth/google/disconnect` | 구글 계정 연동 해제 | Yes |

#### 5.1.2 이벤트 API

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/v1/events` | 이벤트 목록 조회 | Yes |
| POST | `/api/v1/events` | 이벤트 생성 | Yes |
| GET | `/api/v1/events/{event_id}` | 이벤트 상세 조회 | Yes |
| PUT | `/api/v1/events/{event_id}` | 이벤트 수정 | Yes |
| DELETE | `/api/v1/events/{event_id}` | 이벤트 삭제 | Yes |
| POST | `/api/v1/events/sync` | 구글 캘린더 동기화 | Yes |
| POST | `/api/v1/events/check-conflicts` | 일정 충돌 확인 | Yes |

#### 5.1.3 채팅 API

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/v1/chat/conversations` | 대화 목록 조회 | Yes |
| POST | `/api/v1/chat/conversations` | 새 대화 생성 | Yes |
| GET | `/api/v1/chat/conversations/{id}` | 대화 상세 조회 | Yes |
| DELETE | `/api/v1/chat/conversations/{id}` | 대화 삭제 | Yes |
| POST | `/api/v1/chat/message` | 메시지 전송 | Yes |
| WS | `/api/v1/chat/ws` | WebSocket 채팅 | Yes |

#### 5.1.4 캘린더 API

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/v1/calendar/availability` | 가용 시간 조회 | Yes |
| POST | `/api/v1/calendar/suggest-time` | 회의 시간 제안 | Yes |
| GET | `/api/v1/calendar/upcoming` | 다가오는 일정 | Yes |

### 5.2 API 상세 사양

#### 5.2.1 회원가입 API

```yaml
POST /api/v1/auth/register
Content-Type: application/json

Request:
  {
    "email": "user@example.com",
    "password": "SecurePassword123!",
    "full_name": "홍길동",
    "timezone": "Asia/Seoul",
    "language": "ko"
  }

Response (201 Created):
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com",
    "full_name": "홍길동",
    "timezone": "Asia/Seoul",
    "language": "ko",
    "is_verified": false,
    "created_at": "2025-10-29T10:00:00Z"
  }

Errors:
  400 Bad Request:
    {
      "detail": "이메일이 이미 존재합니다"
    }
  422 Unprocessable Entity:
    {
      "detail": [
        {
          "loc": ["body", "email"],
          "msg": "유효한 이메일 주소를 입력하세요",
          "type": "value_error.email"
        }
      ]
    }
```

#### 5.2.2 로그인 API

```yaml
POST /api/v1/auth/login
Content-Type: application/x-www-form-urlencoded

Request:
  username=user@example.com&password=SecurePassword123!

Response (200 OK):
  {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "bearer",
    "expires_in": 1800,
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "user@example.com",
      "full_name": "홍길동"
    }
  }

Errors:
  401 Unauthorized:
    {
      "detail": "이메일 또는 비밀번호가 올바르지 않습니다"
    }
```

#### 5.2.3 이벤트 생성 API

```yaml
POST /api/v1/events
Authorization: Bearer {access_token}
Content-Type: application/json

Request:
  {
    "title": "팀 주간 회의",
    "description": "주간 스프린트 리뷰 및 계획",
    "location": "회의실 A",
    "start_time": "2025-11-01T14:00:00+09:00",
    "end_time": "2025-11-01T15:00:00+09:00",
    "attendees": ["john@example.com", "jane@example.com"],
    "reminder_minutes": 30,
    "recurrence_rule": "FREQ=WEEKLY;BYDAY=FR"
  }

Response (201 Created):
  {
    "id": "660e8400-e29b-41d4-a716-446655440000",
    "google_event_id": "abc123def456",
    "title": "팀 주간 회의",
    "description": "주간 스프린트 리뷰 및 계획",
    "location": "회의실 A",
    "start_time": "2025-11-01T14:00:00+09:00",
    "end_time": "2025-11-01T15:00:00+09:00",
    "all_day": false,
    "attendees": [
      {
        "email": "john@example.com",
        "name": "John Doe",
        "response_status": "needsAction"
      },
      {
        "email": "jane@example.com",
        "name": "Jane Smith",
        "response_status": "needsAction"
      }
    ],
    "status": "confirmed",
    "reminder_minutes": 30,
    "recurrence_rule": "FREQ=WEEKLY;BYDAY=FR",
    "created_at": "2025-10-29T10:00:00Z",
    "updated_at": "2025-10-29T10:00:00Z",
    "synced_at": "2025-10-29T10:00:05Z"
  }

Errors:
  400 Bad Request:
    {
      "detail": "해당 시간에 이미 일정이 있습니다",
      "conflicts": [
        {
          "event_id": "770e8400-e29b-41d4-a716-446655440000",
          "title": "다른 회의",
          "start_time": "2025-11-01T13:30:00+09:00",
          "end_time": "2025-11-01T14:30:00+09:00"
        }
      ]
    }
  401 Unauthorized:
    {
      "detail": "인증이 필요합니다"
    }
  422 Unprocessable Entity:
    {
      "detail": "종료 시간은 시작 시간보다 나중이어야 합니다"
    }
```

#### 5.2.4 이벤트 목록 조회 API

```yaml
GET /api/v1/events?start_date=2025-11-01&end_date=2025-11-30&status=confirmed&limit=50&offset=0
Authorization: Bearer {access_token}

Query Parameters:
  - start_date: string (ISO 8601 date) - 시작 날짜
  - end_date: string (ISO 8601 date) - 종료 날짜
  - status: string (confirmed|tentative|cancelled) - 이벤트 상태
  - search: string - 제목/설명 검색
  - limit: integer (default: 50, max: 100) - 결과 개수
  - offset: integer (default: 0) - 페이지네이션 오프셋

Response (200 OK):
  {
    "total": 15,
    "items": [
      {
        "id": "660e8400-e29b-41d4-a716-446655440000",
        "title": "팀 주간 회의",
        "start_time": "2025-11-01T14:00:00+09:00",
        "end_time": "2025-11-01T15:00:00+09:00",
        "location": "회의실 A",
        "status": "confirmed",
        "attendees_count": 2
      },
      // ... more events
    ],
    "limit": 50,
    "offset": 0
  }
```

#### 5.2.5 채팅 메시지 전송 API

```yaml
POST /api/v1/chat/message
Authorization: Bearer {access_token}
Content-Type: application/json

Request:
  {
    "message": "내일 오후 3시에 김대리님과 회의 잡아줘",
    "conversation_id": "880e8400-e29b-41d4-a716-446655440000"  // optional
  }

Response (200 OK):
  {
    "conversation_id": "880e8400-e29b-41d4-a716-446655440000",
    "message_id": "990e8400-e29b-41d4-a716-446655440000",
    "response": "네, 2025년 10월 30일 오후 3시에 김대리님과 회의 일정을 생성했습니다. 일정이 겹치지 않아서 문제없이 추가되었어요. 회의실은 어디로 할까요?",
    "actions": [
      {
        "type": "event_created",
        "event_id": "aa0e8400-e29b-41d4-a716-446655440000",
        "details": {
          "title": "김대리님과 회의",
          "start_time": "2025-10-30T15:00:00+09:00",
          "end_time": "2025-10-30T16:00:00+09:00"
        }
      }
    ],
    "created_at": "2025-10-29T10:05:00Z"
  }
```

### 5.3 에러 코드 정의

| HTTP Status | Error Code | Description | 해결 방법 |
|-------------|------------|-------------|----------|
| 400 | BAD_REQUEST | 잘못된 요청 | 요청 데이터 확인 |
| 401 | UNAUTHORIZED | 인증 실패 | 로그인 필요 |
| 403 | FORBIDDEN | 권한 없음 | 권한 확인 |
| 404 | NOT_FOUND | 리소스 없음 | 올바른 ID 사용 |
| 409 | CONFLICT | 일정 충돌 | 다른 시간 선택 |
| 422 | VALIDATION_ERROR | 데이터 검증 실패 | 입력값 확인 |
| 429 | RATE_LIMIT_EXCEEDED | 요청 한도 초과 | 잠시 후 재시도 |
| 500 | INTERNAL_ERROR | 서버 오류 | 관리자 문의 |
| 502 | BAD_GATEWAY | 외부 API 오류 | 잠시 후 재시도 |
| 503 | SERVICE_UNAVAILABLE | 서비스 이용 불가 | 점검 중 |

### 5.4 Rate Limiting

```yaml
Rate Limits:
  Anonymous:
    - 10 requests per minute
    - 100 requests per hour
  
  Authenticated:
    - 60 requests per minute
    - 1000 requests per hour
  
  Premium Users:
    - 120 requests per minute
    - 5000 requests per hour

Headers:
  X-RateLimit-Limit: 60
  X-RateLimit-Remaining: 45
  X-RateLimit-Reset: 1698566400

Response (429 Too Many Requests):
  {
    "detail": "요청 한도를 초과했습니다. 60초 후에 다시 시도하세요.",
    "retry_after": 60
  }
```

---

## 6. 비기능적 요구사항

### 6.1 성능 요구사항

| 항목 | 목표 | 측정 방법 |
|------|------|----------|
| **API 응답 시간** | P95 < 500ms | APM 도구 |
| **페이지 로딩 시간** | FCP < 1.5s, LCP < 2.5s | Lighthouse |
| **AI 에이전트 응답** | 평균 < 3초 | 로그 분석 |
| **데이터베이스 쿼리** | P99 < 100ms | Query Profiling |
| **동시 사용자** | 1,000 CCU | 부하 테스트 |
| **캘린더 동기화** | < 5초 | 로그 분석 |

### 6.2 보안 요구사항

#### 6.2.1 인증 및 권한

```yaml
Authentication:
  - JWT 기반 토큰 인증
  - Access Token: 30분 유효
  - Refresh Token: 7일 유효
  - 토큰은 HttpOnly, Secure 쿠키에 저장
  - CSRF 토큰 사용

Authorization:
  - RBAC (Role-Based Access Control)
  - 리소스별 소유자 확인
  - API 엔드포인트별 권한 검증

Password Policy:
  - 최소 8자 이상
  - 대문자, 소문자, 숫자, 특수문자 포함
  - bcrypt 해싱 (cost factor: 12)
  - 비밀번호 재사용 방지 (최근 3개)
```

#### 6.2.2 데이터 보호

```yaml
Encryption:
  - 전송 중: TLS 1.3
  - 저장 시: AES-256
  - 민감 데이터 (토큰, 비밀번호) 암호화
  - 데이터베이스 암호화 (at rest)

Data Privacy:
  - GDPR 준수
  - 개인정보 최소 수집
  - 데이터 삭제 요청 처리 (30일 이내)
  - 데이터 반출 기능 제공

API Security:
  - CORS 설정
  - Rate Limiting
  - Input Validation
  - SQL Injection 방어
  - XSS 방어
  - CSRF 방어
```

#### 6.2.3 외부 API 보안

```yaml
Google Calendar API:
  - OAuth 2.0 인증
  - Scope 최소화 (calendar.events)
  - Refresh Token 안전 저장
  - API Key 환경 변수 관리

OpenAI API:
  - API Key 암호화 저장
  - 요청 로깅 및 모니터링
  - 사용량 제한 설정
  - PII 필터링
```

### 6.3 확장성 요구사항

```yaml
Horizontal Scaling:
  - 스테이트리스 아키텍처
  - 로드 밸런서 (ALB)
  - Auto Scaling (CPU > 70%)
  - 최소 2개, 최대 10개 인스턴스

Database Scaling:
  - Read Replica (2개)
  - Connection Pooling (max: 100)
  - 쿼리 최적화 및 인덱싱
  - 파티셔닝 (날짜 기반)

Caching Strategy:
  - Redis 클러스터
  - 캐시 계층:
    - L1: Application (In-Memory)
    - L2: Redis (Distributed)
  - TTL 설정:
    - User Data: 15분
    - Event List: 5분
    - Static Data: 24시간

Message Queue:
  - Celery + Redis
  - 비동기 작업:
    - 이메일 전송
    - 캘린더 동기화
    - 알림 전송
  - Worker Scaling (부하 기반)
```

### 6.4 가용성 및 신뢰성

```yaml
Availability Target:
  - SLA: 99.9% (월 43분 다운타임)
  - Multi-AZ 배포
  - 자동 장애 조치 (Failover)

Backup Strategy:
  - 데이터베이스:
    - 자동 백업: 매일 02:00 (UTC+9)
    - 백업 보관: 30일
    - Point-in-Time Recovery (PITR)
  - 파일 저장소:
    - S3 Versioning
    - Cross-Region Replication

Disaster Recovery:
  - RPO (Recovery Point Objective): 1시간
  - RTO (Recovery Time Objective): 4시간
  - 정기 DR 훈련 (분기별)
```

### 6.5 모니터링 및 로깅

```yaml
Application Monitoring:
  - APM: DataDog / New Relic
  - 메트릭:
    - Request Rate
    - Response Time (P50, P95, P99)
    - Error Rate
    - CPU/Memory Usage
  - 알림 설정:
    - Error Rate > 1%
    - Response Time P95 > 1s
    - CPU Usage > 80%

Logging:
  - 중앙 집중식 로깅 (CloudWatch / ELK)
  - 로그 레벨:
    - ERROR: 즉시 알림
    - WARN: 매일 리포트
    - INFO: 저장만
  - 로그 보관: 90일
  - 민감 정보 마스킹

Health Checks:
  - Endpoint: /health
  - 확인 항목:
    - Database Connection
    - Redis Connection
    - External API (Google, OpenAI)
  - 간격: 30초
  - 타임아웃: 5초

Alerting:
  - 채널: Slack, Email, PagerDuty
  - 우선순위:
    - P1 (Critical): 즉시
    - P2 (High): 30분 이내
    - P3 (Medium): 2시간 이내
    - P4 (Low): 다음 날
```

### 6.6 테스트 요구사항

```yaml
Unit Testing:
  - Coverage Target: 80% 이상
  - Framework: pytest (Backend), Vitest (Frontend)
  - 모든 PR은 테스트 통과 필수

Integration Testing:
  - API 엔드포인트 테스트
  - 데이터베이스 통합 테스트
  - 외부 API 목 테스트
  - Coverage Target: 70% 이상

End-to-End Testing:
  - Framework: Playwright / Cypress
  - 핵심 사용자 플로우:
    - 회원가입 → 로그인
    - 일정 생성 → 조회 → 수정 → 삭제
    - AI 채팅 → 일정 생성
  - 주기: 매 배포 전

Performance Testing:
  - 도구: k6, Locust
  - 시나리오:
    - 1,000 동시 사용자
    - 10,000 RPM
  - 주기: 월 1회

Security Testing:
  - OWASP Top 10 점검
  - 의존성 취약점 스캔 (Snyk)
  - Penetration Testing (분기별)
```

---

## 7. 배포 및 운영

### 7.1 배포 전략

```yaml
Deployment Strategy:
  Type: Rolling Update
  
  Stages:
    1. Development:
       - Branch: develop
       - Auto Deploy on Push
       - Environment: dev.calendaragent.com
    
    2. Staging:
       - Branch: staging
       - Manual Approval Required
       - Environment: staging.calendaragent.com
       - Full E2E Tests
    
    3. Production:
       - Branch: main
       - Manual Approval + Review
       - Environment: app.calendaragent.com
       - Blue-Green Deployment
       - Gradual Rollout: 10% → 50% → 100%

CI/CD Pipeline:
  - GitHub Actions
  - Steps:
    1. Lint & Format Check
    2. Unit Tests
    3. Build Docker Image
    4. Push to ECR
    5. Run Integration Tests
    6. Deploy to ECS
    7. Run Smoke Tests
    8. Rollback on Failure

Rollback Strategy:
  - Automatic: Error Rate > 5% for 5 minutes
  - Manual: Via GitHub Actions
  - Rollback Time: < 5 minutes
```

### 7.2 환경 변수 관리

```yaml
Configuration Management:
  - AWS Secrets Manager
  - Environment-specific configs
  - Secret rotation: 90일

Required Environment Variables:
  # Database
  DATABASE_URL: postgresql://user:pass@host:5432/db
  DATABASE_POOL_SIZE: 20
  
  # Redis
  REDIS_URL: redis://host:6379/0
  
  # Authentication
  SECRET_KEY: <random-256-bit-key>
  ALGORITHM: HS256
  ACCESS_TOKEN_EXPIRE_MINUTES: 30
  
  # Google OAuth
  GOOGLE_CLIENT_ID: <client-id>
  GOOGLE_CLIENT_SECRET: <client-secret>
  GOOGLE_REDIRECT_URI: https://app.calendaragent.com/auth/callback
  
  # OpenAI
  OPENAI_API_KEY: sk-...
  OPENAI_MODEL: gpt-4-turbo-preview
  
  # Monitoring
  SENTRY_DSN: https://...
  DATADOG_API_KEY: <api-key>
  
  # Feature Flags
  ENABLE_AI_CHAT: true
  ENABLE_GOOGLE_SYNC: true
```

### 7.3 인프라 코드 (IaC)

```yaml
Infrastructure as Code:
  Tool: Terraform
  
  Resources:
    - VPC & Subnets
    - ECS Cluster & Services
    - RDS PostgreSQL
    - ElastiCache Redis
    - Application Load Balancer
    - S3 Buckets
    - CloudFront Distribution
    - Route53 DNS
    - IAM Roles & Policies
    - Security Groups
    - CloudWatch Alarms

State Management:
  - S3 Backend
  - State Locking (DynamoDB)
  - Separate State per Environment
```

---

## 8. 개발 가이드라인

### 8.1 코딩 표준

```yaml
Python (Backend):
  - Style Guide: PEP 8
  - Formatter: black (line-length: 100)
  - Linter: ruff
  - Type Checking: mypy
  - Docstrings: Google Style
  - Import Sorting: isort

TypeScript (Frontend):
  - Style Guide: Airbnb
  - Formatter: Prettier
  - Linter: ESLint
  - Type Checking: Strict Mode
  - Naming:
    - Components: PascalCase
    - Functions: camelCase
    - Constants: UPPER_SNAKE_CASE

Git Workflow:
  - Branch Naming:
    - feature/기능명
    - bugfix/버그명
    - hotfix/긴급수정명
  - Commit Messages:
    - feat: 새 기능
    - fix: 버그 수정
    - docs: 문서 변경
    - refactor: 리팩토링
    - test: 테스트 추가
    - chore: 빌드/설정 변경
  - PR Requirements:
    - 제목: [타입] 간단한 설명
    - 설명: 변경 사항, 테스트 방법
    - Review: 최소 1명 승인
    - CI: 모든 테스트 통과
```

### 8.2 문서화 요구사항

```yaml
Code Documentation:
  - 모든 Public API 문서화
  - 복잡한 로직 주석 추가
  - README 작성 (각 모듈)

API Documentation:
  - OpenAPI 3.0 Specification
  - Swagger UI 제공
  - 예제 Request/Response
  - 에러 코드 설명

Architecture Documentation:
  - 시스템 아키텍처 다이어그램
  - 데이터 플로우 다이어그램
  - ERD (Entity Relationship Diagram)
  - 의사결정 기록 (ADR)
```

### 8.3 개발 환경 설정

```bash
# Backend Setup
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Database Setup
docker-compose up -d postgres redis
alembic upgrade head

# Run Development Server
uvicorn app.main:app --reload --port 8000

# Run Tests
pytest tests/ -v --cov=app

# Frontend Setup
cd frontend
npm install

# Run Development Server
npm run dev

# Run Tests
npm test

# E2E Tests
npm run test:e2e
```

---

## 9. 성공 지표 (KPI)

### 9.1 비즈니스 지표

```yaml
User Metrics:
  - MAU (Monthly Active Users): 목표 10,000
  - DAU/MAU Ratio: 목표 > 0.4
  - Retention Rate:
    - Day 1: > 60%
    - Day 7: > 40%
    - Day 30: > 20%
  - Churn Rate: < 5% per month

Engagement Metrics:
  - Events Created per User: 평균 > 15/month
  - Chat Messages per Session: 평균 > 5
  - Google Calendar Sync Rate: > 80%
  - Feature Adoption:
    - AI Chat: > 70%
    - Recurring Events: > 50%
    - Conflict Detection: > 60%

Performance Metrics:
  - Time Saved per User: 평균 > 2시간/week
  - Event Creation Success Rate: > 95%
  - Calendar Sync Success Rate: > 99%
```

### 9.2 기술 지표

```yaml
Reliability:
  - Uptime: > 99.9%
  - Error Rate: < 0.1%
  - Failed API Calls: < 1%

Performance:
  - API Response Time P95: < 500ms
  - Page Load Time (LCP): < 2.5s
  - AI Response Time: < 3s

Quality:
  - Code Coverage: > 80%
  - Security Vulnerabilities: 0 Critical
  - Bug Escape Rate: < 5%
```

---

## 10. 마일스톤 및 로드맵

### 10.1 개발 단계

```yaml
Phase 1: MVP (4주)
  - 기본 인증 시스템
  - 구글 캘린더 연동
  - 수동 이벤트 CRUD
  - 기본 UI
  
  Deliverables:
    - 회원가입/로그인
    - 구글 계정 연동
    - 이벤트 생성/조회/수정/삭제
    - 캘린더 뷰

Phase 2: AI Agent (6주)
  - LangChain 통합
  - 자연어 처리
  - AI 채팅 인터페이스
  - 기본 도구 구현
  
  Deliverables:
    - AI 에이전트 엔진
    - 채팅 UI
    - 자연어 일정 생성
    - 일정 조회/수정/삭제 (AI)

Phase 3: Advanced Features (6주)
  - 일정 충돌 감지
  - 회의 시간 제안
  - 반복 일정
  - 알림 시스템
  
  Deliverables:
    - 충돌 감지 및 해결 UI
    - 스마트 시간 제안
    - 반복 일정 생성
    - 푸시/이메일 알림

Phase 4: Optimization (4주)
  - 성능 최적화
  - 보안 강화
  - 모니터링 구축
  - 부하 테스트
  
  Deliverables:
    - 캐싱 최적화
    - 보안 감사 완료
    - 모니터링 대시보드
    - 스케일링 검증

Phase 5: Launch (2주)
  - 베타 테스트
  - 버그 수정
  - 프로덕션 배포
  - 마케팅
  
  Deliverables:
    - 프로덕션 환경 구축
    - 런치 준비 완료
    - 사용자 문서
```

### 10.2 향후 기능 로드맵

```yaml
Q1 2026:
  - 모바일 앱 (iOS, Android)
  - 다국어 지원 확대 (영어, 일본어, 중국어)
  - 팀 캘린더 기능
  - 통합 검색

Q2 2026:
  - Outlook 캘린더 연동
  - Slack/Teams 통합
  - 음성 입력 지원
  - 오프라인 모드

Q3 2026:
  - AI 일정 추천
  - 생산성 분석 대시보드
  - 회의록 자동 생성
  - 지능형 알림

Q4 2026:
  - Enterprise 플랜
  - SSO 인증
  - 고급 권한 관리
  - API 공개
```

---

## 11. 리스크 및 대응 방안

### 11.1 기술적 리스크

| 리스크 | 영향도 | 발생 가능성 | 대응 방안 |
|--------|--------|------------|----------|
| OpenAI API 장애 | High | Medium | Fallback 모델 준비, 캐싱 강화 |
| Google API 제한 | Medium | Medium | Rate Limiting, Batch Processing |
| 데이터베이스 성능 저하 | High | Low | Read Replica, 쿼리 최적화 |
| 보안 취약점 | Critical | Low | 정기 보안 감사, 자동 스캔 |
| 서버 과부하 | High | Medium | Auto Scaling, CDN 활용 |

### 11.2 비즈니스 리스크

| 리스크 | 영향도 | 발생 가능성 | 대응 방안 |
|--------|--------|------------|----------|
| 낮은 사용자 참여 | High | Medium | 사용자 피드백, A/B 테스트 |
| 경쟁 제품 출시 | Medium | High | 차별화 기능 강화, 빠른 반복 |
| 개인정보 규제 | High | Low | GDPR 준수, 법률 검토 |
| 높은 운영 비용 | Medium | Medium | 비용 최적화, 효율적 인프라 |

---

## 12. 참고 자료

### 12.1 외부 API 문서

- [Google Calendar API](https://developers.google.com/calendar/api)
- [OpenAI API](https://platform.openai.com/docs)
- [LangChain Documentation](https://python.langchain.com/)

### 12.2 프레임워크 문서

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

### 12.3 인프라 문서

- [AWS ECS](https://docs.aws.amazon.com/ecs/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Redis Documentation](https://redis.io/docs/)

---

## 부록

### A. 용어 정의

| 용어 | 정의 |
|------|------|
| **Agent** | 자연어를 이해하고 도구를 사용하여 작업을 수행하는 AI 시스템 |
| **RRULE** | iCalendar 표준의 반복 규칙 형식 |
| **OAuth 2.0** | 인증 및 권한 부여를 위한 개방형 표준 프로토콜 |
| **LLM** | Large Language Model, 대규모 언어 모델 |
| **CCU** | Concurrent Users, 동시 접속 사용자 수 |

### B. 샘플 데이터

```json
// 샘플 이벤트 데이터
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "팀 스프린트 플래닝",
  "description": "2주 스프린트 계획 수립\n\n주요 안건:\n- 백로그 리뷰\n- 스토리 포인트 추정\n- 스프린트 목표 설정",
  "location": "회의실 A (3층)",
  "start_time": "2025-11-04T09:00:00+09:00",
  "end_time": "2025-11-04T11:00:00+09:00",
  "all_day": false,
  "recurrence_rule": null,
  "attendees": [
    {
      "email": "john@example.com",
      "name": "John Doe",
      "response_status": "accepted",
      "is_organizer": true
    },
    {
      "email": "jane@example.com",
      "name": "Jane Smith",
      "response_status": "tentative",
      "is_organizer": false
    }
  ],
  "status": "confirmed",
  "reminder_minutes": 30,
  "color_id": "9",
  "metadata": {
    "created_by_ai": true,
    "conversation_id": "880e8400-e29b-41d4-a716-446655440000"
  }
}
```

---

## 문서 이력

| 버전 | 날짜 | 작성자 | 변경 내용 |
|------|------|--------|----------|
| 1.0.0 | 2025-10-29 | AI Agent | 초안 작성 |

---

**본 문서는 CalendarAgent Pro 서비스의 전체 설계 및 개발 요구사항을 명세하고 있습니다. 개발 진행 상황에 따라 지속적으로 업데이트됩니다.**
