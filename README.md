# Comprehensive Guide: Prompt Engineering & Coding with Antigravity

## 1. Introduction to Prompt Engineering

**Prompt Engineering** is the systematic process of designing, refining, and optimizing the text inputs (prompts) sent to Large Language Models (LLMs) to achieve specific, high-quality, and predictable outputs. 

In the context of software development, prompt engineering is not just "talking to a chatbot." It is a new programming paradigm where natural language becomes the compiler. Instead of writing declarative or imperative code to tell a computer *how* to do something step-by-step, you describe the *desired state and constraints*, and the AI generates the implementation.

**Why Developers Must Master It:**
1. **Deterministic Outcomes from Probabilistic Models:** LLMs are inherently probabilistic. Good prompt engineering narrows the probability space, ensuring the AI outputs exactly the code architecture, style, and logic you need.
2. **Context Window Optimization:** Knowing how to effectively pack context into a prompt without confusing the model is a critical skill.
3. **Multiplier on Output:** A developer who knows how to prompt effectively can build features, refactor code, and write tests 10x faster than writing everything manually.

### The Cognitive Map of Prompt Engineering

```mermaid
mindmap
  root((Prompt<br/>Engineering))
    Components
      Context
      Instructions
      Constraints
      Examples
      Format Specification
    Techniques
      Zero-Shot
      Few-Shot
      Chain of Thought
      ReAct
    Agentic Concepts
      Tool Use
      Memory
      Planning
      Self-Reflection
    Evaluation
      Accuracy
      Style Consistency
      Performance Metrics
```

---

## 2. The Anatomy of a Perfect Prompt

A professional prompt is rarely a single sentence. It is a highly structured document. When working with AI for coding, your prompt should contain specific structural elements.

| Component | Description | Example |
| :--- | :--- | :--- |
| **Role / Persona** | Sets the AI's perspective and expertise level. | "Act as a Senior Staff Engineer specializing in React performance." |
| **Context** | The background information necessary to understand the problem. | "We are migrating from React Class components to Hooks in a legacy dashboard." |
| **Task / Instruction** | The specific action the AI needs to take. | "Convert `UserProfile.jsx` to a functional component." |
| **Constraints** | Strict rules the AI must follow. | "Do not use `useEffect` for data fetching; we use React Query. Do not alter CSS classes." |
| **Examples (Few-Shot)** | Demonstrations of the expected input/output. | "Input: `componentDidMount` -> Output: `useQuery({ queryKey: ... })`" |
| **Output Format** | How the result should be presented. | "Output only the code block. Do not include markdown explanations." |

### How an LLM Processes Your Prompt

```mermaid
flowchart TD
    A[Raw Prompt Text] --> B(Tokenization)
    B --> C{Attention Mechanism}
    C -->|Weights Role| D[Persona Adoption]
    C -->|Weights Context| E[Knowledge Retrieval]
    C -->|Weights Constraints| F[Boundary Setting]
    D & E & F --> G[Vector Space Representation]
    G --> H[Code Generation]
```

---

## 3. Core Prompt Engineering Principles

To continually get exceptional results from AI, internalize these core principles:

### A. High Signal-to-Noise Ratio (Clarity & Specificity)
AI models process every token. If you provide irrelevant information, the model's attention mechanism gets diluted. Be hyper-specific.
- **Weak:** "Fix the bug in the cart."
- **Strong:** "Fix the `NaN` rendering bug in `CartSummary.tsx` line 45. The `totalPrice` variable is receiving an undefined string from the API payload."

### B. The "Zero-Shot" vs "Few-Shot" Paradigm
- **Zero-Shot:** Asking the AI to perform a task without giving examples. Works well for common tasks (e.g., "Write a bubble sort function").
- **Few-Shot:** Providing 1-3 examples of the expected input and output. Essential for enforcing custom internal company styling or unique architectural patterns.

### C. Constraint Framing
Negative constraints ("Do not do X") can sometimes confuse earlier models, but modern models like the one powering Antigravity handle them well, provided they are explicit. Group constraints together in a list for maximum adherence.

---

## 4. Advanced Prompt Patterns for Developers

Move beyond simple Q&A by employing advanced cognitive architectures in your prompts.

### 1. Chain of Thought (CoT) Prompting
Instead of asking for the final code immediately, force the AI to explain its reasoning step-by-step. This drastically reduces logic errors.

