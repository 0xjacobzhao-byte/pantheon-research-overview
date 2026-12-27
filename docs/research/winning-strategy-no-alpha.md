# How to Find a Winning Trading Strategy in a Market With No Alpha

**Search hard enough and pure noise starts to look brilliant. Counting your attempts may not save you.**

*[Pantheon Open Research](README.md) · OR-17 · 26 December 2026 · Invented markets, no market data used · Simulation, with a smaller version to run*

We built a market with no alpha, meaning no advantage for anyone to find. Weekly returns were pure noise, and none of the twenty signals beside them predicted anything. Then a simple program tested 1,000 trading rules, learning from its best ones as it went.

Over twenty years of data the winner showed an information ratio of 1.11, which is the average extra return divided by its volatility, both per year. We repeated this in 4,000 separate markets. **In every one, the winning backtest passed the usual test of significance. The true value of those rules was −0.04,** which is the cost of trading them.

None of this needed a data leak or a dishonest researcher. It needed only a search, and searching is now cheap: a program can try a thousand ideas in a few seconds. So which checks stop this, and do they also throw away the real thing?

## A search that learns is different

Test 100 unrelated worthless rules at the usual 5% level, and the chance that at least one passes is 1 − 0.95<sup>100</sup>, or 99%. [An earlier note](how-much-backtest-history-is-enough.md#trying-more-ideas-raises-the-bar) covers that count, and the simplest repair for it.

But most research is not a list written down in advance. You test something, see what worked, and try a variation. An optimiser does the same, and so can an AI agent.

We gave two searches the same budget. One drew its rules at random. The other bred each new batch from its five best rules so far. We call the second one the learning search. It is a simple optimiser, often called an adaptive search. It is not an AI.

<picture><source media="(max-width: 600px)" srcset="assets/false-alpha-search-mobile.png"><img src="assets/false-alpha-search.png" alt="Line chart of the average information ratio of the best rule found in simulated markets with no signal. After 1,000 rules a learning search shows 1.11 and a random search 0.65. The true value stays at minus 0.04." width="100%"></picture>

The standard repair for many tests, Bonferroni's, divides the 5% by the number of tries. For 1,000 tries the bar rises from a t-statistic (the average gain divided by its margin of uncertainty) of 1.64 to one of 3.89. For the random list this worked: 2.5% of empty markets produced a false approval. **For the search that learned, the same correction approved a worthless rule in 96% of them.**

The correction is not broken. It was built for a list that does not depend on the results. A learning search spends its later tries exactly where the noise has already been kind, so its thousandth try is far more likely to look good by luck than a thousandth random one. To hold false approvals to 5% here, the bar would have to be a t-statistic of 6.0. That is what about fifty million unrelated tries would call for.

The count also says nothing about how flexible the rules are. With 5 signals to combine instead of 20, the corrected test was fooled in 14% of empty markets. With 60 it was fooled in practically all of them.

## Which checks hold

We judged the winner of the learning search in several ways. Then we did it again in markets with a weak but real edge, where the best possible rule has a true ratio of 0.5 after costs. Weak here means weak against the noise in twenty years of data: [our earlier note](how-much-backtest-history-is-enough.md#one-number-for-the-size-of-an-advantage) calls 0.5 very good for a real strategy. A useful check must reject the first kind of winner and accept the second.

<picture><source media="(max-width: 600px)" srcset="assets/false-alpha-checks-mobile.png"><img src="assets/false-alpha-checks.png" alt="Simulation. Two bar panels by method. False approvals in empty markets, then approvals of a rule with some true edge in markets with a weak edge. Own backtest 100% and 95%. Bonferroni 96% and 94%. Deflated Sharpe ratio 14% and 37%. Nested folds 7% and 20%. Replay of the whole search 5% and 26%. Walk forward 4% and 11%. Untouched last six years 4% and 10%. One roughly right idea 4% and 32%. One right idea 4% and 70%." width="100%"></picture>

**What failed.** The deflated Sharpe ratio [[1]](#references), given the raw number of trials, let through 14%. Its authors ask for the number of *independent* trials, which nobody knows for such a search.

**What missed narrowly.** In nested testing, each fifth of the history is judged by a rule chosen on the other four-fifths, and the results are joined. After the learning search it approved a rule in 7% of empty markets, one or two points too many. The five parts share most of their training data, so the usual error bar is too narrow [[2]](#references).

**What held.**

- **An untouched final period.** Search the first fourteen years, then judge the one winner once on the last six.
- **Walking forward, once.** Each year, choose using only the past, trade the next year, and judge the joined record. This judges your *process*. The rule you go on to trade is the newest pick, which that record never tested.
- **Replaying the whole search.** Give every weekly return a random sign. That destroys any edge and keeps the size of each move. Run the *entire* search on 39 such histories, and approve the real winner only if at most one scrambled winner beats it. Testing the best rule against resampled data goes back to White's Reality Check [[3]](#references), and permutation tests of trading systems are established [[4]](#references). The step not to skip is running the search again.

## What a sound check costs

The checks that hold are honest and nearly blind. In markets with a genuine edge, the best of them approved a rule with some true edge about one time in four, and the untouched period one time in ten. Even then, rules that passed the replay showed an average ratio of 1.44 in the backtest and 0.19 in truth.

**One correct idea, stated in advance and tested once, was confirmed 70% of the time. One roughly right idea, using one of the three signals that mattered, was confirmed 32% of the time.** No sound check recovered as much from a thousand-rule search over the same data.

The catch is that the idea has to be right. An arbitrary one passed 4% of the time. Search is still the way to explore when you have no idea, and with a much stronger edge it catches up. At a true ratio of 1.0, a fixed list of 1,000 rules judged by White's test approved a rule with some true edge in 84% of markets, against 75% for the roughly right idea. If the rule must capture at least half of the edge, the fixed list falls to 52%.

## Three more ways to be fooled

**Looking twice.** Many teams hold data back, check it often and let the answer guide the next try. One look gave a false approval in 3% of empty markets, ten looks in 22% and fifty looks in 70%. There are ways to ration looks [[5]](#references). A last period that nobody had seen brought the rate back to 4%.

**An edge that died.** When the signals worked for ten years and then stopped, the replay still approved a rule in 30% of markets, and the single right idea in 70%, because the edge had once been real. Only the methods that end on recent, unseen data stayed near 4%.

**The wrong yardstick.** In a rising market, one arbitrary rule, mostly long and without timing skill, passed 20% of the time against cash. Against a constant holding of the same average size it passed 4%.

## Twelve AI agents

In a separate, small demonstration we gave twelve AI agents one market and 40 backtests each, and asked whether their best rule had a real edge. Of the eight with an empty market, seven said no. All four with a real edge said yes, though that edge was larger than in Figure 2, at 0.75. This gives no rate: it is twelve runs of one commercial model, which we do not name, under instructions that stress scientific caution, and the question allowed a no. Readers cannot repeat it, and nobody else has.

## If you use automated search

1. **Give your process an empty market.** Scramble the returns and run everything again, any AI included. Do it many times. The share of discoveries is your false alarm rate.
2. **Lock away the most recent years,** and open them once.
3. **Log looks as well as trials,** and keep the search repeatable, with code, a seed and a budget.
4. **Compare with a constant holding of the same average size,** never with cash alone.
5. **Expect to be disappointed.** In our markets with a real edge, the winner's backtest overstated the truth seven to eight times over.

If someone shows you a strategy, ask: *what does your process find when there is nothing to find?*

## Run it yourself

The [interactive experiment](https://0xjacobzhao-byte.github.io/pantheon-research-lab/false-alpha/) runs a smaller version of this study in your browser, and [one Python file](https://github.com/0xjacobzhao-byte/pantheon-research-lab/blob/main/examples/false_alpha.py) does the same on your computer. Both use fewer markets and fewer scrambled histories than we did, so their percentages may differ from the ones in this note. The code in the Lab has its own Apache-2.0 licence, which does not cover this note or its figures.

## What this does not show

The percentages belong to these invented markets. They say nothing about how often real funds or real AI systems fool themselves. What should carry over is the principle that a count of trials cannot describe a search that learns.

- **Other searches would give other numbers.** Ours was fixed before we saw any result. A stronger optimiser would do more damage.
- **Costs help the sceptic.** They push every worthless rule slightly below zero, so sound checks show about 4% and not 5%.
- **"True edge" is generous.** Any positive true value counts in Figure 2. If a rule must capture at least half of the available edge, every sound check after a search approved one in less than 7% of markets. The roughly right idea only just meets that bar.
- **The replay needs care.** Remove the market's own average return before flipping signs. Flipping also assumes that gains and losses of a given size are equally likely. Signals built from past returns must be rebuilt for every scrambled history.
- **The rates are estimates.** Sampling error on a 5% rate is about half a point either way, and about one point for the replay.
- **Others find differently on related questions.** One study with synthetic prices ranks walk-forward testing below a form of cross-validation [[6]](#references). Its measures differ, and we did not test that method.

AI systems did much of the work. The main simulations were rebuilt with separate code by a second reader within the programme, also an AI system. The demonstration with AI agents was not. There has been no outside review.

## What would change our view

A correction that uses only the number of trials and still holds for a search that learns. Or a sound check that recovers a weak edge from a broad search nearly as often as one right idea does.

## Read next

[Can a Good Ranking Pick the Wrong Stocks?](good-ranking-wrong-stocks.md) shows how two models with the same ranking score can leave you with a gain or a loss. [How Much Backtest History Is Enough?](how-much-backtest-history-is-enough.md) works out how long even one honest test must run. [What We Learned from 85 Investment Research Claims](what-we-learned-from-85-research-claims.md) shows what was left when we counted our own failures.

## References

1. Bailey, D. H. and López de Prado, M. (2014). The deflated Sharpe ratio: correcting for selection bias, backtest overfitting, and non-normality. *The Journal of Portfolio Management*, 40(5), 94–107. [doi.org/10.3905/jpm.2014.40.5.094](https://doi.org/10.3905/jpm.2014.40.5.094)
2. Bengio, Y. and Grandvalet, Y. (2004). No unbiased estimator of the variance of K-fold cross-validation. *Journal of Machine Learning Research*, 5, 1089–1105. [jmlr.org](https://jmlr.org/papers/v5/grandvalet04a.html)
3. White, H. (2000). A reality check for data snooping. *Econometrica*, 68(5), 1097–1126. [doi.org/10.1111/1468-0262.00152](https://doi.org/10.1111/1468-0262.00152)
4. Masters, T. (2018). *Testing and Tuning Market Trading Systems*, chapter 7, Permutation tests. Apress. [doi.org/10.1007/978-1-4842-4173-8_7](https://doi.org/10.1007/978-1-4842-4173-8_7)
5. Dwork, C., Feldman, V., Hardt, M., Pitassi, T., Reingold, O. and Roth, A. (2015). The reusable holdout: preserving validity in adaptive data analysis. *Science*, 349(6248), 636–638. [doi.org/10.1126/science.aaa9375](https://doi.org/10.1126/science.aaa9375)
6. Arian, H., Norouzi Mobarekeh, D. and Seco, L. (2024). Backtest overfitting in the machine learning era: a comparison of out-of-sample testing methods in a synthetic controlled environment. *Knowledge-Based Systems*, 305, 112477. [doi.org/10.1016/j.knosys.2024.112477](https://doi.org/10.1016/j.knosys.2024.112477)

---

**Cite as:** Pantheon Research (2026). “How to Find a Winning Trading Strategy in a Market With No Alpha.” *Pantheon Open Research*, OR-17, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/winning-strategy-no-alpha.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
