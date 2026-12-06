# Tree-of-Thought Prompting

## Overview

This project demonstrates **Tree-of-Thought (ToT) Prompting**, an advanced prompt engineering technique that enables a Large Language Model (LLM) to explore multiple reasoning paths before selecting the most appropriate solution.

Unlike **Chain-of-Thought Prompting**, which follows a single sequence of reasoning, Tree-of-Thought Prompting encourages the model to generate several possible solution branches, evaluate each one independently, compare their strengths and weaknesses, and finally choose the best option.

This technique is particularly effective for complex decision-making, strategic planning, business analysis, and complex problem-solving, where evaluating multiple alternatives leads to more reliable and well-informed decisions.

---

## Project Structure

```text
Tree-of-Thought-Prompting/
│
├── main.py
├── requirements.txt
├── README.md
├── .gitignore
└── .env
```

---

## Project Workflow

The project follows a structured Tree-of-Thought prompting workflow that enables the language model to explore multiple reasoning branches before selecting the best solution.

```text
                          Start
                            │
                            ▼
             Load Environment Variables
                            │
                            ▼
              Read Groq API Key (.env)
                            │
                            ▼
               Initialize Groq Client
                            │
                            ▼
          Define Tree-of-Thought Prompt
                            │
                            ▼
          Send Prompt to the Groq LLM
                            │
                            ▼
        Generate Multiple Solution Branches
                            │
                            ▼
         Evaluate Each Reasoning Branch
      (Benefits, Risks, Customer Impact)
                            │
                            ▼
        Assign Scores to Every Branch
                            │
                            ▼
          Compare All Alternatives
                            │
                            ▼
          Select the Best Solution
                            │
                            ▼
      Explain Why Other Branches Were
                Not Selected
                            │
                            ▼
       Display Structured Final Output
                            │
                            ▼
                           End
```