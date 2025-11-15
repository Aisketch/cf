# ВІЗУАЛЬНА АРХІТЕКТУРА КОНТЕНТ-ЗАВОДУ

## ПОВНА СИСТЕМА

```mermaid
graph TB
    subgraph STRATEGIC["🎯 СТРАТЕГІЧНИЙ РІВЕНЬ"]
        CM[B2B Контент-Маркетолог<br/>Claude Project]
        CM -->|Контент План XML| CP[Контент План<br/>3-4 Pillar теми<br/>10-15 pieces/pillar]
    end
    
    subgraph INPUT["📥 INPUTS"]
        SRC[Source Content<br/>Курси, статті,<br/>транскрипції]
        NBL[NotebookLM<br/>Competitor research]
        WS[Web Search<br/>Deep research]
    end
    
    subgraph TACTICAL["⚙️ ТАКТИЧНИЙ РІВЕНЬ - КОНТЕНТ ЗАВОД"]
        subgraph STAGE1["ЕТАП 1: RESEARCH & ANALYSIS"]
            MECE[MECE Аналіз Станок<br/>- MECE декомпозиція<br/>- Multi-platform mapping<br/>- Deep research questions]
        end
        
        subgraph STAGE2["ЕТАП 2: CANNABIS ADAPTATION"]
            ADAPTER[Cannabis Adapter Станок<br/>- Industry knowledge<br/>- B2B segmentation<br/>- Термінологія]
        end
        
        subgraph STAGE3["ЕТАП 3: CONTENT GENERATION"]
            SCRIPT[Script Generator<br/>- Platform-aware<br/>- Video formats<br/>- AI tool prompts]
            COPY[Copy Generator<br/>- Text formats<br/>- Platform specs<br/>- Arsenii style]
        end
        
        subgraph STAGE4["ЕТАП 4: PLATFORM OPTIMIZATION"]
            CLOAK[Cloaking Станок<br/>- Dictionary-based<br/>- Platform levels<br/>- Context-aware]
        end
        
        subgraph STAGE5["ЕТАП 5: PUBLISHING"]
            PUB[Distribution<br/>Manual для MVP]
        end
    end
    
    subgraph AITOOLS["🤖 AI TOOLS (Manual Integration)"]
        HG[HeyGen<br/>Avatar videos]
        NBL2[NotebookLM<br/>Explainer videos]
        VEO[VEO3/SORA2<br/>B-roll, viral]
    end
    
    subgraph PLATFORMS["🌐 TARGET PLATFORMS"]
        IG[📸 Instagram<br/>Priority #1]
        YT[🎥 YouTube]
        LI[💼 LinkedIn]
        RED[🤖 Reddit]
    end
    
    subgraph REVIEW["👤 HUMAN REVIEW POINTS"]
        R1[Review 1:<br/>Pillar topic]
        R2[Review 2:<br/>ТЗ approval]
        R3[Review 3:<br/>Cannabis adaptation]
        R4[Review 4:<br/>Content quality]
        R5[Review 5:<br/>Cloaking check]
    end
    
    %% Connections
    CP --> MECE
    SRC --> MECE
    NBL --> MECE
    WS --> MECE
    
    MECE -->|ТЗ XML| R2
    R2 -->|Approved| ADAPTER
    
    ADAPTER -->|Adapted ТЗ| R3
    R3 -->|Approved| SCRIPT
    R3 -->|Approved| COPY
    
    SCRIPT -->|Scripts| R4
    COPY -->|Copy| R4
    R4 -->|Approved| CLOAK
    
    SCRIPT -.->|Prompts| HG
    SCRIPT -.->|Scripts| NBL2
    SCRIPT -.->|Prompts| VEO
    
    CLOAK -->|Cloaked| R5
    R5 -->|Approved| PUB
    
    PUB --> IG
    PUB --> YT
    PUB --> LI
    PUB --> RED
    
    CM -.->|Feedback| R1
    
    style CM fill:#FFE5B4
    style MECE fill:#B4E5FF
    style ADAPTER fill:#FFB4E5
    style SCRIPT fill:#B4FFE5
    style COPY fill:#B4FFE5
    style CLOAK fill:#E5B4FF
    style IG fill:#E1306C,color:#fff
    style YT fill:#FF0000,color:#fff
    style LI fill:#0077B5,color:#fff
    style RED fill:#FF4500,color:#fff
```

