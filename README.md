# Medicaid Drug Spending Analysis (2019–2023)

**Author:** Fahad Usman Mohammad  
**Date:** April 2026  
**Tools:** R (tidyverse, janitor, skimr, ggplot2, scales)  
**Data:** [CMS Medicaid Spending by Drug — Public Use File](https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug/medicaid-spending-by-drug)

---

## Overview

This project presents an end-to-end exploratory analysis of CMS Medicaid drug spending data covering 2019–2023. It includes applied data cleaning, quality assurance, trend analysis, and visualization workflows using real federal Medicaid administrative data. 

The dataset contains approximately 17,000 records representing covered outpatient drugs paid through the Medicaid program, including total spending, dosage units, prescription claims, average spending per dosage unit, and outlier flags across five benefit years.

---

## Research Questions

1. **Which drugs drive the largest share of total Medicaid spending in 2023?**
2. **Which drugs show the fastest compound annual growth in per-unit costs from 2019 to 2023?**
3. **Which single-manufacturer drugs combine high spending with high growth — representing concentration risk?**
4. **How have spending trajectories for the top drugs changed longitudinally from 2019 to 2023?**

---

## Data Cleaning Approach

- **Currency formatting:** Dollar signs and commas in numeric fields required regex-based stripping before conversion (`str_remove_all()`)
- **Percentage strings:** CAGR and year-over-year change fields stored as character strings with `%` suffix
- **Outlier flags:** Yearly binary flags (1/0) indicating drugs where incorrect dosage unit reporting may substantially misrepresent average spending per unit — drugs flagged as outliers are excluded from trend analyses per CMS methodology guidance
- **Manufacturer-level vs. drug-level rows:** The dataset includes both drug-level "Overall" rows and manufacturer-specific sub-rows; analyses filter to `Mftr_Name == "Overall"` for drug-level summaries to avoid double-counting

```r
# Core cleaning pipeline
df <- raw %>%
  mutate(
    across(starts_with("tot_spndng"), clean_currency),
    across(starts_with("avg_spnd"),   clean_currency),
    cagr_avg_spnd_per_dsg_unt_19_23  = clean_percent(cagr_avg_spnd_per_dsg_unt_19_23),
    across(starts_with("outlier_flag"), ~ . == 1)
  ) %>%
  filter(mftr_name == "Overall")
```

---

## Analyses, Findings & Policy Insights

---

### Plot 1 — Top 20 Drugs by Total Medicaid Spending (2023)

![Plot 1](plot1_top20_spending_2023.png)

**Finding:**
The top 20 drugs account for **27.8% of all Medicaid drug spending** despite representing less than 0.5% of the approximately 4,200 drugs in the dataset — a classic spending concentration pattern seen across public payer systems. Humira(Cf) Pen leads at approximately $4.2B, followed by Biktarvy (HIV treatment, ~$3.2B) and Trulicity (diabetes, ~$2.8B). Ozempic and Jardiance — both cardiometabolic drugs — appear in the top five, reflecting the rapid expansion of GLP-1 and SGLT-2 therapies into the Medicaid population. Hemlibra (hemophilia) is the only outlier-flagged drug in the top 20, meaning its unit cost figures carry data quality uncertainty per CMS methodology guidance and should be interpreted cautiously.

**Policy Insight:**
The concentration of spending in a small number of high-cost specialty and brand-name drugs signals a structural challenge for Medicaid budgets. When fewer than 20 drugs account for more than a quarter of total program drug spend, policymakers and analysts face significant pressure to monitor these drugs closely for price escalation, rebate performance, and therapeutic substitution opportunities. The dominance of cardiometabolic drugs in this list also reflects a broader epidemiological trend — rising rates of diabetes, obesity, and cardiovascular disease among Medicaid-enrolled populations, with direct implications for how states project and manage pharmacy benefit costs.

---

### Plot 2 — Top 20 Drugs by Spending Growth Rate (CAGR 2019–2023)

![Plot 2](plot2_top20_cagr_2019_2023.png)

