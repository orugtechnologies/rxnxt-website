# [PRD / Production Spec] AI Entity Extraction & Adaptive Intent Engine
**Product:** RxNXT Cloud (0→1 B2B Workflow & AI Platform)  
**Author:** Product Lead  
**Status:** Live in Production (v1.4)  
**Target SLA:** <800ms P95 Latency | **Engineering Partners:** Principal Backend & Frontend Engineers  
**Live Platform:** [https://www.rxnxt.in](https://www.rxnxt.in)

---

## 1. Executive Summary & Problem Statement
* **The Problem:** In fast-paced B2B clinical consultation & procurement workflows, users type shorthand, informal codes, and unstructured clinical/catalog notes. Traditional relational queries fail if there is a single typo, forcing users to perform repetitive manual dropdown selections (average task time: 94 seconds).
* **Objective:** Design an AI-assisted pipeline that ingests unstructured natural language inputs, extracts key entities with confidence scoring, and resolves intent against indexed databases in <30 seconds total workflow time.

---

## 2. Success Metrics & Guardrails
| Metric | Pre-AI Baseline | Target SLA | Production Result | Business Impact |
| :--- | :--- | :--- | :--- | :--- |
| **End-to-End Workflow Latency** | 94 seconds | < 40 seconds | **28 seconds (-70%)** | Tripled daily user throughput |
| **Search-to-Selection Conversion** | 62% | > 85% | **91.4%** | Eliminated manual catalog drop-offs |
| **Unstructured Entity Extraction Accuracy** | N/A (Manual) | > 92% | **96.8%** | High trust; manual overrides dropped to 3.2% |
| **End-User Retention Loop** | Static calendar | +15% revisit | **+25% Patient Revisit** | Direct revenue booster for client clinics |

---

## 3. Architecture & Execution Pipeline
1. **Input Phase:** User enters shorthand text (e.g., abbreviations, dosages, or unstructured line items). Client debounces keystrokes (250ms).
2. **Preprocessing & Fuzzy Match:** Dual-layer search:
   - *Layer 1 (Local cache & fuzzy match):* Levenshtein distance $\le 2$ against the user's top-50 historical preferences.
   - *Layer 2 (NLP Entity Extractor):* Tokenizes input, identifies named entities (drug/SKU, dosage, frequency, duration).
3. **Intent Ranking:** Candidates are scored via a hybrid ranking model:
   $$\text{Rank Score} = (\text{Similarity Score} \times 0.6) + (\text{User Frequency Weight} \times 0.3) + (\text{Global Popularity} \times 0.1)$$
4. **Resolution & Dispatch:** Parsed entities populate downstream state (automated patient schedule & WhatsApp notification trigger) upon 1-click confirmation with zero duplicate triggers.

---

## 4. Airtight Edge Cases & Graceful Degradation Matrix (Engineering-Critical)

### Case A: Low AI Confidence Score (<0.75) or Ambiguous Match [P0 Failure Guard]
* **Behavior:** The system MUST NOT auto-commit. Doing so corrupts clinical or sourcing data.
* **Resolution Logic:** Highlight top-3 candidate pills with amber border. Keep original typed string in the input field. Trigger telemetry event `ai_low_confidence_fallback` with token payload for retraining.

### Case B: Upstream AI Service Timeout / Latency (>1,000ms SLA breach) [Resilience]
* **Behavior:** The UI must never freeze or display an infinite spinner during fast live entry.
* **Resolution Logic:** Abort LLM call at 1,000ms strict timeout. Silently fall back to deterministic Postgres Trigram index (`pg_trgm`) search. User sees search results within 60ms, unaware of the microservice hiccup.

### Case C: Network Interruption During Downstream Dispatch [Idempotency]
* **Behavior:** User clicks 'Save & Dispatch' during flaky connectivity, retrying twice.
* **Resolution Logic:** Frontend attaches a client-generated UUID4 `idempotency_key` to the dispatch payload. Backend Redis cache checks key validity for 300 seconds. Duplicate calls return HTTP 200 with existing confirmation without sending duplicate notifications.

---

## 5. API Contract & Schema

### `POST /api/v1/intent-engine/resolve`
**Headers:** `Authorization: Bearer <JWT>`, `Content-Type: application/json`

#### Request Payload:
```json
{
  "request": {
    "session_id": "sess_89410_ak",
    "raw_input": "amxclv 625 1-0-1 5d af",
    "input_mode": "inline_shorthand",
    "idempotency_key": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"
  }
}
```

#### Response Payload (Status 200 OK):
```json
{
  "status": "resolved",
  "execution_time_ms": 184,
  "confidence_score": 0.982,
  "matched_entity": {
    "id": "SKU_MED_625",
    "canonical_name": "Amoxicillin + Clavulanic Acid 625mg",
    "parsed_attributes": {
      "dosage": "625mg",
      "frequency": "1-0-1",
      "duration": "5 days",
      "instructions": "After Food"
    }
  },
  "downstream_action": {
    "channel": "WHATSAPP_AUTOMATION",
    "payload_ready": true,
    "preview": "Take 1 tablet in morning and 1 at night after food for 5 days."
  }
}
```

---

## 6. Telemetry & Analytics Instrumentation (PostHog / Mixpanel)
* `event: input_query_started` (properties: `session_id`, `input_length`)
* `event: candidate_selected` (properties: `rank_position`, `time_to_select_ms`, `was_fuzzy_match`)
* `event: manual_override_clicked` (properties: `raw_input`, `top_suggested_entity`)
* `event: workflow_completed` (properties: `total_workflow_time_sec`, `steps_taken`)

---

## 7. Direct Application to Soarix B2B Sourcing
* **Autonomous RFQ Ingestion:** The exact NLP parsing engine used here translates 1:1 to extracting raw buyer RFQs (PDFs, spreadsheets, emails) into structured Bill of Materials (BOM) line-items.
* **Supplier Catalog Matching:** The fuzzy matching & weighted ranking model solves Soarix's supplier discovery problem across fragmented manufacturer catalogs.
* **Zero-Tolerance Edge Cases:** Sourcing orders have strict tolerances, MOQs, and certifications—just like clinical safety schedules. Missing an edge case causes commercial breakdown.
