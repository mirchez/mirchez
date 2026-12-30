### Hi, I'm Miguel

AI software engineer, I build the code around LLMs that turns messy input like voice, documents and PDFs into something people can use and I work directly with the people who use it

### What I've built

```mermaid
flowchart TB
    subgraph T["Talkeo · AI voice tutor for learning English · co-founder, open source"]
        direction LR
        T1[voice] --> T2[STT] --> T3[LLM] --> T4[TTS] --> T5[voice]
        T5 ~~~ TP[xxxxxxxxxxxxxxxx]:::pad
    end
    subgraph P["Poli Responde · answers from my university's official documents with sources"]
        direction LR
        P1[documents] --> P2[chunk and embed] --> P3[(Postgres)] --> P4[hybrid search and rerank] --> P5[answer with sources]
        P5 ~~~ PP[xxxxxxxxxxxxxxxx]:::pad
    end
    subgraph D["Document automation · in production"]
        direction LR
        D1[PDF and client data] --> D2[LLM proposes values] --> D3[code checks every field] --> D4[person reviews] --> D5[filled PDF]
        D5 ~~~ DP[xxxxxxxxxxxxxxxx]:::pad
    end
    T ~~~ P ~~~ D
    classDef pad fill:none,stroke:none,color:transparent
```

Every one has the same shape, the model proposes and the code around it checks, measures and decides what gets out

### Stack

TypeScript · Node.js · React · Next.js · Python · FastAPI · PostgreSQL · MongoDB

### Now

Studying how agents work underneath and how to measure where they fail, a new product is coming after that

[mirchez.com](https://mirchez.com) · [LinkedIn](https://linkedin.com/in/mirchez)
