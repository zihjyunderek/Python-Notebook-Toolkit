# Python-Notebook-Toolkit

Jupyter notebooks for a first look at a new dataset and for small file chores: folder trees, column lists,
missing values, summary statistics, merges, column renames and a shapefile preview.

## Notebooks

| Notebook | What it does |
| --- | --- |
| `01_folder_structure.ipynb` | Prints the folder and file tree under a path |
| `02_view_columns.ipynb` | Lists the columns of a `.csv` or `.xlsx` file (every sheet) with its first five rows |
| `03_check_missing_values.ipynb` | Missing-value count and share for each column |
| `04_summary_stats.ipynb` | `describe()` and `info()` for a CSV |
| `05_merge_csvs.ipynb` | Stacks every CSV in a folder into one file |
| `06_rename_columns.ipynb` | Cleans column names: trimmed, lower case, underscores |
| `07_folder_preserved_delete_files.ipynb` | Deletes the files under a folder and keeps the folders; bulk renames |
| `08_geopandas_preview.ipynb` | Reads shapefiles and previews their attributes and first rows |
| `09_left_join_and_alphabetically.ipynb` | Left-joins two CSVs on `Area_ID` and `GEOID`, then sorts the other columns alphabetically |

Each notebook takes its paths in its first cells; the paths there are examples.

## Usage

```bash
git clone https://github.com/zihjyunderek/Python-Notebook-Toolkit.git
cd Python-Notebook-Toolkit
uv sync
```

Open a notebook in `notebooks/` with the project's environment as its kernel (Python 3.14, `.python-version`).

## License

BSD 3-Clause (`LICENSE.txt`).
