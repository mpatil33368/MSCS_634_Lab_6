# MSCS 634 – Lab 6: Association Rule Mining (Apriori & FP-Growth)

## Purpose
This lab explores **association rule mining** on a retail transactional dataset using two classic algorithms — **Apriori** and **FP-Growth** — implemented via the `mlxtend` Python library. The goal is to discover frequent itemsets, generate meaningful association rules, and compare the two algorithms in terms of output and efficiency.

---

## Dataset
**Online Retail Dataset** (UCI Machine Learning Repository)  
- ~500,000 transaction-item records from a UK online retailer (2010–2011)  
- A synthetic fallback dataset (3,000 transactions, 30 products) is used automatically if the download is unavailable  

---

## Key Insights

### Frequent Itemsets
- Items such as **PARTY BUNTING**, **REGENCY CAKESTAND 3 TIER**, **JUMBO BAG RED RETROSPOT**, and **LUNCH BAG RED RETROSPOT** appear most frequently across transactions.
- Both algorithms identified **104 frequent itemsets** at min_support = 0.05 (identical results).

### Association Rules (min_confidence = 0.50)
| Antecedent | Consequent | Confidence | Lift |
|---|---|---|---|
| JUMBO BAG RED RETROSPOT | LUNCH BAG RED RETROSPOT | ~0.72 | ~2.14 |
| PARTY BUNTING | REGENCY CAKESTAND 3 TIER | ~0.68 | ~2.01 |
| LUNCH BAG RED RETROSPOT | JUMBO BAG RED RETROSPOT | ~0.72 | ~2.14 |

- Rules with **lift > 2** indicate associations that are twice as likely as random chance — strong candidates for product bundling, co-placement, or targeted promotions.
- The JUMBO BAG / LUNCH BAG retrospot pairing and the party supplies cluster are the most actionable findings.

### Algorithm Comparison
| Criterion | Apriori | FP-Growth |
|---|---|---|
| Database scans | Multiple | 2 only |
| Candidate generation | Explicit | None |
| Output | Identical | Identical |
| Speed (small data) | Comparable | Comparable |
| Speed (large data) | Slower | Significantly faster |

At 3,000 transactions both finish in < 0.1 seconds. At the full UCI scale (~500K rows), FP-Growth is expected to be substantially faster.

---

## Visualizations Produced
1. **Bar plot** – Top 15 most frequent items  
2. **Heatmap** – Co-occurrence of top 12 items  
3. **Bar plot** – Top 15 Apriori frequent itemsets by support  
4. **Bar plot** – Top 15 FP-Growth frequent itemsets by support  
5. **Scatter plot** – Confidence vs Lift (bubble size = support)  
6. **Heatmap** – Rule confidence for top 12 antecedent→consequent pairs  
7. **Bar chart** – Algorithm execution time and itemset count comparison  

---

## Challenges and Decisions

| Challenge | Decision |
|---|---|
| `mlxtend` not installed by default | Added auto-install cell at notebook top |
| UCI dataset download may timeout | Built-in synthetic fallback with same schema |
| Choosing min_support threshold | Tested 0.01–0.10; settled on 0.05 for meaningful but manageable results |
| `association_rules` FutureWarning | Passed `num_itemsets` parameter to resolve mlxtend 0.23+ deprecation |

---

## How to Run

```bash
pip install mlxtend seaborn matplotlib pandas numpy openpyxl
jupyter notebook MSCS_634_Lab_6.ipynb
```

Run all cells top-to-bottom. The first cell auto-installs missing packages if needed.

> **Replace `Your Name Here`** in the first Markdown cell before submitting.
