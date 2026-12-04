<div align="center">

# Exam Prep Agent

**Know what to study before you start studying.**

A multi-agent AI system for Mumbai University students. Enter a subject and how long you have until the exam, and four research agents combine past papers, the syllabus, the web and student discussions into a ranked, time-boxed study plan.

[**Live demo →**](https://exam-prep-agent.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-multi--agent-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Llama_3.3_70B-F55036?style=flat-square)

<img src="docs/screenshots/home.png" alt="Exam Prep Agent input screen" width="900" />

</div>

---

## The problem

Before an exam, students spend hours deciding *what* to study: scanning old papers, guessing which units carry the marks and asking seniors what came last year. That research is repetitive and it's the same for every student taking the same paper, so it can be automated.

## What you get

For a subject such as *Operating Systems*, the agent returns:

- Topics ranked by how likely they are to appear, with the evidence behind each ranking
- Predicted theory and numerical questions
- A study plan that fits your time left (8 hours, 1 day, 2 days, 3 days or 1 week)
- "Do not skip" and "safe to skip" lists
- Answer-writing guidance and a strategy for your target score

## How it works

```text
              Subject + time left
                      │
                      ▼
               Next.js frontend
                      │  webhook
                      ▼
             n8n multi-agent engine
                      │
   ┌──────────────┬───┴──────────┬──────────────┐
   ▼              ▼              ▼              ▼
 Past papers   Syllabus      Web research   Student
 agent         agent         agent          discussions agent
   │              │              │              │
   └──────────────┴──────┬───────┴──────────────┘
                         ▼
          Evidence fusion and topic ranking
                         │
                         ▼
          Supervisor agent → final report
```

1. A **query classifier** checks the subject and time window.
2. Four **research agents** run in parallel, each gathering one kind of evidence.
3. An **evidence fusion** step scores every topic with weighted confidence: past papers 40%, syllabus 30%, web 20%, student discussions 10%.
4. A **supervisor agent** reviews the ranking and writes the final report.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript |
| Orchestration | n8n workflow, called through a webhook |
| Models | Llama 3.3 70B on Groq, Google Gemini |
| Hosting | Vercel |

## Run locally

```bash
git clone https://github.com/Yajat-Sharma/exam-prep-agent.git
cd exam-prep-agent
npm install
cp .env.local.example .env.local   # then set your n8n webhook URL
npm run dev
```

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_N8N_WEBHOOK_URL` | Webhook URL of the n8n workflow that runs the agents |

The frontend needs a running n8n instance with the agent workflow. Without it, the form loads but cannot generate a plan.

## Roadmap

- Export the study plan as a PDF
- Viva preparation mode
- Adaptive quizzes and mock tests
- Support for more universities and curricula

---

<div align="center">
Built by <a href="https://github.com/Yajat-Sharma">Yajat Sharma</a>
</div>
