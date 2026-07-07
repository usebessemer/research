# Workspaces as R&D Labs: A Capability Economy for Agent Systems

*An accessible overview is in [the README](README.md). This is the full paper.*

## TL;DR

An agent OS practice already produces reusable agent capabilities as a byproduct of client work — today by hand, one bespoke extraction at a time. This paper names that motion and argues for systematizing it: **client workspaces are R&D labs**; a **permissioned, human-gated extraction pipeline** harvests the generalizable *shape* of what gets built in them; an **open library** distributes it back to every instance.

Four contributions. (1) A **skill/class taxonomy** — a skill is a verb, a class is a character; a class = skills + a contract + a boundary — with a maturation ladder (workspace skill → shared skill → class) and **two worked characters**: a domain character (the Bookkeeper) and a management character (the **DevLead** — the delegating lead that manufactures the other instances, running live in two instances today). (2) The extraction is **gated-assist, not automatic**: detection and drafting automate without limit; the ratification act at the IP boundary asymptotes at one-click, never zero-click — by policy, not incapacity. (3) An **open plug-in library** with a two-source intake (permissioned client extraction now; community contribution as a phase-2 trust problem). (4) The strategic consequence: with library and tooling both open, **the durable asset is the deal-flow and steward position that feed the pipeline, not the catalog or the tool**.

Honest status, up front: the pipeline's instrument is spec'd with its build slot decided but **not yet built**; the library is one shipped class deep; the compounding claim is a **conjecture argued for**, with one early cross-instance data point (the management character) and none yet for domain classes.

## Abstract

The agent OS already produces reusable agent capabilities as a byproduct of client work — but it does so **by hand, one bespoke extraction at a time**. Two capabilities to date have been generalized out of specific working instances (the public `receipt-intake` service, extracted and sanitized from Javed's private one; the Bookkeeper framework's code core, generalized from instance #1), and a third is happening live right now (a golden-template *candidate* being hand-distilled from Todd's workspace to feed icm-kit's still-unbuilt `init`). This paper argues that motion should be **systematized into a bidirectional capability economy**: client workspaces function as R&D labs where capabilities are born solving real problems; a permissioned, human-gated extraction pipeline harvests the *generalizable shape* of those capabilities; and an open library distributes them back to every instance. We (1) define the **skill/class taxonomy** that organizes what gets harvested, (2) characterize the extraction as **necessarily judgment-assisted, not automatic**, (3) specify the **plug-in library** and its permission model, and (4) argue the strategic consequence: the practice's durable asset is not the capability *catalog* but the **deal-flow and steward position that feed the pipeline**. The pipeline itself is proposed, not built; the compounding it predicts is a conjecture this paper argues *for*, not a demonstrated result.

## Status: what exists today vs. what this paper proposes

To keep the argument honest, the frame up front (verified against the live system):

- **Done today.** The public `receipt-intake` extraction (live, sanitized fresh-history, leak-checked). The Bookkeeper framework code, generalized from instance #1's clean core (agent-classes v0.1.0, one class shipped). "Push" as versioned dependency (`bookkeeper @ v0.1.0` pinned into a consumer app).
- **In flight.** The `init` golden-template extraction — Todd's hand-distilled skeleton is *offered* as a candidate; the intake mechanism is an open question and `init` itself is an unbuilt stub, so nothing has been contributed back yet. This is the manual pattern caught *mid-motion*.
- **Spec'd since the first draft (same day).** The extraction *tool* of §5 is no longer merely proposed: `icm-kit sanitize` is spec'd (support + extraction modes, the shown-before-push manifest, fail-closed on unclassified content) with its epic filed and **first place in the build order** (decided 2026-07-06). The standing "extraction permission" engagement term is **ratified** (2026-07-06) — new engagements carry it by default; clients can strike it; every actual extraction still human-ratifies.
- **Proposed by this paper (does not exist yet).** The plug-in library as a browsable/installable/community surface; community contribution intake. `agent-classes` today is the **seed** of the library (a hand-curated public repo with a strict no-client-specifics rule), not yet a contribution-intake surface.

The body uses present tense freely; read it against this frame.

## 1. The thesis: workspaces stop being deliverables and become R&D labs

The standard consulting output is a deliverable: a client gets a thing, the engagement ends, and the next engagement starts from zero. The standard services model trades hours and captures little *reusable asset* across engagements.

The agent-OS model changes what an engagement *produces*. When a client's workspace is populated with agents/analysts/skills that solve their real problems, those capabilities have a **double life**: they are simultaneously the client's tools *and* raw material for a reusable library. The engagement pays off twice — delivery, plus an R&D harvest. Under this framing, **every workspace is a lab**, every client's real problem is an experiment, and the best results are harvested into an asset that could make the *next* engagement start further ahead.

This is not a new capability of the system. It is a name for what the system already does by hand. The claim of this paper is narrower and sharper: **the harvest should be a repeatable pipeline, not a hand-craft each time.**

## 2. The observation: the pattern already runs manually (two done, one live)

Three extractions establish the pattern as real and recurring. Their maturity differs, and the difference matters:

- **The public `receipt-intake` service (done).** A sanitized, fresh-history extraction of Javed's private instance — general core + Gmail adapter public; the client-specific Armature adapter (code + tests) left instance-side, with only a scrubbed provenance note surviving in public docs; an adversarial leak-check gated the push and caught real client data. This is the cleanest completed instance of the pull.
- **The Bookkeeper framework code (done, but a nuance).** Instance #1's *clean code core* was extracted and generalized into the framework. Note the design history, because it refines the thesis: the Bookkeeper was a deliberate **class-first** build (decided 2026-06-25, explicitly *revising* an earlier instance-first / extract-at-#2 plan). The *class* was designed general-in-interface from day one and is *hardened* by the instance; the *code* was harvested from the instance. So extraction here operated on **artifacts (code)**, not on the class abstraction. That is not a weakness of the thesis — it sharpens it: the pull can target code/skills without the class being "discovered" by extraction (see §4).
- **The `init` golden template (in flight).** Todd's hand-built AIOS structure is being distilled into a generic skeleton and *offered* as a subtask-2 golden-template candidate. But `init` is an unbuilt stub, the intake mechanism is still an open ask, and nothing has been contributed back. This is the manual pattern **observed live** — the most direct evidence that the motion recurs, precisely because it is happening now rather than in a tidy past.

Each required judgment about what was generic versus instance-specific. Each is bespoke. Systematizing them is the subject of the paper.

## 3. The bidirectional flow, and its asymmetry

Two directions, and they are **not symmetric** — conflating them is the first analytic error. The asymmetry is not "one is easy, one is hard"; it is that **pull contains an irreducible human-judgment seam and push does not.**

**Push (library → workspaces) is the more mechanizable half.** A capability exists; install it into a workspace. This is package management — a versioned dependency, an `init`-style scaffold, or a GitHub-workflow-mediated PR into a client repo. It has real engineering (version compatibility, adapter wiring, config mapping, conflicts with local customization — §10 Q5 leaves the per-tier install mechanism open), but none of it requires a judgment about *what a thing means*. The system already does the simplest form: pinning `bookkeeper @ v0.1.0` into the bookkeeper-ui consumer is a class being pulled in as a versioned dependency; `init` generating standard features is a push at birth.

**Pull (workspace → library) is distillation, not copying, and it carries the irreducible seam.** A workspace capability is a *superposition* of the generic and the specific. Todd's outreach analyst decomposes as:

```
outreach_analyst = [his voice] + [his ventures] + [the generic capability:
                    "draft outreach from a prospect + N facts, in the operator's voice"]
```

Generalizing means **peeling the first two terms off and parameterizing them**, keeping only the third. Deciding which term is which is judgment — the same *generic-shape-vs-client-content* seam that recurs throughout the system (§7). This is what makes the pull irreducibly human-gated (§5) while the push is "merely" engineering.

## 4. The taxonomy: what is a skill, what is a class

Harvesting requires a target category. We define two, on a ladder rather than a binary. (*Terminology note: "skill" throughout this paper means the prompt/procedure sense — a `.claude/skills/` capability. The framework also uses "skill" for a Python method like `categorize(ledger_source, config, period)`; disambiguating these two senses is itself a prerequisite, flagged below.*)

**A skill is a verb; a class is a character.** A skill is something an agent *does*; a class is an agent you *instantiate and run*. Operationally:

| Axis | **Skill** | **Class** |
|---|---|---|
| Job scope | one capability, one job | a bounded *role* — a cluster of related jobs done with judgment |
| Definition | a prompt/procedure (markdown ± light code) | a *contract*: typed ports + orchestrated skills + a boundary |
| World-connection | self-contained; works on what it is handed | connects to external systems through defined ports/adapters |
| State | invoke → return; stateless-ish | standing; holds precedent/memory across runs |
| Safety | advisory/draft-only; no formal gate | *when it touches something consequential*, a §5-style fail-safe |
| Deploy unit | dropped into any workspace, used as-is | instantiated per client (generic class + instance config) |
| Promotion ceremony | low (sanitize + list) | high (versioned, acceptance-reviewed, ports discipline) |

The relational insight: **a class is composed of skills + a contract that binds them + a boundary.** This is not analogy — it maps 1:1 to the real code: the Bookkeeper class is `skills/` (categorize, reconcile, close_period, …) + `ports.py`/`contracts.py` (the typed adapter + Contract A/B interfaces) + `orchestrator.py`'s standing-run §5 fail-safe. Skills are the parts; a class is the assembled, deployable role. This yields a promotion ladder and a **maturation path**:

> **workspace skill → shared skill → (when a cluster + a contract + a boundary cohere) → agent class**

Most classes are not born as classes. They begin as a skill that grew neighbors. Todd's *outreach-drafting* is one job, prompt+voice, no ports, draft-only → a **skill**. But outreach + prospect-research + lead-scoring + a tracking board, cohering into "his BD analyst" — pulling in prospects (a port), maintaining a pipeline (state), never sending without approval (a boundary) — is an **Outreach Analyst class**, instantiated per client with voice + target-domain as config. (The ladder names the *ingredients* of coherence; the precise threshold is deliberately an open question — §10 Q1.)

**The second worked character — and the first cross-instance evidence.** The taxonomy should survive a character that is not a domain worker. The **DevLead** — the *delegating lead* of the agent-OS operating model — passes the class test on live evidence rather than design intent:

- **Skills (verbs):** `specAndDispatch` (author a spec, publish it to the leaf's task substrate, hand a bare launch), `reviewHandback` (multi-dimension adversarial acceptance), `verifyClaim` (empirical re-verification of a hand-back's load-bearing claims — never trust the green), `mergeOnGreen`, `surfaceDecision` (fork + options + recommendation, routed to the principal), `foldFriction` (spec ← dogfood learnings). These are general: the same verb set ran unchanged across a tooling repo, two product repos, and a client-instance build.
- **Contract:** intake = self-fetch from the coordination substrate on boot (channels, boards, the sole `dev-ready` task); output = reviews on the pull request, specs as issues, acceptance records — the same Contract A/B shape as the domain class, with the substrate in place of the ledger.
- **Boundary:** merges integration branches autonomously on a green review; **never** cuts a release; never authors the product; strategic and irreversible calls route to the human. A §5-shaped boundary, operating live for weeks across real merges.

Two properties distinguish it from the domain character and sharpen the taxonomy. First, its skills are **judgment-verbs orchestrated over a substrate**, not pure functions — so its capture artifact is a charter plus procedural skills (some already executable as reusable review-workflow scripts), with the mechanizable fraction growing over time: the §5 invariant applies to the lead itself (the plumbing automates; the review judgment and the ratification click stay). Second, it supplies the paper's **first cross-instance reuse data**: two instances of the character run concurrently in the reference system (one per stream), executing the identical verb set by convention — including, this week, running the full `specAndDispatch → reviewHandback → verifyClaim → mergeOnGreen` cycle *against each other* across a repo hand-off. The management character is therefore further up the maturation ladder than any domain class except the Bookkeeper — and its formalization has a waiting enforcement half: the structure-linter's deferred role layer (role well-formedness rules — a delegating lead must declare a leaf; a lead authoring work products is a failure code) is the *lint* side of exactly this capture, the same generate/enforce duality the rest of the stack runs on.

Two honest edges. **Vocabulary:** the "skill" overload above must be resolved before the taxonomy can be applied without confusion. **The safety axis is not definitional:** a class has a §5 fail-safe *when it touches something consequential* (money, sending, filing), not by virtue of being a class — the Outreach Analyst's "never send without approval" is a gate on a skill-level action, a boundary case that the axis should not overclaim.

## 5. The extraction pipeline: gated-assist, not automatic

How a capability moves from workspace to library admits two poles:

- **Automatic:** point a tool at the workspace; it detects the instance-specifics, strips them, parameterizes, and emits a finished generic artifact. Button in, class out, no human.
- **Gated-assist:** the tool does the same detection and *drafting*, but instead of emitting a finished artifact it **proposes** — "generic shape I would extract: X; what I would parameterize out: voice → a voice param, ventures → a target-domain param; what I am unsure about: is this scoring heuristic instance-specific or generally useful?" — and a human ratifies or corrects the seam before promotion.

We argue for gated-assist on two distinct claims, which should not be conflated:

**(1) The extraction is not automatable today.** A naive fully-automatic extractor fails two ways: (a) it keeps something instance-specific believing it generic → **client content leaks into a class shipped to other clients** (the IP failure), or (b) it strips something that looked personal but *was* the reusable insight → the value is lost. This is well-supported: the same seam, faced live in Todd's `init` dogfood, is *not being mechanized* — the friction is being hand-crafted and logged. (Structurally, the system is beginning to parameterize the seam — `init`'s operator-profile overlay, `init --profile <name>`, is a real instance of "parameterize voice out to a voice param" — which shows the *categories* can be mechanized even where the *judgment* is not yet.)

