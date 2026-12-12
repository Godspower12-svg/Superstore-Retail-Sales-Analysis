# Superstore Retail Sales Analysis (2015–2018)

Completed for my internship at **DATHEON**, I built this interactive dashboard to analyze **9,994 retail orders** across four years, covering **$2,297,200.86 in total sales** and **$286,397.02 in profit** (**12.03% profit margin**). My goal was to look beyond top-line revenue and uncover how customer segments buy, when demand peaks, which product categories actually drive profit, and how heavy discounting affects the bottom line.

![Superstore Retail Sales Dashboard](SalesDashboard.png)

## Dashboard Overview
* **Total Sales:** $2,297,200.86
* **Total Profits:** $286,397.02
* **Profit Margin:** 12.03%
* **Total Orders:** 9,994
* **Interactive Slicers:** Year (2015–2018), Region (Central, East, South, West), and Category (Furniture, Office Supplies, Technology)

---

## Key Analytical Findings

### 1. Customer Purchase Volume
* **Consistent Multi-Year Growth:** Annual sales rose from **$484,247.50** in 2015 to **$733,215.26** in 2018, while yearly profit nearly doubled from **$49,543.97** to **$93,439.27**.
* **Segment Breakdown:** **Consumer** shoppers generate **50.6%** of all revenue (**$1,161,401.34**; $134,119.21 profit), ahead of **Corporate** (**$706,146.37** sales; $91,979.13 profit) and **Home Office** (**$429,653.15** sales; $60,298.68 profit).
* **Regional Volume:** **West** leads in both order count (**3,203 orders**) and sales (**$725,457.82**), followed by **East** (**2,848 orders**; **$678,781.24**), **Central** (**2,323 orders**; **$501,239.89**), and **South** (**1,620 orders**; **$391,721.91**).
* **Order Frequency vs. Ticket Size:** **Office Supplies** accounts for over 60% of all orders (**6,026 orders**), reflecting frequent, lower-cost purchases. In contrast, **Technology** brings in the highest revenue (**$836,154.03**) across far fewer orders (**1,847 orders**).

### 2. Monthly Seasonality
* **Year-End Surge:** Sales ramp up sharply in late Q3 and Q4, peaking in **September ($307,649.95)**, **November ($352,461.07)**, and **December ($325,293.50)**.
* **Mid-Year Baseline:** After a **March** rebound (**$205,005.49**), monthly sales hold steady between **$137.8K and $159.0K** from April through August.
* **Post-Holiday Slowdown:** Revenue drops off in **January ($94,924.84)** and hits its lowest point of the year in **February ($59,751.25)**.

### 3. Category-Wise Revenue & Profitability
| Category | Orders | Sales | Profit | What's Driving Performance |
| :--- | :---: | :---: | :---: | :--- |
| **Technology** | 1,847 | $836,154.03 | $145,454.95 | Highest revenue and profit contributor, led by **Phones** ($330K sales; $44,515.73 profit) |
| **Furniture** | 2,121 | $741,999.80 | $18,451.27 | Strong sales volume, but heavily weighed down by net losses in **Tables** (-$17,725.48 in the Top 5 view) and other loss-making items like Bookcases |
| **Office Supplies** | 6,026 | $719,047.03 | $122,490.80 | Highest order frequency, supported by reliable margins from **Binders** ($30,221.76 profit) and **Storage** ($21,278.83 profit) |

### 4. Discount Sensitivity
* **Full Price Orders (0% Discount):** Deliver the strongest profit margins, with top orders reaching **$8,000+** in profit.
* **Moderate Discounts (20%–30%):** Order profit ceilings drop noticeably, and unprofitable orders start showing up more often.
* **Heavy Discounts (40%–80%):** Once discounts reach **40% or higher**, almost every order ends up at or below break-even, with losses reaching **-$6,000+** at the 70%–80% discount levels.

---

## Recommendations
1. **Cap Deep Discounting:** Keep discretionary discounts at **30%–35% or lower**, especially in lower-margin regions like **Central** ($39,706.36 profit on $501,239.89 sales) and within **Furniture**, so high sales don't turn into net losses.
2. **Address Loss-Making Sub-Categories:** Within the Top 5 sub-categories by sales, **Tables** alone lost **-$17,725.48** (alongside other loss-making sub-categories outside the Top 5 view). Reviewing shipping costs, pricing, and markdown rules on these items, while leaning into profitable lines like **Phones** ($44,515.73 profit) and **Chairs** ($26,590.17 profit), would quickly lift overall margins.
3. **Plan Inventory & Promos Around Seasonality:** Stock up ahead of the **September** and **November–December** rushes, and run targeted promotions in **January and February** to boost sales during the post-holiday lull.

---

## Notes on Scope
* The **Product Sub Categories by Sales and Profits** chart shows the **Top 5 sub-categories by sales** (Phones, Chairs, Storage, Tables, and Binders).