**Prompt Snippet:**
> "Before writing the SQL query, explain step-by-step how you will join these four tables, handle the null values in the `billing` table, and optimize for indices. Only write the query after your explanation."

**CoT Visualization:**

```mermaid
sequenceDiagram
    participant User
    participant AI
    User->>AI: Complex Task + "Think step-by-step"
    note over AI: Step 1: Analyze constraints
    note over AI: Step 2: Formulate architecture
    note over AI: Step 3: Identify edge cases
    AI-->>User: Outputs Reasoning
    note over AI: Step 4: Write implementation
    AI-->>User: Outputs Final Code
```

### 2. Formatted Output (Structured Data)
Force the AI to respond in machine-readable formats like JSON or YAML if you need to parse the output programmatically.

**Prompt Snippet:**
> "Analyze `auth.ts` for security vulnerabilities. Return the output STRICTLY as a JSON array of objects with keys: `severity`, `line_number`, and `description`."

### 3. The ReAct (Reason + Act) Pattern
This is the foundational pattern for AI Agents. The model is prompted to think about what it needs to do, choose a tool, observe the result, and repeat. (Antigravity handles this automatically, but understanding it is key).

---

## 5. What Are AI Agents?

A standard LLM is a "brain in a jar"—it can only textually respond to you based on what you paste into the chat box.

**An AI Agent** is an LLM equipped with "hands and eyes" (Tools) and an internal loop that allows it to act autonomously until a goal is met.

**Key Differences:**
1. **Autonomy:** Agents determine the sequence of steps needed to solve a problem.
2. **Environment Interaction:** Agents can read your file system, execute terminal commands, and browse web pages.
3. **Memory & State:** Agents remember what they did earlier in the session and adjust their strategy if a tool fails (e.g., if a bash command returns an error, they read the error and try a different command).

### The Agentic State Machine

```mermaid
stateDiagram-v2
    [*] --> AnalyzeRequest
    AnalyzeRequest --> PlanExecution: Goal understood
    PlanExecution --> SelectTool: Plan created
    SelectTool --> ExecuteTool: Tool chosen
    ExecuteTool --> Observation: Tool returns data
    Observation --> EvaluateProgress
    EvaluateProgress --> SelectTool: More data/action needed
    EvaluateProgress --> FinalizeOutput: Goal achieved
    EvaluateProgress --> AnalyzeRequest: Plan failed, replan
    FinalizeOutput --> [*]
```

---

## 6. What is MCP (Model Context Protocol)?

The Model Context Protocol (MCP) is the open-source architecture that makes modern AI Agents safe, scalable, and standardized. It standardizes how AI models connect to data sources and tools.

**Why it matters:**  
Before MCP, giving an AI access to your computer required custom, often insecure integrations. MCP uses a client-server architecture. Your IDE runs an MCP Client, which connects securely to MCP Servers (like a Local File System server, a GitHub server, or a Database Server).

### The Power of Connecting Figma via MCP

One of the most powerful demonstrations of MCP is connecting an AI Agent to a design tool like **Figma**. Instead of a developer looking at a design and manually translating measurements to CSS, the AI agent reads the exact design nodes directly through the Figma MCP Server.

**How the Figma MCP workflow works:**
1. User provides a link to a Figma frame or file.
2. The Agent calls the Figma MCP Server with the file ID.
3. The Server returns a JSON tree of nodes detailing typography, hex colors, shadows, borders, and flexbox layouts.
4. The Agent automatically writes identical UI code (e.g., React/Tailwind) matching the Figma node tree flawlessly.

**Prompt Example for Figma MCP:**
> "I have configured the Figma MCP connection. Please read the frame at `https://www.figma.com/file/12345/App-Design?node-id=0-1`. Analyze the layout properties and extract the primary text colors, button border radiuses, and spacing. Then, implement the React component using Tailwind CSS that exactly matches these extracted values."

*This is transformational because it means design-to-code is handled natively inside your terminal without manually exporting code snippets.*

### MCP System Architecture

```mermaid
graph TD
    subgraph Client Environment
        IDE[IDE / Terminal]
        Agent[Antigravity Agent]
    end
    
    subgraph MCP Boundary
        Protocol[Model Context Protocol]
    end
    
    subgraph MCP Servers
        FS[File System Server<br/>read_file, write_file]
        Git[Git Server<br/>git_log, git_diff]
        DB[Database Server<br/>execute_sql]
        Browser[Browser Server<br/>read_url]
        Figma[Figma Server<br/>read_file_nodes]
    end

    IDE <--> Agent
    Agent <--> Protocol
    Protocol <--> FS
    Protocol <--> Git
    Protocol <--> DB
    Protocol <--> Browser
    Protocol <--> Figma
```

