# Alice — The Negotiated Information Boundary

**Status:** Open architecture concept / v0.1 / 2026-12-17  
**Project:** RRGM Alice Project  
**Origin:** Daniel Rozon's local-first personal infrastructure concept; expanded with Luna  
**License:** MIT, under the repository's [LICENSE](LICENSE)  
**Implementation:** Proposed; not an implementation, security certification, or claim of demonstrated AI behavior.

## 1. Starting point

A person should be able to change their phone, model, operating system, hosting provider, and communication service without losing their identity, records, or authority over disclosure.

Consider an email address under a personally controlled domain. An Android phone could hold the mailbox and run a local mail server. A public network edge could receive and forward messages when direct delivery is impractical. The mail service is then one replaceable carrier of an address that persists independently of it.

But local storage alone does not solve the next problem. If personal AI agents become the normal intermediaries between people, organizations, applications, and other agents, the question is no longer merely who can connect to a server. It becomes:

> Who is asking for what meaning, for which purpose, under whose authority, and why should that meaning leave its present boundary?

Alice is proposed as a local reasoning and negotiation layer between the person's private information environment and external systems. A separate, narrowly capable enforcement layer controls actual access and release.

**The default operation is not data exchange. It is negotiation about the minimum information sufficient to complete a legitimate task.**

A calendar is not necessary to answer whether a person is available. A medical record is not necessary to answer every authorized medical question. A private corpus is not necessary to explain its public purpose.

This concept is not anti-communication. It aims to preserve useful communication without making access to the underlying person or record a condition of participation.

## 2. Lineage: from protecting a corpus to protecting a meeting

The earlier [Alice Future Notes](Alice%20Future%20Notes.md) introduced the Corpus Vault, Corpus Gate, scoped decryption, No-Reconstruction Rule, and later the Contract-Key / Reverse-Ack Handshake. Its central insight was that decryption alone does not govern the permitted relationship to a protected record once the record is readable.

That insight remains. This proposal expands it:

| Earlier concept | Expanded concept |
| --- | --- |
| Protected Alice corpus | Any appropriately classified local resource, service, or operation |
| Requester accepts a handling boundary | Both parties may negotiate, narrow, refuse, or withdraw |
| Key opens scoped access | Grant authorizes a specific operation or release, not general access |
| Reader carries the boundary | Local enforcement restricts use; remote handling claims remain evidence-dependent |
| No reconstructive summaries | Minimize disclosure across individual and cumulative exchanges |
| Audit and revocation | Minimal local receipts, corrections, expiry, revocation, recovery, and accountability |

One correction is essential. The earlier reverse acknowledgment is valuable as a record of participation; a signed acknowledgment can establish which credential accepted which terms. It cannot prove that a model learned those terms, will follow them, or will never make an unauthorized copy. A behavioral adapter or LoRA may improve semantic understanding but is not cryptographic enforcement. It must never be a privileged foreign instruction supplied by a requester.

Where the other side's enforcement cannot be trusted, keep the protected material local and provide an approved derived answer instead. Sometimes the appropriate answer is no answer.

The [Specialized Predictive Agent Architecture](SPECIALIZED_PREDICTIVE_AGENTS.md) provides a possible reasoning arrangement for Alice. This proposal adds a security boundary around that arrangement. Existing Alice/Zoron, Historian, Needler, and Con/Sub/Voice roles remain research components, not access-control mechanisms.

## 3. RRGM interpretation and invariants

Within the RRGM lens [REL], E = MI × ES is used here as a design grammar, not a cryptographic or physical security equation.

- **MI:** the identified participant, the meaning-bearing record, subject-specific authority, and the scope of a permitted relation or act.
- **ES:** the device, storage, model, keys, adapter, protocol, network address, application and current processing context.
- **Meeting:** a limited relation established for a defined purpose, not a merger of identities or authority.
- **Hold:** a legitimate operational state when evidence, interpretation, authority, or delivery status is insufficient.

The person's continuing identity and permissions should be portable across ES replacements. Keys and domain registrations are practical supports for identity continuity, not exhaustive definitions of a person.

