# Researching code frameworks for a technical WeChat/公众号 topic

Use this when a user shares a 微信文章 or similar post and asks for related runnable code frameworks and papers.

## Workflow

1. **Fetch first**
   - Use the fetch skill/script to extract the article text.
   - Identify the actual technical topic in one sentence; many posts are architecture essays rather than papers.

2. **Decompose the topic into implementation layers**
   - For quant/trading posts, separate: data/factors, models, backtest, optimization, execution, live trading.
   - Map each layer to frameworks rather than searching only the article title.

3. **Search code and papers in parallel when possible**
   - Code: GitHub search by layer keywords and known framework names.
   - Papers: arXiv/Semantic Scholar by the same layer keywords.
   - If arXiv rate limits or times out, use Semantic Scholar or direct known paper URLs as fallback; do not conclude papers are unavailable from one failed arXiv query.

4. **Answer with an actionable shortlist**
   - Prefer a compact table: direction, project/paper, fit, link.
   - Distinguish “research framework”, “backtest framework”, “execution/live trading”, “microstructure/order-book model”, and “optimizer”.
   - End with a minimal build path if the user wants to implement it.

## Example mapping: multi-period/multi-frequency quant signal framework

Article topic: daily stock selection + hourly timing + minute-level execution + unified optimizer.

Runnable frameworks:
- Microsoft Qlib: AI quant platform; factors, ML models, backtest, portfolio optimization, execution; includes high-frequency/nested decision execution examples.
- vn.py / VeighNa: China-market practical trading framework; `vnpy.alpha` has dataset/model/strategy/lab workflow with LightGBM/MLP-style research.
- RQAlpha: A-share/multi-asset event-driven backtest and simulation; useful for strategy execution/backtesting.
- cvxportfolio: portfolio optimization/backtesting with transaction costs and risk constraints.
- vectorbt/backtrader: quick multi-timeframe strategy experimentation.
- DeepLOB implementations: order-book / microstructure prediction examples.

Representative papers:
- Qlib: An AI-oriented Quantitative Investment Platform — https://arxiv.org/abs/2009.11189
- DeepLOB: Deep Convolutional Neural Networks for Limit Order Books — https://arxiv.org/abs/1808.03668
- Multi-Period Trading via Convex Optimization — Boyd/CVX portfolio optimization lineage; code via cvxportfolio.
- Stock Price Prediction via Discovering Multi-Frequency Trading Patterns — relevant to multi-frequency stock prediction.
- R&D-Agent-Quant — https://arxiv.org/abs/2505.15155 for automated factor/model optimization in Qlib/RD-Agent ecosystem.

## Response caveats

- Do not oversell a generic framework as a complete drop-in implementation of the article. Say which part it covers.
- For A股 live trading, note data/vendor and T+1 constraints separately from model architecture.
- For runnable claims, prefer projects with install docs, examples, and active repositories.