---

## 7. Introducing Antigravity

**Antigravity** is a cutting-edge agentic coding assistant developed by the Google DeepMind team. It is designed to act as an autonomous pair-programmer that lives inside your codebase.

**The Antigravity Philosophy:**
Antigravity doesn't just guess what your code looks like based on context snippets. It actively explores your project. If you ask it to fix a bug in a React component, it will naturally decide to open the component file, look at its CSS, check the global state file, and read the generic types before it attempts a fix.

---

## 8. Deep Dive: Antigravity Capabilities

Antigravity comes with a massive suite of built-in capabilities that constantly scale as MCP evolves. Its true power isn't just knowing the tools exist—it's how it sequences them to achieve goals like an autonomous entity.

### Built-in capabilities out-of-the-box (Unmodified):

| Capability Paradigm | Specific Tools Utilized | Practical Developer Use-Case |
| :--- | :--- | :--- |
| **Architectural Discovery** | `list_dir`, `find_by_name`, `view_file_outline` | "Map out all the React Context providers in this monolithic repository and list their dependencies." |
| **Deep Semantic Search** | `grep_search`, `view_code_item` | "Search the codebase for the regex `console\.log\(.*\)` and delete all matches from production components." |
| **Surgical Code Modification** | `replace_file_content`, `multi_replace_file_content` | "Update the `padding` variables in 14 different CSS files simultaneously. Specifically, change `p-4` to `p-6` but only inside UserCard components." |
| **Execution & Environment Control** | `run_command`, `send_command_input`, `command_status` | "Run `npm run jest --watchAll=false`. If a snapshot test fails, update the snapshot safely, re-run the tests, and report success." |
| **Web Interaction & E2E Testing** | `browser_subagent`, `read_url_content` | "Spin up a headless browser subagent, open `localhost:3000/login`, attempt to sign in with incorrect credentials, and verify the red error banner appears." |
| **Artifact Generation & Knowledge Linking (KI)** | Creation of Markdown documents (`.md` in `brain/`) | "Generate a comprehensive `walkthrough.md` documenting how we transitioned the billing architecture from Stripe Elements to Stripe Checkout." |

### Extending Antigravity Capabilities (Modifying via MCP)

The ceiling of what Antigravity can achieve is nearly boundless if the developer extends it properly. By plugging in new MCP servers to the host environment, Antigravity instantly learns "new skills."

**What Antigravity *can* do when augmented:**
- **Connecting to Postgres/MySQL MCP:** Antigravity can read your actual live schema directly. Prompt: *"Query the database structure for the `users` table and write a Prisma migration script adding an `is_banned` boolean."*
- **Connecting to Slack MCP:** Antigravity can check messages. Prompt: *"Check the DevOps slack channel for the latest deployment bug reports, analyze our recent Git commit, and propose a hotfix."*
- **Connecting to GitHub MCP:** Antigravity can interact with PRs natively. Prompt: *"Read the open Pull Request #412, analyze the reviewer comments about the memory leak, and push a commit fixing the issue."*
- **Custom Workflow Scripts (`.agents/workflows`):** Antigravity reads instructions from a specific local directory format. You can define exact company-specific steps (e.g., how to deploy to staging using an internal CI tool) simply by writing a markdown file for Antigravity to parse and execute natively.

---

## 9. Strategies for Prompting Antigravity

Because Antigravity is an agent, you must prompt it like a project manager speaking to a lead developer, rather than a student asking a search engine.

### Phase 1: Context & Analysis (The "Look Before You Leap" Prompt)
Never ask Antigravity to change code immediately. Always ask it to analyze first.
> **Prompt:** "I want to implement role-based access control (RBAC). Please analyze our current authentication setup in `src/middleware/auth.ts` and `src/models/User.ts`. Outline how you would implement RBAC without breaking existing sessions."

### Phase 2: Planning & Review (The "Implementation Plan" Prompt)
Force Antigravity to create an artifact (document) detailing its exact plan.
> **Prompt:** "Based on your analysis, create an `implementation_plan.md` artifact. Detail exactly which files you will modify, which new files you will create, and the sequence of steps. Wait for my approval before executing."

