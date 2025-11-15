# MVP КОНТЕНТ-ЗАВОД: MASTER PLAN
## Верхньорівневий План Створення Системи

**Версія**: MVP 1.0  
**Дата**: 15 листопада 2025  
**Статус**: Ready for Implementation

---

## 🎯 EXECUTIVE SUMMARY

### Що Створюємо
**Мінімально життєздатний контент-завод** (MVP) для Agency420:
- 6 core станків (Claude Projects)
- Модульна Knowledge Base (~25-30 файлів)
- XML-based workflow
- 120-240 pieces/month capacity

### MVP Принцип
**"Работающая простота лучше идеальной сложности"**

- ✅ Базові станки спочатку
- ✅ Тестуємо на реальному контенті
- ✅ Додаємо складність по потребі
- ❌ НЕ over-engineering
- ❌ НЕ додаткові станки до тестування

---

## 📊 ПОСЛІДОВНІСТЬ СТВОРЕННЯ СТАНКІВ

### Phase-Based Approach

```
┌────────────────────────────────────────────────────────┐
│ PHASE 1: STRATEGIC LAYER (Тиждень 1)                  │
├────────────────────────────────────────────────────────┤
│ СТАНОК #1: B2B Content Strategist                     │
│ ├─ Пріоритет: ВИСОКИЙ                                 │
│ ├─ Складність: MEDIUM                                 │
│ ├─ Залежності: НЕМАЄ (standalone)                     │
│ ├─ Час створення: 2-3 дні                             │
│ └─ OUTPUT: Content Plan (XML)                         │
│                                                        │
│ Чому перший?                                           │
│ - Визначає стратегію всього заводу                    │
│ - Незалежний від інших станків                        │
│ - Можна тестувати окремо (створює плани)              │
│ - Foundation для всього workflow                       │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ PHASE 2: RESEARCH & ADAPTATION (Тиждень 2)            │
├────────────────────────────────────────────────────────┤
│ СТАНОК #2: MECE Analyzer                              │
│ ├─ Пріоритет: КРИТИЧНИЙ                               │
│ ├─ Складність: HIGH                                   │
│ ├─ Залежності: Content Plan from #1                   │
│ ├─ Час створення: 3-4 дні                             │
│ └─ OUTPUT: Technical Specification (XML)              │
│                                                        │
│ ↓↓↓ (ТЗ передається нижче)                            │
│                                                        │
│ СТАНОК #3: Cannabis Adapter                           │
│ ├─ Пріоритет: ВИСОКИЙ                                 │
│ ├─ Складність: MEDIUM                                 │
│ ├─ Залежності: ТЗ from #2                             │
│ ├─ Час створення: 2-3 дні                             │
│ └─ OUTPUT: Adapted ТЗ (XML)                           │
│                                                        │
│ Чому разом?                                            │
│ - #2 і #3 - sequential pipeline                       │
│ - Тестуємо integration відразу                        │
│ - Output #2 → Input #3 (critical handoff)             │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ PHASE 3: CONTENT GENERATION (Тиждень 3)               │
├────────────────────────────────────────────────────────┤
│ СТАНОК #4: Script Generator (Відео)                   │
│ ├─ Пріоритет: ВИСОКИЙ                                 │
│ ├─ Складність: MEDIUM-HIGH                            │
│ ├─ Залежності: Adapted ТЗ from #3                     │
│ ├─ Час створення: 3-4 дні                             │
│ └─ OUTPUT: Video Scripts                              │
│                                                        │
│ СТАНОК #5: Copy Generator (Текст)                     │
│ ├─ Пріоритет: ВИСОКИЙ                                 │
│ ├─ Складність: MEDIUM                                 │
│ ├─ Залежності: Adapted ТЗ from #3                     │
│ ├─ Час створення: 2-3 дні                             │
│ └─ OUTPUT: Text Copy                                  │
│                                                        │
│ Чому паралельно?                                       │
│ - Обидва читають ОДИН adapted ТЗ                      │
│ - Незалежні один від одного                           │
│ - Можна створювати одночасно (Аня)                    │
│ - Тестуємо обидва на одному ТЗ                        │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ PHASE 4: OPTIMIZATION (Тиждень 4)                     │
├────────────────────────────────────────────────────────┤
│ СТАНОК #6: Cloaking Specialist                        │
│ ├─ Пріоритет: MEDIUM                                  │
│ ├─ Складність: LOW-MEDIUM                             │
│ ├─ Залежності: Content from #4 & #5                   │
│ ├─ Час створення: 1-2 дні                             │
│ └─ OUTPUT: Cloaked Versions                           │
│                                                        │
│ Чому останній?                                         │
│ - Працює з готовим контентом                          │
│ - Найпростіший станок (dictionary-based)              │
│ - Можна запустити MVP і БЕЗ нього                     │
│ - Platform-specific (може еволюціонувати)             │
└────────────────────────────────────────────────────────┘
```

