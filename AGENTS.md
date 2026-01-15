# Ralph Agent Instructions

## Overview

Ralph is an autonomous AI agent loop that runs Amp repeatedly until all PRD items are complete. Each iteration is a fresh Amp instance with clean context.

## Commands

```bash
# Run the flowchart dev server
cd flowchart && npm run dev

# Build the flowchart
cd flowchart && npm run build

# Run Ralph (from your project that has prd.json)
./ralph.sh [max_iterations]
```

## Key Files

- `ralph.sh` - The bash loop that spawns fresh Amp instances
- `prompt.md` - Instructions given to each Amp instance
- `prd.json.example` - Example PRD format (simple task priority system)
- `examples/prd-ocma.json` - Complex example PRD for Omni-Channel Marketing Automator
- `flowchart/` - Interactive React Flow diagram explaining how Ralph works

## Flowchart

The `flowchart/` directory contains an interactive visualization built with React Flow. It's designed for presentations - click through to reveal each step with animations.

To run locally:
```bash
cd flowchart
npm install
npm run dev
```

## Examples

### OCMA (Omni-Channel Marketing Automator)

See `examples/prd-ocma.json` for a comprehensive example demonstrating Ralph's ability to build complex, multi-integration systems.

**Tech Stack:**
- Node.js/TypeScript backend
- Twilio (SMS/Voice), Gmail API integrations
- OpenAI/Anthropic for AI research agent with RAG
- ChromaDB vector database for knowledge base
- Playwright for social media automation (Facebook, LinkedIn, TikTok)

**Features:**
- Automated lead outreach via Email, SMS, Voice
- Social platform monitoring with AI-powered auto-replies
- Campaign management and execution
- 28 user stories, each right-sized for single iteration

This PRD demonstrates how to structure a complex project with multiple external integrations, AI capabilities, and browser automation into manageable, testable increments.

## Patterns

- Each iteration spawns a fresh Amp instance with clean context
- Memory persists via git history, `progress.txt`, and `prd.json`
- Stories should be small enough to complete in one context window
- Always update AGENTS.md with discovered patterns for future iterations
- For complex multi-integration projects, group stories by infrastructure → integrations → features → testing
