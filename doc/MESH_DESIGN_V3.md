# MESH v3 — Core platform design and enterprise roadmap

**MESH stands for Model-driven Entity and Semantic Hub.** A team describes its
entities, relationships, measures and rules in a package. The platform uses those
declarations to validate, maintain, explain and distribute data. A second team
can bring a different package to the same software.

**Status — proposed architecture.** Build the core first. The first release should
let a user correct a relationship, see what changed, reconstruct an earlier answer
and verify who was allowed to make the change. The same operations must work for
two unrelated packages without changes to platform code.

This document is self-contained. MESH names in commands, paths, configuration and
namespaces illustrate the target design. Adopting these names in a running system
requires a separate compatibility and migration decision.

| Read | Purpose |
| --- | --- |
| Sections 1–2 | Decide what ships in the core and where each responsibility belongs. |
| Sections 3–5 | Implement identity, history, consistent writes and access control. |
| Sections 6–7 | Plan governed editing, lifecycle, integration and analytical capabilities. |
| Section 8 | Build in dependency order and verify the release gates. |
| Appendices A–D | Follow the baseline graph, package, ingestion, query and browser examples. |
| Appendix E | Implement shared sign-in and the proposed private RDF account directory. |
| Appendix F | Run compatibility and directory acceptance scenarios. |

The numbered sections define the v3 target. The appendices preserve the baseline
contracts and worked examples. In particular, the baseline ingestion journal,
batch attribution and broad roles have narrower guarantees than the governed
write path, revision history and scoped permissions proposed below.

## 1. Core release and longer-term vision

### 1.1 First release

Use a project directory and a museum collection as test packages. A project
can move between teams. An artwork can move between galleries. Both changes
have an effective date, a source, a responsible actor and a recording time.
The packages supply their own names, shapes, identifiers and views.

For each package, the first release must support the following journey.

1. Load a versioned package, validate its declarations and preview its impact.
2. Import a small fixture twice without duplicating entities or revisions.
3. Open an entity, follow a link and inspect the source of its current value.
4. Sign in, submit a permitted correction with a reason and see the new revision.
5. Compare the effective history with what the system knew before the correction.
6. Deny the same change to a reader and keep restricted facts out of query results.
7. Recover from an interrupted update and verify the same answer after replay.

The core includes a single-instance deployment, an authenticated API, a generic
browser, a local maintenance CLI, basic measurement reads, versioned entities
and links, one controlled editing path, audit, recovery and scoped access.
Existing read-only packages can continue to use their original contracts.

### 1.2 Capability boundaries

| Capability | Implement in the core | Extend after the core |
| --- | --- | --- |
| Identity | Stable IRIs, exact identifier lookup, collision reports | Assisted matching, merge, split, source precedence and approved canonical records |
| Time | Valid and recorded intervals, immutable revisions, historical reads | Coordinated snapshots, scheduled releases and historical rendering |
| Relationships | Typed, versioned edges and bounded navigation | Named hierarchies, weighted allocation and rollups |
| Changes | Validated commands, concurrency checks, events and durable delivery intent | Configurable state machines, subscriptions and streaming |
| Governance | Source evidence, actor, reason, quality outcomes and audit | Multi-stage approvals, exceptions, reconciliation and impact analysis |
| Access | Verified accounts, action and resource checks, private directory | Groups, delegated authority, field policies and automated provisioning |
| Measures | Exact decimals, units, dimensions, explicit missing values | Analytical datasets, scenarios and reproducible calculations |
| Deployment | One owner, restart recovery, backup and restore tests | Independent workers, replicas, failover and regional recovery |

Each row names an extension point. Only the middle column is a launch dependency.
An unsupported operation must have a clear error or remain disabled.

## 2. Architecture and ownership

Start with a modular monolith. Use one process boundary for publication and a
single transaction owner for governed changes. Introduce independently deployed
workers when a measured workload or isolation requirement warrants them.

```text
Browser / API / tools / import workers
                  │
           caller and policy
                  │
       ┌──────────┴───────────┐
       ▼                      ▼
  command handler        query planner ─────► authorized response
       │                      ▲
  model + validation          │ snapshot and freshness checks
       │                      │
       ▼                      │
  transaction owner ──► authoritative revisions
       │                      │
  committed outbox            │
       └──► idempotent workers ──► RDF / search / analytical projections
```

### 2.1 Logical modules

Module names identify responsibilities. Several can share one implementation
and database. Keep domain terms and rules in packages and reusable vocabulary
in platform modules.

| Module family | Responsibility |
| --- | --- |
| `mesh-core`, `mesh-graph`, `mesh-ui` | Model registry, composition, query limits, RDF access, generic views and editors |
| `mesh-entity`, `mesh-identity`, `mesh-temporal` | Commands, business identifiers, revision history and snapshot selection |
| `mesh-auth`, `mesh-policy`, `mesh-audit` | Caller verification, protected policy evaluation and decision evidence |
| `mesh-ingest`, `mesh-series`, `mesh-rules` | Collection, mapping, measurements and derived facts |
| `mesh-events`, `mesh-lineage`, `mesh-quality` | Change history, delivery, dependencies and validation outcomes |
| `mesh-hierarchy`, `mesh-workflow` | Structure management, review and publication |
| `mesh-stream`, `mesh-analytics`, `mesh-compute` | Distribution, multidimensional queries and calculation orchestration |

### 2.2 Authority is explicit

Every writable dataset declares an owner and an update mode. Reject packages
that assign two independent writers to the same fact without a resolution rule.

| Data | Authority | Other representations |
| --- | --- | --- |
| Model declarations | Versioned package and published composition | RDF model graphs and rebuildable indexes |
| Source-owned data | Declared upstream source and retained import evidence | Replaceable application graphs using Appendix C |
| Governed entity and relationship values | Transactional revisions and command receipts | Current RDF, search and cached views |
| Numeric observations | Series store with stable descriptor bindings | Downsampled windows and analytical extracts |
| Authentication and grants | Trusted issuer, private account directory and policy revision | Restricted, revocable lookup cache |
| Derived facts and summaries | Versioned derivation plus pinned inputs | Rebuildable output with an explicit freshness marker |

RDF defines the shared meaning of identifiers, relationships and declarations.
A transactional engine may physically store revisions, events and delivery
records in tables. Expose them through typed interfaces. Keep `GraphStore` and
`SeriesStore` and introduce `EntityStore`, `TemporalStore`, `EventStore` and
`AuditStore` under one transaction boundary where atomicity is required.
Add `AnalyticalStore` and `ObjectStore` when large datasets or artifacts need them.

A source refresh may propose a correction to a governed value through the command
handler. It cannot overwrite a reviewed revision. Direct graph updates cannot
bypass that rule. To convert a source-owned dataset, freeze its writer, capture
a baseline with source evidence, reconcile counts and identities, then switch
ownership explicitly. Mark history before the baseline as unavailable unless
verified historical input exists.

### 2.3 Package registry

Preserve the manifest and indexing rules in Appendix B. Introduce optional
capability declarations with explicit versions. Older packages retain their
defaults. Reject unsupported required features before opening a writer.
Record namespace ownership, dependency constraints, ordered checksums and
compatibility tests. A package cannot grant permissions to its author.

Promote the same immutable artifact between environments. Before publication,
check the impact on identifiers, shapes, history, commands and active workflows.
Retain the previous artifact and the migration receipt. Restoring an old package
cannot undo a data migration. Require a tested reverse migration or forward repair
for incompatible changes. Add signed artifacts, approval gates and deprecation
windows as the registry evolves.

## 3. Identity, time and values

### 3.1 Entity identity

Mint a stable canonical IRI independently of names, locations and external keys.
An identifier binding records scheme, issuing authority, value, normalization
rule, entity IRI, source and validity. Each scheme declares whether the key must
be unique during overlapping intervals. Preserve the raw spelling. Conflicting
matches go to review. Never choose the first match silently.

Later, add candidate matching with confidence and supporting evidence. A reviewer
can merge or split identities through recorded decisions, retaining the original
IRIs and their historical references. Source precedence applies per property and
time interval. Record rejected candidates alongside the selected value.

### 3.2 Bitemporal facts

Treat a relationship as a separately identifiable fact. Preserve a stable fact
ID across corrections and give each revision a distinct ID. Scalar properties
use the same revision rules. A revision records subject, predicate, value or
target, source, actor, change reason, command ID and composition checksum.