### TIMELINE: 4 тижні до MVP

```
WEEK 1: Strategist
WEEK 2: MECE + Adapter (sequential)
WEEK 3: Script + Copy (parallel)
WEEK 4: Cloaking + Integration Testing

TOTAL: 4 weeks to working MVP
```

---

## 🏗️ UNIFIED APPROACH: CORE PRINCIPLES

### Принцип #1: Модульність

**Кожен станок**:
```
СТАНОК (Claude Project)
├─ Custom Instructions (personality + process)
├─ Knowledge Base (модульні категорії)
│   ├─ /00-CORE/ (foundation files)
│   ├─ /01-FORMATS/ (content formats)
│   ├─ /02-PLATFORMS/ (platform specs)
│   ├─ /03-TOOLS/ (AI tools guides)
│   ├─ /04-CANNABIS/ (industry knowledge)
│   └─ /05-TEMPLATES/ (XML/Markdown templates)
└─ Output Templates (structured formats)
```

**Переваги**:
- Файл можна update без зміни станку
- Станок reference файли, не hardcode values
- Легко додати нові формати/платформи
- Maintainable та scalable

---

### Принцип #2: Structured Data (XML)

**Всі станки використовують XML для передачі data**:

```xml
<!-- INPUT приклад -->
<content_plan>
  <pillar>...</pillar>
  <outputs>...</outputs>
</content_plan>

<!-- OUTPUT приклад -->
<technical_specification>
  <source_content>...</source_content>
  <output_specs>...</output_specs>
</technical_specification>
```

**Чому XML?**:
- ✅ Structured (станки легко парсять)
- ✅ Hierarchical (nested data)
- ✅ Human-readable (Mr/Аня можуть читати)
- ✅ Extensible (легко додати поля)
- ✅ Validation можлива (XSD schema)

**Альтернатива JSON**: Можна, але XML читабельніший для людини

---

### Принцип #3: Clear INPUT/OUTPUT

**Кожен станок має чіткі межі**:

```
СТАНОК = BLACK BOX
├─ INPUT: Що приймає (format, structure)
├─ PROCESS: Що робить (transformation)
└─ OUTPUT: Що віддає (format, structure)
```

**Приклад**:
```
MECE Analyzer:
├─ INPUT: 
│   ├─ Pillar topic (з Content Plan)
│   └─ Source content (courses, articles)
├─ PROCESS:
│   ├─ MECE decomposition
│   ├─ Multi-platform mapping
│   └─ Research questions
└─ OUTPUT:
    └─ Technical Specification (XML)
        ├─ Synthesized content
        ├─ Platform outputs
        └─ Deep questions
```

**Переваги**:
- Станки незалежні (loose coupling)
- Легко тестувати окремо
- Можна замінити станок без breaking others
- Clear contracts між компонентами

---

### Принцип #4: Reference, Not Hardcode

**ПРАВИЛЬНО** ✅:
```markdown
# SCRIPT GENERATOR INSTRUCTIONS

## Process
1. Read output specs from Technical Specification
2. For each video output:
   - Load format template from `/formats/format-[type].md`
   - Load Arsenii style from `/core/arsenii-style-video.md`
   - Load platform specs from `/platforms/platform-[name].md`
   - Generate script following templates
```

**НЕПРАВИЛЬНО** ❌:
```markdown
# SCRIPT GENERATOR INSTRUCTIONS

## Arsenii Style
- Be direct and data-driven
- Use numbers (e.g., "3 mistakes", "47 retailers")
- Hook: Start with bold claim
- Structure: Problem → Solution → CTA

(hardcoded, not referenceable)
```

