# Universal 20-Point Pre-Build CX Anxiety Checklist

**Navigation:** [SKILL.md](../SKILL.md) · [Brainstorm Protocol](brainstorm-protocol.md) · [Industry Blueprints](industry-blueprints.md) · [5-Layer Framework](../../../framework/cx-to-ui-framework.md)

Run this audit before designing or implementing any high-trust workflow (SaaS, Fintech, E-commerce, Logistics, Healthcare, Hospitality, Transit, F&B, or Events). Every point must resolve to either a concrete UI state/handoff rule or an explicit `N/A` rationale (for example, marking physical clearance items `N/A` for pure-digital flows after verifying zero physical impact).

---

## 1. Expectation & Irreversibility (Points 1–4)

1. **Moment of Regret identified:** Have you named the exact post-action realization (`"If I had seen X before clicking Confirm..."`) that drives hesitation or regret?
2. **Reversibility & lock window explicit:** Does the screen state clearly before commitment whether the action is instant-undo, grace-window reversible, fee-penalized, or permanently locked?
3. **Real outcomes over abstract codes:** Have opaque labels (`Table 14`, `Pro Tier`, `Size L`, `Seat 23B`, `Standard Delivery`) been replaced with concrete physical, financial, or functional attributes?
4. **Tier proportional to risk (`0–8` score):** Is the UI architecture scoped honestly to risk — avoiding bloated 3D stages on commodity tasks while refusing flat dropdowns on irreversible high-variance choices?

---

## 2. Spatial & Physical Fit (Points 5–8)

*(Apply whenever choices involve seats, rooms, hardware, packaging, doorways, apparel, transit, or physical clinics; mark explicit `N/A` with rationale for pure-digital workflows.)*

5. **True dimensional geometry:** Does the data model track real physical units (`lengthCm`, `depthCm`, door/corridor width, chest/inseam `cm`, seat pitch, turning radius) rather than integer headcounts or `S/M/L` buckets alone?
6. **Extreme-body & mobility coverage:** Can tall/broad users (`192 cm / 118 kg`), petite users, or wheelchair/mobility-aid users (`86 cm` width, `66 cm` legroom, `150 cm` turning circle, step-free paths) test real physical clearance before booking or ordering?
7. **Wayfinding, direction & exposure:** Are entry vectors (`ENTRANCE`, `DROP-OFF CURB`, `HOST`, `WC`), live travel orientation (`forward vs. reverse`, `Sea vs. Mountain`), or room/doorway bottlenecks immediately legible?
8. **Multi-item & group compatibility:** Can groups or multi-part configurations test adjacent merges (`M1 + M2`), companion seats, stairwell pass-through, or technical port/clearance compatibility without breaking paths?

---

## 3. Temporal & Sensory Honesty (Points 9–12)

9. **Calibrated time intervals (`min–median–p90`):** Are single optimistic timestamps (`"15 min"`, `"2 days"`) replaced with honest confidence bands (`min–median–p90`) and explicit bank/courier/clinic cutoff rules?
10. **Time-coupled environment proof:** Does preview evidence adapt to the actual booked hour or operating window (`08:30` morning glare vs. `21:00` night reflection, `10:30` peak clinic crowding, Friday evening settlement slip)?
11. **Sensory & privacy load transparency:** Does the interface disclose true directional POV (never showing skyline photos for inward rooms), ambient noise (`50 dB` vs. `68 dB`), lighting load, glare, or open vs. private wait exposure?
12. **Pre-arrival & upstream milestone clarity:** Are mandatory prerequisites (`fasting`, `photo ID`, `freight elevator booking`, `signature at curb`, `corridor step count`) surfaced early enough to prepare before departure?

---

## 4. Financial, Cognitive Risk & 1-Tap Recovery (Points 13–16)

13. **Total-cost & net-consequence truth table:** Are all fees, FX markups, intermediary deductions, taxes, cancellation penalties, and guaranteed net payout/cost itemized directly alongside the final CTA?
14. **Dry-run blast-radius diff:** Before saving destructive edits, role changes, or plan downgrades, does the UI compute exact affected entities (`users losing access`, `paused webhooks`, `archived storage`, `unseated guests`)?
15. **Silent-when-clean warning discipline:** Are status pills hidden when every check passes comfortably — never cluttering clean states with green `"Comfortable"`, `"All Good"`, or `"Safe"` filler badges?
16. **Deterministic 1-tap recovery:** Does every triggered warning (`Booth clash`, `Reverse seat`, `Weekend cutoff`, `Admin lockout`, `Hallway turn fail`) pair with a working 1-click fix (`Move to open ends`, `Switch forward`, `Assign backup admin`, `2-piece variant`) or explicit grace-period undo?

---

## 5. Post-Action Operational / Fulfillment Handoff (Points 17–20)

17. **Structured handoff brief emitted:** Does confirmation serialize all verified dimensions, merges, financial terms, RBAC diffs, or delivery rules into a structured Operations / Fulfillment / Audit Brief rather than dropping context into free-text notes?
18. **Edge exceptions itemized cleanly:** Are wheelchair bays, wide-clearance chairs, caregiver seats, white-glove stair warnings, or delayed-settlement holds explicitly flagged for frontline staff or downstream APIs?
19. **Mirror alignment between customer & ops:** Does the customer's confirmation receipt preserve the exact sensory zone, time band, net amount, rollback window, or physical orientation promised prior to submit?
20. **Single-glance verification & visual proof:** Can both buyer and operator audit the full commitment on one screen, and has the built UI passed rendered desktop (`1440`/`1280 px`) and mobile (`390`/`375 px`) visual proof checks with zero console errors or horizontal overflow?