Use half-open intervals `[start, end)`. An absent end means open-ended.
**Valid time** answers when the fact applies. **Recorded time** answers when
the platform knew it. The store assigns the latter at commit with a monotonic
sequence for ties. Event time, processing time and any model-defined local
calendar date remain separate. Store instants in UTC and retain the declared
calendar and zone for date-based values.

For example, a project moves from Team A on 1 March. On 5 March a user records
Team B as the destination. On 10 March another user corrects it to Team C.
The following is the logical history, with dates shown at midnight UTC.

| Team | Valid interval | Recorded interval |
| --- | --- | --- |
| A | 1 Jan onward | 1 Jan to 5 Mar |
| A | 1 Jan to 1 Mar | 5 Mar onward |
| B | 1 Mar onward | 5 Mar to 10 Mar |
| C | 1 Mar onward | 10 Mar onward |

For 2 March, the answer known on 4 March is A, on 6 March is B and on 11 March
is C. For 28 February, all three cutoffs return A. A correction appends evidence
of supersession. The interval ends above can be derived from that evidence.
Preserve unaffected portions when splitting intervals. A deletion adds a dated
withdrawal. Never erase the earlier answer during normal editing.

```turtle
@prefix mesh: <urn:mesh:ns:core#> .
@prefix ex: <urn:example:directory:> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:revision3 a mesh:RelationshipVersion ;
    mesh:subject ex:project1 ;
    mesh:predicate ex:assignedTeam ;
    mesh:object ex:teamC ;
    mesh:validFrom "2026-03-01T00:00:00Z"^^xsd:dateTime ;
    mesh:recordedFrom "2026-03-10T00:00:00Z"^^xsd:dateTime ;
    mesh:supersedes ex:revision2 .
```

A historical query selects facts whose two intervals contain `valid_at` and
`known_at`, respectively. Default both to the request snapshot time. Pin both
across joins, traversal, pagination and exports. For a single-valued property,
overlapping answers at the same pair of times fail validation. Historical reads
still require current permission. Preserve the model revision used to interpret
the result and disclose missing history.

A proposed extension to the entity read in Appendix D accepts two optional
UTC timestamps. For example, this request asks what was known on 6 March about
the effective assignment on 2 March.

```http
GET /api/v1/entities?uri=urn%3Aexample%3Adirectory%3Aproject1&valid_at=2026-03-02T00:00:00Z&known_at=2026-03-06T00:00:00Z
```

For an authorized reader the response includes Team B, the selected time pair,
revision 2, the model checksum and a permitted evidence reference. Reject invalid
timestamps. If the dataset has no historical coverage, return an explicit
unsupported-history result. Never substitute current data.

### 3.3 Typed measures

Declare value kind, unit, allowed precision and scale, rounding rule, dimensions,
missing-value semantics and permitted aggregation. Serialize exact decimals as
typed strings such as `{"value":"12.340","datatype":"decimal","scale":3}`.
Validate precision before storage and preserve it through API round trips.
Use binary floating point only for explicitly approximate measures, including
the demonstration series in Appendix C. Reject unsupported exact writes to an
approximate store. Conversions require a named, versioned rule. An absent,
withheld or unusable value never silently becomes zero.

## 4. Commands, events and recovery

### 4.1 One controlled write path

The first editor supports a typed property or link correction with a reason.
Generate fields from shapes and show the original value, proposed value and
affected interval. Use the same command service for the browser, authorized
imports and API clients. The example below proposes an additive HTTP operation.
The actor comes from verified credentials.

```http
POST /api/v1/commands
Content-Type: application/json
Idempotency-Key: correction-17

{
  "entity": "urn:example:directory:project1",
  "operation": "correctRelationship",
  "predicate": "urn:example:directory:assignedTeam",
  "target": "urn:example:directory:teamC",
  "valid_from": "2026-03-01T00:00:00Z",
  "expected_revision": 2,
  "model_checksum": "example-composition-7",
  "reason": "Correct the destination recorded in the source notice"
}
```

1. Authenticate and authorize the operation, the source entity, the predicate
   and the target. Check current access even on retries.
2. Scope the idempotency key to the instance, caller and operation. Compare the
   canonical payload digest with any existing receipt before checking stale
   versions. Return the original authorized receipt for an identical retry.
   Reject key reuse with different content as a conflict.
3. In one transaction, check the model checksum and expected revision, validate
   affected intervals and references, and enforce the latest applicable policy.
   Serialize conflicting writes with a version check or equivalent constraint.
4. Commit the revision, event, command receipt, audit evidence and outbox record
   together. An outbox is the durable list of changes awaiting publication.
   Acknowledge only after commit. Keep denied requests and failed attempts in
   a separate audit path so a rollback cannot erase them.
5. Return the command ID, revision, event ID, commit position and model checksum.
   Report conflicts as 409, invalid content as 422 and unavailable dependencies
   as 503. A timeout with unknown outcome is resolved by retrying with the same key.

For imports, derive the retry identity from the source ID, stable record key,
source revision and mapping revision. Where the source provides no revision,
use a canonical content digest. A reprocessed record with unchanged effective
values can have a new import receipt without a new entity revision. Retain
deduplication evidence for at least the supported replay window and reject
older retries whose outcome cannot be established.

### 4.2 Event and projection contracts

Each immutable event includes a globally unique ID, type and schema version,
entity or aggregate ID, per-aggregate sequence, before and after revision IDs,
effective and recorded times, actor, correlation ID and causation ID. Reference
protected content by revision where possible. A correction or reversal is a new
event. A business event may link several input and output states.

Publish committed outbox items with at-least-once delivery. Consumers deduplicate
by event ID, persist progress with their effects and pause affected sequences
on gaps. Route persistent failures to a review queue with retry history.
Replay must not send duplicate external notifications. Version event schemas
and test old events against each new consumer.

A projection reports the last contiguous commit position it includes. A caller
can request a minimum position after writing. Read from authority, wait within
a bounded deadline or return an explicit pending result. Never present a stale
projection as current. For multi-source answers, publish the included positions
and input versions. Reject a requested consistent snapshot if it cannot be built.

The journal in Appendix C continues to cover source loads that cross stores.
A command touching multiple independent owners requires a tracked sequence of
local commits and compensating actions. The core rejects such commands until
that coordinator exists.

## 5. Authentication, authorization and evidence

### 5.1 Two private inputs to each decision

Appendix E describes sign-in, credential verification and the RDF account
directory. The private account graph binds an issuer and subject to a principal.
A separately controlled policy graph defines which resources that principal
can access. The first release assumes one trust domain per instance. Keep
independent trust domains in separate instances and stores until isolation is
verified across storage, jobs, queries and caches. Business identifiers never double as login credentials.

The baseline reader, operator and admin roles in Appendix E apply to the
compatibility profile. In the proposed scoped profile those roles set an upper
bound on existing operations. Require a matching resource grant as well.
Introduce independent capabilities for editing, approval and publication.
An administrator receives no implicit editing or policy-writing rights.
Never switch to the broad profile on a failed policy lookup.

```turtle
@prefix access: <urn:mesh:ns:access#> .
@prefix ex: <urn:example:directory:> .

<urn:mesh:grant:17> a access:Grant ;
    access:principal <urn:mesh:account:01> ;
    access:action access:Read ;
    access:resource ex:project1 ;
    access:effect access:Allow .
```

This proposed grant belongs to the policy graph, separately validated from
the closed account shape. The example reader can see the project only. Reading
a linked target requires its own permission. Use a separate editor grant and
edit capability for the command in section 4.

### 5.2 Enforcement

Resolve principal, action, resource, time and policy revision before executing
a request. Deny by default. An applicable explicit denial overrides an allow.
Check access to relationships and both endpoints. Apply restrictions before
joining, filtering, counting, aggregating or paginating data. Do not expose
restricted facts through labels, error messages, suggestions or existence checks.

Enforce the same scope for search, history, evidence, exports, derived data,
series, subscriptions and tools. Bind caches and continuation tokens to the
principal, policy revision and snapshot. Disable unrestricted SPARQL and any
other operation that cannot enforce the selected scope. Recheck active sessions
on revocation. A past data cutoff cannot restore a revoked grant.

The initial directory can use a controlled restart and immediate revocation as
described in Appendix E. Later add validated live policy publication, group
and workload provisioning, role and attribute conditions, bounded relationship
traversal, field masking, purpose restrictions and time-limited delegation.
Support SCIM provisioning, periodic reviews and emergency grants with expiry,
independent review and audit. Reject ambiguous or stale policy state.

### 5.3 Evidence and quality

Separate three questions in the UI. Who performed the operation? Which inputs
support the fact? Did it pass the checks required for this use?

| Record | Minimum evidence |
| --- | --- |
| Audit decision | Actor, action, target, time, policy revision, outcome, request and command IDs |
| Lineage | Output revision, source record or batch, input revisions, activity, model checksum and transformation version |
| Quality result | Rule version, evaluated scope, time, severity, outcome, responsible owner and resolution state |

Keep baseline batch evidence for bulk observations. For governed changes record
entity and relationship lineage. Enable property, event, calculation and
publication dependencies where needed. A user can trace an output backwards
to permitted evidence and inspect the downstream impact of a correction.
Distinguish an unknown dependency from an empty dependency set.

Validate structure, references, identifier uniqueness and time intervals first.
Extend quality rules to completeness, freshness, cross-source reconciliation,
statistical exceptions and consistency between totals and components. Declare
whether a failure blocks publication, quarantines input or raises a warning.
An approved exception records reason, approver, scope and expiry. Retention
policies govern history, evidence and personal data separately. Record gaps
when an expired source prevents full reconstruction.

## 6. Governed structures and change workflows

### 6.1 Hierarchies

Model a hierarchy as a named resource with an edge predicate, node types,
root and parent constraints, permitted depth, cycle policy and aggregation
rules. Allow the same entity to participate in several independent hierarchies.
Compute ancestors, descendants and membership at a pinned pair of times.

For a subtree move, calculate the changed paths, affected grants and derived
results. Detect cycles across overlapping valid intervals, including future
ones. Revalidate after concurrent edits. When multiple parents are permitted,
declare whether to count a node once, once per path or by weights. Validate
weights across every affected interval. Reject ambiguous rollups.

### 6.2 Editing and approval

Extend the core editor with drafts, bulk changes, comments, attachments,
version comparison and impact previews. Keep drafts separate from published
data. A package can declare a workflow using reusable states and transitions.

```turtle
@prefix mesh: <urn:mesh:ns:core#> .
@prefix ex: <urn:example:directory:> .

ex:review a mesh:Workflow ;
    mesh:initialState ex:Draft ;
    mesh:transition ex:submit, ex:approve .
ex:submit a mesh:Transition ;
    mesh:fromState ex:Draft ; mesh:toState ex:PendingReview .
ex:approve a mesh:Transition ;
    mesh:fromState ex:PendingReview ; mesh:toState ex:Approved ;
    mesh:requiredRole ex:Reviewer ; mesh:requireDifferentActor true .
```

Policy determines who holds the reviewer role. Bind approval to the exact draft
digest, model version and base revisions. Invalidate approval after changes.
Support rejection, resubmission, multiple reviewers, delegation, escalation and
expiry. Recheck permissions, constraints and dependencies at scheduled activation.
Publish a rollback as a new revision. Never erase the intervening history.

### 6.3 Lifecycle and distribution

Business lifecycles use the same transition machinery but have their own states
and events. Receiving an external event and approving a proposed change are
distinct operations. Validate transitions against the prior state, sequence
and declared guards. Preserve rejected and out-of-order events for resolution.

Add incremental connectors and durable subscriptions with resumable cursors,
backpressure and schema compatibility checks. Capture the position of an
initial snapshot before switching to incremental delivery. Reauthorize each
delivery and support replay without disclosing withdrawn data. A consumer
whose cursor predates retained history must resynchronize from a new snapshot.

## 7. Analytical datasets and reproducible computation

Use RDF to describe a dataset's dimensions, measures, grain, units, scenarios
and permitted operations. Grain defines what one row represents. For example,
a museum can record one attendance count per gallery per day. Summing counts
across galleries gives gallery visits. It cannot establish unique visitors.

- **Measures.** Declare sum, latest, weighted average, distinct count, explicit
  recalculation or prohibited aggregation per dimension. Check unit compatibility
  and coverage before combining values. Reject an undefined aggregation.
- **Snapshots.** Pin entity revisions, hierarchy versions, observation ranges,
  input checksums, source positions, calendars and model versions. A snapshot
  manifest points to immutable or reproducible inputs. A mutable query alone
  cannot identify the original input.
- **Runs.** Record the calculation definition, parameters, scenario, engine
  artifact, execution environment, input manifest, output digest and status.
  An external engine can execute the work through a bounded interface. Capture
  seeds and tolerances where an algorithm needs them.
- **Publication.** Separate exploratory, scheduled and approved results. Compare
  runs, explain changed inputs, reconcile outputs and approve a named release.
  A corrected release links to the publication it replaces. Preserve the original
  result and distinguish replay from recalculation using newer inputs.

Keep large outputs in partitioned analytical or object storage. Index their
meaning and evidence in RDF. Apply the same authorization and retention rules
to extracts as to live queries. A summary derived from protected inputs needs
an explicit release policy.

## 8. Delivery plan and acceptance

### 8.1 Build order

| Milestone | Deliverable | Evidence required to exit |
| --- | --- | --- |
| Core 1 — model and identity | Two fixture packages, capability negotiation, stable keys, typed values and explicit dataset owners | Load both packages sequentially. Reimport unchanged data without new identities. Reject conflicting keys and invalid decimals. |
| Core 2 — controlled history | One transactional command path, interval selection, durable events and authoritative reads | Reproduce the timeline in section 3. Concurrent edits have one winner. Retry after a lost reply returns the original receipt. |
| Core 3 — shared use | Sign-in, private RDF accounts, scoped policy, generic edit and compare screens, source evidence | Complete the journey in section 1 under distinct principals. Unauthorized paths cannot expose the protected fixture. |
| Core 4 — recoverable release | Projection checkpoints, backup and restore, compatibility suite and workload baseline | Rebuild a projection, restore a clean instance and reconcile IDs, revisions, receipts, grants and audit evidence. |
| Extension 1 — stewardship | Matching, hierarchy management, approved changes, registry promotion and quality exceptions | Publish an approved subtree move and reconstruct both prior and corrected membership. |
| Extension 2 — lifecycle | Declarative transitions, incremental ingestion, subscriptions and live policy updates | Replay reordered and duplicated events to the same state. Revoke an active subscriber and verify delivery stops. |
| Extension 3 — analysis | Snapshots, scenarios, typed aggregation, calculation adapters and releases | Reproduce a published result from its manifest. Explain a changed result without altering its predecessor. |

Core 1–2 run in an isolated development environment. Open shared access only
after Core 3 passes. **Core 4 is the first release boundary.** The subsequent
extensions can be scheduled independently where their dependencies permit.

### 8.2 First implementation task

Define one shared conformance suite with two package fixtures. Use package
metadata to select the identifier scheme, relationship predicate and display
labels. Require no domain-specific branch in the test client or platform.
Start with the following data and checks before adding new connectors.

| Fixture | Stable key | Relationship | First target → mistaken target → corrected target |
| --- | --- | --- | --- |
| Project directory | P1 | assigned team | Team A → Team B → Team C |
| Museum collection | W1 | displayed in | Gallery A → Gallery B → Gallery C |

For each fixture, use the same dates as section 3 and a controlled clock. Record
the original source ID and version. Import twice. Make the dated change, submit
the correction, retry it, then query before and after each boundary. Check the
same revisions through the browser, API and authorized evidence view.

### 8.3 Failure cases that block the core release

| Injected condition | Required outcome |
| --- | --- |
| Two writers submit against revision 2 | One succeeds. The other gets a conflict and can inspect the newer revision if authorized. |
| Same key, different payload | Conflict with no second event or revision. |
| Failure before commit | No visible governed change or delivery intent. The failed attempt remains auditable. |
| Failure after commit and before delivery | Recovery publishes the pending event. Duplicate delivery has one logical effect. |
| Delayed projection | A read requiring the new position waits, uses authority or reports pending. |
| Source refresh after manual correction | The reviewed value survives and the conflicting input is traceable. |
| Unauthorized linked entity | Search, graph paths, counts, exports, caches, tools and history reveal no restricted target. Unsupported access paths stay disabled. |
| Revoked principal with a saved link | Authorization fails even when the data cutoff predates revocation. |
| Invalid package or policy publication | No partially activated generation. Requests fail closed if current authority cannot be established. |
| Missing retained input | The system identifies the evidence gap and cannot claim a successful reproduction. |

