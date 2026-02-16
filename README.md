# Team 19 - Crypto Trading Strategy

## Team Members
- [Иван Силин] iasilin@edu.hse.ru
- [Евгения Золотухина] eozolotukhina@edu.hse.ru
- [Наталья Мурчич] nnmurchich@edu.hse.ru
- [Фидан Ахундова] frakhundova@edu.hse.ru


## 🧠 Strategy Overview

### Core Logic
Our strategy combines **mean‑reversion** with **trend confirmation** and **tight risk management**.  
We aim to capture short‑term bounces in an uptrend while strictly limiting losses.

1. **Entry Condition (Buy):**  
   - Mild uptrend: 7‑day MA > 20‑day MA  
   - RSI in dip zone (34–42) – not oversold but buying weakness within an uptrend  
   - Price not overextended: Bollinger Band position < 0.45  
   - Volatility between 2% and 4.5% – avoids both dead and wild markets  
   - No strong negative news (sentiment not `NEGATIVE` with score > 0.85)

2. **Exit Conditions (Sell):**  
   - Tight stop‑loss: –1.6% from entry price  
   - Take‑profit: +3.2% from entry price  
   - Momentum fade: RSI rises above 52  
   - Trend reversal: 7‑day MA drops below 20‑day MA  

### Performance Analysis

- Sharpe Ratio: 3.67

- Total Return: 0.94%

- Max Drawdown: -0.0%

### Strengths:

- Tight stop‑loss (1.6%) and take‑profit (3.2%) keep risk‑reward balanced.

- Multiple exit signals (stop, profit, RSI, trend) prevent large drawdowns.

- Volatility filter avoids trading during extremely quiet or turbulent periods.

### Limitations & Learnings:

- The strategy may miss strong trends because of the early profit‑taking.

- It relies on the presence of a mild uptrend, which can be absent in prolonged bear markets.

### Decision Flowchart (Mermaid)
```mermaid
graph TD
    Start[Market Data Input] --> CheckUptrend{MA7 > MA20?}
    CheckUptrend -->|No| SellOut[Hold / Sell if in position]
    CheckUptrend -->|Yes| CheckRSI{RSI 34–42?}
    CheckRSI -->|No| Hold[Hold]
    CheckRSI -->|Yes| CheckBB{BB Pos < 0.45?}
    CheckBB -->|No| Hold
    CheckBB -->|Yes| CheckVol{Volatility 2–4.5%?}
    CheckVol -->|No| Hold
    CheckVol -->|Yes| CheckNews{Not strong negative news?}
    CheckNews -->|No| Hold
    CheckNews -->|Yes| Buy[Enter Position]

    Buy --> Monitor[Holding]
    Monitor --> CheckStop{Price <= Entry * 0.984?}
    Monitor --> CheckTP{Price >= Entry * 1.032?}
    Monitor --> CheckRSIexit{RSI > 52?}
    Monitor --> CheckTrendExit{MA7 < MA20?}
    CheckStop -->|Yes| Sell[Exit Position]
    CheckTP -->|Yes| Sell
    CheckRSIexit -->|Yes| Sell
    CheckTrendExit -->|Yes| Sell

```


    