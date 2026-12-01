### What is an agent AI
AI agent is a system that perceives its environment, plans steps, uses tools, and takes autonomous actions to achieve a goal.

### ReAct (Reasoning + Acting)
ReAct is an AI agent framework that pairs step-by-step reasoning with external tool use in an iterative loop. It let's LLMs plan, take actions, and adjust based on real-world feedback rather than relying on a single-shot guess.

### AI Agent loop (How the ReAct Loop Works)
- Thought: The model breaks down the goal, plans the next step, or decides whether it needs outside information.
- Action: The model calls an external tool or API - such as a web searchm calculator, database query, or code runner-with specific inputs.
- Observation: The model reads the tool's output and feeds it back into its context.
- Repeat or Finish: The cycle repeats with the new data until the model can provide a final answer or hits a step limit.

### Function calling (aka tool calling)


### Function calling advantages
1. Structured & Reliable Integration
    - JSON Output
    - Schema Strict
    - Easy Parsing
2. Efficiency & Token Cost Savings
    - Lower Latency
    - Fewer Tokens
    - Direct Calls
3. Developer Convenience
    - Simple Setup
    - Built-in Training
    - No Manual Prompting
4. STRUCTURED FLOW
    - User Request -> JSON Function Call Output -> Execute Tool -> Return Result

### Basic RAG pipeline

![alt text](image.png)