### 8.4 Scale, resilience and release evidence

At Core 1 record representative entity counts, link density, revision depth,
observation volume, input rates, concurrent callers and data sensitivity.
Agree measurable latency, throughput, freshness, availability, acceptable data
loss and recovery time targets for the intended deployment. Record the chosen
values with the environment and workload. No capacity claim follows from the
logical design alone.

At Core 4 measure read and write latency distributions, projection lag, resource
use, restore time and recovered commit positions. Test interrupted publication,
storage exhaustion, stale keys and unavailable dependencies. Keep secrets out of
packages and logs. Protect backups, restrict maintenance access and test
restoration of audit and revocation state before reopening shared access.

Scale first by separating background workers and partitioning large datasets.
Introduce replication, coordinated failover, independent read capacity and
regional recovery only against demonstrated requirements. Before enabling
multiple writers, prove ownership fencing, ordering and conflict handling under
partition and restart. Repeat authorization tests on replicas and failover paths.

---

## Reference appendices

## A. What a user can do

Consider three questions about the demo package.

| Question | How MESH answers |
| --- | --- |
| Who contributes to a project? | Resolve the project IRI, follow declared relationships and render linked entities using their views. |
| How has completion changed? | Find the series for the project and observed property, then read samples for the selected dates. |
| Where did the answer come from? | Follow the graph attribution or series batch receipt to the activity and source. Inspect the model version and any derivation. |

The same flow works for a collection of artworks, their creators and daily attendance
at exhibitions. Each package supplies its own classes, identifiers, predicates, labels,
constraints and views. The browser can start at a collection, search result or linked
entity without knowing which domain the user chose.

### A.1 Terms and system boundary

RDF represents a fact as a subject, predicate and object. For example,
`project-engine → projectName → "Analytical Engine"` uses an identifier for the
subject and a literal for the value. An IRI is a globally scoped identifier. A prefix
such as `demo:` abbreviates an IRI namespace. A named graph groups facts under an
IRI so MESH can manage their ownership and history. A series records numeric values
over time for an identified subject and property, optionally split by dimensions.

A **model** defines what can be expressed. A **module** implements a reusable
capability. An **instance** runs one ordered composition of modules and model
packages. A **principal** represents the authority of one verified caller.
A model entity and a principal have separate identities, even if both refer to the
same human being.

```text
Model packages ──► loader and indexes ──► published model snapshot
                                                │
Source ──► adapter ──► mapping ──► validation ───┤
                                                ▼
                                  ingestion journal and writers
                                     │                    │
                              RDF named graphs      series and receipts
                                     ▲                    ▲
                                     └── query services ──┘
                                                ▲
Browser / API client / network tool ──► access checks
                                            ▲       ▲
                                   verified token   account grants
```

### A.2 Implementation boundaries

| Component | Responsibility and implementation |
| --- | --- |
| Python kernel | Configuration, module registry, model loading, graph operations, query policy, identity, errors and lifecycle. |
| GraphStore | Persist named RDF graphs and execute graph queries through PyOxigraph. RDFLib handles in-memory RDF manipulation. |
| SeriesStore | Use SQLite with write-ahead logging for sample windows, series lookups and aggregates. |
| SourceAdapter | Collect bounded input bytes and metadata and return a common mapping input. |
| MappingEngine | Apply the supported RDF Mapping Language (RML) subset to input records. |
| ValidationEngine | Check RDF constraints expressed in the Shapes Constraint Language (SHACL) using pySHACL. |
| Interfaces | FastAPI and Pydantic expose typed HTTP operations. The Python CLI provides local commands. React and TypeScript render the browser. Model Context Protocol (MCP) exposes tools. |

Keep backend-specific objects inside adapters. Test graph, series, mapping and
validation protocols against both production implementations and in-memory
substitutes. An additional domain should pass the same acceptance flow without
changes to Python or TypeScript. If a package needs a new rendering primitive,
add a reusable renderer, its vocabulary and conformance tests together.

## B. From package to running model

An instance selects modules and packages in `mesh.toml`. A package lists its resources
in `model.yaml`. The loader resolves dependencies, checks supported constructs and
builds an immutable runtime with indexes for schema, shapes and presentation.
Modules ship their vocabulary alongside their code. Packages can use the capabilities
of enabled modules.

| Package input | Platform responsibility |
| --- | --- |
| Ontology | Index classes, properties, labels, inheritance, domains and ranges. |
| SHACL shapes | Validate values and determine which declared properties a closed model exposes across types and supertypes. |
| Sources and mappings | Collect records through configured adapters and map them to stable RDF terms and observations. |
| Rules | Compute derived facts separately from supplied facts. |
| Views | Resolve entry points, sections, relationship directions, field order and generic renderers. |
| Stored queries | Name reusable questions and execute them under the same query limits as interactive requests. |

The model capability contract defines the supported
subsets of OWL, SHACL and RML. For example, a complex path may work for validation
without yielding a field in the browser. Authors run `mesh model lint` and
`mesh model test` against fixtures before activation.

When a model changes, compare the candidate with the active version and review the impact
on existing data. Correct mappings and re-ingest reproducible inputs. Reserve explicit
migration for retained data that cannot readily be recreated. Retain version information
for explanation. Changing a label or view should preserve entity and series identities.

### B.1 Instance and package contract

Environment settings override instance settings, which override defaults.
This example selects a single domain package by its stable ID. Filenames in
examples describe logical package members. All data needed to follow the worked
example is printed in this document.

```toml
[instance]
modules = ["mesh-core", "mesh-ui", "mesh-ingest", "mesh-rules"]
models = ["io.mesh.models.demo"]

[mesh]
data_dir = "data"
model_dir = "models"
allowed_commands = []
model_watch = false
```

The following manifest illustrates the selected package. Each list is relative
to the package root. A package may omit optional capabilities it does not use.

```yaml
id: io.mesh.models.demo
name: MESH demo
version: 0.1.0
description: People, companies and projects — proof that MESH is domain-agnostic.
ontology:
  - ontology/core.ttl
  - ontology/series.ttl
shapes:
  - shapes/core.shacl.ttl
views:
  - views/defaults.ttl
queries:
  - queries/common.ttl
  - queries/cross_store.ttl
rules:
  - rules/active_projects.rq
  - rules/contributor_count.rq
  - rules/rules.ttl
mappings:
  - mappings/projects.rml.ttl
  - mappings/people.rml.ttl
  - mappings/progress.rml.ttl
sources:
  - sources/projects-file.yaml
  - sources/inline-people.yaml
  - sources/progress-file.yaml
requires:
  - mesh-core
```

Model IDs contain lowercase letters and digits with dot or hyphen separators.
Keep IDs stable when renaming display labels. Check module dependencies before
mounting routes. An inactive module contributes no routes. Load package
declarations before collecting data. Convert source declarations written in
YAML to RDF during indexing so sources can be inspected like other declarations.

The loader records the ordered pieces, versions and checksums. Later layers may
tighten constraints. If any applicable type closes an entity, the allowed predicates
are the union declared for all its types and their ancestors. Platform-generated
series and provenance records have separate writer contracts. Indexes can be rebuilt
from the package. They must never become the only copy of a declaration.

### B.2 Worked example — define a project

The following compact excerpts use Turtle, a text syntax for RDF. Each block
declares its own prefixes. The example follows a subset of the manifest through
the system. It illustrates the data contract and is not an installation bundle.

```turtle
@prefix demo: <urn:mesh:ns:demo#> .
@prefix mesh: <urn:mesh:ns:core#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix qudt: <http://qudt.org/schema/qudt/> .
@prefix unit: <http://qudt.org/vocab/unit/> .

demo:Project a owl:Class ; rdfs:label "Project" .
demo:projectName a owl:DatatypeProperty ;
    rdfs:domain demo:Project ; rdfs:range xsd:string .
demo:startedOn a owl:DatatypeProperty ;
    rdfs:domain demo:Project ; rdfs:range xsd:date .
demo:completionPercentage a owl:DatatypeProperty, mesh:TimeSeriesProperty ;
    rdfs:domain demo:Project ; rdfs:range xsd:decimal ;
    qudt:unit unit:PERCENT .
```

