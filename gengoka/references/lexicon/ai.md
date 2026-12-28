# Lexicon: AI features and agents

Seed vocabulary. This field renames things quickly; verify terms tied to a
product or a recent release before teaching them.

## Giving the model what it needs

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| it answers from my documents | retrieval-augmented generation (RAG) | the model is not trained on them |
| cut documents into pieces first | chunking | |
| turn text into numbers to compare meaning | embeddings | |
| find rough matches, then sort the best | reranking | |
| how much it can read at once | context window | not long-term memory |
| forgets or gets worse in long chats | context degradation, context rot | |
| shrink the old conversation | compaction, summarization | |
| choose what goes in front of it | context engineering | |
| remembers me next time | persistent memory | stored outside the model |
| show it a few examples | few-shot prompting | |
| the standing instructions | system prompt | |
| cheaper when the start repeats | prompt caching | |
| train it to talk my way | fine-tuning | try prompting and retrieval first |
| small model learns from a big one | distillation | |

## Letting it act

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| it can use my app or an API | tool use, function calling | |
| standard plug for tools | Model Context Protocol (MCP) | |
| keeps going until it is done | agent, agent loop | a workflow follows fixed steps |
| one agent gives work to others | orchestrator and subagents | |
| instructions it loads when needed | agent skill | |
| always gives clean JSON | structured output, constrained decoding | |
| asks me before doing it | human in the loop, approval gate | |
| can't break my real machine | sandboxing | |
| pick the cheap or smart model each time | model routing | |
| words appear as it thinks | streaming | |

## Trusting it

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| it makes things up | hallucination, confabulation | |
| show where it got the answer | grounding, citations | |
| a test to see if it is good | evals, golden dataset | |
| another model grades it | LLM-as-judge | check it against human grades |
| hidden text in a page tricks it | prompt injection | user-driven bypass is a jailbreak |
| rules it can't cross | guardrails | enforce in code, not only in the prompt |
| same question, different answers | nondeterminism, temperature | temperature zero does not guarantee identical output |
| time until it starts answering | time to first token | |
| what each request costs | token cost, input and output tokens | |

## Making media

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| change only this part of the picture | inpainting | outpainting extends the edges |
| start from my picture | image-to-image | |
| same character every time | character consistency, reference image | |
| teach it one style with few images | LoRA | |
| talks and listens like a call | speech-to-speech, voice agent | |
| let me cut it off mid-sentence | barge-in | |
