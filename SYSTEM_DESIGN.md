# Anonymous Online Counselling Platform – System Design

## 1. System Overview & Architecture
### 1.1 High-level architecture (text diagram)
- **Clients:**
  - Mobile apps (Android/iOS) built with React Native, using WebRTC for voice and HTTPS/WebSockets for chat.
  - Web client (React + WebRTC + WebSocket) with low-bandwidth fallbacks (Opus codec, adaptive bitrate, text-first mode).
- **Privacy network entry:** Optional Tor/i2p-style gateway or privacy relay to decouple user IPs before they reach the edge.
- **Edge & Security Layer:**
  - CDN/WAF with IP scrubbing and DDoS protection; TLS termination with HSTS; optional privacy relays (e.g., Tor-compatible entry, privacy proxies) to prevent IP logging.
  - Anonymous session gateway issuing ephemeral session tokens (no PII).
- **API Layer (Backend):**
  - Stateless microservices (Node.js/TypeScript or Go) exposed via REST + WebSocket; gRPC internal mesh.
  - Auth service for anonymous session tokens and counselor/admin roles.
  - Session service for matchmaking and routing.
  - Chat service (E2EE message relay, message queue for delivery, forward secrecy).
  - Voice service (SFU/MCU with live voice masking; TURN/STUN with relay-only policy to avoid IP leakage).
  - Payment service isolated from care data with tokenized payment references.
  - Audit & telemetry service (health metrics only; no user identifiers).
- **Data Layer:**
  - Encrypted databases (PostgreSQL for relational data, Redis for ephemeral session state, object storage for encrypted media if needed, with short TTL).
  - Secrets managed via HSM/KMS; envelope encryption for data-at-rest.
- **Admin & Counselor Portal:**
  - Role-based web portal for onboarding, verification, and monitoring health metrics (never user PII).

### 1.3 Deployment topology (text)
- Public zone: CDN/WAF → API gateway (stateless) → auth/session services.
- Private zone: app microservices behind service mesh with mTLS; SFU cluster in separate subnet with TURN relays; Redis cluster for presence/matchmaking; PostgreSQL HA (primary + replicas) with transparent disk encryption; object storage with bucket policies.
- Management zone: CI/CD runners, observability (Prometheus/Grafana), SIEM; access via SSO + MFA + IP allowlisting; no production data in CI logs.
- Backups: encrypted, geo-redundant, short retention; key separation between backups and production keys.

### 1.2 Technology stack recommendations
- **Frontend:** React (web), React Native (mobile); WebRTC; WebSocket; TypeScript; Tailwind/Chakra UI for accessibility.
- **Backend:** Node.js (NestJS) or Go for performance; Redis for presence/matchmaking; PostgreSQL for persistent operational data; NATS/Kafka for events.
- **Voice:** WebRTC SFU (e.g., mediasoup, Janus) with server-side voice masking (DSP) and enforced relay to hide IP.
- **Security:** mTLS between services; OAuth2.1 with PASETO tokens; libsodium/Noise for E2EE chat; KMS/HSM for keys.

## 2. Functional Specifications
### 2.0 Product principles
- Minimize steps: default path is “Open → Consent → Choose chat/voice → Match”.
- Never require PII; all inputs should be optional and scrubbed client-side.
- Favor defaults that protect privacy (relay-only, masking on, minimal retention).

### 2.1 User flows (patients)
1. Open app/web → generate anonymous session ID → minimal consent screen → pick mode (chat/voice) → auto-match with available counselor or join queue → live session.
2. Payments (if required): select plan (per-session/subscription) → anonymous payment tokenization → session unlocked without exposing identity to counselor.
3. End session → optional feedback (anonymous) → session keys destroyed.

### 2.2 Counselor flows
1. Apply or receive invite → submit credentials to admin verification (stored encrypted; not public).
2. Post-verification → login with 2FA → set availability → accept auto-match or manual pick from queue.
3. Conduct chat/voice sessions via web portal; cannot see user PII; receives temporary user alias.
4. Session notes stored with pseudonymous session ID only.

### 2.3 Admin flows
1. Verify counselor credentials; manage roles and permissions.
2. Configure pricing, payment processors, crisis escalation policies, and content guidelines.
3. View system health dashboards (no user identity); review abuse reports using session aliases.

### 2.4 Core features
- Anonymous chat with forward-secret E2EE.
- Voice with live masking and relay-only routing to hide IPs.
- Instant matchmaking and queueing with availability-based routing.
- Payment abstraction separating financial data from care data.
- Minimal onboarding with clear consent and emergency guidance.
- Multiplatform accessibility and low-bandwidth optimizations.
- Observability surfaced as non-identifying metrics only (latency, availability, errors).

