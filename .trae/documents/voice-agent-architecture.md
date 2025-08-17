# Voice Agent Service - Technical Architecture Document

## 1. Architecture Design

```mermaid
graph TD
    A[Trae IDE Client] --> B[Voice Agent Frontend]
    B --> C[WebSocket Connection]
    C --> D[Voice Service Backend]
    D --> E[Hugging Face Inference API]
    D --> F[MCP Server Manager]
    D --> G[Supabase Database]
    D --> H[RunPod Serverless]
    
    I[Web Interface] --> C
    
    subgraph "Frontend Layer"
        A
        B
        I
    end
    
    subgraph "Backend Layer"
        C
        D
        F
        G
    end
    
    subgraph "AI Services"
        E
        H
        J[Gemma 3-it-4B-Uncensored]
        K[Open Source Voice Models]
        L[Chatterbox TTS]
    end
    
    subgraph "External Services"
        M[MCP Servers]
    end
    
    E --> J
    E --> K
    H --> L
    F --> M
```

## 2. Technology Description

* **Frontend**: React\@18 + TypeScript + WebRTC + Trae IDE SDK

* **Backend**: Node.js\@22 + Express\@4 + WebSocket + TypeScript

* **AI Services**: 
  * Hugging Face Inference API + Gemma 3-it-4B-Uncensored
  * RunPod Serverless with Chatterbox TTS
  * Open Source Voice Models

* **Storage**: Supabase (PostgreSQL + Real-time subscriptions)

* **Protocol**: MCP (Model Context Protocol) for extensibility

* **Audio Processing**: Web Audio API + Trae's audio-to-audio capabilities

## 3. Route Definitions

| Route           | Purpose                                          |
| --------------- | ------------------------------------------------ |
| /voice          | Main voice agent interface within Trae IDE       |
| /voice/stream   | WebSocket endpoint for real-time audio streaming |
| /voice/history  | Conversation history and session management      |
| /voice/settings | Voice model selection and audio preferences      |
| /voice/mcp      | MCP server management and configuration          |
| /web            | Web interface for accessing outside Trae IDE     |

## 4. API Definitions

### 4.1 Core API

**Voice Streaming Endpoint**

```
WS /api/voice/stream
```

WebSocket Messages:

| Message Type       | Direction       | Description                    |
| ------------------ | --------------- | ------------------------------ |
| audio\_chunk       | Client → Server | Raw audio data from microphone |
| voice\_response    | Server → Client | Synthesized voice response     |
| processing\_status | Server → Client | LLM processing status updates  |
| error              | Server → Client | Error notifications            |

**LLM Processing**

```
POST /api/voice/process
```

Request:

| Param Name    | Param Type  | isRequired | Description                            |
| ------------- | ----------- | ---------- | -------------------------------------- |
| audio\_data   | ArrayBuffer | true       | Audio input from Trae's audio-to-audio |
| context       | object      | false      | Conversation context and history       |
| model\_config | object      | false      | Gemma model configuration parameters    |

Response:

| Param Name       | Param Type | Description                                 |
| ---------------- | ---------- | ------------------------------------------- |
| response\_text   | string     | Generated text response from Gemma model    |
| audio\_url       | string     | URL to synthesized voice response           |
| processing\_time | number     | Response generation time in ms              |

**MCP Server Management**

```
GET /api/mcp/servers
POST /api/mcp/connect
DELETE /api/mcp/disconnect/{serverId}
```

### 4.2 Hugging Face Integration

**Gemma 3-it-4B-Uncensored LLM Endpoint**

```
POST https://api-inference.huggingface.co/models/DavidAU/Gemma-3-it-4B-Uncensored-DBL-X-GGUF
```

**Voice Model Endpoints**

```
POST https://api-inference.huggingface.co/models/microsoft/speecht5_tts
POST https://api-inference.huggingface.co/models/facebook/mms-tts-eng
```

### 4.3 RunPod Integration

**Chatterbox TTS Endpoint**

```
POST https://api.runpod.ai/v2/{endpoint_id}/run
```

Request:

| Param Name | Param Type | Description                      |
| ---------- | ---------- | -------------------------------- |
| input      | object     | Input parameters for Chatterbox  |
| text       | string     | Text to synthesize               |
| voice      | string     | Voice ID or configuration        |
| options    | object     | Additional synthesis parameters  |

### 4.4 Supabase Integration

**Database Tables**

```
users
conversations
messages
voice_preferences
mcp_sessions
```

**Real-time Subscriptions**

```
supabase.channel('public:messages').on('postgres_changes', { event: 'INSERT', schema: 'public', table: 'messages' }, handler)
```

## 5. Server Architecture Diagram

