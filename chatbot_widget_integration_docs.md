# Chatbot Widget Integration Guide

## 1. Overview

This system allows a chatbot to be embedded into **any website** using a
small JavaScript widget.

The architecture contains three main components:

    Chatbot System
    │
    ├── Backend API
    │     Handles chatbot logic and LLM communication
    │
    ├── Chat Frontend
    │     Chat UI (runs inside an iframe)
    │
    └── Widget Loader
          Script embedded into external websites

Overall flow:

    Website
     │
     ▼
    Load widget.js
     │
     ▼
    Render chat button
     │
    User click
     ▼
    Create iframe
     │
     ▼
    Chat Frontend
     │
     ▼
    Backend API
     │
     ▼
    Chatbot Logic / LLM

------------------------------------------------------------------------

# 2. System Components

## 2.1 Backend API

The backend handles chatbot requests and responses.

Example endpoint:

    POST /chat

Request:

``` json
{
  "message": "hello"
}
```

Response:

``` json
{
  "answer": "Bot: bạn vừa nói 'hello'"
}
```

Typical responsibilities:

-   Process user messages
-   Connect to LLM services
-   Manage conversation state
-   Return chatbot responses

Example backend frameworks:

-   FastAPI
-   Node.js (Express)
-   Django
-   NestJS

------------------------------------------------------------------------

## 2.2 Chat Frontend

The chat frontend is a standalone web application deployed on its own
domain.

Example:

    https://chat.example.com

Responsibilities:

1.  Display chat interface
2.  Accept user messages
3.  Send requests to backend API
4.  Render chatbot responses

This frontend is loaded inside an **iframe**.

------------------------------------------------------------------------

## 2.3 Widget Loader

The widget loader is the script embedded into external websites.

Example:

``` html
<script src="https://cdn.example.com/widget.js"></script>
```

Responsibilities:

-   Render chat button
-   Handle open / close events
-   Create iframe dynamically
-   Load chatbot UI

------------------------------------------------------------------------

# 3. Embedding Chatbot Into a Website

To integrate the chatbot into a website:

``` html
<script src="https://cdn.example.com/widget.js"></script>
```

Once loaded:

1.  A chat button appears on the bottom-right corner.
2.  When the user clicks the button.
3.  The widget creates an iframe containing the chatbot UI.

Example iframe:

``` html
<iframe
  src="https://chat.example.com"
  width="350"
  height="500"
></iframe>
```

------------------------------------------------------------------------

# 4. Detailed Runtime Flow

### Step 1 --- Website loads widget

    Website
     │
    Load widget.js

### Step 2 --- Widget renders chat button

    💬

### Step 3 --- User opens chat

    User click
     │
     ▼
    Widget creates iframe

### Step 4 --- Chat UI loads

    https://chat.example.com

### Step 5 --- Chat communication

    User message
     │
     ▼
    Chat Frontend
     │
     ▼
    POST /chat
     │
     ▼
    Backend API
     │
     ▼
    Chatbot response

------------------------------------------------------------------------

# 5. System Architecture

                   CDN
                    │
                    ▼
                widget.js
                    │
                    ▼
    Website ─── create iframe
                    │
                    ▼
            chat.example.com
                    │
                    ▼
            api.example.com
                    │
                    ▼
                 Chatbot

------------------------------------------------------------------------

# 6. Why Use iframe

The chatbot runs inside an iframe to:

### 1. Prevent CSS conflicts

Website styles will not affect the chatbot UI.

### 2. Prevent JavaScript conflicts

The chatbot can use its own framework such as:

-   React
-   Vue
-   Angular

### 3. Improve security

The iframe isolates chatbot execution from the host website.

------------------------------------------------------------------------

# 7. Production Deployment

Typical production domains:

    api.example.com     → chatbot backend
    chat.example.com    → chatbot frontend
    cdn.example.com     → widget.js

Client websites only need:

``` html
<script src="https://cdn.example.com/widget.js"></script>
```

The chatbot will automatically appear.

------------------------------------------------------------------------

# 8. Future Improvements

Possible system extensions:

-   Multi-tenant chatbot (multiple bots for different websites)
-   Conversation history storage
-   Streaming responses from LLM
-   Domain-based configuration
-   Chat analytics
-   User identification

------------------------------------------------------------------------

# End of Documentation
