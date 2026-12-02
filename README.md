# AI Quality Reviewer: Classifying Arabic Product Reviews by Product Quality

Star ratings often mix product quality with things the seller doesn't control, like late delivery or a bad website experience. A customer may give 3/5 because shipping was slow, even if the product itself is excellent.

This project builds a classifier that reads **Arabic Amazon reviews** and labels them by the **quality of the product itself**.

📄 **Report:** [`report/AI_Quality_Reviewer_Report.pdf`](report/AI_Quality_Reviewer_Report.pdf)
📓 **Notebook:** [`DataScience_Project.ipynb`](DataScience_Project.ipynb)

**Team:** Muath Bamuqabil, Yasser Hireche (AI438 – Selected Topics in Data Science, University of Prince Muqrin)

---

## Labels

| Label | Meaning |
|---|---|
| 0 | Low quality |
| 1 | Medium quality |
| 2 | High quality |

## Example Reviews

| Review | Label |
|---|---|
| الشكل حلو بس الجوده سيئة البكسلات باينه بشكل واضح جدا | 0 – Low |
| ماتعزل الصوت لكن حلوه جدا وسعرها حلو | 1 – Medium |
| ممتاز كجودة تصنيع وحجم مُرضي جداً | 2 – High |

## Pipeline

1. **Data collection:** We scraped Amazon (Saudi Arabia) reviews with `requests` and `BeautifulSoup`, targeting popular products that have more than 500 reviews. This gave 538 reviews with title, content, rating, and date.
2. **Preprocessing:**
   - Kept only the review text.
   - Removed "Read more" / "اقرأ المزيد".
   - Kept Arabic characters only.
   - Dropped reviews under 4 characters and duplicates, leaving 386 reviews.
   - Kept stop words on purpose, because removing words like "ليس" flips the meaning.
3. **Annotation:** Two annotators labeled every review independently. Reviews where they disagreed by more than one class were dropped. For close votes, the lower label was kept. This left **344 labeled reviews**.
4. **Exploratory analysis:** Label distribution, review length, length vs. label, word cloud, and the most frequent words.
5. **Data augmentation:** Back-translation (Arabic → English → Arabic) with `googletrans` doubled the data to 688 samples.
6. **Modeling:** Bag of Words (`CountVectorizer`) features with Logistic Regression, Random Forest, Naive Bayes, and a linear SVM. 80/20 train/test split.

## Results

| Model | Accuracy (before augmentation) | Accuracy (after augmentation) |
|---|---|---|
| Logistic Regression | 56.5% | 71.0% |
| Random Forest | 62.3% | 63.8% |
| Naive Bayes | 60.9% | **75.4%** |
| SVM (linear) | 62.3% | 69.6% |

## Files

| File | Description |
|---|---|
| `DataScience_Project.ipynb` | Full pipeline: scraping, cleaning, annotation, analysis, augmentation, and modeling |
| `Reviews_Dataset.csv` | Raw scraped reviews (538) |
| `FinalsReviews.csv` | Cleaned and annotated reviews (344) |
| `MergedReviews.csv` | Annotated and back-translated reviews (688) |
| `report/` | Project report (PDF) |

## Run It

```bash
pip install pandas scikit-learn matplotlib seaborn wordcloud arabic-reshaper python-bidi googletrans==4.0.0rc1 beautifulsoup4 requests
jupyter notebook DataScience_Project.ipynb
```
