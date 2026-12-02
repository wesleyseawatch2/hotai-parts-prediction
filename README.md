# Toyota Vehicle Repair Parts Prediction Project

Developing a system that predicts the types and quantities of parts needed for vehicle repairs (Hotai Motor / Toyota Taiwan).

Project page: https://wesleyseawatch2.github.io/hotai-parts-prediction/

Industry–academia collaboration between Hotai Motor and the National Taipei University GDGC (Hotai Motor AI Model Development program), Oct 2024 – May 2025. Role: project member.

## Summary

- **Automated ETL** over years of dealership repair history and work orders (SQL + Python): type unification, date parsing, missing-value handling, and features such as vehicle age at service and time-of-day bucket.
- **Chinese text processing** of free-text repair notes: jieba segmentation, a domain stopword list, TF-IDF.
- **Parts taxonomy**: thousands of part names grouped into 18 vehicle systems with keyword dictionaries plus TF-IDF cosine similarity.
- **RAG**: a vector index of past repair descriptions enriches unstructured notes, improving data quality and model accuracy by about 20%.
- **XGBoost** models predict which part types a repair needs and how many of each; quantity MAE under 1.5 parts.
- **Work-order automation**: an end-to-end SQL + Python flow drafts work orders, cutting generation time by 30%.

## Data

The repair records belong to Hotai Motor and are confidential. This repository holds only the project page; it contains no raw data, data-derived statistics or proprietary code.
