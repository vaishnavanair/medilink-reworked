# AI Requirements — MediLink OS

## 1. Every AI Capability

### Current AI Features (Observed)

| Capability | Endpoint | Model | Use Case |
|-----------|----------|-------|----------|
| AI Medical Scribe | `POST /api/ai/scribe` | `llama-3.1-8b-instant` | Convert doctor voice transcript → SOAP clinical note (subjective, objective, assessment, plan, medications) |
| AI Lab Report Translation | `POST /api/ai/report` | `llama-3.3-70b-versatile` | Translate raw lab data (JSON) into plain English patient-friendly explanation |
| AI Clinical Assessment | `POST /api/ai/assessment` | (Groq Llama — unspecified model) | Generate differential diagnoses, ICD-10 codes, recommended investigations and medications from symptoms |
| AI Patient Summary | `POST /api/ai/summary` | (Groq Llama) | Create patient-friendly consultation summary |
| AI Billing Auditor | `prompts/clinical/billing-auditor.txt` | (Groq Llama — prompt only, no route) | Evaluate claim rejection risk and flag missing documentation |
| AI Lab Report Ingestion | `POST /api/lab-reports` | Uses AI report translation | Ingests raw lab data, generates `plainEnglish` and `severity` via AI |

### Recommended Additional AI Capabilities

| Capability | Priority | Description |
|-----------|----------|-------------|
| AI Triage Assistant | P0 | Analyze patient symptoms during kiosk check-in → suggest priority level and recommended doctor specialization |
| AI Drug-Drug Interaction | P0 | Currently rule-based in `ddi/engine.js`. Enhance with LLM for novel interactions not in the rule database |
| AI Claim Audit | P0 | Build the billing auditor into an actual API endpoint. Current prompt exists but no route calls it |
| AI Medication Adherence Chatbot | P1 | WhatsApp-based conversational agent for medication reminders, checking in on side effects, answering medication questions |
| AI Discharge Summary | P1 | Auto-generate discharge instructions from clinical notes |
| AI Smart Search | P1 | Natural language search across patients, visits, lab results, and clinical notes |
| AI Radiology/NLP | P2 | Extract structured findings from free-text radiology reports |
| AI Predictive No-Show | P2 | Predict which patients are likely to no-show based on historical patterns |
| AI Demand Forecasting | P2 | Predict daily patient volume by specialty for staffing optimization |
| AI ICD-10 Auto-Coding | P1 | Suggest ICD-10 codes from clinical notes (currently rule-based keyword matching in `config.js`) |
| AI Revenue Cycle Assistant | P2 | Suggest optimal claim submission timing, identify under-billing patterns |
| AI Clinical Trial Matching | P3 | Match patient profiles against clinical trial criteria |

---

## 2. AI Workflows

### Workflow 1: AI Medical Scribe

```
Doctor opens consultation
       │
       ├── 1. Voice transcript captured (or typed)
       │
       ├── 2. Nurse vitals attached (optional)
       │
       ├── 3. Request sent to /api/ai/scribe
       │      └── Groq API:
       │            ├── system: scribe-system.txt prompt
       │            └── user: transcript + vitals
       │
       ├── 4. AI returns structured JSON
       │      └── { subjective, objective, assessment, plan, medications, status: "DRAFT" }
       │
       ├── 5. Parsed, validated, saved to ClinicalNote (upsert by visitId)
       │
       ├── 6. Audit log: AI_SCRIBE_CLINICAL_NOTE
       │
       ├── 7. Doctor reviews & edits
       │
       ├── 8. DDI evaluation runs automatically on medications
       │      └── evaluateDDI(medications, patientId)
       │
       ├── 9. Clinical compliance evaluation runs
       │      └── evaluateCompliance(note, activeLabs)
       │
       └── 10. Doctor signs → status becomes "SIGNED"
             └── Pharmacist gets notified via Pusher
```

### Workflow 2: Lab Report AI Translation

