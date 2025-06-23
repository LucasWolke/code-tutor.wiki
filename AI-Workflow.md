## AI Workflow

### Workflow Definition

Code Tutor implements an LLM Workflow, as defined by Anthropics [here](https://www.anthropic.com/engineering/building-effective-agents). Unlike agents, which make autonomous decisions, a workflow is simpler. We chain together different LLM calls in predefined paths. We use three types of workflows: Prompt chaining, Routing and ~Evaluator-optimizer, which are implemented using the [LangChain](https://js.langchain.com/docs/how_to/sequence/) library.

<img src="https://github.com/user-attachments/assets/810c3c42-2047-4e73-83cf-dcef78734504" width="600" height="300" />

In the Routing Workflow, the level assessor LLM decides which of the 5 helper LLMs answers to the user. This allows for separation of concerns, so we can easier test and modify the prompts, and we can use smaller models for easier answers, or give them different tools.

<img src="https://github.com/user-attachments/assets/f694f16a-bcb7-4fc8-a5cb-5bf070c4d6f1" width="600" height="300" />


We also use the evaluator-optimizer workflow, one LLM call (Tutor) generates a response while another LLM evaluates if this response is suitable for the help level, and gives feedback if not. This is important to improve the response, but mostly circumvent any jailbreaking by not giving the user prompt to the evaluator.

### Code Tutor Workflow

![RP4nJyCm48LtI_aFDoP31mOMEb1K93e414c5X123YI-jXMD7zhbI-VMSOr9QYSr-VlVflVCgaFGK1rE8wLI8GjmqsA4-8BGK5Lg2buY1jBFBwVKUEwqGDcX6gF601ighnNLLYFUwVeIrD0OQ5mazBCvDTo5W2Cv_P4gBLi6pTyD8G0xQaQdIw6zKi8taF32i4ANiEkULjhja-gD](https://github.com/user-attachments/assets/a517b98b-7968-464b-af0f-4ae69551e9b0)

1. **User Query**

   - The system receives the user input along with any relevant code, exercise, or conversational context.

2. **Level Decision**

   - Based on an analysis of the query, current assistance level, and conversation context, the system selects one of the five defined help levels.

3. **Delegation to Agent**

   - The selected agent processes the query using its tailored prompt guidelines according to the designated level.

4. **Conformance Check**
   - Does not get the user prompt!!!
   - A dedicated agent reviews the generated response to verify it complies with the minimal help principle for the chosen level;
   - If the response fails the check, the process goes back to Step 3 with stricter prompting and suggestion.

5. **Summarization**
   - Check if chat history is too long, then call summarizer llm

### Tutor LLms

0. **Unrelated** - The user is asking questions not related to programming.
1. **Motivational Help** — Encouragement without technical content.
2. **Feedback Help** — Validating or correcting methods without new hints.
3. **General Strategic Help** — Broad guidance on strategies and approaches.
4. **Content-Oriented Strategic Help** — General hints about common solutions or methods.
5. **Contextual Help** — Problem-specific nudges without full solutions.
6. **Finished** - All test cases pass - user gets feedback on their solution and is congratulated.

Find the exact prompts in this [file](https://github.com/LucasWolke/code-tutor/blob/main/frontend/src/lib/langchain/prompts.ts).


### Prompt Engineering

Based on some prompt engineering best practices the prompts use the following techniques:

- They are clear and direct
- Use XML tags/markdown format
- System prompts (e.g. You are a seasoned Coding Tutor that...)
- Chain complex prompts (Like in our workflow)
- Use examples (multi/few-shot)

Based on the [principle of minimal help](https://bth.diva-portal.org/smash/get/diva2:1815572/FULLTEXT02.pdf) the tutors are instructed to adhere to these rules:

- **Clear role setting**: Each LLM call operates within a strict, level-specific tutoring role.
- **Socratic questioning**: AI encourages reflection instead of giving answers.
- **Minimal guidance**: Even at the highest help level, the AI only nudges rather than solving.
- **Open-ended interaction**: Suggestions are framed as options, not commands.

Resources on how to write effective prompts from [OpenAi](https://platform.openai.com/docs/guides/text?api-mode=responses) and [Anthropic](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview).
