# Pot Ecosystem: Design Specification

## 1. System Architecture Overview

The Pot Ecosystem implements a 4-tier architecture designed for real-time collaborative development with AI-powered governance.

```
┌─────────────────────────────────────────────────────────────┐
│                     CLIENT TIER (Pot Shell)                  │
│  Native Electron App + Terminal Interceptor + UI Layer      │
└─────────────────────────────────────────────────────────────┘
                            ↕ WebSocket
┌─────────────────────────────────────────────────────────────┐
│                  SYNC TIER (State Engine)                    │
│     Yjs CRDTs + Socket.io + Redis + State Broadcaster       │
└─────────────────────────────────────────────────────────────┘
                            ↕ gRPC/REST
┌─────────────────────────────────────────────────────────────┐
│              INTELLIGENCE TIER (Newto Brain)                 │
│   Deterministic Governor + Gemini 2.5 Flash + Rule Engine   │
└─────────────────────────────────────────────────────────────┘
                            ↕ Container API
┌─────────────────────────────────────────────────────────────┐
│                   INFRA TIER (Cloud)                         │
│  Docker Orchestration + Federated Learning + Storage        │
└─────────────────────────────────────────────────────────────┘
```

## 2. Component Design

### 2.1 Client Tier: Pot Shell

#### 2.1.1 Terminal Interceptor
**Purpose**: Capture shell commands before kernel execution

**Technology Stack**:
- Node.js PTY (Pseudo-Terminal) for terminal emulation
- Custom syscall hooking layer
- Event-driven command pipeline

**Architecture**:
```javascript
// Command Flow
User Input → PTY Buffer → Interceptor Hook → Newto Analysis → 
  → Decision (Allow/Block/Modify) → Kernel Execution → Output Sync
```

**Key Components**:
- `CommandParser`: Tokenizes and classifies commands
- `InterceptorHook`: Registers pre-execution callbacks
- `StateSerializer`: Captures terminal state for sync
- `OutputBroadcaster`: Mirrors output to all clients

#### 2.1.2 Invisible Cockpit UI
**Design Philosophy**: Glassmorphic minimalism for cognitive focus

**UI Framework**: React + Electron with custom renderer

**Layout Structure**:
```
┌────────────────────────────────────────────────────┐
│  [Pot Status]    [Team Avatars]    [Notifications] │
├────────────────────────────────────────────────────┤
│                                                    │
│  ┌──────────────┐  ┌──────────────────────────┐  │
│  │   File Tree  │  │   Code Editor            │  │
│  │              │  │                          │  │
│  │              │  │                          │  │
│  └──────────────┘  └──────────────────────────┘  │
│                                                    │
│  ┌──────────────────────────────────────────────┐ │
│  │   Collaborative Terminal                     │ │
│  │   $ npm install express                      │ │
│  │   ⚠ Newto: Conflict detected...             │ │
│  └──────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────┘
```

**Visual Design**:
- Glassmorphic panels with backdrop blur
- Subtle animations for state changes
- Color-coded command safety indicators
- Non-blocking notification toasts

### 2.2 Sync Tier: State Engine

#### 2.2.1 CRDT-Based Synchronization
**Technology**: Yjs (Conflict-free Replicated Data Types)

**Synchronized Entities**:
- File system changes (create, modify, delete)
- Terminal buffer state
- Cursor positions
- Selection ranges
- Environment variables

**Sync Protocol**:
```
Client A Change → Yjs Document Update → WebSocket Broadcast →
  → Redis Pub/Sub → All Connected Clients → Local CRDT Merge
```

#### 2.2.2 State Broadcaster
**Purpose**: High-performance real-time state distribution

**Technology Stack**:
- Socket.io for WebSocket management
- Redis for pub/sub and state caching
- MessagePack for binary serialization

**Performance Optimizations**:
- Delta compression for file changes
- Batched updates (10ms window)
- Priority queuing for terminal vs. file events
- Client-side prediction for low latency

**Data Flow**:
```javascript
// State Update Packet
{
  type: 'terminal' | 'file' | 'cursor',
  potId: 'uuid',
  userId: 'uuid',
  timestamp: 1234567890,
  delta: { /* compressed change */ },
  vector_clock: { /* causality tracking */ }
}
```

### 2.3 Intelligence Tier: Newto Brain

#### 2.3.1 Bimodal Architecture

**Layer 1: Deterministic Governor (Local)**
- Rule-based pattern matching
- Handles 80% of common scenarios
- Zero latency, zero cost
- Hardcoded safety policies

**Layer 2: Semantic Reasoner (Cloud)**
- Gemini 2.5 Flash for complex analysis
- Handles 20% of novel scenarios
- Intent understanding and context reasoning
- Adaptive learning from federated data