```
Lab tech enters result data
       │
       ├── 1. Raw lab values saved as JSON to LabOrder.resultData
       │
       ├── 2. POST /api/ai/report with labData
       │      └── Groq API:
       │            ├── system: report-translate.txt prompt
       │            └── user: raw lab JSON
       │
       ├── 3. AI returns { title, plainEnglish, severity, recommendation }
       │
       ├── 4. LabReport created with plainEnglish description
       │
       ├── 5. Audit log: AI_LAB_TRANSLATION
       │
       └── 6. Patient sees plain English version in their dashboard
```

### Workflow 3: Guided Consultation (AI Assessment)

```
Doctor starts Consultation Wizard
       │
       ├── Step 1: Patient Info (load patient demographics, home medications)
       ├── Step 2: Symptoms & Findings (enter chief complaint, examination findings)
       ├── Step 3: AI Assessment
       │      └── POST /api/ai/assessment
       │            └── Returns: assessment, differential diagnoses, ICD-10, investigations, medications, plan
       ├── Step 4: Medication Safety (DDI evaluation, override if needed)
       ├── Step 5: Finalize (AI-generated patient summary, consent check)
       └── Complete → ClinicalNote saved, Visit completed, BillingClaim generated
```

### Workflow 4: Billing Claim AI Audit

```
Cashier creates billing claim
       │
       ├── 1. Visit charges aggregated via billing aggregator
       │
       ├── 2. POST /api/ai/billing-audit (recommended new endpoint)
       │      └── Groq API:
       │            ├── system: billing-auditor.txt prompt
       │            └── user: clinical SOAP note + billing items
       │
       ├── 3. AI returns { rejectionRisk (0-100), missingDocs[] }
       │
       ├── 4. rejectionRisk saved to BillingClaim.rejectionRisk
       │
       └── 5. Admin dashboard displays high-risk claims
```

---

## 3. Prompt Architecture

**Observed:** Flat text files in `prompts/clinical/*.txt`, loaded by `promptLoader.js` with file system caching.

**Recommended architecture:**

```
prompts/
├── clinical/                    # Production prompts (versioned)
│   ├── scribe-system.txt        # AI Medical Scribe v2.1
│   ├── report-translate.txt     # Lab Report Translation v1.3
│   ├── clinical-assessment.txt  # Clinical Assessment v2.0
│   ├── summary-patient.txt      # Patient Summary v1.0
│   └── billing-auditor.txt      # Billing Auditor v1.0
├── chat/                        # Conversation templates
│   ├── adherence-assistant.txt  # Medication adherence chatbot
│   └── triage-assistant.txt     # Pre-check-in triage
├── templates/                   # Message templates (Twilio/WhatsApp)
│   ├── adherence-alarm.txt
│   ├── consent-request.txt
│   ├── wait-time-sms.txt
│   └── patient-summary.txt
├── system/                      # System-level prompts
│   ├── guardrails.txt           # Shared safety instructions
│   └── output-format.txt        # JSON schema definitions
└── config/                      # Prompt metadata
    ├── prompts.yaml             # Model, temperature, max_tokens per prompt
    └── versions.yaml            # Change log per prompt version
```

**Prompt structure (recommended):**

Each prompt should follow this structure:

```
## SYSTEM INSTRUCTION
You are [role]. Your task is [task description].

## CONTEXT
[Background information the AI needs]

## RULES
1. [Rule 1 — e.g., No hallucination]
2. [Rule 2 — e.g., Use formal medical terminology]
3. [Rule 3 — e.g., Return ONLY valid JSON]

## OUTPUT FORMAT
{
  "field1": "description",
  "field2": "description"
}

## EXAMPLES
Input: [...]
Output: [...]
```

**Prompt versioning:**
- Store version hash with each prompt file
- Track prompt changes in `prompts/config/versions.yaml`
- Log which prompt version was used for each AI call in audit log
- A/B test prompt variants with different model parameters