**(2) Seam-confirmation should stay human — as a policy, not a theorem.** This is a deliberate design stance, not an impossibility proof: we choose to keep a human at the IP boundary *regardless of how good detection gets*, because the cost of a client-data leak is asymmetric and irreversible. A better future extractor plus a leak-check gate might technically suffice; we decline to remove the human there anyway.

**The invariant that reconciles "gated" with "matures toward automatic":** what automates is the **detection and drafting** — proposals sharpen as the tool sees the same instance-specific categories recur (voice, names, private data, domain terms), and human corrections approach zero. What stays is the human **ratification act** at the IP boundary. *Automaticity asymptotes at one-click-approve, never at zero-click.* Detection is a capability question (improves without limit); ratification is a policy checkpoint (stays by choice). The correct mental model is a refactoring assistant that says "extract this into a function, here are the parameters I would lift" and you approve — not one that silently rewrites the codebase.

## 6. The plug-in library and its permission model

The distribution-and-growth surface is an **open plug-in library**, seeded by a first contributor (Stu), with two intake sources: **permissioned extraction from client workspaces**, and, later, **open community contribution**.

`agent-classes` today **is** the open Bessemer library — a public (MIT) hand-curated agent-class library with a strict "no client specifics ever" cleanliness rule. What it is *not* yet is a contribution-intake surface: there is no extraction mechanism, no community-contribution path, no registry/discovery (all §10 open). So this paper proposes **growing the seed into the two-intake plug-in library**, which is the open-source-apps half of the Bessemer thesis made concrete (the interaction-surface design states it directly: "*The apps = the agent classes*").

