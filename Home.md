Welcome to the knockoff_index wiki!

# What?
This project aims to generate positive alpha by using an econometric tool –knockoff filter as in [Barber and Candes (2015)](https://www.jstor.org/stable/43818570). The practitioner shall set a fundamental factor (say BPS, EPS, or net income) to select 50 US stocks as candidates to construct active portfolios. The portfolios are based on analysis of the past 10 years performance and rebalanced annually. The performance of portfolios are measured by excess return (relative to effective funds rate) and are tracked over 1996-2020. 

# Why?
* This strategy considers both fundamentals and market performance. 
* This is a low-cost strategy to create a positive return in the stock market. 
* This strategy is reproducible for non-US stock markets. If you have such data and are keen please get in touch. 
* The investment strategy can be linked to certain investment factors or goals. For instance, the same approach could be used to consider firms with the highest [ESG scores](https://www.spglobal.com/esg/solutions/data-intelligence-esg-scores). The latter creates active portfolios that generate strategies that do not sacrifice return for green investments. 

# How?
The knockoff filter develops a regression model by controlling for false discoveries. This project uses four alternative US indexes – DJIA, S&P 500, NASDAQ, and Russell 1000 – to pick an optimal subset of _qualified stocks_. It is up to the practitioner to define the qualified stocks. For the moment the pool for qualified stocks is formed as 50 US stocks with the highest net income. The stocks picked by the knockoff filter are used to build optimised portfolios with minimum portfolio variance. 
![Flowchart of analysis](https://github.com/hkalager/knockoff_index/blob/hkalager-images/knockoff_index.png)


# Deployment
See the codes and the accompanying read me file for a step-by-step guide to replicate the results. 

# Selected portfolios
Coming soon. The selected stocks and recommended weight on the portfolio will be released under folder "Portfolios". 

# Backtest results
Coming soon.


