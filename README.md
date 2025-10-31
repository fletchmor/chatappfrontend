# Real-Time Chat Application - Frontend

A modern, real-time chat application built with React and WebSocket. This frontend connects to the [Real-TimeChatApp](https://github.com/fletchmor/Real-TimeChatApp) Go backend.

## Features

- **Real-time messaging** - Instant message delivery using WebSocket
- **User authentication** - Simple username-based login
- **Online users list** - See who's currently connected
- **Connection status indicator** - Visual feedback for connection state
- **Auto-reconnect** - Automatically reconnects if connection is lost
- **Responsive design** - Works on desktop and mobile devices
- **Modern UI** - Dark theme with smooth animations

## Tech Stack

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **WebSocket** - Real-time communication
- **CSS3** - Modern styling with CSS variables

## Prerequisites

- Node.js 16+ and npm
- Backend server running ([Real-TimeChatApp](https://github.com/fletchmor/Real-TimeChatApp))

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd chatappfrontend
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:
```bash
cp .env.example .env
```

Edit `.env` and set your WebSocket server URL:
```env
VITE_WS_URL=ws://localhost:8080/ws
```

## Running the Application

### Development Mode
```bash
npm run dev
```

The application will start at `http://localhost:5173`

### Production Build
```bash
npm run build
npm run preview
```

## Backend Setup

This frontend requires the Go backend server to be running. Follow these steps:

1. Clone and navigate to the backend:
```bash
git clone https://github.com/fletchmor/Real-TimeChatApp.git
cd Real-TimeChatApp
```

2. Create a `.env` file in the backend directory:
```env
PORT=8080
```

3. Run the backend server:
```bash
go run cmd/main.go
```

The backend will start at `http://localhost:8080`

## Usage

1. Start the backend server (see Backend Setup)
2. Start the frontend application (`npm run dev`)
3. Open your browser to `http://localhost:5173`
4. Enter a username (3-20 characters)
5. Start chatting!

## Project Structure

```
src/
├── components/          # React components
│   ├── Chat.jsx        # Message display component
│   ├── Login.jsx       # Login form component
│   ├── MessageInput.jsx # Message input component
│   ├── UserList.jsx    # Online users list
│   └── *.css          # Component styles
├── hooks/
│   └── useWebSocket.js # WebSocket connection hook
├── config/
│   └── config.js       # Configuration
├── App.jsx             # Main application component
├── App.css             # App styles
├── main.jsx            # Application entry point
└── index.css           # Global styles
```

## WebSocket Message Format

### New User (Client → Server)
```json
{
  "type": "new_user",
  "username": "john_doe"
}
```

### New User (Server → Client)
```json
{
  "type": "new_user",
  "userId": "uuid-here",
  "username": "john_doe"
}
```

### Broadcast Message (Client → Server)
```json
{
  "type": "broadcast_message",
  "username": "john_doe",
  "message": "Hello, world!",
  "timestamp": "2025-10-28T12:00:00Z"
}
```

### Broadcast Message (Server → Client)
```json
{
  "type": "broadcast_message",
  "username": "john_doe",
  "message": "Hello, world!",
  "timestamp": "2025-10-28T12:00:00Z"
}
```

## Features Explained

### WebSocket Hook (`useWebSocket`)
- Manages WebSocket connection lifecycle
- Handles automatic reconnection
- Provides methods for sending messages
- Maintains message and user lists

### Components
- **Login**: Username entry with validation
- **Chat**: Message display with auto-scroll
- **MessageInput**: Text input with send functionality
- **UserList**: Shows all connected users
- **App**: Main container that orchestrates all components

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## License

MIT License

## Acknowledgments

- Backend: [Real-TimeChatApp](https://github.com/fletchmor/Real-TimeChatApp)
- Built with React and Vite
