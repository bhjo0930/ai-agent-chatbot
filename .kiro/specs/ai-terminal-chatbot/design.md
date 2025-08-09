# Design Document

## Overview

AI Terminal Chatbot은 터미널 기반 AI 툴들(Claude, Gemini, Cursor Agent)을 웹 인터페이스로 통합하는 실시간 채팅 애플리케이션입니다. 사용자는 ChatGPT와 유사한 인터페이스를 통해 다양한 AI 모델과 대화할 수 있으며, 백엔드에서는 Node.js 서버가 터미널 명령어를 실행하여 AI 응답을 처리합니다.

### 기술 스택
- **Frontend**: React 18 with TypeScript, Tailwind CSS 3.4+
- **UI Components**: Headless UI, Radix UI primitives
- **State Management**: Zustand (가벼운 상태 관리)
- **Styling**: Tailwind CSS with CSS Variables for theming
- **Icons**: Lucide React (최신 아이콘 라이브러리)
- **Animation**: Framer Motion
- **Backend**: Node.js 20+ with Express.js, Socket.IO
- **Process Management**: Node.js child_process module
- **Real-time Communication**: WebSocket (Socket.IO)
- **Build Tool**: Vite 5+
- **Package Manager**: pnpm (성능 최적화)

## Architecture

### 시스템 아키텍처

```mermaid
graph TB
    A[Web Browser] -->|WebSocket| B[Express Server]
    B -->|Socket.IO| A
    B -->|child_process| C[Claude CLI]
    B -->|child_process| D[Gemini CLI]
    B -->|child_process| E[Cursor Agent CLI]
    
    subgraph "Frontend (React)"
        F[Chat Interface]
        G[Model Selector]
        H[Message History]
    end
    
    subgraph "Backend (Node.js)"
        I[Socket.IO Handler]
        J[Command Executor]
        K[Response Parser]
        L[Error Handler]
    end
    
    A --> F
    F --> G
    F --> H
    B --> I
    I --> J
    J --> K
    K --> L
```

### 데이터 플로우

1. 사용자가 웹 인터페이스에서 메시지 입력
2. Frontend가 WebSocket을 통해 서버로 메시지 전송
3. 서버가 선택된 AI 모델에 따라 적절한 터미널 명령어 실행
4. 터미널 출력을 파싱하여 클라이언트로 실시간 스트리밍
5. Frontend가 응답을 채팅 인터페이스에 표시

## Components and Interfaces

### Frontend Components

#### 1. App Component
- 전체 애플리케이션의 루트 컴포넌트
- Socket.IO 연결 관리
- 전역 상태 관리

```typescript
interface AppState {
  isConnected: boolean;
  selectedModel: AIModel;
  messages: Message[];
}
```

#### 2. ChatInterface Component
- 메시지 입력 및 표시 담당
- 실시간 메시지 스트리밍 처리
- 메시지 히스토리 관리

```typescript
interface ChatInterfaceProps {
  messages: Message[];
  onSendMessage: (message: string) => void;
  isLoading: boolean;
}
```

#### 3. ModelSelector Component
- AI 모델 선택 인터페이스
- 사용 가능한 모델 상태 표시

```typescript
interface ModelSelectorProps {
  availableModels: AIModel[];
  selectedModel: AIModel;
  onModelChange: (model: AIModel) => void;
}
```

#### 4. MessageBubble Component
- 개별 메시지 표시
- 사용자/AI 메시지 구분
- 마크다운 렌더링 지원 (react-markdown)
- 코드 하이라이팅 (Prism.js)
- 타이핑 애니메이션 효과
- 메시지 복사 기능
- 메시지 재생성 기능

```typescript
interface MessageBubbleProps {
  message: Message;
  isUser: boolean;
  timestamp: Date;
  onCopy?: () => void;
  onRegenerate?: () => void;
  isStreaming?: boolean;
}
```

#### 5. ThemeProvider Component
- 다크/라이트 모드 관리
- 시스템 테마 자동 감지
- 사용자 설정 저장

```typescript
interface ThemeContextType {
  theme: 'light' | 'dark' | 'system';
  setTheme: (theme: 'light' | 'dark' | 'system') => void;
  resolvedTheme: 'light' | 'dark';
}
```

#### 6. SettingsPanel Component
- 사용자 설정 관리
- 테마 선택
- AI 모델 기본 설정
- 키보드 단축키 설정

```typescript
interface SettingsPanelProps {
  isOpen: boolean;
  onClose: () => void;
  settings: UserSettings;
  onSettingsChange: (settings: UserSettings) => void;
}
```

### Backend Components

#### 1. SocketHandler
- WebSocket 연결 관리
- 클라이언트 이벤트 처리

```typescript
interface SocketEvents {
  'send-message': (data: MessageData) => void;
  'select-model': (model: AIModel) => void;
  'new-conversation': () => void;
}
```

#### 2. CommandExecutor
- 터미널 명령어 실행
- 프로세스 관리 및 모니터링

```typescript
interface CommandExecutor {
  executeCommand(model: AIModel, prompt: string): Promise<ChildProcess>;
  killProcess(processId: string): void;
  getAvailableModels(): Promise<AIModel[]>;
}
```

#### 3. ResponseParser
- 각 AI 모델의 출력 형식 파싱
- JSON/텍스트 응답 처리