**Чому важливо**:
- Style guides можна update без зміни станку
- Один source of truth (файл в KB)
- Consistency через всі станки
- Легко еволюціонувати

---

### Принцип #5: Validation Built-In

**Кожен станок має self-validation**:

```markdown
## Validation Checklist (Before Output)

☐ OUTPUT FORMAT CORRECT
  ├─ Valid XML structure
  ├─ All required fields present
  └─ No syntax errors

☐ CONTENT QUALITY
  ├─ Arsenii style applied (direct, data-driven)
  ├─ Cannabis relevance (B2B appropriate)
  ├─ Platform specs followed
  └─ Length requirements met

☐ INTEGRATION READY
  ├─ Next станок can read this output
  ├─ No missing dependencies
  └─ Clear for human review
```

**Переваги**:
- Catches errors early
- Reduces human review time
- Self-documenting quality standards
- Станки "think" про якість

---

## 📚 COMMON VOCABULARY (Єдина Термінологія)

### Core Terms

| ТЕРМІН | ВИЗНАЧЕННЯ | USAGE |
|--------|-----------|-------|
| **Станок** | Claude Project з custom instructions + KB | "Script Generator станок створює відео скрипти" |
| **Pillar** | Core content topic (1 pillar → 10-15 pieces) | "Email Marketing pillar" |
| **ТЗ** | Technical Specification (XML) | "MECE створює ТЗ для Adapter" |
| **Adapted ТЗ** | Cannabis-adapted Technical Specification | "Generators читають adapted ТЗ" |
| **Content Plan** | Monthly strategy (XML) з pillars | "Strategist створює Content Plan" |
| **Артефакт** | File в Knowledge Base | "Style guide - це артефакт" |
| **KB** | Knowledge Base (files в Claude Project) | "Завантажити в KB станку" |
| **Output Spec** | Specification для одного content piece | "1 YouTube video - це output spec" |
| **Cloaking** | Cannabis term replacement for platforms | "Instagram потребує HIGH cloaking" |
| **Format** | Content type template (Reel, YouTube, LinkedIn Post) | "Використай Reel format" |

### Process Terms

| ТЕРМІН | ВИЗНАЧЕННЯ | USAGE |
|--------|-----------|-------|
| **MECE Decomposition** | Mutually Exclusive, Collectively Exhaustive breakdown | "MECE декомпозиція pillar на outputs" |
| **Synthesis** | Combining source content into coherent output | "MECE робить synthesis джерел" |
| **Adaptation** | Adding cannabis industry context | "Adapter робить cannabis adaptation" |
| **Generation** | Creating content (scripts, copy) | "Generators роблять content generation" |
| **Validation** | Quality check перед output | "Станок робить self-validation" |
| **Handoff** | Передача артефакту між станками | "ТЗ handoff від MECE до Adapter" |
| **Review Point** | Human approval gate | "Mr робить review після Adapter" |

### Quality Terms

| ТЕРМІН | ВИЗНАЧЕННЯ | USAGE |
|--------|-----------|-------|
| **Arsenii Style** | Direct, data-driven, числові tone of voice | "Content має відповідати Arsenii style" |
| **Cannabis Relevance** | B2B appropriateness для cannabis industry | "Перевір cannabis relevance" |
| **Platform Compliance** | Following platform specifications | "LinkedIn has platform compliance rules" |
| **Style Consistency** | Matching Arsenii style across content | "Перевір style consistency" |
| **B2B Segmentation** | Target audience identification | "Adapter робить B2B segmentation" |

---

## 🔄 DATA FLOW ЧЕРЕЗ ЗАВОД

### Visual Workflow

