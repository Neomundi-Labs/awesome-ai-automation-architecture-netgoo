# Production Failure Protocols

Deterministic engineering protocols for handling production failures in AI automation systems.

## 1. Enrichment API 429 Cascade

**Severity:** P0
**Category:** Data Pipeline

### Problem
Clay provider hits rate limit mid-waterfall. Agent 2 receives null enrichment data, marks lead as qualified, burns domain reputation.

### Root Cause
Single-provider dependency without fallback routing. Rate limit not detected at edge, propagates through entire pipeline.

### Fix Protocol
1. **WCEI waterfall routing** across 50+ providers
2. **Exponential backoff**: initial 500ms, max 32s, 5 retries
3. **Null payload auto-routed** to quarantine queue
4. **Circuit breaker** opens after 5 failed connects

### Prevention
- Configure multi-provider fallback at ingestion edge
- Set rate limit alerts at 80% threshold
- Monitor WCEI score daily

---

## 2. Database Connection Pool Exhaustion

**Severity:** P0
**Category:** Infrastructure

### Problem
At 12 concurrent executions, n8n workers open 15+ DB connections each. PostgreSQL max_connections (default 100) exhausted. New executions hang, queue backlog grows exponentially.

### Root Cause
Direct connection pooling from workers to PostgreSQL without a connection pooler. Each worker opens its own pool, leading to connection multiplication.

### Fix Protocol
1. **PgBouncer in transaction mode** with pool_size=15 per worker
2. **Total connections capped** at (workers × 15)
3. **Queue overflow** routed to Redis buffer with 500ms delay
4. **max_client_conn=500** for PgBouncer

### Prevention
- Always use PgBouncer for n8n worker clusters
- Set connection pool alerts at 80% utilization
- Test connection limits during load testing

---

## 3. Saga Compensation Failure

**Severity:** P1
**Category:** Data Consistency

### Problem
Multi-system operation: HubSpot write succeeds, Clay enrichment succeeds, Smartlead sync fails. Compensating transaction to rollback HubSpot also fails (API 503). Data inconsistency: lead exists in HubSpot but not Smartlead, duplicate on retry.

### Root Cause
No dead letter queue for failed compensations. Compensating transactions retried indefinitely without escalation.

### Fix Protocol
1. **Dead Letter Queue** for failed compensations
2. **Idempotency key** = SHA-256(lead_id + operation_type)
3. **Retry compensation 3x** with exponential backoff
4. **Alert admin webhook** on final failure
5. **Manual reconciliation queue** for unresolved cases

### Prevention
- Design all multi-system operations with compensating transactions
- Test compensation paths during deployment
- Monitor DLQ size and alert on growth

---

## 4. LLM Personalization Hallucination

**Severity:** P1
**Category:** AI Agent

### Problem
Agent 3 receives incomplete company context (null funding data), invents fake funding round in outreach copy. Recipient calls out inaccuracy, brand reputation damaged.

### Root Cause
No schema validation gate before LLM personalization. Agent assumes all context fields are populated.

### Fix Protocol
1. **Schema validation gate** rejects incomplete payloads
2. **Agent System Prompt** enforces "only state facts present in context; mark unknown fields as [not verified]"
3. **Output validation** checks for hallucinated data patterns
4. **Human review** for high-value leads

### Prevention
- Always validate context payloads before LLM processing
- Include explicit "unknown field handling" in system prompts
- Add output validation for factual claims

---

## 5. Smartlead Sending Domain Burn

**Severity:** P0
**Category:** Deliverability

### Problem
New sending domain ramps too fast (500 emails/day from day 1). ESP flags domain as spam source. Deliverability drops from 98% to 12% in 48 hours.

### Root Cause
No warmup protocol for new sending domains. Instant full-volume sending triggers ESP spam filters.

### Fix Protocol
1. **Dedicated IP warmup protocol**:
   - Day 1-7: 20 emails/day
   - Day 8-14: 50 emails/day
   - Day 15-21: 100 emails/day
   - Day 22+: full volume
2. **Engagement monitoring**: open/click rates must stay >20%
3. **Domain reputation check** before volume increase
4. **Backup domains** ready for failover

### Prevention
- Never send full volume from a new domain
- Monitor domain reputation daily (Google Postmaster Tools)
- Maintain 3+ backup sending domains

---

## 6. MCP Server Connection Timeout

**Severity:** P1
**Category:** MCP Architecture

### Problem
Server process fails to initialize within 30s. Agent hangs, consuming context window with retry loops.

### Fix Protocol
1. **RLRP circuit breaker** at 3 failed connects
2. **Fallback to REST cache layer** for critical data
3. **Server health check** before agent invocation
4. **Timeout configuration**: 10s init, 30s operation

---

## 7. Context Window Overflow

**Severity:** P1
**Category:** MCP Architecture

### Problem
MCP tool returns 50k+ character payload. Agent context window truncates, losing critical downstream data.

### Fix Protocol
1. **Payload size cap** at 8k tokens
2. **Server-side pagination** enforced
3. **Large results streamed** via resource URI
4. **Context window monitoring** with early warnings

---

## 8. Webhook Race Condition

**Severity:** P1
**Category:** Data Pipeline

### Problem
Two webhooks arrive within 50ms. Both read same CRM record, both write conflicting updates, last-write-wins corrupts data.

### Fix Protocol
1. **Distributed lock** via Upstash Redis (KV store)
2. **Make.com data store** atomic increment
3. **n8n execute once node** with idempotency key
4. **Event sourcing** for audit and replay
