# Voice Agent Service - Implementation Guide

## 1. Development Environment Setup

### 1.1 Prerequisites

```bash
# Node.js 22+ (already installed)
node --version  # Should show v22.14.0

# Install pnpm for package management
npm install -g pnpm

# Verify installation
pnpm --version
```

### 1.2 Hugging Face Setup

```bash
# Install Hugging Face CLI
pip install huggingface_hub

# Login to Hugging Face (get token from https://huggingface.co/settings/tokens)
huggingface-cli login
```

### 1.3 Environment Configuration

Create `.env` file in project root:

```env
# Hugging Face Configuration
HUGGINGFACE_API_TOKEN=your_hf_token_here
GEMMA_MODEL_ID=google/gemma-2-3n-it
VOICE_MODEL_ID=microsoft/speecht5_tts
HF_INFERENCE_ENDPOINT=https://api-inference.huggingface.co

# Server Configuration
PORT=3001
WS_PORT=3002
NODE_ENV=development

# Database
DATABASE_URL=./data/voice_agent.db
REDIS_URL=redis://localhost:6379

# Audio Configuration
AUDIO_SAMPLE_RATE=16000
AUDIO_CHUNK_SIZE=1024
MAX_AUDIO_DURATION=30000

# MCP Configuration
MCP_SERVER_TIMEOUT=5000
MCP_MAX_CONNECTIONS=10
```

## 2. Project Structure

```
d:\Trae Voice Agent\
├── .trae/
│   └── documents/           # Documentation
├── src/
│   ├── backend/
│   │   ├── services/
│   │   │   ├── huggingface.service.ts
│   │   │   ├── voice.service.ts
│   │   │   ├── mcp.service.ts
│   │   │   └── session.service.ts
│   │   ├── models/
│   │   │   ├── database.ts
│   │   │   └── types.ts
│   │   ├── routes/
│   │   │   ├── voice.routes.ts
│   │   │   └── mcp.routes.ts
│   │   ├── websocket/
│   │   │   └── voice.handler.ts
│   │   └── app.ts
│   ├── frontend/
│   │   ├── components/
│   │   │   ├── VoiceAgent.tsx
│   │   │   ├── AudioControls.tsx
│   │   │   └── ConversationHistory.tsx
│   │   ├── hooks/
│   │   │   ├── useVoiceAgent.ts
│   │   │   └── useAudioStream.ts
│   │   ├── services/
│   │   │   └── api.service.ts
│   │   └── index.tsx
│   └── shared/
│       └── types.ts
├── package.json
├── tsconfig.json
└── .env
```

## 3. Backend Implementation

### 3.1 Package Dependencies

```json
{
  "name": "trae-voice-agent",
  "version": "1.0.0",
  "scripts": {
    "dev": "tsx watch src/backend/app.ts",
    "build": "tsc",
    "start": "node dist/backend/app.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "ws": "^8.14.2",
    "sqlite3": "^5.1.6",
    "redis": "^4.6.10",
    "axios": "^1.6.2",
    "multer": "^1.4.5-lts.1",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "uuid": "^9.0.1",
    "@types/node": "^20.10.0"
  },
  "devDependencies": {
    "typescript": "^5.3.2",
    "tsx": "^4.6.0",
    "@types/express": "^4.17.21",
    "@types/ws": "^8.5.10",
    "@types/cors": "^2.8.17",
    "@types/multer": "^1.4.11",
    "@types/uuid": "^9.0.7"
  }
}
```

### 3.2 Hugging Face Service

```typescript
// src/backend/services/huggingface.service.ts
import axios from 'axios';

export class HuggingFaceService {
  private apiToken: string;
  private baseUrl: string;
  private gemmaModelId: string;
  private voiceModelId: string;

  constructor() {
    this.apiToken = process.env.HUGGINGFACE_API_TOKEN!;
    this.baseUrl = process.env.HF_INFERENCE_ENDPOINT!;
    this.gemmaModelId = process.env.GEMMA_MODEL_ID!;
    this.voiceModelId = process.env.VOICE_MODEL_ID!;
  }

  async processWithGemma(prompt: string, context?: any): Promise<string> {
    try {
      const response = await axios.post(
        `${this.baseUrl}/models/${this.gemmaModelId}`,
        {
          inputs: prompt,
          parameters: {
            max_new_tokens: 512,
            temperature: 0.7,
            top_p: 0.9,
            do_sample: true
          }
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiToken}`,
            'Content-Type': 'application/json'
          }
        }
      );

      return response.data[0]?.generated_text || 'No response generated';
    } catch (error) {
      console.error('Gemma processing error:', error);
      throw new Error('Failed to process with Gemma 3N');
    }
  }

  async synthesizeVoice(text: string): Promise<ArrayBuffer> {
    try {
      const response = await axios.post(
        `${this.baseUrl}/models/${this.voiceModelId}`,
        {
          inputs: text
        },
        {
          headers: {
            'Authorization': `Bearer ${this.apiToken}`,
            'Content-Type': 'application/json'
          },
          responseType: 'arraybuffer'
        }
      );

      return response.data;
    } catch (error) {
      console.error('Voice synthesis error:', error);
      throw new Error('Failed to synthesize voice');
    }
  }
}
```

### 3.3 MCP Service Integration

```typescript
// src/backend/services/mcp.service.ts
import { EventEmitter } from 'events';