#### 2.3.2 Command Analysis Pipeline

**Stage 1: Classification**
```javascript
// Command Categories
{
  SAFE: ['ls', 'cat', 'echo'],
  RISKY: ['rm -rf', 'sudo', 'chmod 777'],
  INSTALL: ['npm install', 'pip install', 'apt-get'],
  CONFIG: ['git config', 'export', 'source'],
  CUSTOM: /* user-defined rules */
}
```

**Stage 2: Context Gathering**
- Current project state
- Recent team actions
- Dependency graph
- Security policies

**Stage 3: Risk Assessment**
```javascript
// Risk Score Calculation
{
  command_risk: 0.0 - 1.0,
  state_conflict: boolean,
  security_flags: string[],
  recommendation: 'allow' | 'warn' | 'block',
  fix_suggestion: string | null
}
```

**Stage 4: Intervention Decision**
```
Risk < 0.3 → Auto-allow
Risk 0.3-0.7 → Warn with explanation
Risk > 0.7 → Block with fix suggestion
```

#### 2.3.3 Newto Reasoning Prompt Template
```
You are Newto, an AI governor for collaborative development environments.

Context:
- Command: {command}
- Project: {project_metadata}
- Team State: {recent_actions}
- Dependencies: {package_json}

Analyze:
1. Intent: What is the developer trying to achieve?
2. Impact: How will this affect the shared environment?
3. Conflicts: Are there state drift risks?
4. Security: Are there supply-chain or permission risks?

Respond with:
{
  "allow": boolean,
  "reason": "concise explanation",
  "fix": "alternative command if blocked",
  "confidence": 0.0-1.0
}
```

### 2.4 Infra Tier: Cloud Backend

#### 2.4.1 Container Orchestration
**Technology**: Docker + Kubernetes

**Environment Provisioning Flow**:
```
User Joins → API Request → K8s Pod Creation → 
  → Docker Image Pull → Volume Mount → Network Setup →
  → Environment Ready (< 30 seconds)
```

**Container Specifications**:
- Base images for common stacks (Node, Python, Java, etc.)
- Persistent volumes for project files
- Network isolation per Pot
- Resource limits (CPU, memory, storage)

#### 2.4.2 Federated Learning Node
**Purpose**: Aggregate anonymized patterns to improve global intelligence

**Architecture**:
```
Local Newto → Anonymized Metadata → Central Aggregator →
  → Pattern Analysis → Model Update → Distribution to Nodes
```

**Privacy Guarantees**:
- No source code transmitted
- Only command patterns and outcomes
- Differential privacy techniques
- Opt-out capability

**Learning Cycle**:
1. Local instances log command decisions
2. Weekly aggregation of anonymized data
3. Pattern extraction and model training
4. Distribution of updated rule sets
5. Local deterministic governor enhancement

## 3. Data Models

### 3.1 Pot (Workspace)
```typescript
interface Pot {
  id: string;
  name: string;
  owner_id: string;
  members: User[];
  created_at: Date;
  container_id: string;
  state: {
    files: FileTree;
    terminal: TerminalState;
    env_vars: Record<string, string>;
  };
  settings: PotSettings;
}
```

### 3.2 Command Event
```typescript
interface CommandEvent {
  id: string;
  pot_id: string;
  user_id: string;
  command: string;
  timestamp: Date;
  status: 'pending' | 'allowed' | 'blocked' | 'modified';
  newto_analysis: {
    risk_score: number;
    reasoning: string;
    suggestion: string | null;
  };
  execution_result: {
    exit_code: number;
    stdout: string;
    stderr: string;
  } | null;
}
```

### 3.3 Sync Event
```typescript
interface SyncEvent {
  type: 'file' | 'terminal' | 'cursor' | 'env';
  pot_id: string;
  user_id: string;
  timestamp: number;
  vector_clock: Record<string, number>;
  payload: any;
}
```

## 4. User Flow Design

### 4.1 Onboarding Flow
```
1. User clicks "Join Pot" link
2. Pot Shell downloads (if first time)
3. Authentication via OAuth
4. Container provisioning (30s)
5. Initial state sync (5s)
6. Welcome tutorial overlay
7. Ready to collaborate
```

### 4.2 Command Interception Flow
```
1. Developer types: npm install lodash
2. Interceptor captures before execution
3. Deterministic check: INSTALL category
4. Semantic analysis: Check package security
5. Newto decision: WARN (unpopular package version)
6. Modal appears: "⚠ This version has known vulnerabilities"
7. Options: [Cancel] [Install Anyway] [Use Safe Version]
8. User selects "Use Safe Version"
9. Command modified: npm install lodash@latest
10. Execution proceeds
11. State syncs to all team members
```

