# Decision Log

| Date | Decision | Options considered | Why |
| --- | --- | --- | --- |
| 2026-11-22 | Quantities computed in code; the LLM explains and flags | LLM does everything; code only; hybrid | LLMs are unreliable at arithmetic. Code is testable; the model adds value on judgement and explanation |
| 2026-11-22 | A human approves every order (no auto-submit) | Auto-submit under a threshold | Trust has to be earned with data first; revisit when the override rate stays under 10% |
| 2026-11-22 | Synthetic data only in the public repo | Anonymised real data | No privacy or compliance risk in a public portfolio |
| 2026-11-22 | Hold ~4 weeks of cover on fast movers (Option B) | A: ~2 weeks (less cash, more stockout risk); B: ~4 weeks (fewer stockouts) | A stockout on a best-seller can cost customer loyalty, which outweighs the cash tied up. Revisit for short-shelf-life SKUs and slow movers |
| 2026-12-28 | Hold ~2 weeks of cover on slow movers (total stock when ordering); fast movers stay at ~4 weeks | ~2 weeks (order 1); ~3 weeks (order 4); ~4 weeks, the current code (order 7) | Reduce inventory cost: it isn't worth tying up capital in slow-moving stock. Known cost: in a 12-week simulation, 2 weeks meant 12 small orders against 6 at 4 weeks, with a thinner buffer. Revisit if delivery minimums or stockouts bite |
| 2026-12-31 | A slow mover sells under 5 a week and holds 2 weeks of cover in total (more if the lead time needs it) | A: under 5 a week; B: under 10; C: under 20. Also raised: 3 weeks of cover instead of 2; sorting by revenue instead of units | Dan: "If it's a c product generally I'm okay with selling out and holding less because I want my capital in a and b products." Known cost (simulation, not real data): a product selling 4 a week runs out in 30% of weeks instead of 7%, and loses 17% of sales instead of 4%. Open concern (Dan): "These rules aren't flexible enough"; revenue, margin, complementary products and lead time should also count |
