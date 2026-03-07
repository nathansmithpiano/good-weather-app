# AI Experiments Backlog

Concepts to explore using the weather app as a sandbox. Not prioritized, not planned — just a list of things that are interesting and worth trying when curiosity strikes. Updated as we learn more.

## MCP Server
- Expose weather data as tools that any MCP-compatible AI assistant can call
- "What's the wind on Quandary Peak Saturday?" → assistant calls your NWS endpoint via MCP
- Anthropic is actively hiring for MCP server development (Forward Deployed Engineer roles)

## MCP Apps
- First official MCP extension (January 2026) — servers can return interactive HTML UIs inside chat
- Weather comparison dashboard rendered inside an AI conversation, not just text
- New frontend paradigm: AI-native UIs — interesting intersection with React learning
- Spec: HTML/CSS rendered in a sandboxed iframe within the chat client

## Tool Use / Function Calling
- The fundamental building block of agentic AI — both Google and Anthropic treat this as table stakes
- Weather API as a callable tool with schema definition, execution loop, error handling
- Gemini's Interactions API and multimodal function calling (tools can return images)

## Agentic Workflows
- Multi-step task planning: "Find me the best hike this weekend" decomposes into multiple tool calls with decision logic
- Frameworks to explore: LangGraph (stateful orchestration), PydanticAI (typed tools), smolagents (minimal)
- The patterns matter more than the frameworks — frameworks will churn

## RAG with Structured Data
- Most RAG tutorials use documents — we'd do RAG over structured weather data + unstructured trip reports
- pgvector for embeddings, already planned in the database

## Multi-Agent Systems
- Separate agents for weather analysis, route planning, risk assessment that collaborate
- CrewAI, AutoGen as reference frameworks
- Overkill for this app, but fascinating to experiment with

## Memory and Personalization
- Agent that remembers past hikes, preferences, fitness level
- Persistent memory architectures vs. stateless processing

## Multimodal
- Feed a summit photo to a vision model, get conditions analysis
- Google's direction: models that reason across text, images, audio, video natively

## Project Knowledge Base
- Index devlog, ADRs, comparisons via RAG
- Query your own project: "Why did we choose Kafka for the Go stack?"

## Evaluation and Testing for AI
- How do you test that an agent gives good recommendations?
- Unsolved problem in the industry — building even a simple evaluation framework is a differentiator
