# Learning Computer Science in the Age of AI

*A curated guide for the next generation of builders*

---

When my nephew asked me how to learn computer science today, I realized the answer has fundamentally changed. Claude can write code. Copilot autocompletes functions. The skill isn't typing syntax anymore—it's understanding systems deeply enough to direct these tools and know when they're wrong.

This guide isn't about becoming a human compiler. It's about building the mental models that let you leverage AI as a force multiplier while understanding what's actually happening under the hood.

---

## The New CS Hierarchy of Needs

```
┌─────────────────────────────────────┐
│     Build & Ship Real Things        │  ← Where value is created
├─────────────────────────────────────┤
│   Understand AI/ML Fundamentals     │  ← The new literacy
├─────────────────────────────────────┤
│    Systems Thinking (OS, DB, Net)   │  ← Why things work
├─────────────────────────────────────┤
│   Math (Linear Algebra, Calculus)   │  ← The language of ML
├─────────────────────────────────────┤
│     Programming Fundamentals        │  ← Still the foundation
└─────────────────────────────────────┘
```

---

## Phase 1: Foundations (Month 1-2)

### Programming Fundamentals

You still need to understand code—not to write every line, but to read, debug, and direct AI effectively.

- **[Beginning C++ Programming (Udemy)](https://www.udemy.com/course/beginning-c-plus-plus-programming/)** — Understanding memory, pointers, and low-level concepts makes you a better programmer in any language
- **Python** — The lingua franca of AI/ML. Pick it up through projects.

### Mathematics for Machine Learning

You can't understand transformers if linear algebra is a black box.

- **[3Blue1Brown: Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)** — The most beautiful math videos on the internet. Watch this before touching any ML course. Builds geometric intuition for vectors, matrices, eigenvalues.

- **[3Blue1Brown: Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)** — Derivatives and integrals visualized. Essential for understanding backpropagation.

- **[Gil Strang's Introduction to Calculus (MIT OCW)](https://youtu.be/X9t-u87df3o?si=eUFSUc8v1papnqlG)** — A legendary professor making calculus accessible.

- **[3Blue1Brown: Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)** — What is a neural network actually doing? Visual intuition before diving into code.

---

## Phase 2: Systems Fundamentals (Month 2-3)

AI can write CRUD apps. Understanding *why* systems are designed the way they are is what separates engineers from prompt-typers.

### Operating Systems

- **[CS162: Operating Systems (Berkeley)](https://www.youtube.com/watch?v=pPzVV2kkGHc&list=PLrimOxkZOkBgqMw5mta6fVLeoUmhGlYFL)** — Processes, threads, memory, file systems. When your ML model is slow, you'll know where to look.

### Databases

- **[CMU Intro to Database Systems](https://www.youtube.com/watch?v=otE2WvX3XdQ&list=PLSE8ODhjZXjYDBpQnSymaectKjxCy6BYq)** — Andy Pavlo is an incredible lecturer. Understand how data is stored, indexed, queried.

### Backend Development

- **[Python API Development with FastAPI (freeCodeCamp)](https://www.youtube.com/watch?v=0sOvCWFmrtA)** — APIs, HTTPS, SSL, SQL, database migrations. The full stack from scratch.

---

## Phase 3: AI/ML Fundamentals (Month 3-5)

This is the new literacy. Even if you don't become an ML engineer, understanding how these systems work is non-negotiable.

### Start Here: Karpathy's Zero to Hero

Andrej Karpathy (ex-Tesla AI Director, OpenAI founding member) created the best "learn by building" ML course that exists.

- **[Neural Networks: Zero to Hero (Full Playlist)](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ)** — Build neural networks from scratch in Python. No frameworks, no magic.

Key videos from this series:

| Video | What You'll Build |
|-------|------------------|
| [The spelled-out intro to neural networks](https://www.youtube.com/watch?v=VMj-3S1tku0) | Micrograd - backprop from scratch |
| [Building makemore](https://www.youtube.com/watch?v=PaCmpygFfXo) | Bigram language model |
| [Building makemore Part 2](https://www.youtube.com/watch?v=TCH_1BHY58I) | MLP language model |
| [Building makemore Part 3](https://www.youtube.com/watch?v=P6sfmUTpUmc) | BatchNorm, deeper networks |
| [Building makemore Part 4](https://www.youtube.com/watch?v=q8SA3rM6ckI) | Becoming a backprop ninja |
| [Building makemore Part 5](https://www.youtube.com/watch?v=t3YJ5hKiMQ0) | WaveNet architecture |
| [Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) | GPT from scratch - the crown jewel |
| [Let's reproduce GPT-2](https://www.youtube.com/watch?v=l8pRSuU81PU) | Production-grade implementation |

- **[Intro to Large Language Models (1hr overview)](https://www.youtube.com/watch?v=zjkBMFhNj_g)** — Karpathy's accessible overview of how LLMs work, their capabilities, and limitations.

### Deep Learning Courses

- **[Deep Learning Specialization (Coursera/DeepLearning.AI)](https://www.coursera.org/specializations/deep-learning#courses)** — Andrew Ng's comprehensive course. More structured than Karpathy, good for fundamentals.

- **[Neural Networks and Deep Learning (Free Book)](http://neuralnetworksanddeeplearning.com/)** — Michael Nielsen's beautifully written online book. Great companion to video courses.

- **[Fast.ai Practical Deep Learning](https://course.fast.ai/)** — Top-down approach. Build things first, understand theory later. Jeremy Howard is an excellent teacher.

### Understanding Transformers & Attention

- **[3Blue1Brown: But what is a GPT? (Visual intro to transformers)](https://www.youtube.com/watch?v=wjZofJX0v4M)** — Transformers visualized beautifully

- **[3Blue1Brown: Attention in transformers, visually explained](https://www.youtube.com/watch?v=eMlx5fFNoYc)** — The attention mechanism demystified

- **[The Illustrated Transformer (Blog)](https://jalammar.github.io/illustrated-transformer/)** — Jay Alammar's legendary visual explanation

---

## Phase 4: Build & Ship (Month 5-6+)

Theory without practice is useless. This is where compounding begins.

### Project Ideas (Progressive Difficulty)

1. **CLI tool** — Build something you'll actually use
2. **API + Database** — CRUD app with authentication
3. **Fine-tune a model** — Take a small LLM, fine-tune on your data
4. **RAG application** — Build a chatbot over your own documents
5. **Agent** — Build an AI agent that can use tools
6. **Contribute to open source** — Find an ML project, fix a bug, add a feature

### Staying Current

The field moves fast. These channels help you keep up:

- **[Two Minute Papers](https://www.youtube.com/@TwoMinutePapers)** — Digestible summaries of cutting-edge research
- **[Yannic Kilcher](https://www.youtube.com/@YannicKilcher)** — Deep dives into important papers
- **[AI Explained](https://www.youtube.com/@aiaboratory)** — Thoughtful analysis of AI developments

### Podcasts for Depth

- **[Lex Fridman Podcast](https://www.youtube.com/@lexfridman)** — Long-form conversations with researchers (Karpathy, Sutskever, Altman, etc.)
- **[Latent Space](https://www.latent.space/)** — Technical AI podcast for practitioners

---

## How to Use AI While Learning

This is the paradox: you're learning CS while AI can do CS. Here's the framework:

### Do This
- Use AI to **explain concepts** you don't understand
- Use AI to **debug errors** after you've tried yourself
- Use AI to **explore rabbit holes** — ask "why?" repeatedly
- Use AI to **generate practice problems**
- **Take notes** on what you learn from AI sessions (or it's wasted)

### Don't Do This
- Don't copy-paste AI code without understanding it
- Don't skip the struggle — confusion is where learning happens
- Don't use AI to complete assignments without doing them yourself first

### The Right Mental Model

Think of AI as a brilliant tutor who's available 24/7, not as a replacement for your brain. The goal is to build mental models that let you:

1. Know what to ask for
2. Evaluate if the answer is correct
3. Debug when things go wrong
4. Architect systems that don't exist yet

---

## Principles That Compound

*From engineers who've walked this path:*

> **"Pick a niche and go deep."** Put all your chips on one thing initially (fullstack, ML, systems). Breadth comes later. Depth compounds.

> **"Project-based learning has compounding benefits."** After each project, up the difficulty. You'll learn faster each time.

> **"Do internships while in college."** Don't wait for the perfect moment. Real-world experience beats classroom learning.

> **"Hackathons are great, but optimize for learning, not prizes."** Build cool things. Winning is a side effect.

> **"Use AI to explore, but take notes."** Retaining information from AI sessions requires active effort. Write things down.

---

## The 6-Month Roadmap

| Month | Focus | Key Outcome |
|-------|-------|-------------|
| 1 | Programming fundamentals + Linear Algebra | Can read/write basic code, understand vectors/matrices |
| 2 | Calculus + Systems (OS basics) | Understand derivatives, processes, memory |
| 3 | Databases + First ML concepts | Can design schemas, understand what a neural net does |
| 4 | Karpathy's Zero to Hero | Built neural nets from scratch, understand backprop |
| 5 | Transformers + Build GPT | Understand modern LLMs, built one yourself |
| 6 | Ship a real project | Something deployed that solves a real problem |

---

## Quick Reference: All Resources

### Math
- [3Blue1Brown: Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)
- [3Blue1Brown: Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)
- [3Blue1Brown: Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)
- [Gil Strang's Calculus (MIT)](https://youtu.be/X9t-u87df3o)

### Programming & Systems
- [C++ Programming (Udemy)](https://www.udemy.com/course/beginning-c-plus-plus-programming/)
- [CS162: Operating Systems (Berkeley)](https://www.youtube.com/playlist?list=PLrimOxkZOkBgqMw5mta6fVLeoUmhGlYFL)
- [CMU Database Systems](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYDBpQnSymaectKjxCy6BYq)
- [Python API Development (freeCodeCamp)](https://www.youtube.com/watch?v=0sOvCWFmrtA)

### AI/ML Core
- [Karpathy: Neural Networks Zero to Hero](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ)
- [Karpathy: Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY)
- [Karpathy: Intro to LLMs](https://www.youtube.com/watch?v=zjkBMFhNj_g)
- [Deep Learning Specialization (Coursera)](https://www.coursera.org/specializations/deep-learning)
- [Neural Networks and Deep Learning (Book)](http://neuralnetworksanddeeplearning.com/)
- [Fast.ai Course](https://course.fast.ai/)

### Transformers & Modern AI
- [3Blue1Brown: What is a GPT?](https://www.youtube.com/watch?v=wjZofJX0v4M)
- [3Blue1Brown: Attention Explained](https://www.youtube.com/watch?v=eMlx5fFNoYc)
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)

### Staying Current
- [Two Minute Papers](https://www.youtube.com/@TwoMinutePapers)
- [Yannic Kilcher](https://www.youtube.com/@YannicKilcher)
- [Lex Fridman Podcast](https://www.youtube.com/@lexfridman)
- [Latent Space Podcast](https://www.latent.space/)

---

*This guide was compiled from recommendations by engineers at [VideoDB](https://videodb.io). Last updated: March 2025.*

*The best time to start was yesterday. The second best time is now.*
