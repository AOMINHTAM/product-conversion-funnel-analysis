# 🛒 Product Performance & Conversion Funnel Analysis

A comprehensive diagnostic analysis of E-commerce product portfolios focusing on Net Revenue yield, Refund Rate monitoring, and Step-by-Step Conversion Funnel optimization using interactive Plotly visualizations.

---

## 🎯 1. Business Context & Strategic Objectives

* **Business Scenario:** The business is experiencing a discrepancy between top-of-funnel traffic and bottom-line revenue. The analytics team must audit product-level performance and identify precise drop-off points within the customer journey.
* **Analytical Objectives:**
  * Calculate GAAP-aligned Net Revenue by accounting for product refunds.
  * Construct session-based conversion funnels tracking users from Catalog (`/products`) $\rightarrow$ Product Detail Page (PDP) $\rightarrow$ Cart $\rightarrow$ Checkout.
  * Compare the behavioral conversion metrics between two flagship items: *The Original Mr. Fuzzy* vs. *The Forever Love Bear*.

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

### 1. Revenue & Risk Portfolio
* **Top Revenue Driver:** *The Original Mr. Fuzzy* drives the vast majority of net revenue. 
* **Quality Control Risk:** *The Birthday Sugar Panda* exhibits the highest refund rate in the catalog, requiring immediate supply-chain or product-description audits.

### 2. Funnel Diagnostics (The "Love Bear" Paradox)
* **Top-of-Funnel (Catalog $\rightarrow$ PDP):** *Mr. Fuzzy* captures a massive **62.2%** of all catalog traffic, while *Love Bear* struggles with visibility, capturing only **10.0%**.
* **Mid-Funnel (PDP $\rightarrow$ Cart):** Once a user views the *Love Bear*, it demonstrates a significantly superior Cart-Add conversion rate (**55.6%**) compared to *Mr. Fuzzy* (**43.0%**). The product is highly persuasive but under-exposed.

### 3. The Checkout Bottleneck
* Across all product lines, the transition from Cart to Successful Order (`/thank-you`) suffers a **66% abandonment rate**. 

---

## 🚀 4. Strategic Recommendations

1. **Leverage Traffic via Cross-Selling:** Given *Mr. Fuzzy's* massive traffic footprint and *Love Bear's* superior cart-add conversion, bundle the two products or inject *Love Bear* as a "Frequently Bought Together" widget on *Mr. Fuzzy's* page.
2. **Checkout UX Overhaul:** A 66% cart abandonment rate points to severe friction (e.g., hidden shipping fees, mandatory account creation). Streamline the checkout process and make auxiliary costs transparent early in the funnel.
3. **Automated Recovery:** Deploy an Abandoned Cart Retargeting flow (Email/SMS) triggering 1 hour and 24 hours after a user drops off at the `/cart` step.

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