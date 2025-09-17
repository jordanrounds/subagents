---
description: Runs a complete Q&A workflow - generates a question, answers it, and verifies the answer
argument-hint: [optional topic hint for question generation]
---

# Q&A Workflow

I'll orchestrate a complete question-answer-verify workflow using three specialized agents.

## Workflow Steps:

### 1. Generate Question
I'll use the question-asker agent to generate a random question${ARGUMENTS ? ' about: ' + ARGUMENTS : ''}.

### 2. Answer Question
After receiving the question file path, I'll use the question-answer agent to read and answer it.

### 3. Verify Answer
Once I have both the question and answer file paths, I'll use the question-verify agent to verify the answer's correctness.

### 4. Display Results
Finally, I'll read the history summary file to show you the complete verification results.

Let me start this workflow now...