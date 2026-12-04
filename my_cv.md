# Disney HM Interview: Model Answers (homework file)
### Sr Product Software Engineer, Full Stack · Pixie & Pulse · Fri Dec 4

> How to use: learn the **structure** of each answer first (the memory skeletons), then say it in your own words.
> Read the **★ Golden rules** first: flow with bridges, intro = big picture, each story once, only public facts.
> Full background research is in `disney-hm-prep.md`.

---

## 0. Background in 60 seconds (what you should know)

- **Disney:** mission *"to entertain, inform and inspire people around the globe through the power of unparalleled storytelling."* Three segments: Disney Entertainment (studios, Disney+, Hulu, ABC), ESPN, Disney Experiences (parks, cruises). CEO **Josh D'Amaro** since March 2026; he wants Disney+ to be the company's **"digital centerpiece."**
- **Right now:** Disney+ and Hulu become **one app in December 2026** · ESPN streams **direct to consumers**, many people buy the **Trio bundle** · ESPN's **first Super Bowl, Feb 2027**, also on Disney+ · streaming profit more than doubled last quarter.
- **Pixie & Pulse:** the **internal** analytics platform for Disney+, Hulu and ESPN. Users are Disney employees: analysts, product, marketing, finance, executives. Not B2B or B2C.
- **How the data probably flows** *(my estimate, not public; don't quote it as fact)*: app events (sign-up, play, ad) → streaming pipelines → data warehouse (Snowflake/Databricks) → semantic layer (metric definitions) → Pixie & Pulse services (query, aggregate, cache) → API → React dashboards.
- **Where it's going:** **speed** (caching, batching, progressive rendering) · **trust** (one definition per metric, CI checks) · **config instead of code** · **AI** (dashboards from plain English, AI insights reviewed by a person).
- **Culture:** big company, many stakeholders, quality and care, pride in the brand, responsible AI; tech roles often 4 days a week in the office.

---

## ★ Golden rules for every answer (from our practice sessions)
1. **Flow, not facts.** Each sentence leads to the next. End each part on an idea that the **next part picks up** (a "bridge"). Never throw a number or fact without a reason for it.
2. **The intro is the big picture.** "Tell me about yourself" = the range of your experience, **no single story, no numbers**. Stories come later.
3. **Use each story once.** If you already told it, refer back in one line ("the accounts table I mentioned") and go deeper or use a different story (see the map below).
4. **Only say what's public, or what you know.** The only public information about Pixie & Pulse is the **job posting**. Say *"From the job description, I understand…"*, never present guesses as facts.
5. **Answer first · ~90 sec · ⏹ STOP · hand back.**

### Story map (which story goes where)
| Question | Story to use |
|---|---|
| Tell me about yourself | **None.** Overview of themes only |
| Your responsibilities / current role (Q3) | **None.** Your role + the application and its data (§3) |
| Why Disney | **Accounts table, 7–12 s → ~3 s** (short, one sentence of "how") |
| Performance / slow dashboard | **Accounts table, in depth** ("the table I mentioned, here's how"): DevTools, skeleton, chunks, in-memory cache vs Redis |
| Architecture / technical side of your project (§10b) | **None.** Layer by layer; if asked for a challenge → **the migration** |
| Hardest problem / big technical decision | **Security gate → full migration** (React 19, Vite, 3,000 tests) |
| Unclear problem, end to end | **Portfolio module, 2020** (reverse engineering, definition of ready) |
| Correct numbers | **Reporting flow + preferences incident** |
| Disagreement | **Report designer, this year** |
| Mistake | **Luxoft Poland, pushing new tech** |
| Mentoring | **Junior → senior** |
| AI | **Report designer POC** (AI + Figma MCP → whole UI in a couple of months → approved) + spec-driven migration + team AI tooling + VehiWheel agents |

---

## 1. "Tell me about yourself" ✅ final version · ~90 sec
**Structure: who I am → the platform → why it's demanding → what I do about it → where I came from → where I'm going.**
Each part leads to the next. **No single story, no numbers here.** Those come later.

### Memory skeleton
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **Who I am** | senior full-stack engineer · **10+ years** | → where I work now |
| 2 | **The platform** | **since 2020, Luxoft, New York** · global investment bank · **wealth-management platform** · advisors analyze client accounts, generate portfolio reports | → "so it's a big enterprise application with a lot of data…" |
| 3 | **Why it's demanding** | **numbers must be right** · **screens must be fast** · advisors work in it **all day** | → "that's shaped most of my work there" |
| 4 | **What I do** | **React + TypeScript** front end · **Java Spring Boot** services · led **performance work on the heaviest screens** · drove the **migration to modern React** when **security requirements blocked releases** · brought **AI tooling** into how we build (**specs, tests, UI prototypes**) · **tech lead, crew of 3–4** | → where I came from |
| 5 | **Where I came from** | **Krakow, same client**: Ext JS → React · earlier **PhD research in Python** | → where I'm going |
| 6 | **Where I'm going** | bring that experience to **a bigger scale** · analytics platform for **Disney+, Hulu and ESPN** | ⏹ STOP |

### Full version
> "I'm a senior full-stack engineer with over 10 years of experience.
> Since 2020, I've been at Luxoft in New York, working for a global investment bank on its wealth-management platform. Financial advisors use it every day to analyze their clients' accounts and generate portfolio reports. So it's a big enterprise application with a lot of data, and that makes two things critical: the numbers have to be right, and the screens have to be fast, because advisors work in it all day.
> That's shaped most of my work there. I build the React and TypeScript front end and the Java Spring Boot services behind it. I've led performance work on our heaviest screens, I drove the platform's migration to modern React when security requirements blocked our releases, and I've brought AI tooling into how we build, from specifications and tests to whole UI prototypes. Today I'm also the tech lead for a crew of three to four developers.
> Before that, I worked in Krakow for the same client, rebuilding older Ext JS apps in React, and earlier I did research in Python during a PhD.
> So now I'm looking for a product where I can bring that experience to a bigger scale, and an analytics platform for Disney+, Hulu and ESPN is exactly that kind of work."
> ⏹ STOP: *"Happy to go deeper on any part."*

**Why it works:** it's **one story**, not a list: the platform → why it's demanding → what you do about it → where you came from → where you're going. It **names your themes** (performance, migration, leadership) without spending a story, so the interviewer asks for details and you lead them to your best material.

---

## 2. "Why Disney? Why this team?" ✅ final version · ~90 sec
**Structure: what inspires me (Disney's scale + moment) → bridge: decisions depend on data → that's this role, and my world → proof → where the team is heading excites me → personal close.**

### Memory skeleton
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **What inspires me** | **scale + the moment** · Disney+, Hulu, ESPN reach **millions** · coming together: **one app, shared bundles, live sports streamed directly** · people constantly deciding **what's working, where to invest, how to grow** · *"decisions are only as good as the data behind them"* | → **"That's exactly where this role sits…"** |
| 2 | **This role + my world** | **"From the job description, I understand…"** analytics platform for **analysts and executives** across Disney+, Hulu, ESPN · my last **5 years**: advisors decide about **clients' money** from screens I build · two things matter: **right** and **fast** | → proof |
| 3 | **Proof** | main **accounts table 7–12 s → ~3 s** | → **"And the direction of the team excites me…"** |
| 4 | **Where they're heading** | **AI insights with human review** · I built the same pattern: AI output **validated and approved by a person** before publishing | → personal |
| 5 | **Personal close** | **NHL on ESPN** · building the tools behind something **I actually use** | ⏹ STOP |

### Full version
> "What inspires me about Disney is the scale, and the moment it's in. Disney+, Hulu and ESPN reach millions of people, and right now they're coming closer together: one app, shared bundles, live sports streamed directly. Behind all of that, people are constantly deciding what's working, where to invest, and how to grow. And those decisions are only as good as the data behind them.
> **That's exactly where this role sits, and it's where I feel at home.** From the job description, I understand this team builds the analytics platform that analysts and executives use across Disney+, Hulu and ESPN. For the last five years, that's been my world too. On our wealth-management platform, advisors make decisions about their clients' money from the screens I build. So I've learned that two things matter most: the numbers have to be right, and they have to be fast. For example, our main accounts table took 7 to 12 seconds to load, and I brought it down to about 3.
> **And the direction of the team excites me just as much.** The posting talks about AI insights with human review, and I've built that same pattern in my own product: AI output that's validated and approved by a person before anything is published.
> **And on a personal note,** I watch NHL on ESPN, so I'd be building the tools behind something I actually use."
> ⏹ STOP

**Why it works:** the bolded phrases are the **bridges**. Each one picks up the last idea and carries it forward: **decisions → data → you → your proof → their direction → personal**.
**Avoid:** "strong brand, high standards, great reputation" (every candidate says it) · presenting guesses about Pixie & Pulse as facts · mentioning money · listing skills.
**➕ If they ask more about AI at work:** "At the bank, I used AI tooling with our Figma designs to build almost the whole UI of a new report designer in a couple of months, as a proof of concept. It convinced the stakeholders, who had expected it to take years, and the product was approved." *(Full story: §12a.)*
**If they ask "Why does the Disney+/Hulu merge matter to analytics?":** "Combining services makes the questions harder: how you count one subscriber across three services, or how a live event like the Super Bowl moves the numbers in real time. Leaders need one trusted answer, quickly."

---

## 3. "What do you do in your current role? What are your responsibilities?" ✅ final version
**Structure: my role → the whole development lifecycle, in one block → bridge → the application (what it is, its data, what users do, the back end) → what I build in it → ⏹ STOP.**
At least **half** of the answer is about **the application and its data**. That's what makes your role concrete.

### Understanding version: your facts
**Your role (the opening):**
- Title **Senior Software Developer**, plus **crew lead for 3–4 developers** in a product pod (PO, manager, BA, QA, devs).
- You own features **across the full development lifecycle**. You're not the formal product owner, but you own the **technical side of every feature, from the first requirement to production**:
  1. **bring in all the requirements** from the **product owner** (how they want the app to work) and gather the knowledge; clarify gaps with **BAs**
  2. run the **meetings and discussions** around them: you bring your **constraints, observations, risks and recommendations**, and they're merged with the business requirements
  3. **pre-define the rules** of the feature and agree on **the set of acceptance criteria, our definition of done**, so everyone knows what "finished" means before development starts
  4. only then: **knowledge transfer** to the crew → **grooming** → **estimation** → development
  5. **daily stand-ups**: blockers, problems, observations
  6. new questions found after grooming → **extra sync-ups with the business**
  7. your own end-to-end checks → **demo to the POs** → **QA** full tests → release
  8. **maintenance and production support**

**The application (the bigger part):**
- A **wealth-management platform** for a global investment bank. **Financial advisors** use it every day to manage their clients' wealth and prepare reports for them.
- **The data hierarchy:** **relationships → clients → accounts → sleeves** (extra rows on some accounts). Hundreds of relationships, many clients and accounts each.
- **The main screen:** one big **AG Grid table** with **FA ID, market value, benchmarks, performance over multiple time periods**; views **by account, by relationship, by wealth view**; **saved user preferences**. Values are read-only; advisors select, they don't edit.
- **Report building:** pick accounts → choose from **~30 report types, ~20 exhibits, ~50 customizations each** → templates, benchmark creation, preview → **generate now or schedule**.
- **Behind it:** **Java Spring Boot** services combine data from **several sources**:
  - **third-party data providers**
  - **our own PostgreSQL database**, where much of the core data lives
  - **the batch database**, where overnight batch jobs **pre-build and store data** so it's ready in the morning

  They **aggregate and calculate**, apply every **customization**, and fill **JasperReports layouts** → PDF. Heavier jobs run as **overnight / weekend batches**, with a monitoring dashboard.
- **New this year:** a **report designer**: canvas with drag and drop, widgets (tables, charts, text), tables with their own columns, rows and nested levels.
- **What you build in it:** the **React/TypeScript** screens (accounts table, report builder, report designer) and the **Java services** (data retrieval, processing, report generation flow, scheduling).

### Memory skeleton
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **My role** | Senior Software Developer + **crew lead, 3–4 devs** · **own features across the whole lifecycle** | → "It starts before any code." |
| 2 | **The whole lifecycle (one block)** | **bring in requirements** from the PO → **meetings/discussions** with PO + BAs → **what I shape:** what the feature does + **how advisors see it** · **which data + where it comes from** · **business rules + edge cases** · **constraints** (performance, security) → my **risks, recommendations**, **question list** back to the business → **pre-define rules** + agree **acceptance criteria / definition of done** → crew: **grooming, estimation** → **daily stand-ups**, blockers → new questions → **sync back with the business** → development → **demo to POs** → **QA** → **release** → **production support** | → "Let me describe the platform, because that's what all this work is for." |
| 3 | **The application** | **wealth-management platform**, global bank · **financial advisors** · manage clients' wealth, prepare reports | → "The data is…" |
| 4 | **The data** | hierarchy: **relationships → clients → accounts → sleeves** · main table: **market value, benchmarks, performance periods** · views by account / relationship · **saved preferences** | → "From there, they build reports." |
| 5 | **Reports + back end** | **~30 report types, ~20 exhibits**, customizations, templates · **generate now or schedule** · data from **providers + our PostgreSQL + the batch DB** → aggregate → **Jasper layouts** · new **report designer**, which **started as my AI-built POC** (Figma → UI in a couple of months → approved) | → "And I build across that whole chain myself." |
| 6 | **What I build** | **React screens** + **Java services** | ⏹ STOP |

### Interview version (~2 min)
> "My title is Senior Software Developer, and on top of that I'm the crew lead for three to four developers in our product pod. In practice, I own our features across the whole development lifecycle.
> **It starts before any code.** I bring in the requirements from the product owner, and we work through them in meetings with the product owner and BAs. That's where I shape the feature: what exactly it should do and how advisors should see it on screen, which data it needs and where that data comes from, the business rules and the edge cases, and the technical constraints, like performance and security. I add my risks and recommendations, and when something isn't clear, I bring a list of questions back to the business. Together we pre-define the rules of the feature and agree on the acceptance criteria, our definition of done, so everyone knows what 'finished' means. Then I take it to my crew. We groom and estimate together, I run our daily stand-ups to catch blockers, and when new questions come up, I sync back with the business. Once it's built, I demo it to the product owners at the end of the sprint, QA runs the full tests, we release it, and my crew supports it in production.
> **Let me describe the platform, because that's what all this work is for.** It's the wealth-management platform of a global investment bank. Financial advisors use it every day to manage their clients' wealth and prepare reports for them.
> **The data is organized as a hierarchy:** relationships, then clients, then accounts, and some accounts have sleeves. On the main screen, advisors see all of it in one big table, with market value, benchmarks and performance over different time periods. They can view it by account or by relationship, and save their own preferences.
> **From there, they build reports.** They pick accounts, choose from about 30 report types and 20 exhibits, set the customizations, pick a template, and generate the report right away or schedule it. Behind that, our Java Spring services bring data together from several places: third-party providers, our own PostgreSQL database, and a batch database where overnight jobs pre-build data so it's ready in the morning. They aggregate it, apply every customization, and fill the Jasper report layouts. This year we also started a report designer, where advisors drag tables, charts and text onto a canvas. It began as my proof of concept: I used AI tooling with our Figma designs to build almost the whole UI in a couple of months, and that convinced the stakeholders to approve it.
> **And I build across that whole chain myself:** the React screens the advisors use, and the Java services behind them."
> ⏹ STOP

> 💡 **Flexible:** the lifecycle block (2) is the part you can **shorten or extend on the fly**. If time is short, say only *"I own our features from the requirements with the product owner, through grooming, development and the demo, to QA, release and production support"* and go straight to the platform.

**Why it works:** the **whole lifecycle stays together** in one block, then the application gives the interviewer a **clear picture** of what that work is for, so your role sounds **concrete, not generic** · the data hierarchy and report flow are **very close to Pixie & Pulse** (large nested data, configurable output) · it ends on **end-to-end ownership**.

---

## 3b. "Why are you leaving your current job?" ✅ final version
**Structure: a positive start (what I've built and grown into) → the one limit I can't change (the vendor model, said as a fact, not a complaint) → what I want next (own a product directly, grow two ways) → why this role fits → ⏹ STOP.**

### What the question is really asking
They want to know **why now**, and whether you're **running away from something** (a problem, a conflict) or **moving toward something**. A strong answer is **positive, calm and factual**, and its ending **points at them**. They also check: will you stay, or leave again in a year?

### Understanding version: your facts
- **History with this client:** you first worked on this bank's platform in **2017 from Krakow** (Luxoft Poland). Since **2020** you've been at **Luxoft in New York**, on-site with the same bank. *(Grid Dynamics, 2019–2020, sits in between, so don't say "eight years at the same company".)*
- **Growth so far:** from a regular developer to the **crew lead** of a small crew; you led the migration, the performance work, and the report designer POC that got a new product approved.
- **The limit (the real reason):** you're a **vendor consultant**. You're **allocated to one client team**, so your growth depends on that one team: **no move to new products (horizontal)** and **no formal lead role on the client side (vertical)**, even though you already do much of a lead's work.
- **What you want:** to join a company **directly**, own a **product long-term**, and grow **technically** (new, bigger problems) **and as a leader** (formal tech lead; open to managing a small group).
- **The second reason (only if asked):** compensation. As a vendor consultant your pay isn't aligned with a senior role on the market. **Never raise it yourself; never say your current salary.**

### Memory skeleton
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **Positive start** | great run at Luxoft · this bank's platform: **2017 from Krakow**, **since 2020 in New York** · grew **from developer to crew lead** | → "But there's one thing I can't change…" |
| 2 | **The limit** | **vendor consultant** · placed with **one client team** · **can't move to a new product** · **can't step into a formal lead role**, even when already doing much of that work | → "So now I want…" |
| 3 | **What I want** | join a company **directly** · a product that's **mine to own long-term** · grow **two ways**: technically + as a leader | → "That's what makes this role stand out…" |
| 4 | **Why this role** | product at **real scale** · across **Disney+, Hulu and ESPN** · **part of the team that owns it, not a vendor next to it** | ⏹ STOP |

### Interview version (~60 sec)
> "I've had a great run at Luxoft. I first worked on this bank's platform from Krakow back in 2017, and since 2020 I've been on it here in New York, growing from a developer into the tech lead of my crew.
> **But there's one thing about my situation I can't change:** I'm a vendor consultant. I'm placed with one client team, so my growth depends on that one team. I can't move to a new product, and I can't step into a formal lead role on the client side, even though I already do much of that work.
> **So now I want** to join a company directly, where the product is mine to own long-term, and where I can keep growing in two directions: technically, on new and bigger problems, and as a leader.
> **That's what makes this role stand out to me:** a product at real scale, used across Disney+, Hulu and ESPN, where I'd be part of the team that owns it, not a vendor working next to it."
> ⏹ STOP

**Why it works:** it opens with **gratitude and growth** (no complaint) · the reason is a **fact about the model**, not about people · it's **forward-looking** · it **ends on them**, which also answers "will you stay?": you're looking for long-term ownership.

### Likely follow-ups
- **"Is it about the money?"** → "It's part of it. As a vendor consultant, my compensation isn't fully aligned with a senior role in this market. But the main reason is ownership and growth." ⏹
- **"Couldn't Luxoft move you to another client?"** → "It could, but I'd still be a vendor, placed with someone else's team. I want to be part of the company that owns the product." ⏹
- **"Would you accept a counter-offer?"** → "No. My decision is about the model I work in, and a counter-offer doesn't change that." ⏹
- **"Why now?"** → "I've reached the ceiling of what the vendor role allows. I'm already doing lead-level work, and the next step has to be inside a product company." ⏹
- **"What kind of leadership role do you mean?" / "Where do you see yourself growing?"** → "Toward a formal tech lead or staff engineer role: leading people and the technical direction, while staying hands-on as an engineer. I enjoy both, and I don't want to stop writing code." ⏹
  *(Use only if asked. It keeps the main answer short. "Staff engineer" = senior individual-contributor leadership; it fits better than pure people management.)*

### Never say
"stagnation" · "my salary is low" / any number · "eight years at the same company" · anything negative about Luxoft, the bank or your manager · "I'm just looking for new opportunities" (too generic).

---

## 4. "What do you know about our platform?" ✅ final version
**Structure: what it is (from the job description) → why it matters ("where the business sees itself") → how I picture it (three layers) → where the team is pushing (four directions) → honest: what I can't see from outside → a question back → ⏹ STOP.**

### What the question is really asking
**Did you do your homework, and did you understand it?** They don't expect inside knowledge. They want to see that you read the posting carefully, can explain the platform **in your own words**, and are **curious** about what you can't know yet.

### Understanding version: what's public vs what's a guess
**Public (from the job posting; safe to say):**
- **What it is:** Pixie & Pulse is the **analytics platform** used across **Disney+, Hulu and ESPN**, from **analysts checking metrics** to **executives making decisions**.
- **How it's built (three layers):**
  1. **services and an integration layer** on top of **BI and data-warehouse systems** that turn the data into **trustworthy metrics**
  2. **APIs**
  3. a **React front end** with the **dashboards**
- **Where it's going (four directions):**
  1. **Speed:** fast dashboards for **large, high-cardinality views** and **many concurrent users** (caching, request batching, progressive/streaming rendering)
  2. **Trust:** **consistent metric definitions**, **validation in CI**, **observability that catches bad numbers**
  3. **Configuration:** dashboards built from **config / schema, not one-off code** ("product as data")
  4. **AI:** **natural-language dashboard authoring**, **agent-accessible endpoints**, **AI-generated insights with human review**, with **evaluation and guardrails**
- **Tools named in the posting:** Looker, Snowflake, Databricks (nice to have).

**NOT public (my earlier estimates; never say these as facts):** exact data flow, number of users, data volumes, which warehouse they actually use, team size. If it comes up: *"I don't know that from the outside. I'd love to learn it."*

### Memory skeleton
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **What it is** | **"From the job description, I understand…"** · analytics platform **behind Disney+, Hulu and ESPN** · **analysts → executives** | → "So in a way…" |
| 2 | **Why it matters** | **"where the business sees itself"** · three big services **moving closer together** → that view matters even more | → "The way I picture it…" |
| 3 | **Three layers** | **services on top of the data warehouse** → metrics people can **trust** · **APIs** · **React dashboards** people work in | → "And the team seems to be pushing in four directions…" |
| 4 | **Four directions** | **fast** big dashboards · every number **means the same thing everywhere** · dashboards from **configuration, not custom code** · **AI**: dashboards in **plain language**, a **person checking** the insights | → "Honestly, a lot of that feels very close…" |
| 5 | **Honest + question** | close to **what I do every day** · can't see **how your users really work** · "where do they feel the most pain today?" | ⏹ STOP |

### Interview version (~75 sec)
> "From the job description, I understand Pixie and Pulse is the analytics platform behind Disney+, Hulu and ESPN, used by everyone from analysts checking metrics to executives making decisions. **So in a way,** it's where the business sees itself, and with three big services moving closer together, that view matters even more.
> **The way I picture it,** there are three layers: services on top of the data warehouse that turn raw data into metrics people can trust, the APIs, and the React dashboards people actually work in.
> **And the team seems to be pushing in four directions:** keeping big dashboards fast, making sure every number means the same thing everywhere, letting new dashboards come from configuration instead of custom code, and adding AI, so people can ask for a dashboard in plain language, with a person checking the insights.
> **Honestly, a lot of that feels very close to what I do every day.** What I can't see from the outside is how your users really work. So I'm curious: where do they feel the most pain today?"
> ⏹ STOP, then listen. Their answer tells you which of your stories to bring next.

**No technology or languages here:** this question checks whether you **understood their product**. Node.js, Python and Java belong to **§6** ("What's your experience with our stack?"); bringing them up here turns the answer into a skills list.

**Why it works:** it sounds **organic, not read from the posting**. "Where the business sees itself" gives the platform **meaning** without repeating "Why Disney" · it shows **careful reading** (three layers, four directions) · stays **honest** about what's not public · turns the question into a **conversation**.
**No story here** (see the story map): "familiar from my own work" is enough. They'll ask for examples.
**⚠️ Overlap:** if you ask "where do they feel the most pain?" here, **don't ask it again** at the end. Use another question from §11.
**Never say:** guesses as facts (user numbers, data flow, "you use Snowflake") · "I don't know much about it" · a word-for-word reading of the posting.

---

## 5. "How would you help our product grow?" / "Your first 90 days?" ✅ final version (the recruiter flagged this one)
**Structure: framing (growth starts with understanding the product and its people) → stage 1: listen more than talk (assigned work right away + learn who owns what + meet the users) → stage 2: first big feature where the pain is → stage 3: the bigger direction → summary that ties back to the product → ⏹ STOP.**

### What the question is really asking
- **Product mindset:** do you start from the **users** and their problems, or from technology you like?
- **Humility:** do you **learn before you change** things, or arrive with a big rewrite?
- **Impact:** can you **deliver something real within the first few months**?
- **Fit:** do you understand where **their** product is going (speed, trust, configuration, AI)?
**Traps:** promising to fix problems you don't know they have · "I'd rewrite / re-architect it" · a plan with no users in it · only learning, with no delivery.

### Understanding version: what's behind each stage
1. **Listen more than talk (first weeks):**
   - **Pick up the work the team already has in mind for the role, right away**, and work closely with the people who own it. They're hiring for a reason, so don't sound like you'd only do your own research.
   - **Find someone who can show you around:** who owns what, who to go to with which question, how decisions get made. So if you notice something that could be better, you **know who to bring it to**, and you **discuss it before changing anything** (you respect the team's ways of working and don't bother the wrong people).
   - **Meet the users:** sit with analysts; see where a dashboard **feels slow** or where someone **stops trusting a number**.
   - Get hands-on with their **BI stack** (you've read up on Looker and Snowflake; see §10c).
   - *Never describe it as a quiet period with no work.* "Picking up the team's work while I learn" covers it.
2. **Deliver (months 2–3):** own **one meaningful feature end to end**, chosen by **where the pain is**, most likely **speed or trust**, because that's where you're strongest: heavy, data-rich screens made fast, and numbers that must be right. *(Don't promise a specific fix; you don't know their problems yet.)*
3. **Grow (after):** their posting's bigger directions: **configuration instead of custom code**, **AI features with guardrails and human review**, and **growing the team** through code review and mentoring, as you do with your crew today.
- **The bridge to §4:** if you already asked *"where do your users feel the most pain?"*, use their answer here: *"Based on what you said about ___, that's where I'd start."*

### Memory skeleton
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **Framing** | helping the product grow **starts with understanding it + the people who use it** · **three stages**, each builds on the one before | → "First, I'd listen more than I talk." |
| 2 | **Listen first** | pick up the **work the team has in mind, right away**, with the people who own it · find someone to **show me around**: **who owns what, who to ask, how decisions get made** · notice something → **bring it to the right person, discuss before changing** · sit with **analysts**: dashboard **feels slow** / someone **stops trusting a number** | → "That gives me a real picture of where the pain is…" |
| 3 | **Deliver** | **months 2–3** · **one meaningful feature end to end** · **speed or trust** · my strength: **heavy, data-rich screens fast + numbers right** | → "Once I've delivered that and earned the team's trust…" |
| 4 | **Grow** | **configuration instead of custom code** · **AI with guardrails + human review** · **code review + mentoring**, like with my crew | → summary |
| 5 | **Summary** | **listen first · deliver something real (faster or more trusted) · help it grow: the product and the team** | ⏹ STOP |

### Interview version (~2 min)
> "For me, helping the product grow starts with understanding it, and the people who use it. **So I'd think about it in three stages, and each one builds on the one before.**
> **First, I'd listen more than I talk.** I'm sure the team already has work in mind for this role, so I'd pick that up right away and work closely with the people who own it. That's the best way to learn the codebase and how the team ships. Alongside that, I'd find someone who can show me around: who owns what, who to go to with a question, how decisions get made. So if I notice something that could be better, I know who to bring it to, and I'd discuss it with them before changing anything. And I'd get to know the people who use the platform: sit with a few analysts and see where a dashboard feels slow, or where someone stops trusting a number.
> **That gives me a real picture of where the pain is, and that's where I'd put my first big piece of work.** Around months two and three, I'd own one meaningful feature end to end, most likely on speed or trust, because that's where my experience is strongest: making heavy, data-rich screens fast, and making sure the numbers on them are right.
> **Once I've delivered that and earned the team's trust,** I'd help with the bigger direction: moving dashboards from custom code to configuration so new ones ship faster, building the AI features with proper guardrails and human review, and helping the team grow through code review and mentoring, the way I do with my crew today.
> **So:** listen first, deliver something real that makes the platform faster or more trusted, then help it grow, both the product and the team."
> ⏹ STOP

**Why it works:** it **opens and closes on the product** (the actual question) · stage 1 shows you're a **good colleague**: you take the assigned work, learn who owns what, and discuss before changing · it starts with **users, not technology** · it **doesn't promise to fix problems you don't know about**; the first big feature is chosen by **where the pain is** · it **delivers within ~3 months** · the last stage uses **their own roadmap** (configuration, AI) · each stage **earns** the next ("once I've delivered that and earned the team's trust").
**No story here:** "that's where my experience is strongest" is enough; they'll ask for examples.

### Likely follow-ups
- **"What if there's an urgent production issue in your first week?"** → "Then I'd jump in. Fixing a real problem with the team is the fastest way to learn the system." ⏹
- **"What would you NOT do in your first months?"** → "I wouldn't propose big rewrites before I understand why things are built the way they are. Early in my career I learned that technical ideas have to earn their place through business value." ⏹
- **"How would you measure your impact?"** → "By what the users feel: dashboards that load faster, fewer questions about whether a number is right, and new dashboards shipping faster." ⏹

---

## 6. "Our stack uses Node.js, Python, Snowflake, Looker. What's your experience?" ✅ final version
**Structure: my core stack (TS/React + Java) → Node.js (close to home) → Python (academic roots) → Snowflake/Looker (honest + what I've built + what I've studied) → ⏹ STOP.**

### Understanding version (what's behind the answer)
- **Their posting:** back end in **Node.js, Python *or* Java**. You only need *one* besides TypeScript, and **Java is yours**. Lead with that.
- **Node.js:** real use across your career: **Express back ends with routing, MongoDB and full CRUD services** (early career) · **server-side rendering for SEO**: single-page apps came back blank to search engines, so Node rendered the full HTML on the server first and Google could index the real content · **today at the bank, a Node.js proxy for the local development environment**. Call it **solid working knowledge**, not your main back end. *(Don't name Next.js for the SSR work.)* JS/TS is your strongest language, so Node is a short step: same language, different runtime (event loop, non-blocking I/O, npm ecosystem).
- **Python:** master's thesis + PhD research (protein modelling, docking systems) fully in Python. That's real, but academic, not production. Say exactly that.
- **Snowflake / Looker / Databricks:** "nice to have" in the posting. **Never claim them.** "I've studied how they work" is honest and shows initiative (see §10c primer).
- **The trap:** saying "I know Snowflake" after two days of reading. One follow-up question exposes it, and then they doubt everything else you said.

### Memory skeleton
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **Core stack** | **TypeScript + React** front end · **Java + Spring Boot** back end · Java = **one of the three** in your posting | → "Node.js is close to home…" |
| 2 | **Node.js** | **same language** I use every day · early career: **Express servers, routing, MongoDB, CRUD services** · **SSR for SEO**: SPAs blank to search engines → Node rendered full HTML → Google indexed real content · at the bank today: **Node.js proxy for local development** · natural step | → "Python goes back to my academic years." |
| 3 | **Python** | **master's thesis** + **PhD research** (protein models, docking) in Python · **research, not production** · comfortable reading/writing, ramp up fast | → "On Snowflake and Looker, I'll be honest…" |
| 4 | **Snowflake / Looker** | **not in production** · built **the layer they serve**: financial data → reports/dashboards, numbers must be right · **read up**: Snowflake **compute + caching**, LookML **defines metrics once** · up to speed fast | ⏹ STOP |

### Interview version (~90 sec)
> "My core stack is TypeScript and React on the front end, and Java with Spring Boot on the back end. And Java is one of the three back-end languages in your posting.
> **Node.js is close to home,** since it's the same language I use every day on the front end. I started my career building back ends in Node: Express servers with routing, MongoDB, and full CRUD services. I've also used Node for server-side rendering. Our single-page apps came back blank to search engines, so Node rendered the full HTML on the server first, and Google could index the real content. And at the bank today, I run a Node.js proxy for our local development. So moving more of my back-end work into Node would be a natural step.
> **Python goes back to my academic years.** My master's thesis was in Python, and so was my PhD research, building protein models with docking systems. It's been more research than production, but I'm comfortable reading and writing it, and I'd ramp up quickly.
> **On Snowflake and Looker, I'll be honest:** I haven't used them in production. But I've built the layer they serve: aggregating financial data into reports and dashboards where the numbers have to be right. And I've already read up on how Snowflake handles compute and caching, and how LookML defines each metric once, so I'd get up to speed fast."
> ⏹ STOP

**Why it works:** it **leads with strength** · each tool has **real, specific evidence** (no vague "I know it") · it's **honest** where experience is academic or missing, and turns that honesty into a **plan** · the bridges keep it a story, not a skills list.

### Likely follow-ups
- **"How quickly could you be productive in Node or Python?"** → "In Node, right away for most work; it's the language I use daily. In Python, I'd need a few weeks to get to production quality on your codebase, but I'd be reading and fixing things from the start." ⏹
- **"What do you know about LookML / Snowflake?"** → use the primer in §10c: LookML views, dimensions, measures, explores; Snowflake storage vs compute, result cache. **Say "from what I've read"**, never "in my experience". ⏹

---

## 7. "How do you use AI in your daily work?" ✅ final version (a basic qualification in the posting)
**Structure: three levels, me → the team → bigger results → outside work → ⏹ STOP. Every level has a safeguard.**

### What the question is really asking
The posting lists *"agentic software development, with AI coding agents as a core part of your workflow"* as a **basic** qualification, and the team builds **AI features with guardrails and human review**. They want proof that you use AI **seriously and responsibly**: real results, plus the judgment to keep quality and data safe.

### Understanding version: your facts
- **At the bank (restricted environment):** Copilot (mostly out of the box) + the **enterprise OpenAI model through internal command-line tools you set up**, with **data-protection policies** for client data.
- **Spec-driven method:** specifications for core logic → tests from the specs (TDD/BDD style) → AI does the mechanical work → tests prove nothing broke → **you review every change**. Used for the **React 19 migration** with **~3,000 tests**.
- **The report designer (your main AI story):** POC last year → you connected the AI tooling to the **Figma designs through an MCP server**, plus the **codebase and requirements**; you wrote **specs so it used the bank's component library** (web components, Shadow DOM, style guide) → **almost the whole UI in a couple of months**, for a project people expected to take **years** → **stakeholders approved it**; development started this year. **Honest part:** the AI code didn't follow clean-code practices, so the team is **now refactoring it** (decomposing, making it readable).
- **Outside work (VehiWheel):** LLM features with **structured outputs, validation and human approval**; an **orchestration of agents** in different roles that review each other's work.
- **Key message:** *AI gives speed; specs, tests, review and people keep the quality.*

### Memory skeleton
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **Frame** | AI is **core** to how I work · **three levels**: my work, my team, the product | → "Day to day…" |
| 2 | **Me** | **Copilot + enterprise OpenAI model** · **spec-first**: specs → tests → AI does mechanical work → tests prove nothing broke · **React 19 migration, ~3,000 tests** | → "For the team…" |
| 3 | **Team + bigger result** | built **internal tooling** + **data-protection policies** · same tools → **report designer**: **Figma via MCP** + codebase + requirements + specs for **our component library** → **whole UI in a couple of months**, expected **years** → **approved** · now **refactoring** to clean code | → "And outside work…" |
| 4 | **Outside work** | own product: **structured outputs, validation, human approval** · **agents in roles reviewing each other** · = your **AI insights with human review** | ⏹ STOP |

### Interview version (~2 min)
> "AI is a core part of how I work, and I use it on three levels: my own daily work, my team, and the product itself.
> **Day to day,** I use Copilot and our enterprise OpenAI model, and I work spec-first. I write specifications for the core logic, turn them into tests, and let the AI do the mechanical work, while the tests prove nothing broke. That's how I handled our React 19 migration, including about 3,000 tests.
> **For the team,** I built the internal tooling around our enterprise OpenAI model, with data-protection policies, so it's safe to use with client data. **And those same tools let me do something bigger.** For our new report designer, I connected the AI to our Figma designs through an MCP server, together with our codebase and requirements, and with specs that made it use our own component library. We built almost the whole UI in a couple of months, for a project people expected to take years, and that proof of concept got the product approved. Since then, we've been refactoring that generated code to our clean-code standards, because AI gives you speed, but people still own the quality.
> **And outside work,** in my own product, I go further: LLM features with structured outputs, validation and human approval before anything is published, and agents in different roles that review each other's work. That's very close to your AI insights with human review."
> ⏹ STOP

**Why it works:** three levels (me → team → product) · **every level has a safeguard** (specs and tests, data policies, refactoring, human approval) · a **big, concrete result** (years → months → approved) · honest about AI's downside · ends on **their** roadmap.

### Likely follow-ups
- **"What are the downsides of AI-generated code?"** → "Speed comes first and structure second. Our first report designer version worked, but didn't follow our clean-code practices, so we're now decomposing and refactoring it. That's why I put specs and tests in front of the AI, and review everything it produces." ⏹
- **"How do you make sure AI code is correct?"** → "Specs first, tests from the specs, then review of every change, and the tests have to pass before anything merges." ⏹
- **"What can't you use at the bank?"** → "Only approved tools touch client code, so no external agents there. That's also why I keep my multi-agent work for my own product." ⏹

---

## 8. "How do you make sure the numbers on a dashboard are correct?" ✅ final version

### What the question is really asking
On Pixie & Pulse, **executives make decisions from the dashboards**. A wrong number → a wrong decision, which is worse than a slow page. The HM wants to know: **when you build data screens, do you think about whether the numbers can be trusted, not just whether the page loads?**

**The three parts of a good answer** (the general principle):
1. **Define each number once:** one definition per metric, in one place ("active subscriber" means the same everywhere).
2. **Check it automatically:** tests on the calculation logic, validation when a definition changes, alerts when a number jumps unexpectedly.
3. **Show where it comes from:** data freshness ("as of" time) and the ability to trace a number back to its source.

### Understanding version: how correctness works in YOUR project
- **Correctness is a team system with clear roles:**
  - **Product owners and BAs** talk to the clients (financial advisors) and **define how each number should be calculated** and how the numbers relate to each other.
  - **QA** (and sometimes BAs) **validate the numbers** in the generated reports. That's time-consuming, which is why it's a dedicated role.
  - **You (engineering):** make sure the **pipeline delivers exactly what was defined**, from the advisor's selections on screen to the final PDF.
- **What you own technically:**
  - The **whole data flow** (see §10d): retrieving data, calling **third-party data providers**, aggregating, applying every **customization**, filling the **JasperReports layouts**.
  - **Calculation logic kept under tests.**
  - **Safe handling of missing or old-format data.** Proof: the **preferences incident**, where old saved data broke the screen; you found the root cause and added a guard.
  - **Root-cause tracing:** when a number is questioned, you trace it through the whole chain (UI selection → services → provider data → calculation → layout).
  - **Your own end-to-end smoke testing before delivery:** start from the UI, select accounts, customize, repeat specific scenarios and variations, **generate the real reports** and check them. You only call a feature or fix ready after that.
- **Engineering monitoring:** a dashboard shows every **batch run** (nightly/weekend report generation), its **processing time and errors**. Managers and the ops users check it daily; you built and maintain parts of it and use it when a problem appears. *(Not your daily job; don't overstate it.)*
- **Why it matters at scale:** ~30 report types × ~20 exhibits × ~50 customizations each → **you can't check everything by hand**. Clear definitions, tests and end-to-end checks matter most.
- **Early career proof:** at Luxoft Poland you investigated investment-proposal **pricing errors with analysts** and corrected the calculation logic and data structures.

### Interview version (~90 sec)
> "In our reporting platform, correctness is shared across roles. Product owners and BAs define how each number should be calculated, and QA validates the results. My part is making sure the pipeline delivers exactly what was defined.
> On the back end, we bring data together from several places, third-party providers, our own PostgreSQL database and the overnight batch data, aggregate it, and apply every customization the advisor chose before filling the report layouts. So I keep the calculation logic under tests, and I handle missing or old-format data safely. For example, I added a guard after a production issue where old saved preferences broke the screen. Before I deliver anything, I run my own end-to-end checks: from the UI, through the customizations, to the generated report.
> And when a number is questioned, I trace it back through the whole chain to the root cause. With around 30 report types and many customizations each, you can't check everything by hand, so clear definitions and tests matter most. That's the same principle I'd bring to your dashboards: define each metric once, check it automatically, and make every number traceable."
> ⏹ STOP

**Why it works:** true to your role (you don't claim to verify every number), shows you understand the **whole data flow** from providers to PDF, uses **real proof**, and ends by linking to **their** problem.

---

## 9. "A big dashboard is slow. How would you make it fast?" / "Tell me about a performance problem you solved." (S1, your #1 story) ✅ final version

### What the question is really asking
This is **the core of the job**: the posting asks for performance on dashboard-style traffic, on both server and client (latency, caching, request batching, progressive rendering, large high-cardinality views). They're testing two things:
1. **Do you find the cause first,** or do you guess?
2. **Do you know the tools on both sides,** server and browser, and the **trade-offs**?
It's usually asked in general terms ("imagine a dashboard is slow"). The strongest answer is **general approach (1–2 sentences) → your real case as proof → one extra idea for their dashboards.**

### The general approach (any slow dashboard)
1. **Measure first, client → back end.** Where does the time go: network, service/query, or rendering?
2. **Server side:** don't fetch everything at once; cache stable data (keyed by filters); run independent calls **concurrently**; **pre-aggregate / pre-build** heavy data; fix slow queries.
3. **Browser side:** render the **structure first**, load details **progressively**; **virtualize** large tables (draw only visible rows); avoid unnecessary re-renders; cancel stale requests when filters change.
4. **Measure again** to prove the gain.

### Understanding version: what really happened (your facts)
- **The screen:** the **main accounts table**, where advisors land and start building reports (AG Grid). Several views: **by account number, by relationship**, and others.
- **The data shape (why it's hard):** a **hierarchy**: **hundreds of relationships → each with many clients → each client with many accounts → some accounts with "sleeves"** (extra rows). Huge and nested, so effectively a high-cardinality view.
- **How you measured:** from the **UI to the back end**:
  - **Chrome DevTools:** **Network** (request time vs the gap until rendering finishes), **Performance/rendering**, **Memory/heap** growth. You found a **memory leak in an old AG Grid version**, where some data wasn't released on refresh.
  - **Application Insights** (Microsoft): mainly for client-side **errors**.
  - Then the **back end**: which requests take the most time.
- **The root cause: both sides at once.**
  - The UI requested **all data in one shot** → the back end spent **7–12 seconds** processing it → one **huge response body**.
  - The UI then tried to **render everything in one go**, which **froze the UI thread** (the screen hung).
- **The fix:**
  1. **Skeleton first.** A new fast first request returns only the **structure**: relationships, clients and basic account fields (account ID, number), with **no details per column**. The grid **appears immediately**, so the user sees progress.
  2. **Account details in chunks.** Requested **per client**, for the **rows the user can see plus a scroll buffer**; **scrolling triggers the next chunk**. Lazy/progressive loading on the AG Grid side.
  3. **Caching on the back end, on the facade layer.** Repeated requests return fast, **without re-processing or calling third-party data providers again**.
  4. **The trade-off you made:** **Spring's in-memory cache with a few hours' expiry** for this screen, **instead of Redis**. The app runs on **several instances**, and a shared Redis with replicas and syncing would have been **over-engineering** here. **Redis is used elsewhere** where longer-lived shared caching is really needed.
  5. **Other tools in your kit:**
     - **concurrent requests / multithreading** for independent data
     - **pre-building third-party provider data into PostgreSQL with nightly batches**, where the data doesn't need to be live; when live data is required, you fetch it at request time
  6. **Pagination** is used for the very largest views. That was a **trade-off agreed with management** (UX vs speed).
- **Result:** first usable view **7–12 s → ~3 s**, in **one sprint**.
- **Lesson:** performance problems cross layers. Measure the whole chain before optimizing one part, and keep the solution as simple as the case allows.

### Interview version (~2 min)
*Already told the short version in "Why Disney"? Then this is the deep dive: say "the one I mentioned earlier" and focus on **how**.*
> "I'd measure first, end to end, before touching anything. In the browser, I use Chrome DevTools: the network tab, the performance profiler and memory snapshots. That's how we found an old AG Grid memory leak. On the back end, Spring Boot Actuator exposes each service's health and metrics, and the Spring Boot Admin Wallboard shows all our services at once, with response times, timeouts and logs. On Azure, Application Insights shows each instance and where requests slow down or fail. And because every process carries a tracking ID through our microservices, logged along the way via Kafka, I can follow a single request across services and see exactly where the time goes.
> **That's exactly how I found the problem on our main accounts table, the one I mentioned earlier.** With hundreds of relationships, each with many clients and accounts, it was slow on both sides. The UI requested everything in one shot, the back end took 7 to 12 seconds, and then the browser froze trying to render it all at once.
> **So I split it.** A fast first request returns just the structure, relationships, clients and account IDs, so the grid appears immediately. Then account details load in chunks, for the visible rows plus a scroll buffer, as the user scrolls. On the back end, I added caching on the facade layer, using Spring's in-memory cache rather than Redis, which would have been over-engineering across our instances for this case.
> **The result:** the first usable view went from 7–12 seconds to about 3, in one sprint. **For your dashboards, I'd apply the same idea:** structure first, details progressively, and cache what's expensive."
> ⏹ STOP

**Why it works:** general method → real proof with a number → a **trade-off** (in-memory cache vs Redis) that shows **judgment, not just tools** → links back to their dashboards.
**Likely follow-ups:**
- *"How did you invalidate the cache?"*: "Mostly time-based expiry, a few hours, since that data didn't need to be live."
- *"Why not virtualization alone?"*: AG Grid already virtualizes the DOM; the bottleneck was the one huge request and processing everything at once, so the data had to be loaded progressively too.
- *"What about pagination?"*: used for the largest views; a UX trade-off agreed with management.
- *"Which monitoring tools exactly?"*: **Chrome DevTools** (network, performance, memory) · **Spring Boot Actuator** (health, metrics) · **Spring Boot Admin Wallboard** (all services as tiles: status, response times, timeouts, logs; a separate open-source tool built on Actuator, not part of Spring itself) · **Azure Application Insights** (instances, slow/failed requests) · **tracking ID** per process, logged via **Kafka** across microservices.
- *"How do you handle failures across microservices?"* (not this question; keep it for a reliability question): "Our processes span many microservices, so each one carries a tracking ID, and each step is logged through Kafka. When a step fails, we follow a saga-style approach: compensating actions put the earlier steps back into a consistent state." *(Say "we use" for the Kafka/saga parts; other teams built much of it.)*

---

## 10. "Have you built config-driven systems?" ✅ final version
**Structure: yes, in two places → the report designer at the bank (common interface, shared config, dynamic tables/charts, no hard-coded logic) → contrast with the old reports → my own product → the same principle as your dashboards → ⏹ STOP.**

### What the question is really asking
The posting wants dashboards built from **configuration / schema, not one-off code** ("product as data"). They want to know whether you've **designed a system that way** and understand **why** it matters: faster delivery, fewer bugs, and validation before anything ships.

### Understanding version: your facts
- **The report designer (at the bank, being built now): config-driven by design.**
  - Every entity an advisor places on the canvas (**chart, table, text box**, etc.) shares **one common interface**, a high level of abstraction.
  - The **UI produces a predefined configuration**; the **back end uses the same parameters**, e.g. for **styling** and **positioning**.
  - **Tables and charts are dynamic** on top of that: columns, rows and nested levels are **built dynamically from the config**.
  - Goal: **avoid any hard-coded logic** per element.
  - It's the **closest thing to Pixie & Pulse dashboards** in your experience.
- **The old reports:** **not** config-driven; **each report has its own separate Jasper layout** (the cost of one-off code: every new report or change means new layout work).
- **VehiWheel (your own product):** one **generic engine driven by each state's data**; no code for any single state; **adding a state = adding data**.

### Memory skeleton
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **Yes, two places** | at the bank + in my own product | → "At the bank, our new report designer…" |
| 2 | **Report designer** | every element (**table, chart, text box**) shares **one common interface** · **same parameters for styling + positioning** · **config produced by the UI, understood by the back end** · **tables/charts dynamic** (columns, rows from config) · **no hard-coded logic** | → "That's a big change from our older reports…" |
| 3 | **Contrast** | older reports: **each has its own separate layout** | → "And in my own product…" |
| 4 | **Own product** | **one generic engine**, driven by **each state's data** · adding a state = **adding data, not code** | → principle |
| 5 | **Principle** | **config defines what to show · one tested engine does the how · validate config before it ships** = your dashboards | ⏹ STOP |

### Interview version (~75 sec)
> "Yes, in two places.
> **At the bank, our new report designer is built that way.** Every element an advisor places on the canvas, a table, a chart, a text box, shares one common interface: the same parameters for styling and positioning, described in a configuration that the UI produces and the back end understands. Tables and charts are dynamic on top of that, with their columns and rows built from the configuration, so there's no hard-coded logic per element. **That's a big change from our older reports,** where each report has its own separate layout.
> **And in my own product, I applied the same idea:** one generic engine driven by each state's data, so adding a new state means adding data, not writing code.
> **It's the same principle as your dashboards:** the configuration defines what to show, one tested engine does the how, and the configuration can be validated before anything ships."
> ⏹ STOP

**Why it works:** a **work example first**, and it's very close to their dashboards (widgets, layouts, dynamic tables) · the **contrast with the old reports** shows you understand **why** config beats one-off code · the own-product example shows you apply it **by choice** · it ends on **their** goal.

### Likely follow-ups
- **"How do you keep a config-driven system from getting too complex?"** → "One common interface for every element, a small set of shared parameters, and new element types added in code only when the configuration can't express them. Configuration for the what, code for genuinely new behavior." ⏹
- **"What's the downside of config-driven design?"** → "The configuration itself can become a hidden language. So it needs a clear schema, validation and good defaults, or people end up debugging config instead of code." ⏹

---

## 10a. "Tell me about a feature you owned end to end, starting from an unclear problem." ✅ final version
**Straight from the posting:** *"Own significant features from ambiguous problem through production and ongoing operation."*

### Understanding version: what they want to hear
- **Not your daily routine.** "Requirements come from the PO, we design, we build…" describes a process. They want **one specific story**.
- They're testing **three things**:
  1. **How you handle ambiguity:** do you ask questions, dig into the legacy system, write things down, and agree before building, or do you just code the ticket?
  2. **Ownership beyond coding:** clarify → design → build → test → release → support in production.
  3. **Judgment and learning:** what went wrong or was risky, and what you changed.
- **Shape:** STAR, ~2 min. **Situation** (what was unclear) → **Action** (how *you* turned it into a clear plan, then built and shipped it) → **Result** (number or outcome) → **lesson**.
- **Your best material:** the early portfolio-management module, where unclear requirements meant missed functionality, and **how you changed your approach** (reverse-engineer the old app, write specs, confirm with PO/BA). You then applied that in later Ext JS → React migrations with spec-driven development. Honest, real, and it shows growth.
- **Careful:** mention the late nights in one short phrase at most ("we had to catch up"). The focus is what *you changed*, not how hard it was.

### What really happened (your facts, ~2020)
- Start of the project: rebuilding a big **portfolio-management module** from the old application. Requirement: "everything the old app does". **No documentation or spec** of the old logic. (No AI agents back then; all done the classic way.)
- You first treated the tickets and docs as the **source of truth** and started designing and coding right away → at sprint demos, **functionality was missing**. It happened **a few times**.
- **What you changed** (agreed in retrospectives; the business couldn't simply "write everything down"):
  1. **You drove the analysis yourself:** reverse-engineered the old app by working through it, found the rules and constraints.
  2. Brought a **list of questions** you couldn't answer alone to **more detailed grooming** after analyzing each story.
  3. Added **one extra meeting after grooming**: a **definition of ready** per story, where the business confirms nothing is missing.
  4. Only then: **system design and development**.
- **Result:** far fewer gaps; within **a quarter to half a year** the workflow was tuned; you **documented most of the core logic you built as specifications in Confluence**.

### Interview version (~2 min)
> **S:** "When I joined the wealth-management project, we started rebuilding a big portfolio-management module from the old application. The requirement was basically 'do everything the old app does', but none of that old logic was documented."
> **T:** "At first I treated the tickets as the full truth and started building right away. A few times, at the sprint demo, we found functionality was missing."
> **A:** "So I changed the process, and drove it myself. Before any design, I reverse-engineered the old application to find every rule and constraint, and brought a list of open questions to a more detailed grooming. We also added one more step, a definition of ready for each story, where the business confirmed nothing was missing. Only then did I start the design and development."
> **R:** "The gaps at the demo mostly disappeared, and within a few months the workflow was stable. I also documented most of the core logic I built as specifications in Confluence, so the next people didn't start from zero. The lesson: with an unclear problem, the first deliverable is clarity, not code."
> ⏹ STOP

➕ **If they ask "and today?":** "The same idea is how I use AI agents now: specs first, then tests, then the agents do the mechanical work."

**Backup story (if they want a technical ambiguity):** the slow widget. "It's slow," nobody knew why → you traced UI + services → fixed across layers → **7–12 s → ~3 s**.

---

## 10d. Your product in detail (to organize your thoughts, not to recite)
**Why this matters for Disney:** it's a **configurable reporting platform on top of financial data**, almost the same shape as Pixie & Pulse dashboards. Use it as your main project description.

**What the advisor does (UI side):**
1. **Lands on the accounts screen:** a big **AG Grid table** with many columns per account: **FA ID, market value, benchmarks, performance periods** (multiple time periods).
2. **Selects accounts** (read-only values; advisors don't edit them), with **customization and saved preferences**.
3. **Configures the report:** about **30 report types** (portfolio review, asset allocation, investment summary…), about **20 exhibits**, about **50 customizations per report**, plus **templates** and **benchmark creation**, with a **preview**.
4. **Generates it now or schedules it.**

**What happens behind it (back end):**
- Java services **retrieve the account data**, call **third-party data providers**, **aggregate and calculate**, and apply **every customization**.
- **JasperReports** fills a **specific layout per report and customization** with the calculated data → **final PDF**.
- **Batch jobs** run report generation **at night and on weekends**; a **monitoring dashboard** tracks each run's latency, processing time and errors.

**Your role in it:** you build the **report-generation flow**: how requests are posted, scheduling and timing, the processing logic, placing data into the Jasper layouts, plus UI features. You understand the **whole data flow end to end**, and you **smoke-test end to end** before every delivery.

**The link to Pixie & Pulse:**
| Your platform | Their platform |
|---|---|
| Advisors pick accounts, periods, benchmarks | Analysts pick metrics, dates, filters |
| ~30 reports × ~50 customizations, templates | Configurable dashboards, "config not code" |
| Data from third-party providers → aggregate → layout | Warehouse/BI data → semantic layer → React dashboards |
| Numbers advisors show to clients must be right | Numbers executives decide on must be right |
| Heavy screens → widget 7–12 s → ~3 s | Dashboard latency, caching, batching |
| Nightly batch generation + monitoring | Observability that catches bad numbers |

---

## 10b. "What does the architecture of your platform look like?" / "Walk me through the technical side of your project." ✅ final version
*Question 3 already covers your role and what the platform does. This one is the **technical layer**: how it's built. Don't repeat the platform description; start straight with the architecture.*
**Structure: front end → back end → between services → infrastructure + monitoring → my own hands-on part → ⏹ STOP.**

### What the question is really asking
Can you explain a real, complex system **clearly, layer by layer**, and are you **honest about which parts you build** versus which parts other teams own? Senior engineers are expected to understand the **whole** system, not only their piece.

### Understanding version: your facts
- **Front end:** React + TypeScript **micro-frontends** with **Module Federation**, each built in **its own pipeline** and composed into the main app; a shared **component library of web components (Shadow DOM)** built to the bank's **style guide**; **AG Grid** for big data screens, plus charts; **Apollo GraphQL** client.
- **Back end:** **Java Spring Boot microservices**, **hexagonal / clean architecture (ports and adapters)**, so business logic stays independent of databases and providers; **REST + GraphQL** APIs; **PostgreSQL** main database (plus the batch database); **Redis** for longer-lived shared caching, **Spring in-memory cache** where simpler is better; **JasperReports** for report generation; data from **third-party providers**.
- **Between services:** **Kafka** for events, **RabbitMQ** in some places; a **tracking ID** per process, followed across services; saga-style compensating actions on failure. *(Other teams own Kafka; say "we use".)*
- **Infrastructure:** **Docker** on **Kubernetes** in **Azure** *(DevOps owns the cluster)*; **GitLab CI/CD**; **SonarQube + Fortify** gates.
- **Monitoring:** **Application Insights**, **Spring Boot Actuator**, **Spring Boot Admin Wallboard**.
- **Your hands-on part:** the **React front end** and the **Spring Boot services**; you **work with DevOps** on infrastructure issues.

### Memory skeleton
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **Front end** | **React + TS micro-frontends**, **Module Federation**, own pipelines · shared **web-component library** (style guide) · **AG Grid** + charts | → "Behind them…" |
| 2 | **Back end** | **Spring Boot microservices** · **hexagonal, ports and adapters** · **REST + GraphQL** · **PostgreSQL** · **Redis + in-memory caching** · **JasperReports** | → "Between services…" |
| 3 | **Between services** | **Kafka** events, **RabbitMQ** in places · **tracking ID** across services | → "Everything runs…" |
| 4 | **Infra + monitoring** | **Docker on Kubernetes in Azure** · **GitLab CI/CD** · **Application Insights, Actuator, Spring Boot Admin Wallboard** | → "My own hands-on work…" |
| 5 | **My part** | mostly **React side + Spring Boot services** · **work with DevOps** on infrastructure | ⏹ STOP |

### Interview version (~90 sec)
> "On the front end, it's React and TypeScript, built as micro-frontends with Module Federation. Each one is built in its own pipeline and composed into the main application, and they share a component library of web components that follows the bank's style guide. The big data screens use AG Grid, plus charts.
> **Behind them,** there are Java Spring Boot microservices following a hexagonal, ports-and-adapters architecture, so the business logic stays independent of the databases and providers around it. They expose REST and GraphQL APIs, use PostgreSQL as the main database, with Redis and in-memory caching, and JasperReports for report generation.
> **Between services,** we use Kafka for events, and RabbitMQ in some places, and every process carries a tracking ID, so we can follow it across services.
> **Everything runs** in Docker on Kubernetes in Azure, with GitLab CI/CD pipelines, and we monitor it with Application Insights, Spring Boot Actuator and the Spring Boot Admin Wallboard.
> **My own hands-on work** is mostly the React side and the Spring Boot services, and I work with DevOps on the infrastructure side."
> ⏹ STOP, then: *"Happy to go deeper into any layer."*

**Why it works:** clean **layer-by-layer** order · real, specific technologies · **honest ownership**: "we use" for what others own, "my hands-on work" for yours · invites them to pick a layer, where your stories wait (performance → accounts table; migration → React 19; report designer → AI + config).
**If they ask "What was the biggest challenge here?":** the **migration** (security gates → React 19, Vite, ~3,000 tests), unless you've already told it.

---

## 10c. BI / data tools in their posting (optional, "nice to have")
**Rule:** these are **not on your CV**, so never claim experience. You *can* say you've **studied the basics** and would ramp up fast. Read the primer below in the next two days.

**If asked "Have you used Looker / Snowflake / Databricks?"**
> "Not in production. My dashboards were built on our own services over PostgreSQL and Oracle. But I've read up on your stack. I understand LookML as a semantic layer, where metrics are defined once and reused, and Snowflake's separate storage and compute, with result caching. Those are the same problems I solved by hand: one definition per number, and caching for heavy queries. So I'd ramp up quickly, and I'd start on them in my first weeks."
> ⏹ STOP

### 2-day primer (read the main ideas, ~30 min each)
| Tool | What it is | 3 things to know | Link to your experience |
|---|---|---|---|
| **Looker / LookML** | BI tool with a **semantic layer** written as code (LookML) | **Views** (tables) with **dimensions** (fields) and **measures** (aggregates: sum, count) · **Explores** (joined views users query) · **PDTs / aggregate awareness** (pre-computed tables for speed) | "Define each metric once" = your correctness principle; PDTs = pre-aggregation/caching |
| **Snowflake** | Cloud **data warehouse** | **Storage and compute are separate** (scale "virtual warehouses" independently) · **result cache** (same query → instant answer) · **micro-partitions + clustering** for fast filtering; you pay per compute time | Your caching + "avoid repeated heavy queries" thinking |
| **Databricks** | **Lakehouse** platform on Apache **Spark** | **Delta Lake** (reliable tables on cheap storage) · notebooks + jobs for big data processing · **Unity Catalog** (governance, permissions) | Data pipelines that feed the warehouse/dashboards |
| **Observability** | Seeing inside the system | **Logs, metrics, traces** · alerts on **query latency and error rates** · alerts on **unexpected metric jumps** (data quality) | App Insights + Actuator at the bank; your incident story |
| **Warehouse modelling** | How analytics data is shaped | **Star schema:** **fact** tables (events: views, sign-ups) + **dimension** tables (device, country, plan) · OLTP (your app DB) vs OLAP (warehouse) | Your PostgreSQL/Oracle + reporting work |

---

## 10e. "Tell me about a time you disagreed with your team / a teammate." ✅ final version

### What the question is really asking
Disney is a big company, and this team sits between **product, design and data** people. They want to know if you can **disagree respectfully, decide with facts (not ego), reach agreement, and keep the relationship good**. Senior bonus: you **lead** the discussion instead of just winning an argument.

### Understanding version: what really happened (your facts)
- **When and where:** **this year, at the bank**, as **crew lead**.
- **The project:** a new module for the portfolio-management platform (a micro-frontend): a **report designer**. Advisors use a **canvas with drag and drop**, add **widgets (tables, charts, text)**, and build **tables with their own columns, rows and nested levels**. It's a more dynamic version of what the report builder + Jasper generates today.
- **The disagreement:** the team wanted to **try new tools / a new stack** for it.
- **Your position:** stay on the **current stack**, because of:
  1. the **deadline**
  2. a **shared stack across the micro-frontends**
  3. **people moving between projects**: one stack means anyone can jump in
- **What you did:** you **led the discussion**, acknowledged why new tools were appealing, laid out the **trade-offs**, and the team **agreed** to stay on the current stack.
- **It happened more than once:** a similar discussion came up on an earlier rewrite of **internal tools** for advisors and home-office users (managing portfolios and client information), with the same outcome.
- **The growth angle:** **early in your career (Luxoft Poland, same client)** you were on the **other side**, pushing for new tools and improvements (your mistake story, §S8). So you **understand both sides**.
- **Bonus for Disney:** the report designer is very close to **configurable dashboards**: user-built layouts from widgets, configurable tables, nested data.

### Interview version (~90 sec)
> "This year we started a new module: a report designer, where advisors drag tables, charts and text onto a canvas and build their own nested tables. The team wanted to try new tools for it. As crew lead, I led that discussion. I understood the appeal, but we had a deadline, a shared stack across our micro-frontends, and people moving between projects. So I laid out the trade-offs, and we agreed to stay on our current stack. We kept the deadline, and nobody felt overruled. Funny enough, early in my career I was the one pushing for new tools, so I understood both sides."
> ⏹ STOP

**Why it works:** recent, real and specific · you **led** it as crew lead · decided on **facts** (deadline, shared stack, team mobility) · ended in **agreement** · shows **growth**.
**Never say:** "we don't really have conflicts" (sounds like dodging) · "we kept a list of new ideas" (didn't happen).
**If they ask "Was anyone unhappy?":** "They understood the reasons once the trade-offs were on the table. And keeping one stack meant anyone could help on any project, which the team valued too."

---

## 10f. "Tell me about a mistake you made, and what you learned." ✅ final version

### What the question is really asking
Can you **own a real mistake without blaming anyone**, and did it **actually change how you work**? They're checking **self-awareness and growth**. "I don't really make mistakes" or "I always discuss everything, so I avoid mistakes" **fails**; it sounds like dodging.
**A good mistake story:** real but **not dangerous** (no data loss, no security breach), **owned in one sentence**, with a clear **lesson** and **proof you changed**.

### Understanding version: your facts
- **When:** early in your career, **Luxoft Poland**, same client (2017–2019), as a regular software developer.
- **The mistake:** you pushed **new technologies, refactoring and performance work too hard**. You organized **meetings**, collected **benchmarks**, kept **debating**, and spent a lot of effort trying to prove the team should invest in code design, quality and performance.
- **Why it was a mistake:** the **client was already happy** with the quality and performance; the **deadlines were real**; the team had its own responsibilities; the time you asked for had a **cost** (other tasks, a calmer work environment).
- **The turning point:** your **manager held a few one-on-ones** with you and explained exactly that.
- **What changed:** you started looking at technical ideas **from the business side**: what value does it bring, and is now the right time? That's how a senior engineer and a lead think.
- **Proof you changed:** **this year, as crew lead**, you had the **same conversation from the other side** when your team wanted new tools for the **report designer** (§10e), and you led them to the same balanced decision.

### Memory skeleton
| # | Block | Key words |
|---|---|---|
| 1 | **The mistake** | early career · **pushed new tech + refactoring too hard** · meetings, benchmarks, debates · client **already happy** |
| 2 | **The feedback** | **manager, one-on-ones** · deadlines real · **time has a cost** |
| 3 | **The change** | judge every idea by **business value** + **timing** |
| 4 | **Proof** | **this year, crew lead** · same conversation **from the other side** · **report designer** |

### Interview version (~75 sec)
> "Early in my career, I pushed new technologies and refactoring too hard. I organized meetings, gathered benchmarks and kept debating for improvements, even though the client was already happy with the product.
> My manager sat down with me a few times and explained it plainly: the deadlines were real, the team had its own priorities, and every hour I asked for had a cost.
> That changed how I think. Now I judge every technical idea by its business value and its timing, not just by whether it's technically better.
> And this year I had the same conversation from the other side. As crew lead, when my team wanted new tools for our report designer, I walked them through the same trade-offs, and we made a balanced decision together."
> ⏹ STOP

**Why it works:** owns the mistake in the **first sentence** · no blame · the feedback came from a **real person** · the lesson is **senior-level** (business value) · **proof with a recent example** that links to your disagreement story.
**Avoid:** the rushed Friday release story here (it sounds like cutting corners) unless they ask specifically about a production mistake. Then end it with: "Now I push back on rushed releases, or ship behind a feature flag."

---

## 10g. "How do you work with product managers, designers and analysts?" ✅ final version

### What the question is really asking
The posting says the role works **between product, design and data/analytics partners**. They want an engineer who can **translate business needs into software**, **push back politely**, and **keep everyone aligned** without a manager in the middle. For Pixie & Pulse this matters doubly: **analysts are both partners and users** of the platform.

### Understanding version: your facts
- **How requirements reach you:** PO → your manager (the layer between PO and crew leads) → you as crew lead; you also join feature discussions. You clarify details with **BAs**.
- **Clarity before building:** you go through the feature with BAs, look at **data, edge cases, constraints**, and bring a **question list** back, so everyone agrees on what "done" means (the **definition of ready** story itself lives in §10a; don't retell it here).
- **During the sprint:** you raise **risks and constraints (performance, security) early**; when something needs a business decision, you go to the **PO with options and a recommendation**, not just a problem.
- **Design:** you build from **Figma designs** (the same ones you fed to AI for the report designer). If a design will be **slow with real data** or awkward for advisors, you **flag it early with an alternative** (e.g. load in chunks instead of all at once).
- **Close the loop:** you **demo to the product owners after every sprint**, so gaps are caught while they're cheap to fix.
- **QA:** they validate numbers and scenarios; you do your own end-to-end checks first.
- *(No dedicated designer in your pod. Don't claim design meetings; "I flag it early" is enough.)*

### Memory skeleton (each line leads to the next)
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **Principle** | same understanding **before code** | "So I start with questions." |
| 2 | **Before** | PO → BAs · data, edge cases · **question list** · agree on "done" | "Then, while we build…" |
| 3 | **During** | **no surprises** · risks early · **options + recommendation** | "Design works the same way." |
| 4 | **Design** | Figma · slow with real data → **alternative early** | "And at the end of each sprint…" |
| 5 | **After** | **demo** to POs · gaps cheap to fix | "For a platform like yours…" |
| 6 | **Disney hook** | analysts **are the users** · see how they use the dashboards | ⏹ STOP |

### Interview version (~80 sec)
> "For me, working with product and analysts comes down to one thing: we should understand the problem the same way before anyone writes code. So I start with questions. When a feature comes from the product owner, I go through it with our business analysts, look at the data and the edge cases, and bring a list of questions back, so we agree on what 'done' means before we start.
> Then, while we build, I try never to surprise anyone. If I see a risk, or a constraint like performance or security, I raise it early. And if something needs a business decision, I bring the product owner options with my recommendation, not just a problem.
> Design works the same way. We build from Figma designs, and if something will be slow with real data or awkward for advisors, I flag it early and suggest an alternative, before we build it, not after.
> And at the end of each sprint, we demo to the product owners, so they see real progress and we catch gaps while they're still cheap to fix.
> On a platform like yours, analysts are also the users, so I'd want to see how they actually work with the dashboards, not just read the tickets."
> ⏹ STOP

**Why it works:** clear principle up front · full loop (before → during → design → after) · strongest line: **"options with my recommendation, not just a problem"** · ends on Disney, where analysts are the users.
**Overlap:** §3 already lists the lifecycle. If they've just heard §3, shorten blocks 2 and 5 to one line each and spend the time on **"options, not a problem"** and the **design** block.

### Likely follow-ups
- **"What if the PO and the analysts want different things?"** → "I put the data and the trade-offs on the table, but the product owner makes the call. My job is to make sure the decision is made with the full picture."
- **"What if product asks for something unrealistic for the deadline?"** → "I don't just say no. I explain what it costs, and offer a smaller first version we can deliver on time, with the rest planned next."

---

## 10h. "Tell me about someone you mentored." ✅ final version

### What the question is really asking
The posting says you'd **mentor early- and mid-level engineers through code review, pairing and knowledge sharing**. They want **one specific person**, not your general onboarding process: **where they started → what exactly you did → where they ended up**. A visible outcome makes it memorable.

### Understanding version: your facts
- **Who:** a **junior developer** who joined your crew (no name needed).
- **Where she started:** frustrated by the **complex codebase**, **slow onboarding**, and **requirements that were often incomplete**.
- **What you did:**
  - **Regular one-to-ones** to understand how it was going.
  - **Fixed her onboarding gaps:** access to **GitLab, dashboards, Jira**, the right **meetings**.
  - For **a couple of months**, walked her through **each task's requirements** and filled the gaps.
  - Showed her **reference examples in the codebase**, explaining how the architecture works, so **she wrote the solutions herself**.
- **Outcome:** within a few months she **delivered her sprint tasks on her own** → **promoted to mid-level** → **moved to another project** for the same client → **has since grown into a senior role**.
- **Your general practice (context):** ~**20 interviews**, ~**15 engineers onboarded/mentored** over six years; **code review is your main teaching tool**, especially for new joiners.
- **Wording traps:**
  - ❌ "I gave her patches" (sounds like you did her work) → ✅ "**showed her reference examples**"
  - ❌ "today she's a senior" (you're not 100% sure) → ✅ "**she's since grown into a senior role**"

### Memory skeleton (each line leads to the next)
| # | Block | Key words | Bridge to next |
|---|---|---|---|
| 1 | **Start** | junior joined my crew · **complex codebase, incomplete requirements** · didn't know where to start | "So first I fixed the basics." |
| 2 | **Basics** | **one-to-ones** · onboarding gaps: GitLab, Jira, dashboards, meetings | "Then, for a couple of months…" |
| 3 | **Coaching** | each task's requirements together · **reference examples** + architecture → **she wrote it herself** | "That paid off." |
| 4 | **Outcome** | independent in a few months · **mid-level** · moved project · **since grown into a senior role** | "I still use the same approach…" |
| 5 | **Disney link** | every new joiner · **code review = main teaching tool** · your team too | ⏹ STOP |

### Interview version (~80 sec)
> "One person I'm proud of is a junior developer who joined my crew. She was struggling: our codebase is complex, and the requirements were often incomplete, so she didn't know where to start.
> So first I fixed the basics. We set up regular one-to-ones, and I closed the gaps in her onboarding, like access to GitLab, Jira and our dashboards, and the right meetings.
> Then, for a couple of months, I went through each task's requirements with her and filled the gaps. Instead of giving her the answer, I showed her reference examples in our code and explained how the architecture fits together, so she wrote the solutions herself.
> That paid off. Within a few months she was delivering her sprint tasks on her own. She was promoted to mid-level, later moved to another project for the same client, and has since grown into a senior role.
> I still use the same approach with every new joiner, and code review is my main teaching tool. That's how I'd like to help the engineers on your team too."
> ⏹ STOP

**Why it works:** one real person · problem → basics → coaching → outcome, each step leads to the next · **"instead of giving her the answer"** shows you teach, not do · visible career outcome · ends on the posting (mentoring through code review).

### Likely follow-ups
- **"How do you do code review as a teaching tool?"** → "I explain the why, not just the fix, and point to a good example in our code. For new joiners I review more closely at first, then step back as they get confident."
- **"How many people have you mentored?"** → "Around fifteen engineers onboarded or mentored over the last six years, and I've interviewed about twenty candidates."
- **"What if someone isn't improving?"** → "First I find out why: unclear requirements, missing context, or the wrong kind of task. Then we set small, clear goals and check in more often. If it's still not working, I raise it with the manager early, not at review time."

---

## 11. "Do you have any questions for me?" ✅ final version

### Why this part matters
They judge you by **what you ask**. Good questions show that you **understand their product**, **think like an owner**, and are **already picturing yourself in the role**. In a 30-minute call: **prepare 3, ask 2**, one sentence each, then **listen**.

**The trick, the "bridge":** after they answer, connect it to your experience in **one sentence**, e.g. *"That's very close to what I did with our accounts table, 7–12 seconds down to about 3."* Then stop. Don't turn it into another long answer.

**If they already answered it during the call:** don't ask it again. Say *"You mentioned X earlier. Could you tell me more about it?"* That shows you were listening.

---

### Q1 ⭐ (ask first) "What are the biggest pain points for Pixie and Pulse users today: speed, trust in the numbers, or how long it takes to build a new dashboard?"
- **What it shows about you:** you **understand the product** (you named its three real problems from the posting) and you think about **users first**, not technology.
- **Topic it highlights:** performance · correctness · config-driven dashboards, the core of the job.
- **Listen for:** which of the three they name, and why.
- **Your bridge:**
  - **Speed** → *"That's very close to our main accounts table: structure first, details in chunks, caching. 7–12 seconds down to about 3."*
  - **Trust** → *"Same for us: advisors show those numbers to clients. What worked for us is defining each number once, checking it automatically, and making every number traceable back to its source."*
  - **Time to build a dashboard** → *"That's exactly why we built our report designer to be config-driven: one common interface for tables, charts and text, so a new layout is configuration, not code."*
- **Overlap with §4:** if you already asked "where do they feel the most pain today?" at the end of the platform answer, **don't ask Q1 again**. Say: *"You mentioned [speed / trust] earlier. What's making it hard today?"* Then use the same bridge.

### Q2 ⭐ "How is the team approaching the AI features, like natural-language dashboards and AI insights? What does human review look like?"
- **What it shows about you:** you're **excited about where the product is going**, and you think about **AI responsibly** (human review, guardrails), not just hype.
- **Topic it highlights:** AI-assisted analytics, evaluation and guardrails, human-in-the-loop (all in the posting).
- **Listen for:** how far along they are, what they use (LLMs, agents), and how they check AI output.
- **Your bridge:** *"In my own product I built LLM features with structured outputs, validation and human approval before anything is published, so I'd love to contribute there."*

### Q3 ⭐ "What would success look like for this role in the first six months?"
- **What it shows about you:** you think about **delivering results**, not just getting the job. It also tells you **exactly what they expect**.
- **Topic it highlights:** ownership, impact, expectations.
- **Listen for:** the first big project or goal they mention. That's what they really hired for.
- **Your bridge:** *"That fits how I like to start: learn the system and the users first, then own one meaningful feature end to end within the first few months."*

### Backup A "How will the unified Disney+ and Hulu app and the Super Bowl on Disney+ change the demand on the platform?"
- **What it shows about you:** you **follow Disney's news** and connect business events to engineering.
- **Topic it highlights:** scale, peak traffic, cross-service metrics.
- **Listen for:** expected growth, new data, peak moments.
- **Your bridge:** *"Peaks like that are where caching and progressive loading really pay off. It's the same pattern I used on our heaviest screen."*

### Backup B "Who are your heaviest users, and what's the busiest moment for the platform?"
- **What it shows about you:** you think about **real usage and load**, like an owner.
- **Listen for:** executives vs analysts, morning reports, live events.
- **Your bridge:** connect to the advisors who use your platform **all day**.

### Backup C "How far along is the move to config-driven dashboards?"
- **What it shows about you:** you read the posting carefully and care about **scalable design**.
- **Your bridge:** *"My own product works the same way: one generic engine driven by each state's data, with no per-state code."*

### Backup D (ask last, if time allows) "What are the next steps in the process?"
- Shows you're interested and keeps the momentum. Always fine to close with.

### Extra backups (if your main ones were already answered during the call)

**About the team and the work**
- **E. "How is the team structured: how many engineers, and how is the work split between New York and Seattle?"**
  Shows you're picturing yourself on the team. *Bridge:* "I'm used to working across teams and roles, with the PO, BA, QA and my crew."
- **F. "How does the team decide what to build next? Who sets the priorities, and how much input do engineers have?"**
  Shows ownership and interest in product decisions. *Bridge:* "I like being involved early. On my team I bring the technical constraints into planning before we commit."
- **G. "What does a typical week look like for an engineer on this team?"**
  A safe, friendly question that gives you a real picture of the job. *Bridge:* only if something matches, e.g. demos, code review, on-call.
- **H. "How do you work with the data and analytics teams who own the warehouse and metric definitions?"**
  Shows you understand the platform's dependencies and the trust problem. *Bridge:* "In my project, PO and BAs define the numbers and I make sure the pipeline delivers them exactly, so I'm used to that split."

**About the technology**
- **I. "What's the biggest technical challenge on the platform right now, the part of the system you'd most like to improve?"**
  Shows you want hard problems, not easy ones. *Bridge:* connect to performance or correctness (your two strongest stories).
- **J. "How much of the platform is built on top of Looker and the warehouse tools, and how much is your own custom code?"**
  Shows you read the posting and studied their stack (don't ask it if they already explained it). *Bridge:* "That's helpful. I've read up on LookML and Snowflake, and I'd focus on them in my first weeks."
- **K. "What are the team's engineering practices around testing, code review and releases?"**
  Shows you care about quality. *Bridge:* "That fits how I work: spec first, tests, code review with must/should/could priorities, and my own end-to-end checks before delivery."

**About growth and the person you're talking to**
- **L. "What does growth look like for a senior engineer here, for example toward a lead or staff role?"**
  Shows ambition, and it fits your story (vendor → wanting a real growth path). *Bridge:* "That's important to me. I already lead a small crew, and I'd like to keep growing in that direction."
- **M. "What do you enjoy most about working on this team?"**
  Friendly and personal. Managers like answering it, and it builds rapport. No bridge needed: just listen and react naturally.

**Safe closers (always work, even if everything was covered)**
- **N. "Is there anything in my background you'd like me to clarify, or any concern I can address?"**
  Confident, and it gives you a chance to fix a weak spot before the call ends.
- **D. "What are the next steps in the process?"**

**How to choose in the moment:** listen during the interview and **tick off** what they've already covered. At the end, ask **one product question** (Q1, Q2 or I) + **one people question** (Q3, L or M). If time is short, end with **N** or **D**.

**Don't ask:** salary, benefits or vacation (that's for HR) · anything clearly answered in the posting · "What does Pixie & Pulse do?" (you should know).

---

## 12. New facts to add to your CV / playbook
- **PhD studies (not completed):** information technology / mathematics, with chemistry; research on **protein modelling with docking systems, in Python**. **Ural Federal University** (same university as the master's), **2016–2018, about two years in total**: started right after the master's, in information technology, with a professor from another department. Moved to Poland in **2017** for the software developer offer and tried to continue the PhD remotely alongside the job; in **mid-2018** stopped because of the workload. Short version: *"I started a PhD right after my master's and did research in Python. When I moved to Poland in 2017, I kept it going alongside the job for about a year, but in 2018 I chose to focus fully on engineering."*
- **Master's thesis written in Python;** Python used throughout your academic years.
- **Node.js at the bank today:** you use a Node.js **proxy server for the local development environment**; earlier, Node.js for server-side rendering and as a back end.
- **Personal hook:** NHL fan, watches on ESPN; sometimes NBA.
- **Ext JS → React is two stories:** in Krakow (Luxoft Poland) **and** recently at the bank. The bank's main platform was Ext JS; some modules were already rewritten, and you recently migrated Ext JS modules to React yourself. *Say "Ext JS to React migrations, in Krakow and at the bank now."*
- **AI agent orchestration:** built a system where AI agents play roles (product owner/manager, system analysis and design, code review, image/art creation, reviewer) and check each other's work, discussing and brainstorming together. **Built in VehiWheel, your own product, not at the bank.**
- **AI at the bank (be precise):** Copilot, mostly out of the box, plus the enterprise **OpenAI model through internal tools you helped set up**, run from the **command line** inside the project folder to scan, rewrite and check code. No agent orchestration at work, because of the bank's restrictions.
- **How requirements reach you:** PO → manager (the layer between PO and crew leads) → you as crew lead. You join feature discussions; you don't sit with advisors directly. *Never say "I sat with advisors."*
- **Early-project lesson (~2020):** portfolio-management module, old app undocumented; tickets built literally → gaps at demos a few times → you drove reverse-engineering + question lists → more detailed grooming → extra **definition-of-ready** meeting with the business → then design and build; workflow stable within a quarter to half a year; you documented the core logic as specs in **Confluence**.
- **Spec-driven development:** specifications for core logic → tests from specs (TDD/BDD style) → agents do mechanical work → review. Used for the React 19 migration; the team is adopting it.
- **Bank architecture (say "we use" for what others own):** microservices with **Kafka**, **hexagonal / clean architecture (ports and adapters, interfaces)**, **RabbitMQ** in some places; UI = **micro-frontends with Module Federation**, separate build pipelines.
- **Report designer is config-driven:** common interface for every entity (chart, table, text box); UI produces a predefined config; back end uses the same parameters (styling, positioning); tables/charts dynamic (columns, rows from config); no hard-coded logic.
- **Report designer module (this year, at the bank):** canvas with drag and drop; widgets (tables, charts, text); tables with their own columns, rows and nested levels. A more dynamic version of the report builder + Jasper output. **Mention it for Disney**: it's close to configurable dashboards.
- **Earlier internal-tools rewrite:** tools for advisors and home-office users (portfolio management, client information); same stack discussion, same outcome.
- **Since 2017 on the same client's platform:** Luxoft Poland (2017–2019) worked for the same bank.
- **Monitoring at the bank:** Chrome DevTools · Spring Boot Actuator · **Spring Boot Admin Wallboard** · Azure Application Insights · a **tracking ID** per process, logged via **Kafka** across microservices · **saga-style compensating actions** when a step fails ("not fully a saga").
- **CRM:** a **new work project** assigned to you: building UI on **Microsoft Dynamics 365 (D365)**. Probably out of scope for Disney; keep it for CRM-related roles.

---

## 12a. 🅿️ Parked material: the report designer + AI tooling story (mentioned briefly in Q1 and Q3; full version for the AI question)
*You said: park it, maybe for the AI question or elsewhere. Nothing in the finalized answers was changed.*

**The facts (your words, organized):**
- **Timeline:** you did a **proof of concept for the report designer (custom report builder) last year (2025)**; the team **started building it at the beginning of this year (2026)**.
- **Origin of the AI tooling:** during the **React 19 migration** you developed **internal AI tools** around the bank's **enterprise OpenAI model**. They helped you with the migration across the lifecycle: **writing specifications** and **writing test cases**.
- **Same tools, second purpose:** you used those tools to **start building the report designer**:
  - The designers' **mock-ups and templates were in Figma**.
  - You connected a **Figma MCP server** to the AI tooling (run from the **command line**), together with the **codebase, the requirements and the technical context**.
  - The AI analyzed the **mock-ups and styles** and implemented **almost the whole UI from the designs**, in **React** with the right styles. It had some limitations.
  - It was the **second and final round of the POC**, built to **impress the leaders, owners and stakeholders** and get approval. There were **real doubts it was feasible**: people expected something this complex to take **around a couple of years**. With this approach, **the whole UI was built in a couple of months**. ✅ **Approved:** development started after those couple of months of POC work.
  - **Honest follow-up:** because the first version was AI-generated, clean-code practices weren't always applied. The team is now **optimizing it**: **decomposing, breaking down code, making it readable and natural**. *(A good, honest answer if asked "What were the downsides of AI-generated code?")*
- **Specifications for the component library:** you wrote **specifications** so the AI used the bank's **internal component library**: **web components with Shadow DOM**, built to the **business style guide**, instead of native HTML elements (buttons, inputs…).

**Where it could be used (when you decide):**
| Question | How it fits |
|---|---|
| **"How do you use AI in your daily work?"** (§7) | The strongest proof: **AI tools you built → used for the migration (specs + tests) → reused for the Figma → React POC via MCP** that helped get the product approved |
| **"Tell me about a feature you owned from an unclear problem"** (§10a) | Alternative story: **POC → second POC → approval → build** |
| **Config-driven / design questions** | Specs that steer AI to the **component library and style guide** = rules over one-off code |
| **Disagreement** (§10e) | Background: you'd already proven the report designer's approach in the POC |

---

## 13. Practice log
| Date | Question | Status | Fix |
|---|---|---|---|
| Dec 2 | Why Disney | Drafted ✅ | Open with news, not "strong brand"; no Kafka/money; 60 sec |
