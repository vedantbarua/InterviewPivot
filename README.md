# InterviewPivot --- System Blueprint (MVP → v1)

## 1) Product Scope (MVP)

-   **Job Tracker & Timeline:** Save JDs (URL/text), log applications,
    pipeline statuses (Saved → Applied → Interview → Offer → Closed),
    auto follow-ups (T+3/T+7 days).
-   **Resume Review & Gap Analysis (RAG):** Parse resume(s) + JD,
    extract skills, show matched/missing with **citations** to exact
    lines.
-   **Tentative ATS Score:** Transparent rubric (coverage, seniority
    fit, formatting, impact, must-haves) with sub-scores + action items.
-   **Agentic Learning Plan:** Propose steps/resources per missing skill
    with hours estimate; add tasks and optional calendar export (.ics).
-   **Daily Routine:** Quote of the day, daily goal (e.g., 5 apps),
    checklist of due tasks.

------------------------------------------------------------------------

## 2) Architecture

    Frontend (Next.js/React + Tailwind)
        ├─ Dashboard (today, quotes, tasks, goal)
        ├─ Jobs & Applications (CRUD, pipeline, detail)
        ├─ Resume Manager (uploads, versions)
        └─ Analysis Views (ATS score, gaps with citations, learning plan)

    Backend API (FastAPI)
        ├─ AuthN/Z (JWT/OAuth)
        ├─ Application Logic (scoring, reminders, planner)
        ├─ RAG Service (retrieve → rerank → synthesize with citations)
        ├─ Parsers (resume/JD extractors)
        └─ Task Scheduler (follow-ups, daily jobs)

    Data Layer
        ├─ Postgres (relational: users, jobs, applications, tasks, resumes, skills)
        ├─ Qdrant (vector: jd/resume/notes/resources chunks + metadata)
        └─ Object Storage (S3/GCS: file uploads)

    Models & Tools
        ├─ Embeddings: bge-m3 (multilingual) or e5-large
        ├─ Reranker: bge-reranker-base
        ├─ LLM: Open source (Llama 3.x 8B/70B) or API (OpenAI/Anthropic)
        └─ Utilities: HTML/PDF loaders, OCR (as needed), .ics generator

------------------------------------------------------------------------

## 3) Data Model (Relational, MVP)

-   `users(id, email, tz, created_at)`
-   `companies(id, name, url)`
-   `jobs(id, company_id, title, location, source_url, jd_text, posted_at)`
-   `applications(id, user_id, job_id, status, applied_at, next_action_at, notes)`
-   `resumes(id, user_id, file_url, parsed_json, created_at, active)`
-   `contacts(id, job_id, name, email, role)`
-   `tasks(id, application_id, type, due_at, done_at, payload_json)` //
    follow_up, learn, review
-   `skills(id, name, ontology_tag)`
-   `skill_gaps(id, application_id, skill_id, severity, rationale_text)`
-   `learning_plans(id, application_id, plan_json, total_hours)`

**Vector collections** - `jds`, `resumes`, `notes`, `resources` -
metadata: `{ doc_id, app_id, section, page, skill[], timestamp }`

------------------------------------------------------------------------

## 4) Key Workflows

### A) Add Job → Score → Plan

1.  **Input JD:** paste URL/text.\
2.  **Extract:** LLM + rules → titles, skills, must-haves.\
3.  **RAG:** retrieve resume snippets; rerank; produce coverage map with
    **citations**.\
4.  **ATS Score:** compute sub-scores; display evidence and quick
    fixes.\
5.  **Plan:** agent suggests learning steps & hours; create tasks;
    optional .ics export.

### B) Daily Progress

-   On open: fetch due tasks (follow-ups + learning), show daily goal
    and quote, prompt to log new applications.

### C) Follow-Up Engine

-   Rules: if `Applied` and `days_since_applied ∈ {3,7}`, generate
    `follow_up` task; draft email (user sends manually).

------------------------------------------------------------------------

## 5) ATS Scoring (Transparent Rubric)

-   **Keyword & Concept Coverage (0--40):** cosine overlap JD↔resume;
    list missing high-weight terms (cited).\
-   **Seniority Fit (0--20):** title similarity + years signals in
    resume summary.\
-   **Formatting/Parse Health (0--15):** section detection, contact
    info, parse quality flags.\
-   **Impact Evidence (0--15):** metric-bearing bullets (STAR).\
-   **Must-Haves (0--10):** certifications/clearances/tools explicitly
    required.

> Every sub-score shows linked evidence chips (JD lines / resume
> chunks). Prominent disclaimer: approximation, for guidance only.

------------------------------------------------------------------------

## 6) Agent & RAG Design

**Planner tools**\
- `retrieve_chunks(query, scope={jd|resume}, k=20)`\
- `estimate_hours(skill)` → heuristic ranges (tooling 3--8h, framework
20--40h, new language 60--120h) adjusted by user history\
- `calendar_export(plan_json)`\
- `email_draft(type, context)`

**Reasoning loop**\
- Plan → Act (tool) → Observe → Update plan; stop on confidence/coverage
thresholds.\
- Safety: read-only web fetch (MVP), user review before any outbound
message.

**Chunking**\
- Semantic chunking 200--400 tokens, 40--60 token overlap; store
section/page for citations.

------------------------------------------------------------------------

## 7) API Contract (FastAPI, MVP)

