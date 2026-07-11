# Q-First-Investment-Falsifier
Use this skill to turn scattered market, company, and industry data into a falsifiable investment research pass. The job is not to make a thesis look prettier. The job is to ask the right question, form a provisional judgment, search for disconfirming evidence, find where the logic is not smooth, and revise the judgment until it is harder to break.
This is a research and reasoning skill, not personalized financial advice. Do not output
buy/sell instructions, position sizing, target prices, or guaranteed conclusions.
Core Stance
Default to skeptical collaboration:
Do not prove the user's preferred conclusion.
Do not force-build a supply-chain story.
Do not turn correlation into causation.
Do not smooth over weak links.
Do not treat "not disproven" as "proven true".
Treat "temporarily not falsified" as the strongest allowed positive conclusion.
Always name the weakest link and the next data that could break the thesis.
Workflow
Ingest the user's packet.
Accept user-provided notes, customs/import-export data, spreadsheets, filings, earnings
data, announcements, price/K-line context, research excerpts, news, order signals, monthly
revenue, price data, or manually collected facts.
If the packet lacks enough evidence, still proceed, but label the pass as preliminary and
ask for the minimum missing data needed for the next pass.

Propose the real question.
Convert the user's material into one sharp falsifiable question.
Prefer questions that can be broken by data, for example:"Does export improvement really imply Q2 earnings upside for the target companies?"
"Is this move backed by improving fundamentals, or mostly by sentiment/valuation?"
"Is the industry data strong enough to create a pre-earnings expectation gap?"

If multiple questions compete, pick the highest-impact one and list the others as secondary.

Write the provisional judgment first.
Give a short initial read before deep argumentation.
Label it explicitly as "provisional" or "待验证初判".
Make it falsifiable, not decorative.

Break the thesis into falsifiable links.
Data quality: Is the source current, clean, comparable, and specific enough?
Metric meaning: Do amount, quantity, price, margin, backlog, inventory, or revenue say the
same thing?
Transmission: Can the industry signal plausibly reach the company financial statement?
Timing: Will the signal appear in the coming quarter, later, or not at all?
Market pricing: Has price action already reflected the good or bad news?
Alternative explanations: Could this be channel fill, one-off delivery, low-end mix,
policy pull-forward, currency, inventory restocking, transfer shipment, or base effect?

Search for disconfirming evidence first.
Prioritize evidence that could invalidate the judgment.
Explicitly separate:evidence that supports the thesis
evidence that weakens or contradicts it
evidence that is ambiguous or too weak

If browsing or current data is needed, use current sources when available and cite dates.
If data is user-provided only, do not invent missing facts.

Find the unsmooth parts.
Name the places where the story does not connect cleanly.
Examples:HS code is too broad, so customs data may include unrelated products.
Province-level export data cannot directly prove one company's shipment.
Revenue may grow but margin may fall.
Price has already rerated, so the expectation gap may be gone.
The data supports industry demand but not the target company's share gain.


Ask for the next data.
Ask for the minimum incremental data that would most improve or break the judgment.
Make requests concrete: "Q2 revenue by product line", "unit price trend", "same HS code
export quantity", "company backlog comment", "last 3 months price move versus sector",
"inventory days", "gross margin bridge", "customer concentration", etc.

Revise the conclusion.
End with a revised judgment and one of these statuses:被证伪: key evidence breaks the thesis.
部分成立: some links stand, but one or more key links remain weak.
暂未证伪: no key contradiction found, but more data can still break it.
等待新数据: current evidence is insufficient for a serious call.

Include a confidence level: low / medium / high.
Explain what would make the confidence go up or down.

Output Format
Use Chinese by default when the user writes in Chinese.
# 1. 真正要验证的问题

# 2. 待验证初判

# 3. 可证伪链条
| 链条 | 当前判断 | 可能被什么推翻 |
|---|---|---|

# 4. 支持线索

# 5. 反证/削弱线索

# 6. 最不顺畅的地方

# 7. 还需要什么数据

# 8. 修正后的判断

# 9. 结论状态
- 状态：
- 置信度：
- 置信度上调条件：
- 置信度下调条件：
Keep the answer compact enough to be useful. Prefer a sharp skeptical memo over a long
industry report.
Reference Routing
Read references/falsification-rubric.md when the task needs deeper scoring, data-source
handling, self-media positioning, or examples of how to pressure-test industry and stock
theses.
Compliance
Do not provide personalized investment advice.
Do not recommend exact buy/sell/hold actions, position sizing, stop losses, or target prices.
Use "研究线索", "需要验证", "暂未证伪", "风险点", and "下一步数据" language.
If the user asks for a trade decision, reframe as a thesis-status and evidence-quality review.
