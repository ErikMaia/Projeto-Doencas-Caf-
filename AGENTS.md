# Repository Guidelines

## Project Structure

- `AgroLeaf_Analytics_BRACOL.ipynb` contains the coffee leaf classification workflow, from BRACOL data ingestion and feature extraction through Spark MLlib training, evaluation, and single-image prediction.
- `data/incoming/dataset.csv` contains BRACOL metadata. The numbered JPEGs are in `data/incoming/images/`. Keep the original inputs intact.
- `Lab_Avaliativo_Final_Orientações.docx.pdf` contains the assignment rubric. The notebook writes generated inventories, features, metrics, and models under `agroleaf_data/{bronze,silver,gold}/`.

## Local Development

Use Python 3.11 and a Java runtime on `PATH`. From the repository root, run `python -m pip install notebook` in the Python environment you intend to use, then launch `jupyter notebook AgroLeaf_Analytics_BRACOL.ipynb`. Select that environment's kernel and run the setup cell, which installs PySpark 3.5.3 and the analysis dependencies.

For the bundled dataset, set `SOURCE = Path("data/incoming")` and point `LABEL_CSV` to a prepared manifest with `path` and `label` columns and optional `group_id`. Match metadata IDs to paths such as `images/1.jpg` and validate the label mapping before training. The bundled CSV needs this conversion. Class-organized BRACOL inputs can use the notebook's folder-based label inference.

## Coding Style

Use four-space Python indentation, `snake_case` for functions and variables, and uppercase names for notebook parameters such as `SEED` and `N_FOLDS`. Follow the existing Portuguese Markdown and retain the established class names and feature prefixes.

## Validation

Restart the kernel and run all cells in order. Use the notebook's assertions to verify 52 finite features per image, disjoint train and test groups, and representation of every class in each cross-validation fold. Fit preprocessing within the training pipeline, select models using cross-validation, and reserve the holdout for final evaluation.

## Commits and Pull Requests

Use short, imperative commit subjects, for example `Validate BRACOL label mappings`. Describe the change, the input data and settings used, and the validation performed. Link related issues when available and include updated metrics or plots when the results change.
