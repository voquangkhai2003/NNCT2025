# 📈 Global Conflicts & Financial Markets: The Impact of Israel–Iran Conflict on the Vietnamese Stock Market

> **UEH Young Researcher Award 2025 — Third Prize** 🏆  
> An academic event study research project examining how the Iran–Israel conflict of October 2024 affected investor behavior and stock returns across 413 companies listed on the Ho Chi Minh City Stock Exchange (HOSE), with sector-level analysis across 11 industries.

---

## 📌 Project Overview

This research applies the **Event Study methodology** (Fama et al., 1969) to measure abnormal stock returns in the Vietnamese market following Iran's missile attack on Israel on October 1, 2024 — a geopolitical shock that sent ripples through global financial markets.

The study is among the **first to examine the Vietnamese market's response** to the Israel–Iran conflict, contributing new evidence on how an emerging market with weak-form efficiency reacts to geopolitical surprises.

| | |
|---|---|
| **Event** | Iran's missile attack on Israel (October 1, 2024) |
| **Event Date (t=0)** | October 2, 2024 (first HOSE trading day post-attack) |
| **Event Window** | [−25, +25] trading days around the event |
| **Estimation Window** | 250 trading days: September 20, 2023 → September 20, 2024 |
| **Sample** | 413 companies listed on HOSE |
| **Sector Indices** | 11 industries from Fiinpro database |
| **Market Proxy** | VNIndex |

---

## 🗂️ Dataset

**File:** `DataMaster.xlsx` — 313 trading days × 2 sheets

| Sheet | Content |
|---|---|
| `Stock` | Daily closing prices for **407 stocks** + VNIndex (Sep 2023 – Oct 2024) |
| `Industries Index` | Daily index values for **11 sector indices** + VNIndex |

**11 Industries covered:**

Information Technology · Industrials · Oil & Gas · Consumer Services · Pharmaceuticals & Healthcare · Consumer Goods · Banking · Materials · Financials · Utilities · Telecommunications

---

## 🔬 Methodology

### Market Model (OLS Regression)

For each stock *i*, expected return is estimated using the market model:

```
R(i,t) = α(i) + β(i) × R(M,t) + ε(i,t)
```

where `R(M,t)` is the VNIndex daily return. Parameters α and β are estimated via **OLS regression** over the 250-day estimation window.

### Abnormal Return Calculation

```
AR(i,t) = R(i,t) − [α(i) + β(i) × R(M,t)]
```

- **AAR (Average Abnormal Return):** Cross-sectional average of AR across all firms on day *t*
- **CAR (Cumulative Abnormal Return):** Sum of daily ARs over a specified event window [τ1, τ2]

### Statistical Tests

Two complementary tests are applied to assess significance:

| Test | Type | Purpose |
|---|---|---|
| **BMP Test** (Boehmer et al., 1991) | Parametric | Standardized cross-sectional test for AAR and CAR significance |
| **Wilcoxon Signed-Rank Test** (Wrank) | Non-parametric | Robust test for Asia-Pacific markets where normality assumption may be violated |

> Using both parametric and non-parametric tests follows best practices for emerging market event studies (Corrado & Truong, 2008).

---

## 🔄 Code Pipeline (`NCCT-Code.ipynb`)

```
DataMaster.xlsx (407 stocks × 313 days)
        │
        ▼
1. Data Preparation       ← Parse Excel, align dates, compute log returns
        │
        ▼
2. Market Model Estimation ← OLS regression (α, β) per stock over 250-day window
        │
        ▼
3. Abnormal Return (AR)   ← AR(i,t) = Actual return − Expected return
        │
        ▼
4. AAR Computation        ← Cross-sectional mean across 407 stocks per day
        │
        ▼
5. CAR Computation        ← Cumulative AR across multiple event windows
        │
        ▼
6. Statistical Testing    ← BMP (parametric) + Wilcoxon Signed-Rank (non-parametric)
        │
        ▼
7. Sector Analysis        ← Repeat steps 2–6 for each of 11 industry indices
        │
        ▼
8. Visualization          ← AAR plot over event window [-3, +3]
```

---

## 📊 Key Findings

### Market-Level Results

