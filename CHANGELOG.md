# Changelog

Material changes to the landscape and catalogue are recorded here. Routine scans that find no substantive change do not create commits.

## Unreleased

- Full weekly scan on 28 December 2026: reviewed all 89 baseline watchlist sources and all six discovery categories, catching up from the last fully covered watermark (9 November) while preserving changes already recovered in December. Updated 22 existing entries and added three gap-filling entries; unchanged entries keep their previous last_checked dates.
- Recorded vLLM v0.36.0, Triton v2.76.0, SGLang v1.0.1, Dynamo v1.8.0, MCP Python SDK v2.4.1 and Phoenix v23.3.0, plus independently versioned OpenInference/Phoenix packages and unreleased GenAI semantics through 24 December. Tagged and rolling documentation are distinguished, including Triton histogram and sampling changes.
- Updated BMP statistics -02, accountability -03, audit record -04 and companion corpus compatibility, AAC/OTel -02 with renamed capsule-evidence tooling, local-tool proof -02, execution evidence -04, binding -05 and ICON -05. Recorded partial AXES signature-profile progress and IronTrellis rc.4 concurrency, retry/refusal and timeout limitations. Existing maturity labels remain unchanged; individual drafts have no formal IETF standing.
- Added established Volcano topology-aware placement and Langfuse export-stage masking, plus the individual pipeline/state telemetry YANG draft, to narrow topology, disclosure, timing and state-readiness gaps. These are retrospective discoveries, not newly released December systems, and do not establish cross-provider interoperability.
- Clarified LMCache pull/push, sampling and event-loss semantics and Mooncake observed transfer outcomes/timeouts. Added retrospective ntopng v7.0 routing/flow and nDPI v6.0 classifier-runtime evidence, including the companion ntop note.
- Added nine monitoring targets (98 total) and repaired the renamed capsule repository target. Retained explicit uncertainty about release scope, clocks, evidence loss, draft implementation, corpus compatibility and independent verification. FOX remains an unchanged working hypothesis.

- Targeted manual recovery on 21 December 2026: updated OpenTelemetry core v1.46.0, OpenMetrics 2.0 rc2, QoO to Informational RFC 10084, OPSAWG Data Manifest -17, NIXL v1.6.0 sampled two-ended transfer tracing, and LMCache v0.6.0rc2 pre-release cache-accounting caveats.
- Added agentgateway, Mooncake and Arize Phoenix as individually documented implementations; six authoritative monitoring sources added. Explicitly retained limits on cross-operator correlation, disclosure, state portability and outcome comparability. Partial coverage only; FOX remains unchanged.

- Manual catch-up scan on 8 December 2026: recorded OpenTelemetry GenAI v0.1.0 (first standalone release, still Development), vLLM v0.34.0/v0.35.0 and llm-d v1.1.0 (experimental multi-cluster routing and Alpha EPP peer-state mechanisms).
- Added six missing implementation/API/semantic-convention entries: SGLang, Kubernetes Gateway API Inference Extension, NVIDIA Dynamo, NIXL, LMCache and OpenInference. Synchronized the existing ntop note into three catalogue entries for nProbe, ntopng and nDPI.
- Added 15 monitoring sources, with explicit version, optional feature, local-scope, correlation, privacy and interoperability caveats. Full watchlist review remains incomplete; unverified IETF revision leads are not promoted to factual catalogue updates. FOX remains unchanged.
- Proposed a durable, report-only scan branch and explicit completeness reporting, without permitting catalogue changes outside a human-reviewed draft PR.

- Added llm-d v1.0.0 as implementation evidence for metric-, KV-cache-, and latency-aware inference placement, including Router/EPP endpoint selection, predicted TTFT/TPOT feedback, SLO signals, Prometheus/Grafana metrics, and OpenTelemetry tracing.
- Added four llm-d authoritative watch sources and documented the remaining boundary: its observability/control loop is local to an inference environment and does not solve cross-provider correlation, network-path attribution, disclosure policy, or portable state semantics.
- Expanded the weekly research prompt with an explicit landscape-discovery pass for established but untracked implementations, so a no-change result requires checking for missing systems as well as changes to known sources.

