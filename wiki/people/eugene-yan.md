# Eugene Yan

**Who:** Applied ML/LLM engineer and writer on recommender systems and LLM products.
**Why credible:** Writes from production experience; his posts are widely used as practical references for shipping LLM features.
**Ingested:** 2026-11-06 (Patterns for Building LLM-based Systems & Products); 2026-12-10 (What We've Learned From A Year of Building with LLMs); 2026-12-20 (task-specific evals, LLM-evaluators)
**Related:** [Core concepts](../concepts/core-concepts.md), [Hamel Husain](hamel-husain.md), [Chip Huyen](chip-huyen.md)

## Key practices (Patterns for LLM-based systems)
Source: https://eugeneyan.com/writing/llm-patterns/
- **Evals:** build task-specific test sets rather than trusting generic benchmarks. Use a strong LLM as judge for open-ended output, but watch for its biases (favoring the first answer, longer answers, its own outputs), and pair with human review.
- **RAG:** retrieve at query time to ground answers and keep knowledge fresh. Combine keyword and embedding search, since embeddings handle names, acronyms and IDs poorly; use metadata filters.
- **Fine-tuning:** needs a real volume of demonstration data and can regress other tasks. Start with small open models and parameter-efficient methods (LoRA/QLoRA).
- **Caching:** semantic-similarity keys risk returning wrong near-matches. Prefer safe keys (item IDs, constrained inputs); it pays off when few requests dominate traffic.
- **Guardrails:** enforce structure directly and use deterministic checks for simple rules; reserve LLM checks for nuanced cases such as harmfulness or faithfulness to sources.
- **Defensive UX:** plan for mistakes. Set expectations, make AI output easy to dismiss, show sources, and prefer constrained interfaces over open chat.
- **User feedback:** collect explicit (thumbs, regenerate) and implicit (accepted or edited suggestions, usage trends) signals as the data flywheel for evals and tuning.

## Key practices (What We've Learned From A Year of Building with LLMs)
Source: https://applied-llms.org/ (June 2024; co-authors Eugene Yan, Bryan Bischof, Charles Frye, [Hamel Husain](hamel-husain.md), [Jason Liu](jason-liu.md), Shreya Shankar)
- **Prompting:** use at least five n-shot examples drawn from the production distribution; keep each prompt to one job and eval it separately; structure input and output (XML for Claude, Markdown/JSON for GPT); read the fully assembled context on a blank page to spot duplication and contradiction.
- **Retrieval:** BM25 is a strong baseline, so go hybrid with embeddings. Prefer RAG over fine-tuning for new knowledge (cheaper to update, bad documents can be removed). Long context does not remove the need for RAG (cost, distractors, weak reasoning on huge inputs).
- **Workflows:** prefer deterministic multi-step flows over open agents, since per-step failure compounds. Caching is underrated and vetted cached answers reduce risk.
- **Evals:** start with assertion-style unit tests from real production samples. LLM judges work if pairwise, position-swapped, tie-allowing and length-controlled; one team's judge agreement with humans went from 68% to 94% over three iterations. Humans should do binary or pairwise labels (about $3.50 per pairwise unit vs $25 for writing supervised data). Use an "intern test": could a capable intern do the task from the same context?
- **Guardrails:** hallucination has a 5-10% baseline and is hard to push under 2%; combine upstream chain-of-thought with downstream factual-consistency checks.
- **Operations:** review inputs and outputs daily; check dev/prod skew; pin model versions and shadow-run newer ones (one team lost 10% intent accuracy migrating models); use the smallest model that works.
- **Strategy:** no GPUs before product-market fit; the system (evals, guardrails, caching, feedback flywheel) is the product, not the model; do not build generic features you can buy; cost of fixed capability falls fast, so design for cheaper future models.
- **Team:** process over tools; teach everyone prompt basics; evals and data skills often need ML-engineer expertise, so "AI engineering is all you need" is too simple.
- Only the first ~100k characters (through the Strategy section) were read.

## Key practices (eval posts)
Sources: https://eugeneyan.com/writing/evals/ (Mar 2024), https://eugeneyan.com/writing/llm-evaluators/ (Aug 2024)
- **Task-specific evals:** generic benchmarks rarely track your application. For classification and extraction use precision and recall rather than accuracy; with probabilistic outputs, plot the score distribution per class, because heavy overlap means no good production threshold exists even when ROC-AUC looks fine.
- **Summarization:** modern models are fluent, so check factual consistency (an NLI model with the source as premise and summary as hypothesis, flagging contradictions) and relevance, plus length adherence. He finds ROUGE-style metrics and plain LLM judges unreliable here.
- **Other checks:** chrF as a cheap translation baseline, with learned metrics (COMET) correlating better with humans; for copyright regurgitation test with passages from the middle of books, since famous openings always match.
- **Calibrate to risk:** internal tools tolerate more error than medical or financial use; factual inconsistency of 5-10% persists even with retrieval, so guardrails are needed. Do not wait for perfection; start small and iterate on feedback.
- **When to use an LLM judge:** when n-gram, similarity and gold-reference metrics cannot separate good open-ended answers and human labeling will not scale. Set the baseline first: LLM-human agreement should approach human-human agreement, and against a finetuned classifier the bar is higher.
- **Scoring modes:** direct scoring for objective criteria (faithfulness, policy violations); pairwise for subjective ones (tone, persuasiveness); reference-based when gold answers exist. They are not interchangeable.
- **Metrics:** prefer binary outputs and precision/recall; correlation can look optimistic, so use Cohen's kappa, which corrects for chance agreement.
- **Judge weaknesses:** position bias, verbosity bias, self-preference, sensitivity to prompt wording, and missed near-truth hallucinations. Chain-of-thought and carefully chosen few-shot examples help; an ensemble of smaller judges reportedly matched humans better at about a seventh of GPT-4's cost.
- **Finetuned judges:** strong in-distribution but poor at generalizing across scoring schemes; they behave like task-specific classifiers. In development, API judges are fine for a few hundred samples; for low-latency production guardrails, finetune a classifier or reward model bootstrapped from your labeled evals.
- Expect criteria to drift as you grade outputs, so refine criteria and judge prompts together.

## Open questions
- The post dates from 2023, before agents were mainstream; check which patterns carry over to tool-using agents.
- The 2024 lessons favor deterministic workflows over agents; later sources ([Anthropic](anthropic-engineering.md) long-running harnesses, [Karpathy](andrej-karpathy.md)) lean further into autonomous agents. Both agree on evals and verification.
- Judge reliability: Eugene finds plain LLM judges unreliable for summarization and favors NLI or finetuned classifiers, while [Hamel Husain](hamel-husain.md) makes validated LLM judges central. Common ground: validate against human labels with chance-corrected metrics.

## Still to ingest
- Product evals and other eval posts; last ~6k chars of the lessons post.