## ДЕТАЛЬНИЙ FLOW: MULTI-PLATFORM КОНТЕНТ

```mermaid
graph LR
    subgraph SOURCE["Джерело"]
        PT[Pillar Topic:<br/>FB Ads for Cannabis]
    end
    
    subgraph TS["Технічне Завдання"]
        TS1[Output 1:<br/>YouTube 7-10 min]
        TS2[Output 2:<br/>Instagram Reels x10]
        TS3[Output 3:<br/>LinkedIn Posts x3]
        TS4[Output 4:<br/>Reddit Longform x2]
    end
    
    subgraph GEN["Generators"]
        SG[Script Generator]
        CG[Copy Generator]
    end
    
    subgraph OUT["Ready Content"]
        V1[YouTube Video<br/>Complete Guide]
        V2[Reel 1: Mistake #1]
        V3[Reel 2: Mistake #2]
        V4[Reel ...: Mistake ...]
        T1[LinkedIn: Case Study]
        T2[LinkedIn: Templates]
        T3[LinkedIn: Comparison]
        T4[Reddit: Deep Dive]
    end
    
    PT --> TS1
    PT --> TS2
    PT --> TS3
    PT --> TS4
    
    TS1 --> SG
    TS2 --> SG
    TS3 --> CG
    TS4 --> CG
    
    SG --> V1
    SG --> V2
    SG --> V3
    SG --> V4
    
    CG --> T1
    CG --> T2
    CG --> T3
    CG --> T4
    
    style PT fill:#FFE5B4
    style SG fill:#B4FFE5
    style CG fill:#B4FFE5
```

## МОДУЛЬНА KNOWLEDGE BASE СТРУКТУРА

```
Knowledge Base (модульна)
│
├── /00-CORE/
│   ├── /ARSENII_STYLE/
│   │   ├── arsenii-style-video.md
│   │   ├── arsenii-style-text.md
│   │   └── arsenii-tone-of-voice.md
│   │
│   └── /CLOAKING/
│       ├── cloaking-dictionary.xml
│       └── platform-cloaking-levels.md
│
├── /01-VIDEO_FORMATS/
│   ├── format-reels-15-60sec.md
│   ├── format-youtube-longform.md
│   ├── format-news-heygen.md
│   ├── format-explainer-notebooklm.md
│   └── format-viral-veo3.md
│
├── /02-TEXT_FORMATS/
│   ├── format-linkedin-post.md
│   ├── format-linkedin-carousel.md
│   ├── format-twitter-thread.md
│   ├── format-reddit-longform.md
│   └── format-instagram-caption.md
│
├── /03-AI_TOOLS/
│   ├── tool-heygen-guide.md
│   ├── tool-notebooklm-guide.md
│   ├── tool-veo3-guide.md
│   └── tool-sora2-guide.md
│
├── /04-PLATFORMS/
│   ├── platform-instagram-specs.md
│   ├── platform-youtube-specs.md
│   ├── platform-linkedin-specs.md
│   └── platform-reddit-specs.md
│
├── /05-CANNABIS_KNOWLEDGE/
│   ├── cannabis-terminology.md
│   ├── target-audience-segments.md
│   ├── compliance-guidelines.md
│   └── industry-benchmarks.md
│
└── /06-TEMPLATES/
    ├── ts-template.xml
    └── content-plan-template.xml
```

## CLOAKING SYSTEM

