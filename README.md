## MedSearch — Search Engine for Medical Schools

## Student Name(s)
- أحمد عبد الدايم يوسف
- أحمد حسن كامل
- أحمد علاء أحمد فخري
- أحمد شعبان احمد

## Project Description
MedSearch crawls medical school websites and searches the collected pages in three modes:

- **Keyword:** inverted index with TF-IDF and cosine similarity (BM25 is also compared).
- **Semantic:** sentence embeddings (`intfloat/multilingual-e5-small`) over page chunks.
- **Hybrid:** combines both rankings with Reciprocal Rank Fusion.

The pipeline covers crawling (respecting `robots.txt`), English and Arabic normalization, stop word removal, stemming, ranking, and a Gradio web interface.

## Evaluation
Keyword configurations (stemming, stop words, title boost, BM25) are compared on 12 queries using Precision, Recall, P@5, MAP and MRR. Relevance must be judged by hand before the metrics are computed (see How to Run).

## Technologies and Tools
Python, Requests, BeautifulSoup, NLTK, scikit-learn, Sentence Transformers, NumPy, pandas, Matplotlib, Gradio.

## How to Run
The notebook is written for Google Colab.

1. Upload `src/MedSearch.ipynb` to Colab.
2. Run the cells in order. The first run crawls the websites and creates `documents.json`.
3. For evaluation, label the downloaded `qrels_to_label.csv` (1 = relevant, 0 = not relevant), save it as `qrels.csv` and upload it when asked.
4. Open the `gradio.live` link to use the search interface.

To run locally, install the dependencies with `pip install -r requirements.txt`, skip the cells that use `google.colab`, and put `qrels.csv` next to the notebook.

## Screenshots
