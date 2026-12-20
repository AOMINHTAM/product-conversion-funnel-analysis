# 🛒 Product Performance & Conversion Funnel Analysis

> 🌐 **Portfolio Case Study:** [View full Case Study & Funnel Denominator Notes →](https://aominhtam-portfolio.vercel.app/projects/product-funnel.html)

A diagnostic analysis of an e-commerce product catalog focusing on Net Revenue After Refunds, refund-rate monitoring, and sequential session-level Conversion Funnel diagnostics using interactive Plotly visualizations.

---

## 📦 Dataset & Funnel Denominators

* **Project Type:** Personal Project / Simulated Business Case (*Maven Fuzzy Factory*)
* **Dataset Source:** Maven Fuzzy Factory Teaching Dataset (`orders`, `order_items`, `order_item_refunds`, `products`, `website_sessions`, `website_pageviews`)
* **Scale & Range:** `32,313` orders &bull; `472,871` total sessions &bull; `1,188,124` pageviews (Mar 2012 – Mar 2015, USD)
* **Funnel Definition (Verified in Code):** Each step counts deduplicated `website_session_id`s (`groupby.max()`) progressing sequentially from `/products` (**`261,231`** catalog sessions):
  * *The Original Mr. Fuzzy:* **`162,525`** PDP (`62.2%`) &rarr; **`69,957`** `/cart` (`43.0%`) &rarr; **`23,861`** `/thank-you-for-your-order` (`34.1%` Cart-to-Order)
  * *The Forever Love Bear:* **`26,033`** PDP (`10.0%`) &rarr; **`14,485`** `/cart` (`55.6%`) &rarr; **`4,803`** `/thank-you-for-your-order` (`33.2%` Cart-to-Order)
  * *Scope Note:* Sessions entering a PDP directly without `/products` sit outside this catalog-anchored funnel, and order refunds are deducted in SKU Net Revenue rather than removed from clickstream progression.
  * *Denominator Equivalence (Verified on CSVs):* The `261,231` `/products` catalog session set is **100% identical** (`0` mismatches) to the `261,231` engaged (`pageviews > 1`) session set used in `user-journey-sankey-analysis`:
    ```python
    pv = pd.read_csv("data/website_pageviews.csv", usecols=["website_session_id", "pageview_url"])
    engaged = set(pv.groupby("website_session_id").size().loc[lambda s: s > 1].index)
    catalog = set(pv.loc[pv["pageview_url"] == "/products", "website_session_id"])
    print(len(engaged), len(catalog), len(engaged ^ catalog))  # 261231 261231 0
    ```

---

## 🎯 1. Business Context & Strategic Objectives

* **Business Scenario:** The business observed a gap between top-of-funnel traffic and net revenue, requiring an audit of product-level refund risk and sequential conversion drop-off.
* **Analytical Objectives:**
  * Calculate **Net Revenue After Refunds** (`Gross Revenue - Refund Amount`).
  * Construct sequential session-based conversion funnels tracking users from Catalog (`/products`) &rarr; Product Detail Page (PDP) &rarr; Cart (`/cart`) &rarr; Order Confirmation (`/thank-you-for-your-order`).
  * Compare behavioral conversion metrics between two flagship items: *The Original Mr. Fuzzy* vs. *The Forever Love Bear*.

---

## 🛠️ 2. Tech Stack & Methodology

* **Language:** Python 3.x
* **Core Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`.
* **Methodology:** 
  * Event-driven funnel mapping utilizing Numpy `np.where()` logic to flag pageview milestones.
  * Aggregated user journeys utilizing `groupby()` at the `website_session_id` level.
  * Deployed `plotly.graph_objects.Funnel` to dynamically visualize cohort survival rates and stage-to-stage conversion percentages.

---

## 📈 3. Key Findings & Insights

![Sequential session conversion funnel comparing Mr. Fuzzy and Love Bear across 261,231 catalog sessions](images/product_funnel.png)


### 1. Revenue & Risk Portfolio
* **Top Revenue Driver:** *The Original Mr. Fuzzy* drives the largest share of net revenue.
* **Refund Rate Anomaly:** *The Birthday Sugar Panda* exhibits the highest refund rate in the catalog, flagging it as a priority candidate for product quality and supplier investigation rather than a proven supplier defect.

### 2. Funnel Diagnostics (The "Love Bear" Paradox)
* **Top-of-Funnel (Catalog &rarr; PDP):** *Mr. Fuzzy* captures **62.2%** (`162,525`) of `/products` sessions, while *Love Bear* captures only **10.0%** (`26,033`), indicating substantially lower catalog click-through exposure (placement hypothesis to test).
* **Mid-Funnel (PDP &rarr; Cart):** Once a user views *Love Bear*, it converts at a higher Cart-Add rate (**55.6%**) compared to *Mr. Fuzzy* (**43.0%**), making it a strong candidate for merchandising visibility tests.

### 3. The Cart-to-Order Bottleneck
* Across both product lines, progression from `/cart` to **Order Confirmation (`/thank-you-for-your-order`)** drops by ~**66%** (`34.1%` / `33.2%` completion).

---

## 🚀 4. Proposed Experiments & Validation Plan

1. **Cross-Sell Placement Test:** Test placing *Love Bear* as a "Frequently Bought Together" widget on *Mr. Fuzzy*'s high-traffic PDP to evaluate catalog-to-PDP lift.
2. **Checkout UX Audit:** Investigate hidden shipping costs or guest-checkout friction to address the ~66% cart-to-order drop-off rate.
3. **Automated Recovery Pilot:** A/B test automated abandoned-cart recovery reminders (Email/SMS) at 1 hour and 24 hours post-abandonment, tracking **Cart-to-Order Completion Rate**, **Net Revenue per Session**, and **Refund Rate**.

---

## 🛠️ 5. Technical Audit & Peer Review Refactoring

During the QA phase, several technical improvements were implemented to optimize runtime and visualization quality:

### 1. Datetime Typecasting Optimization
* **Issue:** Hardcoded `.astype('datetime64[ns]')` operations generated redundant memory overhead.
* **Fix:** Streamlined the ingestion pipeline by utilizing a `for` loop across a list of temporal DataFrames, exclusively utilizing `pd.to_datetime()` to ensure standardized parsing.

### 2. Funnel Visualization Upgrade
* **Issue:** Legacy Matplotlib `barh` charts lacked interactivity, making it difficult for stakeholders to extract precise step-to-step drop-off ratios at a glance.
* **Fix:** Migrated the funnel visualization architecture to `plotly.graph_objects.Funnel`, enabling interactive hover states, dynamic responsive scaling, and automatic stage-over-stage percentage calculations.

### 3. Dependency Deprecation Fixes
* **Issue:** Passing `palette` without assigning `hue` in Seaborn barplots threw `FutureWarning` deprecation alerts.
* **Fix:** Modernized the syntax (`hue='product_name'`, `legend=False`) to ensure the codebase remains clean and forward-compatible with upcoming `seaborn v0.14.0` releases.