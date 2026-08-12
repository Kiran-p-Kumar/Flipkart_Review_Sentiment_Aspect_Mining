# Flipkart Review Sentiment & Aspect Mining

**An NLP pipeline that mines 162K+ Flipkart reviews to find what star ratings hide — quantifying sentiment directly from review text, detecting rating-sentiment mismatches, and ranking products by complaint risk.**

## Why This Matters

Star ratings are a lossy signal — a 3★ review and a 1★ review can describe the same complaint, and a high average rating can still mask a vocal negative minority on specific products. A category or product team acting on ratings alone is flying partially blind. This project builds the missing layer: sentiment extracted directly from text, cross-checked against ratings, and rolled up into a risk score per product.

## Business Impact

- Found a **13.3% rating-sentiment mismatch rate** — reviews where the star rating and the actual text sentiment disagree, a blind spot pure ratings dashboards miss entirely
- At **3★, only 75% of reviews were text-positive**, exposing that "neutral" ratings hide a meaningful share of dissatisfied customers
- Extracted 5 recurring complaint topics via LDA from negative reviews, giving a concrete, ranked list of *why* customers are unhappy — not just that they are
- Built a **risk-scored product leaderboard** (rating + negative % + review volume) that a category manager could hand straight to a QA or vendor team

## Approach

| Stage | What I Did |
|---|---|
| **Cleaning** | Deduplicated ~27K of 189,874 raw reviews; normalized text and handled missing ratings |
| **Sentiment scoring** | VADER compound score per review → Positive / Neutral / Negative |
| **Mismatch detection** | Flagged reviews where star rating and text sentiment disagree |
| **Topic mining** | CountVectorizer bigrams + LDA to extract 5 complaint topics from negative reviews |
| **Statistical validation** | ANOVA across rating groups + Pearson correlation (sentiment score vs. rating) |
| **Risk scoring** | Combined avg rating, negative %, and volume into a per-product risk score |

## Key Results

| Metric | Value |
|---|---|
| Reviews Analyzed | 162,707 |
| Average Rating | 4.07 ★ |
| Positive Sentiment | 83.6% |
| Negative Sentiment | 13.2% |
| Rating–Sentiment Mismatch | 13.3% |

## Skills Demonstrated

Python (pandas, NLTK VADER, scikit-learn) · NLP (sentiment analysis, LDA topic modeling) · statistical testing (ANOVA, Pearson correlation) · dashboard design (dark-theme Matplotlib, 300 DPI)

## Repository Structure
Flipkart_Review_Sentiment_Aspect_Mining/
├── Flipkart_Sentiment_Analysis.ipynb
├── data/
│ ├── flipkart_product.csv
│ └── flipkart_reviews_cleaned.csv
├── screenshots/
│ └── dashboard.png
└── README.md


## How to Run

```bash
pip install pandas nltk scikit-learn scipy matplotlib seaborn wordcloud
jupyter notebook Flipkart_Sentiment_Analysis.ipynb
```

## Author

**Kiran Kumar** — B.Sc. Data Science
[LinkedIn](https://linkedin.com/in/kiran-p-kumar) · [GitHub](https://github.com/Kiran-p-Kumar) · [Portfolio](https://kiran-kumar-portfolio-six.vercel.app)
