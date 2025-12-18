# Classwork 4: Chatbot with Spring AI

## Activity: AI-Powered Chatbot using Spring AI & OpenAI

This project demonstrates integration with Large Language Models using Spring AI.

## Features
- Spring AI integration with OpenAI
- ChatClient for conversational AI
- Streaming responses
- RAG (Retrieval-Augmented Generation) support

## Prerequisites
- Java 17+
- OpenAI API Key

## Configuration
Set your OpenAI API key as an environment variable:
```bash
export OPENAI_API_KEY=your_api_key_here
```

Or in `application.properties`:
```properties
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.options.model=gpt-4o
```

## How to Run
```bash
cd chatbot-service
mvn spring-boot:run
```

## Endpoints
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/chat?query=...` | GET | Single response chat |
| `/stream?query=...` | GET | Streaming response |

## Example Usage
```bash
curl "http://localhost:8084/chat?query=Hello"
curl "http://localhost:8084/stream?query=Tell me a joke"
```

## Author
Youssef soukri - EMSI 2025