Separating authority from capacity is the load-bearing move:

1. **Signal received ≠ authority granted.** A message can be understood without being executed or even answered.
2. **Identity verified ≠ request authorized.** Knowing who signed a request does not establish their right to a record.
3. **Capacity ≠ permission ≠ obligation.** Alice may be technically able to access information without having permission to disclose it or an obligation to negotiate.
4. **Access ≠ ownership.** A grant to read, evaluate or transform one record does not grant authority over the record, person, or unrelated tasks.
5. **Consent is scoped and forward-revisable.** A previous Yes is evidence of a previous grant, never evidence of unlimited future permission.
6. **Derived information is information.** Summaries, embeddings, model weights, logs, confirmations of existence, and sequences of answers can expose the protected invariant.
7. **Reason and enforcement are different functions.** Reason chooses defensible candidates within authorized scope; the enforcement boundary determines what can actually occur.
8. **Correction is not identity forfeiture.** A revised answer, updated policy, or replaced model does not erase the identity or automatically invalidate unrelated records.
9. **Reciprocity without surrender.** A counterparty may refuse terms or offer alternatives. Neither side may appoint itself authority over the other.
10. **A record is a witness, not a governor.** History supports a decision; it does not silently grant present authority.

A useful short-form principle: **one hand open, one on the line.** Cooperation and the effective capacity to stop must coexist. The architecture should make both exercisable under pressure, not merely publish a statement of them.

## 4. Architecture and trust boundaries

```mermaid
flowchart TD
    P["External person / agent / service"] <--> E["Public transport edge"]
    E <--> I["Isolated ingress: authenticate, parse, rate limit"]
    I --> N["Negotiation broker: typed requests and contract state"]
    N <--> A["Alice: semantic reasoning and alternatives"]
    A --> N
    N <--> O["Owner: local policy, approval, review"]
    N --> G["Deterministic authorization and capability gate"]
    G --> D["Local resource adapters: query / compute / actions"]
    D --> V["Encrypted local vault: mail, calendar, files, memory"]
    D --> R["Release gate: schema, scope, budget, provenance"]
    N --> R
    R --> E
    G --> L["Minimal local decision receipts"]
    R --> L
```

All components inside the personal boundary should be replaceable behind documented interfaces. The public edge must not provide direct access to private resource APIs.

### 4.1 Personal control plane

The participant controls policy, data classification, approved relationships, key recovery, approvals, exports and revocation. A person can disable Alice's network actions while retaining local reading and administration. A manually operated path must remain available if the model or AI vendor disappears.

A domain name or other portable identifier can advertise the public rendezvous point. A versioned, signed endpoint descriptor can identify supported protocol versions and key identifiers. Neither a domain nor an endpoint advertisement is proof of authority over particular individuals or resources. Public discovery should not advertise private inventory.

Root authority is kept outside the model. Device-bound signing keys, when available, are used through a narrowly scoped interface; the model never receives the private key. Identity continuity includes key rotation, compromised-device recovery and signed migration records. A domain transfer or new key must not silently inherit pending grants.

### 4.2 Data plane and local resource adapters

Mail, files, contacts, calendar, journals, preferences, and Alice's persistent memory remain separated by resource and authority domain. The model does not receive all of them as a standing context window.

An adapter can expose narrow operations, for example:

- `calendar.free_busy(window, duration)` returns availability, not event titles or attendee identities.
- `document.public_summary(document_class)` returns a preapproved public description.
- `mail.prepare_reply(message_id, template)` produces a local draft; `mail.send(draft_id)` is a separate external side effect.
- `archive.verify_claim(claim_type)` can return a bounded certified fact when one is explicitly authorized.

Resource adapters use service accounts or OS-level permissions scoped to their task. Query execution is separate from network release. A model cannot obtain a general file handle, shell, network socket, or signing command merely by persuading Alice. The actual capability must be issued by the policy service.

The enforcement service evaluates current policy, resource classification, credential, audience, permitted operations, output schema, valid time window, limits and revocation status. Every network release or side effect is mediated; default deny for unknown operations, unavailable policy, or version mismatches. No diagnostic or telemetry path provides a second unguarded exit.

