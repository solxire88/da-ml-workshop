# Data Analysis & Advanced Machine Learning

A hands-on workshop for learning how **data work** improves a machine learning model. It comes with a slide deck, a follow-along notebook and a messy dataset to clean.

![Title slide: Data analysis and advanced machine learning, Alphabit Club](docs/images/slide-title.jpg)

**The question:** which cash-on-delivery orders will be returned?

**The idea:** train the same XGBoost model twice, first on the crude data, then again after you have cleaned, explored and improved it. Compare the two.

## What you will learn

- Use a notebook and **pandas** to load and inspect a table
- Turn text columns into numbers with **one-hot encoding**
- Split data into train and test sets, and measure a model with **recall**
- Clean duplicates, typos, wrong types, impossible values and missing values
- Find patterns with `groupby` and charts
- Build new columns from what you found, and avoid **data leakage** and **target leakage**
- Handle an unbalanced target with a **class weight** (SMOTE is explained in the slides as the other way)

You start from the basics: the first exercises are running a code cell and writing a text cell.

## Workshop flow

![Chapters 0 to 2 build a first model on the crude data. Chapters 3 to 5 clean, explore and engineer the data. Chapter 6 trains the final model and compares it with the first.](docs/images/workshop-flow.svg)

| Chapter | Title | The question it answers |
| --- | --- | --- |
| 0 | Getting started | How do I open and look at the data? |
| 1 | Models speak numbers | Why can't the model read our table? |
| 2 | The baseline | How good is our first model, really? |
| 3 | Clean the mess | Is the data right? |
| 4 | Explore | What does the data say? |
| 5 | Engineer the signal | How do we turn discoveries into columns? |
| 6 | The final model | Does the same model do better on well-handled data? |

## Get started

### Run it on your computer

You need Python 3 and git (or use **Code → Download ZIP** on GitHub).

```bash
git clone https://github.com/solxire88/da-ml-workshop.git
cd da-ml-workshop

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook workshop_notebook.ipynb
```

[`requirements.txt`](requirements.txt) installs pandas, NumPy, Matplotlib, scikit-learn, XGBoost and Jupyter. Start Jupyter from the project folder, because the notebook reads files with paths such as `data/orders_raw.csv`.

### Or use Google Colab

Add a new code cell at the top of the notebook and run it first, so that Colab has the data and `requirements.txt`:

```python
!git clone https://github.com/solxire88/da-ml-workshop.git
%cd da-ml-workshop
```

## Follow along

1. Open the slides: double-click `slides/index.html` to open it in your browser (GitHub only shows its source code).
2. Open `workshop_notebook.ipynb` next to it.
3. Run the cells from top to bottom with **Shift + Enter**.
4. Some cells are **empty on purpose**. Type the command yourself; the slides show which one.
5. In Chapter 3 there is a small **TODO**: fill in the blanks and remove the `#`.

| Slide control | Action |
| --- | --- |
| `→`, `Space` or click | Next step |
| `←` | Back |
| `F` | Full screen |
| `Home` / `End` | First / last slide |

To read the slides with every step already revealed, add `?all=1` to the end of the address in your browser.

**Picking up later?** Run the cells in order. Chapter 6 uses values created in Chapter 2, so use **Run all above** before continuing from the middle.

## A look inside

**From one decision tree to XGBoost**

![Slide explaining a decision tree and XGBoost as many small trees](docs/images/slide-xgboost.jpg)

**Cleaning: five spellings, one wilaya**

![Slide showing Alger spelled five ways and fixed with lowercase, strip and a fix list](docs/images/slide-typos.jpg)

**Exploring: where do parcels come back?**

![Slide with a bar chart of return rate by wilaya against the base rate](docs/images/slide-return-by-wilaya.jpg)

<details>
<summary><b>Spoiler: the discoveries and the final score</b> (try the workshop first)</summary>

<br>

![Slide showing return rate by order hour and by delivery days](docs/images/slide-discoveries.jpg)

Night orders and long deliveries are returned much more often. They become the columns `order_hour` and `delivery_days`.

| Model | Recall on the test set |
| --- | --- |
| First model, crude data | 0.25 |
| Final model, after the data work | 0.68 |

The final model also uses a class weight and a few different settings. Your numbers may differ a little with other library versions.

</details>

## Project files

| Path | What it is |
| --- | --- |
| [`workshop_notebook.ipynb`](workshop_notebook.ipynb) | The follow-along notebook |
| [`slides/index.html`](slides/index.html) | The slide deck |
| [`data/orders_raw.csv`](data/orders_raw.csv) | The messy orders table: 8,480 rows, 14 columns |
| [`requirements.txt`](requirements.txt) | Python libraries |

The notebook creates `data/orders_clean.csv` and `data/orders_features.csv` while you work.

## Next steps

Once you finish, the slides suggest trying cross-validation, other models such as logistic regression, and Kaggle.

## Credits and license

Workshop by **Chementel Naoufel** for the **Alphabit Club**. Released under the [MIT License](LICENSE).