### Phase 3: Execution & Verification (The "Do and Prove" Prompt)
Once approved, give the green light and demand validation.
> **Prompt:** "The plan is approved. Please implement the changes. Once finished, run `npm run test:auth` to verify the middleware is working correctly. If tests fail, diagnose and fix them."

### Iterative Prompting Flowchart

```mermaid
flowchart TD
    Start([User Request]) --> P1[Analysis Prompt]
    P1 --> A1{Agent Analyzes Code}
    A1 --> P2[Planning Prompt]
    P2 --> A2(Agent creates implementation_plan.md)
    A2 --> UserReview{User Reviews Plan}
    UserReview -->|Rejects/Modifies| P2
    UserReview -->|Approves| P3[Execution Prompt]
    P3 --> A3(Agent edits files)
    A3 --> A4(Agent runs tests/builds)
    A4 --> Check{Tests Pass?}
    Check -->|No| Fix[Agent applies fixes]
    Fix --> A4
    Check -->|Yes| Finish([Task Complete])
```

---

## 10. The Standard Antigravity Workflow Breakdown

Understanding how Antigravity organizes its internal state helps you write prompts that align with its system. Antigravity fundamentally operates in three modes: **PLANNING**, **EXECUTION**, and **VERIFICATION**.

1. **PLANNING Mode:** 
   - *Goal:* Information gathering.
   - *Tools used:* `find_by_name`, `grep_search`, `view_file`, `view_file_outline`.
   - *Output:* `task.md` (checklist), `implementation_plan.md`.

2. **EXECUTION Mode:**
   - *Goal:* Modifying state.
   - *Tools used:* `write_to_file`, `replace_file_content`, `multi_replace_file_content`.
   - *Behavior:* Modifies code block-by-block, ensuring syntax is maintained.

3. **VERIFICATION Mode:**
   - *Goal:* Proof of success.
   - *Tools used:* `run_command`, `read_terminal`, `browser_subagent`.
   - *Output:* `walkthrough.md` (documenting what was achieved and tested).

---

## 11. Real-World Developer Prompt Scenarios

Here are comprehensive, highly-structured prompts designed specifically for an agentic workflow.

### Scenario A: Complex Refactoring
**Goal:** Decouple monolithic architecture.
> **Prompt:**
> "Task: Refactor the monolithic `OrderProcessor.ts` file.
> 
> Context: This file currently handles database validation, payment processing via Stripe API, and email notification emitting. It violates the Single Responsibility Principle.
> 
> Instructions:
> 1. Analyze `OrderProcessor.ts`.
> 2. Create a plan to extract the logic into three separate services: `ValidationService`, `PaymentService`, and `NotificationService` inside the `src/services/` directory.
> 3. Ensure the original `OrderProcessor` acts only as an orchestrator calling these services.
> 4. Do not change the public API of `OrderProcessor` so we don't break existing routes.
> 5. Create `implementation_plan.md` for my review."

### Scenario B: Tracing a Cryptic Bug
**Goal:** Find an elusive memory leak or logic error.
> **Prompt:**
> "Task: Debug the memory leak occurring in the data ingestion pipeline.
> 
> Context: When processing CSV files larger than 50MB in `Worker.js`, the Node OS runs out of heap memory.
> 
> Instructions:
> 1. Start by viewing the `processFile` generator function in `src/workers/DataWorker.ts`.
> 2. Look for places where we might be holding arrays in memory instead of streaming chunks.
> 3. Use `grep_search` to find how we are configuring the `csv-parser` library across the project.
> 4. Propose a fix that utilizes Node.js streams `pipe()` correctly to keep memory footprint flat. Explain your proposed fix in a short message before writing code."

### Scenario C: UI/UX Feature Implementation
**Goal:** Build a frontend feature from descriptive requirements.
> **Prompt:**
> "Task: Build a multi-step Checkout Modal in React.
> 
> Instructions:
> 1. Create a `CheckoutModal` component that has 3 steps: 'Shipping', 'Payment', 'Review'.
> 2. Maintain state using a local `useReducer` to track the current step and form data.
> 3. Use our existing `Button` and `Input` components from `src/components/ui/`.
> 4. Styling constraints: Use Tailwind CSS. Modal must be horizontally centered, possess a backdrop blur, and have a slide-up animation.
> 5. Create a mock visualization of the state machine using a markdown table in your initial response before you start coding the files."

---

## 12. Advanced Prompt Formulations

For power users, standard prompting isn't enough. Employ these meta-cognitive prompts to push Antigravity to its limits.