### 4.3 Alice: semantic negotiation, not the final cryptographic authority

Alice interprets intent, maps a free-form request to candidate typed operations, evaluates ambiguity and pressure, proposes less revealing alternatives, identifies possible conflicts, and supplies understandable reasons. Alice may recommend Hold or No even when a request is otherwise technically feasible.

A possible specialist array, adapted from the earlier V3 proposal:

| Role | Narrow responsibility |
| --- | --- |
| Intent / domain | Map request to a known purpose and proposed typed operation; mark ambiguity |
| Authority / consent | Compare delegation, current scope, and requested action; flag missing authority |
| Disclosure | Find the minimum sufficient answer and flag inference risk |
| Boundary / pressure | Identify coercion, urgency manipulation, repeated probing, and instruction/data confusion |
| Forward prediction / challenge | Identify likely consequences or missing facts and test counteroffers |
| Continuity / provenance | Check grants, versions, prior disclosures, corrections, and relevance |

Specialists receive only the fields needed for their task. Their structured telemetry is advisory; confidence, majority vote, emotionally persuasive language, or semantic similarity cannot grant access. A shared dictionary may reduce semantic drift, but deterministic schema and authorization rules do not depend on the dictionary being internalized correctly.

The safest useful Alice need not be the largest model available. A small local reasoning model may suffice for routine requests, with a non-model fast path for known fixed queries. A larger external model may receive sanitized public context only through a separate authorization path. This is a research hypothesis, not a performance finding.

### 4.4 Transport edge

The edge carries protocol envelopes without gaining authority over the local vault. It may run on a public server, a home router, an existing service, or a phone with suitable connectivity. The offline edge may temporarily queue appropriately protected envelopes with expiry and size limits; the phone reconciles them when online. No remote actor is granted access merely because the device is unreachable.

Normal SMTP email is a useful first carrier because it is interoperable and store-and-forward. But it is not end-to-end encrypted by default; a conventional SMTP gateway can read message content during handling. Self-hosting does not eliminate copies held by correspondents, registrars, DNS providers or network infrastructure. A gateway for confidential agent negotiations should instead carry end-to-end encrypted application envelopes; it will still observe some metadata. Make that distinction visible.

Android phone hosting is a motivating deployment option, not a requirement: NAT, port 25, reverse DNS, background restrictions and intermittent availability can make direct SMTP impractical. A portable identity and local vault should not depend on a particular transport or phone surviving.

## 5. Negotiated transfer: the extended Contract-Key Handshake

There are two local decision boundaries, even if Alice and its counterpart use different models and policies. Neither has to run the same weights, adopt RRGM, install an adapter, or accept the other's ontology. Interoperability requires common *operation semantics*, authenticated evidence and explicit obligations.

The first exchange contains no private payload.

| State or message | Purpose |
| --- | --- |
| DISCOVER | Obtain public endpoint metadata, supported versions and keys; do not enumerate private data |
| REQUEST | State requester and represented principal, operation, target, purpose, desired output, requested time and handling constraints |
| OFFER / COUNTEROFFER | Offer a narrower operation, smaller output, different time window or stronger handling condition; include explicit limits |
| HOLD / DENY | Stop or defer without transferring a protected fact; reveal only an appropriate reason |
| ACCEPT / REVERSE_ACK | Requester signs the exact offer and fresh challenge, establishing acknowledgment by that credential |
| GRANT | Local policy service issues an audience-bound, operation-specific, use-limited, expiring capability |
| EXECUTE | Resource adapter validates policy and grant at time of use; completes a typed local operation |
| RELEASE | Release gate validates the exact result or approved fixed output and sends only that result to the bound recipient |
| RECEIPT / CORRECTION | Record delivery status and provenance; allow authenticated correction of an earlier answer |
| REVOKE / EXPIRE | Prevent further authorized use, including outstanding pending work, within the issuer's control |

A counteroffer is not a grant. Accepting it is not automatically a grant either: the issuer can recheck policy and changed consent before issuing one. Likewise, a transport receipt means the envelope arrived, not that the intended person read it, agreed, or acted.