---

## 4. Context Management

**Observed:** Each AI call is stateless. Full prompt + single-turn user message sent to Groq. No conversation history is maintained.

**Recommended:**

| Use Case | Context Strategy |
|----------|-----------------|
| AI Scribe | Single-turn — transcript + vitals → SOAP note. No history needed. |
| Lab Translation | Single-turn — raw data → plain English. No history needed. |
| Clinical Assessment | Single-turn — symptoms + findings → assessment. Could benefit from patient history context. |
| Patient Summary | Single-turn — clinical note → summary. No history needed. |
| Billing Audit | Single-turn — note + items → risk score. Could benefit from historical claim data. |
| Adherence Chatbot | Multi-turn — conversation history with patient. Needs sliding window of last 10-20 messages. |
| Smart Search | Multi-turn — refine search based on previous results. |

**For multi-turn use cases (chatbot, smart search):**
- Keep last N exchanges in session (Redis cache, TTL 30 min)
- Summarize older context when window is exceeded
- Include patient context (name, age, medications) as system message

---

## 5. Memory Strategy

**Observed:** No persistent memory across AI calls. No user preference learning.

**Recommended:**
- **Doctor preferences:** Preferred medication choices, diagnosis patterns — stored in `Doctor` model as JSON preferences
- **Patient context:** Known allergies, chronic conditions, medication history — fetched from DB and injected into prompt context
- **Chatbot memory:** Last 20 messages stored in Redis per patient session
- **No persistent model fine-tuning** — use prompt engineering + few-shot examples instead of fine-tuning for initial production

---

## 6. RAG Requirements

**Observed:** No RAG (Retrieval-Augmented Generation) implemented.

**Potential RAG use cases:**

| Use Case | Document Source | Retrieval Strategy |
|----------|----------------|-------------------|
| Drug Interaction Knowledge | DrugBank, FDA labels, medical literature | Vector search on drug interaction documents |
| Clinical Guidelines | Hospital protocol documents, WHO guidelines | Vector search per diagnosis |
| ICD-10 Coding | ICD-10 code database (full) | Hybrid: keyword + vector search |
| Patient History | Past clinical notes for same patient | Structured DB query (not RAG) |

**Recommended initial RAG system:**
- Embedding model: `text-embedding-3-small` (OpenAI) or `BAAI/bge-small-en-v1.5` (open source)
- Vector store: `pgvector` extension on PostgreSQL (no additional infrastructure)
- Chunking: 500 tokens with 50 token overlap, markdown-aware splitter
- Retrieval: Top-5 chunks, reranked by cosine similarity
- Use case: Only implement RAG for the adherence chatbot and smart search initially

---

## 7. Embedding Strategy

| Use Case | Model | Dimensions | Storage |
|----------|-------|------------|---------|
| Clinical documents | `text-embedding-3-small` | 1536 | pgvector |
| Patient search | `text-embedding-3-small` | 1536 | pgvector |
| Drug interactions | Custom (BERT-based clinical) | 768 | pgvector |

**Batch embedding:**
- Embed all new/updated documents daily via cron job
- Embed on-the-fly for real-time search (acceptable latency < 500ms)
- Incremental updates only (avoid re-embedding entire corpus)

---

## 8. Model Selection

**Observed provider: Groq**

| Task | Current Model | Recommended Production Model | Rationale |
|------|---------------|------------------------------|-----------|
| AI Scribe | `llama-3.1-8b-instant` | `llama-3.1-8b-instant` or `llama-3.3-70b-versatile` | 8B is fast and cheap. 70B for higher quality if needed. |
| Lab Translation | `llama-3.3-70b-versatile` | `llama-3.3-70b-versatile` | Needs higher comprehension for medical data. |
| Clinical Assessment | (not specified) | `llama-3.3-70b-versatile` | Needs clinical reasoning capability. |
| Patient Summary | (not specified) | `llama-3.1-8b-instant` | Simple summarization — 8B is sufficient. |
| Billing Audit | (not specified) | `llama-3.3-70b-versatile` | Needs nuanced understanding of medical billing. |
| Adherence Chatbot | N/A | `llama-3.1-8b-instant` | Conversational — speed over accuracy. |