interface MCPServer {
  id: string;
  url: string;
  name: string;
  capabilities: string[];
  connected: boolean;
}

export class MCPService extends EventEmitter {
  private servers: Map<string, MCPServer> = new Map();
  private connections: Map<string, WebSocket> = new Map();

  async discoverServers(): Promise<MCPServer[]> {
    // Implement MCP server discovery
    const defaultServers: MCPServer[] = [
      {
        id: 'filesystem',
        url: 'ws://localhost:3003/mcp',
        name: 'File System MCP',
        capabilities: ['read_file', 'write_file', 'list_directory'],
        connected: false
      },
      {
        id: 'git',
        url: 'ws://localhost:3004/mcp',
        name: 'Git MCP',
        capabilities: ['git_status', 'git_commit', 'git_push'],
        connected: false
      }
    ];

    return defaultServers;
  }

  async connectToServer(serverId: string): Promise<boolean> {
    const server = this.servers.get(serverId);
    if (!server) {
      throw new Error(`Server ${serverId} not found`);
    }

    try {
      const ws = new WebSocket(server.url);
      
      ws.on('open', () => {
        server.connected = true;
        this.connections.set(serverId, ws);
        this.emit('server_connected', serverId);
      });

      ws.on('close', () => {
        server.connected = false;
        this.connections.delete(serverId);
        this.emit('server_disconnected', serverId);
      });

      return true;
    } catch (error) {
      console.error(`Failed to connect to MCP server ${serverId}:`, error);
      return false;
    }
  }

  async sendRequest(serverId: string, method: string, params: any): Promise<any> {
    const connection = this.connections.get(serverId);
    if (!connection) {
      throw new Error(`No connection to server ${serverId}`);
    }

    return new Promise((resolve, reject) => {
      const requestId = Date.now().toString();
      const request = {
        jsonrpc: '2.0',
        id: requestId,
        method,
        params
      };

      const timeout = setTimeout(() => {
        reject(new Error('MCP request timeout'));
      }, 5000);

      connection.once('message', (data) => {
        clearTimeout(timeout);
        try {
          const response = JSON.parse(data.toString());
          if (response.id === requestId) {
            resolve(response.result);
          }
        } catch (error) {
          reject(error);
        }
      });

      connection.send(JSON.stringify(request));
    });
  }
}
```

### 3.4 Voice WebSocket Handler

```typescript
// src/backend/websocket/voice.handler.ts
import WebSocket from 'ws';
import { HuggingFaceService } from '../services/huggingface.service';
import { MCPService } from '../services/mcp.service';
import { SessionService } from '../services/session.service';

export class VoiceWebSocketHandler {
  private hfService: HuggingFaceService;
  private mcpService: MCPService;
  private sessionService: SessionService;

  constructor() {
    this.hfService = new HuggingFaceService();
    this.mcpService = new MCPService();
    this.sessionService = new SessionService();
  }

  handleConnection(ws: WebSocket, userId: string) {
    console.log(`Voice WebSocket connected for user: ${userId}`);

    ws.on('message', async (data) => {
      try {
        const message = JSON.parse(data.toString());
        await this.handleMessage(ws, userId, message);
      } catch (error) {
        console.error('WebSocket message error:', error);
        ws.send(JSON.stringify({
          type: 'error',
          message: 'Failed to process message'
        }));
      }
    });

    ws.on('close', () => {
      console.log(`Voice WebSocket disconnected for user: ${userId}`);
    });
  }

  private async handleMessage(ws: WebSocket, userId: string, message: any) {
    switch (message.type) {
      case 'audio_chunk':
        await this.processAudioChunk(ws, userId, message.data);
        break;
      case 'text_input':
        await this.processTextInput(ws, userId, message.text);
        break;
      case 'mcp_request':
        await this.processMCPRequest(ws, userId, message);
        break;
      default:
        ws.send(JSON.stringify({
          type: 'error',
          message: `Unknown message type: ${message.type}`
        }));
    }
  }

  private async processAudioChunk(ws: WebSocket, userId: string, audioData: ArrayBuffer) {
    // Since we're using Trae's audio-to-audio capabilities,
    // we can directly process the audio as text input
    ws.send(JSON.stringify({
      type: 'processing_status',
      status: 'Processing audio input...'
    }));

    // For now, simulate audio-to-text conversion
    // In real implementation, this would use Trae's audio-to-audio
    const simulatedText = "User spoke: [Audio input processed]";
    await this.processTextInput(ws, userId, simulatedText);
  }