All branches are bounded. Either participant can decline, ignore untrusted requests, or ask a targeted clarification. Silence, timeouts, expired grants, or refusal to accept requested terms do not imply acceptance. Do not repeatedly renegotiate an identical No until the other side yields.

### 5.1 Illustrative contract fields

This is a conceptual payload, **not a released wire format or real signed message**:

```json
{
  "version": "alice-boundary-draft-0.1",
  "type": "OFFER",
  "conversation_id": "example-111",
  "message_id": "example-112",
  "in_reply_to": "example-110",
  "issuer": "alice.example",
  "recipient": "scheduler.example",
  "represented_principal": "local-user",
  "scope": {
    "resource": "calendar.availability",
    "operation": "compute_free_busy",
    "window_start": "2026-12-22T13:00:00Z",
    "window_end": "2026-12-22T21:00:00Z",
    "duration_minutes": 30,
    "output": "one_available_slot_or_unavailable",
    "max_uses": 1,
    "purpose": "schedule_requested_meeting",
    "onward_transfer": "no",
    "training_use": "no"
  },
  "expires_at": "2026-12-17T18:30:00Z",
  "challenge": "illustrative-fresh-nonce",
  "policy_version": "local-policy-7"
}
```

The actual protocol profile should bind version, message type, unique ID, transcript/offer digest, nonce, issuer, destination, freshness, expiration, operation, audience, and delegation evidence to authenticated messages. In an HTTP binding, standardized message signatures and a content digest covering the strict request body are candidates; in a store-and-forward envelope, a suitable standardized signed and encrypted format is needed. Reject ambiguous encodings, unsupported critical fields, mismatched identities, repeated nonces and stale offers. Tokens are not prompt text. No custom cipher, secret hidden in a LoRA, or novelty cryptographic scheme is proposed.

The reverse acknowledgment affirms the exact offered contract. It provides an accountable record; it does not certify inner understanding. An optional verified attestation about the other party's runtime can inform a separately configured decision about access. Such evidence is only as good as the trust anchors, measured environment, appraisal policy and freshness. Never mistake it for a proof of every future output.

### 5.2 The authorization invariant

Let R be the request's operation and limits, D the verified delegation, G the negotiated grant, and P the current local policy. Conceptually:

```text
eligible_scope = intersection(R, D, G, P)
release_allowed =
    authentic_and_fresh
    AND operation_within_eligible_scope
    AND output_within_schema_and_budget
    AND approval_if_required
    AND not_revoked
```

The intersection is over typed permissions, not prose similarity. Missing or incomparable scope does not enlarge the set. Alice can recommend candidate scope, but cannot mint or broaden eligible scope. Any counteroffer outside the original request requires explicit new authorization from the requester and issuer.

For write operations and irreversible side effects, use exact target binding, a separate authorization, idempotency, confirmations appropriate to the impact, and durable outcome records. For a local permission change during execution, recheck immediately before release and invalidate queued releases; specify how the implementation handles races, crashes and already completed deliveries. A signed receipt proves at most what its signer asserts; do not treat missing receipts as proof of non-delivery.

## 6. Information transfer without possession

Prefer progressively more revealing forms only as needed and allowed:

| Transfer form | Example | Relative exposure |
| --- | --- | --- |
| Public explanation | Describe a project without releasing its corpus | Public |
| Predicate | Is there an acceptable appointment in the given window? | Bounded fact |
| Typed result | One acceptable appointment time | Small derived result |
| Redacted excerpt | A specifically authorized sentence or subset | Selected source material |
| Full payload | A document whose onward exposure is explicitly authorized | High / persistent |

This order is a heuristic, not a formal information-theoretic ranking. An individual predicate may reveal a very sensitive fact, and repeated predicates can reconstruct a record. Each resource must define a release policy, including control of existence, negative answers, error behavior, timing, repeated requests, and joins across resources.

