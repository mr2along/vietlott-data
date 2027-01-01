# 🎰 Vietlott Data

[![GitHub Actions](https://github.com/mr2along/vietlott-data/workflows/crawl/badge.svg)](https://github.com/mr2along/vietlott-data/actions)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Data Updated](https://img.shields.io/badge/data-daily%20updated-brightgreen.svg)](https://github.com/mr2along/vietlott-data/commits/main)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Deployed-blue)](https://vietvudanh.github.io/vietlott-data/)

> 📊 **Automated Vietnamese Lottery Data Collection & Analysis**
>
> This project automatically crawls and analyzes Vietnamese lottery data from [vietlott.vn](https://vietlott.vn/), providing comprehensive statistics and insights for all major lottery products.

## 🔗 Links

- 🌐 [Website](https://vietvudanh.github.io/vietlott-data/) - Interactive data visualization
- 📝 [Blog Post](https://open.substack.com/pub/vietvudanh/p/minh-a-tao-repo-vietlott-data-the) - About this project

## 🎯 Supported Lottery Products

| Product | Link | Description |
|---------|------|-------------|
| **Power 6/55** | [🔗 Results](https://vietlott.vn/vi/trung-thuong/ket-qua-trung-thuong/655) | Choose 6 numbers from 1-55 |
| **Power 6/45** | [🔗 Results](https://vietlott.vn/vi/trung-thuong/ket-qua-trung-thuong/645) | Choose 6 numbers from 1-45 |
| **Power 5/35** | [🔗 Results](https://vietlott.vn/vi/trung-thuong/ket-qua-trung-thuong/535) | Choose 5 numbers from 1-35 |
| **Keno** | [🔗 Results](https://vietlott.vn/vi/trung-thuong/ket-qua-trung-thuong/winning-number-keno) | Fast-pace number game |
| **Max 3D** | [🔗 Results](https://vietlott.vn/vi/trung-thuong/ket-qua-trung-thuong/max-3d) | 3-digit lottery game |
| **Max 3D Pro** | [🔗 Results](https://vietlott.vn/vi/trung-thuong/ket-qua-trung-thuong/max-3dpro) | Enhanced 3D lottery |
| **Bingo18** | [🔗 Results](https://vietlott.vn/vi/trung-thuong/ket-qua-trung-thuong/winning-number-bingo18) | 3 numbers from 0-9 game |


## 📋 Table of Contents

- [🔗 Links](#-links)
- [🎯 Supported Lottery Products](#-supported-lottery-products)
- [Predictions](#-predictions)
- [📊 Data Statistics](#-data-statistics)
- [📈 Power 6/55 Analysis](#-power-655-analysis)
  - [📅 Recent Results](#-recent-results)
  - [🎲 Number Frequency (All Time)](#-number-frequency-all-time)
  - [📊 Frequency Analysis by Period](#-frequency-analysis-by-period)
  - [⏳ Top 10 Numbers by Days Since Last Appearance](#-top-10-số-lâu-chưa-xuất-hiện-top-10-numbers-by-days-since-last-appearance)
  - [📆 Days Since Last Appearance - All Numbers](#-số-ngày-từ-lần-xuất-hiện-cuối-cùng-days-since-last-appearance---all-numbers)
- [⚙️ How It Works](#️-how-it-works)
- [🚀 Installation & Usage](#-installation--usage)
- [📄 License](#-license)


## Predictions

Forecasts are published for research and retrospective evaluation only. Lottery draws are random; model outputs do not guarantee future results.

### Next-draw forecast — draw **#01445**

- **Target date:** 2027-01-02 (Saturday)
- **Data cutoff:** draw #01444 dated 2026-12-31
- **Generated (UTC):** 2027-01-01T20:59:18.122893+00:00

These are research forecasts, not guaranteed outcomes. The special number is excluded from model features.

#### Single-line model predictions

| Model | Predicted numbers |
|---|---|
| Bayesian | 07, 14, 18, 21, 44, 45 |
| ExponentialDecay | 08, 22, 34, 39, 41, 51 |
| LogisticProbability | 07, 08, 16, 22, 39, 53 |
| RankEnsemble | 07, 08, 14, 21, 22, 34 |

<details>
<summary>PortfolioEnsemble — 30 ticket combinations</summary>

| # | Predicted combination |
|---:|---|
| 1 | 07, 21, 22, 34, 39, 41 |
| 2 | 07, 14, 18, 21, 44, 45 |
| 3 | 07, 08, 16, 22, 39, 53 |
| 4 | 08, 09, 13, 14, 41, 43 |
| 5 | 05, 08, 11, 34, 44, 51 |
| 6 | 05, 16, 20, 41, 45, 55 |
| 7 | 05, 14, 23, 25, 29, 39 |
| 8 | 18, 29, 38, 41, 51, 53 |
| 9 | 02, 09, 22, 29, 44, 55 |
| 10 | 02, 13, 16, 18, 25, 34 |
| 11 | 08, 20, 21, 27, 29, 40 |
| 12 | 03, 09, 11, 38, 39, 45 |
| 13 | 01, 03, 25, 27, 41, 44 |
| 14 | 01, 14, 20, 22, 43, 51 |
| 15 | 03, 14, 34, 40, 53, 55 |
| 16 | 05, 07, 13, 27, 38, 43 |
| 17 | 09, 13, 16, 21, 23, 51 |
| 18 | 11, 18, 23, 39, 43, 55 |
| 19 | 02, 07, 11, 23, 40, 41 |
| 20 | 13, 22, 25, 40, 45, 51 |
| 21 | 07, 09, 20, 25, 34, 53 |
| 22 | 01, 02, 21, 43, 45, 53 |
| 23 | 13, 18, 20, 39, 44, 53 |
| 24 | 05, 09, 18, 22, 27, 41 |
| 25 | 16, 29, 34, 38, 43, 44 |
| 26 | 08, 22, 23, 27, 34, 45 |
| 27 | 02, 03, 05, 08, 21, 38 |
| 28 | 02, 14, 16, 27, 39, 51 |
| 29 | 11, 14, 21, 25, 41, 55 |
| 30 | 01, 07, 08, 18, 51, 55 |

</details>


<details>
<summary>UnseenPortfolioEnsemble — 30 ticket combinations</summary>

| # | Predicted combination |
|---:|---|
| 1 | 07, 21, 22, 34, 39, 41 |
| 2 | 07, 14, 18, 21, 44, 45 |
| 3 | 07, 08, 16, 22, 39, 53 |
| 4 | 08, 09, 13, 14, 41, 43 |
| 5 | 05, 08, 11, 34, 44, 51 |
| 6 | 05, 16, 20, 41, 45, 55 |
| 7 | 05, 14, 23, 25, 29, 39 |
| 8 | 18, 29, 38, 41, 51, 53 |
| 9 | 02, 09, 22, 29, 44, 55 |
| 10 | 02, 13, 16, 18, 25, 34 |
| 11 | 08, 20, 21, 27, 29, 40 |
| 12 | 03, 09, 11, 38, 39, 45 |
| 13 | 01, 03, 25, 27, 41, 44 |
| 14 | 01, 14, 20, 22, 43, 51 |
| 15 | 03, 14, 34, 40, 53, 55 |
| 16 | 05, 07, 13, 27, 38, 43 |
| 17 | 09, 13, 16, 21, 23, 51 |
| 18 | 11, 18, 23, 39, 43, 55 |
| 19 | 02, 07, 11, 23, 40, 41 |
| 20 | 13, 22, 25, 40, 45, 51 |
| 21 | 07, 09, 20, 25, 34, 53 |
| 22 | 01, 02, 21, 43, 45, 53 |
| 23 | 13, 18, 20, 39, 44, 53 |
| 24 | 05, 09, 18, 22, 27, 41 |
| 25 | 16, 29, 34, 38, 43, 44 |
| 26 | 08, 22, 23, 27, 34, 45 |
| 27 | 02, 03, 05, 08, 21, 38 |
| 28 | 02, 14, 16, 27, 39, 51 |
| 29 | 11, 14, 21, 25, 41, 55 |
| 30 | 01, 07, 08, 18, 51, 55 |

</details>

### Realized forecast results

Completed forecasts: **40**; pending forecasts: **1**. A small historical sample does not establish predictive advantage.

| Strategy | Draws | Tickets | Tickets with ≥3 matches | ≥3-match rate | Payout (VND) | Net (VND) | ROI |
|---|---:|---:|---:|---:|---:|---:|---:|
| PortfolioEnsemble | 40 | 1200 | 15 | 1.25% | 1,200,000 | -10,800,000 | -90.00% |
| UnseenPortfolioEnsemble | 40 | 1200 | 15 | 1.25% | 1,200,000 | -10,800,000 | -90.00% |

Ticket cost is assumed to be 10,000 VND. Payouts use the configured prize values in the evaluator.

#### Rolling results — latest 10 evaluated draws

| Draw | Date | Actual main numbers | Special | Portfolio tickets ≥3 | Payout (VND) | Net (VND) |
|---:|---|---|---:|---:|---:|---:|
| 01444 | 2026-12-31 | 09, 12, 23, 32, 51, 54 | 39 | 1 | 50,000 | -250,000 |
| 01443 | 2026-12-29 | 14, 17, 25, 44, 46, 49 | 34 | 0 | 0 | -300,000 |
| 01442 | 2026-12-26 | 07, 20, 21, 44, 45, 51 | 46 | 1 | 500,000 | 200,000 |
| 01441 | 2026-12-24 | 04, 07, 14, 19, 21, 45 | 18 | 1 | 50,000 | -250,000 |
| 01440 | 2026-12-22 | 05, 18, 19, 21, 44, 45 | 34 | 0 | 0 | -300,000 |
| 01439 | 2026-12-19 | 02, 06, 09, 10, 27, 51 | 14 | 0 | 0 | -300,000 |
| 01438 | 2026-12-17 | 14, 23, 39, 44, 53, 55 | 24 | 0 | 0 | -300,000 |
| 01437 | 2026-12-15 | 04, 07, 12, 20, 34, 40 | 39 | 0 | 0 | -300,000 |
| 01436 | 2026-12-12 | 03, 17, 39, 41, 42, 43 | 49 | 1 | 50,000 | -250,000 |
| 01435 | 2026-12-10 | 03, 16, 37, 41, 43, 54 | 9 | 0 | 0 | -300,000 |

#### Forecast sequence and outcome for each evaluated draw

<details>
<summary>Draw #01444 — 2026-12-31 | actual: 09, 12, 23, 32, 51, 54 | ≥3-match tickets: 1 | payout: 50,000 VND</summary>

- Forecast generated (UTC): 2026-12-30T20:23:00.231188+00:00
- Actual main numbers: **09, 12, 23, 32, 51, 54**
- Actual special number: **39**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 14, 18, 21, 44, 45 | 0/6 | — | 0 | none |
| ExponentialDecay | 08, 22, 34, 39, 41, 43 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 08, 13, 16, 22, 25 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 08, 16, 21, 22, 34 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 21, 22, 34, 39, 41 | 0/6 | — | Yes | 0 | none |
| 2 | 07, 14, 18, 21, 44, 45 | 0/6 | — | No | 0 | none |
| 3 | 07, 08, 13, 16, 22, 25 | 0/6 | — | No | 0 | none |
| 4 | 05, 08, 11, 14, 41, 43 | 0/6 | — | No | 0 | none |
| 5 | 13, 14, 20, 29, 39, 55 | 0/6 | — | Yes | 0 | none |
| 6 | 09, 13, 38, 41, 45, 53 | 1/6 | 09 | No | 0 | none |
| 7 | 16, 40, 41, 44, 51, 55 | 1/6 | 51 | No | 0 | none |
| 8 | 03, 08, 20, 34, 45, 51 | 1/6 | 51 | No | 0 | none |
| 9 | 01, 08, 21, 27, 38, 55 | 0/6 | — | No | 0 | none |
| 10 | 08, 23, 32, 39, 44, 53 | 2/6 | 23, 32 | Yes | 0 | none |
| 11 | 09, 14, 22, 23, 27, 51 | 3/6 | 09, 23, 51 | No | 50,000 | third |
| 12 | 01, 03, 18, 25, 29, 41 | 0/6 | — | No | 0 | none |
| 13 | 05, 13, 27, 34, 43, 44 | 0/6 | — | No | 0 | none |
| 14 | 16, 18, 20, 21, 43, 53 | 0/6 | — | No | 0 | none |
| 15 | 01, 05, 11, 16, 39, 45 | 0/6 | — | Yes | 0 | none |
| 16 | 22, 29, 32, 43, 45, 55 | 1/6 | 32 | No | 0 | none |
| 17 | 03, 07, 38, 39, 40, 43 | 0/6 | — | Yes | 0 | none |
| 18 | 11, 20, 22, 38, 41, 44 | 0/6 | — | No | 0 | none |
| 19 | 14, 16, 25, 32, 34, 38 | 1/6 | 32 | No | 0 | none |
| 20 | 11, 13, 21, 32, 40, 51 | 2/6 | 32, 51 | No | 0 | none |
| 21 | 05, 07, 09, 18, 34, 55 | 1/6 | 09 | No | 0 | none |
| 22 | 18, 25, 27, 39, 41, 45 | 0/6 | — | Yes | 0 | none |
| 23 | 05, 21, 23, 25, 29, 40 | 1/6 | 23 | No | 0 | none |
| 24 | 08, 18, 22, 34, 40, 53 | 0/6 | — | No | 0 | none |
| 25 | 07, 11, 16, 27, 29, 53 | 0/6 | — | No | 0 | none |
| 26 | 08, 09, 21, 29, 41, 43 | 1/6 | 09 | No | 0 | none |
| 27 | 09, 11, 25, 34, 39, 44 | 1/6 | 09 | Yes | 0 | none |
| 28 | 03, 05, 14, 21, 22, 53 | 0/6 | — | No | 0 | none |
| 29 | 01, 07, 13, 20, 23, 43 | 1/6 | 23 | No | 0 | none |
| 30 | 05, 07, 20, 32, 41, 51 | 2/6 | 32, 51 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 21, 22, 34, 39, 41 | 0/6 | — | Yes | 0 | none |
| 2 | 07, 14, 18, 21, 44, 45 | 0/6 | — | No | 0 | none |
| 3 | 07, 08, 13, 16, 22, 25 | 0/6 | — | No | 0 | none |
| 4 | 05, 08, 11, 14, 41, 43 | 0/6 | — | No | 0 | none |
| 5 | 13, 14, 20, 29, 39, 55 | 0/6 | — | Yes | 0 | none |
| 6 | 09, 13, 38, 41, 45, 53 | 1/6 | 09 | No | 0 | none |
| 7 | 16, 40, 41, 44, 51, 55 | 1/6 | 51 | No | 0 | none |
| 8 | 03, 08, 20, 34, 45, 51 | 1/6 | 51 | No | 0 | none |
| 9 | 01, 08, 21, 27, 38, 55 | 0/6 | — | No | 0 | none |
| 10 | 08, 23, 32, 39, 44, 53 | 2/6 | 23, 32 | Yes | 0 | none |
| 11 | 09, 14, 22, 23, 27, 51 | 3/6 | 09, 23, 51 | No | 50,000 | third |
| 12 | 01, 03, 18, 25, 29, 41 | 0/6 | — | No | 0 | none |
| 13 | 05, 13, 27, 34, 43, 44 | 0/6 | — | No | 0 | none |
| 14 | 16, 18, 20, 21, 43, 53 | 0/6 | — | No | 0 | none |
| 15 | 01, 05, 11, 16, 39, 45 | 0/6 | — | Yes | 0 | none |
| 16 | 22, 29, 32, 43, 45, 55 | 1/6 | 32 | No | 0 | none |
| 17 | 03, 07, 38, 39, 40, 43 | 0/6 | — | Yes | 0 | none |
| 18 | 11, 20, 22, 38, 41, 44 | 0/6 | — | No | 0 | none |
| 19 | 14, 16, 25, 32, 34, 38 | 1/6 | 32 | No | 0 | none |
| 20 | 11, 13, 21, 32, 40, 51 | 2/6 | 32, 51 | No | 0 | none |
| 21 | 05, 07, 09, 18, 34, 55 | 1/6 | 09 | No | 0 | none |
| 22 | 18, 25, 27, 39, 41, 45 | 0/6 | — | Yes | 0 | none |
| 23 | 05, 21, 23, 25, 29, 40 | 1/6 | 23 | No | 0 | none |
| 24 | 08, 18, 22, 34, 40, 53 | 0/6 | — | No | 0 | none |
| 25 | 07, 11, 16, 27, 29, 53 | 0/6 | — | No | 0 | none |
| 26 | 08, 09, 21, 29, 41, 43 | 1/6 | 09 | No | 0 | none |
| 27 | 09, 11, 25, 34, 39, 44 | 1/6 | 09 | Yes | 0 | none |
| 28 | 03, 05, 14, 21, 22, 53 | 0/6 | — | No | 0 | none |
| 29 | 01, 07, 13, 20, 23, 43 | 1/6 | 23 | No | 0 | none |
| 30 | 05, 07, 20, 32, 41, 51 | 2/6 | 32, 51 | No | 0 | none |

</details>

<details>
<summary>Draw #01443 — 2026-12-29 | actual: 14, 17, 25, 44, 46, 49 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-12-28T23:30:00.907720+00:00
- Actual main numbers: **14, 17, 25, 44, 46, 49**
- Actual special number: **34**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 18, 21, 39, 41, 45 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 18, 20, 21, 44, 45 | 1/6 | 44 | 0 | none |
| LogisticProbability | 07, 08, 16, 22, 25, 39 | 1/6 | 25 | 0 | none |
| RankEnsemble | 07, 08, 16, 18, 21, 45 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 07, 21, 39, 41, 45 | 0/6 | — | No | 0 | none |
| 2 | 07, 18, 20, 21, 44, 45 | 1/6 | 44 | No | 0 | none |
| 3 | 07, 08, 16, 22, 25, 39 | 1/6 | 25 | No | 0 | none |
| 4 | 02, 11, 14, 16, 21, 34 | 1/6 | 14 | Yes | 0 | none |
| 5 | 07, 09, 13, 27, 34, 55 | 0/6 | — | Yes | 0 | none |
| 6 | 08, 09, 14, 28, 41, 44 | 2/6 | 14, 44 | No | 0 | none |
| 7 | 02, 03, 21, 28, 38, 43 | 0/6 | — | No | 0 | none |
| 8 | 02, 07, 23, 40, 50, 53 | 0/6 | — | No | 0 | none |
| 9 | 05, 21, 25, 43, 50, 55 | 1/6 | 25 | No | 0 | none |
| 10 | 18, 23, 28, 32, 34, 39 | 0/6 | — | Yes | 0 | none |
| 11 | 11, 13, 16, 18, 25, 41 | 1/6 | 25 | No | 0 | none |
| 12 | 03, 08, 20, 21, 23, 27 | 0/6 | — | No | 0 | none |
| 13 | 09, 16, 32, 38, 45, 50 | 0/6 | — | No | 0 | none |
| 14 | 02, 20, 39, 44, 53, 55 | 1/6 | 44 | No | 0 | none |
| 15 | 03, 05, 22, 34, 44, 45 | 1/6 | 44 | Yes | 0 | none |
| 16 | 13, 21, 22, 28, 38, 40 | 0/6 | — | No | 0 | none |
| 17 | 02, 14, 22, 25, 27, 45 | 2/6 | 14, 25 | No | 0 | none |
| 18 | 09, 11, 20, 39, 40, 43 | 0/6 | — | No | 0 | none |
| 19 | 14, 16, 20, 28, 45, 55 | 1/6 | 14 | No | 0 | none |
| 20 | 09, 18, 21, 22, 41, 53 | 0/6 | — | No | 0 | none |
| 21 | 08, 13, 34, 43, 45, 53 | 0/6 | — | Yes | 0 | none |
| 22 | 03, 05, 13, 14, 18, 39 | 1/6 | 14 | No | 0 | none |
| 23 | 02, 08, 11, 32, 39, 50 | 0/6 | — | No | 0 | none |
| 24 | 07, 27, 32, 38, 43, 53 | 0/6 | — | No | 0 | none |
| 25 | 02, 07, 09, 22, 23, 40 | 0/6 | — | No | 0 | none |
| 26 | 16, 21, 27, 34, 39, 44 | 1/6 | 44 | Yes | 0 | none |
| 27 | 03, 08, 11, 41, 45, 55 | 0/6 | — | No | 0 | none |
| 28 | 05, 08, 18, 20, 34, 38 | 0/6 | — | Yes | 0 | none |
| 29 | 07, 20, 25, 34, 41, 50 | 1/6 | 25 | Yes | 0 | none |
| 30 | 07, 11, 14, 18, 43, 44 | 2/6 | 14, 44 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 07, 21, 39, 41, 45 | 0/6 | — | No | 0 | none |
| 2 | 07, 18, 20, 21, 44, 45 | 1/6 | 44 | No | 0 | none |
| 3 | 07, 08, 16, 22, 25, 39 | 1/6 | 25 | No | 0 | none |
| 4 | 02, 11, 14, 16, 21, 34 | 1/6 | 14 | Yes | 0 | none |
| 5 | 07, 09, 13, 27, 34, 55 | 0/6 | — | Yes | 0 | none |
| 6 | 08, 09, 14, 28, 41, 44 | 2/6 | 14, 44 | No | 0 | none |
| 7 | 02, 03, 21, 28, 38, 43 | 0/6 | — | No | 0 | none |
| 8 | 02, 07, 23, 40, 50, 53 | 0/6 | — | No | 0 | none |
| 9 | 05, 21, 25, 43, 50, 55 | 1/6 | 25 | No | 0 | none |
| 10 | 18, 23, 28, 32, 34, 39 | 0/6 | — | Yes | 0 | none |
| 11 | 11, 13, 16, 18, 25, 41 | 1/6 | 25 | No | 0 | none |
| 12 | 03, 08, 20, 21, 23, 27 | 0/6 | — | No | 0 | none |
| 13 | 09, 16, 32, 38, 45, 50 | 0/6 | — | No | 0 | none |
| 14 | 02, 20, 39, 44, 53, 55 | 1/6 | 44 | No | 0 | none |
| 15 | 03, 05, 22, 34, 44, 45 | 1/6 | 44 | Yes | 0 | none |
| 16 | 13, 21, 22, 28, 38, 40 | 0/6 | — | No | 0 | none |
| 17 | 02, 14, 22, 25, 27, 45 | 2/6 | 14, 25 | No | 0 | none |
| 18 | 09, 11, 20, 39, 40, 43 | 0/6 | — | No | 0 | none |
| 19 | 14, 16, 20, 28, 45, 55 | 1/6 | 14 | No | 0 | none |
| 20 | 09, 18, 21, 22, 41, 53 | 0/6 | — | No | 0 | none |
| 21 | 08, 13, 34, 43, 45, 53 | 0/6 | — | Yes | 0 | none |
| 22 | 03, 05, 13, 14, 18, 39 | 1/6 | 14 | No | 0 | none |
| 23 | 02, 08, 11, 32, 39, 50 | 0/6 | — | No | 0 | none |
| 24 | 07, 27, 32, 38, 43, 53 | 0/6 | — | No | 0 | none |
| 25 | 02, 07, 09, 22, 23, 40 | 0/6 | — | No | 0 | none |
| 26 | 16, 21, 27, 34, 39, 44 | 1/6 | 44 | Yes | 0 | none |
| 27 | 03, 08, 11, 41, 45, 55 | 0/6 | — | No | 0 | none |
| 28 | 05, 08, 18, 20, 34, 38 | 0/6 | — | Yes | 0 | none |
| 29 | 07, 20, 25, 34, 41, 50 | 1/6 | 25 | Yes | 0 | none |
| 30 | 07, 11, 14, 18, 43, 44 | 2/6 | 14, 44 | No | 0 | none |

</details>

<details>
<summary>Draw #01442 — 2026-12-26 | actual: 07, 20, 21, 44, 45, 51 | ≥3-match tickets: 1 | payout: 500,000 VND</summary>

- Forecast generated (UTC): 2026-12-25T19:25:57.278422+00:00
- Actual main numbers: **07, 20, 21, 44, 45, 51**
- Actual special number: **46**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 05, 07, 18, 21, 39, 41 | 2/6 | 07, 21 | 0 | none |
| ExponentialDecay | 07, 14, 18, 21, 44, 45 | 4/6 | 07, 21, 44, 45 | 500,000 | second |
| LogisticProbability | 08, 11, 16, 22, 25, 39 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 08, 14, 16, 18, 39 | 1/6 | 07 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 07, 18, 21, 39, 41 | 2/6 | 07, 21 | No | 0 | none |
| 2 | 07, 14, 18, 21, 44, 45 | 4/6 | 07, 21, 44, 45 | No | 500,000 | second |
| 3 | 08, 11, 16, 22, 25, 39 | 0/6 | — | No | 0 | none |
| 4 | 02, 07, 09, 16, 22, 55 | 1/6 | 07 | No | 0 | none |
| 5 | 11, 13, 28, 34, 41, 45 | 1/6 | 45 | No | 0 | none |
| 6 | 02, 03, 27, 39, 43, 45 | 1/6 | 45 | No | 0 | none |
| 7 | 07, 11, 20, 27, 38, 50 | 2/6 | 07, 20 | No | 0 | none |
| 8 | 07, 08, 13, 23, 43, 53 | 1/6 | 07 | No | 0 | none |
| 9 | 14, 23, 32, 34, 38, 39 | 0/6 | — | No | 0 | none |
| 10 | 02, 11, 21, 32, 40, 53 | 1/6 | 21 | No | 0 | none |
| 11 | 05, 16, 18, 23, 27, 28 | 0/6 | — | No | 0 | none |
| 12 | 14, 25, 27, 41, 53, 55 | 0/6 | — | No | 0 | none |
| 13 | 03, 07, 25, 28, 32, 44 | 2/6 | 07, 44 | No | 0 | none |
| 14 | 05, 09, 13, 20, 39, 44 | 2/6 | 20, 44 | No | 0 | none |
| 15 | 08, 21, 22, 27, 34, 44 | 2/6 | 21, 44 | No | 0 | none |
| 16 | 02, 08, 09, 18, 38, 41 | 0/6 | — | No | 0 | none |
| 17 | 05, 22, 34, 40, 41, 43 | 0/6 | — | No | 0 | none |
| 18 | 21, 28, 39, 43, 50, 55 | 1/6 | 21 | No | 0 | none |
| 19 | 18, 20, 25, 34, 40, 43 | 1/6 | 20 | No | 0 | none |
| 20 | 07, 16, 38, 39, 45, 53 | 2/6 | 07, 45 | No | 0 | none |
| 21 | 03, 13, 14, 16, 21, 50 | 1/6 | 21 | No | 0 | none |
| 22 | 03, 11, 18, 22, 23, 55 | 0/6 | — | No | 0 | none |
| 23 | 11, 14, 16, 41, 43, 44 | 1/6 | 44 | No | 0 | none |
| 24 | 02, 07, 14, 20, 22, 28 | 2/6 | 07, 20 | No | 0 | none |
| 25 | 02, 13, 18, 25, 39, 50 | 0/6 | — | No | 0 | none |
| 26 | 05, 08, 20, 32, 45, 55 | 2/6 | 20, 45 | No | 0 | none |
| 27 | 09, 21, 23, 25, 41, 45 | 2/6 | 21, 45 | No | 0 | none |
| 28 | 03, 07, 08, 09, 11, 34 | 1/6 | 07 | No | 0 | none |
| 29 | 07, 13, 27, 32, 40, 55 | 1/6 | 07 | No | 0 | none |
| 30 | 05, 07, 23, 25, 34, 50 | 1/6 | 07 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 07, 18, 21, 39, 41 | 2/6 | 07, 21 | No | 0 | none |
| 2 | 07, 14, 18, 21, 44, 45 | 4/6 | 07, 21, 44, 45 | No | 500,000 | second |
| 3 | 08, 11, 16, 22, 25, 39 | 0/6 | — | No | 0 | none |
| 4 | 02, 07, 09, 16, 22, 55 | 1/6 | 07 | No | 0 | none |
| 5 | 11, 13, 28, 34, 41, 45 | 1/6 | 45 | No | 0 | none |
| 6 | 02, 03, 27, 39, 43, 45 | 1/6 | 45 | No | 0 | none |
| 7 | 07, 11, 20, 27, 38, 50 | 2/6 | 07, 20 | No | 0 | none |
| 8 | 07, 08, 13, 23, 43, 53 | 1/6 | 07 | No | 0 | none |
| 9 | 14, 23, 32, 34, 38, 39 | 0/6 | — | No | 0 | none |
| 10 | 02, 11, 21, 32, 40, 53 | 1/6 | 21 | No | 0 | none |
| 11 | 05, 16, 18, 23, 27, 28 | 0/6 | — | No | 0 | none |
| 12 | 14, 25, 27, 41, 53, 55 | 0/6 | — | No | 0 | none |
| 13 | 03, 07, 25, 28, 32, 44 | 2/6 | 07, 44 | No | 0 | none |
| 14 | 05, 09, 13, 20, 39, 44 | 2/6 | 20, 44 | No | 0 | none |
| 15 | 08, 21, 22, 27, 34, 44 | 2/6 | 21, 44 | No | 0 | none |
| 16 | 02, 08, 09, 18, 38, 41 | 0/6 | — | No | 0 | none |
| 17 | 05, 22, 34, 40, 41, 43 | 0/6 | — | No | 0 | none |
| 18 | 21, 28, 39, 43, 50, 55 | 1/6 | 21 | No | 0 | none |
| 19 | 18, 20, 25, 34, 40, 43 | 1/6 | 20 | No | 0 | none |
| 20 | 07, 16, 38, 39, 45, 53 | 2/6 | 07, 45 | No | 0 | none |
| 21 | 03, 13, 14, 16, 21, 50 | 1/6 | 21 | No | 0 | none |
| 22 | 03, 11, 18, 22, 23, 55 | 0/6 | — | No | 0 | none |
| 23 | 11, 14, 16, 41, 43, 44 | 1/6 | 44 | No | 0 | none |
| 24 | 02, 07, 14, 20, 22, 28 | 2/6 | 07, 20 | No | 0 | none |
| 25 | 02, 13, 18, 25, 39, 50 | 0/6 | — | No | 0 | none |
| 26 | 05, 08, 20, 32, 45, 55 | 2/6 | 20, 45 | No | 0 | none |
| 27 | 09, 21, 23, 25, 41, 45 | 2/6 | 21, 45 | No | 0 | none |
| 28 | 03, 07, 08, 09, 11, 34 | 1/6 | 07 | No | 0 | none |
| 29 | 07, 13, 27, 32, 40, 55 | 1/6 | 07 | No | 0 | none |
| 30 | 05, 07, 23, 25, 34, 50 | 1/6 | 07 | No | 0 | none |

</details>

<details>
<summary>Draw #01441 — 2026-12-24 | actual: 04, 07, 14, 19, 21, 45 | ≥3-match tickets: 1 | payout: 50,000 VND</summary>

- Forecast generated (UTC): 2026-12-23T19:42:59.757194+00:00
- Actual main numbers: **04, 07, 14, 19, 21, 45**
- Actual special number: **18**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 05, 07, 16, 18, 39, 41 | 1/6 | 07 | 0 | none |
| ExponentialDecay | 08, 22, 34, 39, 41, 43 | 0/6 | — | 0 | none |
| LogisticProbability | 08, 11, 16, 22, 25, 32 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 08, 16, 18, 22, 39 | 1/6 | 07 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 08, 16, 22, 34, 39, 41 | 0/6 | — | No | 0 | none |
| 2 | 05, 07, 16, 18, 39, 41 | 1/6 | 07 | Yes | 0 | none |
| 3 | 08, 11, 16, 22, 25, 32 | 0/6 | — | No | 0 | none |
| 4 | 11, 13, 18, 34, 43, 55 | 0/6 | — | Yes | 0 | none |
| 5 | 07, 09, 21, 29, 34, 38 | 2/6 | 07, 21 | No | 0 | none |
| 6 | 05, 09, 13, 14, 22, 40 | 1/6 | 14 | No | 0 | none |
| 7 | 09, 27, 41, 45, 53, 55 | 1/6 | 45 | No | 0 | none |
| 8 | 05, 20, 25, 27, 34, 51 | 0/6 | — | No | 0 | none |
| 9 | 13, 21, 25, 39, 44, 53 | 1/6 | 21 | No | 0 | none |
| 10 | 02, 08, 18, 29, 40, 45 | 1/6 | 45 | Yes | 0 | none |
| 11 | 01, 07, 20, 22, 44, 55 | 1/6 | 07 | No | 0 | none |
| 12 | 02, 13, 32, 38, 41, 51 | 0/6 | — | No | 0 | none |
| 13 | 01, 14, 28, 32, 34, 53 | 1/6 | 14 | No | 0 | none |
| 14 | 02, 09, 11, 20, 28, 39 | 0/6 | — | No | 0 | none |
| 15 | 07, 08, 13, 27, 28, 43 | 1/6 | 07 | No | 0 | none |
| 16 | 14, 18, 21, 22, 27, 38 | 2/6 | 14, 21 | Yes | 0 | none |
| 17 | 11, 14, 29, 41, 43, 44 | 1/6 | 14 | No | 0 | none |
| 18 | 16, 21, 28, 40, 51, 55 | 1/6 | 21 | No | 0 | none |
| 19 | 34, 38, 39, 40, 44, 45 | 1/6 | 45 | No | 0 | none |
| 20 | 05, 08, 11, 38, 53, 55 | 0/6 | — | No | 0 | none |
| 21 | 01, 22, 39, 43, 45, 51 | 1/6 | 45 | No | 0 | none |
| 22 | 01, 08, 18, 20, 21, 41 | 1/6 | 21 | Yes | 0 | none |
| 23 | 13, 16, 20, 29, 45, 53 | 1/6 | 45 | No | 0 | none |
| 24 | 02, 07, 22, 34, 43, 53 | 1/6 | 07 | No | 0 | none |
| 25 | 01, 07, 11, 25, 40, 41 | 1/6 | 07 | No | 0 | none |
| 26 | 09, 16, 18, 25, 38, 43 | 0/6 | — | Yes | 0 | none |
| 27 | 05, 21, 29, 32, 34, 55 | 1/6 | 21 | No | 0 | none |
| 28 | 02, 08, 14, 25, 39, 55 | 1/6 | 14 | No | 0 | none |
| 29 | 05, 22, 25, 28, 29, 41 | 0/6 | — | No | 0 | none |
| 30 | 05, 07, 11, 14, 16, 45 | 3/6 | 07, 14, 45 | No | 50,000 | third |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 08, 16, 22, 34, 39, 41 | 0/6 | — | No | 0 | none |
| 2 | 05, 07, 16, 18, 39, 41 | 1/6 | 07 | Yes | 0 | none |
| 3 | 08, 11, 16, 22, 25, 32 | 0/6 | — | No | 0 | none |
| 4 | 11, 13, 18, 34, 43, 55 | 0/6 | — | Yes | 0 | none |
| 5 | 07, 09, 21, 29, 34, 38 | 2/6 | 07, 21 | No | 0 | none |
| 6 | 05, 09, 13, 14, 22, 40 | 1/6 | 14 | No | 0 | none |
| 7 | 09, 27, 41, 45, 53, 55 | 1/6 | 45 | No | 0 | none |
| 8 | 05, 20, 25, 27, 34, 51 | 0/6 | — | No | 0 | none |
| 9 | 13, 21, 25, 39, 44, 53 | 1/6 | 21 | No | 0 | none |
| 10 | 02, 08, 18, 29, 40, 45 | 1/6 | 45 | Yes | 0 | none |
| 11 | 01, 07, 20, 22, 44, 55 | 1/6 | 07 | No | 0 | none |
| 12 | 02, 13, 32, 38, 41, 51 | 0/6 | — | No | 0 | none |
| 13 | 01, 14, 28, 32, 34, 53 | 1/6 | 14 | No | 0 | none |
| 14 | 02, 09, 11, 20, 28, 39 | 0/6 | — | No | 0 | none |
| 15 | 07, 08, 13, 27, 28, 43 | 1/6 | 07 | No | 0 | none |
| 16 | 14, 18, 21, 22, 27, 38 | 2/6 | 14, 21 | Yes | 0 | none |
| 17 | 11, 14, 29, 41, 43, 44 | 1/6 | 14 | No | 0 | none |
| 18 | 16, 21, 28, 40, 51, 55 | 1/6 | 21 | No | 0 | none |
| 19 | 34, 38, 39, 40, 44, 45 | 1/6 | 45 | No | 0 | none |
| 20 | 05, 08, 11, 38, 53, 55 | 0/6 | — | No | 0 | none |
| 21 | 01, 22, 39, 43, 45, 51 | 1/6 | 45 | No | 0 | none |
| 22 | 01, 08, 18, 20, 21, 41 | 1/6 | 21 | Yes | 0 | none |
| 23 | 13, 16, 20, 29, 45, 53 | 1/6 | 45 | No | 0 | none |
| 24 | 02, 07, 22, 34, 43, 53 | 1/6 | 07 | No | 0 | none |
| 25 | 01, 07, 11, 25, 40, 41 | 1/6 | 07 | No | 0 | none |
| 26 | 09, 16, 18, 25, 38, 43 | 0/6 | — | Yes | 0 | none |
| 27 | 05, 21, 29, 32, 34, 55 | 1/6 | 21 | No | 0 | none |
| 28 | 02, 08, 14, 25, 39, 55 | 1/6 | 14 | No | 0 | none |
| 29 | 05, 22, 25, 28, 29, 41 | 0/6 | — | No | 0 | none |
| 30 | 05, 07, 11, 14, 16, 45 | 3/6 | 07, 14, 45 | No | 50,000 | third |

</details>

<details>
<summary>Draw #01440 — 2026-12-22 | actual: 05, 18, 19, 21, 44, 45 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-12-21T21:48:38.498987+00:00
- Actual main numbers: **05, 18, 19, 21, 44, 45**
- Actual special number: **34**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 16, 18, 34, 39, 41 | 1/6 | 18 | 0 | none |
| ExponentialDecay | 02, 07, 18, 34, 39, 41 | 1/6 | 18 | 0 | none |
| LogisticProbability | 07, 08, 16, 22, 25, 32 | 0/6 | — | 0 | none |
| RankEnsemble | 02, 07, 16, 18, 22, 39 | 1/6 | 18 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 02, 07, 34, 39, 41, 55 | 0/6 | — | Yes | 0 | none |
| 2 | 07, 08, 16, 22, 25, 32 | 0/6 | — | No | 0 | none |
| 3 | 07, 16, 18, 34, 39, 41 | 1/6 | 18 | Yes | 0 | none |
| 4 | 05, 09, 11, 13, 27, 39 | 1/6 | 05 | No | 0 | none |
| 5 | 02, 11, 14, 28, 43, 44 | 1/6 | 44 | No | 0 | none |
| 6 | 02, 08, 11, 18, 38, 50 | 1/6 | 18 | No | 0 | none |
| 7 | 03, 05, 07, 20, 21, 50 | 2/6 | 05, 21 | No | 0 | none |
| 8 | 20, 23, 25, 28, 38, 39 | 0/6 | — | No | 0 | none |
| 9 | 07, 27, 38, 40, 45, 53 | 1/6 | 45 | No | 0 | none |
| 10 | 22, 28, 39, 40, 44, 50 | 1/6 | 44 | No | 0 | none |
| 11 | 11, 21, 25, 34, 45, 55 | 2/6 | 21, 45 | Yes | 0 | none |
| 12 | 02, 05, 13, 23, 43, 55 | 1/6 | 05 | No | 0 | none |
| 13 | 03, 08, 13, 14, 39, 45 | 1/6 | 45 | No | 0 | none |
| 14 | 02, 09, 22, 28, 34, 53 | 0/6 | — | Yes | 0 | none |
| 15 | 03, 18, 25, 27, 28, 55 | 1/6 | 18 | No | 0 | none |
| 16 | 05, 11, 14, 20, 22, 41 | 1/6 | 05 | No | 0 | none |
| 17 | 18, 21, 32, 39, 43, 53 | 2/6 | 18, 21 | No | 0 | none |
| 18 | 08, 20, 27, 34, 43, 44 | 1/6 | 44 | Yes | 0 | none |
| 19 | 02, 14, 16, 21, 23, 27 | 1/6 | 21 | No | 0 | none |
| 20 | 07, 09, 11, 23, 32, 40 | 0/6 | — | No | 0 | none |
| 21 | 09, 13, 18, 25, 41, 44 | 2/6 | 18, 44 | No | 0 | none |
| 22 | 03, 11, 25, 39, 44, 53 | 1/6 | 44 | No | 0 | none |
| 23 | 05, 16, 28, 32, 34, 50 | 1/6 | 05 | Yes | 0 | none |
| 24 | 07, 13, 21, 22, 38, 44 | 2/6 | 21, 44 | No | 0 | none |
| 25 | 05, 08, 14, 25, 34, 53 | 1/6 | 05 | Yes | 0 | none |
| 26 | 02, 07, 18, 20, 45, 50 | 2/6 | 18, 45 | No | 0 | none |
| 27 | 09, 16, 22, 39, 43, 55 | 0/6 | — | No | 0 | none |
| 28 | 13, 14, 18, 27, 34, 40 | 1/6 | 18 | Yes | 0 | none |
| 29 | 07, 08, 11, 27, 28, 43 | 0/6 | — | No | 0 | none |
| 30 | 05, 09, 16, 18, 38, 55 | 2/6 | 05, 18 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 02, 07, 34, 39, 41, 55 | 0/6 | — | Yes | 0 | none |
| 2 | 07, 08, 16, 22, 25, 32 | 0/6 | — | No | 0 | none |
| 3 | 07, 16, 18, 34, 39, 41 | 1/6 | 18 | Yes | 0 | none |
| 4 | 05, 09, 11, 13, 27, 39 | 1/6 | 05 | No | 0 | none |
| 5 | 02, 11, 14, 28, 43, 44 | 1/6 | 44 | No | 0 | none |
| 6 | 02, 08, 11, 18, 38, 50 | 1/6 | 18 | No | 0 | none |
| 7 | 03, 05, 07, 20, 21, 50 | 2/6 | 05, 21 | No | 0 | none |
| 8 | 20, 23, 25, 28, 38, 39 | 0/6 | — | No | 0 | none |
| 9 | 07, 27, 38, 40, 45, 53 | 1/6 | 45 | No | 0 | none |
| 10 | 22, 28, 39, 40, 44, 50 | 1/6 | 44 | No | 0 | none |
| 11 | 11, 21, 25, 34, 45, 55 | 2/6 | 21, 45 | Yes | 0 | none |
| 12 | 02, 05, 13, 23, 43, 55 | 1/6 | 05 | No | 0 | none |
| 13 | 03, 08, 13, 14, 39, 45 | 1/6 | 45 | No | 0 | none |
| 14 | 02, 09, 22, 28, 34, 53 | 0/6 | — | Yes | 0 | none |
| 15 | 03, 18, 25, 27, 28, 55 | 1/6 | 18 | No | 0 | none |
| 16 | 05, 11, 14, 20, 22, 41 | 1/6 | 05 | No | 0 | none |
| 17 | 18, 21, 32, 39, 43, 53 | 2/6 | 18, 21 | No | 0 | none |
| 18 | 08, 20, 27, 34, 43, 44 | 1/6 | 44 | Yes | 0 | none |
| 19 | 02, 14, 16, 21, 23, 27 | 1/6 | 21 | No | 0 | none |
| 20 | 07, 09, 11, 23, 32, 40 | 0/6 | — | No | 0 | none |
| 21 | 09, 13, 18, 25, 41, 44 | 2/6 | 18, 44 | No | 0 | none |
| 22 | 03, 11, 25, 39, 44, 53 | 1/6 | 44 | No | 0 | none |
| 23 | 05, 16, 28, 32, 34, 50 | 1/6 | 05 | Yes | 0 | none |
| 24 | 07, 13, 21, 22, 38, 44 | 2/6 | 21, 44 | No | 0 | none |
| 25 | 05, 08, 14, 25, 34, 53 | 1/6 | 05 | Yes | 0 | none |
| 26 | 02, 07, 18, 20, 45, 50 | 2/6 | 18, 45 | No | 0 | none |
| 27 | 09, 16, 22, 39, 43, 55 | 0/6 | — | No | 0 | none |
| 28 | 13, 14, 18, 27, 34, 40 | 1/6 | 18 | Yes | 0 | none |
| 29 | 07, 08, 11, 27, 28, 43 | 0/6 | — | No | 0 | none |
| 30 | 05, 09, 16, 18, 38, 55 | 2/6 | 05, 18 | No | 0 | none |

</details>

<details>
<summary>Draw #01439 — 2026-12-19 | actual: 02, 06, 09, 10, 27, 51 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-12-18T18:15:51.789601+00:00
- Actual main numbers: **02, 06, 09, 10, 27, 51**
- Actual special number: **14**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 16, 18, 34, 39, 41 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 18, 34, 39, 41, 55 | 0/6 | — | 0 | none |
| LogisticProbability | 08, 13, 16, 21, 22, 32 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 16, 18, 34, 39, 41 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 34, 39, 41, 55 | 0/6 | — | No | 0 | none |
| 2 | 08, 13, 16, 21, 22, 32 | 0/6 | — | No | 0 | none |
| 3 | 07, 16, 18, 34, 39, 41 | 0/6 | — | No | 0 | none |
| 4 | 05, 13, 14, 28, 34, 43 | 0/6 | — | Yes | 0 | none |
| 5 | 08, 28, 38, 39, 44, 50 | 0/6 | — | No | 0 | none |
| 6 | 18, 20, 23, 38, 43, 55 | 0/6 | — | No | 0 | none |
| 7 | 02, 20, 21, 25, 34, 44 | 1/6 | 02 | No | 0 | none |
| 8 | 03, 09, 13, 23, 25, 39 | 1/6 | 09 | No | 0 | none |
| 9 | 03, 07, 25, 27, 38, 40 | 1/6 | 27 | No | 0 | none |
| 10 | 21, 29, 39, 40, 43, 45 | 0/6 | — | No | 0 | none |
| 11 | 07, 08, 14, 21, 23, 45 | 0/6 | — | Yes | 0 | none |
| 12 | 09, 20, 22, 28, 34, 45 | 1/6 | 09 | No | 0 | none |
| 13 | 02, 05, 14, 22, 39, 55 | 1/6 | 02 | Yes | 0 | none |
| 14 | 07, 09, 29, 32, 50, 55 | 1/6 | 09 | No | 0 | none |
| 15 | 13, 18, 27, 41, 44, 45 | 1/6 | 27 | No | 0 | none |
| 16 | 05, 08, 25, 27, 34, 43 | 1/6 | 27 | No | 0 | none |
| 17 | 11, 16, 20, 27, 32, 39 | 1/6 | 27 | No | 0 | none |
| 18 | 02, 07, 16, 23, 28, 40 | 1/6 | 02 | No | 0 | none |
| 19 | 03, 11, 21, 28, 41, 55 | 0/6 | — | No | 0 | none |
| 20 | 02, 11, 13, 29, 34, 38 | 1/6 | 02 | No | 0 | none |
| 21 | 14, 18, 25, 28, 32, 39 | 0/6 | — | Yes | 0 | none |
| 22 | 03, 05, 07, 20, 21, 50 | 0/6 | — | No | 0 | none |
| 23 | 22, 23, 41, 43, 44, 50 | 0/6 | — | No | 0 | none |
| 24 | 03, 14, 16, 29, 34, 44 | 0/6 | — | Yes | 0 | none |
| 25 | 05, 13, 20, 39, 40, 50 | 0/6 | — | No | 0 | none |
| 26 | 05, 16, 25, 38, 45, 55 | 0/6 | — | No | 0 | none |
| 27 | 07, 08, 09, 38, 43, 44 | 1/6 | 09 | No | 0 | none |
| 28 | 07, 13, 20, 22, 25, 29 | 0/6 | — | No | 0 | none |
| 29 | 02, 07, 27, 32, 44, 45 | 2/6 | 02, 27 | No | 0 | none |
| 30 | 07, 11, 18, 22, 28, 43 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 34, 39, 41, 55 | 0/6 | — | No | 0 | none |
| 2 | 08, 13, 16, 21, 22, 32 | 0/6 | — | No | 0 | none |
| 3 | 07, 16, 18, 34, 39, 41 | 0/6 | — | No | 0 | none |
| 4 | 05, 13, 14, 28, 34, 43 | 0/6 | — | Yes | 0 | none |
| 5 | 08, 28, 38, 39, 44, 50 | 0/6 | — | No | 0 | none |
| 6 | 18, 20, 23, 38, 43, 55 | 0/6 | — | No | 0 | none |
| 7 | 02, 20, 21, 25, 34, 44 | 1/6 | 02 | No | 0 | none |
| 8 | 03, 09, 13, 23, 25, 39 | 1/6 | 09 | No | 0 | none |
| 9 | 03, 07, 25, 27, 38, 40 | 1/6 | 27 | No | 0 | none |
| 10 | 21, 29, 39, 40, 43, 45 | 0/6 | — | No | 0 | none |
| 11 | 07, 08, 14, 21, 23, 45 | 0/6 | — | Yes | 0 | none |
| 12 | 09, 20, 22, 28, 34, 45 | 1/6 | 09 | No | 0 | none |
| 13 | 02, 05, 14, 22, 39, 55 | 1/6 | 02 | Yes | 0 | none |
| 14 | 07, 09, 29, 32, 50, 55 | 1/6 | 09 | No | 0 | none |
| 15 | 13, 18, 27, 41, 44, 45 | 1/6 | 27 | No | 0 | none |
| 16 | 05, 08, 25, 27, 34, 43 | 1/6 | 27 | No | 0 | none |
| 17 | 11, 16, 20, 27, 32, 39 | 1/6 | 27 | No | 0 | none |
| 18 | 02, 07, 16, 23, 28, 40 | 1/6 | 02 | No | 0 | none |
| 19 | 03, 11, 21, 28, 41, 55 | 0/6 | — | No | 0 | none |
| 20 | 02, 11, 13, 29, 34, 38 | 1/6 | 02 | No | 0 | none |
| 21 | 14, 18, 25, 28, 32, 39 | 0/6 | — | Yes | 0 | none |
| 22 | 03, 05, 07, 20, 21, 50 | 0/6 | — | No | 0 | none |
| 23 | 22, 23, 41, 43, 44, 50 | 0/6 | — | No | 0 | none |
| 24 | 03, 14, 16, 29, 34, 44 | 0/6 | — | Yes | 0 | none |
| 25 | 05, 13, 20, 39, 40, 50 | 0/6 | — | No | 0 | none |
| 26 | 05, 16, 25, 38, 45, 55 | 0/6 | — | No | 0 | none |
| 27 | 07, 08, 09, 38, 43, 44 | 1/6 | 09 | No | 0 | none |
| 28 | 07, 13, 20, 22, 25, 29 | 0/6 | — | No | 0 | none |
| 29 | 02, 07, 27, 32, 44, 45 | 2/6 | 02, 27 | No | 0 | none |
| 30 | 07, 11, 18, 22, 28, 43 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01438 — 2026-12-17 | actual: 14, 23, 39, 44, 53, 55 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-12-15T16:58:03.436040+00:00
- Actual main numbers: **14, 23, 39, 44, 53, 55**
- Actual special number: **24**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 11, 16, 18, 34, 41 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 11, 18, 28, 34, 41 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 13, 16, 22, 32, 55 | 1/6 | 55 | 0 | none |
| RankEnsemble | 07, 11, 16, 18, 32, 41 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 16, 18, 34, 39, 41 | 1/6 | 39 | No | 0 | none |
| 2 | 07, 13, 16, 22, 32, 55 | 1/6 | 55 | No | 0 | none |
| 3 | 07, 11, 18, 28, 34, 41 | 0/6 | — | No | 0 | none |
| 4 | 05, 13, 20, 38, 41, 43 | 0/6 | — | No | 0 | none |
| 5 | 02, 03, 08, 18, 43, 50 | 0/6 | — | No | 0 | none |
| 6 | 09, 25, 34, 40, 43, 55 | 1/6 | 55 | No | 0 | none |
| 7 | 07, 21, 27, 38, 40, 45 | 0/6 | — | No | 0 | none |
| 8 | 03, 14, 21, 29, 41, 55 | 2/6 | 14, 55 | No | 0 | none |
| 9 | 03, 07, 09, 14, 36, 53 | 2/6 | 14, 53 | No | 0 | none |
| 10 | 02, 13, 14, 27, 34, 39 | 2/6 | 14, 39 | No | 0 | none |
| 11 | 22, 25, 41, 45, 50, 53 | 1/6 | 53 | No | 0 | none |
| 12 | 20, 25, 28, 29, 38, 39 | 1/6 | 39 | No | 0 | none |
| 13 | 03, 22, 28, 34, 36, 38 | 0/6 | — | No | 0 | none |
| 14 | 08, 11, 32, 36, 40, 41 | 0/6 | — | No | 0 | none |
| 15 | 05, 11, 16, 21, 22, 43 | 0/6 | — | No | 0 | none |
| 16 | 08, 16, 27, 28, 43, 53 | 1/6 | 53 | No | 0 | none |
| 17 | 09, 20, 21, 32, 34, 50 | 0/6 | — | No | 0 | none |
| 18 | 03, 13, 18, 20, 40, 53 | 1/6 | 53 | No | 0 | none |
| 19 | 02, 09, 16, 29, 38, 41 | 0/6 | — | No | 0 | none |
| 20 | 08, 13, 38, 39, 50, 55 | 2/6 | 39, 55 | No | 0 | none |
| 21 | 05, 08, 16, 29, 34, 45 | 0/6 | — | No | 0 | none |
| 22 | 14, 18, 32, 39, 43, 45 | 2/6 | 14, 39 | No | 0 | none |
| 23 | 02, 07, 20, 25, 36, 45 | 0/6 | — | No | 0 | none |
| 24 | 03, 05, 27, 39, 41, 55 | 2/6 | 39, 55 | No | 0 | none |
| 25 | 03, 07, 09, 27, 29, 32 | 0/6 | — | No | 0 | none |
| 26 | 11, 14, 16, 28, 40, 53 | 2/6 | 14, 53 | No | 0 | none |
| 27 | 02, 05, 07, 13, 28, 50 | 0/6 | — | No | 0 | none |
| 28 | 05, 11, 18, 25, 38, 55 | 1/6 | 55 | No | 0 | none |
| 29 | 07, 11, 20, 22, 39, 43 | 1/6 | 39 | No | 0 | none |
| 30 | 05, 18, 20, 28, 40, 50 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 16, 18, 34, 39, 41 | 1/6 | 39 | No | 0 | none |
| 2 | 07, 13, 16, 22, 32, 55 | 1/6 | 55 | No | 0 | none |
| 3 | 07, 11, 18, 28, 34, 41 | 0/6 | — | No | 0 | none |
| 4 | 05, 13, 20, 38, 41, 43 | 0/6 | — | No | 0 | none |
| 5 | 02, 03, 08, 18, 43, 50 | 0/6 | — | No | 0 | none |
| 6 | 09, 25, 34, 40, 43, 55 | 1/6 | 55 | No | 0 | none |
| 7 | 07, 21, 27, 38, 40, 45 | 0/6 | — | No | 0 | none |
| 8 | 03, 14, 21, 29, 41, 55 | 2/6 | 14, 55 | No | 0 | none |
| 9 | 03, 07, 09, 14, 36, 53 | 2/6 | 14, 53 | No | 0 | none |
| 10 | 02, 13, 14, 27, 34, 39 | 2/6 | 14, 39 | No | 0 | none |
| 11 | 22, 25, 41, 45, 50, 53 | 1/6 | 53 | No | 0 | none |
| 12 | 20, 25, 28, 29, 38, 39 | 1/6 | 39 | No | 0 | none |
| 13 | 03, 22, 28, 34, 36, 38 | 0/6 | — | No | 0 | none |
| 14 | 08, 11, 32, 36, 40, 41 | 0/6 | — | No | 0 | none |
| 15 | 05, 11, 16, 21, 22, 43 | 0/6 | — | No | 0 | none |
| 16 | 08, 16, 27, 28, 43, 53 | 1/6 | 53 | No | 0 | none |
| 17 | 09, 20, 21, 32, 34, 50 | 0/6 | — | No | 0 | none |
| 18 | 03, 13, 18, 20, 40, 53 | 1/6 | 53 | No | 0 | none |
| 19 | 02, 09, 16, 29, 38, 41 | 0/6 | — | No | 0 | none |
| 20 | 08, 13, 38, 39, 50, 55 | 2/6 | 39, 55 | No | 0 | none |
| 21 | 05, 08, 16, 29, 34, 45 | 0/6 | — | No | 0 | none |
| 22 | 14, 18, 32, 39, 43, 45 | 2/6 | 14, 39 | No | 0 | none |
| 23 | 02, 07, 20, 25, 36, 45 | 0/6 | — | No | 0 | none |
| 24 | 03, 05, 27, 39, 41, 55 | 2/6 | 39, 55 | No | 0 | none |
| 25 | 03, 07, 09, 27, 29, 32 | 0/6 | — | No | 0 | none |
| 26 | 11, 14, 16, 28, 40, 53 | 2/6 | 14, 53 | No | 0 | none |
| 27 | 02, 05, 07, 13, 28, 50 | 0/6 | — | No | 0 | none |
| 28 | 05, 11, 18, 25, 38, 55 | 1/6 | 55 | No | 0 | none |
| 29 | 07, 11, 20, 22, 39, 43 | 1/6 | 39 | No | 0 | none |
| 30 | 05, 18, 20, 28, 40, 50 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01437 — 2026-12-15 | actual: 04, 07, 12, 20, 34, 40 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-12-12T12:27:52.695667+00:00
- Actual main numbers: **04, 07, 12, 20, 34, 40**
- Actual special number: **39**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 11, 16, 18, 39, 41 | 1/6 | 07 | 0 | none |
| ExponentialDecay | 07, 11, 18, 28, 41, 43 | 1/6 | 07 | 0 | none |
| LogisticProbability | 07, 13, 16, 22, 32, 55 | 1/6 | 07 | 0 | none |
| RankEnsemble | 07, 11, 16, 18, 22, 41 | 1/6 | 07 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 16, 18, 28, 39, 41 | 1/6 | 07 | Yes | 0 | none |
| 2 | 07, 13, 16, 22, 32, 55 | 1/6 | 07 | No | 0 | none |
| 3 | 07, 11, 18, 28, 41, 43 | 1/6 | 07 | No | 0 | none |
| 4 | 05, 13, 34, 38, 41, 50 | 1/6 | 34 | No | 0 | none |
| 5 | 02, 03, 08, 13, 39, 43 | 0/6 | — | Yes | 0 | none |
| 6 | 03, 14, 21, 25, 41, 45 | 0/6 | — | No | 0 | none |
| 7 | 08, 09, 22, 27, 36, 41 | 0/6 | — | No | 0 | none |
| 8 | 02, 05, 09, 14, 18, 55 | 0/6 | — | No | 0 | none |
| 9 | 03, 07, 14, 27, 38, 42 | 1/6 | 07 | No | 0 | none |
| 10 | 02, 29, 32, 41, 42, 53 | 0/6 | — | No | 0 | none |
| 11 | 08, 18, 20, 25, 29, 38 | 1/6 | 20 | No | 0 | none |
| 12 | 05, 07, 08, 11, 21, 53 | 1/6 | 07 | No | 0 | none |
| 13 | 05, 16, 25, 36, 42, 43 | 0/6 | — | No | 0 | none |
| 14 | 09, 13, 20, 28, 42, 45 | 1/6 | 20 | No | 0 | none |
| 15 | 11, 36, 38, 39, 50, 55 | 0/6 | — | Yes | 0 | none |
| 16 | 11, 14, 16, 20, 34, 43 | 2/6 | 20, 34 | No | 0 | none |
| 17 | 13, 16, 18, 21, 27, 50 | 0/6 | — | No | 0 | none |
| 18 | 02, 07, 22, 25, 34, 50 | 2/6 | 07, 34 | No | 0 | none |
| 19 | 03, 05, 22, 28, 29, 39 | 0/6 | — | Yes | 0 | none |
| 20 | 22, 38, 41, 43, 45, 53 | 0/6 | — | No | 0 | none |
| 21 | 03, 18, 32, 34, 36, 45 | 1/6 | 34 | No | 0 | none |
| 22 | 07, 09, 21, 29, 43, 50 | 1/6 | 07 | No | 0 | none |
| 23 | 02, 16, 21, 28, 34, 38 | 1/6 | 34 | No | 0 | none |
| 24 | 05, 25, 27, 32, 39, 41 | 0/6 | — | Yes | 0 | none |
| 25 | 11, 18, 21, 22, 39, 42 | 0/6 | — | Yes | 0 | none |
| 26 | 07, 08, 14, 34, 39, 45 | 2/6 | 07, 34 | Yes | 0 | none |
| 27 | 13, 14, 29, 36, 41, 55 | 0/6 | — | No | 0 | none |
| 28 | 02, 03, 08, 20, 41, 50 | 1/6 | 20 | No | 0 | none |
| 29 | 09, 21, 34, 41, 42, 55 | 1/6 | 34 | No | 0 | none |
| 30 | 05, 14, 28, 32, 43, 50 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 16, 18, 28, 39, 41 | 1/6 | 07 | Yes | 0 | none |
| 2 | 07, 13, 16, 22, 32, 55 | 1/6 | 07 | No | 0 | none |
| 3 | 07, 11, 18, 28, 41, 43 | 1/6 | 07 | No | 0 | none |
| 4 | 05, 13, 34, 38, 41, 50 | 1/6 | 34 | No | 0 | none |
| 5 | 02, 03, 08, 13, 39, 43 | 0/6 | — | Yes | 0 | none |
| 6 | 03, 14, 21, 25, 41, 45 | 0/6 | — | No | 0 | none |
| 7 | 08, 09, 22, 27, 36, 41 | 0/6 | — | No | 0 | none |
| 8 | 02, 05, 09, 14, 18, 55 | 0/6 | — | No | 0 | none |
| 9 | 03, 07, 14, 27, 38, 42 | 1/6 | 07 | No | 0 | none |
| 10 | 02, 29, 32, 41, 42, 53 | 0/6 | — | No | 0 | none |
| 11 | 08, 18, 20, 25, 29, 38 | 1/6 | 20 | No | 0 | none |
| 12 | 05, 07, 08, 11, 21, 53 | 1/6 | 07 | No | 0 | none |
| 13 | 05, 16, 25, 36, 42, 43 | 0/6 | — | No | 0 | none |
| 14 | 09, 13, 20, 28, 42, 45 | 1/6 | 20 | No | 0 | none |
| 15 | 11, 36, 38, 39, 50, 55 | 0/6 | — | Yes | 0 | none |
| 16 | 11, 14, 16, 20, 34, 43 | 2/6 | 20, 34 | No | 0 | none |
| 17 | 13, 16, 18, 21, 27, 50 | 0/6 | — | No | 0 | none |
| 18 | 02, 07, 22, 25, 34, 50 | 2/6 | 07, 34 | No | 0 | none |
| 19 | 03, 05, 22, 28, 29, 39 | 0/6 | — | Yes | 0 | none |
| 20 | 22, 38, 41, 43, 45, 53 | 0/6 | — | No | 0 | none |
| 21 | 03, 18, 32, 34, 36, 45 | 1/6 | 34 | No | 0 | none |
| 22 | 07, 09, 21, 29, 43, 50 | 1/6 | 07 | No | 0 | none |
| 23 | 02, 16, 21, 28, 34, 38 | 1/6 | 34 | No | 0 | none |
| 24 | 05, 25, 27, 32, 39, 41 | 0/6 | — | Yes | 0 | none |
| 25 | 11, 18, 21, 22, 39, 42 | 0/6 | — | Yes | 0 | none |
| 26 | 07, 08, 14, 34, 39, 45 | 2/6 | 07, 34 | Yes | 0 | none |
| 27 | 13, 14, 29, 36, 41, 55 | 0/6 | — | No | 0 | none |
| 28 | 02, 03, 08, 20, 41, 50 | 1/6 | 20 | No | 0 | none |
| 29 | 09, 21, 34, 41, 42, 55 | 1/6 | 34 | No | 0 | none |
| 30 | 05, 14, 28, 32, 43, 50 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01436 — 2026-12-12 | actual: 03, 17, 39, 41, 42, 43 | ≥3-match tickets: 1 | payout: 50,000 VND</summary>

- Forecast generated (UTC): 2026-12-10T11:26:53.382889+00:00
- Actual main numbers: **03, 17, 39, 41, 42, 43**
- Actual special number: **49**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 11, 13, 16, 18, 41 | 1/6 | 41 | 0 | none |
| ExponentialDecay | 02, 07, 11, 18, 28, 50 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 16, 22, 32, 36, 55 | 0/6 | — | 0 | none |
| RankEnsemble | 02, 07, 11, 16, 18, 55 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 18, 28 | 0/6 | — | No | 0 | none |
| 2 | 07, 16, 22, 32, 36, 55 | 0/6 | — | No | 0 | none |
| 3 | 02, 07, 11, 18, 28, 50 | 0/6 | — | No | 0 | none |
| 4 | 05, 18, 34, 38, 41, 55 | 1/6 | 41 | No | 0 | none |
| 5 | 05, 08, 16, 25, 39, 45 | 1/6 | 39 | No | 0 | none |
| 6 | 09, 16, 21, 25, 38, 50 | 0/6 | — | No | 0 | none |
| 7 | 07, 14, 21, 27, 41, 43 | 2/6 | 41, 43 | No | 0 | none |
| 8 | 08, 18, 20, 21, 22, 44 | 0/6 | — | No | 0 | none |
| 9 | 25, 27, 28, 34, 36, 44 | 0/6 | — | No | 0 | none |
| 10 | 03, 07, 20, 24, 29, 38 | 1/6 | 03 | No | 0 | none |
| 11 | 09, 14, 18, 29, 36, 39 | 1/6 | 39 | No | 0 | none |
| 12 | 02, 05, 13, 16, 20, 27 | 0/6 | — | No | 0 | none |
| 13 | 08, 11, 13, 24, 36, 41 | 1/6 | 41 | No | 0 | none |
| 14 | 03, 05, 09, 22, 28, 43 | 2/6 | 03, 43 | No | 0 | none |
| 15 | 07, 09, 13, 34, 45, 55 | 0/6 | — | No | 0 | none |
| 16 | 02, 18, 24, 25, 32, 43 | 1/6 | 43 | No | 0 | none |
| 17 | 03, 16, 39, 41, 44, 50 | 3/6 | 03, 39, 41 | No | 50,000 | third |
| 18 | 11, 22, 27, 38, 39, 45 | 1/6 | 39 | No | 0 | none |
| 19 | 08, 14, 28, 32, 34, 38 | 0/6 | — | No | 0 | none |
| 20 | 05, 07, 14, 24, 44, 50 | 0/6 | — | No | 0 | none |
| 21 | 16, 18, 29, 34, 41, 45 | 1/6 | 41 | No | 0 | none |
| 22 | 03, 11, 14, 20, 25, 55 | 1/6 | 03 | No | 0 | none |
| 23 | 02, 20, 28, 39, 41, 55 | 2/6 | 39, 41 | No | 0 | none |
| 24 | 02, 03, 07, 21, 36, 38 | 1/6 | 03 | No | 0 | none |
| 25 | 08, 18, 27, 43, 50, 55 | 1/6 | 43 | No | 0 | none |
| 26 | 02, 08, 09, 11, 16, 34 | 0/6 | — | No | 0 | none |
| 27 | 13, 29, 38, 43, 44, 55 | 1/6 | 43 | No | 0 | none |
| 28 | 07, 09, 22, 25, 32, 41 | 1/6 | 41 | No | 0 | none |
| 29 | 07, 20, 34, 39, 43, 44 | 2/6 | 39, 43 | No | 0 | none |
| 30 | 05, 07, 08, 25, 27, 29 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 18, 28 | 0/6 | — | No | 0 | none |
| 2 | 07, 16, 22, 32, 36, 55 | 0/6 | — | No | 0 | none |
| 3 | 02, 07, 11, 18, 28, 50 | 0/6 | — | No | 0 | none |
| 4 | 05, 18, 34, 38, 41, 55 | 1/6 | 41 | No | 0 | none |
| 5 | 05, 08, 16, 25, 39, 45 | 1/6 | 39 | No | 0 | none |
| 6 | 09, 16, 21, 25, 38, 50 | 0/6 | — | No | 0 | none |
| 7 | 07, 14, 21, 27, 41, 43 | 2/6 | 41, 43 | No | 0 | none |
| 8 | 08, 18, 20, 21, 22, 44 | 0/6 | — | No | 0 | none |
| 9 | 25, 27, 28, 34, 36, 44 | 0/6 | — | No | 0 | none |
| 10 | 03, 07, 20, 24, 29, 38 | 1/6 | 03 | No | 0 | none |
| 11 | 09, 14, 18, 29, 36, 39 | 1/6 | 39 | No | 0 | none |
| 12 | 02, 05, 13, 16, 20, 27 | 0/6 | — | No | 0 | none |
| 13 | 08, 11, 13, 24, 36, 41 | 1/6 | 41 | No | 0 | none |
| 14 | 03, 05, 09, 22, 28, 43 | 2/6 | 03, 43 | No | 0 | none |
| 15 | 07, 09, 13, 34, 45, 55 | 0/6 | — | No | 0 | none |
| 16 | 02, 18, 24, 25, 32, 43 | 1/6 | 43 | No | 0 | none |
| 17 | 03, 16, 39, 41, 44, 50 | 3/6 | 03, 39, 41 | No | 50,000 | third |
| 18 | 11, 22, 27, 38, 39, 45 | 1/6 | 39 | No | 0 | none |
| 19 | 08, 14, 28, 32, 34, 38 | 0/6 | — | No | 0 | none |
| 20 | 05, 07, 14, 24, 44, 50 | 0/6 | — | No | 0 | none |
| 21 | 16, 18, 29, 34, 41, 45 | 1/6 | 41 | No | 0 | none |
| 22 | 03, 11, 14, 20, 25, 55 | 1/6 | 03 | No | 0 | none |
| 23 | 02, 20, 28, 39, 41, 55 | 2/6 | 39, 41 | No | 0 | none |
| 24 | 02, 03, 07, 21, 36, 38 | 1/6 | 03 | No | 0 | none |
| 25 | 08, 18, 27, 43, 50, 55 | 1/6 | 43 | No | 0 | none |
| 26 | 02, 08, 09, 11, 16, 34 | 0/6 | — | No | 0 | none |
| 27 | 13, 29, 38, 43, 44, 55 | 1/6 | 43 | No | 0 | none |
| 28 | 07, 09, 22, 25, 32, 41 | 1/6 | 41 | No | 0 | none |
| 29 | 07, 20, 34, 39, 43, 44 | 2/6 | 39, 43 | No | 0 | none |
| 30 | 05, 07, 08, 25, 27, 29 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01435 — 2026-12-10 | actual: 03, 16, 37, 41, 43, 54 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-12-10T04:23:40.172203+00:00
- Actual main numbers: **03, 16, 37, 41, 43, 54**
- Actual special number: **09**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 05, 07, 11, 13, 16, 18 | 1/6 | 16 | 0 | none |
| ExponentialDecay | 02, 07, 11, 18, 28, 50 | 0/6 | — | 0 | none |
| LogisticProbability | 16, 21, 22, 36, 38, 55 | 1/6 | 16 | 0 | none |
| RankEnsemble | 02, 07, 11, 18, 21, 55 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 18, 28, 38 | 0/6 | — | No | 0 | none |
| 2 | 16, 21, 22, 36, 38, 55 | 1/6 | 16 | No | 0 | none |
| 3 | 02, 07, 11, 18, 28, 50 | 0/6 | — | No | 0 | none |
| 4 | 05, 07, 08, 25, 34, 55 | 0/6 | — | No | 0 | none |
| 5 | 05, 13, 21, 39, 45, 50 | 0/6 | — | No | 0 | none |
| 6 | 09, 16, 18, 34, 41, 45 | 2/6 | 16, 41 | Yes | 0 | none |
| 7 | 07, 14, 21, 27, 41, 44 | 1/6 | 41 | No | 0 | none |
| 8 | 01, 07, 16, 20, 24, 39 | 1/6 | 16 | No | 0 | none |
| 9 | 05, 18, 20, 22, 23, 27 | 0/6 | — | No | 0 | none |
| 10 | 02, 13, 14, 22, 24, 34 | 0/6 | — | No | 0 | none |
| 11 | 05, 11, 16, 29, 32, 44 | 1/6 | 16 | No | 0 | none |
| 12 | 01, 27, 29, 34, 38, 50 | 0/6 | — | No | 0 | none |
| 13 | 01, 05, 09, 14, 28, 36 | 0/6 | — | Yes | 0 | none |
| 14 | 07, 08, 22, 32, 36, 45 | 0/6 | — | No | 0 | none |
| 15 | 02, 18, 25, 39, 44, 55 | 0/6 | — | No | 0 | none |
| 16 | 08, 11, 13, 20, 41, 55 | 1/6 | 41 | No | 0 | none |
| 17 | 02, 05, 24, 25, 38, 41 | 1/6 | 41 | No | 0 | none |
| 18 | 20, 21, 25, 28, 32, 34 | 0/6 | — | No | 0 | none |
| 19 | 07, 09, 13, 23, 25, 29 | 0/6 | — | Yes | 0 | none |
| 20 | 08, 18, 21, 24, 29, 36 | 0/6 | — | No | 0 | none |
| 21 | 11, 23, 34, 36, 38, 39 | 0/6 | — | No | 0 | none |
| 22 | 09, 24, 27, 28, 45, 55 | 0/6 | — | Yes | 0 | none |
| 23 | 07, 14, 20, 38, 45, 50 | 0/6 | — | No | 0 | none |
| 24 | 14, 18, 23, 32, 50, 55 | 0/6 | — | No | 0 | none |
| 25 | 02, 08, 13, 16, 27, 28 | 1/6 | 16 | No | 0 | none |
| 26 | 01, 02, 09, 11, 21, 22 | 0/6 | — | Yes | 0 | none |
| 27 | 05, 07, 16, 21, 34, 55 | 1/6 | 16 | No | 0 | none |
| 28 | 01, 13, 18, 25, 44, 45 | 0/6 | — | No | 0 | none |
| 29 | 02, 07, 29, 36, 39, 41 | 1/6 | 41 | No | 0 | none |
| 30 | 07, 09, 22, 23, 24, 44 | 0/6 | — | Yes | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 18, 28, 38 | 0/6 | — | No | 0 | none |
| 2 | 16, 21, 22, 36, 38, 55 | 1/6 | 16 | No | 0 | none |
| 3 | 02, 07, 11, 18, 28, 50 | 0/6 | — | No | 0 | none |
| 4 | 05, 07, 08, 25, 34, 55 | 0/6 | — | No | 0 | none |
| 5 | 05, 13, 21, 39, 45, 50 | 0/6 | — | No | 0 | none |
| 6 | 09, 16, 18, 34, 41, 45 | 2/6 | 16, 41 | Yes | 0 | none |
| 7 | 07, 14, 21, 27, 41, 44 | 1/6 | 41 | No | 0 | none |
| 8 | 01, 07, 16, 20, 24, 39 | 1/6 | 16 | No | 0 | none |
| 9 | 05, 18, 20, 22, 23, 27 | 0/6 | — | No | 0 | none |
| 10 | 02, 13, 14, 22, 24, 34 | 0/6 | — | No | 0 | none |
| 11 | 05, 11, 16, 29, 32, 44 | 1/6 | 16 | No | 0 | none |
| 12 | 01, 27, 29, 34, 38, 50 | 0/6 | — | No | 0 | none |
| 13 | 01, 05, 09, 14, 28, 36 | 0/6 | — | Yes | 0 | none |
| 14 | 07, 08, 22, 32, 36, 45 | 0/6 | — | No | 0 | none |
| 15 | 02, 18, 25, 39, 44, 55 | 0/6 | — | No | 0 | none |
| 16 | 08, 11, 13, 20, 41, 55 | 1/6 | 41 | No | 0 | none |
| 17 | 02, 05, 24, 25, 38, 41 | 1/6 | 41 | No | 0 | none |
| 18 | 20, 21, 25, 28, 32, 34 | 0/6 | — | No | 0 | none |
| 19 | 07, 09, 13, 23, 25, 29 | 0/6 | — | Yes | 0 | none |
| 20 | 08, 18, 21, 24, 29, 36 | 0/6 | — | No | 0 | none |
| 21 | 11, 23, 34, 36, 38, 39 | 0/6 | — | No | 0 | none |
| 22 | 09, 24, 27, 28, 45, 55 | 0/6 | — | Yes | 0 | none |
| 23 | 07, 14, 20, 38, 45, 50 | 0/6 | — | No | 0 | none |
| 24 | 14, 18, 23, 32, 50, 55 | 0/6 | — | No | 0 | none |
| 25 | 02, 08, 13, 16, 27, 28 | 1/6 | 16 | No | 0 | none |
| 26 | 01, 02, 09, 11, 21, 22 | 0/6 | — | Yes | 0 | none |
| 27 | 05, 07, 16, 21, 34, 55 | 1/6 | 16 | No | 0 | none |
| 28 | 01, 13, 18, 25, 44, 45 | 0/6 | — | No | 0 | none |
| 29 | 02, 07, 29, 36, 39, 41 | 1/6 | 41 | No | 0 | none |
| 30 | 07, 09, 22, 23, 24, 44 | 0/6 | — | Yes | 0 | none |

</details>

<details>
<summary>Draw #01434 — 2026-12-08 | actual: 02, 03, 05, 15, 34, 44 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-12-08T03:08:33.645546+00:00
- Actual main numbers: **02, 03, 05, 15, 34, 44**
- Actual special number: **29**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 08, 11, 13, 16, 18 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 11, 18, 28, 38, 50 | 0/6 | — | 0 | none |
| LogisticProbability | 05, 16, 21, 22, 36, 38 | 1/6 | 05 | 0 | none |
| RankEnsemble | 05, 07, 11, 18, 21, 22 | 1/6 | 05 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 18, 28, 38 | 0/6 | — | No | 0 | none |
| 2 | 05, 16, 21, 22, 36, 38 | 1/6 | 05 | No | 0 | none |
| 3 | 07, 08, 11, 13, 16, 18 | 0/6 | — | No | 0 | none |
| 4 | 11, 21, 25, 39, 50, 55 | 0/6 | — | No | 0 | none |
| 5 | 08, 09, 38, 41, 45, 55 | 0/6 | — | No | 0 | none |
| 6 | 16, 20, 27, 28, 45, 50 | 0/6 | — | No | 0 | none |
| 7 | 05, 07, 14, 24, 34, 45 | 2/6 | 05, 34 | No | 0 | none |
| 8 | 02, 07, 22, 27, 28, 53 | 1/6 | 02 | No | 0 | none |
| 9 | 02, 05, 18, 20, 23, 55 | 2/6 | 02, 05 | No | 0 | none |
| 10 | 01, 13, 14, 27, 36, 55 | 0/6 | — | No | 0 | none |
| 11 | 14, 23, 29, 38, 50, 53 | 0/6 | — | Yes | 0 | none |
| 12 | 07, 20, 29, 36, 41, 49 | 0/6 | — | Yes | 0 | none |
| 13 | 01, 18, 22, 25, 45, 49 | 0/6 | — | No | 0 | none |
| 14 | 02, 13, 21, 29, 39, 45 | 1/6 | 02 | Yes | 0 | none |
| 15 | 11, 22, 28, 29, 34, 55 | 1/6 | 34 | Yes | 0 | none |
| 16 | 08, 25, 27, 34, 38, 39 | 1/6 | 34 | No | 0 | none |
| 17 | 01, 08, 21, 23, 28, 55 | 0/6 | — | No | 0 | none |
| 18 | 09, 18, 24, 36, 39, 50 | 0/6 | — | No | 0 | none |
| 19 | 05, 13, 25, 28, 41, 50 | 1/6 | 05 | No | 0 | none |
| 20 | 09, 11, 14, 20, 21, 25 | 0/6 | — | No | 0 | none |
| 21 | 13, 20, 22, 24, 38, 39 | 0/6 | — | No | 0 | none |
| 22 | 07, 16, 38, 49, 53, 55 | 0/6 | — | No | 0 | none |
| 23 | 18, 21, 27, 34, 41, 53 | 1/6 | 34 | No | 0 | none |
| 24 | 01, 02, 11, 16, 41, 50 | 1/6 | 02 | No | 0 | none |
| 25 | 05, 07, 09, 14, 22, 50 | 1/6 | 05 | No | 0 | none |
| 26 | 14, 16, 18, 28, 39, 41 | 0/6 | — | No | 0 | none |
| 27 | 07, 23, 25, 34, 36, 45 | 1/6 | 34 | No | 0 | none |
| 28 | 01, 07, 20, 27, 29, 39 | 0/6 | — | Yes | 0 | none |
| 29 | 02, 07, 08, 24, 25, 41 | 1/6 | 02 | No | 0 | none |
| 30 | 09, 13, 16, 21, 23, 34 | 1/6 | 34 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 18, 28, 38 | 0/6 | — | No | 0 | none |
| 2 | 05, 16, 21, 22, 36, 38 | 1/6 | 05 | No | 0 | none |
| 3 | 07, 08, 11, 13, 16, 18 | 0/6 | — | No | 0 | none |
| 4 | 11, 21, 25, 39, 50, 55 | 0/6 | — | No | 0 | none |
| 5 | 08, 09, 38, 41, 45, 55 | 0/6 | — | No | 0 | none |
| 6 | 16, 20, 27, 28, 45, 50 | 0/6 | — | No | 0 | none |
| 7 | 05, 07, 14, 24, 34, 45 | 2/6 | 05, 34 | No | 0 | none |
| 8 | 02, 07, 22, 27, 28, 53 | 1/6 | 02 | No | 0 | none |
| 9 | 02, 05, 18, 20, 23, 55 | 2/6 | 02, 05 | No | 0 | none |
| 10 | 01, 13, 14, 27, 36, 55 | 0/6 | — | No | 0 | none |
| 11 | 14, 23, 29, 38, 50, 53 | 0/6 | — | Yes | 0 | none |
| 12 | 07, 20, 29, 36, 41, 49 | 0/6 | — | Yes | 0 | none |
| 13 | 01, 18, 22, 25, 45, 49 | 0/6 | — | No | 0 | none |
| 14 | 02, 13, 21, 29, 39, 45 | 1/6 | 02 | Yes | 0 | none |
| 15 | 11, 22, 28, 29, 34, 55 | 1/6 | 34 | Yes | 0 | none |
| 16 | 08, 25, 27, 34, 38, 39 | 1/6 | 34 | No | 0 | none |
| 17 | 01, 08, 21, 23, 28, 55 | 0/6 | — | No | 0 | none |
| 18 | 09, 18, 24, 36, 39, 50 | 0/6 | — | No | 0 | none |
| 19 | 05, 13, 25, 28, 41, 50 | 1/6 | 05 | No | 0 | none |
| 20 | 09, 11, 14, 20, 21, 25 | 0/6 | — | No | 0 | none |
| 21 | 13, 20, 22, 24, 38, 39 | 0/6 | — | No | 0 | none |
| 22 | 07, 16, 38, 49, 53, 55 | 0/6 | — | No | 0 | none |
| 23 | 18, 21, 27, 34, 41, 53 | 1/6 | 34 | No | 0 | none |
| 24 | 01, 02, 11, 16, 41, 50 | 1/6 | 02 | No | 0 | none |
| 25 | 05, 07, 09, 14, 22, 50 | 1/6 | 05 | No | 0 | none |
| 26 | 14, 16, 18, 28, 39, 41 | 0/6 | — | No | 0 | none |
| 27 | 07, 23, 25, 34, 36, 45 | 1/6 | 34 | No | 0 | none |
| 28 | 01, 07, 20, 27, 29, 39 | 0/6 | — | Yes | 0 | none |
| 29 | 02, 07, 08, 24, 25, 41 | 1/6 | 02 | No | 0 | none |
| 30 | 09, 13, 16, 21, 23, 34 | 1/6 | 34 | No | 0 | none |

</details>

<details>
<summary>Draw #01433 — 2026-12-05 | actual: 08, 11, 17, 21, 25, 50 | ≥3-match tickets: 1 | payout: 50,000 VND</summary>

- Forecast generated (UTC): 2026-12-03T16:01:31.159404+00:00
- Actual main numbers: **08, 11, 17, 21, 25, 50**
- Actual special number: **38**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 13, 16, 18, 38, 55 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 11, 13, 18, 28, 38 | 1/6 | 11 | 0 | none |
| LogisticProbability | 05, 21, 22, 32, 38, 53 | 1/6 | 21 | 0 | none |
| RankEnsemble | 05, 07, 11, 13, 18, 21 | 2/6 | 11, 21 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 13, 18, 28, 38, 55 | 0/6 | — | Yes | 0 | none |
| 2 | 05, 21, 22, 32, 38, 53 | 1/6 | 21 | Yes | 0 | none |
| 3 | 07, 13, 16, 18, 28, 38 | 0/6 | — | Yes | 0 | none |
| 4 | 07, 11, 20, 39, 41, 45 | 1/6 | 11 | No | 0 | none |
| 5 | 05, 09, 13, 27, 36, 39 | 0/6 | — | No | 0 | none |
| 6 | 07, 09, 14, 22, 34, 50 | 1/6 | 50 | No | 0 | none |
| 7 | 02, 08, 09, 24, 38, 45 | 1/6 | 08 | Yes | 0 | none |
| 8 | 01, 05, 07, 23, 24, 49 | 0/6 | — | No | 0 | none |
| 9 | 11, 18, 22, 24, 25, 27 | 2/6 | 11, 25 | No | 0 | none |
| 10 | 14, 23, 25, 38, 39, 55 | 1/6 | 25 | Yes | 0 | none |
| 11 | 01, 13, 21, 25, 34, 45 | 2/6 | 21, 25 | No | 0 | none |
| 12 | 07, 08, 16, 21, 36, 55 | 2/6 | 08, 21 | No | 0 | none |
| 13 | 02, 05, 11, 14, 16, 28 | 1/6 | 11 | No | 0 | none |
| 14 | 09, 18, 20, 21, 23, 41 | 1/6 | 21 | No | 0 | none |
| 15 | 11, 20, 34, 36, 38, 49 | 1/6 | 11 | Yes | 0 | none |
| 16 | 08, 13, 14, 22, 41, 49 | 1/6 | 08 | No | 0 | none |
| 17 | 02, 07, 20, 27, 50, 53 | 1/6 | 50 | No | 0 | none |
| 18 | 01, 20, 22, 28, 39, 55 | 0/6 | — | No | 0 | none |
| 19 | 05, 18, 32, 45, 50, 55 | 1/6 | 50 | No | 0 | none |
| 20 | 01, 16, 27, 38, 41, 50 | 1/6 | 50 | Yes | 0 | none |
| 21 | 08, 11, 13, 23, 50, 53 | 3/6 | 08, 11, 50 | No | 50,000 | third |
| 22 | 02, 07, 25, 32, 36, 41 | 1/6 | 25 | No | 0 | none |
| 23 | 22, 23, 27, 28, 36, 45 | 0/6 | — | No | 0 | none |
| 24 | 16, 18, 24, 34, 39, 53 | 0/6 | — | No | 0 | none |
| 25 | 02, 21, 38, 39, 49, 50 | 2/6 | 21, 50 | Yes | 0 | none |
| 26 | 13, 14, 16, 20, 24, 32 | 0/6 | — | No | 0 | none |
| 27 | 01, 07, 09, 14, 45, 53 | 0/6 | — | No | 0 | none |
| 28 | 05, 08, 27, 28, 34, 41 | 1/6 | 08 | No | 0 | none |
| 29 | 01, 11, 14, 18, 21, 36 | 2/6 | 11, 21 | No | 0 | none |
| 30 | 07, 08, 11, 27, 32, 39 | 2/6 | 08, 11 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 13, 18, 28, 38, 55 | 0/6 | — | Yes | 0 | none |
| 2 | 05, 21, 22, 32, 38, 53 | 1/6 | 21 | Yes | 0 | none |
| 3 | 07, 13, 16, 18, 28, 38 | 0/6 | — | Yes | 0 | none |
| 4 | 07, 11, 20, 39, 41, 45 | 1/6 | 11 | No | 0 | none |
| 5 | 05, 09, 13, 27, 36, 39 | 0/6 | — | No | 0 | none |
| 6 | 07, 09, 14, 22, 34, 50 | 1/6 | 50 | No | 0 | none |
| 7 | 02, 08, 09, 24, 38, 45 | 1/6 | 08 | Yes | 0 | none |
| 8 | 01, 05, 07, 23, 24, 49 | 0/6 | — | No | 0 | none |
| 9 | 11, 18, 22, 24, 25, 27 | 2/6 | 11, 25 | No | 0 | none |
| 10 | 14, 23, 25, 38, 39, 55 | 1/6 | 25 | Yes | 0 | none |
| 11 | 01, 13, 21, 25, 34, 45 | 2/6 | 21, 25 | No | 0 | none |
| 12 | 07, 08, 16, 21, 36, 55 | 2/6 | 08, 21 | No | 0 | none |
| 13 | 02, 05, 11, 14, 16, 28 | 1/6 | 11 | No | 0 | none |
| 14 | 09, 18, 20, 21, 23, 41 | 1/6 | 21 | No | 0 | none |
| 15 | 11, 20, 34, 36, 38, 49 | 1/6 | 11 | Yes | 0 | none |
| 16 | 08, 13, 14, 22, 41, 49 | 1/6 | 08 | No | 0 | none |
| 17 | 02, 07, 20, 27, 50, 53 | 1/6 | 50 | No | 0 | none |
| 18 | 01, 20, 22, 28, 39, 55 | 0/6 | — | No | 0 | none |
| 19 | 05, 18, 32, 45, 50, 55 | 1/6 | 50 | No | 0 | none |
| 20 | 01, 16, 27, 38, 41, 50 | 1/6 | 50 | Yes | 0 | none |
| 21 | 08, 11, 13, 23, 50, 53 | 3/6 | 08, 11, 50 | No | 50,000 | third |
| 22 | 02, 07, 25, 32, 36, 41 | 1/6 | 25 | No | 0 | none |
| 23 | 22, 23, 27, 28, 36, 45 | 0/6 | — | No | 0 | none |
| 24 | 16, 18, 24, 34, 39, 53 | 0/6 | — | No | 0 | none |
| 25 | 02, 21, 38, 39, 49, 50 | 2/6 | 21, 50 | Yes | 0 | none |
| 26 | 13, 14, 16, 20, 24, 32 | 0/6 | — | No | 0 | none |
| 27 | 01, 07, 09, 14, 45, 53 | 0/6 | — | No | 0 | none |
| 28 | 05, 08, 27, 28, 34, 41 | 1/6 | 08 | No | 0 | none |
| 29 | 01, 11, 14, 18, 21, 36 | 2/6 | 11, 21 | No | 0 | none |
| 30 | 07, 08, 11, 27, 32, 39 | 2/6 | 08, 11 | No | 0 | none |

</details>

<details>
<summary>Draw #01432 — 2026-12-03 | actual: 02, 08, 09, 11, 28, 37 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-12-01T12:02:34.083019+00:00
- Actual main numbers: **02, 08, 09, 11, 28, 37**
- Actual special number: **19**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 13, 16, 18, 38, 55 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 13, 18, 27, 38, 55 | 0/6 | — | 0 | none |
| LogisticProbability | 05, 16, 21, 22, 38, 39 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 13, 16, 18, 22, 39 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 13, 18, 38, 39, 55 | 0/6 | — | No | 0 | none |
| 2 | 05, 16, 21, 22, 38, 39 | 0/6 | — | No | 0 | none |
| 3 | 07, 13, 18, 27, 38, 55 | 0/6 | — | No | 0 | none |
| 4 | 13, 16, 20, 36, 41, 45 | 0/6 | — | No | 0 | none |
| 5 | 07, 14, 16, 24, 28, 34 | 1/6 | 28 | No | 0 | none |
| 6 | 01, 20, 23, 28, 38, 50 | 1/6 | 28 | No | 0 | none |
| 7 | 11, 14, 31, 38, 45, 49 | 1/6 | 11 | No | 0 | none |
| 8 | 01, 16, 18, 25, 49, 52 | 0/6 | — | No | 0 | none |
| 9 | 05, 11, 13, 28, 52, 53 | 2/6 | 11, 28 | No | 0 | none |
| 10 | 22, 25, 28, 31, 36, 55 | 1/6 | 28 | No | 0 | none |
| 11 | 05, 07, 09, 20, 40, 49 | 1/6 | 09 | No | 0 | none |
| 12 | 09, 25, 34, 38, 41, 53 | 1/6 | 09 | No | 0 | none |
| 13 | 18, 22, 34, 40, 45, 50 | 0/6 | — | No | 0 | none |
| 14 | 09, 13, 14, 22, 23, 27 | 1/6 | 09 | No | 0 | none |
| 15 | 09, 11, 16, 21, 50, 55 | 2/6 | 09, 11 | No | 0 | none |
| 16 | 01, 07, 21, 27, 36, 53 | 0/6 | — | No | 0 | none |
| 17 | 23, 24, 36, 38, 40, 52 | 0/6 | — | No | 0 | none |
| 18 | 14, 18, 20, 21, 24, 41 | 0/6 | — | No | 0 | none |
| 19 | 01, 13, 21, 31, 34, 39 | 0/6 | — | No | 0 | none |
| 20 | 01, 05, 24, 27, 45, 55 | 0/6 | — | No | 0 | none |
| 21 | 07, 11, 22, 23, 39, 41 | 1/6 | 11 | No | 0 | none |
| 22 | 16, 20, 27, 31, 38, 52 | 0/6 | — | No | 0 | none |
| 23 | 05, 14, 18, 36, 39, 50 | 0/6 | — | No | 0 | none |
| 24 | 13, 24, 25, 41, 49, 50 | 0/6 | — | No | 0 | none |
| 25 | 20, 34, 39, 49, 53, 55 | 0/6 | — | No | 0 | none |
| 26 | 07, 21, 28, 41, 45, 52 | 1/6 | 28 | No | 0 | none |
| 27 | 05, 11, 34, 36, 38, 41 | 1/6 | 11 | No | 0 | none |
| 28 | 09, 18, 24, 28, 31, 53 | 2/6 | 09, 28 | No | 0 | none |
| 29 | 13, 14, 16, 40, 45, 53 | 0/6 | — | No | 0 | none |
| 30 | 01, 14, 22, 40, 41, 55 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 13, 18, 38, 39, 55 | 0/6 | — | No | 0 | none |
| 2 | 05, 16, 21, 22, 38, 39 | 0/6 | — | No | 0 | none |
| 3 | 07, 13, 18, 27, 38, 55 | 0/6 | — | No | 0 | none |
| 4 | 13, 16, 20, 36, 41, 45 | 0/6 | — | No | 0 | none |
| 5 | 07, 14, 16, 24, 28, 34 | 1/6 | 28 | No | 0 | none |
| 6 | 01, 20, 23, 28, 38, 50 | 1/6 | 28 | No | 0 | none |
| 7 | 11, 14, 31, 38, 45, 49 | 1/6 | 11 | No | 0 | none |
| 8 | 01, 16, 18, 25, 49, 52 | 0/6 | — | No | 0 | none |
| 9 | 05, 11, 13, 28, 52, 53 | 2/6 | 11, 28 | No | 0 | none |
| 10 | 22, 25, 28, 31, 36, 55 | 1/6 | 28 | No | 0 | none |
| 11 | 05, 07, 09, 20, 40, 49 | 1/6 | 09 | No | 0 | none |
| 12 | 09, 25, 34, 38, 41, 53 | 1/6 | 09 | No | 0 | none |
| 13 | 18, 22, 34, 40, 45, 50 | 0/6 | — | No | 0 | none |
| 14 | 09, 13, 14, 22, 23, 27 | 1/6 | 09 | No | 0 | none |
| 15 | 09, 11, 16, 21, 50, 55 | 2/6 | 09, 11 | No | 0 | none |
| 16 | 01, 07, 21, 27, 36, 53 | 0/6 | — | No | 0 | none |
| 17 | 23, 24, 36, 38, 40, 52 | 0/6 | — | No | 0 | none |
| 18 | 14, 18, 20, 21, 24, 41 | 0/6 | — | No | 0 | none |
| 19 | 01, 13, 21, 31, 34, 39 | 0/6 | — | No | 0 | none |
| 20 | 01, 05, 24, 27, 45, 55 | 0/6 | — | No | 0 | none |
| 21 | 07, 11, 22, 23, 39, 41 | 1/6 | 11 | No | 0 | none |
| 22 | 16, 20, 27, 31, 38, 52 | 0/6 | — | No | 0 | none |
| 23 | 05, 14, 18, 36, 39, 50 | 0/6 | — | No | 0 | none |
| 24 | 13, 24, 25, 41, 49, 50 | 0/6 | — | No | 0 | none |
| 25 | 20, 34, 39, 49, 53, 55 | 0/6 | — | No | 0 | none |
| 26 | 07, 21, 28, 41, 45, 52 | 1/6 | 28 | No | 0 | none |
| 27 | 05, 11, 34, 36, 38, 41 | 1/6 | 11 | No | 0 | none |
| 28 | 09, 18, 24, 28, 31, 53 | 2/6 | 09, 28 | No | 0 | none |
| 29 | 13, 14, 16, 40, 45, 53 | 0/6 | — | No | 0 | none |
| 30 | 01, 14, 22, 40, 41, 55 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01431 — 2026-12-01 | actual: 13, 16, 38, 40, 49, 52 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-12-01T04:02:43.134374+00:00
- Actual main numbers: **13, 16, 38, 40, 49, 52**
- Actual special number: **30**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 18, 22, 39, 41, 55 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 18, 27, 28, 45, 55 | 0/6 | — | 0 | none |
| LogisticProbability | 05, 16, 20, 22, 26, 39 | 1/6 | 16 | 0 | none |
| RankEnsemble | 07, 18, 22, 27, 39, 55 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 18, 20, 39, 45, 55 | 0/6 | — | No | 0 | none |
| 2 | 05, 16, 20, 22, 26, 39 | 1/6 | 16 | No | 0 | none |
| 3 | 07, 18, 27, 28, 45, 55 | 0/6 | — | No | 0 | none |
| 4 | 07, 13, 22, 36, 38, 41 | 2/6 | 13, 38 | No | 0 | none |
| 5 | 05, 14, 24, 34, 41, 55 | 0/6 | — | No | 0 | none |
| 6 | 01, 14, 18, 21, 22, 50 | 0/6 | — | No | 0 | none |
| 7 | 05, 07, 11, 23, 25, 50 | 0/6 | — | No | 0 | none |
| 8 | 16, 21, 23, 31, 36, 55 | 1/6 | 16 | No | 0 | none |
| 9 | 09, 16, 18, 25, 41, 53 | 1/6 | 16 | No | 0 | none |
| 10 | 01, 07, 08, 16, 32, 34 | 1/6 | 16 | No | 0 | none |
| 11 | 13, 26, 32, 50, 53, 55 | 1/6 | 13 | No | 0 | none |
| 12 | 05, 08, 18, 27, 36, 38 | 1/6 | 38 | No | 0 | none |
| 13 | 11, 21, 27, 28, 39, 41 | 0/6 | — | No | 0 | none |
| 14 | 07, 09, 14, 26, 28, 31 | 0/6 | — | No | 0 | none |
| 15 | 20, 22, 25, 27, 34, 55 | 0/6 | — | No | 0 | none |
| 16 | 13, 18, 23, 24, 34, 39 | 1/6 | 13 | No | 0 | none |
| 17 | 07, 20, 21, 24, 38, 53 | 1/6 | 38 | No | 0 | none |
| 18 | 01, 09, 11, 38, 39, 55 | 1/6 | 38 | No | 0 | none |
| 19 | 14, 25, 32, 36, 39, 45 | 0/6 | — | No | 0 | none |
| 20 | 11, 13, 14, 18, 20, 31 | 1/6 | 13 | No | 0 | none |
| 21 | 07, 24, 27, 31, 39, 50 | 0/6 | — | No | 0 | none |
| 22 | 08, 22, 24, 28, 36, 55 | 0/6 | — | No | 0 | none |
| 23 | 01, 05, 13, 28, 45, 53 | 1/6 | 13 | No | 0 | none |
| 24 | 01, 18, 23, 26, 36, 41 | 0/6 | — | No | 0 | none |
| 25 | 05, 07, 09, 22, 23, 32 | 0/6 | — | No | 0 | none |
| 26 | 14, 16, 38, 41, 50, 55 | 2/6 | 16, 38 | No | 0 | none |
| 27 | 11, 22, 31, 34, 45, 53 | 0/6 | — | No | 0 | none |
| 28 | 18, 21, 28, 32, 34, 38 | 1/6 | 38 | No | 0 | none |
| 29 | 07, 08, 13, 21, 25, 41 | 1/6 | 13 | No | 0 | none |
| 30 | 07, 11, 16, 26, 34, 36 | 1/6 | 16 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 18, 20, 39, 45, 55 | 0/6 | — | No | 0 | none |
| 2 | 05, 16, 20, 22, 26, 39 | 1/6 | 16 | No | 0 | none |
| 3 | 07, 18, 27, 28, 45, 55 | 0/6 | — | No | 0 | none |
| 4 | 07, 13, 22, 36, 38, 41 | 2/6 | 13, 38 | No | 0 | none |
| 5 | 05, 14, 24, 34, 41, 55 | 0/6 | — | No | 0 | none |
| 6 | 01, 14, 18, 21, 22, 50 | 0/6 | — | No | 0 | none |
| 7 | 05, 07, 11, 23, 25, 50 | 0/6 | — | No | 0 | none |
| 8 | 16, 21, 23, 31, 36, 55 | 1/6 | 16 | No | 0 | none |
| 9 | 09, 16, 18, 25, 41, 53 | 1/6 | 16 | No | 0 | none |
| 10 | 01, 07, 08, 16, 32, 34 | 1/6 | 16 | No | 0 | none |
| 11 | 13, 26, 32, 50, 53, 55 | 1/6 | 13 | No | 0 | none |
| 12 | 05, 08, 18, 27, 36, 38 | 1/6 | 38 | No | 0 | none |
| 13 | 11, 21, 27, 28, 39, 41 | 0/6 | — | No | 0 | none |
| 14 | 07, 09, 14, 26, 28, 31 | 0/6 | — | No | 0 | none |
| 15 | 20, 22, 25, 27, 34, 55 | 0/6 | — | No | 0 | none |
| 16 | 13, 18, 23, 24, 34, 39 | 1/6 | 13 | No | 0 | none |
| 17 | 07, 20, 21, 24, 38, 53 | 1/6 | 38 | No | 0 | none |
| 18 | 01, 09, 11, 38, 39, 55 | 1/6 | 38 | No | 0 | none |
| 19 | 14, 25, 32, 36, 39, 45 | 0/6 | — | No | 0 | none |
| 20 | 11, 13, 14, 18, 20, 31 | 1/6 | 13 | No | 0 | none |
| 21 | 07, 24, 27, 31, 39, 50 | 0/6 | — | No | 0 | none |
| 22 | 08, 22, 24, 28, 36, 55 | 0/6 | — | No | 0 | none |
| 23 | 01, 05, 13, 28, 45, 53 | 1/6 | 13 | No | 0 | none |
| 24 | 01, 18, 23, 26, 36, 41 | 0/6 | — | No | 0 | none |
| 25 | 05, 07, 09, 22, 23, 32 | 0/6 | — | No | 0 | none |
| 26 | 14, 16, 38, 41, 50, 55 | 2/6 | 16, 38 | No | 0 | none |
| 27 | 11, 22, 31, 34, 45, 53 | 0/6 | — | No | 0 | none |
| 28 | 18, 21, 28, 32, 34, 38 | 1/6 | 38 | No | 0 | none |
| 29 | 07, 08, 13, 21, 25, 41 | 1/6 | 13 | No | 0 | none |
| 30 | 07, 11, 16, 26, 34, 36 | 1/6 | 16 | No | 0 | none |

</details>

<details>
<summary>Draw #01430 — 2026-11-28 | actual: 04, 27, 37, 39, 42, 49 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-11-27T22:13:32.578408+00:00
- Actual main numbers: **04, 27, 37, 39, 42, 49**
- Actual special number: **23**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 13, 18, 22, 41, 55 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 18, 28, 36, 45, 55 | 0/6 | — | 0 | none |
| LogisticProbability | 05, 16, 22, 26, 39, 53 | 1/6 | 39 | 0 | none |
| RankEnsemble | 07, 18, 22, 28, 39, 55 | 1/6 | 39 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 07, 18, 20, 45, 55 | 0/6 | — | No | 0 | none |
| 2 | 07, 13, 18, 22, 41, 55 | 0/6 | — | No | 0 | none |
| 3 | 05, 16, 22, 26, 39, 53 | 1/6 | 39 | No | 0 | none |
| 4 | 14, 28, 34, 36, 38, 55 | 0/6 | — | No | 0 | none |
| 5 | 01, 22, 24, 28, 45, 50 | 0/6 | — | No | 0 | none |
| 6 | 07, 11, 16, 21, 23, 28 | 0/6 | — | Yes | 0 | none |
| 7 | 18, 21, 24, 31, 38, 39 | 1/6 | 39 | No | 0 | none |
| 8 | 09, 16, 24, 25, 27, 55 | 1/6 | 27 | No | 0 | none |
| 9 | 07, 25, 33, 38, 50, 53 | 0/6 | — | No | 0 | none |
| 10 | 01, 16, 18, 29, 33, 36 | 0/6 | — | No | 0 | none |
| 11 | 20, 23, 29, 38, 39, 50 | 1/6 | 39 | Yes | 0 | none |
| 12 | 09, 11, 14, 39, 41, 45 | 1/6 | 39 | No | 0 | none |
| 13 | 07, 13, 24, 26, 29, 34 | 0/6 | — | No | 0 | none |
| 14 | 18, 20, 25, 26, 28, 41 | 0/6 | — | No | 0 | none |
| 15 | 01, 13, 14, 21, 53, 55 | 0/6 | — | No | 0 | none |
| 16 | 13, 16, 20, 31, 38, 45 | 0/6 | — | No | 0 | none |
| 17 | 01, 07, 27, 31, 36, 39 | 2/6 | 27, 39 | No | 0 | none |
| 18 | 05, 11, 18, 27, 34, 50 | 1/6 | 27 | No | 0 | none |
| 19 | 11, 26, 31, 33, 50, 55 | 0/6 | — | No | 0 | none |
| 20 | 05, 13, 23, 25, 36, 45 | 0/6 | — | Yes | 0 | none |
| 21 | 05, 07, 14, 20, 24, 33 | 0/6 | — | No | 0 | none |
| 22 | 09, 14, 18, 22, 23, 38 | 0/6 | — | Yes | 0 | none |
| 23 | 21, 33, 34, 41, 45, 55 | 0/6 | — | No | 0 | none |
| 24 | 07, 09, 28, 31, 34, 53 | 0/6 | — | No | 0 | none |
| 25 | 18, 27, 28, 29, 45, 53 | 1/6 | 27 | No | 0 | none |
| 26 | 01, 05, 11, 29, 38, 55 | 0/6 | — | No | 0 | none |
| 27 | 07, 21, 22, 36, 45, 50 | 0/6 | — | No | 0 | none |
| 28 | 23, 24, 28, 36, 39, 55 | 1/6 | 39 | Yes | 0 | none |
| 29 | 09, 16, 26, 31, 50, 55 | 0/6 | — | No | 0 | none |
| 30 | 20, 22, 25, 27, 53, 55 | 1/6 | 27 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 07, 18, 20, 45, 55 | 0/6 | — | No | 0 | none |
| 2 | 07, 13, 18, 22, 41, 55 | 0/6 | — | No | 0 | none |
| 3 | 05, 16, 22, 26, 39, 53 | 1/6 | 39 | No | 0 | none |
| 4 | 14, 28, 34, 36, 38, 55 | 0/6 | — | No | 0 | none |
| 5 | 01, 22, 24, 28, 45, 50 | 0/6 | — | No | 0 | none |
| 6 | 07, 11, 16, 21, 23, 28 | 0/6 | — | Yes | 0 | none |
| 7 | 18, 21, 24, 31, 38, 39 | 1/6 | 39 | No | 0 | none |
| 8 | 09, 16, 24, 25, 27, 55 | 1/6 | 27 | No | 0 | none |
| 9 | 07, 25, 33, 38, 50, 53 | 0/6 | — | No | 0 | none |
| 10 | 01, 16, 18, 29, 33, 36 | 0/6 | — | No | 0 | none |
| 11 | 20, 23, 29, 38, 39, 50 | 1/6 | 39 | Yes | 0 | none |
| 12 | 09, 11, 14, 39, 41, 45 | 1/6 | 39 | No | 0 | none |
| 13 | 07, 13, 24, 26, 29, 34 | 0/6 | — | No | 0 | none |
| 14 | 18, 20, 25, 26, 28, 41 | 0/6 | — | No | 0 | none |
| 15 | 01, 13, 14, 21, 53, 55 | 0/6 | — | No | 0 | none |
| 16 | 13, 16, 20, 31, 38, 45 | 0/6 | — | No | 0 | none |
| 17 | 01, 07, 27, 31, 36, 39 | 2/6 | 27, 39 | No | 0 | none |
| 18 | 05, 11, 18, 27, 34, 50 | 1/6 | 27 | No | 0 | none |
| 19 | 11, 26, 31, 33, 50, 55 | 0/6 | — | No | 0 | none |
| 20 | 05, 13, 23, 25, 36, 45 | 0/6 | — | Yes | 0 | none |
| 21 | 05, 07, 14, 20, 24, 33 | 0/6 | — | No | 0 | none |
| 22 | 09, 14, 18, 22, 23, 38 | 0/6 | — | Yes | 0 | none |
| 23 | 21, 33, 34, 41, 45, 55 | 0/6 | — | No | 0 | none |
| 24 | 07, 09, 28, 31, 34, 53 | 0/6 | — | No | 0 | none |
| 25 | 18, 27, 28, 29, 45, 53 | 1/6 | 27 | No | 0 | none |
| 26 | 01, 05, 11, 29, 38, 55 | 0/6 | — | No | 0 | none |
| 27 | 07, 21, 22, 36, 45, 50 | 0/6 | — | No | 0 | none |
| 28 | 23, 24, 28, 36, 39, 55 | 1/6 | 39 | Yes | 0 | none |
| 29 | 09, 16, 26, 31, 50, 55 | 0/6 | — | No | 0 | none |
| 30 | 20, 22, 25, 27, 53, 55 | 1/6 | 27 | No | 0 | none |

</details>

<details>
<summary>Draw #01429 — 2026-11-26 | actual: 14, 18, 24, 28, 34, 55 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-11-25T22:40:00.536619+00:00
- Actual main numbers: **14, 18, 24, 28, 34, 55**
- Actual special number: **32**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 05, 07, 13, 18, 22, 41 | 1/6 | 18 | 0 | none |
| ExponentialDecay | 07, 18, 20, 36, 38, 45 | 1/6 | 18 | 0 | none |
| LogisticProbability | 16, 22, 32, 38, 39, 53 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 18, 20, 22, 32, 39 | 1/6 | 18 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 18, 20, 22, 38, 45 | 1/6 | 18 | No | 0 | none |
| 2 | 05, 07, 13, 18, 22, 41 | 1/6 | 18 | No | 0 | none |
| 3 | 16, 22, 32, 38, 39, 53 | 0/6 | — | Yes | 0 | none |
| 4 | 01, 07, 16, 23, 50, 55 | 1/6 | 55 | No | 0 | none |
| 5 | 01, 20, 31, 36, 39, 41 | 0/6 | — | No | 0 | none |
| 6 | 18, 21, 25, 27, 39, 55 | 2/6 | 18, 55 | No | 0 | none |
| 7 | 01, 09, 11, 21, 22, 28 | 1/6 | 28 | No | 0 | none |
| 8 | 09, 18, 33, 34, 36, 53 | 2/6 | 18, 34 | No | 0 | none |
| 9 | 07, 14, 26, 29, 33, 39 | 1/6 | 14 | No | 0 | none |
| 10 | 01, 13, 27, 34, 38, 50 | 1/6 | 34 | No | 0 | none |
| 11 | 05, 11, 20, 29, 53, 55 | 1/6 | 55 | No | 0 | none |
| 12 | 11, 18, 23, 26, 31, 32 | 1/6 | 18 | Yes | 0 | none |
| 13 | 07, 13, 25, 27, 31, 53 | 0/6 | — | No | 0 | none |
| 14 | 09, 14, 38, 41, 45, 55 | 2/6 | 14, 55 | No | 0 | none |
| 15 | 13, 16, 20, 21, 23, 33 | 0/6 | — | No | 0 | none |
| 16 | 16, 18, 28, 29, 45, 50 | 2/6 | 18, 28 | No | 0 | none |
| 17 | 05, 09, 20, 27, 32, 45 | 0/6 | — | Yes | 0 | none |
| 18 | 05, 25, 26, 28, 36, 38 | 1/6 | 28 | No | 0 | none |
| 19 | 01, 05, 14, 18, 23, 25 | 2/6 | 14, 18 | No | 0 | none |
| 20 | 07, 11, 16, 25, 34, 41 | 1/6 | 34 | No | 0 | none |
| 21 | 21, 23, 29, 31, 38, 41 | 0/6 | — | No | 0 | none |
| 22 | 09, 20, 22, 25, 26, 50 | 0/6 | — | No | 0 | none |
| 23 | 11, 13, 18, 36, 38, 39 | 1/6 | 18 | No | 0 | none |
| 24 | 01, 07, 32, 33, 38, 55 | 1/6 | 55 | Yes | 0 | none |
| 25 | 05, 22, 23, 34, 39, 45 | 1/6 | 34 | No | 0 | none |
| 26 | 07, 14, 27, 28, 31, 36 | 2/6 | 14, 28 | No | 0 | none |
| 27 | 07, 21, 26, 39, 50, 53 | 0/6 | — | No | 0 | none |
| 28 | 07, 20, 23, 28, 29, 34 | 2/6 | 28, 34 | No | 0 | none |
| 29 | 18, 20, 27, 33, 41, 50 | 1/6 | 18 | No | 0 | none |
| 30 | 07, 11, 21, 32, 36, 45 | 0/6 | — | Yes | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 18, 20, 22, 38, 45 | 1/6 | 18 | No | 0 | none |
| 2 | 05, 07, 13, 18, 22, 41 | 1/6 | 18 | No | 0 | none |
| 3 | 16, 22, 32, 38, 39, 53 | 0/6 | — | Yes | 0 | none |
| 4 | 01, 07, 16, 23, 50, 55 | 1/6 | 55 | No | 0 | none |
| 5 | 01, 20, 31, 36, 39, 41 | 0/6 | — | No | 0 | none |
| 6 | 18, 21, 25, 27, 39, 55 | 2/6 | 18, 55 | No | 0 | none |
| 7 | 01, 09, 11, 21, 22, 28 | 1/6 | 28 | No | 0 | none |
| 8 | 09, 18, 33, 34, 36, 53 | 2/6 | 18, 34 | No | 0 | none |
| 9 | 07, 14, 26, 29, 33, 39 | 1/6 | 14 | No | 0 | none |
| 10 | 01, 13, 27, 34, 38, 50 | 1/6 | 34 | No | 0 | none |
| 11 | 05, 11, 20, 29, 53, 55 | 1/6 | 55 | No | 0 | none |
| 12 | 11, 18, 23, 26, 31, 32 | 1/6 | 18 | Yes | 0 | none |
| 13 | 07, 13, 25, 27, 31, 53 | 0/6 | — | No | 0 | none |
| 14 | 09, 14, 38, 41, 45, 55 | 2/6 | 14, 55 | No | 0 | none |
| 15 | 13, 16, 20, 21, 23, 33 | 0/6 | — | No | 0 | none |
| 16 | 16, 18, 28, 29, 45, 50 | 2/6 | 18, 28 | No | 0 | none |
| 17 | 05, 09, 20, 27, 32, 45 | 0/6 | — | Yes | 0 | none |
| 18 | 05, 25, 26, 28, 36, 38 | 1/6 | 28 | No | 0 | none |
| 19 | 01, 05, 14, 18, 23, 25 | 2/6 | 14, 18 | No | 0 | none |
| 20 | 07, 11, 16, 25, 34, 41 | 1/6 | 34 | No | 0 | none |
| 21 | 21, 23, 29, 31, 38, 41 | 0/6 | — | No | 0 | none |
| 22 | 09, 20, 22, 25, 26, 50 | 0/6 | — | No | 0 | none |
| 23 | 11, 13, 18, 36, 38, 39 | 1/6 | 18 | No | 0 | none |
| 24 | 01, 07, 32, 33, 38, 55 | 1/6 | 55 | Yes | 0 | none |
| 25 | 05, 22, 23, 34, 39, 45 | 1/6 | 34 | No | 0 | none |
| 26 | 07, 14, 27, 28, 31, 36 | 2/6 | 14, 28 | No | 0 | none |
| 27 | 07, 21, 26, 39, 50, 53 | 0/6 | — | No | 0 | none |
| 28 | 07, 20, 23, 28, 29, 34 | 2/6 | 28, 34 | No | 0 | none |
| 29 | 18, 20, 27, 33, 41, 50 | 1/6 | 18 | No | 0 | none |
| 30 | 07, 11, 21, 32, 36, 45 | 0/6 | — | Yes | 0 | none |

</details>

<details>
<summary>Draw #01428 — 2026-11-24 | actual: 36, 40, 43, 46, 50, 55 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-11-24T01:06:29.881609+00:00
- Actual main numbers: **36, 40, 43, 46, 50, 55**
- Actual special number: **15**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 05, 07, 13, 18, 22, 41 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 18, 20, 23, 38, 45 | 0/6 | — | 0 | none |
| LogisticProbability | 16, 22, 32, 38, 39, 53 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 18, 20, 22, 32, 39 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 18, 20, 38, 41, 45 | 0/6 | — | No | 0 | none |
| 2 | 05, 07, 13, 18, 22, 41 | 0/6 | — | No | 0 | none |
| 3 | 16, 22, 32, 38, 39, 53 | 0/6 | — | No | 0 | none |
| 4 | 01, 16, 23, 27, 31, 45 | 0/6 | — | No | 0 | none |
| 5 | 11, 18, 21, 23, 25, 39 | 0/6 | — | No | 0 | none |
| 6 | 01, 05, 09, 20, 28, 39 | 0/6 | — | No | 0 | none |
| 7 | 07, 26, 29, 36, 39, 55 | 2/6 | 36, 55 | No | 0 | none |
| 8 | 08, 09, 14, 16, 18, 29 | 0/6 | — | No | 0 | none |
| 9 | 07, 11, 28, 34, 44, 53 | 0/6 | — | No | 0 | none |
| 10 | 05, 13, 23, 29, 45, 53 | 0/6 | — | No | 0 | none |
| 11 | 01, 18, 26, 32, 34, 45 | 0/6 | — | No | 0 | none |
| 12 | 05, 14, 25, 27, 36, 38 | 1/6 | 36 | No | 0 | none |
| 13 | 08, 20, 21, 22, 31, 55 | 1/6 | 55 | No | 0 | none |
| 14 | 07, 09, 13, 25, 31, 32 | 0/6 | — | No | 0 | none |
| 15 | 13, 18, 27, 28, 38, 55 | 1/6 | 55 | No | 0 | none |
| 16 | 11, 13, 16, 20, 26, 41 | 0/6 | — | No | 0 | none |
| 17 | 07, 14, 21, 22, 28, 45 | 0/6 | — | No | 0 | none |
| 18 | 18, 20, 31, 36, 44, 53 | 1/6 | 36 | No | 0 | none |
| 19 | 09, 21, 23, 34, 38, 41 | 0/6 | — | No | 0 | none |
| 20 | 01, 05, 07, 08, 11, 38 | 0/6 | — | No | 0 | none |
| 21 | 16, 25, 41, 44, 45, 55 | 1/6 | 55 | No | 0 | none |
| 22 | 18, 22, 23, 26, 27, 44 | 0/6 | — | No | 0 | none |
| 23 | 11, 14, 20, 23, 32, 55 | 1/6 | 55 | No | 0 | none |
| 24 | 07, 20, 25, 27, 29, 34 | 0/6 | — | No | 0 | none |
| 25 | 09, 11, 27, 31, 39, 45 | 0/6 | — | No | 0 | none |
| 26 | 05, 16, 18, 21, 34, 36 | 1/6 | 36 | No | 0 | none |
| 27 | 22, 26, 28, 29, 31, 38 | 0/6 | — | No | 0 | none |
| 28 | 07, 08, 14, 23, 39, 44 | 0/6 | — | No | 0 | none |
| 29 | 07, 09, 16, 21, 26, 53 | 0/6 | — | No | 0 | none |
| 30 | 01, 07, 16, 32, 36, 55 | 2/6 | 36, 55 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 18, 20, 38, 41, 45 | 0/6 | — | No | 0 | none |
| 2 | 05, 07, 13, 18, 22, 41 | 0/6 | — | No | 0 | none |
| 3 | 16, 22, 32, 38, 39, 53 | 0/6 | — | No | 0 | none |
| 4 | 01, 16, 23, 27, 31, 45 | 0/6 | — | No | 0 | none |
| 5 | 11, 18, 21, 23, 25, 39 | 0/6 | — | No | 0 | none |
| 6 | 01, 05, 09, 20, 28, 39 | 0/6 | — | No | 0 | none |
| 7 | 07, 26, 29, 36, 39, 55 | 2/6 | 36, 55 | No | 0 | none |
| 8 | 08, 09, 14, 16, 18, 29 | 0/6 | — | No | 0 | none |
| 9 | 07, 11, 28, 34, 44, 53 | 0/6 | — | No | 0 | none |
| 10 | 05, 13, 23, 29, 45, 53 | 0/6 | — | No | 0 | none |
| 11 | 01, 18, 26, 32, 34, 45 | 0/6 | — | No | 0 | none |
| 12 | 05, 14, 25, 27, 36, 38 | 1/6 | 36 | No | 0 | none |
| 13 | 08, 20, 21, 22, 31, 55 | 1/6 | 55 | No | 0 | none |
| 14 | 07, 09, 13, 25, 31, 32 | 0/6 | — | No | 0 | none |
| 15 | 13, 18, 27, 28, 38, 55 | 1/6 | 55 | No | 0 | none |
| 16 | 11, 13, 16, 20, 26, 41 | 0/6 | — | No | 0 | none |
| 17 | 07, 14, 21, 22, 28, 45 | 0/6 | — | No | 0 | none |
| 18 | 18, 20, 31, 36, 44, 53 | 1/6 | 36 | No | 0 | none |
| 19 | 09, 21, 23, 34, 38, 41 | 0/6 | — | No | 0 | none |
| 20 | 01, 05, 07, 08, 11, 38 | 0/6 | — | No | 0 | none |
| 21 | 16, 25, 41, 44, 45, 55 | 1/6 | 55 | No | 0 | none |
| 22 | 18, 22, 23, 26, 27, 44 | 0/6 | — | No | 0 | none |
| 23 | 11, 14, 20, 23, 32, 55 | 1/6 | 55 | No | 0 | none |
| 24 | 07, 20, 25, 27, 29, 34 | 0/6 | — | No | 0 | none |
| 25 | 09, 11, 27, 31, 39, 45 | 0/6 | — | No | 0 | none |
| 26 | 05, 16, 18, 21, 34, 36 | 1/6 | 36 | No | 0 | none |
| 27 | 22, 26, 28, 29, 31, 38 | 0/6 | — | No | 0 | none |
| 28 | 07, 08, 14, 23, 39, 44 | 0/6 | — | No | 0 | none |
| 29 | 07, 09, 16, 21, 26, 53 | 0/6 | — | No | 0 | none |
| 30 | 01, 07, 16, 32, 36, 55 | 2/6 | 36, 55 | No | 0 | none |

</details>

<details>
<summary>Draw #01427 — 2026-11-21 | actual: 07, 29, 44, 45, 50, 54 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-11-20T21:25:53.725633+00:00
- Actual main numbers: **07, 29, 44, 45, 50, 54**
- Actual special number: **39**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 05, 07, 13, 18, 22, 41 | 1/6 | 07 | 0 | none |
| ExponentialDecay | 05, 07, 18, 20, 23, 38 | 1/6 | 07 | 0 | none |
| LogisticProbability | 16, 20, 22, 31, 32, 53 | 0/6 | — | 0 | none |
| RankEnsemble | 05, 07, 16, 18, 22, 32 | 1/6 | 07 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 07, 18, 20, 38, 41 | 1/6 | 07 | No | 0 | none |
| 2 | 16, 20, 22, 31, 32, 53 | 0/6 | — | No | 0 | none |
| 3 | 05, 07, 13, 18, 22, 41 | 1/6 | 07 | No | 0 | none |
| 4 | 01, 18, 23, 27, 31, 39 | 0/6 | — | Yes | 0 | none |
| 5 | 07, 11, 16, 23, 25, 45 | 2/6 | 07, 45 | No | 0 | none |
| 6 | 09, 11, 13, 28, 31, 38 | 0/6 | — | No | 0 | none |
| 7 | 09, 14, 16, 18, 21, 34 | 0/6 | — | No | 0 | none |
| 8 | 01, 07, 21, 28, 36, 53 | 1/6 | 07 | No | 0 | none |
| 9 | 13, 20, 23, 26, 34, 55 | 0/6 | — | No | 0 | none |
| 10 | 18, 24, 25, 26, 28, 32 | 0/6 | — | No | 0 | none |
| 11 | 07, 08, 09, 27, 29, 55 | 2/6 | 07, 29 | No | 0 | none |
| 12 | 08, 20, 21, 24, 39, 45 | 1/6 | 45 | Yes | 0 | none |
| 13 | 14, 22, 23, 29, 36, 38 | 1/6 | 29 | No | 0 | none |
| 14 | 11, 14, 18, 39, 53, 55 | 0/6 | — | Yes | 0 | none |
| 15 | 01, 07, 24, 31, 34, 38 | 1/6 | 07 | No | 0 | none |
| 16 | 01, 14, 20, 25, 27, 41 | 0/6 | — | No | 0 | none |
| 17 | 05, 16, 27, 28, 34, 39 | 0/6 | — | Yes | 0 | none |
| 18 | 13, 18, 27, 32, 36, 45 | 1/6 | 45 | No | 0 | none |
| 19 | 07, 09, 22, 25, 26, 39 | 1/6 | 07 | Yes | 0 | none |
| 20 | 05, 09, 11, 20, 24, 36 | 0/6 | — | No | 0 | none |
| 21 | 08, 16, 26, 38, 41, 53 | 0/6 | — | No | 0 | none |
| 22 | 18, 20, 22, 28, 29, 45 | 2/6 | 29, 45 | No | 0 | none |
| 23 | 07, 08, 13, 14, 31, 32 | 1/6 | 07 | No | 0 | none |
| 24 | 11, 21, 22, 27, 38, 55 | 0/6 | — | No | 0 | none |
| 25 | 01, 09, 21, 23, 32, 41 | 0/6 | — | No | 0 | none |
| 26 | 05, 21, 25, 29, 31, 53 | 1/6 | 29 | No | 0 | none |
| 27 | 08, 11, 18, 23, 25, 34 | 0/6 | — | No | 0 | none |
| 28 | 07, 16, 20, 36, 39, 55 | 1/6 | 07 | Yes | 0 | none |
| 29 | 01, 16, 18, 26, 29, 38 | 1/6 | 29 | No | 0 | none |
| 30 | 09, 18, 24, 31, 36, 55 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 07, 18, 20, 38, 41 | 1/6 | 07 | No | 0 | none |
| 2 | 16, 20, 22, 31, 32, 53 | 0/6 | — | No | 0 | none |
| 3 | 05, 07, 13, 18, 22, 41 | 1/6 | 07 | No | 0 | none |
| 4 | 01, 18, 23, 27, 31, 39 | 0/6 | — | Yes | 0 | none |
| 5 | 07, 11, 16, 23, 25, 45 | 2/6 | 07, 45 | No | 0 | none |
| 6 | 09, 11, 13, 28, 31, 38 | 0/6 | — | No | 0 | none |
| 7 | 09, 14, 16, 18, 21, 34 | 0/6 | — | No | 0 | none |
| 8 | 01, 07, 21, 28, 36, 53 | 1/6 | 07 | No | 0 | none |
| 9 | 13, 20, 23, 26, 34, 55 | 0/6 | — | No | 0 | none |
| 10 | 18, 24, 25, 26, 28, 32 | 0/6 | — | No | 0 | none |
| 11 | 07, 08, 09, 27, 29, 55 | 2/6 | 07, 29 | No | 0 | none |
| 12 | 08, 20, 21, 24, 39, 45 | 1/6 | 45 | Yes | 0 | none |
| 13 | 14, 22, 23, 29, 36, 38 | 1/6 | 29 | No | 0 | none |
| 14 | 11, 14, 18, 39, 53, 55 | 0/6 | — | Yes | 0 | none |
| 15 | 01, 07, 24, 31, 34, 38 | 1/6 | 07 | No | 0 | none |
| 16 | 01, 14, 20, 25, 27, 41 | 0/6 | — | No | 0 | none |
| 17 | 05, 16, 27, 28, 34, 39 | 0/6 | — | Yes | 0 | none |
| 18 | 13, 18, 27, 32, 36, 45 | 1/6 | 45 | No | 0 | none |
| 19 | 07, 09, 22, 25, 26, 39 | 1/6 | 07 | Yes | 0 | none |
| 20 | 05, 09, 11, 20, 24, 36 | 0/6 | — | No | 0 | none |
| 21 | 08, 16, 26, 38, 41, 53 | 0/6 | — | No | 0 | none |
| 22 | 18, 20, 22, 28, 29, 45 | 2/6 | 29, 45 | No | 0 | none |
| 23 | 07, 08, 13, 14, 31, 32 | 1/6 | 07 | No | 0 | none |
| 24 | 11, 21, 22, 27, 38, 55 | 0/6 | — | No | 0 | none |
| 25 | 01, 09, 21, 23, 32, 41 | 0/6 | — | No | 0 | none |
| 26 | 05, 21, 25, 29, 31, 53 | 1/6 | 29 | No | 0 | none |
| 27 | 08, 11, 18, 23, 25, 34 | 0/6 | — | No | 0 | none |
| 28 | 07, 16, 20, 36, 39, 55 | 1/6 | 07 | Yes | 0 | none |
| 29 | 01, 16, 18, 26, 29, 38 | 1/6 | 29 | No | 0 | none |
| 30 | 09, 18, 24, 31, 36, 55 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01426 — 2026-11-19 | actual: 03, 13, 21, 23, 38, 43 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-11-18T21:33:12.645058+00:00
- Actual main numbers: **03, 13, 21, 23, 38, 43**
- Actual special number: **16**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 05, 07, 16, 18, 22, 41 | 0/6 | — | 0 | none |
| ExponentialDecay | 01, 05, 07, 18, 20, 41 | 0/6 | — | 0 | none |
| LogisticProbability | 16, 22, 31, 32, 34, 55 | 0/6 | — | 0 | none |
| RankEnsemble | 01, 05, 07, 18, 22, 55 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 07, 18, 20, 22, 41 | 0/6 | — | No | 0 | none |
| 2 | 16, 22, 31, 32, 34, 55 | 0/6 | — | Yes | 0 | none |
| 3 | 01, 05, 07, 18, 20, 41 | 0/6 | — | No | 0 | none |
| 4 | 07, 11, 25, 27, 31, 39 | 0/6 | — | No | 0 | none |
| 5 | 09, 13, 18, 28, 31, 45 | 1/6 | 13 | No | 0 | none |
| 6 | 07, 14, 16, 36, 38, 45 | 1/6 | 38 | Yes | 0 | none |
| 7 | 08, 16, 18, 23, 24, 27 | 1/6 | 23 | Yes | 0 | none |
| 8 | 07, 21, 24, 28, 33, 55 | 1/6 | 21 | No | 0 | none |
| 9 | 18, 29, 33, 34, 38, 39 | 1/6 | 38 | No | 0 | none |
| 10 | 01, 02, 20, 24, 31, 38 | 1/6 | 38 | No | 0 | none |
| 11 | 02, 27, 29, 41, 45, 55 | 0/6 | — | No | 0 | none |
| 12 | 02, 07, 09, 11, 23, 34 | 1/6 | 23 | No | 0 | none |
| 13 | 01, 11, 14, 18, 25, 55 | 0/6 | — | No | 0 | none |
| 14 | 13, 16, 20, 21, 25, 39 | 2/6 | 13, 21 | Yes | 0 | none |
| 15 | 23, 25, 31, 33, 36, 41 | 1/6 | 23 | No | 0 | none |
| 16 | 01, 07, 08, 13, 29, 32 | 1/6 | 13 | No | 0 | none |
| 17 | 02, 18, 21, 22, 32, 36 | 1/6 | 21 | No | 0 | none |
| 18 | 14, 20, 27, 28, 34, 36 | 0/6 | — | No | 0 | none |
| 19 | 05, 08, 09, 14, 21, 31 | 1/6 | 21 | No | 0 | none |
| 20 | 11, 28, 32, 38, 39, 41 | 1/6 | 38 | No | 0 | none |
| 21 | 07, 09, 22, 25, 27, 38 | 1/6 | 38 | No | 0 | none |
| 22 | 11, 13, 16, 18, 33, 45 | 1/6 | 13 | Yes | 0 | none |
| 23 | 09, 20, 23, 32, 39, 45 | 1/6 | 23 | No | 0 | none |
| 24 | 05, 16, 22, 25, 28, 29 | 0/6 | — | Yes | 0 | none |
| 25 | 01, 09, 16, 24, 34, 41 | 0/6 | — | Yes | 0 | none |
| 26 | 07, 08, 31, 36, 39, 55 | 0/6 | — | No | 0 | none |
| 27 | 14, 18, 24, 27, 31, 32 | 0/6 | — | No | 0 | none |
| 28 | 08, 11, 20, 22, 24, 45 | 0/6 | — | No | 0 | none |
| 29 | 02, 07, 14, 16, 23, 28 | 1/6 | 23 | Yes | 0 | none |
| 30 | 07, 13, 21, 24, 29, 34 | 2/6 | 13, 21 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 07, 18, 20, 22, 41 | 0/6 | — | No | 0 | none |
| 2 | 16, 22, 31, 32, 34, 55 | 0/6 | — | Yes | 0 | none |
| 3 | 01, 05, 07, 18, 20, 41 | 0/6 | — | No | 0 | none |
| 4 | 07, 11, 25, 27, 31, 39 | 0/6 | — | No | 0 | none |
| 5 | 09, 13, 18, 28, 31, 45 | 1/6 | 13 | No | 0 | none |
| 6 | 07, 14, 16, 36, 38, 45 | 1/6 | 38 | Yes | 0 | none |
| 7 | 08, 16, 18, 23, 24, 27 | 1/6 | 23 | Yes | 0 | none |
| 8 | 07, 21, 24, 28, 33, 55 | 1/6 | 21 | No | 0 | none |
| 9 | 18, 29, 33, 34, 38, 39 | 1/6 | 38 | No | 0 | none |
| 10 | 01, 02, 20, 24, 31, 38 | 1/6 | 38 | No | 0 | none |
| 11 | 02, 27, 29, 41, 45, 55 | 0/6 | — | No | 0 | none |
| 12 | 02, 07, 09, 11, 23, 34 | 1/6 | 23 | No | 0 | none |
| 13 | 01, 11, 14, 18, 25, 55 | 0/6 | — | No | 0 | none |
| 14 | 13, 16, 20, 21, 25, 39 | 2/6 | 13, 21 | Yes | 0 | none |
| 15 | 23, 25, 31, 33, 36, 41 | 1/6 | 23 | No | 0 | none |
| 16 | 01, 07, 08, 13, 29, 32 | 1/6 | 13 | No | 0 | none |
| 17 | 02, 18, 21, 22, 32, 36 | 1/6 | 21 | No | 0 | none |
| 18 | 14, 20, 27, 28, 34, 36 | 0/6 | — | No | 0 | none |
| 19 | 05, 08, 09, 14, 21, 31 | 1/6 | 21 | No | 0 | none |
| 20 | 11, 28, 32, 38, 39, 41 | 1/6 | 38 | No | 0 | none |
| 21 | 07, 09, 22, 25, 27, 38 | 1/6 | 38 | No | 0 | none |
| 22 | 11, 13, 16, 18, 33, 45 | 1/6 | 13 | Yes | 0 | none |
| 23 | 09, 20, 23, 32, 39, 45 | 1/6 | 23 | No | 0 | none |
| 24 | 05, 16, 22, 25, 28, 29 | 0/6 | — | Yes | 0 | none |
| 25 | 01, 09, 16, 24, 34, 41 | 0/6 | — | Yes | 0 | none |
| 26 | 07, 08, 31, 36, 39, 55 | 0/6 | — | No | 0 | none |
| 27 | 14, 18, 24, 27, 31, 32 | 0/6 | — | No | 0 | none |
| 28 | 08, 11, 20, 22, 24, 45 | 0/6 | — | No | 0 | none |
| 29 | 02, 07, 14, 16, 23, 28 | 1/6 | 23 | Yes | 0 | none |
| 30 | 07, 13, 21, 24, 29, 34 | 2/6 | 13, 21 | No | 0 | none |

</details>

<details>
<summary>Draw #01425 — 2026-11-17 | actual: 06, 20, 36, 41, 49, 52 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-11-16T22:58:49.321536+00:00
- Actual main numbers: **06, 20, 36, 41, 49, 52**
- Actual special number: **34**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 05, 07, 11, 16, 18, 22 | 0/6 | — | 0 | none |
| ExponentialDecay | 01, 05, 07, 11, 18, 27 | 0/6 | — | 0 | none |
| LogisticProbability | 16, 22, 30, 31, 32, 55 | 0/6 | — | 0 | none |
| RankEnsemble | 01, 05, 07, 16, 18, 22 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 01, 05, 07, 18, 22, 31 | 0/6 | — | No | 0 | none |
| 2 | 05, 07, 11, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 3 | 16, 22, 30, 31, 32, 55 | 0/6 | — | No | 0 | none |
| 4 | 07, 14, 20, 25, 39, 45 | 1/6 | 20 | No | 0 | none |
| 5 | 09, 13, 18, 27, 28, 41 | 1/6 | 41 | No | 0 | none |
| 6 | 05, 09, 14, 34, 38, 55 | 0/6 | — | Yes | 0 | none |
| 7 | 18, 23, 24, 33, 38, 39 | 0/6 | — | No | 0 | none |
| 8 | 07, 08, 24, 28, 31, 32 | 0/6 | — | No | 0 | none |
| 9 | 02, 18, 25, 29, 53, 55 | 0/6 | — | No | 0 | none |
| 10 | 01, 13, 29, 30, 31, 33 | 0/6 | — | No | 0 | none |
| 11 | 02, 05, 08, 16, 27, 38 | 0/6 | — | No | 0 | none |
| 12 | 01, 14, 18, 32, 41, 45 | 1/6 | 41 | No | 0 | none |
| 13 | 02, 11, 20, 23, 31, 41 | 2/6 | 20, 41 | No | 0 | none |
| 14 | 05, 09, 11, 30, 39, 53 | 0/6 | — | No | 0 | none |
| 15 | 08, 13, 16, 18, 20, 34 | 1/6 | 20 | Yes | 0 | none |
| 16 | 09, 14, 16, 28, 31, 39 | 0/6 | — | No | 0 | none |
| 17 | 05, 25, 28, 33, 34, 45 | 0/6 | — | Yes | 0 | none |
| 18 | 09, 18, 20, 24, 25, 31 | 1/6 | 20 | No | 0 | none |
| 19 | 14, 22, 24, 27, 29, 41 | 1/6 | 41 | No | 0 | none |
| 20 | 07, 13, 23, 27, 45, 55 | 0/6 | — | No | 0 | none |
| 21 | 01, 05, 20, 28, 41, 55 | 2/6 | 20, 41 | No | 0 | none |
| 22 | 18, 27, 30, 32, 34, 39 | 0/6 | — | Yes | 0 | none |
| 23 | 01, 02, 13, 22, 25, 39 | 0/6 | — | No | 0 | none |
| 24 | 07, 08, 09, 25, 33, 41 | 1/6 | 41 | No | 0 | none |
| 25 | 07, 29, 32, 34, 38, 53 | 0/6 | — | Yes | 0 | none |
| 26 | 01, 02, 16, 24, 30, 45 | 0/6 | — | No | 0 | none |
| 27 | 07, 11, 18, 22, 28, 38 | 0/6 | — | No | 0 | none |
| 28 | 05, 13, 14, 23, 25, 31 | 0/6 | — | No | 0 | none |
| 29 | 01, 07, 09, 16, 27, 53 | 0/6 | — | No | 0 | none |
| 30 | 11, 31, 39, 41, 45, 55 | 1/6 | 41 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 01, 05, 07, 18, 22, 31 | 0/6 | — | No | 0 | none |
| 2 | 05, 07, 11, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 3 | 16, 22, 30, 31, 32, 55 | 0/6 | — | No | 0 | none |
| 4 | 07, 14, 20, 25, 39, 45 | 1/6 | 20 | No | 0 | none |
| 5 | 09, 13, 18, 27, 28, 41 | 1/6 | 41 | No | 0 | none |
| 6 | 05, 09, 14, 34, 38, 55 | 0/6 | — | Yes | 0 | none |
| 7 | 18, 23, 24, 33, 38, 39 | 0/6 | — | No | 0 | none |
| 8 | 07, 08, 24, 28, 31, 32 | 0/6 | — | No | 0 | none |
| 9 | 02, 18, 25, 29, 53, 55 | 0/6 | — | No | 0 | none |
| 10 | 01, 13, 29, 30, 31, 33 | 0/6 | — | No | 0 | none |
| 11 | 02, 05, 08, 16, 27, 38 | 0/6 | — | No | 0 | none |
| 12 | 01, 14, 18, 32, 41, 45 | 1/6 | 41 | No | 0 | none |
| 13 | 02, 11, 20, 23, 31, 41 | 2/6 | 20, 41 | No | 0 | none |
| 14 | 05, 09, 11, 30, 39, 53 | 0/6 | — | No | 0 | none |
| 15 | 08, 13, 16, 18, 20, 34 | 1/6 | 20 | Yes | 0 | none |
| 16 | 09, 14, 16, 28, 31, 39 | 0/6 | — | No | 0 | none |
| 17 | 05, 25, 28, 33, 34, 45 | 0/6 | — | Yes | 0 | none |
| 18 | 09, 18, 20, 24, 25, 31 | 1/6 | 20 | No | 0 | none |
| 19 | 14, 22, 24, 27, 29, 41 | 1/6 | 41 | No | 0 | none |
| 20 | 07, 13, 23, 27, 45, 55 | 0/6 | — | No | 0 | none |
| 21 | 01, 05, 20, 28, 41, 55 | 2/6 | 20, 41 | No | 0 | none |
| 22 | 18, 27, 30, 32, 34, 39 | 0/6 | — | Yes | 0 | none |
| 23 | 01, 02, 13, 22, 25, 39 | 0/6 | — | No | 0 | none |
| 24 | 07, 08, 09, 25, 33, 41 | 1/6 | 41 | No | 0 | none |
| 25 | 07, 29, 32, 34, 38, 53 | 0/6 | — | Yes | 0 | none |
| 26 | 01, 02, 16, 24, 30, 45 | 0/6 | — | No | 0 | none |
| 27 | 07, 11, 18, 22, 28, 38 | 0/6 | — | No | 0 | none |
| 28 | 05, 13, 14, 23, 25, 31 | 0/6 | — | No | 0 | none |
| 29 | 01, 07, 09, 16, 27, 53 | 0/6 | — | No | 0 | none |
| 30 | 11, 31, 39, 41, 45, 55 | 1/6 | 41 | No | 0 | none |

</details>

<details>
<summary>Draw #01424 — 2026-11-14 | actual: 05, 28, 36, 42, 45, 47 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-11-13T20:36:17.254419+00:00
- Actual main numbers: **05, 28, 36, 42, 45, 47**
- Actual special number: **51**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 01, 07, 11, 16, 18, 22 | 0/6 | — | 0 | none |
| ExponentialDecay | 08, 13, 22, 29, 34, 41 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 16, 22, 30, 32, 55 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 08, 13, 16, 18, 22 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 13, 16, 18, 22, 34, 41 | 0/6 | — | No | 0 | none |
| 2 | 01, 07, 11, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 3 | 08, 13, 22, 29, 34, 41 | 0/6 | — | No | 0 | none |
| 4 | 09, 22, 31, 38, 39, 55 | 0/6 | — | No | 0 | none |
| 5 | 07, 08, 20, 39, 51, 53 | 0/6 | — | Yes | 0 | none |
| 6 | 05, 14, 18, 29, 33, 39 | 1/6 | 05 | No | 0 | none |
| 7 | 05, 18, 27, 32, 43, 53 | 1/6 | 05 | No | 0 | none |
| 8 | 14, 20, 22, 24, 25, 30 | 0/6 | — | No | 0 | none |
| 9 | 01, 18, 33, 40, 45, 51 | 1/6 | 45 | Yes | 0 | none |
| 10 | 08, 14, 16, 31, 32, 45 | 1/6 | 45 | No | 0 | none |
| 11 | 05, 07, 24, 31, 40, 41 | 1/6 | 05 | No | 0 | none |
| 12 | 08, 09, 18, 30, 40, 43 | 0/6 | — | No | 0 | none |
| 13 | 07, 11, 29, 32, 41, 55 | 0/6 | — | No | 0 | none |
| 14 | 07, 27, 30, 33, 34, 38 | 0/6 | — | No | 0 | none |
| 15 | 01, 11, 13, 24, 39, 43 | 0/6 | — | No | 0 | none |
| 16 | 01, 09, 16, 25, 29, 53 | 0/6 | — | No | 0 | none |
| 17 | 01, 30, 32, 39, 41, 55 | 0/6 | — | No | 0 | none |
| 18 | 11, 18, 20, 31, 34, 53 | 0/6 | — | No | 0 | none |
| 19 | 05, 08, 16, 25, 38, 51 | 1/6 | 05 | Yes | 0 | none |
| 20 | 07, 09, 13, 14, 27, 51 | 0/6 | — | Yes | 0 | none |
| 21 | 16, 20, 27, 29, 39, 40 | 0/6 | — | No | 0 | none |
| 22 | 11, 14, 38, 41, 45, 53 | 1/6 | 45 | No | 0 | none |
| 23 | 09, 22, 24, 33, 39, 45 | 1/6 | 45 | No | 0 | none |
| 24 | 14, 20, 22, 27, 31, 43 | 0/6 | — | No | 0 | none |
| 25 | 22, 30, 40, 51, 53, 55 | 0/6 | — | Yes | 0 | none |
| 26 | 13, 18, 24, 32, 38, 51 | 0/6 | — | Yes | 0 | none |
| 27 | 05, 11, 16, 31, 34, 39 | 1/6 | 05 | No | 0 | none |
| 28 | 01, 08, 09, 20, 33, 41 | 0/6 | — | No | 0 | none |
| 29 | 07, 22, 29, 38, 43, 45 | 1/6 | 45 | No | 0 | none |
| 30 | 01, 08, 13, 29, 31, 55 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 13, 16, 18, 22, 34, 41 | 0/6 | — | No | 0 | none |
| 2 | 01, 07, 11, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 3 | 08, 13, 22, 29, 34, 41 | 0/6 | — | No | 0 | none |
| 4 | 09, 22, 31, 38, 39, 55 | 0/6 | — | No | 0 | none |
| 5 | 07, 08, 20, 39, 51, 53 | 0/6 | — | Yes | 0 | none |
| 6 | 05, 14, 18, 29, 33, 39 | 1/6 | 05 | No | 0 | none |
| 7 | 05, 18, 27, 32, 43, 53 | 1/6 | 05 | No | 0 | none |
| 8 | 14, 20, 22, 24, 25, 30 | 0/6 | — | No | 0 | none |
| 9 | 01, 18, 33, 40, 45, 51 | 1/6 | 45 | Yes | 0 | none |
| 10 | 08, 14, 16, 31, 32, 45 | 1/6 | 45 | No | 0 | none |
| 11 | 05, 07, 24, 31, 40, 41 | 1/6 | 05 | No | 0 | none |
| 12 | 08, 09, 18, 30, 40, 43 | 0/6 | — | No | 0 | none |
| 13 | 07, 11, 29, 32, 41, 55 | 0/6 | — | No | 0 | none |
| 14 | 07, 27, 30, 33, 34, 38 | 0/6 | — | No | 0 | none |
| 15 | 01, 11, 13, 24, 39, 43 | 0/6 | — | No | 0 | none |
| 16 | 01, 09, 16, 25, 29, 53 | 0/6 | — | No | 0 | none |
| 17 | 01, 30, 32, 39, 41, 55 | 0/6 | — | No | 0 | none |
| 18 | 11, 18, 20, 31, 34, 53 | 0/6 | — | No | 0 | none |
| 19 | 05, 08, 16, 25, 38, 51 | 1/6 | 05 | Yes | 0 | none |
| 20 | 07, 09, 13, 14, 27, 51 | 0/6 | — | Yes | 0 | none |
| 21 | 16, 20, 27, 29, 39, 40 | 0/6 | — | No | 0 | none |
| 22 | 11, 14, 38, 41, 45, 53 | 1/6 | 45 | No | 0 | none |
| 23 | 09, 22, 24, 33, 39, 45 | 1/6 | 45 | No | 0 | none |
| 24 | 14, 20, 22, 27, 31, 43 | 0/6 | — | No | 0 | none |
| 25 | 22, 30, 40, 51, 53, 55 | 0/6 | — | Yes | 0 | none |
| 26 | 13, 18, 24, 32, 38, 51 | 0/6 | — | Yes | 0 | none |
| 27 | 05, 11, 16, 31, 34, 39 | 1/6 | 05 | No | 0 | none |
| 28 | 01, 08, 09, 20, 33, 41 | 0/6 | — | No | 0 | none |
| 29 | 07, 22, 29, 38, 43, 45 | 1/6 | 45 | No | 0 | none |
| 30 | 01, 08, 13, 29, 31, 55 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01423 — 2026-11-12 | actual: 17, 25, 33, 34, 35, 36 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-11-11T20:19:42.609601+00:00
- Actual main numbers: **17, 25, 33, 34, 35, 36**
- Actual special number: **48**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 01, 07, 11, 16, 18, 22 | 0/6 | — | 0 | none |
| ExponentialDecay | 08, 13, 22, 29, 34, 41 | 1/6 | 34 | 0 | none |
| LogisticProbability | 07, 16, 22, 30, 32, 53 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 08, 13, 16, 18, 22 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 08, 13, 16, 22, 39, 41 | 0/6 | — | No | 0 | none |
| 2 | 01, 07, 11, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 3 | 08, 13, 22, 29, 34, 41 | 1/6 | 34 | No | 0 | none |
| 4 | 09, 13, 20, 31, 38, 53 | 0/6 | — | No | 0 | none |
| 5 | 05, 07, 14, 31, 41, 51 | 0/6 | — | No | 0 | none |
| 6 | 07, 32, 34, 39, 53, 55 | 1/6 | 34 | No | 0 | none |
| 7 | 09, 22, 24, 27, 32, 43 | 0/6 | — | No | 0 | none |
| 8 | 21, 22, 30, 40, 51, 55 | 0/6 | — | No | 0 | none |
| 9 | 14, 16, 30, 33, 34, 38 | 2/6 | 33, 34 | No | 0 | none |
| 10 | 09, 16, 21, 32, 41, 45 | 0/6 | — | No | 0 | none |
| 11 | 05, 18, 29, 33, 39, 45 | 1/6 | 33 | No | 0 | none |
| 12 | 16, 18, 29, 31, 43, 55 | 0/6 | — | No | 0 | none |
| 13 | 07, 13, 20, 27, 33, 40 | 1/6 | 33 | No | 0 | none |
| 14 | 01, 08, 43, 45, 51, 53 | 0/6 | — | No | 0 | none |
| 15 | 01, 11, 27, 38, 41, 55 | 0/6 | — | No | 0 | none |
| 16 | 05, 08, 18, 20, 24, 34 | 1/6 | 34 | No | 0 | none |
| 17 | 09, 16, 24, 27, 39, 51 | 0/6 | — | No | 0 | none |
| 18 | 05, 11, 13, 30, 31, 32 | 0/6 | — | No | 0 | none |
| 19 | 11, 24, 29, 40, 41, 53 | 0/6 | — | No | 0 | none |
| 20 | 07, 08, 21, 24, 38, 39 | 0/6 | — | No | 0 | none |
| 21 | 01, 07, 08, 09, 30, 43 | 0/6 | — | No | 0 | none |
| 22 | 01, 05, 13, 16, 21, 53 | 0/6 | — | No | 0 | none |
| 23 | 18, 20, 30, 39, 41, 43 | 0/6 | — | No | 0 | none |
| 24 | 08, 09, 11, 14, 18, 40 | 0/6 | — | No | 0 | none |
| 25 | 11, 22, 32, 33, 38, 51 | 1/6 | 33 | No | 0 | none |
| 26 | 14, 21, 22, 27, 31, 53 | 0/6 | — | No | 0 | none |
| 27 | 09, 22, 31, 40, 45, 55 | 0/6 | — | No | 0 | none |
| 28 | 08, 16, 20, 29, 31, 32 | 0/6 | — | No | 0 | none |
| 29 | 07, 13, 18, 22, 38, 41 | 0/6 | — | No | 0 | none |
| 30 | 01, 14, 22, 29, 34, 39 | 1/6 | 34 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 08, 13, 16, 22, 39, 41 | 0/6 | — | No | 0 | none |
| 2 | 01, 07, 11, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 3 | 08, 13, 22, 29, 34, 41 | 1/6 | 34 | No | 0 | none |
| 4 | 09, 13, 20, 31, 38, 53 | 0/6 | — | No | 0 | none |
| 5 | 05, 07, 14, 31, 41, 51 | 0/6 | — | No | 0 | none |
| 6 | 07, 32, 34, 39, 53, 55 | 1/6 | 34 | No | 0 | none |
| 7 | 09, 22, 24, 27, 32, 43 | 0/6 | — | No | 0 | none |
| 8 | 21, 22, 30, 40, 51, 55 | 0/6 | — | No | 0 | none |
| 9 | 14, 16, 30, 33, 34, 38 | 2/6 | 33, 34 | No | 0 | none |
| 10 | 09, 16, 21, 32, 41, 45 | 0/6 | — | No | 0 | none |
| 11 | 05, 18, 29, 33, 39, 45 | 1/6 | 33 | No | 0 | none |
| 12 | 16, 18, 29, 31, 43, 55 | 0/6 | — | No | 0 | none |
| 13 | 07, 13, 20, 27, 33, 40 | 1/6 | 33 | No | 0 | none |
| 14 | 01, 08, 43, 45, 51, 53 | 0/6 | — | No | 0 | none |
| 15 | 01, 11, 27, 38, 41, 55 | 0/6 | — | No | 0 | none |
| 16 | 05, 08, 18, 20, 24, 34 | 1/6 | 34 | No | 0 | none |
| 17 | 09, 16, 24, 27, 39, 51 | 0/6 | — | No | 0 | none |
| 18 | 05, 11, 13, 30, 31, 32 | 0/6 | — | No | 0 | none |
| 19 | 11, 24, 29, 40, 41, 53 | 0/6 | — | No | 0 | none |
| 20 | 07, 08, 21, 24, 38, 39 | 0/6 | — | No | 0 | none |
| 21 | 01, 07, 08, 09, 30, 43 | 0/6 | — | No | 0 | none |
| 22 | 01, 05, 13, 16, 21, 53 | 0/6 | — | No | 0 | none |
| 23 | 18, 20, 30, 39, 41, 43 | 0/6 | — | No | 0 | none |
| 24 | 08, 09, 11, 14, 18, 40 | 0/6 | — | No | 0 | none |
| 25 | 11, 22, 32, 33, 38, 51 | 1/6 | 33 | No | 0 | none |
| 26 | 14, 21, 22, 27, 31, 53 | 0/6 | — | No | 0 | none |
| 27 | 09, 22, 31, 40, 45, 55 | 0/6 | — | No | 0 | none |
| 28 | 08, 16, 20, 29, 31, 32 | 0/6 | — | No | 0 | none |
| 29 | 07, 13, 18, 22, 38, 41 | 0/6 | — | No | 0 | none |
| 30 | 01, 14, 22, 29, 34, 39 | 1/6 | 34 | No | 0 | none |

</details>

<details>
<summary>Draw #01422 — 2026-11-10 | actual: 01, 02, 21, 38, 39, 51 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-11-09T23:05:22.012978+00:00
- Actual main numbers: **01, 02, 21, 38, 39, 51**
- Actual special number: **12**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 11, 16, 18, 22, 41 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 11, 18, 22, 27, 31 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 14, 16, 22, 32, 53 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 11, 14, 16, 18, 22 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 16, 18, 22, 31 | 0/6 | — | No | 0 | none |
| 2 | 07, 14, 18, 22, 27, 31 | 0/6 | — | No | 0 | none |
| 3 | 05, 07, 09, 13, 24, 41 | 0/6 | — | No | 0 | none |
| 4 | 08, 13, 20, 22, 23, 55 | 0/6 | — | No | 0 | none |
| 5 | 01, 16, 27, 41, 53, 55 | 1/6 | 01 | No | 0 | none |
| 6 | 13, 18, 25, 32, 39, 53 | 1/6 | 39 | No | 0 | none |
| 7 | 01, 07, 20, 39, 45, 50 | 2/6 | 01, 39 | No | 0 | none |
| 8 | 07, 08, 21, 30, 34, 53 | 1/6 | 21 | No | 0 | none |
| 9 | 01, 09, 22, 25, 28, 38 | 2/6 | 01, 38 | No | 0 | none |
| 10 | 18, 23, 28, 30, 41, 45 | 0/6 | — | No | 0 | none |
| 11 | 07, 11, 26, 32, 38, 55 | 1/6 | 38 | No | 0 | none |
| 12 | 05, 14, 22, 26, 45, 53 | 0/6 | — | No | 0 | none |
| 13 | 01, 11, 13, 14, 21, 31 | 2/6 | 01, 21 | No | 0 | none |
| 14 | 09, 14, 16, 20, 32, 34 | 0/6 | — | No | 0 | none |
| 15 | 01, 05, 08, 16, 18, 24 | 1/6 | 01 | No | 0 | none |
| 16 | 07, 16, 23, 25, 27, 50 | 0/6 | — | No | 0 | none |
| 17 | 11, 21, 22, 24, 39, 41 | 2/6 | 21, 39 | No | 0 | none |
| 18 | 05, 09, 30, 31, 39, 55 | 1/6 | 39 | No | 0 | none |
| 19 | 09, 18, 21, 26, 27, 50 | 1/6 | 21 | No | 0 | none |
| 20 | 07, 13, 14, 24, 28, 55 | 0/6 | — | No | 0 | none |
| 21 | 22, 24, 30, 32, 34, 50 | 0/6 | — | No | 0 | none |
| 22 | 08, 20, 25, 26, 31, 41 | 0/6 | — | No | 0 | none |
| 23 | 05, 11, 18, 20, 34, 38 | 1/6 | 38 | No | 0 | none |
| 24 | 05, 07, 21, 23, 32, 41 | 1/6 | 21 | No | 0 | none |
| 25 | 08, 13, 16, 22, 38, 45 | 1/6 | 38 | No | 0 | none |
| 26 | 23, 24, 27, 31, 38, 53 | 1/6 | 38 | No | 0 | none |
| 27 | 18, 21, 24, 25, 45, 55 | 1/6 | 21 | No | 0 | none |
| 28 | 07, 08, 09, 28, 39, 53 | 1/6 | 39 | No | 0 | none |
| 29 | 01, 07, 20, 25, 26, 30 | 1/6 | 01 | No | 0 | none |
| 30 | 16, 31, 34, 38, 41, 45 | 1/6 | 38 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 16, 18, 22, 31 | 0/6 | — | No | 0 | none |
| 2 | 07, 14, 18, 22, 27, 31 | 0/6 | — | No | 0 | none |
| 3 | 05, 07, 09, 13, 24, 41 | 0/6 | — | No | 0 | none |
| 4 | 08, 13, 20, 22, 23, 55 | 0/6 | — | No | 0 | none |
| 5 | 01, 16, 27, 41, 53, 55 | 1/6 | 01 | No | 0 | none |
| 6 | 13, 18, 25, 32, 39, 53 | 1/6 | 39 | No | 0 | none |
| 7 | 01, 07, 20, 39, 45, 50 | 2/6 | 01, 39 | No | 0 | none |
| 8 | 07, 08, 21, 30, 34, 53 | 1/6 | 21 | No | 0 | none |
| 9 | 01, 09, 22, 25, 28, 38 | 2/6 | 01, 38 | No | 0 | none |
| 10 | 18, 23, 28, 30, 41, 45 | 0/6 | — | No | 0 | none |
| 11 | 07, 11, 26, 32, 38, 55 | 1/6 | 38 | No | 0 | none |
| 12 | 05, 14, 22, 26, 45, 53 | 0/6 | — | No | 0 | none |
| 13 | 01, 11, 13, 14, 21, 31 | 2/6 | 01, 21 | No | 0 | none |
| 14 | 09, 14, 16, 20, 32, 34 | 0/6 | — | No | 0 | none |
| 15 | 01, 05, 08, 16, 18, 24 | 1/6 | 01 | No | 0 | none |
| 16 | 07, 16, 23, 25, 27, 50 | 0/6 | — | No | 0 | none |
| 17 | 11, 21, 22, 24, 39, 41 | 2/6 | 21, 39 | No | 0 | none |
| 18 | 05, 09, 30, 31, 39, 55 | 1/6 | 39 | No | 0 | none |
| 19 | 09, 18, 21, 26, 27, 50 | 1/6 | 21 | No | 0 | none |
| 20 | 07, 13, 14, 24, 28, 55 | 0/6 | — | No | 0 | none |
| 21 | 22, 24, 30, 32, 34, 50 | 0/6 | — | No | 0 | none |
| 22 | 08, 20, 25, 26, 31, 41 | 0/6 | — | No | 0 | none |
| 23 | 05, 11, 18, 20, 34, 38 | 1/6 | 38 | No | 0 | none |
| 24 | 05, 07, 21, 23, 32, 41 | 1/6 | 21 | No | 0 | none |
| 25 | 08, 13, 16, 22, 38, 45 | 1/6 | 38 | No | 0 | none |
| 26 | 23, 24, 27, 31, 38, 53 | 1/6 | 38 | No | 0 | none |
| 27 | 18, 21, 24, 25, 45, 55 | 1/6 | 21 | No | 0 | none |
| 28 | 07, 08, 09, 28, 39, 53 | 1/6 | 39 | No | 0 | none |
| 29 | 01, 07, 20, 25, 26, 30 | 1/6 | 01 | No | 0 | none |
| 30 | 16, 31, 34, 38, 41, 45 | 1/6 | 38 | No | 0 | none |

</details>

<details>
<summary>Draw #01421 — 2026-11-07 | actual: 05, 19, 20, 26, 44, 53 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-11-06T20:03:34.454771+00:00
- Actual main numbers: **05, 19, 20, 26, 44, 53**
- Actual special number: **39**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 11, 16, 18, 22, 41 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 11, 18, 22, 27, 31 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 14, 16, 22, 32, 53 | 1/6 | 53 | 0 | none |
| RankEnsemble | 07, 11, 14, 16, 18, 22 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 16, 18, 22, 31 | 0/6 | — | No | 0 | none |
| 2 | 07, 14, 16, 22, 32, 53 | 1/6 | 53 | No | 0 | none |
| 3 | 09, 13, 14, 27, 41, 55 | 0/6 | — | No | 0 | none |
| 4 | 01, 13, 14, 18, 23, 24 | 0/6 | — | No | 0 | none |
| 5 | 08, 14, 25, 27, 31, 39 | 0/6 | — | Yes | 0 | none |
| 6 | 05, 08, 13, 20, 22, 45 | 2/6 | 05, 20 | No | 0 | none |
| 7 | 01, 08, 18, 21, 34, 50 | 0/6 | — | No | 0 | none |
| 8 | 05, 07, 30, 38, 39, 55 | 1/6 | 05 | Yes | 0 | none |
| 9 | 22, 23, 27, 28, 34, 38 | 0/6 | — | No | 0 | none |
| 10 | 08, 18, 29, 30, 41, 53 | 1/6 | 53 | No | 0 | none |
| 11 | 11, 18, 23, 25, 29, 45 | 0/6 | — | No | 0 | none |
| 12 | 11, 13, 31, 38, 50, 53 | 1/6 | 53 | No | 0 | none |
| 13 | 01, 09, 11, 22, 39, 41 | 0/6 | — | Yes | 0 | none |
| 14 | 16, 20, 21, 24, 27, 29 | 1/6 | 20 | No | 0 | none |
| 15 | 05, 09, 18, 27, 32, 50 | 1/6 | 05 | No | 0 | none |
| 16 | 07, 20, 28, 32, 41, 55 | 1/6 | 20 | No | 0 | none |
| 17 | 22, 24, 25, 30, 50, 55 | 0/6 | — | No | 0 | none |
| 18 | 13, 16, 18, 34, 39, 55 | 0/6 | — | Yes | 0 | none |
| 19 | 07, 09, 18, 20, 25, 38 | 1/6 | 20 | No | 0 | none |
| 20 | 09, 16, 21, 23, 30, 31 | 0/6 | — | No | 0 | none |
| 21 | 14, 18, 21, 22, 41, 45 | 0/6 | — | No | 0 | none |
| 22 | 01, 05, 14, 28, 31, 55 | 1/6 | 05 | No | 0 | none |
| 23 | 01, 22, 29, 31, 32, 55 | 0/6 | — | No | 0 | none |
| 24 | 05, 11, 16, 25, 34, 41 | 1/6 | 05 | No | 0 | none |
| 25 | 07, 13, 27, 30, 45, 53 | 1/6 | 53 | No | 0 | none |
| 26 | 07, 08, 23, 24, 39, 50 | 0/6 | — | Yes | 0 | none |
| 27 | 07, 09, 14, 21, 29, 34 | 0/6 | — | No | 0 | none |
| 28 | 01, 07, 13, 21, 25, 28 | 0/6 | — | No | 0 | none |
| 29 | 07, 24, 31, 34, 41, 45 | 0/6 | — | No | 0 | none |
| 30 | 01, 07, 08, 11, 23, 27 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 16, 18, 22, 31 | 0/6 | — | No | 0 | none |
| 2 | 07, 14, 16, 22, 32, 53 | 1/6 | 53 | No | 0 | none |
| 3 | 09, 13, 14, 27, 41, 55 | 0/6 | — | No | 0 | none |
| 4 | 01, 13, 14, 18, 23, 24 | 0/6 | — | No | 0 | none |
| 5 | 08, 14, 25, 27, 31, 39 | 0/6 | — | Yes | 0 | none |
| 6 | 05, 08, 13, 20, 22, 45 | 2/6 | 05, 20 | No | 0 | none |
| 7 | 01, 08, 18, 21, 34, 50 | 0/6 | — | No | 0 | none |
| 8 | 05, 07, 30, 38, 39, 55 | 1/6 | 05 | Yes | 0 | none |
| 9 | 22, 23, 27, 28, 34, 38 | 0/6 | — | No | 0 | none |
| 10 | 08, 18, 29, 30, 41, 53 | 1/6 | 53 | No | 0 | none |
| 11 | 11, 18, 23, 25, 29, 45 | 0/6 | — | No | 0 | none |
| 12 | 11, 13, 31, 38, 50, 53 | 1/6 | 53 | No | 0 | none |
| 13 | 01, 09, 11, 22, 39, 41 | 0/6 | — | Yes | 0 | none |
| 14 | 16, 20, 21, 24, 27, 29 | 1/6 | 20 | No | 0 | none |
| 15 | 05, 09, 18, 27, 32, 50 | 1/6 | 05 | No | 0 | none |
| 16 | 07, 20, 28, 32, 41, 55 | 1/6 | 20 | No | 0 | none |
| 17 | 22, 24, 25, 30, 50, 55 | 0/6 | — | No | 0 | none |
| 18 | 13, 16, 18, 34, 39, 55 | 0/6 | — | Yes | 0 | none |
| 19 | 07, 09, 18, 20, 25, 38 | 1/6 | 20 | No | 0 | none |
| 20 | 09, 16, 21, 23, 30, 31 | 0/6 | — | No | 0 | none |
| 21 | 14, 18, 21, 22, 41, 45 | 0/6 | — | No | 0 | none |
| 22 | 01, 05, 14, 28, 31, 55 | 1/6 | 05 | No | 0 | none |
| 23 | 01, 22, 29, 31, 32, 55 | 0/6 | — | No | 0 | none |
| 24 | 05, 11, 16, 25, 34, 41 | 1/6 | 05 | No | 0 | none |
| 25 | 07, 13, 27, 30, 45, 53 | 1/6 | 53 | No | 0 | none |
| 26 | 07, 08, 23, 24, 39, 50 | 0/6 | — | Yes | 0 | none |
| 27 | 07, 09, 14, 21, 29, 34 | 0/6 | — | No | 0 | none |
| 28 | 01, 07, 13, 21, 25, 28 | 0/6 | — | No | 0 | none |
| 29 | 07, 24, 31, 34, 41, 45 | 0/6 | — | No | 0 | none |
| 30 | 01, 07, 08, 11, 23, 27 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01420 — 2026-11-05 | actual: 06, 20, 34, 41, 49, 52 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-11-04T20:30:10.719233+00:00
- Actual main numbers: **06, 20, 34, 41, 49, 52**
- Actual special number: **36**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 11, 16, 18, 22, 31 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 11, 18, 22, 27, 31 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 14, 16, 22, 31, 53 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 11, 16, 18, 22, 31 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 16, 18, 22, 27, 31 | 0/6 | — | No | 0 | none |
| 2 | 07, 14, 16, 22, 31, 53 | 0/6 | — | No | 0 | none |
| 3 | 07, 09, 11, 13, 24, 55 | 0/6 | — | No | 0 | none |
| 4 | 01, 08, 11, 22, 23, 39 | 0/6 | — | No | 0 | none |
| 5 | 01, 05, 13, 14, 18, 25 | 0/6 | — | No | 0 | none |
| 6 | 11, 14, 20, 27, 32, 45 | 1/6 | 20 | No | 0 | none |
| 7 | 07, 08, 25, 38, 41, 45 | 1/6 | 41 | No | 0 | none |
| 8 | 05, 07, 23, 28, 29, 32 | 0/6 | — | No | 0 | none |
| 9 | 13, 21, 22, 28, 30, 45 | 0/6 | — | No | 0 | none |
| 10 | 11, 21, 25, 29, 31, 33 | 0/6 | — | No | 0 | none |
| 11 | 01, 02, 07, 20, 30, 33 | 1/6 | 20 | No | 0 | none |
| 12 | 02, 09, 22, 24, 25, 32 | 0/6 | — | No | 0 | none |
| 13 | 08, 09, 13, 16, 20, 29 | 1/6 | 20 | No | 0 | none |
| 14 | 02, 13, 23, 27, 31, 38 | 0/6 | — | No | 0 | none |
| 15 | 02, 11, 18, 28, 41, 53 | 1/6 | 41 | No | 0 | none |
| 16 | 13, 18, 21, 27, 39, 55 | 0/6 | — | No | 0 | none |
| 17 | 05, 20, 22, 38, 53, 55 | 1/6 | 20 | No | 0 | none |
| 18 | 05, 11, 16, 24, 30, 39 | 0/6 | — | No | 0 | none |
| 19 | 01, 09, 31, 41, 45, 55 | 1/6 | 41 | No | 0 | none |
| 20 | 07, 08, 14, 24, 28, 33 | 0/6 | — | No | 0 | none |
| 21 | 01, 22, 24, 27, 29, 41 | 1/6 | 41 | No | 0 | none |
| 22 | 14, 16, 23, 25, 30, 55 | 0/6 | — | No | 0 | none |
| 23 | 18, 20, 23, 24, 31, 45 | 1/6 | 20 | No | 0 | none |
| 24 | 01, 07, 09, 11, 21, 38 | 0/6 | — | No | 0 | none |
| 25 | 09, 14, 18, 22, 33, 39 | 0/6 | — | No | 0 | none |
| 26 | 05, 08, 21, 31, 32, 53 | 0/6 | — | No | 0 | none |
| 27 | 01, 16, 18, 28, 32, 38 | 0/6 | — | No | 0 | none |
| 28 | 07, 13, 25, 39, 45, 53 | 0/6 | — | No | 0 | none |
| 29 | 05, 07, 20, 23, 30, 41 | 2/6 | 20, 41 | No | 0 | none |
| 30 | 02, 07, 29, 32, 39, 55 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 16, 18, 22, 27, 31 | 0/6 | — | No | 0 | none |
| 2 | 07, 14, 16, 22, 31, 53 | 0/6 | — | No | 0 | none |
| 3 | 07, 09, 11, 13, 24, 55 | 0/6 | — | No | 0 | none |
| 4 | 01, 08, 11, 22, 23, 39 | 0/6 | — | No | 0 | none |
| 5 | 01, 05, 13, 14, 18, 25 | 0/6 | — | No | 0 | none |
| 6 | 11, 14, 20, 27, 32, 45 | 1/6 | 20 | No | 0 | none |
| 7 | 07, 08, 25, 38, 41, 45 | 1/6 | 41 | No | 0 | none |
| 8 | 05, 07, 23, 28, 29, 32 | 0/6 | — | No | 0 | none |
| 9 | 13, 21, 22, 28, 30, 45 | 0/6 | — | No | 0 | none |
| 10 | 11, 21, 25, 29, 31, 33 | 0/6 | — | No | 0 | none |
| 11 | 01, 02, 07, 20, 30, 33 | 1/6 | 20 | No | 0 | none |
| 12 | 02, 09, 22, 24, 25, 32 | 0/6 | — | No | 0 | none |
| 13 | 08, 09, 13, 16, 20, 29 | 1/6 | 20 | No | 0 | none |
| 14 | 02, 13, 23, 27, 31, 38 | 0/6 | — | No | 0 | none |
| 15 | 02, 11, 18, 28, 41, 53 | 1/6 | 41 | No | 0 | none |
| 16 | 13, 18, 21, 27, 39, 55 | 0/6 | — | No | 0 | none |
| 17 | 05, 20, 22, 38, 53, 55 | 1/6 | 20 | No | 0 | none |
| 18 | 05, 11, 16, 24, 30, 39 | 0/6 | — | No | 0 | none |
| 19 | 01, 09, 31, 41, 45, 55 | 1/6 | 41 | No | 0 | none |
| 20 | 07, 08, 14, 24, 28, 33 | 0/6 | — | No | 0 | none |
| 21 | 01, 22, 24, 27, 29, 41 | 1/6 | 41 | No | 0 | none |
| 22 | 14, 16, 23, 25, 30, 55 | 0/6 | — | No | 0 | none |
| 23 | 18, 20, 23, 24, 31, 45 | 1/6 | 20 | No | 0 | none |
| 24 | 01, 07, 09, 11, 21, 38 | 0/6 | — | No | 0 | none |
| 25 | 09, 14, 18, 22, 33, 39 | 0/6 | — | No | 0 | none |
| 26 | 05, 08, 21, 31, 32, 53 | 0/6 | — | No | 0 | none |
| 27 | 01, 16, 18, 28, 32, 38 | 0/6 | — | No | 0 | none |
| 28 | 07, 13, 25, 39, 45, 53 | 0/6 | — | No | 0 | none |
| 29 | 05, 07, 20, 23, 30, 41 | 2/6 | 20, 41 | No | 0 | none |
| 30 | 02, 07, 29, 32, 39, 55 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01419 — 2026-11-03 | actual: 10, 22, 31, 39, 43, 54 | ≥3-match tickets: 2 | payout: 100,000 VND</summary>

- Forecast generated (UTC): 2026-11-02T22:27:06.200531+00:00
- Actual main numbers: **10, 22, 31, 39, 43, 54**
- Actual special number: **14**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 11, 13, 16, 18, 22 | 1/6 | 22 | 0 | none |
| ExponentialDecay | 08, 13, 22, 29, 34, 41 | 1/6 | 22 | 0 | none |
| LogisticProbability | 07, 13, 16, 22, 32, 53 | 1/6 | 22 | 0 | none |
| RankEnsemble | 07, 08, 13, 16, 18, 22 | 1/6 | 22 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 08, 13, 16, 18, 22 | 1/6 | 22 | No | 0 | none |
| 2 | 08, 13, 22, 29, 34, 41 | 1/6 | 22 | No | 0 | none |
| 3 | 01, 11, 14, 16, 27, 55 | 0/6 | — | Yes | 0 | none |
| 4 | 09, 11, 16, 31, 39, 41 | 2/6 | 31, 39 | No | 0 | none |
| 5 | 01, 22, 24, 31, 32, 51 | 2/6 | 22, 31 | No | 0 | none |
| 6 | 11, 18, 20, 24, 29, 38 | 0/6 | — | No | 0 | none |
| 7 | 22, 23, 30, 38, 39, 43 | 3/6 | 22, 39, 43 | No | 50,000 | third |
| 8 | 05, 20, 21, 22, 40, 53 | 1/6 | 22 | No | 0 | none |
| 9 | 01, 16, 23, 29, 31, 33 | 1/6 | 31 | No | 0 | none |
| 10 | 07, 11, 13, 23, 32, 40 | 0/6 | — | No | 0 | none |
| 11 | 18, 22, 27, 33, 34, 51 | 1/6 | 22 | No | 0 | none |
| 12 | 05, 08, 09, 14, 33, 38 | 0/6 | — | Yes | 0 | none |
| 13 | 16, 21, 24, 34, 43, 55 | 1/6 | 43 | No | 0 | none |
| 14 | 01, 05, 13, 24, 27, 39 | 1/6 | 39 | No | 0 | none |
| 15 | 07, 14, 20, 30, 31, 41 | 1/6 | 31 | Yes | 0 | none |
| 16 | 14, 16, 22, 32, 38, 53 | 1/6 | 22 | Yes | 0 | none |
| 17 | 08, 11, 27, 31, 43, 53 | 2/6 | 31, 43 | No | 0 | none |
| 18 | 09, 13, 20, 23, 51, 55 | 0/6 | — | No | 0 | none |
| 19 | 01, 09, 18, 30, 34, 40 | 0/6 | — | No | 0 | none |
| 20 | 07, 08, 29, 39, 51, 55 | 1/6 | 39 | No | 0 | none |
| 21 | 01, 07, 21, 34, 38, 41 | 0/6 | — | No | 0 | none |
| 22 | 16, 27, 38, 40, 41, 51 | 0/6 | — | No | 0 | none |
| 23 | 13, 14, 18, 21, 39, 43 | 2/6 | 39, 43 | Yes | 0 | none |
| 24 | 05, 11, 22, 30, 33, 55 | 1/6 | 22 | No | 0 | none |
| 25 | 22, 23, 24, 31, 39, 40 | 3/6 | 22, 31, 39 | No | 50,000 | third |
| 26 | 07, 09, 20, 22, 27, 43 | 2/6 | 22, 43 | No | 0 | none |
| 27 | 01, 08, 18, 32, 41, 55 | 0/6 | — | No | 0 | none |
| 28 | 09, 13, 16, 30, 34, 53 | 0/6 | — | No | 0 | none |
| 29 | 09, 11, 21, 22, 29, 41 | 1/6 | 22 | No | 0 | none |
| 30 | 08, 11, 14, 23, 24, 34 | 0/6 | — | Yes | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 08, 13, 16, 18, 22 | 1/6 | 22 | No | 0 | none |
| 2 | 08, 13, 22, 29, 34, 41 | 1/6 | 22 | No | 0 | none |
| 3 | 01, 11, 14, 16, 27, 55 | 0/6 | — | Yes | 0 | none |
| 4 | 09, 11, 16, 31, 39, 41 | 2/6 | 31, 39 | No | 0 | none |
| 5 | 01, 22, 24, 31, 32, 51 | 2/6 | 22, 31 | No | 0 | none |
| 6 | 11, 18, 20, 24, 29, 38 | 0/6 | — | No | 0 | none |
| 7 | 22, 23, 30, 38, 39, 43 | 3/6 | 22, 39, 43 | No | 50,000 | third |
| 8 | 05, 20, 21, 22, 40, 53 | 1/6 | 22 | No | 0 | none |
| 9 | 01, 16, 23, 29, 31, 33 | 1/6 | 31 | No | 0 | none |
| 10 | 07, 11, 13, 23, 32, 40 | 0/6 | — | No | 0 | none |
| 11 | 18, 22, 27, 33, 34, 51 | 1/6 | 22 | No | 0 | none |
| 12 | 05, 08, 09, 14, 33, 38 | 0/6 | — | Yes | 0 | none |
| 13 | 16, 21, 24, 34, 43, 55 | 1/6 | 43 | No | 0 | none |
| 14 | 01, 05, 13, 24, 27, 39 | 1/6 | 39 | No | 0 | none |
| 15 | 07, 14, 20, 30, 31, 41 | 1/6 | 31 | Yes | 0 | none |
| 16 | 14, 16, 22, 32, 38, 53 | 1/6 | 22 | Yes | 0 | none |
| 17 | 08, 11, 27, 31, 43, 53 | 2/6 | 31, 43 | No | 0 | none |
| 18 | 09, 13, 20, 23, 51, 55 | 0/6 | — | No | 0 | none |
| 19 | 01, 09, 18, 30, 34, 40 | 0/6 | — | No | 0 | none |
| 20 | 07, 08, 29, 39, 51, 55 | 1/6 | 39 | No | 0 | none |
| 21 | 01, 07, 21, 34, 38, 41 | 0/6 | — | No | 0 | none |
| 22 | 16, 27, 38, 40, 41, 51 | 0/6 | — | No | 0 | none |
| 23 | 13, 14, 18, 21, 39, 43 | 2/6 | 39, 43 | Yes | 0 | none |
| 24 | 05, 11, 22, 30, 33, 55 | 1/6 | 22 | No | 0 | none |
| 25 | 22, 23, 24, 31, 39, 40 | 3/6 | 22, 31, 39 | No | 50,000 | third |
| 26 | 07, 09, 20, 22, 27, 43 | 2/6 | 22, 43 | No | 0 | none |
| 27 | 01, 08, 18, 32, 41, 55 | 0/6 | — | No | 0 | none |
| 28 | 09, 13, 16, 30, 34, 53 | 0/6 | — | No | 0 | none |
| 29 | 09, 11, 21, 22, 29, 41 | 1/6 | 22 | No | 0 | none |
| 30 | 08, 11, 14, 23, 24, 34 | 0/6 | — | Yes | 0 | none |

</details>

<details>
<summary>Draw #01418 — 2026-10-31 | actual: 12, 18, 22, 26, 28, 55 | ≥3-match tickets: 1 | payout: 50,000 VND</summary>

- Forecast generated (UTC): 2026-10-30T18:45:05.613398+00:00
- Actual main numbers: **12, 18, 22, 26, 28, 55**
- Actual special number: **11**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 09, 11, 13, 16, 18 | 1/6 | 18 | 0 | none |
| ExponentialDecay | 07, 09, 11, 13, 18, 27 | 1/6 | 18 | 0 | none |
| LogisticProbability | 07, 13, 16, 22, 32, 53 | 1/6 | 22 | 0 | none |
| RankEnsemble | 07, 09, 11, 13, 16, 18 | 1/6 | 18 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 18, 27 | 1/6 | 18 | Yes | 0 | none |
| 2 | 07, 13, 16, 22, 32, 53 | 1/6 | 22 | No | 0 | none |
| 3 | 01, 09, 13, 14, 24, 31 | 0/6 | — | No | 0 | none |
| 4 | 05, 08, 14, 22, 23, 27 | 1/6 | 22 | No | 0 | none |
| 5 | 14, 18, 25, 41, 45, 53 | 1/6 | 18 | No | 0 | none |
| 6 | 11, 14, 20, 32, 38, 55 | 1/6 | 55 | Yes | 0 | none |
| 7 | 07, 23, 25, 29, 39, 55 | 1/6 | 55 | No | 0 | none |
| 8 | 07, 08, 20, 21, 33, 41 | 0/6 | — | No | 0 | none |
| 9 | 02, 05, 07, 30, 38, 45 | 0/6 | — | No | 0 | none |
| 10 | 09, 16, 23, 34, 38, 41 | 0/6 | — | No | 0 | none |
| 11 | 01, 21, 25, 27, 30, 32 | 0/6 | — | No | 0 | none |
| 12 | 02, 09, 18, 21, 22, 55 | 3/6 | 18, 22, 55 | No | 50,000 | third |
| 13 | 08, 13, 24, 25, 31, 38 | 0/6 | — | No | 0 | none |
| 14 | 01, 11, 22, 31, 33, 45 | 1/6 | 22 | Yes | 0 | none |
| 15 | 07, 20, 27, 31, 34, 53 | 0/6 | — | No | 0 | none |
| 16 | 05, 16, 18, 20, 24, 29 | 1/6 | 18 | No | 0 | none |
| 17 | 05, 09, 11, 13, 39, 53 | 0/6 | — | Yes | 0 | none |
| 18 | 01, 08, 11, 14, 18, 23 | 1/6 | 18 | Yes | 0 | none |
| 19 | 14, 16, 21, 30, 31, 39 | 0/6 | — | No | 0 | none |
| 20 | 08, 09, 27, 29, 32, 45 | 0/6 | — | No | 0 | none |
| 21 | 02, 13, 14, 29, 33, 34 | 0/6 | — | No | 0 | none |
| 22 | 07, 22, 24, 30, 41, 55 | 2/6 | 22, 55 | No | 0 | none |
| 23 | 01, 02, 08, 16, 53, 55 | 1/6 | 55 | No | 0 | none |
| 24 | 02, 23, 24, 27, 39, 41 | 0/6 | — | No | 0 | none |
| 25 | 05, 18, 23, 31, 32, 33 | 1/6 | 18 | No | 0 | none |
| 26 | 01, 05, 13, 20, 25, 41 | 0/6 | — | No | 0 | none |
| 27 | 07, 09, 14, 25, 33, 38 | 0/6 | — | No | 0 | none |
| 28 | 05, 07, 21, 32, 34, 45 | 0/6 | — | No | 0 | none |
| 29 | 02, 07, 11, 29, 31, 39 | 0/6 | — | Yes | 0 | none |
| 30 | 09, 11, 16, 24, 27, 33 | 0/6 | — | Yes | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 18, 27 | 1/6 | 18 | Yes | 0 | none |
| 2 | 07, 13, 16, 22, 32, 53 | 1/6 | 22 | No | 0 | none |
| 3 | 01, 09, 13, 14, 24, 31 | 0/6 | — | No | 0 | none |
| 4 | 05, 08, 14, 22, 23, 27 | 1/6 | 22 | No | 0 | none |
| 5 | 14, 18, 25, 41, 45, 53 | 1/6 | 18 | No | 0 | none |
| 6 | 11, 14, 20, 32, 38, 55 | 1/6 | 55 | Yes | 0 | none |
| 7 | 07, 23, 25, 29, 39, 55 | 1/6 | 55 | No | 0 | none |
| 8 | 07, 08, 20, 21, 33, 41 | 0/6 | — | No | 0 | none |
| 9 | 02, 05, 07, 30, 38, 45 | 0/6 | — | No | 0 | none |
| 10 | 09, 16, 23, 34, 38, 41 | 0/6 | — | No | 0 | none |
| 11 | 01, 21, 25, 27, 30, 32 | 0/6 | — | No | 0 | none |
| 12 | 02, 09, 18, 21, 22, 55 | 3/6 | 18, 22, 55 | No | 50,000 | third |
| 13 | 08, 13, 24, 25, 31, 38 | 0/6 | — | No | 0 | none |
| 14 | 01, 11, 22, 31, 33, 45 | 1/6 | 22 | Yes | 0 | none |
| 15 | 07, 20, 27, 31, 34, 53 | 0/6 | — | No | 0 | none |
| 16 | 05, 16, 18, 20, 24, 29 | 1/6 | 18 | No | 0 | none |
| 17 | 05, 09, 11, 13, 39, 53 | 0/6 | — | Yes | 0 | none |
| 18 | 01, 08, 11, 14, 18, 23 | 1/6 | 18 | Yes | 0 | none |
| 19 | 14, 16, 21, 30, 31, 39 | 0/6 | — | No | 0 | none |
| 20 | 08, 09, 27, 29, 32, 45 | 0/6 | — | No | 0 | none |
| 21 | 02, 13, 14, 29, 33, 34 | 0/6 | — | No | 0 | none |
| 22 | 07, 22, 24, 30, 41, 55 | 2/6 | 22, 55 | No | 0 | none |
| 23 | 01, 02, 08, 16, 53, 55 | 1/6 | 55 | No | 0 | none |
| 24 | 02, 23, 24, 27, 39, 41 | 0/6 | — | No | 0 | none |
| 25 | 05, 18, 23, 31, 32, 33 | 1/6 | 18 | No | 0 | none |
| 26 | 01, 05, 13, 20, 25, 41 | 0/6 | — | No | 0 | none |
| 27 | 07, 09, 14, 25, 33, 38 | 0/6 | — | No | 0 | none |
| 28 | 05, 07, 21, 32, 34, 45 | 0/6 | — | No | 0 | none |
| 29 | 02, 07, 11, 29, 31, 39 | 0/6 | — | Yes | 0 | none |
| 30 | 09, 11, 16, 24, 27, 33 | 0/6 | — | Yes | 0 | none |

</details>

<details>
<summary>Draw #01417 — 2026-10-29 | actual: 09, 29, 33, 38, 45, 46 | ≥3-match tickets: 1 | payout: 50,000 VND</summary>

- Forecast generated (UTC): 2026-10-28T19:01:16.942849+00:00
- Actual main numbers: **09, 29, 33, 38, 45, 46**
- Actual special number: **53**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 11, 13, 16, 18, 27 | 0/6 | — | 0 | none |
| ExponentialDecay | 07, 11, 13, 16, 18, 27 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 13, 16, 22, 31, 53 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 11, 13, 16, 18, 22 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 13, 14, 16, 18, 27 | 0/6 | — | No | 0 | none |
| 2 | 07, 13, 16, 22, 31, 53 | 0/6 | — | Yes | 0 | none |
| 3 | 01, 08, 11, 14, 23, 24 | 0/6 | — | No | 0 | none |
| 4 | 05, 11, 18, 22, 25, 41 | 0/6 | — | No | 0 | none |
| 5 | 09, 11, 27, 31, 39, 55 | 1/6 | 09 | No | 0 | none |
| 6 | 07, 08, 20, 29, 32, 55 | 1/6 | 29 | No | 0 | none |
| 7 | 02, 05, 07, 09, 21, 45 | 2/6 | 09, 45 | No | 0 | none |
| 8 | 18, 21, 24, 30, 31, 32 | 0/6 | — | No | 0 | none |
| 9 | 07, 33, 38, 39, 41, 50 | 2/6 | 33, 38 | No | 0 | none |
| 10 | 11, 13, 20, 30, 38, 45 | 2/6 | 38, 45 | No | 0 | none |
| 11 | 02, 22, 23, 27, 32, 50 | 0/6 | — | No | 0 | none |
| 12 | 08, 09, 16, 25, 30, 33 | 2/6 | 09, 33 | No | 0 | none |
| 13 | 18, 23, 33, 45, 53, 55 | 2/6 | 33, 45 | Yes | 0 | none |
| 14 | 01, 05, 16, 27, 30, 53 | 0/6 | — | Yes | 0 | none |
| 15 | 02, 13, 14, 24, 25, 39 | 0/6 | — | No | 0 | none |
| 16 | 11, 14, 16, 21, 29, 50 | 1/6 | 29 | No | 0 | none |
| 17 | 01, 08, 18, 20, 22, 39 | 0/6 | — | No | 0 | none |
| 18 | 07, 09, 18, 24, 29, 38 | 3/6 | 09, 29, 38 | No | 50,000 | third |
| 19 | 01, 09, 13, 23, 32, 41 | 1/6 | 09 | No | 0 | none |
| 20 | 08, 27, 29, 31, 41, 45 | 2/6 | 29, 45 | No | 0 | none |
| 21 | 05, 16, 20, 24, 41, 55 | 0/6 | — | No | 0 | none |
| 22 | 07, 08, 11, 21, 22, 55 | 0/6 | — | No | 0 | none |
| 23 | 05, 08, 13, 23, 31, 50 | 0/6 | — | No | 0 | none |
| 24 | 13, 22, 24, 27, 29, 33 | 2/6 | 29, 33 | No | 0 | none |
| 25 | 16, 21, 23, 25, 38, 39 | 1/6 | 38 | No | 0 | none |
| 26 | 01, 02, 11, 16, 18, 31 | 0/6 | — | No | 0 | none |
| 27 | 02, 07, 11, 20, 32, 33 | 1/6 | 33 | No | 0 | none |
| 28 | 07, 23, 25, 31, 41, 45 | 1/6 | 45 | No | 0 | none |
| 29 | 08, 14, 18, 30, 39, 50 | 0/6 | — | No | 0 | none |
| 30 | 01, 07, 14, 25, 27, 53 | 0/6 | — | Yes | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 13, 14, 16, 18, 27 | 0/6 | — | No | 0 | none |
| 2 | 07, 13, 16, 22, 31, 53 | 0/6 | — | Yes | 0 | none |
| 3 | 01, 08, 11, 14, 23, 24 | 0/6 | — | No | 0 | none |
| 4 | 05, 11, 18, 22, 25, 41 | 0/6 | — | No | 0 | none |
| 5 | 09, 11, 27, 31, 39, 55 | 1/6 | 09 | No | 0 | none |
| 6 | 07, 08, 20, 29, 32, 55 | 1/6 | 29 | No | 0 | none |
| 7 | 02, 05, 07, 09, 21, 45 | 2/6 | 09, 45 | No | 0 | none |
| 8 | 18, 21, 24, 30, 31, 32 | 0/6 | — | No | 0 | none |
| 9 | 07, 33, 38, 39, 41, 50 | 2/6 | 33, 38 | No | 0 | none |
| 10 | 11, 13, 20, 30, 38, 45 | 2/6 | 38, 45 | No | 0 | none |
| 11 | 02, 22, 23, 27, 32, 50 | 0/6 | — | No | 0 | none |
| 12 | 08, 09, 16, 25, 30, 33 | 2/6 | 09, 33 | No | 0 | none |
| 13 | 18, 23, 33, 45, 53, 55 | 2/6 | 33, 45 | Yes | 0 | none |
| 14 | 01, 05, 16, 27, 30, 53 | 0/6 | — | Yes | 0 | none |
| 15 | 02, 13, 14, 24, 25, 39 | 0/6 | — | No | 0 | none |
| 16 | 11, 14, 16, 21, 29, 50 | 1/6 | 29 | No | 0 | none |
| 17 | 01, 08, 18, 20, 22, 39 | 0/6 | — | No | 0 | none |
| 18 | 07, 09, 18, 24, 29, 38 | 3/6 | 09, 29, 38 | No | 50,000 | third |
| 19 | 01, 09, 13, 23, 32, 41 | 1/6 | 09 | No | 0 | none |
| 20 | 08, 27, 29, 31, 41, 45 | 2/6 | 29, 45 | No | 0 | none |
| 21 | 05, 16, 20, 24, 41, 55 | 0/6 | — | No | 0 | none |
| 22 | 07, 08, 11, 21, 22, 55 | 0/6 | — | No | 0 | none |
| 23 | 05, 08, 13, 23, 31, 50 | 0/6 | — | No | 0 | none |
| 24 | 13, 22, 24, 27, 29, 33 | 2/6 | 29, 33 | No | 0 | none |
| 25 | 16, 21, 23, 25, 38, 39 | 1/6 | 38 | No | 0 | none |
| 26 | 01, 02, 11, 16, 18, 31 | 0/6 | — | No | 0 | none |
| 27 | 02, 07, 11, 20, 32, 33 | 1/6 | 33 | No | 0 | none |
| 28 | 07, 23, 25, 31, 41, 45 | 1/6 | 45 | No | 0 | none |
| 29 | 08, 14, 18, 30, 39, 50 | 0/6 | — | No | 0 | none |
| 30 | 01, 07, 14, 25, 27, 53 | 0/6 | — | Yes | 0 | none |

</details>

<details>
<summary>Draw #01416 — 2026-10-27 | actual: 09, 18, 27, 28, 31, 35 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-10-26T19:30:47.603361+00:00
- Actual main numbers: **09, 18, 27, 28, 31, 35**
- Actual special number: **50**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 11, 13, 14, 16, 18 | 1/6 | 18 | 0 | none |
| ExponentialDecay | 07, 11, 13, 14, 16, 18 | 1/6 | 18 | 0 | none |
| LogisticProbability | 07, 13, 16, 22, 32, 53 | 0/6 | — | 0 | none |
| RankEnsemble | 07, 11, 13, 14, 16, 22 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 14, 16, 18 | 1/6 | 18 | No | 0 | none |
| 2 | 07, 13, 16, 22, 32, 53 | 0/6 | — | No | 0 | none |
| 3 | 01, 05, 07, 08, 24, 27 | 1/6 | 27 | No | 0 | none |
| 4 | 11, 22, 23, 25, 27, 55 | 1/6 | 27 | No | 0 | none |
| 5 | 18, 21, 22, 24, 31, 41 | 2/6 | 18, 31 | No | 0 | none |
| 6 | 07, 20, 23, 29, 39, 55 | 0/6 | — | No | 0 | none |
| 7 | 02, 07, 09, 25, 31, 38 | 2/6 | 09, 31 | No | 0 | none |
| 8 | 08, 09, 13, 21, 23, 45 | 1/6 | 09 | No | 0 | none |
| 9 | 16, 27, 33, 34, 38, 41 | 1/6 | 27 | No | 0 | none |
| 10 | 14, 16, 21, 30, 33, 55 | 0/6 | — | No | 0 | none |
| 11 | 01, 05, 13, 25, 30, 41 | 0/6 | — | No | 0 | none |
| 12 | 09, 11, 24, 34, 39, 53 | 1/6 | 09 | No | 0 | none |
| 13 | 08, 16, 18, 20, 25, 55 | 1/6 | 18 | No | 0 | none |
| 14 | 01, 07, 18, 32, 34, 45 | 1/6 | 18 | No | 0 | none |
| 15 | 13, 14, 27, 31, 32, 39 | 2/6 | 27, 31 | No | 0 | none |
| 16 | 01, 08, 11, 29, 31, 33 | 1/6 | 31 | No | 0 | none |
| 17 | 02, 16, 23, 24, 30, 32 | 0/6 | — | No | 0 | none |
| 18 | 05, 07, 11, 20, 21, 38 | 0/6 | — | No | 0 | none |
| 19 | 13, 24, 29, 38, 45, 55 | 0/6 | — | No | 0 | none |
| 20 | 02, 05, 08, 14, 22, 34 | 0/6 | — | No | 0 | none |
| 21 | 01, 16, 21, 22, 29, 39 | 0/6 | — | No | 0 | none |
| 22 | 02, 05, 18, 27, 29, 53 | 2/6 | 18, 27 | No | 0 | none |
| 23 | 07, 09, 22, 27, 30, 45 | 2/6 | 09, 27 | No | 0 | none |
| 24 | 02, 13, 20, 22, 24, 33 | 0/6 | — | No | 0 | none |
| 25 | 01, 14, 23, 24, 25, 53 | 0/6 | — | No | 0 | none |
| 26 | 05, 11, 16, 23, 31, 45 | 1/6 | 31 | No | 0 | none |
| 27 | 08, 18, 23, 30, 38, 39 | 1/6 | 18 | No | 0 | none |
| 28 | 07, 08, 31, 41, 53, 55 | 1/6 | 31 | No | 0 | none |
| 29 | 07, 24, 25, 33, 34, 39 | 0/6 | — | No | 0 | none |
| 30 | 02, 07, 14, 23, 29, 41 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 14, 16, 18 | 1/6 | 18 | No | 0 | none |
| 2 | 07, 13, 16, 22, 32, 53 | 0/6 | — | No | 0 | none |
| 3 | 01, 05, 07, 08, 24, 27 | 1/6 | 27 | No | 0 | none |
| 4 | 11, 22, 23, 25, 27, 55 | 1/6 | 27 | No | 0 | none |
| 5 | 18, 21, 22, 24, 31, 41 | 2/6 | 18, 31 | No | 0 | none |
| 6 | 07, 20, 23, 29, 39, 55 | 0/6 | — | No | 0 | none |
| 7 | 02, 07, 09, 25, 31, 38 | 2/6 | 09, 31 | No | 0 | none |
| 8 | 08, 09, 13, 21, 23, 45 | 1/6 | 09 | No | 0 | none |
| 9 | 16, 27, 33, 34, 38, 41 | 1/6 | 27 | No | 0 | none |
| 10 | 14, 16, 21, 30, 33, 55 | 0/6 | — | No | 0 | none |
| 11 | 01, 05, 13, 25, 30, 41 | 0/6 | — | No | 0 | none |
| 12 | 09, 11, 24, 34, 39, 53 | 1/6 | 09 | No | 0 | none |
| 13 | 08, 16, 18, 20, 25, 55 | 1/6 | 18 | No | 0 | none |
| 14 | 01, 07, 18, 32, 34, 45 | 1/6 | 18 | No | 0 | none |
| 15 | 13, 14, 27, 31, 32, 39 | 2/6 | 27, 31 | No | 0 | none |
| 16 | 01, 08, 11, 29, 31, 33 | 1/6 | 31 | No | 0 | none |
| 17 | 02, 16, 23, 24, 30, 32 | 0/6 | — | No | 0 | none |
| 18 | 05, 07, 11, 20, 21, 38 | 0/6 | — | No | 0 | none |
| 19 | 13, 24, 29, 38, 45, 55 | 0/6 | — | No | 0 | none |
| 20 | 02, 05, 08, 14, 22, 34 | 0/6 | — | No | 0 | none |
| 21 | 01, 16, 21, 22, 29, 39 | 0/6 | — | No | 0 | none |
| 22 | 02, 05, 18, 27, 29, 53 | 2/6 | 18, 27 | No | 0 | none |
| 23 | 07, 09, 22, 27, 30, 45 | 2/6 | 09, 27 | No | 0 | none |
| 24 | 02, 13, 20, 22, 24, 33 | 0/6 | — | No | 0 | none |
| 25 | 01, 14, 23, 24, 25, 53 | 0/6 | — | No | 0 | none |
| 26 | 05, 11, 16, 23, 31, 45 | 1/6 | 31 | No | 0 | none |
| 27 | 08, 18, 23, 30, 38, 39 | 1/6 | 18 | No | 0 | none |
| 28 | 07, 08, 31, 41, 53, 55 | 1/6 | 31 | No | 0 | none |
| 29 | 07, 24, 25, 33, 34, 39 | 0/6 | — | No | 0 | none |
| 30 | 02, 07, 14, 23, 29, 41 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01415 — 2026-10-24 | actual: 06, 07, 18, 41, 44, 50 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-10-23T17:56:43.330832+00:00
- Actual main numbers: **06, 07, 18, 41, 44, 50**
- Actual special number: **53**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 11, 13, 14, 16, 22 | 1/6 | 07 | 0 | none |
| ExponentialDecay | 07, 11, 13, 14, 16, 24 | 1/6 | 07 | 0 | none |
| LogisticProbability | 07, 13, 16, 21, 22, 32 | 1/6 | 07 | 0 | none |
| RankEnsemble | 07, 11, 13, 14, 16, 22 | 1/6 | 07 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 14, 16, 22 | 1/6 | 07 | No | 0 | none |
| 2 | 07, 13, 16, 21, 22, 32 | 1/6 | 07 | No | 0 | none |
| 3 | 01, 08, 18, 22, 23, 24 | 1/6 | 18 | No | 0 | none |
| 4 | 01, 05, 13, 25, 27, 55 | 0/6 | — | No | 0 | none |
| 5 | 08, 11, 21, 27, 31, 39 | 0/6 | — | No | 0 | none |
| 6 | 16, 20, 24, 25, 31, 53 | 0/6 | — | Yes | 0 | none |
| 7 | 07, 09, 27, 29, 41, 53 | 2/6 | 07, 41 | Yes | 0 | none |
| 8 | 07, 25, 30, 38, 39, 45 | 1/6 | 07 | No | 0 | none |
| 9 | 02, 13, 18, 29, 31, 45 | 1/6 | 18 | No | 0 | none |
| 10 | 01, 02, 16, 34, 39, 41 | 1/6 | 41 | No | 0 | none |
| 11 | 05, 07, 23, 26, 31, 34 | 1/6 | 07 | No | 0 | none |
| 12 | 08, 09, 13, 20, 26, 38 | 0/6 | — | No | 0 | none |
| 13 | 11, 24, 29, 30, 32, 55 | 0/6 | — | No | 0 | none |
| 14 | 14, 16, 18, 23, 27, 38 | 1/6 | 18 | No | 0 | none |
| 15 | 02, 11, 20, 21, 23, 55 | 0/6 | — | No | 0 | none |
| 16 | 13, 14, 23, 24, 39, 53 | 0/6 | — | Yes | 0 | none |
| 17 | 01, 11, 22, 26, 45, 53 | 0/6 | — | Yes | 0 | none |
| 18 | 05, 08, 16, 23, 29, 30 | 0/6 | — | No | 0 | none |
| 19 | 05, 11, 14, 18, 25, 41 | 2/6 | 18, 41 | No | 0 | none |
| 20 | 01, 13, 21, 30, 31, 41 | 1/6 | 41 | No | 0 | none |
| 21 | 07, 08, 32, 34, 53, 55 | 1/6 | 07 | Yes | 0 | none |
| 22 | 05, 09, 16, 24, 45, 55 | 0/6 | — | No | 0 | none |
| 23 | 09, 11, 13, 23, 25, 34 | 0/6 | — | No | 0 | none |
| 24 | 01, 14, 20, 25, 29, 32 | 0/6 | — | No | 0 | none |
| 25 | 02, 07, 24, 26, 27, 30 | 1/6 | 07 | No | 0 | none |
| 26 | 01, 07, 09, 31, 38, 39 | 1/6 | 07 | No | 0 | none |
| 27 | 14, 20, 22, 27, 29, 45 | 0/6 | — | No | 0 | none |
| 28 | 08, 11, 16, 18, 20, 39 | 1/6 | 18 | No | 0 | none |
| 29 | 02, 07, 08, 14, 41, 55 | 2/6 | 07, 41 | No | 0 | none |
| 30 | 07, 18, 21, 24, 25, 29 | 2/6 | 07, 18 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 14, 16, 22 | 1/6 | 07 | No | 0 | none |
| 2 | 07, 13, 16, 21, 22, 32 | 1/6 | 07 | No | 0 | none |
| 3 | 01, 08, 18, 22, 23, 24 | 1/6 | 18 | No | 0 | none |
| 4 | 01, 05, 13, 25, 27, 55 | 0/6 | — | No | 0 | none |
| 5 | 08, 11, 21, 27, 31, 39 | 0/6 | — | No | 0 | none |
| 6 | 16, 20, 24, 25, 31, 53 | 0/6 | — | Yes | 0 | none |
| 7 | 07, 09, 27, 29, 41, 53 | 2/6 | 07, 41 | Yes | 0 | none |
| 8 | 07, 25, 30, 38, 39, 45 | 1/6 | 07 | No | 0 | none |
| 9 | 02, 13, 18, 29, 31, 45 | 1/6 | 18 | No | 0 | none |
| 10 | 01, 02, 16, 34, 39, 41 | 1/6 | 41 | No | 0 | none |
| 11 | 05, 07, 23, 26, 31, 34 | 1/6 | 07 | No | 0 | none |
| 12 | 08, 09, 13, 20, 26, 38 | 0/6 | — | No | 0 | none |
| 13 | 11, 24, 29, 30, 32, 55 | 0/6 | — | No | 0 | none |
| 14 | 14, 16, 18, 23, 27, 38 | 1/6 | 18 | No | 0 | none |
| 15 | 02, 11, 20, 21, 23, 55 | 0/6 | — | No | 0 | none |
| 16 | 13, 14, 23, 24, 39, 53 | 0/6 | — | Yes | 0 | none |
| 17 | 01, 11, 22, 26, 45, 53 | 0/6 | — | Yes | 0 | none |
| 18 | 05, 08, 16, 23, 29, 30 | 0/6 | — | No | 0 | none |
| 19 | 05, 11, 14, 18, 25, 41 | 2/6 | 18, 41 | No | 0 | none |
| 20 | 01, 13, 21, 30, 31, 41 | 1/6 | 41 | No | 0 | none |
| 21 | 07, 08, 32, 34, 53, 55 | 1/6 | 07 | Yes | 0 | none |
| 22 | 05, 09, 16, 24, 45, 55 | 0/6 | — | No | 0 | none |
| 23 | 09, 11, 13, 23, 25, 34 | 0/6 | — | No | 0 | none |
| 24 | 01, 14, 20, 25, 29, 32 | 0/6 | — | No | 0 | none |
| 25 | 02, 07, 24, 26, 27, 30 | 1/6 | 07 | No | 0 | none |
| 26 | 01, 07, 09, 31, 38, 39 | 1/6 | 07 | No | 0 | none |
| 27 | 14, 20, 22, 27, 29, 45 | 0/6 | — | No | 0 | none |
| 28 | 08, 11, 16, 18, 20, 39 | 1/6 | 18 | No | 0 | none |
| 29 | 02, 07, 08, 14, 41, 55 | 2/6 | 07, 41 | No | 0 | none |
| 30 | 07, 18, 21, 24, 25, 29 | 2/6 | 07, 18 | No | 0 | none |

</details>

<details>
<summary>Draw #01414 — 2026-10-22 | actual: 14, 19, 24, 31, 34, 42 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-10-21T18:12:47.601852+00:00
- Actual main numbers: **14, 19, 24, 31, 34, 42**
- Actual special number: **37**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 08, 11, 13, 16, 22 | 0/6 | — | 0 | none |
| ExponentialDecay | 01, 07, 11, 13, 16, 18 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 11, 13, 16, 22, 32 | 0/6 | — | 0 | none |
| RankEnsemble | 01, 07, 11, 13, 16, 22 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 01, 07, 11, 13, 16, 22 | 0/6 | — | No | 0 | none |
| 2 | 01, 07, 11, 13, 16, 18 | 0/6 | — | No | 0 | none |
| 3 | 05, 07, 08, 23, 25, 27 | 0/6 | — | No | 0 | none |
| 4 | 08, 11, 14, 24, 53, 55 | 2/6 | 14, 24 | No | 0 | none |
| 5 | 13, 20, 27, 32, 41, 55 | 0/6 | — | No | 0 | none |
| 6 | 08, 09, 16, 29, 32, 39 | 0/6 | — | No | 0 | none |
| 7 | 07, 09, 14, 20, 21, 45 | 1/6 | 14 | No | 0 | none |
| 8 | 02, 07, 29, 30, 38, 55 | 0/6 | — | No | 0 | none |
| 9 | 11, 25, 38, 39, 41, 45 | 0/6 | — | No | 0 | none |
| 10 | 02, 08, 13, 21, 31, 33 | 1/6 | 31 | No | 0 | none |
| 11 | 14, 16, 26, 27, 30, 31 | 2/6 | 14, 31 | No | 0 | none |
| 12 | 07, 18, 22, 24, 31, 32 | 2/6 | 24, 31 | No | 0 | none |
| 13 | 02, 05, 09, 11, 22, 27 | 0/6 | — | No | 0 | none |
| 14 | 13, 14, 18, 23, 25, 29 | 1/6 | 14 | No | 0 | none |
| 15 | 01, 08, 20, 22, 26, 38 | 0/6 | — | No | 0 | none |
| 16 | 16, 21, 22, 25, 53, 55 | 0/6 | — | No | 0 | none |
| 17 | 05, 07, 26, 33, 41, 53 | 0/6 | — | No | 0 | none |
| 18 | 05, 11, 21, 23, 30, 32 | 0/6 | — | No | 0 | none |
| 19 | 05, 13, 20, 24, 30, 39 | 1/6 | 24 | No | 0 | none |
| 20 | 01, 24, 27, 29, 33, 45 | 1/6 | 24 | No | 0 | none |
| 21 | 07, 23, 27, 38, 39, 53 | 0/6 | — | No | 0 | none |
| 22 | 02, 16, 18, 23, 24, 41 | 1/6 | 24 | No | 0 | none |
| 23 | 11, 18, 20, 29, 31, 53 | 1/6 | 31 | No | 0 | none |
| 24 | 09, 13, 22, 30, 45, 53 | 0/6 | — | No | 0 | none |
| 25 | 01, 02, 14, 25, 32, 53 | 1/6 | 14 | No | 0 | none |
| 26 | 07, 08, 09, 25, 30, 41 | 0/6 | — | No | 0 | none |
| 27 | 05, 16, 31, 38, 45, 55 | 1/6 | 31 | No | 0 | none |
| 28 | 11, 20, 25, 26, 33, 55 | 0/6 | — | No | 0 | none |
| 29 | 05, 08, 13, 14, 24, 38 | 2/6 | 14, 24 | No | 0 | none |
| 30 | 01, 09, 23, 31, 39, 55 | 1/6 | 31 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 01, 07, 11, 13, 16, 22 | 0/6 | — | No | 0 | none |
| 2 | 01, 07, 11, 13, 16, 18 | 0/6 | — | No | 0 | none |
| 3 | 05, 07, 08, 23, 25, 27 | 0/6 | — | No | 0 | none |
| 4 | 08, 11, 14, 24, 53, 55 | 2/6 | 14, 24 | No | 0 | none |
| 5 | 13, 20, 27, 32, 41, 55 | 0/6 | — | No | 0 | none |
| 6 | 08, 09, 16, 29, 32, 39 | 0/6 | — | No | 0 | none |
| 7 | 07, 09, 14, 20, 21, 45 | 1/6 | 14 | No | 0 | none |
| 8 | 02, 07, 29, 30, 38, 55 | 0/6 | — | No | 0 | none |
| 9 | 11, 25, 38, 39, 41, 45 | 0/6 | — | No | 0 | none |
| 10 | 02, 08, 13, 21, 31, 33 | 1/6 | 31 | No | 0 | none |
| 11 | 14, 16, 26, 27, 30, 31 | 2/6 | 14, 31 | No | 0 | none |
| 12 | 07, 18, 22, 24, 31, 32 | 2/6 | 24, 31 | No | 0 | none |
| 13 | 02, 05, 09, 11, 22, 27 | 0/6 | — | No | 0 | none |
| 14 | 13, 14, 18, 23, 25, 29 | 1/6 | 14 | No | 0 | none |
| 15 | 01, 08, 20, 22, 26, 38 | 0/6 | — | No | 0 | none |
| 16 | 16, 21, 22, 25, 53, 55 | 0/6 | — | No | 0 | none |
| 17 | 05, 07, 26, 33, 41, 53 | 0/6 | — | No | 0 | none |
| 18 | 05, 11, 21, 23, 30, 32 | 0/6 | — | No | 0 | none |
| 19 | 05, 13, 20, 24, 30, 39 | 1/6 | 24 | No | 0 | none |
| 20 | 01, 24, 27, 29, 33, 45 | 1/6 | 24 | No | 0 | none |
| 21 | 07, 23, 27, 38, 39, 53 | 0/6 | — | No | 0 | none |
| 22 | 02, 16, 18, 23, 24, 41 | 1/6 | 24 | No | 0 | none |
| 23 | 11, 18, 20, 29, 31, 53 | 1/6 | 31 | No | 0 | none |
| 24 | 09, 13, 22, 30, 45, 53 | 0/6 | — | No | 0 | none |
| 25 | 01, 02, 14, 25, 32, 53 | 1/6 | 14 | No | 0 | none |
| 26 | 07, 08, 09, 25, 30, 41 | 0/6 | — | No | 0 | none |
| 27 | 05, 16, 31, 38, 45, 55 | 1/6 | 31 | No | 0 | none |
| 28 | 11, 20, 25, 26, 33, 55 | 0/6 | — | No | 0 | none |
| 29 | 05, 08, 13, 14, 24, 38 | 2/6 | 14, 24 | No | 0 | none |
| 30 | 01, 09, 23, 31, 39, 55 | 1/6 | 31 | No | 0 | none |

</details>

<details>
<summary>Draw #01413 — 2026-10-20 | actual: 13, 20, 23, 30, 50, 55 | ≥3-match tickets: 1 | payout: 50,000 VND</summary>

- Forecast generated (UTC): 2026-10-19T19:25:29.374896+00:00
- Actual main numbers: **13, 20, 23, 30, 50, 55**
- Actual special number: **45**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 01, 07, 08, 11, 16, 22 | 0/6 | — | 0 | none |
| ExponentialDecay | 01, 07, 11, 16, 18, 27 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 11, 13, 16, 21, 22 | 1/6 | 13 | 0 | none |
| RankEnsemble | 01, 07, 11, 13, 16, 22 | 1/6 | 13 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 01, 07, 11, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 2 | 01, 07, 11, 13, 16, 25 | 1/6 | 13 | No | 0 | none |
| 3 | 05, 07, 08, 14, 21, 27 | 0/6 | — | No | 0 | none |
| 4 | 08, 11, 23, 24, 41, 53 | 1/6 | 23 | No | 0 | none |
| 5 | 05, 09, 16, 24, 32, 39 | 0/6 | — | No | 0 | none |
| 6 | 08, 09, 13, 18, 29, 38 | 1/6 | 13 | No | 0 | none |
| 7 | 02, 18, 23, 29, 39, 45 | 1/6 | 23 | Yes | 0 | none |
| 8 | 07, 09, 20, 31, 41, 55 | 2/6 | 20, 55 | No | 0 | none |
| 9 | 11, 27, 30, 38, 39, 55 | 2/6 | 30, 55 | No | 0 | none |
| 10 | 08, 16, 20, 26, 33, 45 | 1/6 | 20 | Yes | 0 | none |
| 11 | 07, 22, 24, 25, 26, 38 | 0/6 | — | No | 0 | none |
| 12 | 02, 05, 11, 18, 31, 33 | 0/6 | — | No | 0 | none |
| 13 | 16, 22, 27, 29, 31, 53 | 0/6 | — | No | 0 | none |
| 14 | 01, 05, 14, 20, 23, 38 | 2/6 | 20, 23 | No | 0 | none |
| 15 | 07, 13, 23, 30, 32, 33 | 3/6 | 13, 23, 30 | No | 50,000 | third |
| 16 | 09, 11, 14, 21, 22, 45 | 0/6 | — | Yes | 0 | none |
| 17 | 02, 14, 16, 25, 30, 41 | 1/6 | 30 | No | 0 | none |
| 18 | 18, 21, 23, 25, 27, 32 | 1/6 | 23 | No | 0 | none |
| 19 | 07, 14, 18, 24, 53, 55 | 1/6 | 55 | No | 0 | none |
| 20 | 01, 08, 21, 25, 31, 39 | 0/6 | — | No | 0 | none |
| 21 | 05, 11, 20, 25, 29, 32 | 1/6 | 20 | No | 0 | none |
| 22 | 05, 13, 16, 21, 38, 41 | 1/6 | 13 | No | 0 | none |
| 23 | 02, 07, 08, 26, 27, 32 | 0/6 | — | No | 0 | none |
| 24 | 01, 13, 24, 27, 41, 45 | 1/6 | 13 | Yes | 0 | none |
| 25 | 11, 13, 14, 23, 26, 39 | 2/6 | 13, 23 | No | 0 | none |
| 26 | 02, 05, 08, 13, 22, 55 | 2/6 | 13, 55 | No | 0 | none |
| 27 | 16, 21, 23, 29, 33, 55 | 2/6 | 23, 55 | No | 0 | none |
| 28 | 05, 07, 23, 30, 31, 45 | 2/6 | 23, 30 | Yes | 0 | none |
| 29 | 07, 09, 29, 33, 39, 41 | 0/6 | — | No | 0 | none |
| 30 | 02, 07, 20, 21, 38, 53 | 1/6 | 20 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 01, 07, 11, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 2 | 01, 07, 11, 13, 16, 25 | 1/6 | 13 | No | 0 | none |
| 3 | 05, 07, 08, 14, 21, 27 | 0/6 | — | No | 0 | none |
| 4 | 08, 11, 23, 24, 41, 53 | 1/6 | 23 | No | 0 | none |
| 5 | 05, 09, 16, 24, 32, 39 | 0/6 | — | No | 0 | none |
| 6 | 08, 09, 13, 18, 29, 38 | 1/6 | 13 | No | 0 | none |
| 7 | 02, 18, 23, 29, 39, 45 | 1/6 | 23 | Yes | 0 | none |
| 8 | 07, 09, 20, 31, 41, 55 | 2/6 | 20, 55 | No | 0 | none |
| 9 | 11, 27, 30, 38, 39, 55 | 2/6 | 30, 55 | No | 0 | none |
| 10 | 08, 16, 20, 26, 33, 45 | 1/6 | 20 | Yes | 0 | none |
| 11 | 07, 22, 24, 25, 26, 38 | 0/6 | — | No | 0 | none |
| 12 | 02, 05, 11, 18, 31, 33 | 0/6 | — | No | 0 | none |
| 13 | 16, 22, 27, 29, 31, 53 | 0/6 | — | No | 0 | none |
| 14 | 01, 05, 14, 20, 23, 38 | 2/6 | 20, 23 | No | 0 | none |
| 15 | 07, 13, 23, 30, 32, 33 | 3/6 | 13, 23, 30 | No | 50,000 | third |
| 16 | 09, 11, 14, 21, 22, 45 | 0/6 | — | Yes | 0 | none |
| 17 | 02, 14, 16, 25, 30, 41 | 1/6 | 30 | No | 0 | none |
| 18 | 18, 21, 23, 25, 27, 32 | 1/6 | 23 | No | 0 | none |
| 19 | 07, 14, 18, 24, 53, 55 | 1/6 | 55 | No | 0 | none |
| 20 | 01, 08, 21, 25, 31, 39 | 0/6 | — | No | 0 | none |
| 21 | 05, 11, 20, 25, 29, 32 | 1/6 | 20 | No | 0 | none |
| 22 | 05, 13, 16, 21, 38, 41 | 1/6 | 13 | No | 0 | none |
| 23 | 02, 07, 08, 26, 27, 32 | 0/6 | — | No | 0 | none |
| 24 | 01, 13, 24, 27, 41, 45 | 1/6 | 13 | Yes | 0 | none |
| 25 | 11, 13, 14, 23, 26, 39 | 2/6 | 13, 23 | No | 0 | none |
| 26 | 02, 05, 08, 13, 22, 55 | 2/6 | 13, 55 | No | 0 | none |
| 27 | 16, 21, 23, 29, 33, 55 | 2/6 | 23, 55 | No | 0 | none |
| 28 | 05, 07, 23, 30, 31, 45 | 2/6 | 23, 30 | Yes | 0 | none |
| 29 | 07, 09, 29, 33, 39, 41 | 0/6 | — | No | 0 | none |
| 30 | 02, 07, 20, 21, 38, 53 | 1/6 | 20 | No | 0 | none |

</details>

<details>
<summary>Draw #01412 — 2026-10-17 | actual: 01, 10, 11, 12, 16, 37 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-10-15T16:08:01.524033+00:00
- Actual main numbers: **01, 10, 11, 12, 16, 37**
- Actual special number: **48**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 08, 11, 13, 16, 22 | 2/6 | 11, 16 | 0 | none |
| ExponentialDecay | 05, 07, 11, 18, 25, 27 | 1/6 | 11 | 0 | none |
| LogisticProbability | 07, 11, 13, 16, 22, 25 | 2/6 | 11, 16 | 0 | none |
| RankEnsemble | 05, 07, 11, 13, 16, 22 | 2/6 | 11, 16 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 18, 22 | 2/6 | 11, 16 | No | 0 | none |
| 2 | 05, 07, 11, 18, 25, 27 | 1/6 | 11 | No | 0 | none |
| 3 | 01, 08, 14, 21, 22, 24 | 1/6 | 01 | No | 0 | none |
| 4 | 08, 16, 23, 25, 41, 53 | 1/6 | 16 | No | 0 | none |
| 5 | 08, 09, 11, 32, 39, 45 | 1/6 | 11 | No | 0 | none |
| 6 | 02, 08, 22, 27, 29, 38 | 0/6 | — | No | 0 | none |
| 7 | 07, 09, 23, 26, 29, 55 | 0/6 | — | No | 0 | none |
| 8 | 07, 31, 33, 38, 39, 53 | 0/6 | — | No | 0 | none |
| 9 | 11, 14, 29, 30, 31, 41 | 1/6 | 11 | No | 0 | none |
| 10 | 05, 14, 16, 38, 45, 55 | 1/6 | 16 | No | 0 | none |
| 11 | 01, 02, 09, 13, 25, 33 | 1/6 | 01 | No | 0 | none |
| 12 | 02, 05, 07, 20, 32, 41 | 0/6 | — | No | 0 | none |
| 13 | 08, 18, 20, 26, 30, 33 | 0/6 | — | No | 0 | none |
| 14 | 01, 11, 20, 23, 24, 38 | 2/6 | 01, 11 | No | 0 | none |
| 15 | 01, 16, 21, 26, 27, 39 | 2/6 | 01, 16 | No | 0 | none |
| 16 | 13, 14, 20, 22, 25, 39 | 0/6 | — | No | 0 | none |
| 17 | 07, 22, 24, 30, 45, 53 | 0/6 | — | No | 0 | none |
| 18 | 14, 18, 23, 27, 32, 53 | 0/6 | — | No | 0 | none |
| 19 | 02, 11, 13, 21, 53, 55 | 1/6 | 11 | No | 0 | none |
| 20 | 05, 09, 16, 18, 24, 31 | 1/6 | 16 | No | 0 | none |
| 21 | 01, 08, 13, 16, 29, 32 | 2/6 | 01, 16 | No | 0 | none |
| 22 | 05, 11, 21, 22, 26, 33 | 1/6 | 11 | No | 0 | none |
| 23 | 07, 08, 21, 25, 31, 45 | 0/6 | — | No | 0 | none |
| 24 | 01, 18, 22, 41, 45, 55 | 1/6 | 01 | No | 0 | none |
| 25 | 11, 16, 25, 30, 32, 38 | 2/6 | 11, 16 | No | 0 | none |
| 26 | 05, 08, 13, 23, 27, 31 | 0/6 | — | No | 0 | none |
| 27 | 07, 08, 09, 14, 38, 41 | 0/6 | — | No | 0 | none |
| 28 | 02, 07, 23, 30, 39, 55 | 0/6 | — | No | 0 | none |
| 29 | 07, 16, 20, 24, 26, 27 | 1/6 | 16 | No | 0 | none |
| 30 | 01, 14, 18, 25, 29, 33 | 1/6 | 01 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 18, 22 | 2/6 | 11, 16 | No | 0 | none |
| 2 | 05, 07, 11, 18, 25, 27 | 1/6 | 11 | No | 0 | none |
| 3 | 01, 08, 14, 21, 22, 24 | 1/6 | 01 | No | 0 | none |
| 4 | 08, 16, 23, 25, 41, 53 | 1/6 | 16 | No | 0 | none |
| 5 | 08, 09, 11, 32, 39, 45 | 1/6 | 11 | No | 0 | none |
| 6 | 02, 08, 22, 27, 29, 38 | 0/6 | — | No | 0 | none |
| 7 | 07, 09, 23, 26, 29, 55 | 0/6 | — | No | 0 | none |
| 8 | 07, 31, 33, 38, 39, 53 | 0/6 | — | No | 0 | none |
| 9 | 11, 14, 29, 30, 31, 41 | 1/6 | 11 | No | 0 | none |
| 10 | 05, 14, 16, 38, 45, 55 | 1/6 | 16 | No | 0 | none |
| 11 | 01, 02, 09, 13, 25, 33 | 1/6 | 01 | No | 0 | none |
| 12 | 02, 05, 07, 20, 32, 41 | 0/6 | — | No | 0 | none |
| 13 | 08, 18, 20, 26, 30, 33 | 0/6 | — | No | 0 | none |
| 14 | 01, 11, 20, 23, 24, 38 | 2/6 | 01, 11 | No | 0 | none |
| 15 | 01, 16, 21, 26, 27, 39 | 2/6 | 01, 16 | No | 0 | none |
| 16 | 13, 14, 20, 22, 25, 39 | 0/6 | — | No | 0 | none |
| 17 | 07, 22, 24, 30, 45, 53 | 0/6 | — | No | 0 | none |
| 18 | 14, 18, 23, 27, 32, 53 | 0/6 | — | No | 0 | none |
| 19 | 02, 11, 13, 21, 53, 55 | 1/6 | 11 | No | 0 | none |
| 20 | 05, 09, 16, 18, 24, 31 | 1/6 | 16 | No | 0 | none |
| 21 | 01, 08, 13, 16, 29, 32 | 2/6 | 01, 16 | No | 0 | none |
| 22 | 05, 11, 21, 22, 26, 33 | 1/6 | 11 | No | 0 | none |
| 23 | 07, 08, 21, 25, 31, 45 | 0/6 | — | No | 0 | none |
| 24 | 01, 18, 22, 41, 45, 55 | 1/6 | 01 | No | 0 | none |
| 25 | 11, 16, 25, 30, 32, 38 | 2/6 | 11, 16 | No | 0 | none |
| 26 | 05, 08, 13, 23, 27, 31 | 0/6 | — | No | 0 | none |
| 27 | 07, 08, 09, 14, 38, 41 | 0/6 | — | No | 0 | none |
| 28 | 02, 07, 23, 30, 39, 55 | 0/6 | — | No | 0 | none |
| 29 | 07, 16, 20, 24, 26, 27 | 1/6 | 16 | No | 0 | none |
| 30 | 01, 14, 18, 25, 29, 33 | 1/6 | 01 | No | 0 | none |

</details>

<details>
<summary>Draw #01411 — 2026-10-15 | actual: 07, 23, 25, 42, 45, 51 | ≥3-match tickets: 1 | payout: 50,000 VND</summary>

- Forecast generated (UTC): 2026-10-14T18:07:46.490768+00:00
- Actual main numbers: **07, 23, 25, 42, 45, 51**
- Actual special number: **04**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 08, 11, 13, 16, 22 | 1/6 | 07 | 0 | none |
| ExponentialDecay | 05, 07, 11, 13, 18, 27 | 1/6 | 07 | 0 | none |
| LogisticProbability | 13, 21, 22, 25, 27, 32 | 1/6 | 25 | 0 | none |
| RankEnsemble | 05, 07, 11, 13, 16, 22 | 1/6 | 07 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 22, 27 | 1/6 | 07 | No | 0 | none |
| 2 | 05, 07, 11, 13, 18, 27 | 1/6 | 07 | No | 0 | none |
| 3 | 01, 05, 08, 14, 16, 25 | 1/6 | 25 | No | 0 | none |
| 4 | 07, 08, 09, 21, 24, 32 | 1/6 | 07 | No | 0 | none |
| 5 | 08, 18, 22, 39, 41, 53 | 0/6 | — | No | 0 | none |
| 6 | 02, 11, 14, 24, 38, 39 | 0/6 | — | No | 0 | none |
| 7 | 07, 14, 26, 29, 41, 55 | 1/6 | 07 | No | 0 | none |
| 8 | 01, 07, 23, 31, 38, 53 | 2/6 | 07, 23 | No | 0 | none |
| 9 | 16, 18, 24, 30, 31, 55 | 0/6 | — | No | 0 | none |
| 10 | 08, 27, 29, 30, 38, 40 | 0/6 | — | No | 0 | none |
| 11 | 05, 22, 23, 24, 29, 33 | 1/6 | 23 | No | 0 | none |
| 12 | 02, 08, 13, 23, 45, 55 | 2/6 | 23, 45 | No | 0 | none |
| 13 | 08, 11, 25, 26, 31, 33 | 1/6 | 25 | No | 0 | none |
| 14 | 07, 21, 25, 30, 39, 45 | 3/6 | 07, 25, 45 | No | 50,000 | third |
| 15 | 13, 16, 32, 33, 38, 41 | 0/6 | — | No | 0 | none |
| 16 | 09, 14, 27, 33, 45, 53 | 1/6 | 45 | No | 0 | none |
| 17 | 13, 14, 21, 22, 31, 40 | 0/6 | — | No | 0 | none |
| 18 | 01, 09, 11, 22, 32, 55 | 0/6 | — | No | 0 | none |
| 19 | 02, 05, 07, 09, 16, 40 | 1/6 | 07 | No | 0 | none |
| 20 | 01, 02, 24, 25, 27, 41 | 1/6 | 25 | No | 0 | none |
| 21 | 11, 16, 18, 21, 29, 53 | 0/6 | — | No | 0 | none |
| 22 | 07, 18, 22, 25, 26, 38 | 2/6 | 07, 25 | No | 0 | none |
| 23 | 16, 23, 26, 27, 32, 39 | 1/6 | 23 | No | 0 | none |
| 24 | 01, 09, 13, 18, 29, 39 | 0/6 | — | No | 0 | none |
| 25 | 05, 09, 11, 23, 30, 41 | 1/6 | 23 | No | 0 | none |
| 26 | 07, 08, 14, 30, 32, 53 | 1/6 | 07 | No | 0 | none |
| 27 | 05, 21, 27, 38, 39, 55 | 0/6 | — | No | 0 | none |
| 28 | 01, 02, 21, 22, 26, 30 | 0/6 | — | No | 0 | none |
| 29 | 01, 07, 24, 33, 39, 40 | 1/6 | 07 | No | 0 | none |
| 30 | 02, 07, 29, 31, 41, 45 | 2/6 | 07, 45 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 22, 27 | 1/6 | 07 | No | 0 | none |
| 2 | 05, 07, 11, 13, 18, 27 | 1/6 | 07 | No | 0 | none |
| 3 | 01, 05, 08, 14, 16, 25 | 1/6 | 25 | No | 0 | none |
| 4 | 07, 08, 09, 21, 24, 32 | 1/6 | 07 | No | 0 | none |
| 5 | 08, 18, 22, 39, 41, 53 | 0/6 | — | No | 0 | none |
| 6 | 02, 11, 14, 24, 38, 39 | 0/6 | — | No | 0 | none |
| 7 | 07, 14, 26, 29, 41, 55 | 1/6 | 07 | No | 0 | none |
| 8 | 01, 07, 23, 31, 38, 53 | 2/6 | 07, 23 | No | 0 | none |
| 9 | 16, 18, 24, 30, 31, 55 | 0/6 | — | No | 0 | none |
| 10 | 08, 27, 29, 30, 38, 40 | 0/6 | — | No | 0 | none |
| 11 | 05, 22, 23, 24, 29, 33 | 1/6 | 23 | No | 0 | none |
| 12 | 02, 08, 13, 23, 45, 55 | 2/6 | 23, 45 | No | 0 | none |
| 13 | 08, 11, 25, 26, 31, 33 | 1/6 | 25 | No | 0 | none |
| 14 | 07, 21, 25, 30, 39, 45 | 3/6 | 07, 25, 45 | No | 50,000 | third |
| 15 | 13, 16, 32, 33, 38, 41 | 0/6 | — | No | 0 | none |
| 16 | 09, 14, 27, 33, 45, 53 | 1/6 | 45 | No | 0 | none |
| 17 | 13, 14, 21, 22, 31, 40 | 0/6 | — | No | 0 | none |
| 18 | 01, 09, 11, 22, 32, 55 | 0/6 | — | No | 0 | none |
| 19 | 02, 05, 07, 09, 16, 40 | 1/6 | 07 | No | 0 | none |
| 20 | 01, 02, 24, 25, 27, 41 | 1/6 | 25 | No | 0 | none |
| 21 | 11, 16, 18, 21, 29, 53 | 0/6 | — | No | 0 | none |
| 22 | 07, 18, 22, 25, 26, 38 | 2/6 | 07, 25 | No | 0 | none |
| 23 | 16, 23, 26, 27, 32, 39 | 1/6 | 23 | No | 0 | none |
| 24 | 01, 09, 13, 18, 29, 39 | 0/6 | — | No | 0 | none |
| 25 | 05, 09, 11, 23, 30, 41 | 1/6 | 23 | No | 0 | none |
| 26 | 07, 08, 14, 30, 32, 53 | 1/6 | 07 | No | 0 | none |
| 27 | 05, 21, 27, 38, 39, 55 | 0/6 | — | No | 0 | none |
| 28 | 01, 02, 21, 22, 26, 30 | 0/6 | — | No | 0 | none |
| 29 | 01, 07, 24, 33, 39, 40 | 1/6 | 07 | No | 0 | none |
| 30 | 02, 07, 29, 31, 41, 45 | 2/6 | 07, 45 | No | 0 | none |

</details>

<details>
<summary>Draw #01410 — 2026-10-13 | actual: 02, 14, 27, 40, 50, 53 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-10-12T21:51:13.731627+00:00
- Actual main numbers: **02, 14, 27, 40, 50, 53**
- Actual special number: **26**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 08, 11, 13, 16, 22 | 0/6 | — | 0 | none |
| ExponentialDecay | 05, 07, 11, 13, 16, 18 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 13, 16, 22, 25, 32 | 0/6 | — | 0 | none |
| RankEnsemble | 05, 07, 11, 13, 16, 22 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 2 | 05, 07, 08, 11, 13, 16 | 0/6 | — | No | 0 | none |
| 3 | 01, 13, 24, 25, 27, 41 | 1/6 | 27 | No | 0 | none |
| 4 | 01, 08, 09, 14, 22, 39 | 1/6 | 14 | No | 0 | none |
| 5 | 11, 14, 21, 24, 32, 38 | 1/6 | 14 | No | 0 | none |
| 6 | 07, 27, 29, 31, 39, 55 | 1/6 | 27 | No | 0 | none |
| 7 | 07, 09, 23, 26, 38, 53 | 1/6 | 53 | Yes | 0 | none |
| 8 | 16, 26, 27, 32, 33, 39 | 1/6 | 27 | Yes | 0 | none |
| 9 | 01, 11, 23, 29, 30, 45 | 0/6 | — | No | 0 | none |
| 10 | 02, 07, 14, 30, 33, 43 | 2/6 | 02, 14 | No | 0 | none |
| 11 | 09, 13, 18, 24, 31, 45 | 0/6 | — | No | 0 | none |
| 12 | 05, 09, 16, 21, 25, 30 | 0/6 | — | No | 0 | none |
| 13 | 05, 18, 22, 27, 38, 55 | 1/6 | 27 | No | 0 | none |
| 14 | 11, 18, 25, 39, 43, 53 | 1/6 | 53 | No | 0 | none |
| 15 | 07, 08, 25, 32, 41, 45 | 0/6 | — | No | 0 | none |
| 16 | 01, 02, 13, 21, 26, 41 | 1/6 | 02 | Yes | 0 | none |
| 17 | 02, 16, 22, 24, 29, 53 | 2/6 | 02, 53 | No | 0 | none |
| 18 | 02, 08, 09, 11, 27, 31 | 2/6 | 02, 27 | No | 0 | none |
| 19 | 01, 05, 07, 18, 29, 32 | 0/6 | — | No | 0 | none |
| 20 | 13, 14, 23, 25, 27, 29 | 2/6 | 14, 27 | No | 0 | none |
| 21 | 01, 08, 16, 31, 38, 43 | 0/6 | — | No | 0 | none |
| 22 | 09, 11, 22, 33, 41, 55 | 0/6 | — | No | 0 | none |
| 23 | 07, 23, 24, 38, 39, 41 | 0/6 | — | No | 0 | none |
| 24 | 08, 13, 30, 32, 53, 55 | 1/6 | 53 | No | 0 | none |
| 25 | 14, 16, 18, 41, 45, 55 | 1/6 | 14 | No | 0 | none |
| 26 | 05, 11, 24, 26, 43, 55 | 0/6 | — | Yes | 0 | none |
| 27 | 07, 21, 27, 33, 45, 53 | 2/6 | 27, 53 | No | 0 | none |
| 28 | 07, 14, 26, 30, 31, 55 | 1/6 | 14 | Yes | 0 | none |
| 29 | 02, 05, 09, 13, 32, 43 | 1/6 | 02 | No | 0 | none |
| 30 | 01, 07, 21, 22, 24, 25 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 2 | 05, 07, 08, 11, 13, 16 | 0/6 | — | No | 0 | none |
| 3 | 01, 13, 24, 25, 27, 41 | 1/6 | 27 | No | 0 | none |
| 4 | 01, 08, 09, 14, 22, 39 | 1/6 | 14 | No | 0 | none |
| 5 | 11, 14, 21, 24, 32, 38 | 1/6 | 14 | No | 0 | none |
| 6 | 07, 27, 29, 31, 39, 55 | 1/6 | 27 | No | 0 | none |
| 7 | 07, 09, 23, 26, 38, 53 | 1/6 | 53 | Yes | 0 | none |
| 8 | 16, 26, 27, 32, 33, 39 | 1/6 | 27 | Yes | 0 | none |
| 9 | 01, 11, 23, 29, 30, 45 | 0/6 | — | No | 0 | none |
| 10 | 02, 07, 14, 30, 33, 43 | 2/6 | 02, 14 | No | 0 | none |
| 11 | 09, 13, 18, 24, 31, 45 | 0/6 | — | No | 0 | none |
| 12 | 05, 09, 16, 21, 25, 30 | 0/6 | — | No | 0 | none |
| 13 | 05, 18, 22, 27, 38, 55 | 1/6 | 27 | No | 0 | none |
| 14 | 11, 18, 25, 39, 43, 53 | 1/6 | 53 | No | 0 | none |
| 15 | 07, 08, 25, 32, 41, 45 | 0/6 | — | No | 0 | none |
| 16 | 01, 02, 13, 21, 26, 41 | 1/6 | 02 | Yes | 0 | none |
| 17 | 02, 16, 22, 24, 29, 53 | 2/6 | 02, 53 | No | 0 | none |
| 18 | 02, 08, 09, 11, 27, 31 | 2/6 | 02, 27 | No | 0 | none |
| 19 | 01, 05, 07, 18, 29, 32 | 0/6 | — | No | 0 | none |
| 20 | 13, 14, 23, 25, 27, 29 | 2/6 | 14, 27 | No | 0 | none |
| 21 | 01, 08, 16, 31, 38, 43 | 0/6 | — | No | 0 | none |
| 22 | 09, 11, 22, 33, 41, 55 | 0/6 | — | No | 0 | none |
| 23 | 07, 23, 24, 38, 39, 41 | 0/6 | — | No | 0 | none |
| 24 | 08, 13, 30, 32, 53, 55 | 1/6 | 53 | No | 0 | none |
| 25 | 14, 16, 18, 41, 45, 55 | 1/6 | 14 | No | 0 | none |
| 26 | 05, 11, 24, 26, 43, 55 | 0/6 | — | Yes | 0 | none |
| 27 | 07, 21, 27, 33, 45, 53 | 2/6 | 27, 53 | No | 0 | none |
| 28 | 07, 14, 26, 30, 31, 55 | 1/6 | 14 | Yes | 0 | none |
| 29 | 02, 05, 09, 13, 32, 43 | 1/6 | 02 | No | 0 | none |
| 30 | 01, 07, 21, 22, 24, 25 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01409 — 2026-10-10 | actual: 14, 17, 21, 23, 24, 39 | ≥3-match tickets: 1 | payout: 50,000 VND</summary>

- Forecast generated (UTC): 2026-10-09T18:57:00.685976+00:00
- Actual main numbers: **14, 17, 21, 23, 24, 39**
- Actual special number: **30**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 08, 11, 13, 16, 22 | 0/6 | — | 0 | none |
| ExponentialDecay | 05, 07, 11, 13, 16, 18 | 0/6 | — | 0 | none |
| LogisticProbability | 07, 11, 16, 22, 25, 32 | 0/6 | — | 0 | none |
| RankEnsemble | 05, 07, 11, 13, 16, 22 | 0/6 | — | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 2 | 07, 11, 16, 22, 25, 32 | 0/6 | — | No | 0 | none |
| 3 | 01, 05, 07, 08, 27, 41 | 0/6 | — | No | 0 | none |
| 4 | 05, 09, 13, 24, 25, 38 | 1/6 | 24 | No | 0 | none |
| 5 | 08, 11, 31, 38, 39, 55 | 1/6 | 39 | No | 0 | none |
| 6 | 07, 21, 24, 29, 31, 53 | 2/6 | 21, 24 | No | 0 | none |
| 7 | 07, 09, 14, 26, 28, 55 | 1/6 | 14 | No | 0 | none |
| 8 | 05, 14, 16, 21, 33, 39 | 3/6 | 14, 21, 39 | No | 50,000 | third |
| 9 | 02, 05, 11, 26, 29, 45 | 0/6 | — | No | 0 | none |
| 10 | 07, 20, 30, 33, 38, 45 | 0/6 | — | Yes | 0 | none |
| 11 | 02, 08, 14, 22, 24, 30 | 2/6 | 14, 24 | Yes | 0 | none |
| 12 | 08, 18, 25, 28, 33, 53 | 0/6 | — | No | 0 | none |
| 13 | 01, 09, 16, 18, 31, 45 | 0/6 | — | No | 0 | none |
| 14 | 08, 13, 20, 21, 26, 32 | 1/6 | 21 | No | 0 | none |
| 15 | 01, 11, 20, 24, 27, 28 | 1/6 | 24 | No | 0 | none |
| 16 | 02, 07, 13, 27, 39, 53 | 1/6 | 39 | No | 0 | none |
| 17 | 01, 05, 22, 32, 53, 55 | 0/6 | — | No | 0 | none |
| 18 | 08, 16, 27, 29, 38, 41 | 0/6 | — | No | 0 | none |
| 19 | 09, 11, 18, 21, 30, 41 | 1/6 | 21 | Yes | 0 | none |
| 20 | 05, 07, 14, 18, 32, 38 | 1/6 | 14 | No | 0 | none |
| 21 | 22, 25, 26, 27, 31, 33 | 0/6 | — | No | 0 | none |
| 22 | 13, 16, 24, 41, 45, 55 | 1/6 | 24 | No | 0 | none |
| 23 | 11, 14, 20, 25, 41, 53 | 1/6 | 14 | No | 0 | none |
| 24 | 01, 07, 08, 09, 29, 39 | 1/6 | 39 | No | 0 | none |
| 25 | 21, 22, 28, 39, 41, 45 | 2/6 | 21, 39 | No | 0 | none |
| 26 | 01, 16, 26, 30, 38, 53 | 0/6 | — | Yes | 0 | none |
| 27 | 01, 13, 14, 25, 29, 31 | 1/6 | 14 | No | 0 | none |
| 28 | 01, 02, 11, 13, 32, 33 | 0/6 | — | No | 0 | none |
| 29 | 02, 07, 21, 25, 30, 55 | 1/6 | 21 | Yes | 0 | none |
| 30 | 07, 24, 26, 28, 31, 41 | 1/6 | 24 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 11, 13, 16, 18, 22 | 0/6 | — | No | 0 | none |
| 2 | 07, 11, 16, 22, 25, 32 | 0/6 | — | No | 0 | none |
| 3 | 01, 05, 07, 08, 27, 41 | 0/6 | — | No | 0 | none |
| 4 | 05, 09, 13, 24, 25, 38 | 1/6 | 24 | No | 0 | none |
| 5 | 08, 11, 31, 38, 39, 55 | 1/6 | 39 | No | 0 | none |
| 6 | 07, 21, 24, 29, 31, 53 | 2/6 | 21, 24 | No | 0 | none |
| 7 | 07, 09, 14, 26, 28, 55 | 1/6 | 14 | No | 0 | none |
| 8 | 05, 14, 16, 21, 33, 39 | 3/6 | 14, 21, 39 | No | 50,000 | third |
| 9 | 02, 05, 11, 26, 29, 45 | 0/6 | — | No | 0 | none |
| 10 | 07, 20, 30, 33, 38, 45 | 0/6 | — | Yes | 0 | none |
| 11 | 02, 08, 14, 22, 24, 30 | 2/6 | 14, 24 | Yes | 0 | none |
| 12 | 08, 18, 25, 28, 33, 53 | 0/6 | — | No | 0 | none |
| 13 | 01, 09, 16, 18, 31, 45 | 0/6 | — | No | 0 | none |
| 14 | 08, 13, 20, 21, 26, 32 | 1/6 | 21 | No | 0 | none |
| 15 | 01, 11, 20, 24, 27, 28 | 1/6 | 24 | No | 0 | none |
| 16 | 02, 07, 13, 27, 39, 53 | 1/6 | 39 | No | 0 | none |
| 17 | 01, 05, 22, 32, 53, 55 | 0/6 | — | No | 0 | none |
| 18 | 08, 16, 27, 29, 38, 41 | 0/6 | — | No | 0 | none |
| 19 | 09, 11, 18, 21, 30, 41 | 1/6 | 21 | Yes | 0 | none |
| 20 | 05, 07, 14, 18, 32, 38 | 1/6 | 14 | No | 0 | none |
| 21 | 22, 25, 26, 27, 31, 33 | 0/6 | — | No | 0 | none |
| 22 | 13, 16, 24, 41, 45, 55 | 1/6 | 24 | No | 0 | none |
| 23 | 11, 14, 20, 25, 41, 53 | 1/6 | 14 | No | 0 | none |
| 24 | 01, 07, 08, 09, 29, 39 | 1/6 | 39 | No | 0 | none |
| 25 | 21, 22, 28, 39, 41, 45 | 2/6 | 21, 39 | No | 0 | none |
| 26 | 01, 16, 26, 30, 38, 53 | 0/6 | — | Yes | 0 | none |
| 27 | 01, 13, 14, 25, 29, 31 | 1/6 | 14 | No | 0 | none |
| 28 | 01, 02, 11, 13, 32, 33 | 0/6 | — | No | 0 | none |
| 29 | 02, 07, 21, 25, 30, 55 | 1/6 | 21 | Yes | 0 | none |
| 30 | 07, 24, 26, 28, 31, 41 | 1/6 | 24 | No | 0 | none |

</details>

<details>
<summary>Draw #01408 — 2026-10-08 | actual: 01, 07, 12, 27, 31, 52 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-10-07T19:27:57.366966+00:00
- Actual main numbers: **01, 07, 12, 27, 31, 52**
- Actual special number: **06**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 07, 08, 11, 13, 16, 22 | 1/6 | 07 | 0 | none |
| ExponentialDecay | 05, 07, 11, 13, 16, 18 | 1/6 | 07 | 0 | none |
| LogisticProbability | 07, 11, 16, 22, 25, 32 | 1/6 | 07 | 0 | none |
| RankEnsemble | 05, 07, 08, 11, 16, 22 | 1/6 | 07 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 08, 11, 13, 16, 22 | 1/6 | 07 | No | 0 | none |
| 2 | 05, 07, 11, 13, 16, 18 | 1/6 | 07 | No | 0 | none |
| 3 | 01, 05, 22, 24, 25, 41 | 1/6 | 01 | No | 0 | none |
| 4 | 09, 11, 25, 27, 32, 55 | 1/6 | 27 | No | 0 | none |
| 5 | 07, 25, 29, 38, 39, 53 | 1/6 | 07 | No | 0 | none |
| 6 | 05, 08, 09, 14, 26, 38 | 0/6 | — | No | 0 | none |
| 7 | 11, 21, 24, 28, 38, 45 | 0/6 | — | No | 0 | none |
| 8 | 14, 16, 21, 25, 33, 43 | 0/6 | — | No | 0 | none |
| 9 | 07, 26, 28, 31, 41, 55 | 2/6 | 07, 31 | No | 0 | none |
| 10 | 14, 18, 22, 32, 39, 45 | 0/6 | — | No | 0 | none |
| 11 | 01, 02, 11, 26, 29, 33 | 1/6 | 01 | No | 0 | none |
| 12 | 16, 20, 24, 27, 31, 53 | 2/6 | 27, 31 | No | 0 | none |
| 13 | 01, 07, 09, 18, 20, 21 | 2/6 | 01, 07 | No | 0 | none |
| 14 | 02, 13, 22, 38, 43, 55 | 0/6 | — | No | 0 | none |
| 15 | 08, 11, 20, 39, 41, 43 | 0/6 | — | No | 0 | none |
| 16 | 09, 16, 28, 29, 32, 41 | 0/6 | — | No | 0 | none |
| 17 | 02, 07, 08, 24, 32, 33 | 1/6 | 07 | No | 0 | none |
| 18 | 05, 08, 21, 22, 27, 29 | 1/6 | 27 | No | 0 | none |
| 19 | 01, 05, 11, 14, 53, 55 | 1/6 | 01 | No | 0 | none |
| 20 | 13, 20, 25, 26, 27, 45 | 1/6 | 27 | No | 0 | none |
| 21 | 01, 08, 16, 31, 32, 38 | 2/6 | 01, 31 | No | 0 | none |
| 22 | 02, 07, 14, 27, 41, 45 | 2/6 | 07, 27 | No | 0 | none |
| 23 | 09, 18, 22, 28, 33, 53 | 0/6 | — | No | 0 | none |
| 24 | 09, 11, 22, 25, 31, 39 | 1/6 | 31 | No | 0 | none |
| 25 | 01, 09, 13, 24, 39, 55 | 1/6 | 01 | No | 0 | none |
| 26 | 16, 18, 24, 29, 45, 55 | 0/6 | — | No | 0 | none |
| 27 | 05, 07, 26, 32, 43, 53 | 1/6 | 07 | No | 0 | none |
| 28 | 11, 18, 27, 33, 38, 41 | 1/6 | 27 | No | 0 | none |
| 29 | 08, 13, 21, 25, 41, 53 | 0/6 | — | No | 0 | none |
| 30 | 02, 16, 21, 26, 28, 39 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 07, 08, 11, 13, 16, 22 | 1/6 | 07 | No | 0 | none |
| 2 | 05, 07, 11, 13, 16, 18 | 1/6 | 07 | No | 0 | none |
| 3 | 01, 05, 22, 24, 25, 41 | 1/6 | 01 | No | 0 | none |
| 4 | 09, 11, 25, 27, 32, 55 | 1/6 | 27 | No | 0 | none |
| 5 | 07, 25, 29, 38, 39, 53 | 1/6 | 07 | No | 0 | none |
| 6 | 05, 08, 09, 14, 26, 38 | 0/6 | — | No | 0 | none |
| 7 | 11, 21, 24, 28, 38, 45 | 0/6 | — | No | 0 | none |
| 8 | 14, 16, 21, 25, 33, 43 | 0/6 | — | No | 0 | none |
| 9 | 07, 26, 28, 31, 41, 55 | 2/6 | 07, 31 | No | 0 | none |
| 10 | 14, 18, 22, 32, 39, 45 | 0/6 | — | No | 0 | none |
| 11 | 01, 02, 11, 26, 29, 33 | 1/6 | 01 | No | 0 | none |
| 12 | 16, 20, 24, 27, 31, 53 | 2/6 | 27, 31 | No | 0 | none |
| 13 | 01, 07, 09, 18, 20, 21 | 2/6 | 01, 07 | No | 0 | none |
| 14 | 02, 13, 22, 38, 43, 55 | 0/6 | — | No | 0 | none |
| 15 | 08, 11, 20, 39, 41, 43 | 0/6 | — | No | 0 | none |
| 16 | 09, 16, 28, 29, 32, 41 | 0/6 | — | No | 0 | none |
| 17 | 02, 07, 08, 24, 32, 33 | 1/6 | 07 | No | 0 | none |
| 18 | 05, 08, 21, 22, 27, 29 | 1/6 | 27 | No | 0 | none |
| 19 | 01, 05, 11, 14, 53, 55 | 1/6 | 01 | No | 0 | none |
| 20 | 13, 20, 25, 26, 27, 45 | 1/6 | 27 | No | 0 | none |
| 21 | 01, 08, 16, 31, 32, 38 | 2/6 | 01, 31 | No | 0 | none |
| 22 | 02, 07, 14, 27, 41, 45 | 2/6 | 07, 27 | No | 0 | none |
| 23 | 09, 18, 22, 28, 33, 53 | 0/6 | — | No | 0 | none |
| 24 | 09, 11, 22, 25, 31, 39 | 1/6 | 31 | No | 0 | none |
| 25 | 01, 09, 13, 24, 39, 55 | 1/6 | 01 | No | 0 | none |
| 26 | 16, 18, 24, 29, 45, 55 | 0/6 | — | No | 0 | none |
| 27 | 05, 07, 26, 32, 43, 53 | 1/6 | 07 | No | 0 | none |
| 28 | 11, 18, 27, 33, 38, 41 | 1/6 | 27 | No | 0 | none |
| 29 | 08, 13, 21, 25, 41, 53 | 0/6 | — | No | 0 | none |
| 30 | 02, 16, 21, 26, 28, 39 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01407 — 2026-10-06 | actual: 06, 07, 18, 20, 24, 27 | ≥3-match tickets: 1 | payout: 50,000 VND</summary>

- Forecast generated (UTC): 2026-10-05T21:22:46.413434+00:00
- Actual main numbers: **06, 07, 18, 20, 24, 27**
- Actual special number: **01**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 05, 08, 11, 13, 16, 22 | 0/6 | — | 0 | none |
| ExponentialDecay | 05, 07, 08, 11, 13, 16 | 1/6 | 07 | 0 | none |
| LogisticProbability | 07, 11, 16, 22, 25, 32 | 1/6 | 07 | 0 | none |
| RankEnsemble | 05, 07, 08, 11, 16, 22 | 1/6 | 07 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 08, 11, 13, 16, 22 | 0/6 | — | No | 0 | none |
| 2 | 07, 11, 16, 22, 25, 32 | 1/6 | 07 | No | 0 | none |
| 3 | 01, 09, 11, 18, 38, 41 | 1/6 | 18 | Yes | 0 | none |
| 4 | 07, 13, 18, 29, 39, 55 | 2/6 | 07, 18 | No | 0 | none |
| 5 | 05, 07, 14, 21, 41, 53 | 1/6 | 07 | No | 0 | none |
| 6 | 08, 09, 14, 25, 31, 55 | 0/6 | — | No | 0 | none |
| 7 | 11, 24, 31, 33, 39, 53 | 1/6 | 24 | No | 0 | none |
| 8 | 16, 21, 24, 38, 45, 55 | 1/6 | 24 | No | 0 | none |
| 9 | 14, 18, 22, 26, 33, 45 | 1/6 | 18 | No | 0 | none |
| 10 | 02, 11, 14, 27, 29, 47 | 1/6 | 27 | No | 0 | none |
| 11 | 02, 16, 26, 39, 41, 43 | 0/6 | — | No | 0 | none |
| 12 | 01, 13, 25, 28, 45, 53 | 0/6 | — | Yes | 0 | none |
| 13 | 05, 25, 29, 33, 38, 43 | 0/6 | — | No | 0 | none |
| 14 | 01, 07, 08, 24, 26, 27 | 3/6 | 07, 24, 27 | Yes | 50,000 | third |
| 15 | 09, 21, 22, 28, 39, 47 | 0/6 | — | No | 0 | none |
| 16 | 05, 11, 26, 28, 32, 55 | 0/6 | — | No | 0 | none |
| 17 | 09, 16, 18, 27, 32, 53 | 2/6 | 18, 27 | No | 0 | none |
| 18 | 13, 31, 32, 38, 41, 47 | 0/6 | — | No | 0 | none |
| 19 | 02, 08, 13, 18, 21, 25 | 1/6 | 18 | No | 0 | none |
| 20 | 01, 22, 27, 33, 41, 55 | 1/6 | 27 | Yes | 0 | none |
| 21 | 01, 07, 11, 21, 31, 43 | 1/6 | 07 | Yes | 0 | none |
| 22 | 01, 05, 16, 29, 31, 45 | 0/6 | — | Yes | 0 | none |
| 23 | 01, 08, 14, 32, 38, 39 | 0/6 | — | Yes | 0 | none |
| 24 | 02, 07, 09, 22, 38, 53 | 1/6 | 07 | No | 0 | none |
| 25 | 08, 09, 11, 29, 41, 45 | 0/6 | — | No | 0 | none |
| 26 | 13, 14, 16, 24, 28, 43 | 1/6 | 24 | No | 0 | none |
| 27 | 05, 18, 22, 24, 25, 47 | 2/6 | 18, 24 | No | 0 | none |
| 28 | 11, 13, 21, 26, 33, 38 | 0/6 | — | No | 0 | none |
| 29 | 07, 08, 16, 28, 33, 47 | 1/6 | 07 | No | 0 | none |
| 30 | 05, 07, 09, 13, 27, 39 | 2/6 | 07, 27 | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 08, 11, 13, 16, 22 | 0/6 | — | No | 0 | none |
| 2 | 07, 11, 16, 22, 25, 32 | 1/6 | 07 | No | 0 | none |
| 3 | 01, 09, 11, 18, 38, 41 | 1/6 | 18 | Yes | 0 | none |
| 4 | 07, 13, 18, 29, 39, 55 | 2/6 | 07, 18 | No | 0 | none |
| 5 | 05, 07, 14, 21, 41, 53 | 1/6 | 07 | No | 0 | none |
| 6 | 08, 09, 14, 25, 31, 55 | 0/6 | — | No | 0 | none |
| 7 | 11, 24, 31, 33, 39, 53 | 1/6 | 24 | No | 0 | none |
| 8 | 16, 21, 24, 38, 45, 55 | 1/6 | 24 | No | 0 | none |
| 9 | 14, 18, 22, 26, 33, 45 | 1/6 | 18 | No | 0 | none |
| 10 | 02, 11, 14, 27, 29, 47 | 1/6 | 27 | No | 0 | none |
| 11 | 02, 16, 26, 39, 41, 43 | 0/6 | — | No | 0 | none |
| 12 | 01, 13, 25, 28, 45, 53 | 0/6 | — | Yes | 0 | none |
| 13 | 05, 25, 29, 33, 38, 43 | 0/6 | — | No | 0 | none |
| 14 | 01, 07, 08, 24, 26, 27 | 3/6 | 07, 24, 27 | Yes | 50,000 | third |
| 15 | 09, 21, 22, 28, 39, 47 | 0/6 | — | No | 0 | none |
| 16 | 05, 11, 26, 28, 32, 55 | 0/6 | — | No | 0 | none |
| 17 | 09, 16, 18, 27, 32, 53 | 2/6 | 18, 27 | No | 0 | none |
| 18 | 13, 31, 32, 38, 41, 47 | 0/6 | — | No | 0 | none |
| 19 | 02, 08, 13, 18, 21, 25 | 1/6 | 18 | No | 0 | none |
| 20 | 01, 22, 27, 33, 41, 55 | 1/6 | 27 | Yes | 0 | none |
| 21 | 01, 07, 11, 21, 31, 43 | 1/6 | 07 | Yes | 0 | none |
| 22 | 01, 05, 16, 29, 31, 45 | 0/6 | — | Yes | 0 | none |
| 23 | 01, 08, 14, 32, 38, 39 | 0/6 | — | Yes | 0 | none |
| 24 | 02, 07, 09, 22, 38, 53 | 1/6 | 07 | No | 0 | none |
| 25 | 08, 09, 11, 29, 41, 45 | 0/6 | — | No | 0 | none |
| 26 | 13, 14, 16, 24, 28, 43 | 1/6 | 24 | No | 0 | none |
| 27 | 05, 18, 22, 24, 25, 47 | 2/6 | 18, 24 | No | 0 | none |
| 28 | 11, 13, 21, 26, 33, 38 | 0/6 | — | No | 0 | none |
| 29 | 07, 08, 16, 28, 33, 47 | 1/6 | 07 | No | 0 | none |
| 30 | 05, 07, 09, 13, 27, 39 | 2/6 | 07, 27 | No | 0 | none |

</details>

<details>
<summary>Draw #01406 — 2026-10-03 | actual: 07, 11, 13, 16, 18, 54 | ≥3-match tickets: 2 | payout: 100,000 VND</summary>

- Forecast generated (UTC): 2026-10-02T18:36:33.757623+00:00
- Actual main numbers: **07, 11, 13, 16, 18, 54**
- Actual special number: **41**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 05, 08, 11, 13, 16, 22 | 3/6 | 11, 13, 16 | 50,000 | third |
| ExponentialDecay | 05, 08, 09, 11, 22, 25 | 1/6 | 11 | 0 | none |
| LogisticProbability | 07, 08, 11, 16, 22, 32 | 3/6 | 07, 11, 16 | 50,000 | third |
| RankEnsemble | 05, 08, 09, 11, 16, 22 | 2/6 | 11, 16 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 08, 11, 16, 22, 25 | 2/6 | 11, 16 | No | 0 | none |
| 2 | 07, 08, 11, 16, 22, 32 | 3/6 | 07, 11, 16 | No | 50,000 | third |
| 3 | 05, 07, 09, 13, 38, 41 | 2/6 | 07, 13 | Yes | 0 | none |
| 4 | 01, 08, 13, 29, 39, 55 | 1/6 | 13 | No | 0 | none |
| 5 | 01, 09, 14, 18, 22, 53 | 1/6 | 18 | No | 0 | none |
| 6 | 11, 13, 14, 21, 24, 47 | 2/6 | 11, 13 | No | 0 | none |
| 7 | 08, 09, 21, 31, 33, 45 | 0/6 | — | No | 0 | none |
| 8 | 01, 02, 05, 24, 31, 32 | 0/6 | — | No | 0 | none |
| 9 | 02, 13, 22, 26, 27, 33 | 1/6 | 13 | No | 0 | none |
| 10 | 11, 26, 38, 45, 53, 55 | 1/6 | 11 | No | 0 | none |
| 11 | 02, 08, 18, 30, 41, 47 | 1/6 | 18 | Yes | 0 | none |
| 12 | 09, 16, 24, 27, 43, 55 | 1/6 | 16 | No | 0 | none |
| 13 | 05, 14, 30, 33, 39, 43 | 0/6 | — | No | 0 | none |
| 14 | 21, 22, 25, 29, 30, 38 | 0/6 | — | No | 0 | none |
| 15 | 02, 07, 09, 11, 25, 39 | 2/6 | 07, 11 | No | 0 | none |
| 16 | 08, 14, 25, 27, 32, 38 | 0/6 | — | No | 0 | none |
| 17 | 13, 16, 25, 31, 41, 53 | 2/6 | 13, 16 | Yes | 0 | none |
| 18 | 05, 07, 18, 21, 26, 55 | 2/6 | 07, 18 | No | 0 | none |
| 19 | 22, 32, 39, 41, 47, 55 | 0/6 | — | Yes | 0 | none |
| 20 | 01, 11, 27, 29, 33, 41 | 1/6 | 11 | Yes | 0 | none |
| 21 | 07, 08, 24, 29, 43, 53 | 1/6 | 07 | No | 0 | none |
| 22 | 01, 07, 16, 38, 45, 47 | 2/6 | 07, 16 | No | 0 | none |
| 23 | 05, 09, 26, 29, 32, 47 | 0/6 | — | No | 0 | none |
| 24 | 18, 22, 31, 38, 39, 43 | 1/6 | 18 | No | 0 | none |
| 25 | 11, 13, 18, 30, 32, 45 | 3/6 | 11, 13, 18 | No | 50,000 | third |
| 26 | 08, 14, 24, 26, 41, 45 | 0/6 | — | Yes | 0 | none |
| 27 | 02, 05, 16, 21, 39, 53 | 1/6 | 16 | No | 0 | none |
| 28 | 05, 13, 22, 24, 27, 45 | 1/6 | 13 | No | 0 | none |
| 29 | 02, 11, 14, 29, 31, 55 | 1/6 | 11 | No | 0 | none |
| 30 | 05, 08, 33, 38, 53, 55 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 08, 11, 16, 22, 25 | 2/6 | 11, 16 | No | 0 | none |
| 2 | 07, 08, 11, 16, 22, 32 | 3/6 | 07, 11, 16 | No | 50,000 | third |
| 3 | 05, 07, 09, 13, 38, 41 | 2/6 | 07, 13 | Yes | 0 | none |
| 4 | 01, 08, 13, 29, 39, 55 | 1/6 | 13 | No | 0 | none |
| 5 | 01, 09, 14, 18, 22, 53 | 1/6 | 18 | No | 0 | none |
| 6 | 11, 13, 14, 21, 24, 47 | 2/6 | 11, 13 | No | 0 | none |
| 7 | 08, 09, 21, 31, 33, 45 | 0/6 | — | No | 0 | none |
| 8 | 01, 02, 05, 24, 31, 32 | 0/6 | — | No | 0 | none |
| 9 | 02, 13, 22, 26, 27, 33 | 1/6 | 13 | No | 0 | none |
| 10 | 11, 26, 38, 45, 53, 55 | 1/6 | 11 | No | 0 | none |
| 11 | 02, 08, 18, 30, 41, 47 | 1/6 | 18 | Yes | 0 | none |
| 12 | 09, 16, 24, 27, 43, 55 | 1/6 | 16 | No | 0 | none |
| 13 | 05, 14, 30, 33, 39, 43 | 0/6 | — | No | 0 | none |
| 14 | 21, 22, 25, 29, 30, 38 | 0/6 | — | No | 0 | none |
| 15 | 02, 07, 09, 11, 25, 39 | 2/6 | 07, 11 | No | 0 | none |
| 16 | 08, 14, 25, 27, 32, 38 | 0/6 | — | No | 0 | none |
| 17 | 13, 16, 25, 31, 41, 53 | 2/6 | 13, 16 | Yes | 0 | none |
| 18 | 05, 07, 18, 21, 26, 55 | 2/6 | 07, 18 | No | 0 | none |
| 19 | 22, 32, 39, 41, 47, 55 | 0/6 | — | Yes | 0 | none |
| 20 | 01, 11, 27, 29, 33, 41 | 1/6 | 11 | Yes | 0 | none |
| 21 | 07, 08, 24, 29, 43, 53 | 1/6 | 07 | No | 0 | none |
| 22 | 01, 07, 16, 38, 45, 47 | 2/6 | 07, 16 | No | 0 | none |
| 23 | 05, 09, 26, 29, 32, 47 | 0/6 | — | No | 0 | none |
| 24 | 18, 22, 31, 38, 39, 43 | 1/6 | 18 | No | 0 | none |
| 25 | 11, 13, 18, 30, 32, 45 | 3/6 | 11, 13, 18 | No | 50,000 | third |
| 26 | 08, 14, 24, 26, 41, 45 | 0/6 | — | Yes | 0 | none |
| 27 | 02, 05, 16, 21, 39, 53 | 1/6 | 16 | No | 0 | none |
| 28 | 05, 13, 22, 24, 27, 45 | 1/6 | 13 | No | 0 | none |
| 29 | 02, 11, 14, 29, 31, 55 | 1/6 | 11 | No | 0 | none |
| 30 | 05, 08, 33, 38, 53, 55 | 0/6 | — | No | 0 | none |

</details>

<details>
<summary>Draw #01405 — 2026-10-01 | actual: 04, 05, 13, 34, 52, 55 | ≥3-match tickets: 0 | payout: 0 VND</summary>

- Forecast generated (UTC): 2026-10-01T02:21:22.281174+00:00
- Actual main numbers: **04, 05, 13, 34, 52, 55**
- Actual special number: **15**

**Single-line model predictions and outcomes**

| Model | Forecast numbers | Main matches | Matched numbers | Payout (VND) | Prize |
|---|---|---:|---|---:|---|
| Bayesian | 05, 08, 11, 16, 22, 41 | 1/6 | 05 | 0 | none |
| ExponentialDecay | 05, 08, 09, 11, 22, 25 | 1/6 | 05 | 0 | none |
| LogisticProbability | 08, 16, 22, 32, 47, 53 | 0/6 | — | 0 | none |
| RankEnsemble | 05, 08, 09, 11, 16, 22 | 1/6 | 05 | 0 | none |

**PortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 08, 11, 16, 22, 25 | 1/6 | 05 | No | 0 | none |
| 2 | 08, 16, 22, 32, 47, 53 | 0/6 | — | No | 0 | none |
| 3 | 01, 07, 09, 11, 38, 41 | 0/6 | — | No | 0 | none |
| 4 | 08, 09, 13, 29, 39, 55 | 2/6 | 13, 55 | No | 0 | none |
| 5 | 07, 13, 14, 18, 22, 24 | 1/6 | 13 | No | 0 | none |
| 6 | 11, 13, 26, 31, 32, 33 | 1/6 | 13 | No | 0 | none |
| 7 | 02, 08, 14, 31, 38, 45 | 0/6 | — | No | 0 | none |
| 8 | 01, 05, 18, 27, 33, 55 | 2/6 | 05, 55 | No | 0 | none |
| 9 | 22, 26, 30, 39, 41, 45 | 0/6 | — | No | 0 | none |
| 10 | 11, 14, 29, 30, 53, 55 | 1/6 | 55 | No | 0 | none |
| 11 | 09, 16, 24, 27, 28, 31 | 0/6 | — | No | 0 | none |
| 12 | 07, 08, 18, 26, 28, 29 | 0/6 | — | No | 0 | none |
| 13 | 21, 22, 25, 33, 38, 53 | 0/6 | — | No | 0 | none |
| 14 | 02, 05, 11, 18, 39, 47 | 1/6 | 05 | No | 0 | none |
| 15 | 01, 13, 16, 25, 45, 47 | 1/6 | 13 | No | 0 | none |
| 16 | 05, 08, 21, 24, 27, 41 | 1/6 | 05 | No | 0 | none |
| 17 | 02, 07, 09, 22, 32, 55 | 1/6 | 55 | No | 0 | none |
| 18 | 07, 11, 21, 27, 45, 53 | 0/6 | — | No | 0 | none |
| 19 | 16, 24, 26, 38, 39, 55 | 1/6 | 55 | No | 0 | none |
| 20 | 01, 07, 08, 30, 31, 39 | 0/6 | — | No | 0 | none |
| 21 | 01, 05, 22, 29, 31, 41 | 1/6 | 05 | No | 0 | none |
| 22 | 02, 11, 24, 25, 33, 41 | 0/6 | — | No | 0 | none |
| 23 | 14, 16, 18, 21, 28, 41 | 0/6 | — | No | 0 | none |
| 24 | 08, 09, 14, 26, 33, 47 | 0/6 | — | No | 0 | none |
| 25 | 13, 22, 27, 28, 30, 38 | 1/6 | 13 | No | 0 | none |
| 26 | 05, 07, 16, 29, 30, 33 | 1/6 | 05 | No | 0 | none |
| 27 | 08, 13, 18, 38, 41, 53 | 1/6 | 13 | No | 0 | none |
| 28 | 08, 24, 28, 33, 45, 55 | 1/6 | 55 | No | 0 | none |
| 29 | 02, 08, 25, 27, 30, 32 | 0/6 | — | No | 0 | none |
| 30 | 01, 08, 11, 16, 21, 22 | 0/6 | — | No | 0 | none |

**UnseenPortfolioEnsemble — 30 tickets**

| # | Predicted combination | Main matches | Matched main numbers | Special hit | Payout (VND) | Prize |
|---:|---|---:|---|---|---:|---|
| 1 | 05, 08, 11, 16, 22, 25 | 1/6 | 05 | No | 0 | none |
| 2 | 08, 16, 22, 32, 47, 53 | 0/6 | — | No | 0 | none |
| 3 | 01, 07, 09, 11, 38, 41 | 0/6 | — | No | 0 | none |
| 4 | 08, 09, 13, 29, 39, 55 | 2/6 | 13, 55 | No | 0 | none |
| 5 | 07, 13, 14, 18, 22, 24 | 1/6 | 13 | No | 0 | none |
| 6 | 11, 13, 26, 31, 32, 33 | 1/6 | 13 | No | 0 | none |
| 7 | 02, 08, 14, 31, 38, 45 | 0/6 | — | No | 0 | none |
| 8 | 01, 05, 18, 27, 33, 55 | 2/6 | 05, 55 | No | 0 | none |
| 9 | 22, 26, 30, 39, 41, 45 | 0/6 | — | No | 0 | none |
| 10 | 11, 14, 29, 30, 53, 55 | 1/6 | 55 | No | 0 | none |
| 11 | 09, 16, 24, 27, 28, 31 | 0/6 | — | No | 0 | none |
| 12 | 07, 08, 18, 26, 28, 29 | 0/6 | — | No | 0 | none |
| 13 | 21, 22, 25, 33, 38, 53 | 0/6 | — | No | 0 | none |
| 14 | 02, 05, 11, 18, 39, 47 | 1/6 | 05 | No | 0 | none |
| 15 | 01, 13, 16, 25, 45, 47 | 1/6 | 13 | No | 0 | none |
| 16 | 05, 08, 21, 24, 27, 41 | 1/6 | 05 | No | 0 | none |
| 17 | 02, 07, 09, 22, 32, 55 | 1/6 | 55 | No | 0 | none |
| 18 | 07, 11, 21, 27, 45, 53 | 0/6 | — | No | 0 | none |
| 19 | 16, 24, 26, 38, 39, 55 | 1/6 | 55 | No | 0 | none |
| 20 | 01, 07, 08, 30, 31, 39 | 0/6 | — | No | 0 | none |
| 21 | 01, 05, 22, 29, 31, 41 | 1/6 | 05 | No | 0 | none |
| 22 | 02, 11, 24, 25, 33, 41 | 0/6 | — | No | 0 | none |
| 23 | 14, 16, 18, 21, 28, 41 | 0/6 | — | No | 0 | none |
| 24 | 08, 09, 14, 26, 33, 47 | 0/6 | — | No | 0 | none |
| 25 | 13, 22, 27, 28, 30, 38 | 1/6 | 13 | No | 0 | none |
| 26 | 05, 07, 16, 29, 30, 33 | 1/6 | 05 | No | 0 | none |
| 27 | 08, 13, 18, 38, 41, 53 | 1/6 | 13 | No | 0 | none |
| 28 | 08, 24, 28, 33, 45, 55 | 1/6 | 55 | No | 0 | none |
| 29 | 02, 08, 25, 27, 30, 32 | 0/6 | — | No | 0 | none |
| 30 | 01, 08, 11, 16, 21, 22 | 0/6 | — | No | 0 | none |

</details>

**Machine-readable and full reports:** [Evaluation JSON](./artifacts/forecast/results/forecast_results.json) · [Evaluation Markdown](./artifacts/forecast/results/forecast_results.md) · [Latest forecast JSON](./artifacts/forecast/next_power655.json)


## 📊 Data Statistics

| Product | Total Draws | Start Date | End Date | Total Records | First ID | Latest ID |
| --- | --- | --- | --- | --- | --- | --- |
| Power 655 | 1444 | 2017-08-01 | 2026-12-31 | 1444 | 00001 | 01444 |
| Power 645 | 1349 | 2017-10-25 | 2026-09-05 | 1349 | 00198 | 01546 |
| Power 535 | 369 | 2025-06-29 | 2026-08-08 | 736 | 00001 | 00812 |
| Keno | 639 | 2022-12-04 | 2026-08-08 | 80278 | #0110271 | #0291333 |
| 3D | 1112 | 2019-04-22 | 2026-08-07 | 1112 | 00001 | 01116 |
| 3D Pro | 759 | 2021-09-14 | 2026-08-08 | 759 | 00001 | 00763 |
| Bingo18 | 612 | 2024-12-03 | 2026-08-08 | 84709 | 0083123 | 0180633 |

## 📈 Power 6/55 Analysis

### 📅 Recent Results (Last 10 draws)
| date | id | result | process_time | source |
| --- | --- | --- | --- | --- |
| 2026-12-31 | 01444 | [9, 12, 23, 32, 51, 54, 39] | 2026-12-31T19:51:20.097998 | baomoi.com |
| 2026-12-29 | 01443 | [14, 17, 25, 44, 46, 49, 34] | 2026-12-29T19:58:02.466564 | baomoi.com |
| 2026-12-26 | 01442 | [7, 20, 21, 44, 45, 51, 46] | 2026-12-26T17:40:47.753026 | baomoi.com |
| 2026-12-24 | 01441 | [4, 7, 14, 19, 21, 45, 18] | 2026-12-24T18:44:27.502614 | baomoi.com |
| 2026-12-22 | 01440 | [5, 18, 19, 21, 44, 45, 34] | 2026-12-22T19:19:54.300160 | baomoi.com |
| 2026-12-19 | 01439 | [2, 6, 9, 10, 27, 51, 14] | 2026-12-19T17:04:38.922672 | baomoi.com |
| 2026-12-17 | 01438 | [14, 23, 39, 44, 53, 55, 24] | 2026-12-17T17:55:25.847028 | baomoi.com |
| 2026-12-15 | 01437 | [4, 7, 12, 20, 34, 40, 39] | 2026-12-15T16:13:21.990925 | baomoi.com |
| 2026-12-12 | 01436 | [3, 17, 39, 41, 42, 43, 49] | 2026-12-12T11:58:13.496745 | baomoi.com |
| 2026-12-10 | 01435 | [3, 16, 37, 41, 43, 54, 9] | 2026-12-10T11:25:04.299140 | xoso.com.vn |

### 🎲 Number Frequency (All Time)
| result | count | % | -1 | 1result | 1count | 1% | -2 | 2result | 2count | 2% |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 163 | 1.88 |  | 21 | 159 | 1.84 |  | 41 | 182 | 2.1 |
| 2 | 143 | 1.65 |  | 22 | 181 | 2.09 |  | 42 | 163 | 1.88 |
| 3 | 166 | 1.92 |  | 23 | 169 | 1.95 |  | 43 | 171 | 1.97 |
| 4 | 129 | 1.49 |  | 24 | 163 | 1.88 |  | 44 | 168 | 1.94 |
| 5 | 161 | 1.86 |  | 25 | 148 | 1.71 |  | 45 | 155 | 1.79 |
| 6 | 137 | 1.58 |  | 26 | 150 | 1.73 |  | 46 | 158 | 1.82 |
| 7 | 147 | 1.7 |  | 27 | 148 | 1.71 |  | 47 | 162 | 1.87 |
| 8 | 172 | 1.99 |  | 28 | 134 | 1.55 |  | 48 | 162 | 1.87 |
| 9 | 168 | 1.94 |  | 29 | 172 | 1.99 |  | 49 | 156 | 1.8 |
| 10 | 147 | 1.7 |  | 30 | 146 | 1.69 |  | 50 | 148 | 1.71 |
| 11 | 169 | 1.95 |  | 31 | 157 | 1.81 |  | 51 | 177 | 2.04 |
| 12 | 161 | 1.86 |  | 32 | 170 | 1.96 |  | 52 | 155 | 1.79 |
| 13 | 159 | 1.84 |  | 33 | 163 | 1.88 |  | 53 | 166 | 1.92 |
| 14 | 153 | 1.77 |  | 34 | 176 | 2.03 |  | 54 | 147 | 1.7 |
| 15 | 135 | 1.56 |  | 35 | 143 | 1.65 |  | 55 | 162 | 1.87 |
| 16 | 152 | 1.75 |  | 36 | 147 | 1.7 |  |  |  |  |
| 17 | 148 | 1.71 |  | 37 | 136 | 1.57 |  |  |  |  |
| 18 | 167 | 1.93 |  | 38 | 156 | 1.8 |  |  |  |  |
| 19 | 152 | 1.75 |  | 39 | 159 | 1.84 |  |  |  |  |
| 20 | 163 | 1.88 |  | 40 | 163 | 1.88 |  |  |  |  |

### 📊 Frequency Analysis by Period

#### Last 30 Days
| result | count | % | -1 | 1result | 1count | 1% |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | 3 | 3.85 |  | 25 | 2 | 2.56 |
| 3 | 3 | 3.85 |  | 27 | 1 | 1.28 |
| 4 | 2 | 2.56 |  | 28 | 1 | 1.28 |
| 5 | 2 | 2.56 |  | 32 | 1 | 1.28 |
| 6 | 1 | 1.28 |  | 34 | 2 | 2.56 |
| 7 | 3 | 3.85 |  | 37 | 2 | 2.56 |
| 8 | 2 | 2.56 |  | 39 | 2 | 2.56 |
| 9 | 3 | 3.85 |  | 40 | 1 | 1.28 |
| 10 | 1 | 1.28 |  | 41 | 2 | 2.56 |
| 11 | 2 | 2.56 |  | 42 | 1 | 1.28 |
| 12 | 2 | 2.56 |  | 43 | 2 | 2.56 |
| 14 | 3 | 3.85 |  | 44 | 5 | 6.41 |
| 15 | 1 | 1.28 |  | 45 | 3 | 3.85 |
| 16 | 1 | 1.28 |  | 46 | 1 | 1.28 |
| 17 | 3 | 3.85 |  | 49 | 1 | 1.28 |
| 18 | 1 | 1.28 |  | 50 | 1 | 1.28 |
| 19 | 2 | 2.56 |  | 51 | 3 | 3.85 |
| 20 | 2 | 2.56 |  | 53 | 1 | 1.28 |
| 21 | 4 | 5.13 |  | 54 | 2 | 2.56 |
| 23 | 2 | 2.56 |  | 55 | 1 | 1.28 |

#### Last 60 Days
| result | count | % | -1 | 1result | 1count | 1% | -2 | 2result | 2count | 2% |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 0.64 |  | 21 | 6 | 3.85 |  | 42 | 3 | 1.92 |
| 2 | 4 | 2.56 |  | 22 | 1 | 0.64 |  | 43 | 5 | 3.21 |
| 3 | 4 | 2.56 |  | 23 | 3 | 1.92 |  | 44 | 7 | 4.49 |
| 4 | 3 | 1.92 |  | 24 | 1 | 0.64 |  | 45 | 5 | 3.21 |
| 5 | 4 | 2.56 |  | 25 | 3 | 1.92 |  | 46 | 2 | 1.28 |
| 6 | 3 | 1.92 |  | 26 | 1 | 0.64 |  | 47 | 1 | 0.64 |
| 7 | 4 | 2.56 |  | 27 | 2 | 1.28 |  | 49 | 5 | 3.21 |
| 8 | 2 | 1.28 |  | 28 | 3 | 1.92 |  | 50 | 3 | 1.92 |
| 9 | 3 | 1.92 |  | 29 | 1 | 0.64 |  | 51 | 4 | 2.56 |
| 10 | 2 | 1.28 |  | 31 | 1 | 0.64 |  | 52 | 3 | 1.92 |
| 11 | 2 | 1.28 |  | 32 | 1 | 0.64 |  | 53 | 2 | 1.28 |
| 12 | 2 | 1.28 |  | 33 | 1 | 0.64 |  | 54 | 4 | 2.56 |
| 13 | 2 | 1.28 |  | 34 | 5 | 3.21 |  | 55 | 3 | 1.92 |
| 14 | 4 | 2.56 |  | 35 | 1 | 0.64 |  |  |  |  |
| 15 | 1 | 0.64 |  | 36 | 4 | 2.56 |  |  |  |  |
| 16 | 2 | 1.28 |  | 37 | 3 | 1.92 |  |  |  |  |
| 17 | 4 | 2.56 |  | 38 | 3 | 1.92 |  |  |  |  |
| 18 | 2 | 1.28 |  | 39 | 5 | 3.21 |  |  |  |  |
| 19 | 3 | 1.92 |  | 40 | 3 | 1.92 |  |  |  |  |
| 20 | 5 | 3.21 |  | 41 | 4 | 2.56 |  |  |  |  |

#### Last 90 Days
| result | count | % | -1 | 1result | 1count | 1% | -2 | 2result | 2count | 2% |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 3 | 1.28 |  | 21 | 7 | 2.99 |  | 41 | 5 | 2.14 |
| 2 | 5 | 2.14 |  | 22 | 2 | 0.85 |  | 42 | 5 | 2.14 |
| 3 | 4 | 1.71 |  | 23 | 6 | 2.56 |  | 43 | 5 | 2.14 |
| 4 | 3 | 1.28 |  | 24 | 4 | 1.71 |  | 44 | 8 | 3.42 |
| 5 | 4 | 1.71 |  | 25 | 4 | 1.71 |  | 45 | 7 | 2.99 |
| 6 | 5 | 2.14 |  | 26 | 2 | 0.85 |  | 46 | 3 | 1.28 |
| 7 | 9 | 3.85 |  | 27 | 6 | 2.56 |  | 47 | 1 | 0.43 |
| 8 | 2 | 0.85 |  | 28 | 5 | 2.14 |  | 49 | 5 | 2.14 |
| 9 | 5 | 2.14 |  | 29 | 2 | 0.85 |  | 50 | 6 | 2.56 |
| 10 | 3 | 1.28 |  | 30 | 1 | 0.43 |  | 51 | 5 | 2.14 |
| 11 | 4 | 1.71 |  | 31 | 4 | 1.71 |  | 52 | 4 | 1.71 |
| 12 | 5 | 2.14 |  | 32 | 1 | 0.43 |  | 53 | 3 | 1.28 |
| 13 | 4 | 1.71 |  | 33 | 2 | 0.85 |  | 54 | 5 | 2.14 |
| 14 | 7 | 2.99 |  | 34 | 6 | 2.56 |  | 55 | 5 | 2.14 |
| 15 | 1 | 0.43 |  | 35 | 2 | 0.85 |  |  |  |  |
| 16 | 4 | 1.71 |  | 36 | 4 | 1.71 |  |  |  |  |
| 17 | 5 | 2.14 |  | 37 | 4 | 1.71 |  |  |  |  |
| 18 | 7 | 2.99 |  | 38 | 4 | 1.71 |  |  |  |  |
| 19 | 4 | 1.71 |  | 39 | 6 | 2.56 |  |  |  |  |
| 20 | 7 | 2.99 |  | 40 | 4 | 1.71 |  |  |  |  |

### ⏳ Top 10 số lâu chưa xuất hiện (Top 10 Numbers by Days Since Last Appearance)
| result | last_date | days_since |
| --- | --- | --- |
| 48 | 2026-09-26 | 96 |
| 30 | 2026-10-20 | 72 |
| 31 | 2026-11-03 | 58 |
| 22 | 2026-11-03 | 58 |
| 26 | 2026-11-07 | 54 |
| 1 | 2026-11-10 | 51 |
| 33 | 2026-11-12 | 49 |
| 35 | 2026-11-12 | 49 |
| 47 | 2026-11-14 | 47 |
| 29 | 2026-11-21 | 40 |

### 📆 Số ngày từ lần xuất hiện cuối cùng (Days Since Last Appearance - All Numbers)
| result | last_date | days_since |
| --- | --- | --- |
| 1 | 2026-11-10 | 51 |
| 2 | 2026-12-19 | 12 |
| 3 | 2026-12-12 | 19 |
| 4 | 2026-12-24 | 7 |
| 5 | 2026-12-22 | 9 |
| 6 | 2026-12-19 | 12 |
| 7 | 2026-12-26 | 5 |
| 8 | 2026-12-05 | 26 |
| 9 | 2026-12-31 | 0 |
| 10 | 2026-12-19 | 12 |
| 11 | 2026-12-05 | 26 |
| 12 | 2026-12-31 | 0 |
| 13 | 2026-12-01 | 30 |
| 14 | 2026-12-29 | 2 |
| 15 | 2026-12-08 | 23 |
| 16 | 2026-12-10 | 21 |
| 17 | 2026-12-29 | 2 |
| 18 | 2026-12-22 | 9 |
| 19 | 2026-12-24 | 7 |
| 20 | 2026-12-26 | 5 |
| 21 | 2026-12-26 | 5 |
| 22 | 2026-11-03 | 58 |
| 23 | 2026-12-31 | 0 |
| 24 | 2026-11-26 | 35 |
| 25 | 2026-12-29 | 2 |
| 26 | 2026-11-07 | 54 |
| 27 | 2026-12-19 | 12 |
| 28 | 2026-12-03 | 28 |
| 29 | 2026-11-21 | 40 |
| 30 | 2026-10-20 | 72 |
| 31 | 2026-11-03 | 58 |
| 32 | 2026-12-31 | 0 |
| 33 | 2026-11-12 | 49 |
| 34 | 2026-12-15 | 16 |
| 35 | 2026-11-12 | 49 |
| 36 | 2026-11-24 | 37 |
| 37 | 2026-12-10 | 21 |
| 38 | 2026-12-01 | 30 |
| 39 | 2026-12-17 | 14 |
| 40 | 2026-12-15 | 16 |
| 41 | 2026-12-12 | 19 |
| 42 | 2026-12-12 | 19 |
| 43 | 2026-12-12 | 19 |
| 44 | 2026-12-29 | 2 |
| 45 | 2026-12-26 | 5 |
| 46 | 2026-12-29 | 2 |
| 47 | 2026-11-14 | 47 |
| 48 | 2026-09-26 | 96 |
| 49 | 2026-12-29 | 2 |
| 50 | 2026-12-05 | 26 |
| 51 | 2026-12-31 | 0 |
| 52 | 2026-12-01 | 30 |
| 53 | 2026-12-17 | 14 |
| 54 | 2026-12-31 | 0 |
| 55 | 2026-12-17 | 14 |



## ⚙️ How It Works

### 🤖 Automated Data Collection

This project runs completely automatically using **GitHub Actions** - no server required!

- **⏰ Schedule**: Runs daily via [GitHub Actions workflow](.github/workflows/crawl.yml)
- **🔄 Process**: Fetches latest results → Processes data → Commits to repository
- **📊 Analysis**: Generates statistics and updates README automatically

### 🕵️ Data Crawling Method

The data collection works by:
1. **🔍 Network Analysis**: Inspecting browser-server communication
2. **🐍 Python Replication**: Recreating the data fetch logic in Python
3. **📋 Structured Storage**: Saving results in JSONL format for easy analysis
4. **🔄 Continuous Updates**: Daily automated runs ensure fresh data

> **Note**: This is purely for educational and research purposes. No gambling advice is provided.


## 🚀 Installation & Usage

### 📦 Install via pip

```bash
pip install vietlott-data
```

### 💻 Command Line Interface

#### 🔍 Crawl Data

```bash
vietlott-crawl [OPTIONS] PRODUCT

# Options:
#   --run-date TEXT       Specific date to crawl (default: current date)
#   --index-from INTEGER  Starting page index (default: 0)
#   --index-to INTEGER    Ending page index (default: None)
#   --help               Show help message
```

#### 🔧 Backfill Missing Data

```bash
vietlott-missing [OPTIONS] PRODUCT

# Options:
#   --limit INTEGER  Number of pages to process (default: 20)
#   --help          Show help message
```

> **Available Products**: power_655, power_645, power_535, keno, 3d, 3d_pro, bingo18

### 🛠️ Development Setup

```bash
# Clone the repository
git clone https://github.com/mr2along/vietlott-data.git ; cd vietlott-data

# Install dependencies (recommend using uv and virtual environment)
uv sync --dev

# Run tests
uv run pytest
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">
  <strong>⭐ If you find this project useful, please consider giving it a star!</strong>
</div>