- Added CC BY 4.0 licensing for original documentation and catalogue content, and MIT licensing for software, configuration and source-code examples.
- Added full licence texts, scope and attribution guidance, and matching contribution terms.

## 0.13.0 — 2026-11-09

- Repaired the catalogue JSON and removed duplicate landscape rows introduced by the 2 November branch merge; the restored content matches the reviewed pre-merge scan before applying this week's evidence.
- Updated OpenTelemetry Semantic Conventions to v1.45.0 and recorded its stable RPC semantics, attribute migrations, database propagation, endpoint metadata, and sensitive opt-in HTTP-body fields. Standard maturity is unchanged.
- Recorded unreleased OpenTelemetry GenAI changes through 6 November for real-time sessions, retrieval, workflow/tool spans, remote-agent duration, request streaming, logical inference counts, and exception events. Maturity remains experimental and no release exists.
- Reclassified OpenMetrics 2.0 from `experimental` to catalogue `candidate` for the October 2.0.0-rc1 release while preserving the upstream page's explicit Experimental status.
- Updated vLLM to the release published as v0.33.0 on 2 November, including frontend, Mooncake, KV-transfer, profiler, paused-generation, and watchdog signals. The non-prerelease release metadata conflicts with its `v0.33.0rc3` tag and is recorded as uncertain.
- Recorded the replacement of the archived IPPM On-Path Telemetry YANG `-07` by BPM working-group draft `-00`, and updated CATS OAM to substantive revision `-02` with explicit single-domain scope and in-band/out-of-band mechanism guidance.
- Updated agent-evidence-vectors to v0.36.3, capsule-emit with Go v0.4.0 and artifact crate v0.0.3, and IronTrellis to rc.2.3, preserving the distinction between implementation evidence and draft/standards maturity.
- Added AgentOps failure observability, the WIMSE working-group AIMS framework, and agent enforcement-point coverage as gap-fillers. The first and third are individual drafts with no formal IETF standing; AIMS is a working-group draft, not an RFC or protocol.
- Updated the moved contextburn and On-Path Telemetry watch URLs and added three authoritative monitoring sources. FOX remains an unchanged working hypothesis.

## 0.12.0 — 2026-11-02

- Recorded unreleased OpenTelemetry GenAI changes through 1 November: caller-owned delegation and handoff, A2A spans, explicit content-capture and upload controls, external content references, bounded context propagation, MCP HTTP errors, TTFC boundaries, and token-total semantics. Maturity remains experimental and no release exists.
- Updated Agent Run Metrics to individual draft `-02`, which treats missing child reports as incomplete lower bounds, adds subtree-total consistency findings, and separates accounting lineage from authorization. It retains draft maturity and has no conforming emitter.
- Updated STAMP reflected headers to `-26` after IESG approval on 27 October and entry into the RFC Editor Queue. Candidate maturity is unchanged because it is not yet an RFC.
- Updated the individual agent-audit-record to `-03`, companion vectors to v0.31.0, and jcs-admit to 0.1.1, including consumption and retry identity, sequence and freshness checks, predicate-version and anchoring refinements, stricter readers, a 141-case audit corpus at v0.28.0, and corrected DSSE signature-failure classification.
- Recorded capsule-emit Python v0.15.0 and Rust v0.0.11, including cross-language production and store-backed-ledger fixtures and the breaking refusal of new capsule records on flat ledgers. These releases improve the base capsule implementation, not conformance to the unchanged OpenTelemetry extension draft.
- Updated Agent Execution Evidence to individual draft `-02` and evidence binding to `-03`, adding call digests, replay refusal, status time, RFC 8693 actor-chain semantics, and audit-record composition while documenting incomplete history and shared-gateway limitations.
- Added four individual drafts with no formal IETF standing: dynamic service performance for agent selection, ICON observability/control requirements, AXES recomputable evidence envelopes, and replayable authority histories. AXES has byte/chain reproductions; IronTrellis v1.0.0-rc.2.2 is implementation evidence, not standards adoption or production certification.
- Added six monitoring sources and refined the vocabulary, topology, disclosure, retention, retry, audit, and governance gaps. FOX remains an unchanged working hypothesis.

