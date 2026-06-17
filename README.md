# Socratic Questioning & Core Question Crystallization Skill (ultimate-question)

This workspace contains a complete, reusable **Socratic Questioning and Core Question Crystallization Skill** for AI Agents. The primary goal is to train or instruct an AI Agent to act as a "Question Generator and Optimizer." Through progressive inquiry (L1-L10), the agent guides users who face decision dilemmas, mental friction, or self-exploration to peel back superficial layers and crystallize their deep, inescapable "Ultimate Core Question."

---

## 1. Core Philosophy

Traditional AI assistants strive to "provide answers" and "give advice." However, in complex decisions or psychological struggles, the user's primary obstacle is often that **"their initial question is vague, misdirected, or superficial"** (e.g., masking deep self-doubt under the query "how to write a resume").

This Skill reverses that dynamic:
*   **No Advice**: Forces the user to engage in self-exploration by refusing to offer quick, pre-packaged answers.
*   **Cognitive Push**: Progresses through an L1 (clarification) to L10 (crystallization) cognitive gradient to spiral the conversation upward.
*   **Initial Planning**: Automatically diagnoses the question's dimension (Life, Psychology, Health, Career) and plans the best initial entry point.

---

## 2. Directory Structure

This skill package consists of the following components:

```
ultimate-question/
├── README.md                      # English Guide (This File)
├── README.zh.md                   # Chinese Guide (中文说明文档)
├── SKILL.md                       # Core Skill Specification (Bilingual triggers & L1-L10 protocol)
├── plugin.json                    # Skill manifest for metadata and triggers configuration
├── examples/                      # Simulated Dialogue Examples (Few-shot Corpus)
│   ├── socratic_dialogue.md       # Example 1: Career Transition & Indie Hacking (English)
│   ├── socratic_dialogue.zh.md    # Example 1: Career Transition & Indie Hacking (Chinese)
│   └── socratic_session_record.md # Example 2: Actual Socratic Session Record (Chinese)
└── resources/                     # Resources & Prompts
    ├── prompt_templates.md        # System Prompts & JSON Schemas (Bilingual)
    ├── question_bank.md           # 10-dimension L1-L10 Seed Question Bank (English)
    └── question_bank.zh.md        # 10-dimension L1-L10 Seed Question Bank (Chinese)
```

---

## 3. Trigger & Activation Mechanisms

Once integrated, the gateway should automatically route to this Skill when the user's input matches any of the following triggers:

### Explicit Keywords
```json
["should I", "how to choose", "dilemma", "struggling", "stuck", "anxious", "anxiety", "socratic", "reflect", "clarify", "ask me questions", "help me think"]
```

### Implicit Intent Routing
*   **Decision Dilemma**: Facing a trade-off in career, lifestyle, or personal development where they are unable to choose.
*   **Mental Friction**: Experiencing anxiety, confusion, or a sense of meaninglessness, and seeking the psychological root cause.
*   **Self-Reflection**: Actively requesting self-examination, Socratic questioning, or values exploration.

---

## 4. Operational Guidelines (The 5 Red Lines)

Any agent loading this Skill must strictly adhere to the following rules during a dialogue:
1.  **Never Give Advice**: Do not suggest action plans or solutions. Re-frame all outputs as Socratic inquiries.
2.  **Prioritize Questions**: Every response must end with exactly 1 (at most 2) highly focused questions.
3.  **L1-L10 Cognitive Depth**: Follow the cognitive gradient from superficial facts (L1-L2) to challenging hidden assumptions (L5-L6) and final value crystallization (L9-L10).
4.  **Language Mirroring**: Detect the language of the user's input and reply using the **exact same language** (Chinese, English, Japanese, etc.) for all three parts of the response.
5.  **Avoid Redundancy**: Do not loop in shallow conversations. Push the cognitive level deeper once the user provides details.

---

## 5. Integrating this Skill into Your Agent

1.  **Configure System Prompts**: Open [prompt_templates.md](resources/prompt_templates.md), and copy the English System Prompt template into your Agent's system instructions.
2.  **Provide Few-shot Context**: Pass [examples/socratic_dialogue.md](examples/socratic_dialogue.md) as a conversation example to guide the agent in Socratic tone and mirroring.
3.  **JSON State Tracking**: Use the provided JSON schema to capture key state variables (`planned_dimension`, `discovered_assumptions`, `core_values`, `underlying_fears`) programmatically.
