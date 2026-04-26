# AI Agent with Tool Calling (Streamlit + Groq)

## Overview

This project implements a simple **AI agent system** using:

* A language model via the Groq API
* Tool-calling (functions like web search, weather, memory)
* A Streamlit UI for interaction
* File-based memory storage

The agent can:

* Answer user questions
* Call external tools when needed
* Store and recall past conversations

---

## Project Structure

* `vault/` → Stores memory and conversations
* `vault/conversations/` → Chat history files
* `vault/user/preferences.md` → User preferences
* Main script → Runs the agent + UI

---

## Key Components

### 1. Tool Functions

#### 1.1 Weather Tool

```python
def check_weather(city):
```

* Calls Weather API
* Returns current temperature and condition
* Handles errors safely

**Purpose:**
Provides real-time weather information.

---

#### 1.2 Web Search Tool

```python
def web_search(query):
```

* Uses DuckDuckGo (`DDGS`)
* Fetches top 3 results
* Returns titles and summaries

**Purpose:**
Handles queries requiring **latest or unknown information**.

---

#### 1.3 Memory Functions

##### Read Memory

```python
def read_memory():
```

* Reads:

  * User preferences
  * Last 3 conversations
* Combines into context

##### Update Preferences

```python
def update_preferences(content):
```

* Appends user data to preferences file

**Purpose:**
Provides **persistent memory** for personalization.

---

## 2. Context Management

```python
def get_context():
```

* Loads:

  * Preferences
  * Recent conversations
* Returns combined context

**Why important?**
Gives the AI **memory of past interactions**, improving responses.

---

## 3. Tool Registration

```python
tools = [...]
```

Defines available tools for the model:

* `web_search`
* `update_preferences`
* `read_memory`
* `check_weather`

Each tool includes:

* Name
* Description
* Parameters schema

**Purpose:**
Allows the AI model to decide **when to call a function instead of replying directly**.

---

## 4. Core Agent Loop

```python
def ask(user_input):
```

### Step-by-step flow:

1. Initialize messages:

   * System prompt
   * User input

2. Loop up to 5 steps:

   * Send request to model
   * Check if tool is requested

3. If tool is called:

   * Extract:

     * Function name
     * Arguments
   * Execute tool
   * Append result to messages
   * Continue loop

4. If no tool call:

   * Return final AI response

**Key Idea:**
This creates a **reasoning loop**, enabling:

* Multi-step thinking
* Tool usage
* Improved answers

---

## 5. Conversation Storage

```python
def save(user, ai):
```

* Saves chat as `.md` file
* Uses timestamp filename
* Stores:

  * User input
  * AI response

**Purpose:**
Maintains chat history for future context.

---

## 6. Streamlit Interface

### UI Setup

```python
st.set_page_config(...)
```

* Title: "AI Agent"
* Gradient background styling

---

### Chat State

```python
st.session_state.messages
```

* Stores conversation in session
* Displays past messages

---

### Sidebar Features

* **Clear Chat** → resets conversation
* **Show Memory** → displays stored memory

---

### Chat Interaction

```python
user_input = st.chat_input(...)
```

Flow:

1. User types message
2. Message added to session
3. `ask()` generates response
4. Response displayed
5. Conversation saved

---

## 7. Model Integration

```python
client.chat.completions.create(
    model="openai/gpt-oss-120b",
```

* Uses Groq API
* Supports tool calling

**Important Behavior:**

* Model decides:

  * Answer directly OR
  * Call a tool

---

## 8. Key Features Summary

### ✔ Tool Calling

* AI can execute functions dynamically

### ✔ Memory System

* Stores preferences + recent chats

### ✔ Multi-step Reasoning

* Loop allows iterative thinking

### ✔ Persistent Storage

* Conversations saved as `.md`

### ✔ Interactive UI

* Built with Streamlit

---

## 9. How Everything Works Together

1. User sends message
2. AI processes request
3. If needed → calls tool
4. Tool returns result
5. AI continues reasoning
6. Final answer shown
7. Conversation saved



It demonstrates how to build a **real-world assistant system** with extensibility.