```
┌─────────────────────────────────────────────────────┐
│ ВХІД: Business Goals + Market Intelligence         │
└──────────────────┬──────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────────┐
│ СТАНОК #1: B2B Content Strategist                  │
│ ├─ INPUT: Goals, audience research, trends         │
│ ├─ PROCESS: Strategic planning, pillar selection   │
│ └─ OUTPUT: Content Plan (XML)                      │
│     <content_plan>                                  │
│       <pillar>Email Marketing for Dispensaries</p>  │
│       <outputs quantity="15">...</outputs>          │
│     </content_plan>                                 │
└──────────────────┬──────────────────────────────────┘
                   ↓
         📋 REVIEW POINT #1 (Mr: Pillar approval)
                   ↓
┌─────────────────────────────────────────────────────┐
│ СТАНОК #2: MECE Analyzer                           │
│ ├─ INPUT:                                          │
│ │   ├─ Content Plan (pillar topic)                │
│ │   └─ Source content (courses, articles)         │
│ ├─ PROCESS:                                        │
│ │   ├─ MECE decomposition (break down pillar)    │
│ │   ├─ Synthesis (extract relevant content)       │
│ │   └─ Multi-platform mapping                     │
│ └─ OUTPUT: Technical Specification (ТЗ)           │
│     <technical_specification>                      │
│       <source_content>[RAW TEXT]</source_content>  │
│       <output_specs>                               │
│         <output platform="YouTube">...</o>         │
│         <output platform="Instagram">...</o>       │
│       </output_specs>                              │
│     </technical_specification>                     │
└──────────────────┬──────────────────────────────────┘
                   ↓
         📋 REVIEW POINT #2 (Аня: ТЗ approval)
                   ↓
┌─────────────────────────────────────────────────────┐
│ СТАНОК #3: Cannabis Adapter                        │
│ ├─ INPUT: Technical Specification (general)        │
│ ├─ PROCESS:                                        │
│ │   ├─ B2B segment identification                 │
│ │   ├─ Cannabis terminology addition              │
│ │   ├─ Industry examples integration              │
│ │   └─ Compliance considerations                  │
│ └─ OUTPUT: Adapted ТЗ (XML)                        │
│     <technical_specification>                      │
│       [original content]                           │
│       <cannabis_adaptation>                        │
│         <segment>Dispensaries (1-3 locations)</s>  │
│         <adapted_content>[CANNABIS VERSION]</a>    │
│       </cannabis_adaptation>                       │
│     </technical_specification>                     │
└──────────────────┬──────────────────────────────────┘
                   ↓
         📋 REVIEW POINT #3 (Аня: Cannabis relevance)
                   ↓
          ┌────────┴────────┐
          ↓                  ↓
┌────────────────────┐ ┌────────────────────┐
│ СТАНОК #4:        │ │ СТАНОК #5:        │
│ Script Generator  │ │ Copy Generator    │
│ (ВІДЕО)          │ │ (ТЕКСТ)           │
├────────────────────┤ ├────────────────────┤
│ INPUT: Adapted ТЗ │ │ INPUT: Adapted ТЗ │
│                   │ │                   │
│ PROCESS:          │ │ PROCESS:          │
│ ├─ Read video     │ │ ├─ Read text      │
│ │  outputs        │ │ │  outputs        │
│ ├─ Load formats   │ │ ├─ Load formats   │
│ ├─ Apply Arsenii  │ │ ├─ Apply Arsenii  │
│ │  style          │ │ │  style          │
│ ├─ Generate       │ │ ├─ Generate copy  │
│ │  scripts        │ │ │                 │
│ └─ AI tool        │ │ └─ Validation     │
│    prompts        │ │                   │
│                   │ │                   │
│ OUTPUT:           │ │ OUTPUT:           │
│ ├─ YouTube script │ │ ├─ LinkedIn posts │
│ ├─ 10 Reel        │ │ ├─ Reddit posts   │
│ │  scripts        │ │ └─ X threads      │
│ └─ HeyGen/VEO     │ │                   │
│    prompts        │ │                   │
└────────────────────┘ └────────────────────┘
          ↓                  ↓
          └────────┬────────┘
                   ↓
         📋 REVIEW POINT #4 (Аня: Content quality)
                   ↓
┌─────────────────────────────────────────────────────┐
│ СТАНОК #6: Cloaking Specialist                     │
│ ├─ INPUT: All generated content                    │
│ ├─ PROCESS:                                        │
│ │   ├─ Platform identification                    │
│ │   ├─ Cloaking level (HIGH/MED/LOW)             │
│ │   ├─ Dictionary-based replacement               │
│ │   └─ Context validation                         │
│ └─ OUTPUT: Platform-specific versions              │
│     ├─ Instagram (HIGH cloaking)                  │
│     ├─ YouTube (MEDIUM cloaking)                  │
│     └─ LinkedIn (LOW cloaking)                    │
└──────────────────┬──────────────────────────────────┘
                   ↓
         📋 REVIEW POINT #5 (Аня: Final check)
                   ↓
┌─────────────────────────────────────────────────────┐
│ ВИХІД: Ready-to-Publish Content                    │
│ ├─ 16 pieces від одного pillar                    │
│ ├─ Multi-platform versions                         │
│ └─ Quality validated                               │
└─────────────────────────────────────────────────────┘
```