### 4.3 Conflict Resolution Flow
```
1. User A: npm install react@17
2. User B (simultaneously): npm install react@18
3. Sync engine detects conflict
4. Newto analyzes: Breaking change detected
5. Both users see modal: "Conflict: React version mismatch"
6. Newto suggests: "Use React 18 (latest stable)"
7. One-click resolution: Update package.json
8. State reconciles across all clients
9. Notification: "Conflict resolved by Newto"
```

## 5. Security Design

### 5.1 Threat Model
**Threats**:
- Malicious package installation
- Privilege escalation commands
- Data exfiltration via terminal
- Man-in-the-middle attacks on sync
- Unauthorized Pot access

**Mitigations**:
- Pre-execution package scanning
- Command whitelist/blacklist
- End-to-end encryption (TLS 1.3)
- JWT-based authentication
- Role-based access control

### 5.2 Security Architecture
```
┌─────────────────────────────────────────┐
│  Command Input                          │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  Deterministic Security Rules           │
│  - Blacklist dangerous patterns         │
│  - Require sudo confirmation            │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  Package Security Scan                  │
│  - CVE database lookup                  │
│  - License compliance check             │
│  - Dependency tree analysis             │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  Semantic Risk Analysis                 │
│  - Intent classification                │
│  - Impact prediction                    │
└─────────────────────────────────────────┘
              ↓
        [Allow/Block]
```

## 6. Performance Design

### 6.1 Latency Targets
- Command interception: < 10ms
- State sync propagation: < 50ms
- UI responsiveness: 60 FPS
- Container provisioning: < 30s
- Newto analysis: < 500ms

### 6.2 Optimization Strategies
- Client-side prediction for instant feedback
- Delta compression for file sync
- Lazy loading for large file trees
- Connection pooling for WebSockets
- Redis caching for frequent queries
- CDN for static assets

### 6.3 Scalability Design
**Horizontal Scaling**:
- Stateless sync servers behind load balancer
- Redis cluster for distributed state
- Kubernetes auto-scaling for containers
- Regional deployment for low latency

**Capacity Planning**:
- 50 users per Pot (soft limit)
- 1000 concurrent Pots per cluster
- 10,000 commands/second per sync server
- 1 PB storage capacity

## 7. Technology Stack Summary

### 7.1 Frontend
- Electron (cross-platform native app)
- React (UI framework)
- Yjs (CRDT library)
- Socket.io-client (WebSocket)
- Monaco Editor (code editing)
- Xterm.js (terminal emulation)

### 7.2 Backend
- Node.js (sync server)
- Python (AI reasoning service)
- Redis (state cache + pub/sub)
- PostgreSQL (persistent storage)
- Docker + Kubernetes (containers)
- Nginx (load balancing)

### 7.3 AI/ML
- Gemini 2.5 Flash (semantic reasoning)
- Custom rule engine (deterministic)
- TensorFlow (federated learning)

### 7.4 DevOps
- GitHub Actions (CI/CD)
- Terraform (infrastructure as code)
- Prometheus + Grafana (monitoring)
- Sentry (error tracking)

## 8. Implementation Phases

### Phase 1: Foundation (Months 1-2)
- Basic Electron shell
- Terminal interceptor
- File sync with Yjs
- Simple command whitelist

### Phase 2: Intelligence (Months 3-4)
- Deterministic governor
- Gemini integration
- Risk assessment pipeline
- Intervention UI

### Phase 3: Collaboration (Months 5-6)
- Multi-user sync
- Conflict resolution
- Federated learning
- Production hardening

## 9. Testing Strategy

### 9.1 Unit Testing
- Command parser logic
- CRDT merge operations
- Risk scoring algorithms
- UI component behavior

### 9.2 Integration Testing
- End-to-end sync flow
- Newto analysis pipeline
- Container provisioning
- Authentication flow

### 9.3 Performance Testing
- Sync latency under load
- Concurrent user stress test
- Memory leak detection
- Network partition recovery

### 9.4 Security Testing
- Penetration testing
- Vulnerability scanning
- Encryption validation
- Access control verification

## 10. Monitoring & Observability

### 10.1 Key Metrics
- Sync latency (p50, p95, p99)
- Command interception rate
- Newto accuracy (precision/recall)
- Container provisioning time
- User session duration
- Error rates by component

### 10.2 Logging Strategy
- Structured JSON logs
- Distributed tracing (OpenTelemetry)
- Centralized log aggregation
- Real-time alerting

### 10.3 Dashboards
- System health overview
- User activity analytics
- Cost tracking
- Security incident monitoring