**Provider strategy:**
- **Primary:** Groq (lowest latency, competitive pricing, good for real-time)
- **Fallback:** OpenAI GPT-4o-mini (higher reliability SLA)
- **Specialized:** Anthropic Claude 3.5 Sonnet for clinical assessment (best medical reasoning in benchmarks)
- **Local inference for PHI-sensitive data:** Ollama with Llama 3 (8B) for on-premise deployment

**Model router pattern:**
```
User Request → Model Router
  ├── Task classification (table above)
  ├── Check primary model availability
  ├── If primary unavailable → fallback
  ├── If both unavailable → graceful degradation (cached response / error message)
  └── Log model used, latency, tokens consumed
```

---

## 9. Streaming Responses

**Observed:** Non-streaming. Full response returned from LLM, then parsed, then sent to client.

**Recommended for real-time use cases:**
- **AI Scribe:** Streaming response to show SOAP note being generated in real-time. Doctor sees text appear as the model generates it.
- **Patient Summary:** Streaming response for better UX.
- **Adherence Chatbot:** Streaming is essential for conversational feel.

**Implementation:**
- Use Groq's streaming API (`stream: true`)
- Server-Sent Events (SSE) from Next.js API route to client
- Client accumulates streamed tokens into a buffer
- Parse complete JSON at end of stream
- Show intermediate text (just the `subjective` field appearing first, then `objective`, etc.)

---

## 10. Function Calling

**Observed:** No function calling / tool use implemented.

**Recommended for the adherence chatbot:**
```
Available tools:
- snoozeReminder(reminderId, duration_minutes): Snooze a medication reminder
- logAdherence(reminderId, took_medication: boolean): Log that patient took/didn't take medication
- getMedicationInfo(medicationName): Look up medication details, side effects, interactions
- escalateToDoctor(patientId, concern): Send urgent message to doctor
- scheduleFollowUp(patientId, reason, urgency): Schedule follow-up appointment
```

**For the smart search:**
```
- searchPatients(query, filters): Search patient records
- searchLabResults(patientId, testName, dateRange): Search lab results
- searchClinicalNotes(patientId, keyword): Search within notes
```

---

## 11. AI Security

| Concern | Mitigation |
|---------|-----------|
| PHI leakage in prompts | Prompts are static files with no patient data. Only user message contains PHI. Clear logs after processing. |
| PHI in logs | Sentry PHI scrubbing configured. AI response logging must strip PHI fields before storage. |
| Prompt injection | Input sanitization: strip control characters, validate transcript length (< 5000 words), rate limit per user. |
| Model jailbreaking | System prompt includes guardrails: "Never include disclaimers", "Only return valid JSON", "Never diagnose conditions." |
| Training data exposure | Use models with no training on user data (Groq API, OpenAI API — opt out of training). |
| Output validation | Parse JSON response. Reject if malformed. Validate against expected schema. Fall back to error message. |
| Audit trail | Every AI call logged: userId, action, model, prompt version, token count, latency, outcome. |
| Data residency | Choose model providers with data processing in required jurisdiction. Groq: US. |

---

## 12. Hallucination Mitigation

| Strategy | Implementation |
|----------|---------------|
| Low temperature | Scribe: 0.1, Report: 0.4. Low temperature reduces creativity/hallucination. |
| Structured output | `response_format: { type: 'json_object' }` forces JSON-only output. |
| Schema validation | Zod schema validation on AI response before saving to database. |
| Human-in-the-loop | All AI output is marked "DRAFT" — requires physician signature. |
| Output confidence | For lab translation, store both raw data and AI-translated text together. |
| Information grounding | Pass lab data as structured JSON, not narrative text — reduces misinterpretation. |
| Dose hallucination rule | "If a dosage wasn't mentioned, leave it blank for the doctor to fill." |
| No diagnosis rule | Report translation: "NEVER diagnose a condition. You are explaining, not diagnosing." |
| Fallback content | If AI fails or returns invalid JSON, show original data without AI interpretation. |