### 2.5 Matchmaking and routing
- Inputs: mode (chat/voice), language, urgency, counselor specialty, availability windows.
- Algorithm: priority queue sorted by urgency, then wait time; counselors pulled by skills/availability; sticky assignment avoided to prevent fingerprinting.
- Voice sessions prefer closest SFU region for latency but hide network metadata via relay-only TURN.
- Failover: if counselor disconnects, offer rematch with clear notice; new alias can be issued or reuse session alias based on user preference.

## 3. Security & Privacy Design
- **Anonymity model:** Users receive ephemeral UUID-based aliases per session; no PII collected. IPs are masked via relays; logs drop connection metadata. Counselors only see aliases.
- **Encryption strategy:**
  - TLS 1.3 for transport.
  - E2EE chat using double-ratchet (Signal-like) with per-session keys; messages stored only transiently and encrypted with client-held keys.
  - Voice: WebRTC DTLS-SRTP with server-side SFU; voice masking applied server-side before forwarding; recording disabled; watermarking to detect tampering.
  - Data-at-rest: envelope encryption with KMS-managed DEKs; column-level encryption for sensitive counselor documents.
- **Key management:** Ephemeral session keys destroyed after session; rotation per message for chat; mTLS between services; hardware-backed key storage for server keys.
- **Privacy controls:**
  - No analytics tied to user identity; only aggregate metrics.
  - Configurable data retention with defaults to minimal (e.g., chat retention optional and encrypted).
  - Automatic scrubbing of metadata from attachments; content scanning only on the client or using blind processing techniques.
  - Privacy budgets on observability: no raw IPs, no device fingerprints; only coarse geo (if needed) truncated/hashed.
- **Threat model highlights & mitigations:**
  - Network eavesdropping → TLS 1.3 + E2EE chat + DTLS-SRTP.
  - Traffic correlation → relay-only TURN, optional Tor entry, SFU IP hiding, padding keepalives on WebSocket.
  - Counselor misuse → RBAC, least privilege, session-only aliases, activity logging without content, regular access reviews.
  - Data breach → envelope encryption, minimal retention, shard secrets in HSM/KMS, periodic backups with distinct keys.
  - Client compromise → client safety tips, local PIN/biometric lock, quick “panic close” that drops keys and wipes cached state.

## 4. Database Design (ERD description)
- **Users (anonymous):** not stored; only `SessionAlias {alias_id (UUID), created_at, expiry}` in Redis.
- **Counselors:** `Counselor {id, hashed_email(optional for contact), verification_status, credentials_doc_ref (encrypted), roles, availability_state, created_at}`
- **Admins:** `Admin {id, email, roles, created_at}`
- **Sessions:** `Session {id, alias_id, counselor_id, mode (chat/voice), status, started_at, ended_at, payment_ref, crisis_flag}`
- **Messages:** `Message {id, session_id, sender_role, cipher_text, sent_at}` (cipher_text is E2EE payload; server cannot read).
- **Voice Calls:** `Call {id, session_id, sfu_room_id, masking_profile, started_at, ended_at}`
- **Payments:** `Payment {id, payment_token_ref, amount, currency, plan_type, status, created_at}` (no link to real identity; only alias/session linking).
- **Audit Logs:** `Audit {id, actor_type, action, target, timestamp, metadata(non-PII)}` limited to system events.
- **Abuse Reports:** `Report {id, session_id, reporter_role, description_cipher, created_at}` (encrypted content).

Ephemeral session data (aliases, signaling tokens, presence) lives in Redis with short TTL; persistent operational data in PostgreSQL with encryption.

### 4.1 Data retention (defaults)
- Session aliases, signaling tokens: minutes–hours TTL.
- Messages: default not persisted; if user opts-in for short transcript, TTL < 24h, encrypted with client-held keys.
- Voice: no server-side recording; temporary jitter buffers only.
- Audit: minimal operational events; 30–90 day retention, no PII.
- Payments: token refs only; retention per PCI requirements in isolated store.

## 5. Payment Integration Design
- Use PCI-compliant processors (Stripe, mobile money providers) with tokenization; store only payment tokens and receipts.
- Payment microservice isolated from care data; communication via internal APIs with scoped service accounts.
- Link sessions to payment tokens, not user identity; counselors only see payment status flag.
- Support pay-per-session (pre-authorization) and subscriptions (stored payment token with vaulted, processor-managed token).
- Reconciliation jobs run offline with anonymized references.