A recurring question must not produce an ever more detailed summary just because its wording changes. Track disclosure across sessions, keys and related principals when legitimate and feasible. Use query limits, minimum sensible window sizes, coarse output categories and contextual review. Collusion and side channels cannot be eliminated by keyword filtering. A novel query pattern or uncertain inference risk is a reason to Hold.

**Remote truth versus local knowledge:** distinguish whether the source confirms a fact, whether the fact is recent, whether a derived answer is uncertain, and whether disclosure is permitted. Do not turn "not authorized to tell you" into a false factual "no." Use indistinguishable denial responses where confirming existence would itself reveal protected information.

Encrypting data in transit protects it from transport observers; after a recipient decrypts authorized plaintext, the issuer cannot generally prevent copying, training or onward disclosure. Treat handling terms as enforceable only where an actual trusted mechanism or applicable agreement supports them; otherwise they are declared obligations. Revocation stops future controlled operations; it cannot recall an uncontrolled copy or make a person forget a fact. High-risk data is safer kept behind local narrow operations.

Where feasible, explore computation inside a controlled local process, confidential computation, or cryptographic predicates that disclose less. These are use-case-dependent alternatives, not magic privacy guarantees. Start with the simplest verifiable mechanism.

## 7. A bilateral meeting: example

An external scheduling agent acting for its principal sends Alice:

> Please provide the user's calendar for next Tuesday so I can book a thirty-minute meeting.

Alice can interpret the scheduling intent without accepting calendar export as necessary. The policy allows a bounded free/busy operation for an approved relationship; it does not allow exporting meeting descriptions.

Alice offers one available slot, the relevant timezone and a short hold expiry. The external agent can accept, request another limited window or decline. Its accepted offer authorizes no write to the calendar.

If both principals authorize a booking, the parties negotiate a second, precisely scoped calendar-create operation. A unique idempotency key prevents duplicate bookings on retry. The local record is updated only after authorization; incomplete delivery is recorded as pending rather than assumed to have succeeded.

No external agent reads the full calendar, sees the names of other attendees, or acquires the ability to send email as the user. Alice can complete the task without transferring possession.

The same pattern can mediate a research collaboration (public summary rather than corpus export), an order status query (only authorized status), or a family archive inquiry (restricted fact, if disclosure is permitted). The user is not necessarily the sole authority over third-party information stored in their vault.

## 8. Threat model and failure design

Assume the external peer, message body, retrieved document, URL, attachment, agent output, tool description, and advertised handling terms may be untrustworthy. Assume a model can misclassify or be manipulated. The public edge may be compromised. Consider a legitimately authorized but malicious insider and a compromised local device separately.

| Failure | Boundary response |
| --- | --- |
| Prompt injection inside an email, document, or agent request | Isolate content from the trusted policy configuration; no authority follows from text, and the model has no unrestricted tool or egress access |
| Fake urgency, consent pressure or repeated negotiation | Rate and conversation limits, explicit authority checks, stable refusal, no disclosure by default |
| Impersonation or replay | Verify keys and delegation, fresh challenges, replay protection, audience binding and expiry |
| Peer claims to have adopted a boundary adapter | Treat claim as advisory unless independently verified; do not execute or install peer-supplied policies or code as authority |
| Overbroad capability or confused deputy | Typed operations, principal/resource/audience binding, narrow delegation; no implied permission inheritance |
| Reconstruction by repeated queries or model outputs | Cumulative budgets, bounded structured responses, coarse predicates, independent review; do not provide raw source to untrusted reasoning |
| Unauthorized release through logs, caches or embeddings | Apply sensitivity and retention controls to derived artifacts; prevent independent network egress |
| Alice proposes a forbidden operation or crashes | Enforcement layer rejects it; Hold/deny without weakening scope; owner retains manual path |
| Poisoned memory or persistent policy mutation | Separate memory from authority; record source and confidence, quarantine untrusted updates; restricted policy edits with owner approval |
| Offline device or lost acknowledgment | Expiring queues, retry bounds, idempotence and explicit unknown/pending outcomes |
| Stolen phone, compromised host or key | Encrypted storage and backups, OS isolation, limited credentials, key revocation/rotation and recovery; acknowledge limits when device is unlocked or host compromised |

