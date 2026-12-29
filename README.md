# Vegetable Recommender - Content Based Filtering

Finds nutritional substitutes for a vegetable by comparing 94 vegetables across 21 nutrients with cosine similarity.

| Engine | Compares | Useful for |
|---|---|---|
| Macro | energy, water, protein, fat, carbs, fibre, sugars | managing calories or carbs |
| Micro | 14 vitamins and minerals | replacing a vitamin or mineral source |
| Holistic | all 21 nutrients | the closest overall match |

## Example

```python
recommend_vegetables_based_on_liking("Beet greens", engine="micro", top_n=3)
# Spinach, raw · Chard, swiss, cooked · Spinach, cooked
```

Partial names work, and unknown vegetables return a helpful message.

## Results

There are no user ratings to test against, so the engines are checked with a natural experiment: given a raw vegetable, do they find its cooked version, and the reverse? The settings were chosen on 15 pairs and tested on 15 others.

| Engine | Right answer first | In the top 5 |
|---|---|---|
| Macro | 23% | 60% |
| Micro | 77% | 80% |
| **Holistic** | **80%** | **80%** |
| Random guess | 1% | 5% |

![Similarity engines](images/similarity_engines.png)

## Workflow

1. **Assessment and cleaning** – kcal/kJ split, "-" handled, median imputation
2. **EDA** – distributions, correlations and nutrient leaders
3. **Tuning/test split** – raw/cooked pairs divided in half
4. **Feature engineering** – macro and micro groups, log transform, standardisation
5. **Similarity engines** – cosine similarity matrices
6. **Tuning** – log against raw values, cosine against Euclidean
7. **Evaluation** – hit rate on unseen pairs
8. **Recommendations** – lookup function with edge-case handling

**Data corrections:** duplicate celery rows removed, and a misplaced decimal point fixed for raw celeriac (90.2 g of carbohydrate next to 88 g of water per 100 g).

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/vegetable_recommender.ipynb
```

**Tech stack:** Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn
