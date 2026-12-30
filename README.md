# CodeBook ? Data Analysis

A pure-Python exploration of CodeBook, a Delhi-based social network for coders. The internship exercise asks for analysis of a JSON data dump without pandas or NumPy.

## Project structure

- 00_internship_brief.ipynb ? exercise context.
- 01_data_exploration.ipynb ? inspect users, pages, and relationships.
- 02_data_cleaning.ipynb ? remove invalid/duplicate records and references.
- 03_people_you_may_know.ipynb ? second-degree friend recommendations.
- 04_page_recommendations.ipynb ? interest-based page recommendations.
- data/codebook_users.json ? main sample (30 users, 27 pages).
- data/data_quality_sample.json ? data-cleaning practice.
- data/small_recommendation_sample.json ? compact recommendation sample.

## Run

Open this folder in Anaconda Navigator or JupyterLab and run notebooks in numerical order. Python 3 is required; only the standard library is used.

## Notes

The source notebooks contained inconsistent filenames and incomplete cells. These organized notebooks preserve the original learning objectives with runnable implementations. Input JSON files are preserved; the cleaning notebook writes a separate cleaned output.
