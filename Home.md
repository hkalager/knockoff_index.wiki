Welcome to the knockoff_index wiki!

# What?
This project aims to generate positive alpha by using an econometric tool –knockoff filter as in Barber and Candes (2015). The top 100 US stocks by market cap are considered as the candidates to construct active portfolios. The portfolios are based on analysis of the past 10 years performance and rebalanced annually. The performance of portfolios are measured by excess return (relative to effective funds rate) and are tracked over 1996-2020. 

# Why?
* This is a low-cost econometric-based approach to create a positive return in the stock market. 
* This strategy is reproducible for alternative stock markets. 
* The investment strategy can be linked to certain investment factors or goals. For instance, the same approach could be used to consider firms with the highest ESG scores. The latter creates active portfolios of green investments with extremely low cost. 

# How?
The knockoff filter develops a regression model by controlling for false discoveries. This project uses four alternative US indexes – DJIA, S&P 500, NASDAQ, and Russell 1000 – to pick an optimal subset of qualified stocks. It is up to the practitioner to define what defines as qualified stocks. For the moment the qualified pool of stocks is defined as 100 US stocks with the highest market capitalisation. The stocks picked by the knockoff filter are used to build optimised portfolios with minimum RMSE in forecasting the benchmark (DJ, NASDAQ, S&P 500, or Russell 1000).  

# Results
TBC
Photo 1 description
![knockoff portfolios backtested 1996 to 2020](https://github.com/hkalager/knockoff_index/blob/hkalager-images/knockoffs_1996_2020.PNG)
Photo 2 description
![reduced portfolio backtested vs benchmarks](https://github.com/hkalager/knockoff_index/blob/hkalager-images/red_knockoffs_1996_2020.PNG)


