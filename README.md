
# Prompt Engineering Techniques

A collection of **hands-on Jupyter notebooks** for learning and implementing prompt engineering—from basic structures through evaluation, security, and ethics.

# Prompt Engineering Techniques: Comprehensive Repository for Development and 
Implementation 🖋️

Welcome to one of the most extensive and dynamic collections of Prompt Engineering 
tutorials and implementations available today. This repository serves as a 
comprehensive resource for learning, building, and sharing prompt engineering 
techniques, ranging from basic concepts to advanced strategies for leveraging large 
language models.

**22 hands-on tutorials** covering everything from basic prompt templates to advanced 
techniques like chain-of-thought, self-consistency, and tree-of-thought prompting.

This repository is intended as a **fork-friendly curriculum**: clone it, point README links at your GitHub username and repository name, and extend it for your team (see [`Ideas.md`](Ideas.md) for AI PM and AI engineer personalization ideas).

## Introduction

Prompt engineering shapes how we interact with large language models. These tutorials move from foundational concepts to advanced patterns so you can learn, experiment, and reuse patterns in your own projects.

Goals:

- Teach techniques step by step with runnable examples.
- Provide a stable **technique index** you can link from internal docs or training.


## Key Features

- Learn techniques from introductory to advanced levels
- Explore prompt structures, chaining, optimization, and evaluation
- Practical patterns using Python (see `requirements.txt`)
- Extend or replace examples to match your stack and policies

## Prompt engineering techniques

Notebooks live under [`prompt_engineering_techniques/`](prompt_engineering_techniques/).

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

### Fundamental concepts

1. **[Introduction to prompt engineering](prompt_engineering_techniques/intro-prompt-engineering-lesson.ipynb)** — Theory plus demonstrations: structured prompts, comparisons, and simple applications.


2. **[Basic prompt structures](prompt_engineering_techniques/basic-prompt-structures.ipynb)** — Single-turn vs multi-turn conversations; templates and chains (e.g. with LangChain patterns where used).

3. **[Prompt templates and variables](prompt_engineering_techniques/prompt-templates-variables-jinja2.ipynb)** — Variable insertion, conditionals, lists, and API integration.

### Core techniques

4. **[Zero-shot prompting](prompt_engineering_techniques/zero-shot-prompting.ipynb)** — Direct instructions, roles, formats, and multi-step reasoning without examples.

5. **[Few-shot learning](prompt_engineering_techniques/few-shot-learning.ipynb)** — Example selection, in-context learning, and evaluation habits.

6. **[Chain of thought (CoT)](prompt_engineering_techniques/cot-prompting.ipynb)** — Encouraging explicit reasoning steps and comparing to baseline prompts.

### Advanced strategies

7. **[Self-consistency](prompt_engineering_techniques/self-consistency.ipynb)** — Diverse reasoning paths and aggregating answers.

8. **[Constrained and guided generation](prompt_engineering_techniques/constrained-guided-generation.ipynb)** — Rules and structured outputs.

9. **[Role prompting](prompt_engineering_techniques/role-prompting.ipynb)** — Designing and refining role-based system and user messages.

### Advanced implementations

10. **[Task decomposition](prompt_engineering_techniques/task-decomposition-prompts.ipynb)** — Subtasks, sequencing, and synthesis.

11. **[Prompt chaining](prompt_engineering_techniques/prompt-chaining-sequencing.ipynb)** — Flows, dynamic prompts, and error handling in chains.

12. **[Instruction engineering](prompt_engineering_techniques/instruction-engineering-notebook.ipynb)** — Balancing specificity, constraints, and iteration.

### Optimization and refinement

13. **[Prompt optimization](prompt_engineering_techniques/prompt-optimization-techniques.ipynb)** — A/B-style comparison and refinement loops.

14. **[Ambiguity and clarity](prompt_engineering_techniques/ambiguity-clarity.ipynb)** — Spotting ambiguity and writing clearer prompts.

15. **[Length and complexity](prompt_engineering_techniques/prompt-length-complexity-management.ipynb)** — Chunking, summarization, and long-context strategies.

### Specialized applications

16. **[Negative prompting](prompt_engineering_techniques/negative-prompting.ipynb)** — Exclusions, constraints, and evaluation.

17. **[Formatting and structure](prompt_engineering_techniques/prompt-formatting-structure.ipynb)** — Markdown, JSON, bullets, and comparative behavior.

18. **[Task-specific prompts](prompt_engineering_techniques/specific-task-prompts.ipynb)** — Summarization, Q&A, code, and creative patterns.

### Advanced applications

19. **[Multilingual prompting](prompt_engineering_techniques/multilingual-prompting.ipynb)** — Cross-lingual prompts and translation workflows.

20. **[Ethical considerations](prompt_engineering_techniques/ethical-prompt-engineering.ipynb)** — Bias checks and inclusive prompt design.

21. **[Security and safety](prompt_engineering_techniques/prompt-security-and-safety.ipynb)** — Injection awareness and guardrails.

22. **[Evaluating effectiveness](prompt_engineering_techniques/evaluating-prompt-effectiveness.ipynb)** — Metrics, manual review, and automation patterns.

## Getting started

1. Clone your fork (replace placeholders):

   ```bash
   git clone https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME.git
   cd YOUR_REPO_NAME
   ```

2. Create a virtual environment and install dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Open notebooks under `prompt_engineering_techniques/` and follow each notebook’s setup (API keys, model names, etc.).

## Recommended reading

Books that pair well with hands-on prompt work (no affiliate tags; add your own links if you prefer a bookstore or library):

- [Build a Large Language Model (From Scratch)](https://www.amazon.com/dp/1633437167) — Sebastian Raschka  
- [AI Engineering: Building Applications with Foundation Models](https://www.amazon.com/dp/1098166302) — Chip Huyen  
- [Hands-On Large Language Models](https://www.amazon.com/dp/1098150961) — Jay Alammar and Maarten Grootendorst  
- [Natural Language Processing with Transformers](https://www.amazon.com/dp/1098136799) — Lewis Tunstall, Leandro von Werra, Thomas Wolf  
- [Designing Machine Learning Systems](https://www.amazon.com/dp/1098107969) — Chip Huyen  

## Contributing

1. Fork the repository  
2. Create a branch: `git checkout -b feature/your-change`  
3. Commit with clear messages  
4. Push and open a pull request  

## Personalization

See **[`Ideas.md`](Ideas.md)** for structured ideas (PM vs engineer tracks, playbooks, eval rubrics, and what to avoid).

## License

This project uses a **custom non-commercial license**—see [`LICENSE`](LICENSE). Replace bracketed placeholders in `LICENSE` with your legal name, jurisdiction, and contact details when you publish your fork.

---

If this repository is useful for your learning or your team, a star on GitHub helps others discover it.

**Keywords:** prompt engineering, LLM, NLP, few-shot, zero-shot, chain of thought, evaluation, prompt injection, LangChain, Jupyter