---

## 📋 KNOWLEDGE BASE: МОДУЛЬНА СТРУКТУРА

### Universal KB Organization

**Кожен станок має ці категорії** (адаптовані під потреби):

```
/mnt/project/knowledge-base/
│
├─ /00-CORE/ (фундаментальні файли)
│   ├─ arsenii-style-video.md
│   ├─ arsenii-style-text.md
│   ├─ arsenii-tone-of-voice.md
│   ├─ cloaking-dictionary.xml
│   └─ platform-cloaking-levels.md
│
├─ /01-FORMATS/ (content format templates)
│   ├─ /video/
│   │   ├─ format-reels-15-60sec.md
│   │   ├─ format-youtube-longform.md
│   │   ├─ format-news-heygen.md
│   │   ├─ format-explainer-notebooklm.md
│   │   └─ format-viral-veo3.md
│   │
│   └─ /text/
│       ├─ format-linkedin-post.md
│       ├─ format-linkedin-carousel.md
│       ├─ format-twitter-thread.md
│       ├─ format-reddit-longform.md
│       └─ format-instagram-caption.md
│
├─ /02-PLATFORMS/ (platform specifications)
│   ├─ platform-instagram-specs.md
│   ├─ platform-youtube-specs.md
│   ├─ platform-linkedin-specs.md
│   ├─ platform-reddit-specs.md
│   └─ platform-x-specs.md
│
├─ /03-TOOLS/ (AI tools usage guides)
│   ├─ tool-heygen-guide.md
│   ├─ tool-notebooklm-guide.md
│   ├─ tool-veo3-guide.md
│   └─ tool-sora2-guide.md
│
├─ /04-CANNABIS/ (industry knowledge)
│   ├─ cannabis-terminology.md
│   ├─ target-audience-segments.md
│   ├─ b2b-segmentation-framework.md
│   ├─ compliance-guidelines.md
│   └─ industry-benchmarks.md
│
└─ /05-TEMPLATES/ (XML/Markdown templates)
    ├─ content-plan-template.xml
    ├─ technical-specification-template.xml
    ├─ adapted-ts-template.xml
    └─ cloaking-report-template.md
```

### Станок-Specific KB

**Не всі станки потребують всі файли**:

```
СТАНОК #1 (Content Strategist):
├─ /00-CORE/ - НЕ потребує (не створює контент)
├─ /01-FORMATS/ - Частково (знає які формати існують)
├─ /02-PLATFORMS/ - ТАК (розуміє platform strategy)
├─ /03-TOOLS/ - НІ (не використовує AI tools)
├─ /04-CANNABIS/ - ТАК (industry knowledge)
└─ /05-TEMPLATES/ - ТАК (Content Plan template)

СТАНОК #4 (Script Generator):
├─ /00-CORE/ - ТАК (Arsenii style video)
├─ /01-FORMATS/ - ТАК (video formats)
├─ /02-PLATFORMS/ - ТАК (platform specs)
├─ /03-TOOLS/ - ТАК (HeyGen, VEO3 guides)
├─ /04-CANNABIS/ - Частково (terminology reference)
└─ /05-TEMPLATES/ - НІ (створює scripts, не XML)
```

---

## ⚡ MVP SCOPE: ЩО ВКЛЮЧЕНО / ВИКЛЮЧЕНО

### ✅ ВКЛЮЧЕНО В MVP

**Станки**:
1. ✅ B2B Content Strategist
2. ✅ MECE Analyzer
3. ✅ Cannabis Adapter
4. ✅ Script Generator (з вбудованою quality check)
5. ✅ Copy Generator (з вбудованою quality check)
6. ✅ Cloaking Specialist

**Features**:
- ✅ XML-based workflow
- ✅ Модульна Knowledge Base
- ✅ Multi-platform outputs (4 platforms)
- ✅ Arsenii style consistency
- ✅ Cannabis B2B adaptation
- ✅ Platform-specific cloaking
- ✅ Human review gates (5 points)
- ✅ Quality validation (вбудована в Generators)