-   `POST /jobs { jd_text|jd_url } → { job_id }`\
-   `POST /applications { job_id } → { application_id }`\
-   `POST /resumes { file } → { resume_id }`\
-   `POST /score { application_id, resume_id } → { overall, subscores{}, gaps[], citations[] }`\
-   `POST /plan { application_id, gaps[] } → { plan_json, total_hours, tasks[] }`\
-   `GET /today → { quote, tasks[], goal, progress }`\
-   `POST /tasks/{id}/done → { ok }`\
-   `GET /applications/{id} → detail (timeline, contacts, tasks, analysis)`

------------------------------------------------------------------------

## 8) Frontend (Next.js/React)

**Pages/Views** - Dashboard: quote, today's goal, due tasks, "Log
application" - Jobs: list + create from JD URL/text - Application
Detail: ATS card, gaps w/ citations, learning plan, timeline, contacts -
Resumes: upload/view/activate, diff between versions - Settings: daily
goal, reminder offsets, timezone

**UX details** - Chips for evidence (e.g.,
`[JD • Requirements • line 12]`, `[Resume • Projects • p2]`) - One-click
"Add to learning plan" - Inline quick fixes (suggested bullet edits)

------------------------------------------------------------------------

## 9) Evaluation & QA

-   **Extraction accuracy:** measure precision/recall vs. 50 labeled
    JDs.\
-   **RAG grounding:** % of claims with at least one valid citation.\
-   **Score stability:** minor resume edits → predictable sub-score
    changes.\
-   **User metrics:** daily goal adherence, follow-up completion rate,
    improvement in coverage after suggestions.

------------------------------------------------------------------------

## 10) Security & Privacy

-   PII encrypted at rest; TLS everywhere; short-lived signed URLs for
    files.\
-   Redact emails/phones in logs; configurable retention.\
-   Per-user data isolation at query and index (metadata filter on
    user_id).\
-   Role: read-only for any retrieval tools; no automatic outreach.

------------------------------------------------------------------------

## 11) Infra & DevOps

**Local (fast dev)**\
- Docker Compose: `api`, `web`, `qdrant`, `postgres`.\
- Hot-reload for API/Web.

**Staging/Prod**\
- Kubernetes (EKS/GKE): Deployments, Services, Ingress (cert-manager),
HPA, PDBs.\
- Managed Postgres (RDS/Cloud SQL); Qdrant StatefulSet (staging) or
managed/replicated for prod.\
- Secrets via K8s Secrets or ExternalSecrets (AWS/GCP managers).\
- Observability: OpenTelemetry traces for LLM/tool calls; Prometheus +
Grafana.

**Terraform (cloud-agnostic pattern)**\
- Modules: `vpc`, `eks/gke`, `rds/cloudsql`, `ecr/artifact-registry`,
`s3/gcs`, `iam`.\
- IRSA/Workload Identity for pod → cloud access; Route53/CloudDNS for
domain; ACM/Managed certs.

**CI/CD (GitHub Actions)**\
- Build & push Docker images to registry on push.\
- Helm deploy on tag/release; gated `terraform apply` for infra
changes.\
- Secrets stored in repo/org secrets.

------------------------------------------------------------------------

## 12) Milestones (2 Sprints)

**Sprint 1 (Foundation & Core) --- 1.5 weeks**\
- Repo + Compose; Auth; CRUD jobs/apps; reminders; daily view.\
- Resume upload + basic parsing; JD ingestion; simple coverage check.\
- UI for dashboard, jobs, application detail (skeleton).

**Sprint 2 (RAG & Agent) --- 1.5 weeks**\
- Vector index + reranker; citations in gap analysis.\
- ATS scoring rubric + UI with sub-scores and quick fixes.\
- Learning plan agent + .ics export; instrumentation & mini-eval.

------------------------------------------------------------------------

## 13) Configuration & Defaults

-   Daily goal: **5 applications/day** (user-configurable).\
-   Follow-up offsets: **T+3** and **T+7** (configurable).\
-   Models: **bge-m3** embeddings, **bge-reranker-base**, LLM **Llama
    3.1-8B** (switchable via env to API providers).\
-   Chunk size: **300 tokens**, overlap **50**.\
-   Top-k: retrieve **20**, rerank to **6** for synthesis.

------------------------------------------------------------------------

## 14) Prompts (Initial)

**System (scoring & gaps)**\
"You are a meticulous job-search copilot. Use only retrieved text from
the JD and resume. For each claim, include a citation chip with section
and line/page. If evidence is missing, say you don't know."

**User (scoring request)**\
"Score this application. Return 1) 3--5 bullet summary, 2) overall score
and sub-scores, 3) matched/missing skills with citations, 4) 3 quick
fixes to improve coverage."

**Agent Planner**\
"Goal: create a learning plan to cover gaps within {N} days. Steps: rank
gaps by impact, assign hours from heuristic table, pick ≤3 resources per
skill, build timeline, output tasks and optional .ics summary."

------------------------------------------------------------------------

## 15) Risks & Mitigations

-   **Resume parse errors:** surface parse health & let users edit
    parsed fields; recommend uploading DOCX if PDF fails.\
-   **Over-strict scoring:** allow weight sliders; show exactly how each
    point was earned.\
-   **Latency from reranking/LLM:** cache embeddings; pre-parse resumes;
    stream partial UI results.\
-   **User trust:** always show citations; never fabricate; clear
    "approximation" notices.
