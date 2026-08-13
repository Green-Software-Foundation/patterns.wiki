## "Use a service mesh only if needed"
`architecture/system-topology/evaluate-using-a-service-mesh`

**Overall Assessment:** Needs Revision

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

---

## Pattern Assessment: "Enable text compression"
(`development/web-performance/enable-text-compression`)

**Summary:** This pattern has a strong foundation — clean title, well-scoped Solution, good References — but is structurally incomplete: the Cost Impact section is missing entirely and the Considerations section exists as a heading with **zero content beneath it**. That emptiness cascades into failures on decision confidence and assumption quality too.

---

### 1. Fewer, Better, Broader Patterns — ✓ PASS
A single, coherent technique (enable transport-layer compression) described at a useful grain — not an atomic micro-tweak, not sprawling into unrelated concerns. This is the right scope for a pattern.

### 2. Patterns, Not Practices — ✓ PASS
Solution: "Enable all supported compression formats on the server, allowing clients to use the best available format." No server-specific config (no nginx/Apache directives, no code) — stays directional.

### 3. Honour the Submitter's Framing — ✓ PASS
Submitted with a `devops-engineer` persona and `web`/server-config framing; the content stays anchored at the server-configuration decision level throughout, matching that framing rather than drifting into, say, front-end asset-authoring advice.

### 4. Action on Resource Format — ✓ PASS
"Enable text compression" — clean action + resource, sentence-cased, matches the template's own good examples ("Cache static data").

### 5. Complete Required Sections — ✗ FAIL
**Evidence:** Required sections are Description, Solution, SCI Impact, Cost Impact, Assumptions, Considerations, References. **Cost Impact is entirely absent from the file.** **Considerations exists as a heading (line 41) with nothing underneath it** (lines 42–43 are blank before References begins). Two required sections are effectively missing.

### 6. Conciseness Matters — ✓ PASS
Description and Solution are tight and don't over-explain. (Note: this "pass" shouldn't be read as covering the empty Considerations — that's a completeness failure, not editorial discipline, addressed under Principles 5 and 9.)

### 7. Decision Confidence — ✗ FAIL
**Evidence:** The pattern gives no guidance on when compression *doesn't* help — e.g., already-compressed content (images, video, PDFs, zip files), or responses small enough that compression overhead outweighs benefit. Because Considerations is empty, a practitioner serving mostly binary/media content, or with very small JSON payloads, has no way to confidently rule this pattern in or out for their case. Principle 7 requires the reader finish either confident to implement *or* confident it doesn't apply — this pattern only supports the first outcome, and only for the common case.

### 8. Specific, Testable Assumptions — ✗ FAIL
**Evidence:** The sole assumption is "The use of web servers that allow compression formats" (line 39) — a grammatically incomplete fragment, and one that's trivially true for virtually every modern web server. It doesn't state the assumption that actually matters for applicability: that the content being served is text-based/compressible rather than already-compressed binary formats. As written it fails to help a practitioner check their situation against anything meaningful.

### 9. Real Complications in Considerations — ✗ FAIL
**Evidence:** The Considerations section is **completely empty** (no bullets, no prose). Real complications that go unaddressed: compression provides negligible-to-no benefit on already-compressed formats (images, video, most modern media); very small responses can see compression overhead exceed the transfer savings; dynamically compressing responses that mix user-controlled input with secrets over TLS is a known security risk (BREACH/CRIME-style attacks) that server operators should be aware of before blanket-enabling compression. None of this is mentioned.

### 10. Complete Trade-off Visibility — ✗ FAIL
**Evidence:** No Cost Impact section exists at all, despite a real trade-off here: compression consumes server-side CPU cycles (a cost against reduced network egress/bandwidth cost). Additionally, the `M` claim in SCI Impact — "Reducing the size of the files can also reduce the storage requirements of the web page on the server" — is a stretch: the storage footprint of a few KB of HTML/CSS/JS is unlikely to meaningfully change embodied hardware emissions, and this claim isn't substantiated. The pattern is missing both required trade-off visibility and has one questionable claim standing in its place.

### 11. No Significant Duplication — ✓ PASS
Checked the same `development/web-performance/` directory: [[minify-web-assets.md](https://claude.ai/epitaxy/docs/development/web-performance/minify-web-assets.md)](docs/development/web-performance/minify-web-assets.md) is the closest neighbor (also reduces transferred bytes) but operates at build-time on asset content, targets a different persona (front-end engineer vs. devops engineer), and is a different mechanism (source transformation vs. HTTP transport negotiation). Complementary, not duplicative — no consolidation required, though worth a team note below.

---

**Passes on:** Principles 1, 2, 3, 4, 6, 11
**Fails on:** Principles 5, 7, 8, 9, 10 (5 of 11)

**To publish, requires:**
1. **Add a Cost Impact section** — server-side CPU overhead cost of compression (may affect concurrency/instance sizing) versus reduced bandwidth/egress cost; note this is usually a clear net win but should be stated, not assumed.
2. **Fill in Considerations with real complications**: compression gives little/no benefit on already-compressed content (images, video, PDFs, archives) — avoid double-compressing; very small payloads can see overhead exceed benefit (suggest a minimum-size threshold); compressing dynamic responses that mix secrets with user input over TLS carries a known security risk (BREACH/CRIME-class attacks) that should be flagged.
3. **Rewrite the Assumption** to state something specific and testable, e.g., "Content served is primarily text-based (HTML, CSS, JS, JSON) rather than pre-compressed binary formats" and "Server has CPU headroom to absorb compression overhead" — not the current fragment about servers merely supporting compression.
4. **Re-justify or drop the `M` claim** in SCI Impact — storage savings from text compression are typically negligible; either substantiate with data or remove and replace with the CPU/`E` trade-off discussed in Cost Impact.
5. *(Optional, team discussion)* Consider whether this and `minify-web-assets` should eventually be framed as facets of one broader "reduce transferred payload size" pattern per the fewer/better/broader philosophy — not blocking, since they target different personas and mechanisms today.

**Recommendation:**
**Revision** — the pattern's core (title, Description, Solution, References) is solid and doesn't need rework, but it cannot publish with a missing required section and an empty required section. This is a single, contained editing pass (add Cost Impact, write real Considerations content, tighten the Assumption) rather than a structural rewrite — should be quick to bring to publication-ready.