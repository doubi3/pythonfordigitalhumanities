# Python for Digital Humanities

Code, notebooks and datasets for the **Python for Digital Humanities** YouTube channel.

> Learn Python for text analysis, archives and digital research; no coding experience needed.

**Channel:** [YOUR-YOUTUBE-LINK](https://youtube.com/@pythonfordigitalhumanities) · **Website:** [YOUR-WEBSITE](https://pythonfordh.org)

---

## Who this is for

- Students, lecturers and researchers in the humanities and social sciences
- Librarians, archivists and editors working with texts and collections
- Anyone curious about computational methods who has never written code

No prior programming experience is needed. Everything runs in your browser using Google Colab, so there is nothing to install.

## How to use this repository

1. Watch the episode on the channel.
2. Open the matching folder below.
3. Click the **Open in Colab** badge in the folder's notebook, or download the notebook and run it in Jupyter.
4. Run the cells one at a time, then change the text and settings to try your own material.

## Course outline

| # | Episode | Folder | Video |
|---|---------|--------|-------|
| 01 | What is Digital Humanities, and why Python? | [`01-introduction`](01-introduction) | Coming soon |
| 02 | Setting up: Google Colab and Jupyter | [`02-setup`](02-setup) | Coming soon |
| 03 | Python basics in 15 minutes, using poems and proverbs | [`03-python-basics`](03-python-basics) | Coming soon |
| 04 | Reading and cleaning a text file | [`04-reading-and-cleaning-text`](04-reading-and-cleaning-text) | Coming soon |
| 05 | Counting words: your first text analysis | [`05-word-frequencies`](05-word-frequencies) | Coming soon |
| 06 | Concordances and keywords in context | [`06-concordances`](06-concordances) | Coming soon |
| 07 | Visualizing a text | [`07-visualizing-text`](07-visualizing-text) | Coming soon |
| 08 | Comparing two authors with stylometry | [`08-stylometry`](08-stylometry) | Coming soon |
| 09 | Topic modelling explained for humanists | [`09-topic-modelling`](09-topic-modelling) | Coming soon |
| 10 | Your first mini research project | [`10-mini-project`](10-mini-project) | Coming soon |

Folders and links are added as each episode is released.

## Repository structure

```
python-for-digital-humanities/
├── 01-introduction/
│   ├── notebook.ipynb
│   ├── data/
│   └── README.md
├── 02-setup/
├── ...
├── data/            # shared datasets used across episodes
├── requirements.txt
├── LICENSE
└── README.md
```

Each episode folder contains the notebook, any data it needs, and a short README with the episode's goals, key terms and further reading.

## Running the code locally (optional)

Colab is the easiest route. To run the notebooks on your own computer:

```bash
git clone https://github.com/YOUR-USERNAME/python-for-digital-humanities.git
cd python-for-digital-humanities
python -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Python 3.10 or later is recommended.

## Main libraries

| Purpose | Libraries |
|---------|-----------|
| Text processing | NLTK, spaCy |
| Data handling | pandas |
| Visualization | Matplotlib, Plotly |
| Modelling and stylometry | scikit-learn, Gensim |
| Collecting sources | Requests, BeautifulSoup |
| Networks and maps | NetworkX, GeoPandas, Folium |

Libraries are introduced gradually, so you only need what the current episode uses.

## About the texts and data

Examples use public-domain or openly licensed material, such as Project Gutenberg, Wikisource and open archives. Each dataset folder states its source and licence. If you reuse a dataset, please check and follow its original terms.

Where possible, the channel includes African and Global South sources and texts in languages beyond English.

## Contributing

Corrections, questions and suggestions are welcome.

- Found a bug or a typo? [Open an issue](../../issues).
- Have an improvement? Fork the repository and send a pull request.
- Have a text or dataset you would like to see covered? Open an issue and describe it, including its licence.

## Citing this material

If you use these notebooks in teaching or research, please cite them. A Zenodo DOI will be added here once the first release is archived.

```
YOUR NAME. (2026). Python for Digital Humanities [Code and teaching materials].
GitHub. https://github.com/doubi3/python-for-digital-humanities
```

## Licence

- **Code:** [MIT Licence](LICENSE)
- **Lesson text and written materials:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Datasets:** see the licence stated in each dataset folder

## Contact

Questions or collaboration ideas? Reach out through the channel's About page or open an issue here.