---

## 13. Guardrails

**Hard guardrails (system-enforced, cannot be overridden):**

1. **No diagnosis in patient-facing content:** Lab report translations must never state "You have X disease." Only explain values.
2. **DRAFT by default:** Every AI-generated clinical note starts as DRAFT. Doctor must sign.
3. **No PHI in logs:** All logging of AI inputs/outputs must strip patient name, phone, address before persistence.
4. **Output schema validation:** Non-conforming responses are rejected and trigger a retry (max 2).
5. **Rate limiting:** Per-user AI call limits enforced to prevent abuse.
6. **Audit logging:** Every AI interaction logged for compliance.

**Soft guardrails (UI-enforced, can be overridden by authorized users):**

1. **DDI warnings:** Pharmacist can override with documented reason.
2. **Consent verification:** Doctor can use emergency bypass (logged).

---

## 14. Guardrails (Recommended Additional)

1. **Toxicity filter:** Screen AI outputs for inappropriate content before displaying to patient.
2. **Factual consistency check:** For lab report translations, verify that severity classification (NORMAL/LOW/HIGH/CRITICAL) is consistent with numerical reference ranges.
3. **Age-appropriate language:** Pediatrics mode — use simpler language for children/parents.
4. **Language localization:** Support Hindi, Spanish, Arabic translations for patient-facing content.
5. **Crisis detection:** If patient mentions suicidal ideation, self-harm, or abuse, trigger alert to doctor/admin immediately.

---

## 15. Evaluation

| Metric | Measurement | Target |
|--------|-------------|--------|
| AI Scribe accuracy | Random audit: compare AI SOAP note vs. doctor-verified note. Score structure, completeness, correctness. | > 90% agreement |
| Lab translation accuracy | Medical expert review of plainEnglish vs. actual lab values. | > 95% |
| Billing audit precision | Compare AI-predicted rejection risk with actual claim outcome. | Precision > 80% |
| Prompt adherence | % of responses that return valid JSON matching schema. | > 99% |
| Hallucination rate | % of responses containing factually incorrect medical information. | < 1% |
| Latency P50 | Time from request to response for AI Scribe. | < 3 seconds |
| Latency P95 | Time from request to response for AI Scribe. | < 8 seconds |
| Uptime | AI provider availability. | > 99.5% |
| Cost per scribe | Average cost per AI scribe call. | < $0.01 |

**Evaluation framework:**
- Weekly automated test: run predefined test cases through each AI endpoint, compare against expected output
- Monthly manual audit: random sample of 50 AI outputs reviewed by clinical staff
- Production monitoring: track error rate, latency, token count per endpoint in dashboards
- A/B testing: gradually roll out prompt changes with control/treatment groups

---

## 16. Cost Optimization

| Strategy | Impact |
|----------|--------|
| Use smaller model for simpler tasks | Scribe uses 8B model (~$0.10/M tokens) vs 70B (~$0.80/M tokens) |
| Prompt compression | Shorter prompts = fewer tokens = lower cost. Current prompts are well-optimized. |
| Response caching | Cache identical lab test translations for common test panels (same results → same translation) |
| Request batching | Not applicable for real-time use cases |
| Token budget management | `max_tokens: 512` for report, `1024` for scribe. Keep tight. |
| Fallback model cascade | Try cheap model first, escalate to expensive model if confidence low |
| Query deduplication | Don't re-translate the same lab result multiple times |
| Groq free tier | Currently using Groq free tier. Production will need paid tier. Estimate: ~$50/month for 1000 consultations. |

