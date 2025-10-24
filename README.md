# iPrint News Recommendation System

## 🌟 Project Goal

The primary objective of the **iPrint News Recommendation System** is to build a robust, personalized, and hybrid recommendation engine that addresses user churn by providing highly relevant and diverse content.

The system is designed to fulfill two critical business needs using advanced collaborative filtering and matrix factorization techniques:

1.  **Morning Recommendations (Discovery):** Recommend the **top 10 new and relevant articles** at the start of the day to introduce users to new interests and prevent content fatigue.
2.  **Similar Item Recommendations (Engagement):** Recommend the **top 10 similar news articles** when a user clicks on an article, confirming their interests and maximizing engagement.

---

## 🏗️ Architecture and Implementation

The solution is implemented as a **Hybrid Recommender System** combining the strengths of four fundamental approaches:

1.  **User-Based Collaborative Filtering (UBCF):** Finds items liked by users with similar historical preferences.
2.  **Item-Based Collaborative Filtering (IBCF):** Finds items that are behaviorally similar to those the user has interacted with.
3.  **Content-Based Filtering (CBF):** Finds items that are topically similar based on keywords (using TF-IDF).
4.  **Matrix Factorization (ALS):** Utilizes Alternating Least Squares (ALS) to uncover latent user preferences and item features, enhancing serendipity.

The core logic is modularized into dedicated classes for Data Preprocessing, EDA, and each individual model, all culminating in the **`HybridRecommender`** class.

### 1. Data Preprocessing

The `DataPreprocessor` handles raw user interaction and content metadata.

*   **Filtering:** Only English-language articles present on the platform are retained for relevance.
*   **Implicit Ratings:** User engagement is converted into explicit ratings using a weighted system:
    *   `content_followed`: **5.0**
    *   `content_commented_on`: **4.0**
    *   `content_saved`: **3.0**
    *   `content_liked`: **2.0**
    *   `content_watched`: **1.0**

### 2. The Hybrid Approach

The `HybridRecommender` implements different combination strategies tailored for specific use cases:

#### A. Morning Recommendations (Discovery)

*   **Goal:** Maximize diversity and novelty.
*   **Method:** Uses a weighted hybrid of ALS (0.4), Content-Based (0.3), User-Based CF (0.2), and minimal Item-Based CF (0.1).
*   **Result:** The ALS and Content-Based components ensure the inclusion of new, topically relevant items, achieving a better balance between personalization and discovery. Crucially, the system filters out articles the user has already read.

#### B. Similar Item Recommendations (Engagement)

*   **Goal:** Provide highly relevant contextual results based on the currently viewed article.
*   **Method:** Uses a weighted hybrid of **Content-Based Filtering** and **Item-Based Collaborative Filtering** on the fly.
*   **Result:** This combination ensures that recommendations are both thematically linked (via CBF on text descriptions) and behaviorally linked (via IBCF on user interaction history), guaranteeing maximum relevance to the user's immediate interest.

---

## 🏆 Model Evaluation and Performance

A comprehensive offline evaluation was performed using a `ComprehensiveModelEvaluator` class, which calculated multiple ranking metrics (Precision@k, Recall@k, MAP@k, NDCG@k) on a separate test set.

The models were ranked based on **NDCG@10** (Normalized Discounted Cumulative Gain), which prioritizes relevant items ranked higher in the recommendation list.

| Rank | Model Name | Precision@10 | NDCG@10 | Key Insight |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Primary Hybrid Model (Weighted)** | **0.1150** | **0.1228** | **Overall Winner.** Optimal balance of components provides the best combined accuracy and ranking quality. |
| 2 | Item-Based Collaborative Filtering | 0.1050 | 0.1190 | Best performing individual model, demonstrating strong item-to-item relationship stability in the dataset. |
| 3 | User-Based Collaborative Filtering | 0.0750 | 0.0872 | Solid baseline, but its performance suggests high user preference volatility. |
| 5 | ALS Model | 0.0650 | 0.0789 | Strong discovery potential, but slightly lower accuracy than neighborhood methods in offline tests. |
| 9 | Content-Based Filtering | 0.0600 | 0.0612 | Lowest ranking performance, but crucial for solving the **Cold Start Problem** and ensuring catalog coverage. |

**Conclusion:** The superior performance of the **Primary Hybrid Model** (Rank 1) validates the strategy of combining Item-Based CF's precision with the diverse insights from ALS and Content-Based methods.

---

## 📈 Online Evaluation Strategy

To confirm the offline results and measure real-world user engagement, the following A/B tests are recommended:

### 1. A/B Test (Primary Goal: Validate Winner)

*   **Group A (Control):** Item-Based Collaborative Filtering (Best individual model).
*   **Group B (Treatment):** The winning **Primary Hybrid Model**.
*   **Metric:** Click-Through Rate (CTR) and Conversion Rate (e.g., interaction beyond clicking).

### 2. A/B Test (Secondary Goal: Discovery)

*   **Group A (Control):** The winning **Primary Hybrid Model**.
*   **Group B (Treatment):** The **Morning Recommendations** model (optimized for discovery).
*   **Metric:** CTR on long-tail items (low popularity) and overall catalog coverage served to users.

### 3. Interleaving Test (Rapid Iteration)

*   **Method:** Interleave recommendations from the Primary Hybrid Model and the Item-Based CF model into a single list shown to the user.
*   **Purpose:** Provides a fast and sensitive way to confirm which model's ranking is preferred by users (which items get clicked more frequently).
