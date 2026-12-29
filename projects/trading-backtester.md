# Trading strategy backtester

Python, private code. My first version overstated profit because it missed some stop losses. After the fix I tested 360 settings on two years of gold prices, and none gave reliable evidence of beating simply holding gold. Paper trading only.

## Results

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/backtester-results-dark.png">
  <img alt="Results of all 360 settings: most lost money and only 2 did better than holding gold" src="../images/backtester-results-light.png">
</picture>

## Workflow

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/backtester-workflow-dark.png">
  <img alt="How each trade and each test runs" src="../images/backtester-workflow-light.png">
</picture>

## Code

![The main loop of the backtest engine](../images/backtester-code.png)

## Checks

![Output of the check script: 17 of 17 checks passed](../images/backtester-program.png)

[Back to my profile](https://github.com/BananaSpaGetti)