**Estimated monthly AI costs (5000 consultations):**
| Task | Calls/month | Model | Cost |
|------|-------------|-------|------|
| AI Scribe | 5000 | Llama 3.1 8B | ~$7.50 |
| Lab Translation | 3000 | Llama 3.3 70B | ~$36.00 |
| Clinical Assessment | 1000 | Llama 3.3 70B | ~$12.00 |
| Patient Summary | 4500 | Llama 3.1 8B | ~$6.75 |
| Billing Audit | 500 | Llama 3.3 70B | ~$6.00 |
| **Total** | **14,000** | | **~$68.25/month** |

---

## 17. Caching

**Current:**
- Prompt files cached in memory by `promptLoader.js` (`Map` with file path as key)

**Recommended additions:**

| Cache Target | Type | TTL | Strategy |
|-------------|------|-----|----------|
| AI responses (lab report translation) | Value cache (Redis) | 7 days | Same lab data → same translation. Key: hash of labData JSON. |
| AI responses (patient summary) | Value cache (Redis) | 24 hours | Same clinical note → same summary. Key: clinicalNoteId. |
| Drug interaction data | In-memory | Startup | Loaded once at boot from config (already done). |
| Model availability | Health check cache | 5 minutes | Cache Groq API health status to avoid repeated failed calls. |
| Embedding vectors | pgvector | Permanent | Only recompute when source document changes. |

---

## 18. Observability

**Current:**
- Console logging of AI errors
- Sentry error tracking

**Recommended AI-specific observability:**

| Data Point | Where | Purpose |
|------------|-------|---------|
| Request/response payload | Log file (PHI-scrubbed) | Debugging, prompt improvement |
| Token count (input + output) | Metrics dashboard | Cost tracking, budget alerts |
| Latency breakdown | Datadog/Sentry span | Identify slow models/endpoints |
| Error rate by endpoint | Dashboard/alert | Detect AI provider issues |
| Response validation failure rate | Dashboard | Detect prompt drift |
| Model version in use | Config metric | Track deployment of new models |
| Cache hit rate | Dashboard | Measure caching effectiveness |
| Cost per consultation | Business dashboard | Unit economics tracking |

**Recommended logging format for each AI call:**

```json
{
  "event": "ai.inference",
  "timestamp": "2026-06-30T12:00:00Z",
  "userId": "user_abc",
  "action": "AI_SCRIBE",
  "promptVersion": "scribe-system-v2",
  "model": "llama-3.1-8b-instant",
  "provider": "groq",
  "inputTokens": 450,
  "outputTokens": 320,
  "latencyMs": 1840,
  "success": true,
  "validationPassed": true,
  "cacheHit": false,
  "cost": 0.0003,
  "responseSize": 2800
}
```

---

## 19. Future AI Roadmap

| Phase | Capability | Timeline | Complexity |
|-------|-----------|----------|------------|
| 1 | Streaming AI responses | Month 1 | Medium |
| 1 | Billing auditor API endpoint | Month 1 | Low |
| 1 | Adherence chatbot (WhatsApp) | Month 2 | High |
| 2 | ICD-10 auto-coding with LLM | Month 2 | Medium |
| 2 | Smart search (RAG over patient records) | Month 3 | High |
| 2 | Predictive no-show model | Month 3 | Medium |
| 3 | Multi-provider model router | Month 4 | Medium |
| 3 | On-premise inference (Ollama) | Month 4 | High |
| 3 | RAG for clinical guidelines | Month 5 | High |
| 3 | A/B testing framework for prompts | Month 5 | Medium |
| 4 | AI triage at kiosk | Month 6 | High |
| 4 | Voice-to-text (whisper) for scribe | Month 6 | Medium |
| 5 | Clinical trial matching | Quarter 3 | Very High |
| 5 | Predictive demand forecasting | Quarter 3 | High |
| 5 | Revenue cycle optimization | Quarter 4 | Medium |
