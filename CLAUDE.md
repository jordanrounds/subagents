# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a subagents demonstration repository that showcases Claude Code's ability to orchestrate multiple specialized AI agents for complex workflows. The repository implements a Question-Answer-Verify (Q&A) workflow system using three distinct subagents.

## Architecture

### Agent System
The repository uses Claude Code's subagent architecture with three specialized agents located in `.claude/agents/`:

1. **question-asker** (yellow, sonnet model): Generates random LLM-answerable questions
   - Creates question files in `.memory/` directory
   - Uses format: `question_[timestamp].txt`

2. **question-answer** (green, sonnet model): Reads questions from files and generates comprehensive answers
   - Processes question files and saves answers to `.memory/`
   - Uses format: `answer_[timestamp].txt`

3. **question-verify** (purple, sonnet model): Validates answers against their original questions
   - Creates verification results in `.memory/verification_[timestamp].txt`
   - Generates detailed summaries in `.history/verify_summary_[timestamp].md`

### Directory Structure
- `.claude/agents/`: Agent definition files
- `.claude/commands/`: Custom slash commands
- `.memory/`: Storage for questions, answers, and verification results
- `.history/`: Detailed verification summaries

## Commands

### Slash Commands
- **`/qa-workflow [optional topic]`**: Orchestrates the complete Q&A workflow
  1. Generates a question (optionally about specified topic)
  2. Answers the generated question
  3. Verifies the answer's correctness
  4. Displays complete verification results

## Development Workflow

### Running the Q&A Workflow
To execute a complete Q&A cycle, use the `/qa-workflow` slash command or manually orchestrate agents using the Task tool with appropriate subagent_type values.

### Working with Individual Agents
Each agent can be invoked independently via the Task tool:
- Use `subagent_type: "question-asker"` to generate questions
- Use `subagent_type: "question-answer"` with a question file path to generate answers
- Use `subagent_type: "question-verify"` with both question and answer file paths to verify correctness

## File Naming Conventions
All generated files use timestamp format `YYYYMMDD_HHMMSS`:
- Questions: `question_20250917_143022.txt`
- Answers: `answer_20250917_143022.txt`
- Verifications: `verification_20250917_143022.txt`
- Summaries: `verify_summary_20250917_143022.md`

## Permissions
The repository's `.claude/settings.local.json` allows:
- WebFetch for docs.claude.com domain
- Bash mkdir commands without approval