**Finding:**
Vabysmo — a treatment for retinal diseases approved by the FDA in January 2022 — shows a compound annual growth rate of nearly 200%, far exceeding all other drugs in the dataset. However, this figure reflects a new drug entering the Medicaid formulary mid-period rather than true price escalation, which is a critical analytical distinction. A drug going from zero claims in 2019 to meaningful volume in 2022–2023 will mechanically produce extreme CAGR values. The remaining 19 drugs show modest growth rates clustered between 0–10%, suggesting that outside of new market entrants, per-unit cost growth in the non-outlier Medicaid drug landscape has been relatively contained during this period.

**Policy Insight:**
CAGR analysis of Medicaid drug data must account for drug approval timing — interpreting Vabysmo's 200% growth as a price problem without that context would be analytically misleading. This is exactly the kind of nuance that Medicaid analytics teams must build into their monitoring frameworks: distinguishing between growth driven by price increases versus growth driven by new utilization. For drugs with pre-existing multi-year spend histories, CAGR above 15–20% would warrant further investigation into pricing trends, manufacturer rebate agreements, and whether therapeutic alternatives exist.

---

### Plot 3 — Single-Manufacturer Drugs: Concentration Risk (2019–2023)

![Plot 3](plot3_single_manufacturer_risk.png)

**Finding:**
Vabysmo and Ultomiris are the standout cases — both are single-manufacturer drugs with high CAGR and the largest total 2023 spend in this cohort (represented by bubble size and color intensity). Ultomiris, a treatment for rare blood disorders, is particularly notable: it carries significant total spending and has only one manufacturer, meaning the Medicaid program has no market-based mechanism — such as generic competition or biosimilar substitution — to moderate its cost. The remaining drugs in this analysis are smaller in spend volume but share the same structural risk: single-source status leaves Medicaid programs fully dependent on manufacturer pricing decisions and federal rebate negotiations.

**Policy Insight:**
Manufacturer concentration is one of the most significant structural vulnerabilities in Medicaid pharmacy spending. When a drug has only one manufacturer, states and CMS lose the pricing leverage that generic competition provides. For high-spend, single-source drugs like those identified here, policymakers typically rely on the Medicaid Drug Rebate Program (MDRP) as the primary cost control mechanism — but rebate negotiations are constrained by statute and cannot fully offset list price increases. This analysis provides a practical framework for identifying which drugs in a Medicaid formulary should be prioritized for policy attention: those combining single-source status, high current spend, and rapid cost growth.

---

### Plot 4 — Longitudinal Spending Trends: Top 5 Drugs (2019–2023)

![Plot 4](plot4_top5_spending_trends.png)

**Finding:**
The most striking trajectory belongs to Ozempic — effectively absent from Medicaid drug spending in 2019, it becomes one of the top five spending drugs by 2023, reflecting the explosive uptake of GLP-1 receptor agonists for type 2 diabetes management in Medicaid populations. Humira(Cf) Pen shows steady, sustained growth throughout the period. Biktarvy (HIV) and Trulicity (diabetes) both exhibit consistent upward trends, while Jardiance accelerates sharply after 2021 — consistent with its expanded FDA indications for heart failure and chronic kidney disease, which broadened its eligible Medicaid population. Collectively, the five drugs in this chart represent a combined spending increase of several billion dollars over just five years.

**Policy Insight:**
The longitudinal view reveals that Medicaid drug spending growth is not uniformly distributed — it is driven disproportionately by a small number of drugs experiencing simultaneous uptake expansion and high unit costs. The rise of GLP-1 drugs like Ozempic is particularly significant for Medicaid planning: these drugs treat conditions that are highly prevalent in low-income populations, their clinical evidence base is expanding rapidly, and their list prices are among the highest in the Medicaid formulary. State Medicaid programs must now grapple with the fiscal implications of covering these therapies at scale, balancing the clinical benefits for enrollees against the budgetary pressure on pharmacy benefit lines. This tension between access and sustainability is one of the defining policy challenges in Medicaid drug coverage today.



*Data sourced from the Centers for Medicare & Medicaid Services (CMS). All analysis conducted on publicly available data. No individual beneficiary information is present in this dataset.*
