---
layout: single
title: "Book Review: Risk Up Front by Adam Josephs and Brad Rubenstein"
categories: cyber
---

A few decades ago, my entire team was coached by Adam Josephs while we built a breakthrough product. The habits he taught us have stayed with me through every engineering organization I have led since. So I was glad to see him and Brad Rubenstein put the method into a book: *Risk Up Front: Managing Projects in a Complex World*.

The book opens with the Mars Climate Orbiter. Lockheed Martin's software produced English units while NASA's Jet Propulsion Laboratory expected metric. No one noticed until the spacecraft was lost. Two competent teams, one unchecked assumption at the boundary between them.

The core argument is simple and uncomfortable: late changes are expensive, and they are what make projects fail. People are, in the authors' words, "optimistic procrastinators." We see a concern, assume it will work itself out, and push the hard conversation to later. Risk Up Front deliberately moves that urgency to the beginning, through accountability, transparency, integrity and commitment.

What I value most is how practical it is:

- **Start the project, then plan it.** Don't spend months gathering stakeholders before deciding to begin. Begin, and do that work inside the project.
- **Describe risks so they cause action.** Each risk is written as cause, effect and impact, and arrives with mitigating actions already proposed. Their rule of thumb is at least five.
- **Measure what you want.** You get what you measure, and a project statement limited to three or fewer customer measures of success, each one decidable as true or false at the end.
- **Keep it to four sheets of paper.** The core project documents are short enough that the whole team actually uses them.
- **"Chicken test" the risky parts early.** Jet engine makers fire whole chickens into engines running at full speed to simulate bird strikes, during development and again at certification. Find your equivalent and run it early.

Reading it as a CTO in cybersecurity, I kept seeing threat modeling in every chapter. A threat model is Risk Up Front applied to cybersecurity: collaborate with a cross-functional team, look hard at the boundaries where one system's assumptions meet another's, write each threat as cause, effect and impact, and decide the mitigations while they are still cheap. The Mars Climate Orbiter failure is exactly the kind of mismatch a data-flow review is meant to catch. Fixing it in design costs a conversation. Fixing it in production can cost the mission.

If you lead teams that ship complex products, read this book. It is the most practical guide I know to replacing late crises with early, honest conversations.

[Risk Up Front: Managing Projects in a Complex World](https://scribemedia.com/published-books/risk-up-front-managing-projects-in-a-complex-world)