### A. The "Self-Correction" Prompt hook
Appended to the end of a complex request:
> *"After writing the code, immediately run an internal self-review. Check if you accidentally introduced circular dependencies, if error handling is comprehensive, and if types are strictly aligned. If you find issues, fix them autonomously before reporting back."*

### B. The "Context-Buster" Pattern
When working in massive codebases (100k+ lines), you must restrict the agent to avoid context overload.
> *"Restrict your analysis strictly to the `src/payments` directory. Ignore `src/legacy` and `src/frontend` entirely, even if imports point there. Assume frontend typings are handled separately."*

### C. The "Test-Driven Agent" Pattern
> *"We need a utility to parse JWT tokens without verifying them. First, write a robust jest test file `jwt-parser.test.ts` with 5 test cases (valid token, expired token, malformed string, null input, empty object). Run the tests (they should fail). Then, implement the actual `jwt-parser.ts` to make them pass."*

---

## 13. Common Anti-Patterns & Mistakes

Avoid these habits. They break the agentic workflow and lead to hallucinations.

| Anti-Pattern | Why it fails | How to fix it |
| :--- | :--- | :--- |
| **"Make it work."** | Vague. The agent has to guess what "working" means. | Define the exact expected behavior and error states. |
| **Silent Context Assumption** | Assuming the AI knows your internal DB schema without telling it to read the schema file. | Explicitly command: "Read `schema.prisma` first." |
| **The Megalithic Command** | "Rewrite the backend in Go, migrate the DB, and deploy." Agent gets lost midway. | Break into Atomic Tasks via the `task_boundary` concept. |
| **Blind Trust** | Not reviewing the `implementation_plan.md` and letting the agent edit 40 files instantly. | Mandate user checkpoints. "Wait for my approval." |

---

## 14. Best Practices Checklist for Antigravity

Before pressing "Enter" on a major Antigravity prompt, check against this list:

- [ ] **Is the end goal explicitly defined?**
- [ ] **Are the exact target files/directories mentioned?**
- [ ] **Are negative constraints set?** (e.g., "Don't use `Any` in TypeScript")
- [ ] **Is the agent instructed to analyze first?**
- [ ] **Is a step-by-step plan requested?**
- [ ] **Is testing/verification part of the instruction?**

---

## 15. Conclusion & The Future of Development

Prompt Engineering with agents like Antigravity is shifting the role of the Software Engineer from a "Syntax Typist" to an "Architectural Director." 

By mastering how to instruct, constrain, and guide autonomous systems, you leverage the entire breadth of human computing knowledge, applying it specifically and flawlessly to your unique, proprietary codebase. The quality of the software you produce is no longer limited by your typing speed, but entirely by the clarity of your thought and the absolute precision of your prompts.

---

## 16. Useful Resources & Links

To continue mastering prompt engineering and building with AI agents, explore these foundational resources and research papers:

### 📚 Official Documentation & Learning
- **[Model Context Protocol (MCP)](https://modelcontextprotocol.io)**  
  The open standard for connecting AI agents to developer tools and data sources.
- **[LearnPrompting.org](https://learnprompting.org/)**  
  A comprehensive, open-source guide mapping out basic to advanced prompting techniques and research.
- **[Anthropic Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)**  
  An interactive repository containing best practices specifically tailored for Claude and advanced reasoning models.
- **[OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)**  
  OpenAI's official documentation on structuring input for maximum logic accuracy.

### 🔬 Foundational Research Papers
- **[Chain-of-Thought Prompting Elicits Reasoning in Large Language Models (Wei et al. 2022)](https://arxiv.org/abs/2201.11903)**  
  The original paper that proved asking models to "think step-by-step" vastly improves logic and code output.
- **[ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al. 2022)](https://arxiv.org/abs/2210.03629)**  
  The defining academic paper that birthed the "Agent" paradigm by combining reasoning execution with tool interaction.
- **[Reflexion: Language Agents with Verbal Reinforcement Learning (Shinn et al. 2023)](https://arxiv.org/abs/2303.11366)**  
  Research on setting up agents to self-correct and detect their own errors in code blocks before finalizing output.

### 🛠 Tools 
- **[LangChain](https://www.langchain.com/)** - Framework for developing applications powered by language models (often used to build custom agent tools).
- **[LlamaIndex](https://www.llamaindex.ai/)** - Framework for connecting LLMs with external data natively and seamlessly.
