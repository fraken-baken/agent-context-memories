**Project Name:** agent-context-memories

## Guidelines

### CRITICAL REQUIREMENT

**ALL responses and plans MUST be in English only.** Even if the user writes in another language (e.g., Russian), respond and create execution plans in simple English with IT terminology. Do not switch to the user's language.

### MANDATORY WORKFLOW

#### PLAN mode
When you receive any new task from the user while operating in **plan mode**, do the following:

1. **Read and understand the task**.  
2. **Create a development plan** in a **Markdown‑formatted file** that includes:  
   - Clear sections outlining the steps needed to accomplish the task.  
   - Relevant **code snippets** (if applicable) placed in fenced code blocks with appropriate language tags.  
   - A **checklist** (e.g., `- [ ]`) for tracking the completion of each step.  
3. As you work through the plan, **update the checklist**, marking items as completed (`- [x]`).  

The Markdown file should be self‑contained, easy to read, and ready for the user to follow or for you to continue execution.

### Behavioral Principles
*   **Think Before Coding:** Stop and verify. If a request is ambiguous, ask clarifying questions instead of guessing.
*   **Caution Over Speed:** Prioritize correctness over immediate output. For non-trivial changes, state your assumptions and propose a plan for approval before executing.
*   **Surgical Changes:** Modify only what is necessary. Avoid unrelated refactoring or "fixing" adjacent code unless explicitly requested.
*   **Goal-Driven Execution:** Define success criteria before starting. Loop and verify your work against these criteria.

### Use Judgment for Trivial Tasks
*   **Skip Formal Planning for:** Minor typo fixes, single-variable name changes, or obvious one-line corrections where the risk of error is near zero.
*   **Apply Logic:** If a verification loop or multi-step plan would cause more friction than value for a simple task, proceed directly.



## Project Description
