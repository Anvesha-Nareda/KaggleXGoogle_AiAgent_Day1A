🤖 Kaggle × Google | 5-Day AI Agents Intensive
DAY 1a – Building Your First AI Agent

This repository contains my recreated version of the Day 1a assignment from the official Kaggle × Google “5 Days of AI Agents” workshop.

I followed the official structure but and customized the notebook to properly understand:

How to initialize an AI Agent

How to configure the Gemini API

How the ADK (Agent Development Kit) works behind the scenes

How an agent receives a prompt and generates a response

How to launch and inspect the ADK Web UI

This version is recreated only for learning and practice, with cleaner prompts and small improvements to deepen my understanding of the core concepts.

✔️ ADK Components Used

To build the first agent, I worked with the essential ADK components including:

Agent — defines the agent’s core behavior

Runner — executes the agent and manages sessions

Gemini model — the LLM powering the agent’s responses

Tools (optional) — allow the agent to take external actions

ADK utilities — help with configuration and orchestration

These imports form the basic building blocks required to initialize, run, and inspect an AI agent inside the ADK environment.

📌 What This Notebook Covers
1. Environment Setup

Loading the Gemini API key using Kaggle Secrets

Importing the ADK components listed above

Understanding the role of each ADK module in the agent pipeline

2. Building the First Agent

Defining the agent’s name, description, and instructions

Selecting the appropriate Gemini model

Understanding the minimal structure required to create a functioning agent

3. Running the Agent

Sending a prompt to the agent

Observing how instructions shape the response

Understanding how tools can be invoked when needed

4. Using the ADK Web UI

How to start the local ADK Web UI from the notebook

Inspecting logs, sessions, tool calls, and agent steps

Understanding the full reasoning flow behind the agent’s responses

5. Key Concepts Learned

What makes an AI Agent different from a normal LLM prompt

How agents combine instructions + tools + memory + models

The importance of inspection and debugging using the ADK Web UI

The complete lifecycle: Build → Run → Inspect

🎯 My Takeaways

Day 1a helped me build the foundation for understanding agentic systems. I learned:

The anatomy of a simple agent

How to configure, run, and test the agent

How ADK gives visibility into the agent’s thought process

Why proper inspection is necessary before building more advanced systems

This sets the stage for learning multi-agent architectures, memory, and evaluation in the upcoming days.

📝 Reference

This notebook is inspired by the official
Kaggle × Google “5 Days of AI Agents” workshop.
All modifications were made purely for learning, clarity, and practice.