**Capacity**:
- ✅ 2-4 pillars/month
- ✅ 120-240 pieces/month
- ✅ 15-20 min per piece average

### ❌ ВИКЛЮЧЕНО З MVP (Можливо Пізніше)

**Станки**:
- ❌ Quality Validator як окремий станок (вбудовано в Generators)
- ❌ MECE Pre-Processor
- ❌ Platform-Specific Personas

**Features**:
- ❌ Performance tracking dashboard
- ❌ Automated distribution
- ❌ Competitive intelligence system
- ❌ Source content library management system
- ❌ Batch processing automation

**Advanced**:
- ❌ A/B testing framework
- ❌ SEO optimization станок
- ❌ Engagement prediction
- ❌ Automated quality scoring system

**Rationale**: MVP фокусується на **core production workflow**. Optimization systems додаємо після validation що базовий завод працює.

---

## 🎯 SUCCESS CRITERIA ДЛЯ MVP

### MVP вважається успішним якщо:

**Functionality** ✅:
- [ ] Можна створити content plan за 30 min
- [ ] MECE генерує валідний ТЗ за 45-60 min
- [ ] Adapter додає cannabis context за 30 min
- [ ] Generators створюють 16 pieces за 2-3 години
- [ ] Cloaking виробляє platform versions за 20 min
- [ ] **TOTAL**: 1 pillar (16 pieces) за 4-5 годин

**Quality** ✅:
- [ ] Arsenii style consistency ≥ 8/10
- [ ] Cannabis relevance ≥ 9/10
- [ ] Platform specs дотримані
- [ ] XML структура валідна (no errors)
- [ ] Human review straightforward (<30 min total)

**Integration** ✅:
- [ ] Artifacts handoff smooth (copy/paste works)
- [ ] XML compatibility між станками
- [ ] Validation catches issues before review
- [ ] Аня може operate завод без Mr constant help

**Scalability** ✅:
- [ ] 2 pillars/month (120 pieces) - stable quality
- [ ] 4 pillars/month (240 pieces) - acceptable quality
- [ ] Review time reasonable (Аня <40h/month, Mr <20h/month)

---

## 📅 IMPLEMENTATION TIMELINE

### 4-Week MVP Build

```
┌─────────────────────────────────────────────────────┐
│ WEEK 1: STRATEGIC LAYER                            │
├─────────────────────────────────────────────────────┤
│ Day 1-2:  Research глибинне для артефактів         │
│           ├─ Arsenii style analysis                │
│           ├─ Platform specifications               │
│           └─ Content strategy frameworks           │
│                                                     │
│ Day 3-4:  Build станок #1 (Content Strategist)    │
│           ├─ Custom instructions                   │
│           ├─ KB setup                              │
│           └─ Content Plan template                 │
│                                                     │
│ Day 5:    Test станок #1                           │
│           ├─ Create 2 test content plans           │
│           ├─ Validate output quality               │
│           └─ Iterate instructions                  │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ WEEK 2: RESEARCH & ADAPTATION                      │
├─────────────────────────────────────────────────────┤
│ Day 1-3:  Build станок #2 (MECE Analyzer)         │
│           ├─ Custom instructions (complex)         │
│           ├─ ТЗ template (XML)                     │
│           └─ Source content handling               │
│                                                     │
│ Day 4-5:  Build станок #3 (Cannabis Adapter)      │
│           ├─ Custom instructions                   │
│           ├─ Cannabis KB files                     │
│           └─ Adapted ТЗ template                   │
│                                                     │
│ Day 5:    Integration test #2 + #3                │
│           ├─ Full pipeline test (ТЗ → Adapted)    │
│           └─ XML handoff validation                │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ WEEK 3: CONTENT GENERATION                         │
├─────────────────────────────────────────────────────┤
│ Day 1-3:  Build станок #4 (Script Generator)      │
│           ├─ Custom instructions                   │
│           ├─ Video format templates (5 types)      │
│           ├─ AI tools integration guides           │
│           └─ Validation process                    │
│                                                     │
│ Day 4-5:  Build станок #5 (Copy Generator)        │
│           ├─ Custom instructions                   │
│           ├─ Text format templates (5 types)       │
│           └─ Validation process                    │
│                                                     │
│ Day 5:    Test Generators                          │
│           ├─ Generate 16 pieces from test ТЗ       │
│           └─ Quality validation                    │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ WEEK 4: OPTIMIZATION & TESTING                     │
├─────────────────────────────────────────────────────┤
│ Day 1-2:  Build станок #6 (Cloaking)              │
│           ├─ Cloaking dictionary (50+ terms)       │
│           ├─ Platform levels                       │
│           └─ Custom instructions                   │
│                                                     │
│ Day 3-4:  FULL SYSTEM TEST                        │
│           ├─ Real pillar: "FB Ads for Cannabis"   │
│           ├─ Full workflow start to finish         │
│           ├─ 16 pieces production                  │
│           ├─ Time tracking                         │
│           └─ Quality assessment                    │
│                                                     │
│ Day 5:    Optimization & Documentation            │
│           ├─ Fix bottlenecks identified           │
│           ├─ Update instructions                   │
│           └─ Document workflows                    │
└─────────────────────────────────────────────────────┘

🚀 END OF WEEK 4: MVP READY FOR PRODUCTION
```