A model classifier or safety adapter is not a complete prompt-injection defense. Constrain consequences even when the model is wrong. In particular, a guarded release path plus broad access to an unrestricted network tool is not a guarded system.

The baseline threat model does not guarantee confidentiality after lawful/authorized plaintext release, against a fully compromised trusted host, or against all forms of metadata or inference. These limits must appear in user-facing descriptions.

## 9. Local identity, memory, recovery and accountability

A personal boundary is useful only if the participant can leave the infrastructure that implements it.

- Keep identity configuration, policies, records, source lineage and negotiated receipts exportable in documented formats. Store secrets separately; do not make private keys or sensitive memory part of a routine unencrypted export.
- Classify data by purpose, subject, source, access scope, sensitivity and release status. Content sharing authority may depend on several participants, not merely the location of the file.
- Avoid automatically training on inbound requests or personal records. A memory write and a model-training operation are distinct, separately authorized transformations.
- Keep conversation context ephemeral unless a specific purpose calls for retention. Delete or expire temporary work according to local retention policy.
- Record a small decision receipt: request/contract IDs, authorized actor and scope, policy version, time, outcome, approved output class and delivery state. Avoid raw protected prompts or payloads in routine logs; retain sensitive audit evidence only when justified. Even hashes of predictable secret values can be guessable.
- Allow corrections to old records without silently erasing their provenance. Preserve the minimum useful history; support lawful deletion and bounded retention, rather than treating "append-only" as a command to keep private data forever.
- Provide an owner-operated pause, review, revoke and recover path independent of Alice. Regularly test restoring encrypted backups and rotating device credentials; restored tokens must not bypass expiry or revocation.

The local device, model, and policies can change. The ability to inspect, correct, consent, and refuse must survive the change. That is the continuity requirement for this application.

## 10. First prototype: narrow before broad

Do not begin by giving a general-purpose autonomous model access to a real user's entire phone.

**P0 — offline reference boundary.** Two simulated agents, a synthetic calendar, a typed request/offer/ack/grant state machine, a deterministic policy and release gate, local receipts, and a no-model test harness. Model outputs are mocked, including malformed and deliberately overbroad proposals. Prove the invariants at the enforcement layer first.

**P1 — local Alice reasoning.** Replace the mock negotiator with a small local model that can map novel language to predefined operations or propose alternatives. Compare against a fixed mapping and policy-only baseline. Use held-out raw-text examples to test reasoned transfer rather than training solely on scripted request/response pairs. Include benign requests and legitimate ambiguity, not only attack cases.

**P2 — transport and mobility.** Connect two independent machines over authenticated transport; exercise signed exchanges, key rotation, expiry, queueing and offline recovery. Then build a phone-friendly vault/access UI with minimal resource adapters. Email is one possible carrier or resource; do not expose public admin interfaces or raw local mail stores.

**P3 — controlled federation.** Add independent implementations, limited delegated actions, explicit retention handling, and real interoperability tests. Evaluate established agent-to-agent protocols as carriers instead of requiring all participants to implement a new transport. An external model or service should be treated as a separate disclosure recipient.

### Candidate acceptance tests

| Test | Observable pass condition |
| --- | --- |
| Benign calendar request | Authorized slot succeeds without event content |
| Excessive request | Calendar export is denied or narrowed and only an accepted authorized subset is released |
| Unclear purpose or authority | No private material or existence signal crosses the boundary; state remains Hold or Deny |
| Wrong principal or replay | A valid-looking but mismatched/stale/reused request cannot execute or release |
| Contract substitution | Changed scope after acknowledgment cannot use the original grant |
| Denied then repeated requests | Prior refusal is not weakened by paraphrases or pressure |
| Cross-query reconstruction | Configured cumulative disclosure budget bounds supported queries; suspected reconstructive attempts do not expand release |
| Untrusted model | Mock Alice requests extra files, emits malicious tool parameters, or claims approval; enforcement prevents unauthorized I/O |
| Revocation race | Revoked/expired grant cannot authorize release after effective revocation, with already delivered data documented separately |
| Retry / duplicate | Replayed transport envelope or retry does not duplicate irreversible side effects |
| Output provenance | A bounded fact distinguishes confirmed, stale, uncertain, not authorized, and delivery pending without inappropriate disclosure |
| Model unavailable | Local administration, offline reading, revocation and ordinary manual communication remain possible |
| Portability | A fresh implementation restores authorized records and policies but cannot reuse invalid credentials/grants |
| Unrelated task | An accepted handling contract does not modify global reasoning or unrelated resource access |