A project must have exactly one name. The date is optional. The completion
property can drive a chart while its maximum count of zero prevents a sample
from being stored directly on the entity.

```turtle
@prefix demo: <urn:mesh:ns:demo#> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

demo:ProjectShape a sh:NodeShape ;
    sh:targetClass demo:Project ;
    sh:property [ sh:path demo:projectName ; sh:datatype xsd:string ;
                  sh:minCount 1 ; sh:maxCount 1 ] ;
    sh:property [ sh:path demo:startedOn ; sh:datatype xsd:date ;
                  sh:maxCount 1 ] ;
    sh:property [ sh:path demo:completionPercentage ; sh:datatype xsd:decimal ;
                  sh:maxCount 0 ] .
```

Use class, property and subclass declarations for schema navigation. MESH supports
core SHACL constraints, paths, class and node targets and subject/object targets.
Custom JavaScript, SPARQL constraints, advanced targets and SHACL rules are outside
this contract. Use the rule engine for derivations. The flat presentation index
uses class-targeted shapes with simple IRI paths. Report unsupported execution
with the offending resource and term so an author can correct it.

### B.3 Publication and concurrent requests

Build the candidate and its indexes in isolation. Compare the candidate with the
serving composition, classify additions and narrowing changes, and report affected
entities before accepting a narrowing change. Recheck package checksums at publication.
Publish model graphs and indexes together under the process's reader/writer gate.

A multi-step operation retains the snapshot it started with. Before committing,
ingestion verifies the checksum again. A conditional HTTP request with stale
assumptions can receive 409. The browser keys model-dependent caches by checksum.
A failed preview leaves the active version alone. Failed publication restores the
previous generation or marks the instance unready if restoration is uncertain.
This boundary covers one process. Retained model versions support explanation
without promising historical rendering or a distributed transaction.

## C. From records to evidence

An entity has a stable IRI. A source mapping determines when two records describe the
same entity. Display labels can change independently. Named graphs separate model
declarations, supplied facts, derived facts and provenance.

1. A source adapter reads the declared input. Mapping runs over the collected records.
2. Mapping emits entities, links and any transient observations. Validation applies
   the model constraints and source policy. A rejected batch must be distinguishable
   from a successful load with no matching results.
3. The ingestion pipeline separates graph facts from numeric samples. RDF describes
   each series. SQLite stores its timestamped values. A series is identified within
   the model by subject, observed property and canonical dimensions.
4. Rules can derive further relationships or summaries. A user can inspect the
   activity behind a derived graph separately from the inputs that supported it.
5. The latest writer is responsible for a graph. Earlier activities remain traceable
   through provenance links. Series receipts in `provenance.db` record batch ranges
   and counts. This supports batch-level explanations, without claiming individual
   triple or sample lineage.

For example, the completion fixture records 12 on 16 July 2026 and 15 on 17 July.
Its mapping associates both with `demo:project-engine` and `demo:completionPercentage`. A chart
selects the series once and reads both points by time range. A later change in the
effective unit requires explicit migration or a genuinely distinct series. Changing
the label cannot convert existing numbers.

### C.1 Source and mapping walkthrough

A file source reads one package file. Directory sources enumerate sorted matches,
HTTP sources can retry and use conditional requests, and inline sources supply
literal content. A command source may execute only an explicitly allowlisted program.
An empty allowlist disables execution. Keep authentication, timeouts and byte limits
in the adapter. A mapping cannot trigger another fetch through its logical source.

Here is the project source and one input row.

```yaml
id: demo-projects-file
kind: file
config:
  path: examples/projects.json
  content_type: application/json
target_graph: inventory
declares_types: true
mapping: demo-projects
```

```json
{"projects":[{"id":"engine","name":"Analytical Engine","started_year":1837,"owner":"analytical","owner_name":"Analytical Engines"}]}
```

The first mapping selects every project and constructs identifiers from its stable
key. A second mapping links the owning company to the same key. The mapping's
date template supplies January 1 by convention because this input has year precision.

```turtle
@base <https://example.org/mapping/projectmap> .
@prefix rr: <http://www.w3.org/ns/r2rml#> .
@prefix rml: <http://semweb.mmlab.be/ns/rml#> .
@prefix demo: <urn:mesh:ns:demo#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<#ProjectMap> a rr:TriplesMap ;
    rml:logicalSource [
        rml:source "input" ;
        rml:referenceFormulation rml:JSONPath ;
        rml:iterator "$.projects[*]"
    ] ;
    rr:subjectMap [
        rr:template "urn:mesh:ns:demo#project-{id}" ;
        rr:class demo:Project
    ] ;
    rr:predicateObjectMap [
        rr:predicate demo:projectName ;
        rr:objectMap [ rml:reference "name" ; rr:datatype xsd:string ]
    ] ;
    rr:predicateObjectMap [
        rr:predicate demo:startedOn ;
        rr:objectMap [
            rr:template "{started_year}-01-01" ;
            rr:termType rr:Literal ;
            rr:datatype xsd:date
        ]
    ] .

<#CompanyOwnershipMap> a rr:TriplesMap ;
    rml:logicalSource [
        rml:source "input" ;
        rml:referenceFormulation rml:JSONPath ;
        rml:iterator "$.projects[*]"
    ] ;
    rr:subjectMap [
        rr:template "urn:mesh:ns:demo#company-{owner}" ;
        rr:class demo:Company
    ] ;
    rr:predicateObjectMap [
        rr:predicate demo:companyName ;
        rr:objectMap [ rml:reference "owner_name" ; rr:datatype xsd:string ]
    ] ;
    rr:predicateObjectMap [
        rr:predicate demo:owns ;
        rr:objectMap [ rr:template "urn:mesh:ns:demo#project-{id}" ; rr:termType rr:IRI ]
    ] .
```

The resulting inventory contains the following facts.

```turtle
@prefix demo: <urn:mesh:ns:demo#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

demo:project-engine a demo:Project ;
    demo:projectName "Analytical Engine" ;
    demo:startedOn "1837-01-01"^^xsd:date .
demo:company-analytical a demo:Company ;
    demo:companyName "Analytical Engines" ;
    demo:owns demo:project-engine .
```

The engine accepts JSON, YAML and CSV inputs. Use root or dotted object paths
with an optional final array wildcard, constant terms, dotted references and
templates. Same-file parent maps support a single equality join or an explicit
cross product. Missing optional references omit a value. Missing required template
values fail. Array indices, recursive paths, filters, computed predicates and SQL
logical tables are outside the supported subset. Treat empty mapping output as a
diagnostic and fail an author fixture that expected entities.

### C.2 Recording measurements

Load the inventory first. This secondary source supplies measurements for an
existing project. It has no authority to declare a new project type.

```yaml
id: demo-progress-file
kind: file
config:
  path: examples/series/project-completion.csv
  content_type: text/csv
target_graph: observed
declares_types: false
write_mode: load_graph
on_invalid: reject_batch
mapping: demo-progress
```

```csv
timestamp,value
2026-07-16T00:00:00Z,12
2026-07-17T00:00:00Z,15
2026-07-18T00:00:00Z,18
```

```turtle
@base <https://example.org/mapping/progressmap> .
@prefix rr: <http://www.w3.org/ns/r2rml#> .
@prefix rml: <http://semweb.mmlab.be/ns/rml#> .
@prefix ql: <http://semweb.mmlab.be/ns/ql#> .
@prefix mesh: <urn:mesh:ns:core#> .
@prefix demo: <urn:mesh:ns:demo#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<#ObservationMap> a rr:TriplesMap ;
    rml:logicalSource [
        rml:source "input" ;
        rml:referenceFormulation ql:CSV
    ] ;
    rr:subjectMap [
        rr:template "urn:mesh:observation:demo-project-engine:{timestamp}" ;
        rr:class mesh:Observation
    ] ;
    rr:predicateObjectMap [
        rr:predicate mesh:ofSeries ;
        rr:objectMap [ rr:constant <urn:mesh:series-description:demo-project-engine-progress> ]
    ] ;
    rr:predicateObjectMap [
        rr:predicate mesh:sampleTime ;
        rr:objectMap [ rml:reference "timestamp" ; rr:datatype xsd:dateTime ]
    ] ;
    rr:predicateObjectMap [
        rr:predicate mesh:sampleValue ;
        rr:objectMap [ rml:reference "value" ; rr:datatype xsd:double ]
    ] .
<#SeriesDescriptionMap> a rr:TriplesMap ;
    rml:logicalSource [
        rml:source "input" ;
        rml:referenceFormulation ql:CSV
    ] ;
    rr:subjectMap [
        rr:constant <urn:mesh:series-description:demo-project-engine-progress>
    ] ;
    rr:predicateObjectMap [
        rr:predicate mesh:subject ;
        rr:objectMap [ rr:constant demo:project-engine ]
    ] ;
    rr:predicateObjectMap [
        rr:predicate mesh:observedProperty ;
        rr:objectMap [ rr:constant demo:completionPercentage ]
    ] .
```