---

## 🔧 TECHNICAL STANDARDS

### Custom Instructions Format

**Всі станки використовують цей template**:

```markdown
# [СТАНОК NAME]

## ROLE
[Single sentence - хто ти]

## RESPONSIBILITIES
[Bullet list - що робиш]

## INPUT
[Що приймаєш - format + structure]

## PROCESS
[Step-by-step - як працюєш]
1. [Step 1]
2. [Step 2]
...

## KNOWLEDGE BASE
[Які файли використовуєш]
- Category 1: /path/to/files
- Category 2: /path/to/files

## OUTPUT FORMAT
[Що виробляєш - structure + example]

## VALIDATION
[Як перевіряєш якість]
☐ Check 1
☐ Check 2
☐ Check 3

## CRITICAL RULES
[Must-follow rules]
- Rule 1
- Rule 2
```

### XML Template Standards

**All XML має**:
- `<?xml version="1.0" encoding="UTF-8"?>` header
- Root element з version attribute
- Nested logical structure
- Human-readable formatting (indented)
- Comments для clarity

**Example**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<technical_specification version="1.0">
  <meta>
    <pillar_topic>Email Marketing for Cannabis</pillar_topic>
    <created_by>MECE Analyzer</created_by>
    <date>2025-11-15</date>
  </meta>
  
  <source_content>
    <!-- Synthesized raw content -->
  </source_content>
  
  <output_specifications>
    <!-- Platform-specific outputs -->
  </output_specifications>
</technical_specification>
```

---

## 📚 DELIVERABLES CHECKLIST

### Master Plan (Цей Документ)
- [x] Послідовність створення станків
- [x] Unified approach principles
- [x] Common vocabulary
- [x] Data flow diagrams
- [x] KB structure
- [x] MVP scope definition
- [x] Success criteria
- [x] Timeline

### Індивідуальні Плани (6 Станків)
- [ ] СТАНОК #1: B2B Content Strategist Plan
- [ ] СТАНОК #2: MECE Analyzer Plan
- [ ] СТАНОК #3: Cannabis Adapter Plan
- [ ] СТАНОК #4: Script Generator Plan
- [ ] СТАНОК #5: Copy Generator Plan
- [ ] СТАНОК #6: Cloaking Specialist Plan

**Кожен план містить**:
- Роль та відповідальності
- INPUT/OUTPUT specs
- KB structure (файли під цей станок)
- План глибинних досліджень
- Custom Instructions (повний текст)
- Templates (XML/Markdown)
- Validation process
- Testing scenarios
- Integration points

---

## 🚀 NEXT STEPS

### Для Mr:
1. ✅ Review цей Master Plan
2. ✅ Approve підхід та послідовність
3. ✅ Готовий до отримання 6 індивідуальних планів

### Для Мене (Claude):
1. ⏳ Створюю 6 детальних планів станків
2. ⏳ Кожен plan = окремий файл (ready для нового чату)
3. ⏳ Все в unified format та terminology

### Для Аня:
1. 🔜 Отримає індивідуальні плани
2. 🔜 Почне implementation (1 станок = 1 чат)
3. 🔜 Builds MVP за 4 тижні

---

**MASTER PLAN STATUS**: ✅ COMPLETE  
**READY FOR**: Individual Station Plans Creation