```mermaid
graph TB
    subgraph CONT["Готовий Контент"]
        C[Контент з cannabis термінами:<br/>"Cannabis dispensary FB ads<br/>for THC product marketing"]
    end
    
    subgraph CLOAK["Cloaking Станок"]
        PLT[Визначити платформу]
        LVL[Читати cloaking level]
        DIC[Застосувати dictionary]
        VAL[Validate meaning]
    end
    
    subgraph LEVELS["Platform Levels"]
        HIGH[HIGH: Instagram, TikTok<br/>Агресивна заміна]
        MED[MEDIUM: YouTube<br/>Селективна заміна]
        LOW[LOW: LinkedIn, Reddit<br/>Мінімальна заміна]
    end
    
    subgraph OUT["Cloaked Versions"]
        IG["Instagram:<br/>'Plant medicine retail<br/>location social media ads<br/>for alternative product<br/>marketing'"]
        YT["YouTube:<br/>'Cannabis wellness center<br/>social ads for regulated<br/>product marketing'"]
        LI["LinkedIn:<br/>'Cannabis dispensary<br/>FB ads for regulated<br/>products'"]
    end
    
    C --> PLT
    PLT --> LVL
    LVL --> DIC
    DIC --> VAL
    
    LVL -.-> HIGH
    LVL -.-> MED
    LVL -.-> LOW
    
    VAL --> IG
    VAL --> YT
    VAL --> LI
    
    style HIGH fill:#FF6B6B
    style MED fill:#FFD93D
    style LOW fill:#6BCF7F
```

## TIMELINE: 8 WEEKS TO PRODUCTION

```mermaid
gantt
    title Implementation Roadmap
    dateFormat  YYYY-MM-DD
    section Phase 1: Foundation
    Глибинні дослідження (25 артефактів)     :a1, 2025-11-18, 3d
    Контент-Маркетолог станок                :a2, 2025-11-21, 2d
    MECE Аналіз станок                       :a3, 2025-11-21, 2d
    Test: 1 plan + 1 ТЗ                      :a4, 2025-11-23, 1d
    
    section Phase 2: Core Factory
    Cannabis Adapter станок                   :b1, 2025-11-25, 2d
    Script Generator станок                   :b2, 2025-11-25, 2d
    Copy Generator станок                     :b3, 2025-11-27, 2d
    Cloaking станок                          :b4, 2025-11-29, 1d
    Test: Full flow (1 pillar → 5 pieces)   :b5, 2025-11-30, 2d
    
    section Phase 3: Optimization
    Template refinement                       :c1, 2025-12-02, 3d
    AI tools integration                      :c2, 2025-12-05, 2d
    Team training                            :c3, 2025-12-07, 2d
    Test: Full month (60 pieces)            :c4, 2025-12-09, 5d
    
    section Phase 4: Scale
    Automation setup                         :d1, 2025-12-16, 3d
    Metrics tracking                         :d2, 2025-12-19, 2d
    Production mode                          :d3, 2025-12-21, 5d
```

## SUCCESS METRICS DASHBOARD

```
┌────────────────────────────────────────────────────────┐
│                   SUCCESS METRICS                      │
├────────────────────────────────────────────────────────┤
│                                                        │
│  📊 ЯКІСТЬ                                            │
│  ├─ Quality Score:        > 8/10 ✓                    │
│  ├─ Cannabis Relevance:   > 9/10 ✓                    │
│  └─ Cloaking Success:     0 bans ✓                    │
│                                                        │
│  ⚡ ШВИДКІСТЬ                                          │
│  ├─ Time per piece:       < 30 min ✓                  │
│  ├─ Full pillar (15 pc):  < 8 hours ✓                 │
│  └─ Monthly capacity:     185-246 pieces ✓            │
│                                                        │
│  📈 ОБ'ЄМ                                             │
│  ├─ Monthly output:       60-80 pieces/month          │
│  ├─ Pillars processed:    4 pillars/month             │
│  └─ Platforms covered:    4 main (IG, YT, LI, Reddit) │
│                                                        │
│  💰 БІЗНЕС                                            │
│  ├─ Reach:                1M/month 🎯                  │
│  ├─ Qualified leads:      50/month 🎯                  │
│  └─ New clients:          5/month 🎯                   │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

**Версія**: 2.0  
**Дата**: 15 листопада 2025  
**Статус**: Ready for implementation після approval
