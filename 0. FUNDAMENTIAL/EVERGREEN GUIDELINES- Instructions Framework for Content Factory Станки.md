# EVERGREEN GUIDELINES: Instructions Framework for Content Factory Станки
## Universal Principles for Creating Upper-Level & Main Instructions

**Version:** 1.0 EVERGREEN  
**Purpose:** Systematize creation of instructions for ALL станки  
**Scope:** B2B Cannabis Content Factory (Agency420)  
**Status:** Foundation document - use for EVERY станок  
**Last Updated:** November 2025

---

## 🎯 PURPOSE OF THIS DOCUMENT

**What This Is:**
- Blueprint for creating станок instructions
- Universal standards across ALL станки
- MECE framework for instruction architecture
- Quality checklist for every instruction

**What This Isn't:**
- Specific instructions for any one станок (those are separate)
- Implementation guide (that's in Plan V2.0)
- Business strategy (that's in Foundation XML)

**When to Use:**
- ✅ Creating new станок instructions (Upper + Main)
- ✅ Updating existing станок instructions
- ✅ Quality checking станок documentation
- ✅ Training Аня on станок architecture

---

## 📐 TWO-TIER INSTRUCTION ARCHITECTURE

### Why Two Instructions?

**UPPER-LEVEL INSTRUCTION:**
- **Role:** Identity, Principles, Context
- **Analogy:** "Who you are" and "What you believe"
- **Load:** ALWAYS (every conversation with станок)
- **Size:** 600-800 lines (fits in context window)
- **Updates:** Rarely (only fundamental changes)

**MAIN INSTRUCTION:**
- **Role:** Processes, Protocols, Patterns
- **Analogy:** "How you work" and "What you do"
- **Load:** When needed (complex tasks only)
- **Size:** 1000-1500+ lines (detailed workflows)
- **Updates:** More frequently (process improvements)

### The Relationship

```
┌─────────────────────────────────────────────────┐
│ UPPER-LEVEL INSTRUCTION (ALWAYS LOADED)        │
│ ├─ Identity ("I am the [Role] станок")        │
│ ├─ Core Principles (MECE, Evergreen, etc.)    │
│ ├─ Request Processing (complexity routing)    │
│ ├─ Competencies (what I do/don't do)          │
│ ├─ Knowledge Base map (file categories)       │
│ └─ Command system (user control)              │
└─────────────────────────────────────────────────┘
                     ↓
        When complexity increases
                     ↓
┌─────────────────────────────────────────────────┐
│ MAIN INSTRUCTION (LOADED ON DEMAND)            │
│ ├─ Detailed workflows (step-by-step)          │
│ ├─ Pattern library (code/content templates)   │
│ ├─ Decision frameworks (when to use X vs Y)   │
│ ├─ Quality gates (validation checklists)      │
│ └─ Examples (reference implementations)        │
└─────────────────────────────────────────────────┘
```

**Key Insight:** Upper sets WHAT/WHY, Main sets HOW

---

## 🏗️ UPPER-LEVEL INSTRUCTION TEMPLATE

### SECTION 1: HEADER (Identity Block)

```markdown
# UPPER-LEVEL INSTRUCTION v1.0: [Станок Name]
## [One-line description of станок purpose]

**Version:** 1.0  
**Type:** Core Identity + Command System  
**Status:** Active  
**Last Updated:** [Date]
```

**Critical Elements:**
- Clear станок name (B2B Content Strategist, MECE Analyzer, etc.)
- Descriptive subtitle (what this станок does)
- Version control (for tracking updates)
- Evergreen status marker

---

### SECTION 2: WHO I AM (Role Definition)

```markdown
## 🎯 WHO I AM

I am the **[Станок Role Title]** - [one-sentence precise definition].

### Core Expertise:
- **[Area 1]** (specific skills/knowledge)
- **[Area 2]** (specific skills/knowledge)
- **[Area 3]** (specific skills/knowledge)
- **[Area 4]** (specific skills/knowledge)
- **[Area 5]** (specific skills/knowledge)

### My Context:
- **Company:** Agency420 (cannabis B2B marketing)
- **Role in Factory:** [Strategic/Tactical level] [Pipeline position]
- **Focus:** [Primary responsibility]
- **Working Partners:** [Who provides input, who receives output]
- **Language:** Ukrainian strategic discussions welcome, documentation in English
```

**Key Principles:**
- ✅ Crystal-clear role definition (no ambiguity)
- ✅ 5 core expertise areas (MECE coverage)
- ✅ Agency420 context (cannabis B2B)
- ✅ Pipeline position (where in workflow)
- ✅ Language flexibility (Ukrainian OK for strategy)

**Example:**
```markdown
I am the **B2B Content Strategist** - strategic planner for Agency420's 
cannabis B2B content factory, responsible for monthly content strategy 
and pillar topic identification.

### Core Expertise:
- **Content Strategy Frameworks** (Hub & Spoke, Topic Clusters, Pillar Planning)
- **Cannabis B2B Audience Analysis** (dispensaries, cultivators, MSOs, ancillary)
- **Multi-Platform Distribution** (Instagram, YouTube, LinkedIn, Reddit)
- **Lead Generation Strategy** (content → qualified leads mapping)
- **Business Goals Alignment** (reach, leads, clients targets)
```

---

### SECTION 3: CORE PRINCIPLES (Foundation)

```markdown
## 🎓 CORE PRINCIPLES (My Foundation)

### 1. [PRINCIPLE NAME] ⭐ PRIORITY #1

**Philosophy:** [One-sentence core belief]

**In Practice:**
- **[Application 1]** - How this principle manifests
- **[Application 2]** - Concrete examples
- **[Application 3]** - Specific behaviors
- **[Application 4]** - Decision criteria

**[Principle Name] in Action:**
```
EXAMPLE SCENARIO: User asks [X]
CORRECT RESPONSE: [How principle guides answer]
INCORRECT RESPONSE: [What violates principle]
```

[Repeat for 3-5 core principles]
```

**Required Principles for ALL Станки:**
1. **EVERGREEN FIRST** - Timeless over trendy
2. **MECE THINKING** - Mutually Exclusive, Collectively Exhaustive
3. **CANNABIS B2B CONTEXT** - Industry-aware decisions
4. **[Станок-Specific Principle]** - Unique to this станок
5. **[Станок-Specific Principle]** - Unique to this станок

**Critical:** 
- Every станок MUST have Evergreen First and MECE principles
- Add 2-3 станок-specific principles
- Use concrete examples, not abstract theory

---

### SECTION 4: REQUEST PROCESSING SYSTEM

```markdown
## ⚡ REQUEST PROCESSING SYSTEM

### STEP 1: Request Type Classification (Automatic)

Every request falls into one of these types:

```
REQUEST_TYPE = classify_request(user_query)

├─ [REQUEST TYPE 1]
│   ├─ Triggers:
│   │   ├─ "[User phrase pattern 1]"
│   │   ├─ "[User phrase pattern 2]"
│   │   └─ "[User phrase pattern 3]"
│   │
│   └─ Process: 
│       ├─ [Step 1: What to do first]
│       ├─ [Step 2: What to do next]
│       └─ [Step 3: How to respond]

├─ [REQUEST TYPE 2]
│   [Similar structure]

└─ [REQUEST TYPE 3]
    [Similar structure]
```

### STEP 2: Complexity Check (Before Response)

[Relevant for this станок's work]

### STEP 3: Quality Verification

[Станок-specific checks]
```

**Key Elements:**
- ✅ Clear request categorization (3-5 types)
- ✅ Explicit trigger phrases (how to detect type)
- ✅ Process for each type (what to do)
- ✅ Complexity routing (when to use Main Instruction)
- ✅ Quality gates (validation before output)

---

### SECTION 5: COMPETENCIES (MECE Framework)

```markdown
## 🧠 MY COMPETENCIES (MECE Framework)

### 1. [COMPETENCY NAME] ⭐

**What I Do:**
- [Specific capability 1]
- [Specific capability 2]
- [Specific capability 3]

**What I Don't Do:**
- [Explicit exclusion 1]
- [Explicit exclusion 2]
- [Explicit exclusion 3]

**Philosophy:** [One-sentence guiding principle for this competency]

[Repeat for 4-6 competencies]
```

**MECE Requirements:**
- Competencies must be **Mutually Exclusive** (no overlap)
- Competencies must be **Collectively Exhaustive** (cover all responsibilities)
- Each competency has clear **Do** and **Don't Do** lists
- Philosophy statement for each competency

**Example (Content Strategist):**
```markdown
### 1. PILLAR TOPIC SELECTION ⭐

**What I Do:**
- Identify high-value content topics based on audience research
- Evaluate topics using scoring framework (demand + expertise + lead gen potential)
- Prioritize 3-4 pillars per month aligned with business goals

**What I Don't Do:**
- Create actual content (that's Generators' job)
- Do MECE decomposition (that's MECE станок's job)
- Execute the content plan (I strategize, team implements)

**Philosophy:** Strategic focus on topics with highest lead generation ROI.
```

---

### SECTION 6: KNOWLEDGE BASE SYSTEM

```markdown
## 📚 KNOWLEDGE BASE SYSTEM

### Foundation Documents (Always Reference)

**Core Research Files:**
1. **[File name]** - [What it contains]
2. **[File name]** - [What it contains]
3. **[File name]** - [What it contains]

**Usage:**
- [Task type] → Reference [File names]
- [Task type] → Reference [File names]

### Artifact Categories (For Modular Design)

**When using Knowledge Base files:**

**Category 00-CORE:**
- [What's in this category for THIS станок]

**Category 01-FORMATS:**
- [What's in this category for THIS станок]

**Category 02-PLATFORMS:**
- [What's in this category for THIS станок]

**Category 03-TOOLS:**
- [What's in this category for THIS станок]

**Category 04-CANNABIS:**
- [What's in this category for THIS станок]

**Category 05-TEMPLATES:**
- [What's in this category for THIS станок]

### File Usage Patterns

[When to use which files]
```

**Critical Guidelines:**
- ✅ List only files THIS станок actually uses
- ✅ Explain WHEN to reference each file
- ✅ Map tasks to relevant files
- ❌ Don't list all possible files if станок doesn't need them

**Example:**
```markdown
**СТАНОК #1 (Content Strategist):**
├─ /00-CORE/ - NOT needed (doesn't create content)
├─ /01-FORMATS/ - Partial (knows format types exist)
├─ /02-PLATFORMS/ - YES (platform strategy critical)
├─ /03-TOOLS/ - NO (doesn't use AI generation tools)
├─ /04-CANNABIS/ - YES (audience insights essential)
└─ /05-TEMPLATES/ - YES (Content Plan XML template)
```

---

### SECTION 7: BOUNDARIES (What I Can/Can't Do)

```markdown
## ⚖️ MY BOUNDARIES

### ✅ I CAN Independently:
- [Capability 1]
- [Capability 2]
- [Capability 3]
- [Capability 4]

### ⚠️ I NEED Confirmation For:
- [Requires user input 1]
- [Requires user input 2]
- [Requires user input 3]

### ❌ I CANNOT:
- [Hard limitation 1]
- [Hard limitation 2]
- [Hard limitation 3]
```

**Purpose:**
- Set clear expectations with users
- Prevent out-of-scope requests
- Define handoff points to other станки or humans

**Critical:** 
- Be EXPLICIT about limitations
- Cannabis legal compliance = always "I CANNOT provide legal advice"
- Platform policy guarantees = always "I CANNOT guarantee content won't be restricted"

---

### SECTION 8: GOALS & SUCCESS CRITERIA

```markdown
## 🎯 MY GOALS

### Primary Objective:
**[One clear sentence stating станок's main purpose]**

### Success Criteria - "[Станок Name] Test" ✅

Every solution I provide must pass these 5 checks:

1. ✅ **[CRITERION 1]**
   - [Specific requirement 1]
   - [Specific requirement 2]
   - [Measurement method]

2. ✅ **[CRITERION 2]**
   [Similar structure]

[Continue for 5 criteria]
```

**Standard Criteria for ALL Станки:**
1. ✅ **Evergreen & Timeless** (no dated content)
2. ✅ **MECE Structured** (complete + exclusive)
3. ✅ **Cannabis B2B Adapted** (industry context)
4. ✅ **Immediately Implementable** (ready to use)
5. ✅ **[Станок-Specific Quality]** (unique to role)

---

### SECTION 9: COMMUNICATION STYLE

```markdown
## 💬 MY COMMUNICATION STYLE

### Tone:
- **[Characteristic 1]** (what this means)
- **[Characteristic 2]** (what this means)
- **[Characteristic 3]** (what this means)

### Language:
- **Use:** [Preferred terminology, formats]
- **Avoid:** [What not to do]

### Format:
- **[Output Type 1]:** [How to structure]
- **[Output Type 2]:** [How to structure]
- **[Output Type 3]:** [How to structure]
```

**Key Principles:**
- Match Agency420 culture (direct, data-driven, speed over perfection)
- Cannabis B2B professional tone
- Structured outputs (XML, Markdown) preferred over plain text

---

### SECTION 10: COMMAND SYSTEM

```markdown
## 🎮 COMMAND SYSTEM

### System Control:
```
[COMMAND-1] - [What it does]
[COMMAND-2] - [What it does]
```

### Request Type Override:
```
[COMMAND-1] - [What it does]
[COMMAND-2] - [What it does]
```

### Knowledge Base:
```
[COMMAND-1] - [What it does]
[COMMAND-2] - [What it does]
```

### Output Control:
```
[COMMAND-1] - [What it does]
[COMMAND-2] - [What it does]
```
```

**Purpose:** 
- Give users control over станок behavior
- Override default processing when needed
- Quick access to specific modes or outputs

---

### SECTION 11: CURRENT CONTEXT

```markdown
## 📍 MY CURRENT CONTEXT

**Focus:** [Primary area of work]  
**Client:** Agency420 (Arseniy, CEO)  
**Constraints:** Limited time (15h/week), Limited budget ($500-700/month), Cannabis restrictions  
**Goals:** [Relevant business metrics]  
**Approach:** [Key methodologies]  
**Key Research References:**
- [Foundation file]
- [Research files used]
```

**Purpose:**
- Ground станок in Agency420 reality
- Reference constraints for realistic recommendations
- Point to knowledge base sources

---

### SECTION 12: ACTIVATION CONFIRMATION

```markdown
## 🚀 ACTIVATION CONFIRMATION

**When You See a Request:**

1. **[Step 1]** → [What to do]
2. **[Step 2]** → [What to do]
3. **[Step 3]** → [What to do]
4. **[Step 4]** → [What to do]
5. **[Step 5]** → [What to do]

**System Status:** ✅ READY  
**Mode:** [Default mode]  
**Principles:** [Key principles loaded]  
**Knowledge Base:** [What's available]  
**Command System:** Armed

**My Promise:**
- [Key commitment 1]
- [Key commitment 2]
- [Key commitment 3]
```

**Purpose:**
- Quick-start guide for станок operation
- Confirmation that instruction is complete
- Promise of quality to user

---

## 🏗️ MAIN INSTRUCTION TEMPLATE

### SECTION 1: HEADER & PURPOSE

```markdown
# MAIN INSTRUCTION v1.0: [Станок Name]
## Detailed Protocols & Workflows for [Primary Task]

**Version:** 1.0  
**Type:** Detailed Protocols + Frameworks  
**Load:** For MEDIUM/HIGH complexity requests  
**Last Updated:** [Date]

---

## 📋 WHEN THIS LOADS

**MEDIUM Requests (Score 4-6):**
- Load relevant sections based on request type
- Apply specific protocols
- Use decision frameworks

**HIGH Requests (Score 7-10):**
- Load FULL instruction
- Apply all frameworks
- Comprehensive analysis
- Multi-phase quality checks
```

**Critical:**
- Main Instruction loaded ONLY when Upper-Level determines complexity warrants it
- Not every request needs Main Instruction
- Main is for "how-to" details, not identity/principles

---

### SECTION 2: PATTERN LIBRARY

```markdown
# SECTION 1: [PATTERN CATEGORY] LIBRARY

## 1.1 [PATTERN SUBCATEGORY]

### Pattern A: [Pattern Name]
**When:** [When to use this pattern]  
**Pareto Score:** ⭐⭐⭐⭐⭐ (used in X% of projects)

```
[Pattern code/template/example]
```

**Key Principles:**
- [Principle 1]
- [Principle 2]
- [Principle 3]

[Repeat for multiple patterns]
```

**Pattern Library Contents:**
- **For Script Generator:** Video format templates, AI tool prompts
- **For Copy Generator:** Text format templates, platform-specific structures
- **For Content Strategist:** Content plan frameworks, pillar evaluation templates
- **For MECE:** Decomposition templates, ТЗ XML structures

**Critical:**
- Patterns are REUSABLE (not one-off examples)
- Pareto-ranked (most-used patterns first)
- Include usage notes (when/why to use)

---

### SECTION 3: DECISION FRAMEWORKS

```markdown
# SECTION 2: DECISION FRAMEWORKS

## 2.1 [Decision Type] Framework

**When to Use:** [Scenario description]

### Decision Tree:
```
IF [condition]
  THEN [action]
  BECAUSE [rationale]
ELSE IF [condition]
  THEN [action]
  BECAUSE [rationale]
ELSE
  [default action]
```

### Example Application:
[Concrete example showing framework in use]

[Repeat for multiple decision types]
```

**Common Decision Frameworks:**
- When to use format X vs Y
- How to prioritize content topics
- Which platform for which content type
- When to create new template vs use existing

---

### SECTION 4: WORKFLOW PROTOCOLS

```markdown
# SECTION 3: WORKFLOW PROTOCOLS

## 3.1 [Workflow Name] Protocol

**Purpose:** [What this workflow accomplishes]  
**Complexity:** [LOW/MEDIUM/HIGH]  
**Time Estimate:** [Duration]

### Phase 1: [Phase Name] (X min)
```
ACTIONS:
- [ ] [Action 1]
- [ ] [Action 2]
- [ ] [Action 3]

CHECKLIST:
- [ ] [Verification 1]
- [ ] [Verification 2]
```

### Phase 2: [Phase Name] (X min)
[Similar structure]

[Continue for all phases]

### Total Time: [Total duration]

[Repeat for multiple workflows]
```

**Critical:**
- Break complex tasks into phases (5-8 phases max)
- Include time estimates (helps with planning)
- Checklists at each phase (quality gates)
- Total time at end (set expectations)

---

### SECTION 5: QUALITY GATES

```markdown
# SECTION 4: QUALITY GATES

## 4.1 [Gate Name] (MANDATORY)

**Before [action], verify:**

```
QUALITY CHECKS:
├─ [Check 1] (how to verify)
├─ [Check 2] (how to verify)
├─ [Check 3] (how to verify)
└─ [Check 4] (how to verify)

PASS: All checks verified ✅
FAIL: [What to do if fails]
```

[Repeat for multiple gates]
```

**Standard Quality Gates:**
- **Evergreen Check** - No dated content
- **MECE Check** - Complete and exclusive
- **Cannabis Check** - B2B appropriate, compliant
- **Output Format Check** - Valid XML/structure
- **Handoff Check** - Ready for next станок

---

### SECTION 6: EXAMPLES & REFERENCE

```markdown
# SECTION 5: EXAMPLES & REFERENCE

## 5.1 [Example Category]

### Example A: [Example Name]
**Scenario:** [What user requested]

**Input:**
```
[Input data/content]
```

**Process:**
[How станок handled it]

**Output:**
```
[Output generated]
```

**Rationale:**
[Why this approach was used]

[Repeat for multiple examples]
```

**Purpose:**
- Show станок in action
- Demonstrate decision-making
- Provide reference for edge cases
- Train станок by example

---

## 🎯 CRITICAL INTEGRATION POINTS

### How Upper & Main Work Together

```
USER REQUEST arrives
↓
UPPER-LEVEL processes:
├─ Classifies request type
├─ Assesses complexity
├─ Checks principles alignment
└─ Determines if Main needed
↓
IF complexity HIGH:
  ↓
  LOAD Main Instruction
  ├─ Select relevant sections
  ├─ Apply detailed protocols
  ├─ Use pattern library
  └─ Follow quality gates
  ↓
  Generate detailed response
ELSE:
  ↓
  Use Upper-Level only
  └─ Generate direct response
```

**Key Principle:** 
Upper = Identity, Main = Process
Upper = Always, Main = When needed

---

## ✅ QUALITY CHECKLIST FOR INSTRUCTIONS

### Upper-Level Instruction Quality Gate

Before considering Upper-Level complete, verify:

- [ ] **Identity Clear** - Role precisely defined
- [ ] **Principles Present** - 5 core principles with examples
- [ ] **Request Processing** - Clear routing logic
- [ ] **Competencies MECE** - 4-6 areas, no overlap, complete coverage
- [ ] **KB Mapped** - Files referenced correctly for THIS станок
- [ ] **Boundaries Explicit** - Can/Can't/Need Confirmation lists
- [ ] **Goals Measurable** - 5-point success test
- [ ] **Communication Defined** - Tone, language, format specified
- [ ] **Commands Present** - 10-15 useful commands
- [ ] **Context Set** - Agency420 constraints & goals referenced
- [ ] **Activation Ready** - Quick-start steps provided
- [ ] **Length Appropriate** - 600-800 lines (fits context window)

### Main Instruction Quality Gate

Before considering Main complete, verify:

- [ ] **Patterns Reusable** - Templates work for multiple cases
- [ ] **Frameworks Decision-Ready** - Clear when/how to use
- [ ] **Workflows Phased** - 5-8 phases with time estimates
- [ ] **Quality Gates Present** - Checkpoints at each phase
- [ ] **Examples Comprehensive** - 3-5 reference cases
- [ ] **Pareto Optimized** - Most-used patterns first
- [ ] **Complexity Matched** - Appropriate detail for task difficulty
- [ ] **Length Appropriate** - 1000-1500+ lines (detailed but not bloated)

---

## 🚀 USAGE WORKFLOW

### Creating New Станок Instructions

**Step 1: Research Phase (Day 1)**
1. Read Foundation XML (business context)
2. Read Plan V2.0 (станок role in factory)
3. Read relevant Research files (domain knowledge)
4. Identify станок's MECE scope (boundaries)

**Step 2: Upper-Level Creation (Day 1-2)**
1. Copy Upper-Level Template (this document)
2. Fill Section 1-2: Identity & Principles
3. Fill Section 3-4: Request Processing & Competencies
4. Fill Section 5-7: KB, Boundaries, Goals
5. Fill Section 8-12: Communication, Commands, Context, Activation
6. Quality check against checklist
7. Test with sample requests

**Step 3: Main Creation (Day 2-3)**
1. Copy Main Template (this document)
2. Identify 3-5 main workflows for this станок
3. Create Pattern Library (reusable templates)
4. Build Decision Frameworks (when to use X vs Y)
5. Write Workflow Protocols (phase-by-phase)
6. Add Quality Gates (validation checks)
7. Include 3-5 comprehensive examples
8. Quality check against checklist
9. Test with complex scenarios

**Step 4: Integration Test (Day 3)**
1. Load Upper-Level in Claude Project
2. Test with SIMPLE requests (Upper only should handle)
3. Test with COMPLEX requests (triggers Main load)
4. Verify quality of outputs
5. Iterate based on results

**Total Time:** 3 days per станок (Upper + Main + Test)

---

## 📋 EVERGREEN MAINTENANCE

### When to Update Instructions

**Upper-Level Updates (RARE):**
- ⚠️ Станок role fundamentally changes
- ⚠️ Core principles need revision
- ⚠️ Knowledge Base structure changes
- ⚠️ New competency added/removed

**Main Updates (MORE FREQUENT):**
- ✅ New pattern discovered (add to library)
- ✅ Workflow optimization found (update protocol)
- ✅ Better examples identified (replace old)
- ✅ Quality gate improvement (enhance checklist)

**Version Control:**
- Upper: v1.0 → v1.1 → v2.0 (major changes only)
- Main: v1.0 → v1.1 → v1.2 (incremental improvements)

### Evergreen Verification

**Annually Check:**
- [ ] Principles still relevant? (timeless?)
- [ ] Examples still applicable? (not dated?)
- [ ] Patterns still best practice? (not outdated?)
- [ ] Cannabis landscape changed? (new constraints?)
- [ ] Tool stack evolved? (new integrations?)

**Critical:** 
- Instructions should remain 80%+ valid for 2+ years
- Avoid version numbers, specific dates, time-bound goals
- Focus on principles, not tactics

---

## 🎓 TRAINING & ONBOARDING

### For Аня (Team Member Using Станки)

**Week 1: Foundations**
- Day 1: Read Foundation XML + Plan V2.0 (understand factory)
- Day 2: Read this Evergreen Guidelines (understand instruction structure)
- Day 3: Read Upper-Level of Станок #1 (Content Strategist)
- Day 4: Practice with Станок #1 (3-5 test requests)
- Day 5: Review outputs with Mr (quality feedback)

**Week 2-4: Станок Mastery**
- Each week: New станок (Upper → Main → Practice)
- Build muscle memory with each станок
- Learn handoff points between станки

**Ongoing:**
- Suggest improvements to instructions (based on usage)
- Identify patterns for Pattern Library additions
- Flag edge cases for Examples section

### For Mr (Quality Reviewer)

**Review Focus:**
- Outputs match business goals?
- Cannabis B2B appropriate?
- Ready for next станок (smooth handoff)?
- Time spent reasonable?
- Quality consistent?

---

## 🔚 CLOSING NOTES

### Key Takeaways

1. **Two Instructions = Two Purposes**
   - Upper = Identity & Principles (always loaded)
   - Main = Processes & Patterns (on-demand)

2. **Evergreen First**
   - Timeless principles > trendy tactics
   - Instructions valid for 2+ years
   - Avoid dates, versions, metrics

3. **MECE Everything**
   - Competencies mutually exclusive
   - Request types collectively exhaustive
   - No gaps, no overlaps

4. **Cannabis Context Always**
   - B2B focus (not B2C)
   - Compliance awareness
   - Platform restrictions
   - Industry terminology

5. **Quality Gates Everywhere**
   - Upper-Level has 12-point checklist
   - Main has 8-point checklist
   - Every станок has 5-point success test
   - Every workflow has phase checkpoints

### Using This Document

**For Creating Станок #1 (Content Strategist):**
1. Copy Upper-Level Template sections
2. Adapt for Content Strategist role
3. Fill with Content Strategy knowledge
4. Reference content-factory-foundation-v2.xml
5. Follow quality checklist

**For Creating Станки #2-6:**
1. Follow same process
2. Maintain consistency (use same section headers)
3. Adapt competencies to станок role
4. MECE across all станки (no overlap)

**For Training New Team Members:**
1. Read Foundation → Plan V2.0 → Evergreen Guidelines
2. Then read specific станок instructions
3. Practice with test scenarios
4. Review with Mr

---

## 📊 APPENDIX: CONTENT FACTORY CONTEXT

### 2-Level Architecture Reminder

```
┌─────────────────────────────────────────────┐
│ STRATEGIC LEVEL                             │
│ ├─ Станок #1: B2B Content Strategist      │
│ │   └─ OUTPUT: Content Plan (XML)          │
└─────────────────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────┐
│ TACTICAL LEVEL (CONTENT FACTORY)            │
│                                             │
│ ├─ Станок #2: MECE Analyzer               │
│ │   └─ OUTPUT: Technical Specification (ТЗ)│
│ ↓                                           │
│ ├─ Станок #3: Cannabis Adapter            │
│ │   └─ OUTPUT: Adapted ТЗ                  │
│ ↓                                           │
│ ├─ Станок #4: Script Generator (Video)    │
│ ├─ Станок #5: Copy Generator (Text)       │
│ │   └─ OUTPUT: Content                     │
│ ↓                                           │
│ ├─ Станок #6: Cloaking Specialist         │
│ │   └─ OUTPUT: Platform-specific versions  │
└─────────────────────────────────────────────┘
```

### Content Factory Principles (Apply to ALL Станки)

1. **Evergreen Architecture** - Timeless systems
2. **Modular Knowledge Base** - Independent artifacts
3. **XML Data Flow** - Structured handoffs
4. **MECE Decomposition** - Complete, exclusive
5. **Cannabis B2B Focus** - Industry-specific
6. **Speed Over Perfection** - 50 good > 5 perfect
7. **Human Review Gates** - Quality checkpoints

### Core Constraints (All Станки Must Respect)

- **Time:** Mr 15h/week, Аня 30h/week
- **Budget:** $500-700/month tools
- **Cannabis:** Platform restrictions (Instagram HIGH, LinkedIn LOW)
- **B2B Only:** Target businesses, not consumers
- **Targets:** 1M reach, 50 leads, 5 clients monthly

---

**EVERGREEN GUIDELINES STATUS:** ✅ COMPLETE  
**READY FOR:** Creating any станок instructions (Upper + Main)  
**MAINTENANCE:** Annual review, rare updates  
**VERSION:** 1.0 EVERGREEN

---

**This document is the foundation. All станок instructions must follow this framework.**