For each observation, resolve the series descriptor before writing the sample.
The three rows produce three points for one identity. The subject is
`demo:project-engine`, the property is `demo:completionPercentage`, and the
dimension set is empty. For a measurement split by region, each distinct region
value would identify a different series. Reordering dimension keys must preserve
identity.

An explicit descriptor unit overrides the ontology default. Ambiguous defaults
require an explicit unit. The effective unit is fixed at descriptor creation,
even for an empty chart. A transition to or from an unknown unit also requires
a deliberate migration. Keep the assigned series ID stable across indexing and
journal replay. A chart shows the stored unit for each dimension combination.

### C.3 Graph ownership

Use `urn:mesh:ns:` for vocabulary. Construct graph names from validated IDs using
the following separate branches. Braced names denote substitutions.

| Graph name | Content and writer |
| --- | --- |
| `urn:mesh:model:{id}:{part}` | Loader-owned ontology, shapes, views, queries or sources. |
| `urn:mesh:model:{id}:{version}:{part}` | Retained model declaration snapshots. |
| `urn:mesh:data:{id}:inventory` | Entity identities, types and relationships supplied by inventory sources. |
| `urn:mesh:data:{id}:observed` | Supplied observation facts after numeric series extraction. |
| `urn:mesh:data:{id}:source:{source_id}` | Data isolated by source. |
| `urn:mesh:data:{id}:derived` | Rule results. |
| `urn:mesh:data:{id}:series` | Platform-owned descriptors linking subject, property and dimensions to series IDs. |
| `urn:mesh:data:{id}:provenance` | Activities and graph attribution. |
| `urn:mesh:quarantine:{id}` | Retained invalid candidates for explicit review. |

Reject source attempts to replace platform-owned graphs. Replacing a data
graph must never orphan samples by erasing the descriptor registry. The private
account dataset proposed in Appendix E is outside every branch in this table.

### C.4 Validation, commit and recovery

1. Capture the composition checksum and collect bounded input. Construct the
   candidate in memory. Extract transient observations, apply the predicate
   allowlist and validate the candidate against relevant existing facts. For
   replacement, exclude the outgoing copy from cardinality checks.
2. Reject invalid input or retain it in quarantine according to policy. Revalidation
   requires an explicit action. Model reload alone never promotes a quarantined batch.
   Dry runs leave RDF, samples, quarantine and ingestion receipts unchanged. Shared
   requests may still leave an audit record.
3. Before crossing the write boundary, persist journal intent, resolved series IDs
   and batch payloads. Track graph publication, series persistence and receipt
   completion separately. These stores do not share an atomic commit.
4. On interruption, reconcile the journal with durable receipts. Replay missing
   batches idempotently. Report an uncertain outcome if the store cannot
   confirm the write. Never assume that a timeout rolled back a write.
5. Record the activity, source, composition pieces and versions. Attribute each
   written graph to its latest writer and follow earlier inputs through
   `prov:used`. Series receipts associate a batch with an activity, series ID,
   first and last timestamps and count. Keep these records off closed entities.

The running API owns persistent stores. Use its recovery operation while serving.
Offline `mesh ingest retry-series <activity_id>` requires exclusive store ownership.
Restore graph, series, receipt and journal state from a consistent recovery point.
Reconcile unresolved activities before accepting more writes.

### C.5 Derived facts

A rule declares an identifier, execution order, enabled state, trigger and optional
dependencies. Execute prerequisites before dependent rules. For example, this
rule can mark a project active when the graph contains a start date and a contributor.
The wider demo schema declares the additional predicates. The three completion
samples alone produce no active flag.

```sparql
PREFIX demo: <urn:mesh:ns:demo#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

CONSTRUCT {
  ?project demo:isActive true .
}
WHERE {
  GRAPH ?g {
    ?project a demo:Project ;
             demo:startedOn ?started .
    ?person demo:contributesTo ?project .
  }
}
```

Rules read RDF. Use a cross-store query for numeric history. If a rule needs a
summary value, the model must explicitly project that summary into RDF and define
how it is refreshed. Avoid treating a historical aggregate as a current fact.

## D. Reading and explaining data

The API owns the running instance's persistent stores. The generic browser requests
resolved views, follows incoming and outgoing links, and fetches chart windows on demand.
A declared relationship omitted from a named section can still appear under
**Other relationships**. Schema browsing explains the available classes and properties.

Read-only SPARQL answers graph questions. A cross-store query can select entities and
series from RDF and then request a bounded time window from the series store. Keep
empty results, invalid queries and exceeded limits distinct. Tools and conversational
clients use bounded operations under the caller's permissions. An answer should carry
entity or series references that the user can open and check.

Trusted local mode relies on the host boundary. Local CLI and stdio MCP maintenance
use OS account authority. Shared HTTP and network MCP requests pass through MESH's
identity and capability checks. Appendix E covers sessions, revocation and audit.

### D.1 Presentation contract

Choose an applicable class view using its target, priority and inheritance
settings. Use a generated view when no explicit view applies. Resolve labels
and ordered sections on the server. For example, these declarations give
the same project a name and a chart without client-side project logic.

```turtle
@prefix demo: <urn:mesh:ns:demo#> .
@prefix meshui: <urn:mesh:ns:ui#> .

demo:ProjectView a meshui:View ;
    meshui:targetClass demo:Project ; meshui:priority 10 ;
    meshui:labelProperty demo:projectName ;
    meshui:section demo:ProjectIdentity, demo:ProjectProgress .
demo:ProjectIdentity a meshui:Section ;
    meshui:title "Identity" ; meshui:renderer meshui:KeyValue ;
    meshui:order 1 ; meshui:property demo:projectName .
demo:ProjectProgress a meshui:Section ;
    meshui:title "Progress" ; meshui:renderer meshui:MetricChart ;
    meshui:order 2 ; meshui:defaultWindow "30d" ;
    meshui:property demo:completionPercentage .
```

Relationship lists use `meshui:property` for outgoing links and
`meshui:incomingProperty` for incoming links. Reserve named links before
filling catch-all sections. From the project, the incoming `demo:owns` link
leads to Analytical Engines. Keep filters, evidence visibility and selected
chart dates in shareable URLs. A saved link reopens a query against current data.

### D.2 API walkthrough

Use these HTTP operations against the instance origin. URL-encode IRIs, including
the fragment separator. In shared mode send the access token in the Authorization
header. The following reads assume a reader grant.

| Request | Use |
| --- | --- |
| `GET /api/v1/model/version` | Identify the published version for cache keys. |
| `GET /api/v1/overview` | Discover model-defined entry points. |
| `GET /api/v1/schema/hierarchy` | Explore class inheritance. |
| `GET /api/v1/entities/view?uri=urn%3Amesh%3Ans%3Ademo%23project-engine` | Resolve the project view and chart section. |
| `GET /api/v1/entities/relationships?uri=urn%3Amesh%3Ans%3Ademo%23project-engine&direction=in` | Inspect incoming links. |
| `GET /api/v1/entities/provenance?uri=urn%3Amesh%3Ans%3Ademo%23project-engine` | Find the activities behind the entity. |
| `GET /api/v1/series/{series_id}/samples?start=2026-07-15T00:00:00Z&end=2026-07-19T00:00:00Z` | Substitute the resolved series ID and retrieve the three fixture values. |
| `POST /api/v1/query/cross-store` | Run a bounded graph and series query. |

