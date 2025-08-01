# AI Study Buddy Chatbot - Setup Guide

This project is a real-time AI-powered study chatbot that uses WebSocket communication between a React frontend and Node.js backend, connected to a local Llama AI model.

## 🏗️ Architecture Overview

```
Frontend (React) ↔ WebSocket ↔ Backend (Node.js) ↔ HTTP ↔ Llama AI (Ollama)
```

- **Frontend**: React TypeScript app with Socket.IO client
- **Backend**: Express server with Socket.IO for real-time communication
- **AI Model**: Local Llama model running via Ollama

## 📋 Prerequisites

1. **Node.js** (v16 or higher)
2. **Ollama** with Llama model installed
3. **Git** (for version control)

## 🚀 Installation & Setup

### Step 1: Install Ollama and Llama Model

1. **Install Ollama**: Visit [ollama.ai](https://ollama.ai) and download for your OS
2. **Install Llama model**:
   ```bash
   ollama pull llama3.1
   ```
3. **Start Ollama server**:
   ```bash
   ollama serve
   ```
   This will run on `http://localhost:11434`

### Step 2: Backend Setup

1. **Navigate to Backend directory**:
   ```bash
   cd Backend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the backend server**:
   ```bash
   npm start
   ```
   
   The server will run on `http://localhost:3001`

### Step 3: Frontend Setup

1. **Open a new terminal** and navigate to the root directory

2. **Install frontend dependencies**:
   ```bash
   npm install
   ```

3. **Start the React development server**:
   ```bash
   npm start
   ```
   
   The app will open at `http://localhost:3000`

## 🔗 How It Works

### WebSocket Communication Flow:

1. **User sends message** → Frontend captures input
2. **Frontend emits `chat_message`** → Via Socket.IO to backend
3. **Backend receives message** → Processes it
4. **Backend calls Llama AI** → HTTP request to Ollama
5. **AI responds** → Backend receives AI response
6. **Backend emits `chat_response`** → Via Socket.IO to frontend
7. **Frontend displays response** → Real-time update in chat

### Key Features:

- ✅ **Real-time Communication**: Instant messaging via WebSockets
- ✅ **AI Integration**: Powered by local Llama 3.1 model
- ✅ **Modern UI**: Beautiful chat interface with animations
- ✅ **Connection Status**: Live connection indicator
- ✅ **Error Handling**: Graceful error handling and user feedback
- ✅ **Responsive Design**: Works on desktop and mobile

## 🧪 Testing the System

1. **Check connection status** - Look for green "🟢 Connected" indicator
2. **Send a test message** - Try: "What is photosynthesis?"
3. **Verify AI response** - Should get educational answer from Llama
4. **Test error handling** - Stop Ollama service to see error messages

## 🔧 Configuration

### Backend Configuration (`Backend/server.js`):
- **Port**: 3001 (can be changed via PORT environment variable)
- **CORS**: Configured for localhost:3000
- **AI Model**: llama3.1 (change in server.js if needed)
- **Ollama URL**: http://localhost:11434

### Frontend Configuration (`src/services/chatbotService.ts`):
- **Socket URL**: http://localhost:3001
- **Timeout**: 30 seconds for AI responses

## 🐛 Troubleshooting

### Common Issues:

1. **"🔴 Disconnected" status**:
   - Ensure backend server is running on port 3001
   - Check for CORS issues in browser console

2. **"I'm having trouble connecting to my knowledge base"**:
   - Verify Ollama is running: `ollama serve`
   - Check if llama3.1 model is installed: `ollama list`
   - Test Ollama API directly: 
     ```bash
     curl http://localhost:11434/api/generate -d '{
       "model": "llama3.1",
       "prompt": "Hello",
       "stream": false
     }'
     ```

3. **Frontend not loading**:
   - Ensure all dependencies are installed: `npm install`
   - Check for TypeScript errors in terminal
   - Clear browser cache

4. **Socket.IO connection errors**:
   - Check backend logs for connection attempts
   - Verify no firewall blocking ports 3000/3001
   - Try refreshing the page

### Debug Commands:

```bash
# Check if Ollama is running
curl http://localhost:11434/api/tags

# Check backend health
curl http://localhost:3001/health

# Check backend AI route
curl -X POST http://localhost:3001/ai/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello"}'
```

## 📁 File Structure

```
├── Backend/
│   ├── server.js          # Main server with Socket.IO
│   ├── routes/airoutes.js # REST API routes (backup)
│   └── package.json       # Backend dependencies
├── src/
│   ├── components/
│   │   ├── Chat.tsx       # Main chat component
│   │   └── Chat.css       # Chat styling
│   ├── services/
│   │   └── chatbotService.ts # WebSocket service
│   └── App.tsx            # Main app component
└── package.json           # Frontend dependencies
```

## 🚀 Next Steps

1. **Customize AI prompts** in `Backend/server.js`
2. **Add more AI models** support
3. **Implement user authentication**
4. **Add chat history persistence**
5. **Deploy to production**

## 📝 Environment Variables

Create `.env` files for configuration:

**Backend/.env**:
```
PORT=3001
OLLAMA_URL=http://localhost:11434
AI_MODEL=llama3.1
```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Make changes
4. Test thoroughly
5. Submit pull request

---

**Happy Coding! 🎉** 