| Day | AAR | Significance |
|---|---|---|
| Day −1 | +0.246% | ✅ p < 0.05 (BMP) — no information leakage |
| **Day 0** | **−0.249%** | **✅ p < 0.01 (both tests) — strong negative shock** |
| Day +1 | −0.188% | ✅ p < 0.05 (BMP) — selling pressure continues |
| Day +2 | +0.142% | ✅ p < 0.10 — early signs of recovery |

**CAR Analysis:**
- Short-term windows ([-1,+1] to [-3,+3]): Not statistically significant
- Medium-term windows ([-10,+10], [-15,+15]): **Significantly negative** — peak CAR = **−3.247%** at [-15,+15]
- Recovery confirmed from window [0,+20] onward — market returns to positive trajectory after ~4 trading weeks

### Sector-Level Highlights

| Sector | Event-Day Response | Notable Finding |
|---|---|---|
| **Real Estate** | ❌ AAR = −0.8% (p < 0.01) | Strongest negative reaction on event day |
| **Consumer Discretionary** | ❌ Negative CAR in nearly all windows | Most sustained negative impact (peak CAR = −1.420%) |
| **Financial** | ✅ Positive CAR in pre-event period | Counter-intuitive: acts as safe haven in Vietnamese context |
| **Utilities** | ✅ Positive CAR in short-term windows | Confirmed "defensive" sector behavior |
| **Energy** | Mixed — negative pre-event, slight recovery post | Oil price fears drove early selloff |
| **Materials** | ❌ Negative CAR (peak −1.337%) | Supply chain disruption concerns |

---

## 💡 Research Contributions

1. **Pioneer study** applying event study methodology to examine Israel–Iran conflict impact on the Vietnamese stock market.
2. **Contradicts prior literature** on the "pre-event leakage" pattern — Vietnam shows no leakage (AAR day −1 is significantly positive), confirming the attack's surprise nature.
3. **Challenges findings from developed markets** — the Financial sector shows positive CAR (unlike Russia-Ukraine studies), reflecting Vietnam's unique context where banks are perceived as government-backed safe havens.
4. **Demonstrates weak-form efficiency** of the Vietnamese market — information is not immediately reflected, leading to delayed and trend-reversing investor reactions.
5. Provides **practical guidance for portfolio allocation** during geopolitical shocks: favor Financial and Utilities; reduce exposure to Real Estate, Consumer Discretionary, and Materials.

---

## 📁 File Structure

```
├── NCCT-Code.ipynb        ← Full event study implementation (Python)
├── DataMaster.xlsx        ← Price data: 407 HOSE stocks + 11 sector indices (313 days)
└── Toàn_văn_NNCT.pdf      ← Full research paper (39 pages, submitted to UEH Young Researcher Award)
```

---

## ⚙️ Installation & Usage

```bash
pip install pandas numpy scikit-learn scipy matplotlib openpyxl
jupyter notebook NCCT-Code.ipynb
```

> Update the file path in Cell 0 to point to your local `DataMaster.xlsx`:
> ```python
> data = pd.ExcelFile("DataMaster.xlsx")
> ```

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3 |
| Data processing | `pandas`, `numpy` |
| Statistical modeling | `scipy.stats` (ttest_1samp, wilcoxon), `sklearn.linear_model` (OLS) |
| Visualization | `matplotlib` |
| Data source | Fiinpro (sector indices), HOSE price data |

---

## 📚 References (Selected)

- Fama, E. F., Fisher, L., Jensen, M. C., & Roll, R. (1969). The adjustment of stock prices to new information. *International Economic Review, 10*(1), 1–21.
- Boehmer, E., Masumeci, J., & Poulsen, A. B. (1991). Event-study methodology under conditions of event-induced variance. *Journal of Financial Economics, 30*(2), 253–272.
- MacKinlay, A. C. (1997). Event studies in economics and finance. *Journal of Economic Literature, 35*(1), 13–39.
- Kahneman, D., & Tversky, A. (2013). Prospect theory: An analysis of decision under risk.

> Full reference list available in `Toàn_văn_NNCT.pdf`.

---

## 🏆 Achievement

This research received the **Third Prize** at the **UEH Young Researcher Award 2025**, University of Economics Ho Chi Minh City.

---

## 👤 Author

**Vo Quang Khai**
Data Analyst | Finance & Data Science Background
University of Economics Ho Chi Minh City (UEH)
[LinkedIn](https://www.linkedin.com/in/voquangkhaikg2003/) · [GitHub](https://github.com/voquangkhai2003)
