# Build Log

Honest weekly notes: what shipped, what I learned, what broke.

## 2026-11-22: Week 0, kickoff
- Created the repo, PRD, eval scaffold and synthetic sample data.
- Decision: compute quantities in code, and use the LLM only for reasons and exceptions (see the decision log).
- Learned: starting with evals forces you to define "good" before building.
- Eval pass rate: not yet measured (no agent yet).
- Next: v0 velocity and days-of-cover calculator, then the first eval run.

## 2026-11-22: v0 core calculator + first eval run
- Built `src/reorder.py`: velocity, days of cover, reorder point, quantity. Handles promo spikes (plans on the median, not the spike), stockouts (ignores zero weeks caused by empty shelves) and missing data (refuses to guess).
- Built `evals/run_evals.py`, which runs the golden set and prints a pass rate.
- **First eval run: 4/5 (80%).**
- **First real failure (E001):** for a steady seller (~40/week, 20 on hand, 7-day lead time) v0 orders 141 units; the eval expects 50-90. Cause: v0 targets ~4 weeks of stock (lead time + 1 week safety + 2 weeks). For cannabis flower (short shelf life, cash tied up) that's probably too much.
- This is a **product decision, not a bug**. Options: (A) target less cover, which saves cash but raises stockout risk; (B) keep 4 weeks and change the eval. Decision pending (Dan).
- Learned: writing the eval first exposed a hidden policy choice (how much stock to hold) that would otherwise have been buried in code.

## 2026-11-22: Decision on E001, and eval rerun
- Decision (Dan): **Option B**. Keep ~4 weeks of cover on steady fast movers. Running out of a best-seller risks customer loyalty.
- Updated eval E001 to encode the policy (120-160 units) and recorded the reason in the scenario and the decision log. This is a deliberate policy change, not a loosened test to make the score look better.
- **Eval pass rate: 5/5 (100%)**, up from 4/5.
- Open risk: the same 4-week policy may over-order slow movers or short-shelf-life products. Next eval to add: a slow mover near its reorder point, and a short-shelf-life SKU.

## 2026-12-28: Lab 1, a failing eval for slow movers
- Added eval E006: a slow mover (about 3 a week, 5 on hand, 7-day lead time).
- Decision (Dan): hold ~2 weeks of cover on slow sellers, so order 1. Reason: reduce inventory costs; it isn't worth tying up capital in slow-moving stock.
- **Eval pass rate: 5/6 (83%)**, down from 5/5. This drop is on purpose: the code orders 7 because it uses the fast-mover policy (~4 weeks) for every product.
- Tested before deciding: 2, 3 and 4 weeks of cover order 1, 4 and 7 units.
- Trade-off found: over 12 simulated weeks at steady demand, the 2-week rule places 12 orders against 6 at 4 weeks.
- Learned: one global setting can't serve both. Dropping every product to 2 weeks would cut the best-seller order in E001 from 141 to 60 and break that policy.
- Next (Lab 2): give slow movers their own cover target without changing fast movers.
- Done from a phone: Dan made the call by chat; Claude ran the tests and wrote the change.

## 2026-12-31: Lab 2, a separate policy for slow movers
- What changed: products selling under 5 a week now hold 2 weeks of cover in total (or enough to last through a long lead time, if that is more). Everything else stays at ~4 weeks with a 7-day lead time. The order reason now says "slow mover" or "fast mover". Added evals E007 (4 a week, slow) and E008 (5 a week, fast) to pin the line.
- Decision (Dan), in his words: "If it's a c product generally I'm okay with selling out and holding less because I want my capital in a and b products."
- **Eval pass rate: 8/8 (100%)**, up from 6/8 (75%) for the old code on the same 8 tests. The old code failed E006 and E007. On the original 6 tests: 5/6 before, 6/6 after.
- Trade-off (simulation, not real data): a product selling 4 a week goes from 7.6 to 3.0 units on the shelf, runs out in 30% of weeks instead of 7%, and loses 17% of sales instead of 4%.
- Sample data: no order changes. Its only product under 5 a week (EDB-014) already has plenty of stock.
- What broke: nothing that passed before now fails.
- Learned: different product segments need different policies. A higher cutoff puts more products on thin stock, so it raises stockouts; Dan first leaned towards under 20 a week, then chose under 5 once that was clear.
- Open concern (Dan): "These rules aren't flexible enough." Revenue, margin, complementary products and lead time should also drive the decision; "the tradeoffs are ultimately about driving profitability." The sample data has no selling prices or margins yet.
- How Dan would check the rule: "Looking at stock outs and lost sales of both this product and my best seller. If I'm missing sales for both I'm under ordering and leaving money on the table."
- Done from a phone: Dan made the call by chat; Claude ran the tests and wrote the change.
