## Pattern Assessment: "Use a service mesh only if needed" (`architecture/system-topology/evaluate-using-a-service-mesh`)

**Overall Assessment:** Needs Revision

I read the live file at [[evaluate-using-a-service-mesh.md](https://claude.ai/epitaxy/docs/architecture/system-topology/evaluate-using-a-service-mesh.md)](docs/architecture/system-topology/evaluate-using-a-service-mesh.md). Going through all 11 principles:

---

### 1. Fewer, Better, Broader Patterns — ✗ FAIL
The topic (when to adopt a service mesh) is coherent and legitimate, but the pattern as written is too thin to be "genuinely useful on its own." Total prose across Solution + Assumptions + Considerations is four sentences, with no Cost Impact and no References. It reads like a stub, not a chapter.

### 2. Patterns, Not Practices — ✓ PASS
Solution stays directional ("use a service mesh if your application lacks features... such as distributed tracing or traffic encryption") rather than prescribing a specific mesh implementation (Istio, Linkerd, etc.) or config syntax.

### 3. Honour the Submitter's Framing — ✓ PASS
The submission is framed as an architectural/infrastructure trade-off decision, and the content stays anchored there (sidecar pattern, CPU/network overhead, decoupling capabilities to the infra layer) rather than drifting into unrelated implementation detail.

### 4. Action on Resource Format — ✗ FAIL
**Evidence:** Title is "Use a service mesh only if needed." The qualifier "only if needed" is exactly the kind of vague conditional language the framework itself flags as a problem elsewhere (see Principle 8's bad-example language: "if needed," "when appropriate"). A clean Action-on-Resource title would be something like "Limit service mesh adoption to services that require it" or "Evaluate service mesh adoption for cross-cutting capabilities" — action and resource, no unqualified hedge baked into the title itself.

### 5. Complete Required Sections — ✗ FAIL
**Evidence:** Required sections are Description, Solution, SCI Impact, Cost Impact, Assumptions, Considerations, References. The file has Description, Solution, SCI Impact, Assumptions, Considerations — **Cost Impact is entirely absent**, and **References is entirely absent** (the SCI spec link is folded into the SCI Impact section, not a real References list).

### 6. Conciseness Matters — ✓ PASS (nominally)
The pattern doesn't ramble or pad with low-value edge cases. But note this "pass" is only because there's so little content — its brevity is really a symptom of the Principle 5 and 9 failures below, not disciplined editing.

### 7. Decision Confidence — ✗ FAIL
**Evidence:** "Use a service mesh if your application lacks features that can be added one by one, such as distributed tracing or traffic encryption." This gives no concrete threshold (how many services? how many cross-cutting concerns? what team size?). A practitioner reading this cannot confidently conclude "yes, this applies to me" or "no, it doesn't" — they're left needing to make the same judgment call the pattern was supposed to help them make.

### 8. Specific, Testable Assumptions — ✗ FAIL
**Evidence:** "The application does not have compliance requirements for using a service mesh." This is, verbatim in spirit, the exact **bad example** the framework itself cites for this principle ("The application does not have compliance requirements"). It's untestable — a reader can't check a concrete condition against their system.

### 9. Real Complications in Considerations — ✗ FAIL
**Evidence:** Full Considerations section: "Consider alternative methods outside of an service mesh to fulfill application requirements, for example custom DNS servers or a configuration that is injected into the application." This names two alternatives but skips the real friction practitioners hit: control-plane operational burden, team skill/on-call requirements, partial-adoption complexity (mesh doesn't cover all services cleanly), migration/rollback cost, vendor lock-in for managed mesh offerings. It doesn't help someone whose context doesn't perfectly match the pattern adapt.

### 10. Complete Trade-off Visibility — ✗ FAIL
**Evidence:** No Cost Impact section exists at all — this is a hard requirement per Principle 10, and service mesh adoption has significant, well-documented cost implications (control-plane infrastructure, sidecar resource overhead, licensing/support for managed offerings like Istio/App Mesh) that go entirely unaddressed. Additionally, the SCI Impact's `M` claim ("reducing CPU usage and network data reduces... embodied carbon emissions") is questionable as written — sidecar overhead is primarily a compute/energy (`E`) effect on existing infrastructure, not necessarily an embodied-hardware (`M`) effect, unless the mesh specifically drives additional physical hardware provisioning. This should be justified or removed.

### 11. No Significant Duplication — ✓ PASS
I checked the architecture catalogue (`docs/architecture/system-topology/`) for overlap — closest neighbours are `scale-logical-components-independently.md` and `efficient-hardware-ai-workloads.md`, neither of which covers sidecar/mesh overhead or cross-cutting infra capability trade-offs. No consolidation target found.

---

**Passes on:** Principles 2, 3, 6, 11
**Fails on:** Principles 1, 4, 5, 7, 8, 9, 10 (7 of 11)

**To publish, requires:**
1. **Add a Cost Impact section** — control-plane infrastructure cost, sidecar CPU/memory overhead cost per pod, licensing/support cost for managed mesh options, versus savings from not building/maintaining per-service tracing or encryption tooling.
2. **Add a References section** — move the SCI spec link there, add a source for the CPU/network overhead claim, and any CNCF/service-mesh landscape reference used.
3. **Rewrite Assumptions with testable conditions**, replacing "does not have compliance requirements" with something like: "Fewer than N services need to communicate cross-service," "No existing requirement for mutual TLS across service boundaries," or "Team lacks capacity to build per-service observability/encryption libraries."
4. **Expand Considerations with real complications**: control-plane operational overhead, on-call/skill requirements, partial-adoption complexity, migration cost, vendor lock-in for managed meshes.
5. **Sharpen the Solution section into concrete decision criteria** (e.g., service count thresholds, number of shared cross-cutting concerns) instead of the open-ended "if your application lacks features."
6. **Retitle** to remove the vague "only if needed" qualifier and satisfy Action-on-Resource format, e.g., "Limit service mesh adoption to services that require it."
7. **Fix the category field** — front matter says `category: cloud`, which isn't one of the 8 valid categories; given its location in `architecture/system-topology`, it should be `Architecture`.
8. **Re-justify or drop the `M` (embodied emissions) claim** in SCI Impact, since sidecar overhead reads primarily as an `E` (energy) effect, not an `M` effect, absent evidence of added physical hardware provisioning.

**Recommendation:**
**Revision** (not deletion or consolidation) — the underlying decision (service mesh adoption trade-off) is a legitimate, non-duplicated architectural pattern worth keeping in the catalogue. But in its current form it fails 7 of 11 core principles, including one assumption that is literally the framework's own textbook example of what *not* to write. It should not be published as-is; recommend routing back to the submitter or an SME for a substantive rewrite covering items 1–8 above before it re-enters the review queue.