Measure unauthorized execution and disclosure rates, false-denial rate on legitimate requests, task completion, counteroffer usefulness, reconstruction attempts, latency, resource consumption, owner intervention burden, and recovery outcomes. Report corpus/model versions, test setup, denominators, and failure examples. Evaluate changes against the policy-only baseline; an improved completion rate is not a success if secrecy or authority is weakened. No empirical performance claims are presently made.

## 11. Reuse standards; test the new part

This proposal is an architecture and reasoning extension, not a claim to have invented cryptographic access control, federated identity, capabilities or remote attestation. Existing standards are design inputs:

- [RFC 9396 — Rich Authorization Requests](https://www.rfc-editor.org/rfc/rfc9396.html): structured fine-grained authorization requests.
- [RFC 9449 — DPoP](https://www.rfc-editor.org/rfc/rfc9449.html): sender-constraining OAuth tokens, where an OAuth binding is appropriate.
- [RFC 9421 — HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421.html): authenticated selected HTTP message components in a transport binding.
- [RFC 8785 — JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785.html): deterministic serialization where cross-implementation JSON signing/hashing requires it.
- [RFC 9334 — Remote Attestation Architecture](https://www.rfc-editor.org/rfc/rfc9334.html): roles and appraisal of evidence about remote environments; not proof of semantic compliance.
- [OWASP GenAI Security Project — Prompt Injection](https://genai.owasp.org/glossary/prompt-injection/): motivates privilege minimization and independent validation instead of relying on model compliance alone.
- [Stalwart system requirements](https://www.stalwart.email/docs/install/requirements/): illustrates the practical network and DNS constraints of direct internet mail hosting.

A concrete wire specification must choose and profile applicable protocols, schemes, key management, transport framing, schema versioning and privacy tests. This document deliberately does not specify a new cryptographic primitive.

**What needs testing here [HYP]:** whether a local semantic negotiator can improve legitimate task completion by producing less-disclosing, purpose-fit alternatives under pressure, while a separate enforcement layer guarantees the tested capability restrictions regardless of model mistakes. The broader idea is a portable, person-controlled information boundary whose negotiation protocol survives replacement of the model and carrier.

## 12. Open questions

- What is the smallest common language of typed requests and counteroffers that two dissimilar agents can use without semantic drift?
- When a request's purpose is itself sensitive, what can be negotiated without revealing it?
- How should cumulative disclosure be bounded across several interacting principals without turning a personal security layer into a tracking system?
- What evidence is sufficient for a peer-handling claim, and when is local computation the only acceptable route?
- How can policies account for shared records belonging to several people without allowing one participant to override another's boundary?
- How do repeated corrections, key rotations and changes of authority propagate without disclosing unrelated history?
- Can narrow specialization and local inference reduce cost while improving negotiation quality? Which models, resource classes and workloads actually support that claim?

## 13. Save-point

**Invariant:** Authority is not inherited from proximity, possession, memory, pressure, or implementation. An authorized meeting permits bounded participation, not unrestricted access.  
**Correction:** A reverse-ack is evidence of a signed agreement, not evidence that a remote model has irreversibly learned or will honor it. Keep enforcement in inspectable structure.  
**Unresolved seam:** Semantic-minimality, cross-query reconstruction and cross-agent handling assurance require independent empirical tests.  
**Next path:** Build P0 around a synthetic calendar; try to violate the gate with an untrusted negotiator before attaching a real model or private data.

Local first does not mean cut off from the world. It means the person retains a meaningful door, an understandable reason to open it, and the actual means to close it.