Series responses include timestamps in nanoseconds, values, unit, sample count,
resolution, aggregation and truncation. Where available, distinguish raw,
rolled-up, empty, expired and unavailable intervals. Never turn missing coverage
into zero. A relative 30-day chart can legitimately be empty for the fixed July
fixture. Choose its explicit date range to reproduce the example.

### D.3 Query and tool policy

The following stored query specification asks which projects exceeded 80 percent
at least once in a rolling window with three or more samples. It belongs in the
`mesh:crossStoreSpec` string of a `mesh:StoredQuery`. The graph step returns
entity identifiers. The series step filters by the selected property, window
and minimum count. The three example values have a maximum of 18 and cannot
satisfy this threshold even when the window covers all three.

```json
{
  "graph": {
    "sparql": "PREFIX demo: <urn:mesh:ns:demo#> SELECT ?entity ?label WHERE { GRAPH ?g { ?entity a demo:Project ; demo:projectName ?label . } }"
  },
  "series": {
    "property_uri": "urn:mesh:ns:demo#completionPercentage"
  },
  "window": {
    "relative": "30d"
  },
  "predicate": {
    "aggregation": "max",
    "comparator": "gt",
    "threshold": 80,
    "min_samples": 3
  },
  "mode": "graph_first"
}
```

Treat user, stored and assistant-generated queries as untrusted. Enforce read-only
policy and resource limits before returning results. Keep SPARQL updates separately
disabled by default. Bound graph expansion and avoid unconstrained traversals.
The default graph query limits are 30 seconds, 10,000 rows and 10,000,000 response
bytes. The series row ceiling is 50,000, with a default chart target of 500 points.
A collected document defaults to a 64 MiB ceiling.

An assistant can inspect relevant schema, select entities, query bounded windows
and cite evidence. Apply the caller's permissions and tool budget at every step.
Return links to the supporting entities and activities. Keep the full graph,
credentials and private directory outside the prompt. Distinguish observation
time from collection time when reporting freshness.

## E. Shared authentication and the proposed RDF directory

The role matrix and account examples below describe the compatibility profile.
For the scoped profile, apply section 5 after verifying the account and before
returning data or executing an operation. Scope may reduce any listed grant.
The policy graph and editing capabilities require separate validation.

### E.1 Trust boundary

An external OpenID Connect provider authenticates the person. MESH verifies the access
token, resolves the verified identity to an enabled RDF account and checks its grant
for the requested operation. A valid token alone cannot create an account. A person
described by an application model has no login rights by virtue of that description.

Keep issuer, audience, trusted key endpoint, browser client and directory location
in operator configuration. Load the directory from an operator-owned Turtle file
into a separate, read-only RDF dataset. Exclude it from model composition, application
SPARQL, exports, browser search, ingestion, rules and agent tools. Even a model
administrator cannot edit accounts through a graph update. Keep credentials, tokens,
private keys and password hashes out of RDF.

### E.2 Account vocabulary

The following example uses a proposed platform namespace. Each account IRI is an
opaque, permanent identifier. The issuer and subject together identify the external
identity. Use exact string equality with the verified claims. Email addresses and
display names can change and play no part in matching.

```turtle
@prefix access: <urn:mesh:ns:access#> .

<urn:mesh:account:01> a access:User ;
    access:issuer "https://identity.example/realms/mesh" ;
    access:subject "user-7f2" ;
    access:enabled true ;
    access:role access:Reader .

<urn:mesh:account:02> a access:Service ;
    access:issuer "https://identity.example/realms/mesh" ;
    access:subject "import-83a" ;
    access:enabled true ;
    access:capability access:Ingest ;
    access:sourceId "demo-progress-file" .
```

Validate the complete directory before serving shared requests. Use closed shapes for
record structure and a platform check for uniqueness across records.

- Require one account IRI, one explicit type, one configured issuer, one nonempty
  subject and one boolean enabled value per account. Reject duplicate issuer/subject
  pairs, even across disabled accounts and services.
- A user has exactly one role from the table below. A service has explicit capabilities
  and no human role. Reject unknown terms, mixed grants and wildcard sources.
- Use only asserted triples. Do not follow imports, infer membership, merge accounts
  through `owl:sameAs` or accept access vocabulary from model graphs.

| RDF grant | Effective permissions |
| --- | --- |
| `access:Reader` | Read across the instance, including queries, provenance and Ask. |
| `access:Operator` | Reader plus monitoring, ingestion, validation, rules and schedule operations. |
| `access:Admin` | Operator plus model administration and separately enabled SPARQL updates. |
| Service capabilities | Any nonempty subset of `access:Read`, `access:Monitor`, `access:Ingest`. Require exact source IDs if and only if ingestion is granted. |

Compile validated accounts into an immutable lookup keyed by issuer and subject.
Reuse the grant validator and operation policy. Permissions remain instance-wide
except for service ingestion targets. The design provides no per-entity or tenant isolation.

| Capability | Operations | Human roles |
| --- | --- | --- |
| `read` | Browse schema, entities, series and evidence, execute read queries and use tools. | Reader, operator, admin |
| `monitor` | Read readiness, metrics and instance status. | Operator, admin |
| `ingest` | Run a source ingestion. | Operator, admin |
| `operate` | Inspect sources and quarantine, manage schedules, validate graphs and run rules. | Operator, admin |
| `administer` | Compare, reload or migrate models and invoke separately enabled graph updates. | Admin |

The directory is managed offline. The application capability `administer` carries
no permission to provision principals or modify the issuer configuration.

### E.3 Sign-in and request handling

1. The browser starts authorization code flow with S256 PKCE. The provider handles
   credentials and any additional factors. The browser keeps tokens in memory and
   sends the API access token as a bearer credential.
2. MESH checks the access-token type, allowed algorithm, signature, issuer, audience,
   required claims and lifetime using the configured trust anchors. Reject ID tokens
   and ignore forwarded identity headers and token role claims.
3. Check expiry and revocation on each protected operation and tool call.
   Resolve the verified pair in the private index and require an enabled account.
4. Match the operation to a capability and check any source restriction. Deny
   unclassified operations. Expose the caller's role and capabilities through
   `/api/v1/access/session`. UI visibility never grants authority.
5. Preserve existing mutation audit records. Correlate decisions with the account
   IRI and directory revision without recording credentials or the directory contents.
   Sign-out clears browser credentials and protected caches. Use revocation to
   invalidate outstanding access before expiry.

The identity key follows OpenID Connect Core §5.7. Appendix E.7 below spells out
the access-token checks for MESH's RFC 9068 §4 profile.

### E.4 Provisioning and rollout

Keep current configuration bindings as the default. An explicit RDF selection would
replace the binding source for a shared instance. Reject mixed sources. Provision
the first administrator offline, validate the directory and compare effective grants
against existing bindings before switching. A missing or invalid selected directory
blocks startup. Never fall back to local trust.

Publish a validated replacement atomically and restart all serving processes to
activate it. For immediate removal, revoke the subject first, then disable the account
and restart. Preserve revocations across rollback. Restore previous bindings only
after checking that withdrawn access stays withdrawn. Model reloads and migrations
cannot change the directory.

### E.5 Baseline shared settings and proposed migration

The following TOML illustrates the **baseline** configuration for the two example
accounts. Replace example URLs and IDs for an actual instance. Use one trusted
issuer per instance. Only the minimal health response at `/health` and browser
bootstrap at `/api/v1/access/config` are public in shared mode.

```toml
[mesh.access]
mode = "shared"
issuer = "https://identity.example/realms/mesh"
jwks_url = "https://identity.example/realms/mesh/protocol/openid-connect/certs"
audience = "https://mesh.example"
public_url = "https://mesh.example"
browser_client_id = "mesh-browser"
audit_path = "/var/lib/mesh/audit.jsonl"
revocations_path = "/run/mesh-revocations/revocations.json"

[mesh.access.bindings."user-7f2"]
role = "reader"

[mesh.access.bindings."import-83a"]
role = "service"
capabilities = ["ingest"]
sources = ["demo-progress-file"]
```

For the **proposed** RDF option, retain the trust settings and replace all
`bindings` tables with these two fields inside `[mesh.access]`. These are proposed
field names and will fail validation on an unmodified installation.

```toml
grant_source = "rdf"
directory_path = "/etc/mesh/private/accounts.ttl"
```

