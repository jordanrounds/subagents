# Subagents Q&A Workflow Demo

This is an exercise exploring sharing context via the file system between multiple subagents using Claude Code.

A demonstration of Claude Code's powerful subagent orchestration capabilities, implementing an automated Question-Answer-Verify workflow using specialized AI agents.

## 🎯 Overview

This repository showcases how Claude Code can orchestrate multiple specialized AI agents to accomplish complex, multi-step workflows. The system demonstrates a complete Q&A pipeline where:
- One agent generates thoughtful questions
- Another agent researches and answers them
- A third agent verifies the answer's correctness

## ✨ Key Features

- **Multi-Agent Orchestration**: Three specialized agents working in harmony
- **Automated Workflow**: Complete Q&A cycle with a single command
- **Quality Assurance**: Built-in verification system for answer validation
- **Persistent Memory**: All Q&A sessions stored for future reference
- **Flexible Architecture**: Each agent can be used independently or as part of the workflow

## 🏗️ Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ Question-Asker  │────▶│ Question-Answer  │────▶│ Question-Verify │
│   (Generator)   │     │   (Responder)    │     │   (Validator)   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
        │                        │                         │
        ▼                        ▼                         ▼
   question.txt            answer.txt              verification.txt
    (.memory/)             (.memory/)           (.memory/ & .history/)
```

## 🚀 Getting Started

### Prerequisites
- Claude Code (claude.ai/code)
- Access to the repository with `.claude/` configuration

### Quick Start

1. Open the repository in Claude Code
2. Run the complete Q&A workflow:
   ```
   /qa-workflow
   ```
   Or specify a topic:
   ```
   /qa-workflow quantum computing
   ```

## 📖 Usage

### Running the Complete Workflow

The `/qa-workflow` command orchestrates all three agents automatically:

1. **Generates** a random question (or about your specified topic)
2. **Answers** the question with comprehensive research
3. **Verifies** the answer's accuracy and completeness
4. **Displays** the verification summary

### Using Individual Agents

You can also invoke agents independently using Claude Code's Task tool:

```javascript
// Generate a question
Task(subagent_type: "question-asker", prompt: "Generate a question")

// Answer a specific question file
Task(subagent_type: "question-answer", prompt: "Answer the question in .memory/question_20250917_143022.txt")

// Verify an answer
Task(subagent_type: "question-verify", prompt: "Verify the answer in .memory/answer_20250917_143022.txt against .memory/question_20250917_143022.txt")
```

## 🤖 Agent Descriptions

### 1. Question-Asker (Yellow Badge)
- **Model**: Sonnet
- **Purpose**: Generates diverse, LLM-answerable questions
- **Output**: `question_[timestamp].txt` in `.memory/`
- **Capabilities**: Creates questions from various domains - science, history, philosophy, technology, arts, hypotheticals

### 2. Question-Answer (Green Badge)
- **Model**: Sonnet
- **Purpose**: Reads and comprehensively answers questions
- **Output**: `answer_[timestamp].txt` in `.memory/`
- **Capabilities**: Provides detailed, structured answers with context, examples, and clarifications

### 3. Question-Verify (Purple Badge)
- **Model**: Sonnet
- **Purpose**: Validates answer correctness and completeness
- **Output**:
  - `verification_[timestamp].txt` in `.memory/` (brief verdict)
  - `verify_summary_[timestamp].md` in `.history/` (detailed analysis)
- **Evaluation Criteria**:
  - Completeness
  - Accuracy
  - Relevance
  - Clarity
  - Technical correctness

## 📁 File Structure

```
subagents/
├── .claude/
│   ├── agents/           # Agent definition files
│   │   ├── question-asker.md
│   │   ├── question-answer.md
│   │   └── question-verify.md
│   ├── commands/         # Slash command definitions
│   │   └── qa-workflow.md
│   └── settings.local.json
├── .memory/             # Generated Q&A files
│   ├── question_*.txt
│   ├── answer_*.txt
│   └── verification_*.txt
├── .history/            # Detailed verification summaries
│   └── verify_summary_*.md
├── CLAUDE.md           # Claude Code guidance
└── README.md           # This file
```

## 🔄 How It Works

### Step-by-Step Workflow

1. **Question Generation**
   - Question-Asker agent generates a thoughtful question
   - Saves to `.memory/question_[timestamp].txt`

2. **Answer Generation**
   - Question-Answer agent reads the question file
   - Researches and formulates comprehensive answer
   - Saves to `.memory/answer_[timestamp].txt`

3. **Answer Verification**
   - Question-Verify agent reads both files
   - Evaluates answer against the original question
   - Determines VALID or INVALID with justification
   - Creates two outputs:
     - Brief verdict in `.memory/verification_[timestamp].txt`
     - Detailed analysis in `.history/verify_summary_[timestamp].md`

4. **Results Display**
   - System reads and displays the verification summary
   - Shows complete analysis with strengths and recommendations

## 📊 Example Output

### Generated Question
```
How did the Interstate Highway Act of 1956 reshape American society
beyond just transportation, and what were its unintended consequences
for urban communities and racial segregation?
```

### Verification Result
```
VALID

The answer comprehensively and accurately addresses all aspects of
the question about the Interstate Highway Act of 1956...
```

### Summary Includes
- Question and answer summaries
- Validity assessment with reasoning
- Detailed verification of:
  - Historical accuracy
  - Completeness of coverage
  - Specific examples provided
  - Analysis depth
- Recommendations for improvement (if any)

## 🛠️ Configuration

The system configuration is managed through:
- `.claude/agents/`: Individual agent behaviors and models
- `.claude/commands/`: Slash command workflows
- `.claude/settings.local.json`: Permission settings

Current permissions allow:
- WebFetch for docs.claude.com
- Bash mkdir commands without approval

## 💡 Use Cases

- **Educational Content**: Generate Q&A pairs for learning materials
- **Documentation Testing**: Verify technical documentation completeness
- **Knowledge Base Building**: Create verified Q&A datasets
- **Quality Assurance**: Validate AI-generated content accuracy
- **Research Assistance**: Generate and explore complex questions

## 🔮 Future Enhancements

Potential expansions could include:
- Additional specialized agents (fact-checker, citation-finder)
- Topic-specific question generation
- Multi-language support
- Integration with external knowledge bases
- Batch processing capabilities

## 📝 License

This is a demonstration repository for Claude Code's subagent capabilities.