```typescript
interface ResponseParser {
  parseClaudeResponse(output: string): ParsedResponse;
  parseGeminiResponse(output: string): ParsedResponse;
  parseCursorResponse(output: string): ParsedResponse;
}
```

## Data Models

### Message Model
```typescript
interface Message {
  id: string;
  content: string;
  sender: 'user' | 'ai';
  timestamp: Date;
  model?: AIModel;
  status: 'sending' | 'sent' | 'error' | 'streaming';
  metadata?: {
    tokens?: number;
    processingTime?: number;
    regenerated?: boolean;
  };
}
```

### UserSettings Model
```typescript
interface UserSettings {
  theme: 'light' | 'dark' | 'system';
  defaultModel: AIModel['id'];
  fontSize: 'small' | 'medium' | 'large';
  enableAnimations: boolean;
  enableSounds: boolean;
  keyboardShortcuts: {
    newChat: string;
    sendMessage: string;
    toggleTheme: string;
  };
}
```

### AIModel Model
```typescript
interface AIModel {
  id: 'claude' | 'gemini' | 'cursor-agent';
  name: string;
  command: string;
  args: string[];
  isAvailable: boolean;
  description: string;
}
```

### Conversation Model
```typescript
interface Conversation {
  id: string;
  messages: Message[];
  selectedModel: AIModel;
  createdAt: Date;
  updatedAt: Date;
}
```

### ParsedResponse Model
```typescript
interface ParsedResponse {
  content: string;
  isComplete: boolean;
  error?: string;
  metadata?: {
    model: string;
    tokens?: number;
    processingTime?: number;
  };
}
```

## Error Handling

### Frontend Error Handling
1. **Connection Errors**: WebSocket 연결 실패 시 재연결 시도
2. **Message Errors**: 메시지 전송 실패 시 재시도 옵션 제공
3. **Model Unavailable**: 선택한 모델이 사용 불가능할 때 대체 모델 제안

### Backend Error Handling
1. **Command Execution Errors**: 터미널 명령어 실행 실패 처리
2. **Process Timeout**: 장시간 응답 없는 프로세스 종료
3. **Parsing Errors**: 응답 파싱 실패 시 원본 텍스트 반환
4. **Resource Management**: 메모리 및 프로세스 리소스 관리

### Error Response Format
```typescript
interface ErrorResponse {
  type: 'connection' | 'execution' | 'parsing' | 'timeout';
  message: string;
  details?: string;
  timestamp: Date;
  recoverable: boolean;
}
```

## Testing Strategy

### Unit Testing
- **Frontend**: React Testing Library를 사용한 컴포넌트 테스트
- **Backend**: Jest를 사용한 서비스 로직 테스트
- **Utilities**: 파싱 함수 및 유틸리티 함수 테스트

### Integration Testing
- WebSocket 통신 테스트
- 터미널 명령어 실행 테스트
- 전체 메시지 플로우 테스트

### E2E Testing
- Playwright를 사용한 브라우저 자동화 테스트
- 실제 AI 모델과의 통합 테스트 (선택적)

### Mock Strategy
- AI 모델 응답 모킹
- 터미널 명령어 실행 모킹
- WebSocket 연결 모킹

### Test Coverage Goals
- Unit Tests: 90% 이상
- Integration Tests: 주요 플로우 커버리지
- E2E Tests: 핵심 사용자 시나리오 커버리지

## Performance Considerations

### Frontend Optimization
- React 18의 Concurrent Features 활용 (Suspense, useDeferredValue)
- React.memo와 useMemo를 사용한 불필요한 리렌더링 방지
- React Virtualized를 사용한 가상 스크롤링으로 대량 메시지 처리
- 이미지 및 에셋 최적화 (WebP, AVIF 지원)
- Code Splitting과 Lazy Loading
- Service Worker를 통한 캐싱 전략

### Modern UI/UX Features
- Dark/Light 모드 지원 (시스템 설정 자동 감지)
- 반응형 디자인 (Mobile-first approach)
- 접근성 (WCAG 2.1 AA 준수)
- 키보드 네비게이션 지원
- 스크린 리더 호환성
- 고대비 모드 지원

### Backend Optimization
- 프로세스 풀링으로 리소스 효율성 향상
- 응답 스트리밍으로 사용자 경험 개선
- 메모리 사용량 모니터링 및 제한
- HTTP/2 지원
- Compression (gzip, brotli)

### Real-time Communication
- WebSocket 연결 상태 모니터링
- 자동 재연결 메커니즘 (Exponential backoff)
- 메시지 큐잉 및 순서 보장
- Connection pooling

## Security Considerations

### Input Validation
- 사용자 입력 sanitization
- 명령어 인젝션 방지
- 파일 경로 검증

### Process Security
- 터미널 명령어 실행 권한 제한
- 프로세스 실행 시간 제한
- 리소스 사용량 제한

### Network Security
- CORS 설정
- Rate limiting
- WebSocket 연결 인증 (필요시)

## Deployment Architecture

### Development Environment
- 로컬 개발 서버 (Vite + Express)
- Hot reload 지원
- 개발용 AI 모델 모킹

### Production Environment
- Docker 컨테이너화
- Nginx 리버스 프록시
- PM2를 사용한 프로세스 관리
- 로그 수집 및 모니터링