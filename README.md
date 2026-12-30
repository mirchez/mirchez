### Hi, I'm Miguel

AI software engineer, I build the code around LLMs that turns messy input into something a business can use and I work directly with the people who use it

```mermaid
flowchart LR
    A[client] --> B[plan and design] --> C[propose to the team] --> D[build] --> E[show and test with the client]
    E -- feedback --> A
    E ~~~ pad[xxxxxxxxxxxxxxxx]:::pad
    classDef pad fill:none,stroke:none,color:transparent
```

### What I've built

**Form filling pipeline** in production, private repo

```mermaid
flowchart LR
    P[PDF form] --> R[code reads the fields]
    C[client data] --> R
    R --> L[LLM maps the data]
    L --> K[code checks every field]
    K --> H[person reviews]
    H --> F[filled PDF]
    F ~~~ pad[xxxxxxxxxxxxxxxx]:::pad
    classDef pad fill:none,stroke:none,color:transparent
```

The model never writes the PDF, it only proposes values and the code drops any field it does not know and decides what gets in

**Poli Responde** is an assistant for my university that answers only from the faculty's official documents and shows where each answer came from, private repo

```mermaid
flowchart LR
    Q[question] --> S[hybrid search] --> R[rerank] --> A[answer with sources]
    D[documents] --> C[chunk] --> E[embed] --> P[(Postgres)] --> S
    A ~~~ pad[xxxxxxxxxxxxxxxx]:::pad
    classDef pad fill:none,stroke:none,color:transparent
```

It has its own benchmark with retrieval metrics per config and end to end answers scored by a judge model so a change is measured before it ships

**[Talkeo](https://github.com/talkeo-ai)** is an open source AI voice tutor for Spanish and Portuguese speakers learning English, I'm co-founder

```mermaid
flowchart LR
    V1[voice] --> STT --> LLM --> TTS --> V2[voice]
    V2 ~~~ pad[xxxxxxxxxxxxxxxx]:::pad
    classDef pad fill:none,stroke:none,color:transparent
```

Streaming over SSE with any provider behind each step

### Stack

Python, FastAPI TypeScript, Node.js, React, Next.js, PostgreSQL, MongoDB, AWS, Docker

### Now

Studying how agents work underneath, where they fail and how to measure it, a new product is coming after that

[mirchez.com](https://mirchez.com) · [LinkedIn](https://linkedin.com/in/mirchez)