```mermaid
graph TD
    A[WebSocket Handler] --> B[Audio Processor]
    B --> C[LLM Service]
    C --> D[Voice Synthesis Service]
    D --> E[Response Handler]
    E --> A
    
    C --> F[Hugging Face Client]
    F --> G[Gemma 3-it-4B-Uncensored API]
    
    D --> H[HF Voice Client]
    H --> I[TTS Model API]
    
    D --> J[RunPod Client]
    J --> K[Chatterbox API]
    
    B --> L[MCP Manager]
    L --> M[External MCP Servers]
    
    A --> N[Session Manager]
    N --> O[Supabase Client]
    O --> P[(Supabase Database)]
    
    subgraph "Voice Service Core"
        A
        B
        C
        D
        E
    end
    
    subgraph "External APIs"
        G
        I
        K
        M
    end
    
    subgraph "Storage Layer"
        P
    end
```

## 6. Data Model

### 6.1 Data Model Definition

```mermaid
erDiagram
    USER ||--o{ CONVERSATION : has
    CONVERSATION ||--o{ MESSAGE : contains
    USER ||--o{ VOICE_PREFERENCE : configures
    CONVERSATION ||--o{ MCP_SESSION : uses
    
    USER {
        string id PK
        string trae_user_id
        string name
        timestamp created_at
        timestamp last_active
    }
    
    CONVERSATION {
        string id PK
        string user_id FK
        string title
        object context
        timestamp created_at
        timestamp updated_at
    }
    
    MESSAGE {
        string id PK
        string conversation_id FK
        string type
        text content
        string audio_url
        number processing_time
        timestamp created_at
    }
    
    VOICE_PREFERENCE {
        string id PK
        string user_id FK
        string voice_model
        number speech_rate
        number volume
        object llm_config
    }
    
    MCP_SESSION {
        string id PK
        string conversation_id FK
        string server_id
        string server_url
        object connection_config
        timestamp connected_at
    }
```

### 6.2 Supabase Schema Definition

**Users Table**

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trae_user_id TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    last_active TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_users_trae_id ON users(trae_user_id);
```

**Conversations Table**

```sql
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    title TEXT NOT NULL,
    context JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_conversations_user_id ON conversations(user_id);
CREATE INDEX idx_conversations_updated_at ON conversations(updated_at DESC);
```

**Messages Table**

```sql
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL,
    type TEXT NOT NULL CHECK (type IN ('user', 'assistant', 'system')),
    content TEXT NOT NULL,
    audio_url TEXT,
    processing_time INTEGER, -- milliseconds
    created_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (conversation_id) REFERENCES conversations(id) ON DELETE CASCADE
);

CREATE INDEX idx_messages_conversation_id ON messages(conversation_id);
CREATE INDEX idx_messages_created_at ON messages(created_at);
```

**Voice Preferences Table**

```sql
CREATE TABLE voice_preferences (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    voice_model TEXT DEFAULT 'microsoft/speecht5_tts',
    speech_rate REAL DEFAULT 1.0,
    volume REAL DEFAULT 0.8,
    llm_config JSONB DEFAULT '{"model": "DavidAU/Gemma-3-it-4B-Uncensored-DBL-X-GGUF", "max_tokens": 512, "temperature": 0.7, "top_p": 0.9}'::jsonb,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE UNIQUE INDEX idx_voice_preferences_user_id ON voice_preferences(user_id);
```

**MCP Sessions Table**

```sql
CREATE TABLE mcp_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL,
    server_id TEXT NOT NULL,
    server_url TEXT NOT NULL,
    connection_config JSONB,
    connected_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (conversation_id) REFERENCES conversations(id) ON DELETE CASCADE
);

CREATE INDEX idx_mcp_sessions_conversation_id ON mcp_sessions(conversation_id);
```

**Initial Configuration Data**

```sql
-- Default voice models
INSERT INTO voice_preferences (user_id, voice_model, speech_rate, volume, llm_config)
SELECT id, 'microsoft/speecht5_tts', 1.0, 0.8, 
       '{"model": "DavidAU/Gemma-3-it-4B-Uncensored-DBL-X-GGUF", "max_tokens": 512, "temperature": 0.7, "top_p": 0.9}'::jsonb
FROM users WHERE id NOT IN (SELECT user_id FROM voice_preferences);
```

## 7. Web Interface Architecture

```mermaid
graph TD
    A[Web Client] --> B[React Application]
    B --> C[Voice Agent Components]
    C --> D[WebSocket Connection]
    D --> E[Voice Service Backend]
    
    C --> F[Audio Processing]
    F --> G[Web Audio API]
    
    C --> H[UI Components]
    H --> I[Conversation Display]
    H --> J[Voice Controls]
    H --> K[Settings Panel]
    
    subgraph "Web Frontend"
        A
        B
        C
        F
        G
        H
        I
        J
        K
    end
    
    subgraph "Backend Services"
        D
        E
    end
```

The updated architecture incorporates the Gemma 3-it-4B-Uncensored model, Supabase for context and memory storage, RunPod serverless endpoint with Chatterbox, and a web interface for accessing the assistant outside Trae IDE. This design enables a continuous AI assistant experience with robust voice capabilities and persistent conversation context.