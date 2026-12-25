# What makes Sephora skincare customers unhappy?

We analysed **1.09 million Sephora skincare reviews** (2,351 products, 2008–2023) to find out what customers complain about, and whether paying more actually buys a better experience.

**Short answer:** pricier products get fewer bad reviews, but not in every category. And when an expensive product disappoints, customers are much more likely to say it wasn't worth the money.

![Project poster](poster/poster.png)

## Main findings

**1. Two complaints lead.** "Didn't work" appears in 51.9% of negative reviews and skin reactions in 44.5%. The top complaint depends on the category: texture and look for sunscreen (72%), "didn't work" for eye care (68%).

![What customers complain about](figures/chart_llm_complaint_shares.png)

**2. Paying more usually pays off, with exceptions.** Negative reviews fall from 11.8% for the cheapest quarter of products to 9.0% for the most expensive (adjusted for category mix). Lip balms go the other way (8.3% to 18.5%), and mid-priced sunscreens do worst of all (24.5%).

**3. Expensive products are judged on value.** "Not worth the money" rises from 15.8% to 36.1% of negative reviews between the cheapest and most expensive quarter. When the price doubles, the odds of this complaint go up by about half (odds ratio 1.53, p < 0.001). Skin reactions and "didn't work" show no link with price.

![Complaints by price quartile](figures/chart_price_tiers.png)

**4. An LLM reads complaints far better than clustering.** We checked both methods against 124 reviews labelled by hand.

| Method | Micro F1 [95% interval] | Macro F1 | All themes correct |
|---|---|---|---|
| LLM (Claude Haiku 5.5) | 0.82 [0.78, 0.86] | 0.72 | 59% |
| K-Means (25 clusters) | 0.44 [0.37, 0.51] | 0.37 | 22% |

The main reason: 39% of the hand-labelled reviews raise more than one complaint, and K-Means can only give each review one cluster.

## What we would tell a brand

- Show clearly what the extra money buys, and back top-priced treatments with clinical results.
- Look into mid-priced sunscreens, which get the most negative reviews of any sunscreen tier.
- Run the LLM classifier on new reviews and flag it when one type of complaint suddenly grows.

## How it works

1. **Explore** ratings by category and price quartile.
2. **Discover** complaint themes in the 1–2 star reviews with TF-IDF, SVD and K-Means.
3. **Label** about 101,000 negative reviews with an LLM (LangChain, structured output, a codebook of seven themes).
4. **Validate** both methods against hand labels, with bootstrap confidence intervals.
5. **Test** the link between price and complaints with logistic regression, with standard errors clustered by product.

| Notebook | What it does |
|---|---|
| [1_Descriptive_Analysis](notebooks/1_Descriptive_Analysis.ipynb) | Ratings, categories and price quartiles |
| [2_Identify_Customer_Dissatisfaction](notebooks/2_Identify_Customer_Dissatisfaction.ipynb) | Text clustering and the price ladder |
| [4_LLM_vs_KMeans](notebooks/4_LLM_vs_KMeans.ipynb) | LLM classifier, validation, prompt test |
| [5_price_hypothesis](notebooks/5_price_hypothesis.ipynb) | Logistic regression on price |
| [6_LLM_all_reviews](notebooks/6_LLM_all_reviews.ipynb) | LLM labels for all negative reviews |

Number 3 is the hand-labelled data (`3_human_labels.xlsx`), not a notebook.

## What we tried and dropped

- **A sentiment classifier.** We built one first, but the star ratings already show who is unhappy. The useful question was why.
- **Other ways to tag complaints.** On our first 104 hand-labelled reviews, topic modelling (NMF) reached a micro F1 of 0.54 and sentence embeddings (SBERT) 0.61. The LLM reached 0.81.
- **A bigger model.** Claude Sonnet scored 0.84 against 0.82 for Haiku. That is within the noise and cost about 20 times more, so we kept Haiku.
- **A result that didn't last.** In a first sample of about 1,000 reviews, skin reactions seemed to fall as prices rose (49% to 42%, p = 0.056). With 8,000 reviews the pattern was gone.

One thing we kept: a detailed prompt. Giving the LLM full definitions and rules instead of only the theme names raised its score from 0.73 to 0.82.

The prompt test is in notebook 4. The other experiments are described in our project report and their code is not in this repo.

## Run it

```bash
pip install -r requirements.txt
cd notebooks
jupyter lab
```

- **Notebooks 4, 5 and 6** run straight away with the label files in this repo. No API key needed.
- **Notebooks 1 and 2** need the raw data. Download it from [Kaggle](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews) and put the `reviews_*.csv` files and `product_info.csv` in `notebooks/`.

**About the data files:** we removed the review titles and replaced the review texts and reviewer IDs with random codes. The labels and results are unchanged. To label reviews again with the LLM, you need the original texts from Kaggle.

## Limitations

- Reviewers choose to write, so these rates describe reviewers, not all buyers.
- The LLM was checked on 124 reviews, most of them labelled by one person. Rare themes have too few examples to judge.
- The regression covers four categories and shows associations, not causes.
- Prices are current list prices, not what each customer paid.

## Team

Alex Chen, Eva Baur, Weronika Krol and Xinqi Yang. Group project for IEOR E4523 Data Analytics & Machine Learning, Columbia University, Fall 2026.

Data: nadyinky, *Sephora Products and Skincare Reviews*, Kaggle (CC BY 4.0). This project is not affiliated with Sephora.