## 0.11.0 — 2026-10-26

- Recorded unreleased OpenTelemetry GenAI changes through 26 October: provider-supplied tool-call IDs, clarified MCP error and session dimensions, positive-only inference usage counters, and dedicated embedding metrics. Maturity remains experimental.
- Updated vLLM to the 18 October v0.32.0 release, which ships cache-source and HiSparse lifecycle metrics and adds KV-fetch-stage, admission, watermark, histogram, logging, and profiling controls. Maturity remains implementation.
- Updated STAMP reflected headers from `-16` to `-25` in IESG Evaluation::AD Followup, including header-processing, session-notification, rate-limiting, MTU, and security refinements. It remains a candidate, not an RFC.
- Recorded the OPSAWG Data Manifest's move to IESG Evaluation::AD Followup with four DISCUSS positions, IANA work, and clean automated YANG validation. Candidate maturity is unchanged.
- Replaced the archived `draft-gilda-wimse-agent-audit-record-02` baseline with `draft-gilda-audit-agent-audit-record-00` and the incompatible 111-case v0.26.0 corpus, including evaluation-input freshness, anchoring, migration, and IPR caveats.
- Recorded capsule-emit Python v0.13.0 plus current TypeScript and Rust releases, while distinguishing improved base-capsule deployability from validation of the unchanged OpenTelemetry extension draft.
- Added individual AER-1 execution-receipt `-26`, Agent Execution Evidence `-00`, and agent evidence-binding `-00` drafts as gap-fillers for tool receipts, every-call evidence, admission, credential binding, and cross-operator verification. None has formal IETF standing or independently verified cross-provider interoperability.
- Added three monitoring sources and refined the correlation, vocabulary, disclosure, retry, state-affinity, and audit gaps. FOX remains an unchanged working hypothesis.

## 0.10.0 — 2026-10-12

- Reclassified the CATS framework from a candidate Internet-Draft to the published Informational RFC 10053 framework and added Informational RFC 10054 for the CATS problem, distributed-inference use case, affinity, metric-agreement, and confidentiality requirements.
- Added the individual CATS agent-state-affinity `-00` draft as a gap-filler for state locality, lifetime, reuse, retrieval-versus-recompute cost, and compute readiness; it has no formal IETF standing, wire format, implementation, or interoperability evidence.
- Recorded unreleased OpenTelemetry GenAI metric namespace changes, failed-operation usage semantics, and promotion of the input/output-bearing inference-details event to recommended; maturity remains experimental.
- Recorded main-only vLLM cache-source tiers and opt-in HiSparse host-block lifecycle histograms after v0.31.0; these are untagged implementation signals, not stable protocol semantics.
- Updated the On-Path Telemetry YANG work to `-07`, which splits the former combined module into separate AltMark and IOAM telemetry modules and namespaces.
- Updated the OPSAWG Data Manifest to `-16` in IESG Evaluation and STAMP reflected headers to `-16` during IETF Last Call; both retain candidate maturity and are not RFCs.
- Updated Agent Run Metrics to individual draft `-01`, including its JSON/JSON-seq and extension changes and its lack of a conforming report emitter.
- Updated the individual agent-audit-record to incompatible revision `-02` and the companion implementation evidence to the 55-vector v0.17.7 corpus with evaluation, oversight, and signed-record-digest semantics.
- Recorded capsule-emit v0.9.0 and untagged main support for generic companion-defined top-level members; this narrows but does not resolve the Agent Action Capsule OpenTelemetry placement and validation gap.
- Added individual local-tool-call-proof `-01` and agent-rule-provenance `-00` drafts as authorization and audit gap-fillers. Neither has formal IETF standing or independent implementation evidence.
- Added five monitoring sources and refined the correlation, vocabulary, topology, disclosure, state-affinity, and audit gaps. FOX remains an unchanged working hypothesis.