## 6. API Design (selected endpoints)
- **Auth & Session**
  - `POST /v1/session/anonymous` → returns ephemeral session token + alias.
  - `POST /v1/session/match` → request match (mode, language, urgency) → returns queue position or counselor assignment.
  - `POST /v1/session/heartbeat` → keep-alive; controls TTL of alias.
- **Chat & Voice**
  - `WS /v1/chat` → E2EE message relay with double-ratchet envelopes.
  - `POST /v1/voice/token` → returns SFU access + TURN relay credentials.
- **Counselor/Admin**
  - `POST /v1/counselors` (admin) → create/verify counselor.
  - `GET /v1/counselors/me/queue` → fetch waiting sessions.
  - `POST /v1/counselors/me/accept` → accept session.
  - `POST /v1/admin/counselors/{id}/verify` → set verification status.
- **Payments**
  - `POST /v1/payments/intent` → create payment intent/token.
  - `POST /v1/payments/webhook` → processor callbacks (signed, isolated).
- **Abuse & Crisis**
  - `POST /v1/report` → file encrypted report.
  - `POST /v1/crisis/escalate` → trigger crisis workflow using alias (no PII).
  - `POST /v1/crisis/safety-plan` → store/update anonymous safety plan (client-encrypted, optional).

### Authentication strategy without identity exposure
- PASETO/Biscuit tokens with anonymous claims for patients; RBAC claims for counselors/admins.
- Device-bound session keys stored in secure enclave (mobile) or localStorage with short TTL (web) plus rolling refresh.
- Counselor/admin login via email/OIDC + WebAuthn + TOTP; patients never login.

## 7. Ethical & Legal Considerations
- **Confidentiality:** No PII stored; E2EE; strict access controls; staff training.
- **Consent:** Clear consent screen explaining anonymity limits, data handling, and crisis policy.
- **Crisis handling:** Escalation protocols using anonymized pathways (e.g., provide emergency resources, optional user-triggered location sharing without default logging); counselors trained for suicide risk scripts.
- **Compliance:** Align with local telehealth rules; maintain audit trails without identity; data residency controls; accessibility standards (WCAG 2.1 AA).
  - Data Protection Impact Assessment (DPIA) baked into releases; privacy reviews for features touching content or metadata.
  - Regular penetration tests and secure SDLC (linting, SAST, DAST, dependency scanning).

## 8. User Documentation (summary)
- **Patient quick-start:**
  1) Open app/web → accept consent; 2) Pick chat or voice; 3) Allow mic if voice; 4) Get matched; 5) End session when done. No sign-up required.
- **Safety guidance:** Anonymity explained; avoid sharing PII; how to report abuse; crisis resources button always visible.

## 9. Counselor Onboarding Guide
- Submit credentials via secure portal; documents stored encrypted.
- Complete verification; enable 2FA (WebAuthn + TOTP).
- Set availability windows and languages; test voice masking.
- During sessions: use web portal; rely on alias IDs; record notes without PII; follow crisis SOPs.

## 10. Administrator Documentation
- **System management:** Configure WAF/CDN, key rotation, retention, and monitoring dashboards.
- **Counselor verification:** Review documents, mark verified, assign roles; periodic re-validation.
- **Monitoring:** Track uptime, latency, queue times, payment success; review reports via aliases; no user identity inspection.
  - Incident response: runbooks for SFU failure, DB failover, payment outage; ensure postmortems exclude user identity.

## 11. Future Enhancements
- AI-assisted triage with on-device or server-side inference using anonymized data; human-in-loop.
- Multilingual support with on-device translation or encrypted relay-based translation.
- Enhanced accessibility (screen reader support, captions for voice, high-contrast modes).
- Offline-first chat drafts and deferred send when connectivity returns.

## 12. Operational Controls
- **SLOs:** P95 connect time < 5s for chat, < 8s for voice; match time < 60s during normal load; availability 99.9% for core APIs and SFU.
- **Monitoring:** RED metrics per service; SFU QoS (jitter, packet loss) without storing IPs; payment success/error rates; queue depth for matchmaking.
- **Rate limiting:** Token-bucket on anonymous sessions to deter abuse; counselor/admin endpoints stricter with anomaly detection.
- **Deployment:** Blue/green or canary with feature flags; infra as code (Terraform) with restricted blast radius; secrets rotated automatically.
- **Data locality:** Regional deployments with geo-fenced data; per-region KMS keys; SFU regions aligned to compliance requirements.
- **Crisis operations:** Anonymous “panic” termination that drops keys and disconnects; canned crisis scripts for counselors; optional emergency handoff that requires explicit user opt-in before sharing any location data.
- **Abuse prevention:** NLP-powered client-side nudges (opt-in) to avoid sharing PII; server-side throttling and abuse flagging using only pseudonymous signals.
