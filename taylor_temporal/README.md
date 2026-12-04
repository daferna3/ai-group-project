# Taylor's DS1 project part

Taylor Court | UH ID 2295500 | Group 6 | COSC 3337

I trained models on older research papers, then checked whether they could guess which journal or conference published a newer paper.

## Result

Complement Naive Bayes got 63.11% right on 12,000 test papers from 2014 through 2017. The SVM got 61.31% right. I used 154,950 papers from eight journals and conferences, chosen from a dataset of 3,079,007 papers.

## Files

* Taylor_Temporal_Classification.ipynb: the code, saved tables, charts, and explanations.
* Taylor_Temporal_Report.pdf: my part of the group report.
* README.md: these instructions.

## How to run it

1. Use Python 3.12 if possible. Install numpy, pandas, scipy, scikit-learn, and matplotlib. Open the notebook in Jupyter or VS Code.
2. Download and unzip DBLP V10 from the link below. Put dblp-ref-0.json, dblp-ref-1.json, dblp-ref-2.json, and dblp-ref-3.json in a folder called dblp-ref beside the notebook.
3. Run the notebook from top to bottom. It can take several minutes. It saves results in a folder called results and keeps a small data cache in _taylor_work.

The tables and charts are saved from the completed experiment. You can read them without running the code again.

## How it works

The models use titles, abstracts, word pairs, and author names as clues. Words and names have separate lists, built only from older papers. For the 2014 test, the models learned from 85,875 papers published from 2004 through 2013.

The last two older years were used to choose the SVM settings. All three models used the same word and name setup. Logistic regression kept C = 2, and Complement Naive Bayes kept alpha = 0.1. The notebook also checks results without author names and for papers with no familiar author names.

I reused the test set while improving the models. A fresh test would need new papers. The code learns its word lists and models only from older papers.

## Data

AMiner DBLP V10 (2017):

https://www.aminer.cn/aboutus/en-US/articles/655db2202ab17a072284bc0c

Download: https://lfs.aminer.cn/lab-datasets/citation/dblp.v10.zip

Course task: https://canvas.uh.edu/courses/35938/assignments/916125