## 0.9.0 — 2026-10-05

- Recorded unreleased OpenTelemetry GenAI additions for agent-skill lifecycle spans and the stable-ID `gen_ai.main_agent` entity; maturity remains experimental and the new fields are development status.
- Updated MCP implementation evidence to Python SDK v2.3.0, which records peer JSON-RPC errors on client spans; MCP project-specification maturity remains unchanged.
- Updated vLLM to v0.31.0, where Responses API per-request timing is now tagged, and recorded additional cache, connector, offload, residency, and logging signals.
- Promoted STAMP reflected headers from `draft` to `candidate` after revision `-15` entered IETF Last Call for Proposed Standard; it is not yet an RFC.
- Recorded the OPSAWG Data Manifest's transition to Waiting for AD Go-Ahead::Revised I-D Needed while its candidate maturity remains unchanged.
- Updated the individual agent-audit-record entry with the published 47-vector corpus, Go/Python reference verifiers, signed digests, and the v0.16.0 indeterminate-verdict compatibility change.
- Added the individual OpenTelemetry correlation extension for Agent Action Capsules as a draft gap-filler for joining trace context to sealed action evidence, with explicit same-producer, disclosure, base-profile, and implementation caveats.
- Added three monitoring sources and refined the correlation, disclosure, cache-state, vocabulary, and audit gaps. FOX remains an unchanged working hypothesis.

## 0.8.0 — 2026-09-28

- Recorded OpenTelemetry GenAI's unreleased 22 September breaking replacement of the token-usage histogram with aggregate usage counters and separate per-operation token distributions; maturity remains experimental.
- Updated vLLM to the 22 September v0.30.0 release, including shipped latency semantics and HiSparse cache/transfer counters, while retaining the Responses API timing change as main-only implementation work.
- Added the CATS working-group YANG data-model `-00` for service-instance mapping, operational counters and notifications; it is a draft, not an RFC or cross-domain task-correlation mechanism.
- Recorded the OPSAWG Data Manifest's 26 September transition from IETF Last Call to Waiting for AD Go-Ahead, with IANA expert review still outstanding; candidate maturity is unchanged.
- Updated the individual AI Audit Reference Architecture from `-00` to the substantively expanded `-01`, including new audience, liveness, producer-failure, effect-observation and verification semantics plus explicit unresolved completeness/security gaps.
- Added the individual agent-authorization audit-record `-01` as a concrete canonical signed decision/effect format. It has no formal IETF standing, published implementation, or published conformance corpus.
- Expanded the topology, vocabulary, cache-state and audit gaps, and added three authoritative monitoring sources. FOX remains an unchanged working hypothesis.

## 0.7.0 — 2026-09-21

- Recorded unreleased OpenTelemetry GenAI changes to tool-conversation correlation, sampling-relevant agent names, token/cache usage, and finish reasons, including breaking changes since its stored baseline.
- Added vLLM Responses API per-request timing support merged on 16 September, explicitly distinguished from stable v0.29.0, and clarified streamed-event latency versus per-request TPOT.
- Corrected MCP's release-candidate maturity to the published 2026-07-28 project specification using its July release announcement and current-version guidance; this is a baseline correction, not a September release or IETF/W3C standard.
- Added GROW BMP statistics `-01` (11 September) and IPPM STAMP reflected-header `-14` (18 September), with wire/measurement semantics and implementation caveats kept separate from the base RFCs.
- Added individual Agent Operation Continuity and AI Audit Reference Architecture drafts for failover evidence and scoped post-hoc audit. Neither has formal IETF standing or established cross-provider interoperability.
- Refined the vocabulary, sampling, retry, cache, and audit gaps and added seven authoritative monitoring sources. FOX remains an unchanged working hypothesis.

## 0.6.0 — 2026-09-10