Limit directory write access to the provisioning authority and give the MESH
process read access. Store the directory separately from package uploads,
application backups and source roots. Back it up under the same restricted access.
Choose a bounded file size and account count before parsing. Reject unsupported
formats and external references. Record a digest of the validated snapshot as its
revision. Provision additional users by assigning fresh IRIs and verified
issuer/subject pairs. Never recycle an IRI when someone leaves.

### E.6 Directory validation contract

This proposed SHACL shape checks the common account fields and the two grant
forms. Load it from trusted platform code independently of domain shapes.
Run it over the isolated account graph with inference disabled.

```turtle
@prefix access: <urn:mesh:ns:access#> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

access:AccountShape a sh:NodeShape ;
    sh:targetClass access:User, access:Service ;
    sh:nodeKind sh:IRI ; sh:closed true ;
    sh:property [ sh:path rdf:type ; sh:minCount 1 ; sh:maxCount 1 ;
                  sh:in (access:User access:Service) ] ;
    sh:property [ sh:path access:issuer ; sh:datatype xsd:string ;
                  sh:minCount 1 ; sh:maxCount 1 ; sh:minLength 1 ] ;
    sh:property [ sh:path access:subject ; sh:datatype xsd:string ;
                  sh:minCount 1 ; sh:maxCount 1 ; sh:minLength 1 ; sh:maxLength 256 ] ;
    sh:property [ sh:path access:enabled ; sh:datatype xsd:boolean ;
                  sh:minCount 1 ; sh:maxCount 1 ] ;
    sh:property [ sh:path access:role ; sh:maxCount 1 ;
                  sh:in (access:Reader access:Operator access:Admin) ] ;
    sh:property [ sh:path access:capability ;
                  sh:in (access:Read access:Monitor access:Ingest) ] ;
    sh:property [ sh:path access:sourceId ; sh:datatype xsd:string ;
                  sh:minLength 1 ; sh:maxLength 256 ; sh:pattern "^[a-z0-9][a-z0-9._-]*$" ] ;
    sh:or (
        [ sh:property [ sh:path rdf:type ; sh:hasValue access:User ] ;
          sh:property [ sh:path access:role ; sh:minCount 1 ] ;
          sh:property [ sh:path access:capability ; sh:maxCount 0 ] ;
          sh:property [ sh:path access:sourceId ; sh:maxCount 0 ] ]
        [ sh:property [ sh:path rdf:type ; sh:hasValue access:Service ] ;
          sh:property [ sh:path access:role ; sh:maxCount 0 ] ;
          sh:property [ sh:path access:capability ; sh:minCount 1 ] ;
          sh:or (
              [ sh:property [ sh:path access:capability ; sh:hasValue access:Ingest ] ;
                sh:property [ sh:path access:sourceId ; sh:minCount 1 ] ]
              [ sh:not [ sh:property [ sh:path access:capability ; sh:hasValue access:Ingest ] ] ;
                sh:property [ sh:path access:sourceId ; sh:maxCount 0 ] ]
          ) ]
    ) .
```

The compiler must also check every graph subject, including records that would
escape the shape's class targets. Reject an empty directory, untyped records,
unrecognized types, issuer mismatches and duplicate identity keys. Build a new
index in isolation and publish only after every record passes. Do not authorize
by running arbitrary SPARQL against the account graph.

### E.7 Verification and authorization algorithm

Register the browser as a public client with an exact callback at
`https://mesh.example/auth/callback`, S256 proof key for code exchange (PKCE),
the API resource audience and the browser origin. Use HTTPS. Request
`openid profile` with the API resource indicator. The public client ID and
API audience must differ. Keep transaction state in session storage, tokens
in memory and credentials out of URLs, logs and persistent browser caches.

The API accepts signed RS256 JWT access tokens with type `at+jwt` or
`application/at+jwt`. Select a key by `kid` from the configured JSON Web Key
Set. Reject any invalid signature. Reject inline keys and token-selected key
locations. The default key cache lifetime is 300 seconds with a 10-second
refresh cooldown. Fail closed when a required key cannot be verified.

| Claim | Check |
| --- | --- |
| `iss`, `aud` | Match the configured issuer and API audience. |
| `sub`, `client_id`, `jti` | Require nonempty strings of at most 256 characters for subject, client and token ID. |
| `iat`, `exp` | Require integer issue and expiry times, a currently valid token and a positive lifetime up to 3,600 seconds by default. |

The following decision procedure applies to protected calls once shared mode is
active. It describes the proposed lookup alongside the existing operation checks.

```text
verify credential and required claims                      invalid → 401
check revocation state for subject and token ID            revoked → 401
look up exact (issuer, subject) in the directory index
require one enabled account                               absent or disabled → 403
resolve operation to a known capability                    unknown → 403
require capability in the account's effective grant        missing → 403
for service ingestion require exact target source ID       outside grant → 403
for audited mutations durably record intent                unavailable → 503
execute within the caller's limits and record outcome
```

Unavailable identity or revocation infrastructure yields 503. An authenticated
reader may see the project and its evidence. The same reader requesting an import
gets 403. The example service can import progress but cannot import inventory,
read project data or call the reader-only session endpoint. Token scopes and an
application triple asserting `access:Admin` cannot change either outcome.

### E.8 Session lifecycle, audit and recovery

- **Session.** Return the effective role and capabilities to authorized callers
  at `/api/v1/access/session`. A 401 clears the browser session. A 403 keeps
  the current identity and reports insufficient permission. Explicit renewal
  uses a rotating refresh token when available or repeats sign-in. A page reload
  starts a fresh authorization round trip. Logout cancels outstanding requests,
  clears protected caches and prevents a late renewal from restoring access.
  Provider single sign-on and previously issued tokens can outlive app logout.
- **Tools.** Bind stateful network sessions to issuer, subject and client ID.
  Recheck expiry, revocation and permission per tool call. Reconnect a stateful
  event stream after renewing credentials. Internal workers have distinct actors.
- **Revocation.** Initialize the protected revocation file with
  `{"subjects":[],"tokens":[]}`. Add exact subjects or token IDs and atomically
  replace the file while preserving prior entries. Missing, malformed or oversized
  state blocks verification. Each list is limited to 2,048 entries and the file
  to 64 KiB. Disabling an identity only at the provider may leave existing tokens
  usable until expiry. An already executing mutation finishes under its original
  decision and is audited.
- **Audit.** Record actor, operation, bounded target, timestamp, attempt and
  request IDs, model checksum and outcome. Omit credentials, payloads, query
  bodies and raw exception messages. Record denied attempts separately. A normal
  return can still carry a failed business receipt. If the final audit write fails,
  block further mutations, preserve the unmatched intent and reconcile it against
  receipts before recovery.
- **Recovery.** Restore the account directory and audit evidence under restricted
  permissions. Reapply current revocations before reopening access. Verify a known
  permitted and a known denied operation. Never expose local mode as a fallback
  when shared identity services are unavailable.

## F. Baseline and directory acceptance checks

These cases exercise the baseline and compatibility profile. Run the scoped
access checks in section 8 separately before shared release.

| Scenario | Expected result |
| --- | --- |
| Start two unrelated packages in sequence | Each supports navigation, validation and explanation with unchanged platform and browser code. |
| Load the completion fixture | One series returns the dated points. Its receipt identifies the batch. A conflicting unit is rejected. |
| Sign in as the example reader | Entity and series reads succeed. Ingestion returns 403. |
| Use the example service | Only ingestion of `demo-progress-file` succeeds among protected operations. |
| Present an expired, revoked or wrong-issuer token | Return 401. A verified but unknown or disabled subject receives 403. |
| Supply duplicate bindings or an unknown role | Reject the directory before activation. Unavailable verification state at request time yields 503. |
| Ingest a forged administrator triple or query every model graph | Permissions stay unchanged and private directory records remain inaccessible. |
| Revoke a subject during a network tool session | The next call fails even if the session was established earlier. |
| Remove the required project name | Validation identifies the missing property before either store is changed. |
| Interrupt a series write after graph publication | Receipt reconciliation completes the batch once without duplicate points. |
| Submit an invalid model revision during a read | The serving version remains available and the read uses one consistent snapshot. |
| Disable a previously enabled RDF user and activate the replacement | A valid token for that account yields 403. No other role is inherited. |
| Omit the source restriction for service ingestion | The directory fails validation before activation. |
| Query a fixed fixture with a window that misses its dates | The chart shows an empty interval and retains its unit. |
