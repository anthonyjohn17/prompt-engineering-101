# Prompt Engineering Techniques

**22 Jupyter notebooks** for learning prompt engineering—from basic structures through chain-of-thought, self-consistency, chaining, optimization, evaluation, injection safety, and ethics. **Runnable examples** use Python (`requirements.txt`).

Fork-friendly curriculum: customize for your team and see **[`Ideas.md`](Ideas.md)** for PM vs engineer personalization.

## Goals

- Teach techniques step by step with runnable examples.
- Provide a stable **technique index** for internal docs or training.

## Notebooks

All notebooks live under [`prompt_engineering_techniques/`](prompt_engineering_techniques/).

| # | Category | Technique | Description |
|---|----------|-----------|-------------|
| 1 | Fundamental concepts | [Introduction to prompt engineering](prompt_engineering_techniques/intro-prompt-engineering-lesson.ipynb) | Core concepts and vocabulary |
| 2 | Fundamental concepts | [Basic prompt structures](prompt_engineering_techniques/basic-prompt-structures.ipynb) | Single-turn and multi-turn prompts |
| 3 | Fundamental concepts | [Prompt templates and variables](prompt_engineering_techniques/prompt-templates-variables-jinja2.ipynb) | Templates with Jinja2-style variables |
| 4 | Core techniques | [Zero-shot prompting](prompt_engineering_techniques/zero-shot-prompting.ipynb) | Tasks without in-prompt examples |
| 5 | Core techniques | [Few-shot learning](prompt_engineering_techniques/few-shot-learning.ipynb) | Learning from a small set of examples |
| 6 | Core techniques | [Chain of thought (CoT)](prompt_engineering_techniques/cot-prompting.ipynb) | Step-by-step reasoning |
| 7 | Advanced strategies | [Self-consistency](prompt_engineering_techniques/self-consistency.ipynb) | Multiple reasoning paths and aggregation |
| 8 | Advanced strategies | [Constrained generation](prompt_engineering_techniques/constrained-guided-generation.ipynb) | Output constraints and guided decoding |
| 9 | Advanced strategies | [Role prompting](prompt_engineering_techniques/role-prompting.ipynb) | Role-based instructions |
| 10 | Advanced implementations | [Task decomposition](prompt_engineering_techniques/task-decomposition-prompts.ipynb) | Breaking complex tasks into subtasks |
| 11 | Advanced implementations | [Prompt chaining](prompt_engineering_techniques/prompt-chaining-sequencing.ipynb) | Sequencing and composing prompts |
| 12 | Advanced implementations | [Instruction engineering](prompt_engineering_techniques/instruction-engineering-notebook.ipynb) | Clear, effective instructions |
| 13 | Optimization | [Prompt optimization](prompt_engineering_techniques/prompt-optimization-techniques.ipynb) | Iteration, comparison, refinement |
| 14 | Optimization | [Ambiguity and clarity](prompt_engineering_techniques/ambiguity-clarity.ipynb) | Diagnosing and fixing vague prompts |
| 15 | Optimization | [Length and complexity](prompt_engineering_techniques/prompt-length-complexity-management.ipynb) | Context limits and structure |
| 16 | Specialized applications | [Negative prompting](prompt_engineering_techniques/negative-prompting.ipynb) | Steering away from unwanted outputs |
| 17 | Specialized applications | [Formatting and structure](prompt_engineering_techniques/prompt-formatting-structure.ipynb) | Formats and their effect on responses |
| 18 | Specialized applications | [Task-specific prompts](prompt_engineering_techniques/specific-task-prompts.ipynb) | Patterns for common task types |
| 19 | Advanced applications | [Multilingual prompting](prompt_engineering_techniques/multilingual-prompting.ipynb) | Cross-lingual and translation-oriented prompts |
| 20 | Advanced applications | [Ethical considerations](prompt_engineering_techniques/ethical-prompt-engineering.ipynb) | Bias, fairness, and inclusive design |
| 21 | Advanced applications | [Security and safety](prompt_engineering_techniques/prompt-security-and-safety.ipynb) | Injection risks and mitigations |
| 22 | Advanced applications | [Evaluating effectiveness](prompt_engineering_techniques/evaluating-prompt-effectiveness.ipynb) | Measuring prompt quality |

## Getting started

1. Clone this repository (or your fork):

   ```bash
   git clone https://github.com/anthonyjohn17/prompt-engineering-101.git
   cd prompt-engineering-101
   ```

2. Create a virtual environment and install dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Open notebooks under `prompt_engineering_techniques/` and use each notebook’s setup (API keys, model endpoints, etc.).

## Recommended reading

- [Build a Large Language Model (From Scratch)](https://www.amazon.com/dp/1633437167) — Sebastian Raschka  
- [AI Engineering: Building Applications with Foundation Models](https://www.amazon.com/dp/1098166302) — Chip Huyen  
- [Hands-On Large Language Models](https://www.amazon.com/dp/1098150961) — Jay Alammar and Maarten Grootendorst  
- [Natural Language Processing with Transformers](https://www.amazon.com/dp/1098136799) — Lewis Tunstall, Leandro von Werra, Thomas Wolf  
- [Designing Machine Learning Systems](https://www.amazon.com/dp/1098107969) — Chip Huyen  

## License

**Custom non-commercial license** — see [`LICENSE`](LICENSE). Forks should update bracketed placeholders (name, jurisdiction, contact) in `LICENSE`.

---

**Keywords:** prompt engineering, LLM, NLP, few-shot, zero-shot, chain of thought, evaluation, prompt injection, LangChain, Jupyter