- Added an implementation note covering the ntop observability stack: nProbe for flow collection/normalisation, ntopng for traffic analytics and higher-resolution time series, and nDPI for application/protocol enrichment.
- Recorded ntop as mature production evidence for network-local observability while explicitly retaining the cross-domain gap: flow/application evidence does not by itself correlate to AI tasks, model queues, agent operations, retries, or user-visible outcomes.
- Added `www.ntop.org` to the authoritative-source allowlist so future ntop documentation can be tracked through the repository validation process.
- Documented a possible FOX participant-gateway pattern in which raw packet/flow/DPI data remains local and only authorised derived evidence is exported.
## 0.6.0 — 2026-09-14

- Added the IETF OPSAWG Data Manifest `-15`, which entered IETF Last Call for Proposed Standard and preserves platform, schema, subscription, and actual collection-period context for YANG telemetry.
- Added individual `draft-arsentev-agent-run-metrics-00` for agent-run resource accounting, delegation lineage, and W3C trace/span bindings; it has no formal IETF standing and no known implementation.
- Refined the common-vocabulary, topology-mapping, and retry/delegation gaps to distinguish these proposals from end-to-end cross-domain correlation, verified evidence, privacy policy, and implementation.
- Added both authoritative Datatracker sources to the watchlist.

## 0.5.0 — 2026-09-07

- Updated the individual telemetry-identifier-scoping draft from `-00` to the substantively rewritten `-01` revision published 4 September 2026; it still has no formal IETF standing.
- Replaced the retired four-value scope vocabulary and omitted-identifier default with the revision's broader semantics for uniqueness, context, observation domain, comparability, time scope, normalization, and equality versus identity.
- Recorded the draft's remaining uncertainty: no wire format, data model, implementation, interoperability evidence, or working-group adoption, plus inconsistent `MUST`/`SHOULD` strength between the abstract and requirements.

## 0.4.0 — 2026-08-31

- Updated the IPPM On-Path Telemetry YANG entry from `-05` to the substantively redesigned `-06` revision, including its augmentation of the existing AltMark and IOAM models, timestamp-type context, and IPFIX-aligned path-delay metrics.
- Added individual `draft-dikshit-nmop-telemetry-identifier-scoping-00`, which proposes explicit uniqueness scopes, cross-node comparability rules, and omitted-identifier handling; it has no formal IETF standing.
- Refined the correlation gap to distinguish network-telemetry identifier scope from task-level correlation, privacy policy, authentication, and cross-domain evidence mapping.
- Added the new identifier-scoping draft to the authoritative watchlist.

## 0.3.0 — 2026-08-24

- Added vLLM's experimental, opt-in per-request speculative-decoding acceptance metrics, including documented limitations and the relationship to aggregate Prometheus counters.
- Added individual `draft-ackerman-temporal-integrity-metadata-01`, which proposes timestamp provenance, synchronisation-state, uncertainty, temporal-domain, and sequence metadata; it has no formal IETF standing.
- Updated the time-quality gap to distinguish the new proposal from implementation, interoperability, or standards consensus.
- Expanded the authoritative watchlist for vLLM acceptance-metric and TIM status changes.

## 0.2.0 — 2026-08-17

- Added the Model Context Protocol 2026-07-28 release candidate and Final SEP-414 as a candidate task-correlation mechanism carrying W3C trace context through JSON-RPC `_meta`.
- Recorded official MCP SDK documentation showing deployable request spans and trace propagation, while keeping protocol maturity distinct from implementation support.
- Added the individual `draft-gaikwad-agent-proxy-modes-00` proposal for intermediary trace propagation, hop metadata, and metrics; it has no formal IETF standing.
- Expanded the authoritative watchlist for MCP specification, SEP, SDK, and agent-tool proxy changes.

## 0.1.0 — 2026-08-13

- Established the initial distributed AI observability landscape.
- Added the first machine-readable protocol and system catalogue.
- Separated standards, candidates, drafts, implementations, frameworks, and working hypotheses.
- Added FOX as a working Federated Observability Exchange concept with explicit non-goals.
- Added authoritative watch sources and a human-reviewed weekly update procedure.
- Noted fast-moving areas including OpenTelemetry GenAI conventions, vLLM per-request metrics, CATS OAM, Quality of Outcome, on-path telemetry YANG, and distributed-inference transport work.
