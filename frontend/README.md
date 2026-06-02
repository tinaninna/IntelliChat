# GPT Clone - AI Chat Application

A full-stack web application that integrates with Google's Gemini AI to provide an interactive chat experience. The application consists of a React/Vite frontend and a Node.js/Express backend with MySQL database.

## Project Description

This GPT clone application allows users to:

- Send questions to an AI chatbot powered by Google's Gemini API
- Store conversation history in a MySQL database
- View recent conversations
- Track token usage for each API call

The application provides a clean, modern interface for interacting with AI and maintains context-aware conversations based on recent message history.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher)
- **npm** (Node Package Manager)
- **MySQL** (v8.0 or higher)
- **Git**

## Installation

### Backend Setup

1. **Navigate to the backend directory:**

   ```bash
   cd backend
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Create a `.env` file in the backend directory with the following variables:**

   ```env
   # Server Configuration
   PORT=3888

   # Database Configuration
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your_mysql_password
   DB_DATABASE=gpt_clone

   # API Configuration
   GEMINI_API_KEY=your_google_gemini_api_key
   GEMINI_MODEL=gemini-2.0-flash-lite
   ```

4. **Set up the MySQL database:**
   - Create a new database called `gpt_clone`
   - Run the schema file:

   ```bash
   mysql -u root -p gpt_clone < db/schema.sql
   ```

5. **Start the backend server:**
   ```bash
   npm start
   ```
   The server will run on `http://localhost:3888`

### Frontend Setup

1. **Navigate to the frontend directory:**

   ```bash
   cd frontend
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173`

## API Documentation

### Base URL

```
http://localhost:3888/api
```

### Endpoints

#### 1. Create a New Conversation

**Endpoint:** `POST /chat/conversations`

**Description:** Sends a question to the Gemini AI and stores the conversation in the database.

**Request Body:**

```json
{
  "question": "What is artificial intelligence?"
}
```

**Response (Success - 201):**

```json
{
  "success": true,
  "message": "Conversation created successfully",
  "data": {
    "userConversation": {
      "id": 1,
      "role": "user",
      "content": "What is artificial intelligence?",
      "tokenCount": 0,
      "createdAt": "2024-01-15T10:30:00.000Z"
    },
    "assistantConversation": {
      "id": 2,
      "role": "assistant",
      "content": "Artificial intelligence (AI) is the simulation...",
      "tokenCount": 256,
      "createdAt": "2024-01-15T10:30:05.000Z"
    }
  }
}
```

**Response (Error - 400):**

```json
{
  "success": false,
  "message": "Question is required"
}
```

#### 2. Get Recent Conversations

**Endpoint:** `GET /chat/conversations`

**Description:** Retrieves the last 100 conversations from the database in chronological order.

**Response (Success - 200):**

```json
{
  "success": true,
  "message": "Conversations fetched successfully",
  "data": [
    {
      "id": 1,
      "role": "user",
      "content": "Hello, how are you?",
      "created_at": "2024-01-15T10:20:00.000Z"
    },
    {
      "id": 2,
      "role": "assistant",
      "content": "I'm doing well, thank you for asking!",
      "created_at": "2024-01-15T10:20:05.000Z"
    }
  ]
}
```

## API Keys & Configuration

### How Many API Keys Do You Need?

You need **only 1 API key**, which is the **Google Gemini API Key**. This is the only external service API key required. Additionally, you'll need MySQL credentials, but these are database credentials, not API keys.

### How to Get Your Google Gemini API Key

1. **Visit Google AI Studio:**
   - Go to [Google AI Studio](https://aistudio.google.com/app/apikey)

2. **Sign in with your Google Account:**
   - If you don't have one, create a free Google account

3. **Create a new API key:**
   - Click "Create API Key" button
   - Choose "Create API key in new project" or select an existing project
   - The API key will be generated automatically

4. **Copy the API Key:**
   - Copy the generated API key
   - Never share or commit this key to version control
   - Add it to your `.env` file as `GEMINI_API_KEY`

5. **Check Your API Keys:**
   - You can manage all your API keys in the [Google Cloud Console](https://console.cloud.google.com/)
   - Go to "Credentials" to view all your keys
   - Each Google account typically has multiple API keys (one per project)

### Environment Variables Summary

**Backend `.env` file requires:**

- `GEMINI_API_KEY` - Your Google Gemini API key (the only required external API)
- `DB_HOST` - MySQL server hostname (default: localhost)
- `DB_USER` - MySQL username
- `DB_PASSWORD` - MySQL password
- `DB_DATABASE` - Database name (default: gpt_clone)
- `GEMINI_MODEL` - Gemini model to use (default: gemini-2.0-flash-lite)

## Usage Examples

### Using cURL

**Send a question:**

```bash
curl -X POST http://localhost:3888/api/chat/conversations \
  -H "Content-Type: application/json" \
  -d '{"question": "What is machine learning?"}'
```

**Get conversations:**

```bash
curl http://localhost:3888/api/chat/conversations
```

### Using JavaScript/Fetch API

**Send a question:**

```javascript
const response = await fetch("http://localhost:3888/api/chat/conversations", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    question: "What is machine learning?",
  }),
});

const data = await response.json();
console.log(data);
```

**Get conversations:**

```javascript
const response = await fetch("http://localhost:3888/api/chat/conversations");
const data = await response.json();
console.log(data);
```

### Using Axios (in React)

```javascript
import axios from "axios";

const API_BASE_URL = "http://localhost:3888/api";

// Send a question
async function askQuestion(question) {
  try {
    const response = await axios.post(`${API_BASE_URL}/chat/conversations`, {
      question,
    });
    return response.data;
  } catch (error) {
    console.error("Error:", error.response?.data || error.message);
  }
}

// Get conversations
async function getConversations() {
  try {
    const response = await axios.get(`${API_BASE_URL}/chat/conversations`);
    return response.data;
  } catch (error) {
    console.error("Error:", error.response?.data || error.message);
  }
}
```

## Project Structure

```
gpt-clone/
├── backend/
│   ├── db/
│   │   ├── db.config.js          # MySQL connection configuration
│   │   └── schema.sql            # Database schema
│   ├── src/
│   │   ├── api/
│   │   │   ├── main.routes.js    # Main API router
│   │   │   └── chat/
│   │   │       ├── chat.routes.js
│   │   │       ├── controller/   # Request handlers
│   │   │       └── service/      # Business logic & AI integration
│   │   ├── middleware/
│   │   │   └── error-handler.js
│   │   └── utils/
│   ├── index.js                  # Server entry point
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ChatHeader/
│   │   │   ├── ChatInput/
│   │   │   ├── ChatMessage/
│   │   │   ├── MessageList/
│   │   │   └── Sidebar/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   └── package.json
```

## Troubleshooting

### "Cannot find module '@google/genai'"

- Ensure you've run `npm install` in the backend directory
- Delete `node_modules` and `package-lock.json`, then run `npm install` again

### Database connection error

- Verify MySQL is running
- Check your database credentials in `.env`
- Ensure the database `gpt_clone` exists

### Invalid API Key error

- Double-check your `GEMINI_API_KEY` in the `.env` file
- Ensure the API key is still active in [Google Cloud Console](https://console.cloud.google.com/)

## License

This project is open source and available for educational purposes.