**The permission boundary should become a standing engagement term** (proposed, not yet adopted in any live engagement — surfaced for ratification, not assumed): *generalizable patterns may be extracted, sanitized, into the open library; the client's content and data never leave.* Defaulting it removes friction from every future harvest and matches the sanitization discipline already proven on the `receipt-intake` extraction.

**Phase-2 caution (community contribution is a bigger jump than self-extraction).** Distributing a plug-in you did not author, extracted from a workspace you do not control, means **vouching for code/prompts of unknown provenance**. That requires an acceptance standard and trust/provenance signals — infrastructure that self-seeded extraction does not need. This is *why* community contribution is phase 2.

## 7. System connections (a known seam mechanized, not a new axis)

- **Place in the research stack.** The published layers are statics: *context as architecture* (what loads where), *the space-by-time economy* (why the bounded window forces the economy), *the agent-role topology* (the type system this paper's characters instantiate). This paper is an **economics layer over those statics** — what the structured workspaces *produce* and how it circulates. Its sibling dynamics question (why a structured context system compounds while unstructured memory decays) is a separate paper in preparation.
- **Sibling of icm-kit.** icm-kit distributes *structure* (`init` generates the skeleton, `audit` lints it). This distributes *capability* (skills/classes). Same tooling family, orthogonal axis: structure vs. behavior.
- **The mechanized OSS↔consulting seam.** Pull = *consulting-instance → agent-classes (OSS)*; push = *agent-classes → consulting-instances*. The bidirectional capability flow **is** the OSS↔consulting relationship rendered as a pipeline (OSS owns the class/contract; consulting runs the instances and harvests from them).
- **The recurring generic/instance seam.** The extraction judgment (§5) is the same seam as `init`'s decision-6 (*generic sanitized skeleton vs the personal AIOS as template* — decided 2026-06-22), the operator-profile overlay (neutral defaults vs a client's own style, `init --profile`), and framework-purity (instance-specifics never leak into a class). One discipline, applied to a new object. The `init` dogfood on Todd is the *live* site of this judgment — it is being worked, not settled.