  private async processTextInput(ws: WebSocket, userId: string, text: string) {
    try {
      ws.send(JSON.stringify({
        type: 'processing_status',
        status: 'Generating response...'
      }));

      // Process with Gemma 3N
      const response = await this.hfService.processWithGemma(text);

      // Synthesize voice response
      const audioBuffer = await this.hfService.synthesizeVoice(response);

      // Save to session
      await this.sessionService.saveMessage(userId, 'user', text);
      await this.sessionService.saveMessage(userId, 'assistant', response);

      // Send response
      ws.send(JSON.stringify({
        type: 'voice_response',
        text: response,
        audio: Array.from(new Uint8Array(audioBuffer))
      }));

    } catch (error) {
      console.error('Text processing error:', error);
      ws.send(JSON.stringify({
        type: 'error',
        message: 'Failed to process input'
      }));
    }
  }

  private async processMCPRequest(ws: WebSocket, userId: string, message: any) {
    try {
      const result = await this.mcpService.sendRequest(
        message.serverId,
        message.method,
        message.params
      );

      ws.send(JSON.stringify({
        type: 'mcp_response',
        requestId: message.requestId,
        result
      }));
    } catch (error) {
      ws.send(JSON.stringify({
        type: 'mcp_error',
        requestId: message.requestId,
        error: error.message
      }));
    }
  }
}
```

## 4. Frontend Integration

### 4.1 React Voice Agent Component

```typescript
// src/frontend/components/VoiceAgent.tsx
import React, { useState, useEffect, useRef } from 'react';
import { useVoiceAgent } from '../hooks/useVoiceAgent';

interface VoiceAgentProps {
  traeUserId: string;
  onClose: () => void;
}

export const VoiceAgent: React.FC<VoiceAgentProps> = ({ traeUserId, onClose }) => {
  const {
    isConnected,
    isRecording,
    isProcessing,
    messages,
    connect,
    disconnect,
    startRecording,
    stopRecording,
    sendText
  } = useVoiceAgent(traeUserId);

  const [textInput, setTextInput] = useState('');
  const messagesEndRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    connect();
    return () => disconnect();
  }, []);

  useEffect(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages]);

  const handleSendText = () => {
    if (textInput.trim()) {
      sendText(textInput);
      setTextInput('');
    }
  };

  return (
    <div className="voice-agent-container">
      <div className="voice-agent-header">
        <h3>Voice Agent</h3>
        <div className="connection-status">
          <span className={`status-indicator ${isConnected ? 'connected' : 'disconnected'}`} />
          {isConnected ? 'Connected' : 'Disconnected'}
        </div>
        <button onClick={onClose} className="close-button">×</button>
      </div>

      <div className="conversation-area">
        {messages.map((message, index) => (
          <div key={index} className={`message ${message.type}`}>
            <div className="message-content">{message.content}</div>
            {message.audioUrl && (
              <audio controls src={message.audioUrl} className="message-audio" />
            )}
          </div>
        ))}
        {isProcessing && (
          <div className="message assistant processing">
            <div className="typing-indicator">Processing...</div>
          </div>
        )}
        <div ref={messagesEndRef} />
      </div>

      <div className="voice-controls">
        <button
          className={`record-button ${isRecording ? 'recording' : ''}`}
          onClick={isRecording ? stopRecording : startRecording}
          disabled={!isConnected || isProcessing}
        >
          {isRecording ? '🔴 Stop' : '🎤 Record'}
        </button>

        <div className="text-input-area">
          <input
            type="text"
            value={textInput}
            onChange={(e) => setTextInput(e.target.value)}
            onKeyPress={(e) => e.key === 'Enter' && handleSendText()}
            placeholder="Type your message..."
            disabled={!isConnected || isProcessing}
          />
          <button
            onClick={handleSendText}
            disabled={!isConnected || isProcessing || !textInput.trim()}
          >
            Send
          </button>
        </div>
      </div>
    </div>
  );
};
```

## 5. Deployment Instructions

### 5.1 Local Development

```bash
# Install dependencies
pnpm install

# Start Redis (if using)
redis-server

# Start development server
pnpm run dev
```

### 5.2 Production Build

```bash
# Build the application
pnpm run build

# Start production server
pnpm start
```

### 5.3 Docker Deployment

```dockerfile
# Dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY dist/ ./dist/
COPY .env ./

EXPOSE 3001 3002

CMD ["node", "dist/backend/app.js"]
```

```yaml
# docker-compose.yml
version: '3.8'
services:
  voice-agent:
    build: .
    ports:
      - "3001:3001"
      - "3002:3002"
    environment:
      - NODE_ENV=production
    volumes:
      - ./data:/app/data
  
  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
```

## 6. Testing and Validation

### 6.1 API Testing

```bash
# Test Hugging Face connection
curl -X POST http://localhost:3001/api/voice/test-hf \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello, this is a test"}'

# Test WebSocket connection
wscat -c ws://localhost:3002/voice/stream
```

### 6.2 Integration Testing

1. Verify Trae IDE integration
2. Test audio input/output pipeline
3. Validate Gemma 3N responses
4. Test MCP server connections
5. Verify conversation persistence

## 7. Monitoring and Maintenance

### 7.1 Health Checks

* Hugging Face API availability

* WebSocket connection stability

* Database connectivity

* MCP server status

### 7.2 Performance Optimization

* Audio chunk size tuning

* Response caching

* Connection pooling

* Model response optimization

This implementation provides a robust foundation for the voice agent service with Hugging Face integration, MCP support, and seamless Trae IDE integration.
