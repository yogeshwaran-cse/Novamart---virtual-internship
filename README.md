# NovaMart Festive Promotional Campaign Analysis

An end-to-end retail marketing and promotional analytics project evaluating NovaMart's **Diwali (November 2023)** and **Sankranti (January 2024)** festive campaigns across **50 stores**, **10 cities**, **15 products**, and **5 product categories** (`1,500` cleaned promotion events).

The project combines exploratory data analysis and KPI modeling in [novamart.ipynb](novamart.ipynb), an 8-slide executive deck in [NovaMart_Campaign_Analysis.pptx](NovaMart_Campaign_Analysis.pptx), and a slide-by-slide speaker playbook in [NovaMart_Presentation_Guide.md](NovaMart_Presentation_Guide.md).

---

## Executive Snapshot

| Metric | Before Promo | After Promo | Incremental Change | % Lift |
| :--- | ---: | ---: | ---: | ---: |
| **Total Units Sold** | `207,650` | `435,473` | `+227,823` (`ISU`) | **`+109.71%`** (`ISU%`) |
| **Total Revenue** | `138,569,242` | `247,951,514` | `+109,382,272` (`IR`) | **`+78.94%`** (`IR%`) |

### Campaign Comparison

| Campaign | Window | Units (Before → After) | ISU (`ISU%`) | Revenue (Before → After) | IR (`IR%`) |
| :--- | :--- | ---: | ---: | ---: | ---: |
| **Diwali** (`CAMP_DIW_01`) | 12–18 Nov 2023 | `109,756 → 183,404` | `+73,648` (`+67.10%`) | `81.08M → 160.27M` | **`+79.18M` (`+97.66%`)** |
| **Sankranti** (`CAMP_SAN_01`) | 10–16 Jan 2024 | `97,894 → 252,069` | **`+154,175` (`+157.49%`)** | `57.49M → 87.68M` | `+30.20M` (`+52.53%`) |