## 8. Strategic implications (conjecture — falsifiable, not yet evidenced)

This section makes predictions the paper argues *for*; its second-order evidence is thin (the library is one shipped class deep; the Bookkeeper's instance #2 is pending; the one real cross-instance datum is the management character of §4 — two concurrent DevLead instances reusing one verb set — early, and not yet a domain class). Read it as the thesis's claimed consequence, conditional on the pipeline being built and reuse actually recurring.

**If** the pipeline runs and capabilities are reused across instances, **then** each engagement deposits into an appreciating asset (the library), and the next engagement starts further ahead — leverage rather than headcount, capacity deployed into a compounding product rather than staff added to scale linearly.

The subtler point concerns **where durability lives** — and here the intuitive answer ("own the pipeline") is wrong on the paper's own logic. If the library is open *and* the extraction tooling is open (both being part of the same OSS thesis), then neither the catalog nor the tool is a moat — both are copyable/forkable. What a forker cannot copy is: **(a) proprietary deal-flow / client-workspace access** (no forker has your clients), **(b) the seed-contributor / library-steward position** (network-effect lock-in), and **(c) accumulated tacit extraction judgment**. So the durable edge is *not* "own the pipeline" but **own the deal-flow that feeds it and the steward position** — and strategy should concede that the tooling itself confers little defensibility.

## 9. What would make "workspaces as R&D labs" real

The phrase is a poster today. The extraction pipeline of §5 is **proposed, not yet built** — so the claim is strictly conditional: *build the pipeline, and the R&D-lab framing becomes a description of a working system; until then it is an aspiration backed by two-and-a-half hand-done precedents.* This is the paper's central practical claim, stated as a conditional, not a result: the pipeline is the load-bearing thing to build, and the flywheel does not spin until it exists.

## 10. Open research questions

1. **Cluster-cohesion criterion.** The sharpest missing definition: *when does a set of skills cohere into a class* rather than remaining a bag of skills? (Candidate signals: shared state, a common port surface, a boundary that spans them, a name a user would give the whole.) This is the least-settled part of the taxonomy.
2. **How automatic can detection get, and where is the irreducible human checkpoint?** Which instance-specific categories are reliably auto-detectable (names, secrets, obvious PII) vs. permanently judgment-bound (is-this-insight-generic)?
3. **Trust and provenance for community contributions.** The acceptance standard, the leak-check gate, and the trust signals a phase-2 open library needs.
4. **The registry/discovery surface.** How capabilities are browsed, searched, versioned, and installed — the package-manager layer of the library.
5. **Skill/class granularity in distribution.** Does a shared skill install differently from a class (drop-in file vs. dependency + instance config)? What does the push mechanism look like at each tier?
6. **Measurement.** What makes an extraction "worth promoting" — a rule-of-three-style graduation signal, an acceptance-review gate, cross-instance usage?
7. **The vocabulary resolution.** Disambiguating the two senses of "skill" (prompt-capability vs. framework-method) as a precondition for applying the taxonomy.

---

*Provenance: developed in conversation between Stu and the consulting stream lead, 2026-07-06, out of the Todd engagement (Todd building "analysts" in his workspace surfaced the extraction question concretely); reviewed for rigor + grounding before hand-off (the §2 maturity split, the §8 moat correction, and the §5 detection-vs-ratification invariant are products of that review). Homed into the research stream by the OSS lead the same day: status upgraded against the live system (`sanitize` spec'd + slotted first; the engagement term ratified), the DevLead worked example and its cross-instance evidence added (§4), and the stack positioning stated (§7). Grounded throughout in the running Bessemer architecture — `agent-classes`, icm-kit's `init`/`sanitize` specs, the interaction-surface design, and the extractions of §2.*