- **Sankranti** drove volume velocity (`2.09×` Diwali's incremental unit gain).
- **Diwali** drove top-line revenue (`2.62×` Sankranti's incremental revenue), powered by high-ticket `Combo1` demand.

---

## Key Analytical Findings

### 1. Promotional Mechanics (`500 Cashback` & `BOGOF` vs. `% OFF`)

All **`+114.49M`** of positive incremental revenue came from just two mechanics, while all three standalone percentage discounts eroded revenue (`-5.11M` combined):

| Promo Type | Units (Before → After) | ISU | `ISU%` | Revenue (Before → After) | IR | `IR%` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **500 Cashback** | `21,730 → 63,180` | `+41,450` | `+190.75%` | `65.19M → 157.95M` | **`+92,760,000`** | **`+142.29%`** |
| **BOGOF** | `57,876 → 215,253` | **`+157,377`** | **`+271.92%`** | `25.89M → 47.62M` | `+21,732,220` | `+83.94%` |
| **33% OFF** | `62,576 → 90,576` | `+28,000` | `+44.75%` | `36.13M → 34.96M` | `-1,172,057` | `-3.24%` |
| **50% OFF** | `21,350 → 28,174` | `+6,824` | `+31.96%` | `2.18M → 1.43M` | `-744,772` | `-34.20%` |
| **25% OFF** | `44,118 → 38,290` | `-5,828` | `-13.21%` | `9.18M → 5.99M` | **`-3,193,119`** | **`-34.78%`** |

- **`25% OFF`** failed on both volume and revenue, dropping to **`-39.33%` IR%** and **`-19.60%` ISU%** during Sankranti.

### 2. Category & Pricing Insights

- **Sankranti Category Volume Share (`252,069` units):** `Grocery & Staples` led at **`70.5%`** (`177,724` units), followed by `Home Appliances` (**`14.1%`**, `35,610`), `Home Care` (**`6.7%`**, `16,894`), `Combo1` (**`4.9%`**, `12,411`), and `Personal Care` (**`3.7%`**, `9,430`).
- **Low-Ticket Margin Erosion (`Personal Care`):** Priced at a `50–190` pre-promo base price (`Atliq_Cream_Beauty_Bathing_Soap (125GM)` is the lowest-priced SKU at `50`) and restricted to `25% OFF` and `50% OFF`, `Personal Care` suffered **`-34.93%` IR%**.
- **Baseline Demand Patterns:**
  - `Grocery & Staples` (`mean = 314.79`, `median = 317.0` pre-promo units) had high baseline demand; `33% OFF` diluted margin (`+10.6%` overall category IR%).
  - `Combo1` showed a bimodal pre-promo baseline (`326.7` pre-Diwali vs. `107.9` pre-Sankranti), while `Home Appliances` peaked before Sankranti (`94.3` vs. `52.3` pre-Diwali).
- **Price Elasticity (Simpson's Paradox):** Overall post-promo price vs. quantity shows `r = +0.27` due to promo assignment on high-ticket bundles (`Combo1`, `Sonamasuri Rice`), whereas within comparable categories lower effective prices still boost unit demand (`Personal Care` `r = -0.26`, `Home Appliances` `r = -0.24`, `Grocery & Staples` `r = -0.10`).

### 3. Store Footprint & Regional Performance

- **Store Concentration:** `3` cities hold more than `5` stores (**Bengaluru `10`**, **Chennai `8`**, **Hyderabad `7`**), accounting for `50%` (`25/50`) of NovaMart's footprint. Remaining `25` stores span `7` cities (`Visakhapatnam` `5`, `Coimbatore` `5`, `Madurai` `4`, `Mysuru` `4`, `Mangalore` `3`, `Trivandrum` `2`, `Vijayawada` `2`).
- **City Lift (`ISU%`):** All `10` cities roughly doubled volume (`99.07%` to `121.28%`, network average `109.71%`). **Madurai** led at **`121.28%`**, with **Bengaluru** (`114.70%`), **Coimbatore** (`113.74%`), and **Chennai** (`112.52%`) rounding out the top 4. **Visakhapatnam** trailed at **`99.07%`**, pulled down by store **`STVSK-3`** (`49.21%` Diwali ISU%).
- **Scale vs. Execution:** City store count correlated weakly with `ISU%` (`r = 0.20`). Chennai store **`STCHE-4`** topped Diwali volume at **`5,013` units** (`1,545` units on `Atliq_Home_Essential_8_Product_Combo` alone).
- **Metro Case Studies:**
  - **Bengaluru (`+81.34%` IR%, `32.91M → 59.68M`):** `Combo1` (`500 Cashback`) delivered `83.48%` (`+22.35M`) of incremental revenue; `Home Appliances` grew `+88.35%`; only `Personal Care` declined (`-32.39%`).
  - **Hyderabad (`+15.22M` net IR across `210` events):** `500 Cashback` contributed `84.6%` (`+12.87M`) of net IR and `BOGOF` contributed `68.9%` (`+24,168`) of ISU, while `% OFF` offers dragged revenue below zero.

---

## Core Business Questions Summary (Phase 1)

Results verified in [novamart.ipynb](novamart.ipynb) for the `10` questions in [client_requests.pdf](client_requests.pdf):

1. **Duplicate Removal:** **`10` duplicate rows** removed from `fact_events` on `(store_id, campaign_id, product_code)` (`1,510 → 1,500` rows).
2. **Cities with >5 Stores:** **`3` cities** — Bengaluru (`10`), Chennai (`8`), and Hyderabad (`7`).
3. **Missing Value Imputation:** **`20` missing values** in `quantity_sold(before_promo)` filled with median **`78.0`**.
4. **Lowest Pre-Promo Base Price Category:** **`Personal Care`** at **`50`** (`Atliq_Cream_Beauty_Bathing_Soap (125GM)`).
5. **Diwali `BOGOF` Post-Promo Quantity:** **`34,461` units**.
6. **Top Diwali Store (Post-Promo Volume):** **`STCHE-4` (Chennai)** with **`5,013` total Diwali units** (and top single-event record of `1,545` units).
7. **Greater Sales Increase by Campaign:** **Sankranti** delivered the larger unit increase (**`+154,175` units / `+157.49%` ISU%**) vs. Diwali (**`+73,648` units / `+67.10%` ISU%**), while Diwali generated higher incremental revenue (`+79.18M` vs. `+30.20M`).
8. **Highest `IR%` Product in Sankranti:** **`Atliq_Suflower_Oil (1L)` (`P03`)** at **`91.83%`** (followed closely by `Atliq_Home_Essential_8_Product_Combo` at `91.71%`).
9. **Lowest `ISU%` Store in Visakhapatnam (Diwali):** **`STVSK-3`** at **`49.21%`** (`876` incremental units on `1,780` baseline units).
10. **Promo Type with Negative `IR%` and Negative `ISU%` (Sankranti):** **`25% OFF`** (`-39.33%` IR%, `-19.60%` ISU%).

---

## Strategic Recommendations

1. **Concentrate Budgets on `500 Cashback` and `BOGOF`:** Anchor high-ticket bundles on `500 Cashback` (`+142.29%` IR%) and volume drivers on `BOGOF` (`+271.92%` ISU%, `+83.94%` IR%).
2. **Eliminate Standalone Percentage Discounts:** Immediately retire `25% OFF` (`-3.19M` IR, `-13.21%` ISU%) and convert `33% OFF` and `50% OFF` into `BOGOF` or multi-pack spend thresholds.
3. **Align Offers with Category Baselines & Off-Peak Gaps:** Move `Personal Care` (`-34.93%` IR%) into `BOGOF` or `Grocery & Staples` cross-bundles, and activate off-peak `Combo1` (Sankranti) and `Home Appliances` (Diwali) campaigns.
4. **Standardize Store Execution:** Replicate merchandising and inventory practices from **Madurai** and **Chennai (`STCHE-4`)** across lagging stores in **Visakhapatnam (`STVSK-3`)** and **Hyderabad**.

---

## Dataset & Schema

The `datasets/` directory follows a star schema documented in [meta_data.txt](meta_data.txt):

| File | Rows | Columns | Description |
| :--- | ---: | ---: | :--- |
| [datasets/dim_campaigns.csv](datasets/dim_campaigns.csv) | `2` | `4` | Campaign IDs, names (`Diwali`, `Sankranti`), and date ranges |
| [datasets/dim_products.csv](datasets/dim_products.csv) | `15` | `3` | Product codes (`P01`–`P15`), names, and `5` categories |
| [datasets/dim_stores.csv](datasets/dim_stores.csv) | `50` | `2` | Store IDs and `10` South Indian cities |
| [datasets/fact_events.csv](datasets/fact_events.csv) | `1,510` (raw) / `1,500` (clean) | `9` | Event-level prices, promo types, and pre/post-promo quantities |

### KPI Definitions

- **Incremental Sold Units (`ISU`):** `quantity_sold(after_promo) - quantity_sold(before_promo)`
- **Incremental Sold Units % (`ISU%`):** `(ISU / quantity_sold(before_promo)) * 100`
- **Incremental Revenue (`IR`):** `rev_after - rev_before`
- **Incremental Revenue % (`IR%`):** `(IR / rev_before) * 100`

---

## Project Structure

```text
.
├── datasets/
│   ├── dim_campaigns.csv
│   ├── dim_products.csv
│   ├── dim_stores.csv
│   └── fact_events.csv
├── src/resources_1/
│   └── __init__.py
├── client_requests.pdf              # Original 10 client questions & KPI brief
├── meta_data.txt                    # Column & metric documentation
├── novamart.ipynb                   # Data cleaning, KPIs, Phase 1 & 2 analysis, charts
├── NovaMart_Campaign_Analysis.pptx  # 8-slide executive presentation deck
├── NovaMart_Presentation_Guide.md   # Presenter script, timing, and Q&A reference
├── pyproject.toml                   # Project metadata & dependencies (uv)
├── uv.lock                          # Locked dependency graph
├── .python-version                  # Python 3.14
└── README.md
```

---

## Getting Started

### Prerequisites
- **Python** `>= 3.14` (see [.python-version](.python-version))
- **[uv](https://docs.astral.sh/uv/)** package manager (or `pip`)

### Installation & Running the Notebook

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yogeshwaran-cse/Novamart---virtual-internship.git
   cd Novamart---virtual-internship
   ```

2. **Install dependencies with `uv`:**
   ```bash
   uv sync
   ```
   Core libraries configured in [pyproject.toml](pyproject.toml): `pandas`, `numpy`, `matplotlib`, `seaborn`, and `scikit-learn`.

3. **Open and execute [novamart.ipynb](novamart.ipynb):**
   - Launch Jupyter or open `novamart.ipynb` in VS Code / JupyterLab using the `.venv` kernel and run all cells sequentially.

4. **Review Executive Deliverables:**
   - Open [NovaMart_Campaign_Analysis.pptx](NovaMart_Campaign_Analysis.pptx) in Slide Show mode alongside [NovaMart_Presentation_Guide.md](NovaMart_Presentation_Guide.md) for the full 12–13 minute executive walkthrough.
