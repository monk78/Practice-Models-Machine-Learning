# Machine Learning Practice

Jupyter notebooks from learning machine learning step by step. They start with Python and the NumPy, Pandas and Matplotlib libraries, then implement the classic algorithms from scratch, and end with neural networks.

![Python](https://img.shields.io/badge/Python-3-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E)

## Notebooks

### Python and data tools

| Notebook | Topics |
|---|---|
| `dataTypes.ipynb` | Python basics: numbers, strings and formatting, lists, dictionaries, tuples, sets, loops and functions |
| `Numpy.ipynb` | Creating arrays, indexing and slicing (views and copies), array operations, universal functions |
| `PANDAS.ipynb` | Series, DataFrames, multi-level indexes, missing data, `groupby`, merging, joining and concatenating |
| `PandasBY.ipynb` | Exploring real datasets (Gapminder, Ebola time series, weather) with `loc`/`iloc`, grouping and missing-value handling |
| `MatplotLib.ipynb` | Line plots, scatter plots, histograms and log scales |

### Algorithms written from scratch

| Notebook | Algorithm |
|---|---|
| `LinearRegression.ipynb` | Linear regression with gradient descent and **stochastic gradient descent**, on data from `make_regression` |
| `LogisticRegression.ipynb` | Binary logistic regression on two Gaussian clusters, then an extension to more than two classes |
| `KNN.ipynb` | K-nearest neighbours with L2 and L1 distances, written by hand and then with scikit-learn's `KNeighborsClassifier` |
| `KMEANS.ipynb` | K-means clustering on generated data, then applied to **image compression** |
| `HomeWork01.ipynb` | Generating and plotting multivariate Gaussian distributions |
| `assignement.ipynb` | An **ID3 decision tree** (entropy and information gain) on the classic "play tennis" dataset (`tennis.csv`) |

### Neural networks

| Notebook | Topics |
|---|---|
| `minimal_net.ipynb` | A softmax linear classifier and then a two-layer neural network in NumPy, on a three-class spiral dataset |
| `NeuralNetwork.ipynb` | Multi-layer perceptrons: solvers (SGD, Adam, L-BFGS), loss functions, the XOR and circles datasets, compared with logistic regression and KNN |
| `ConvolutionalNeuralNEtwork.ipynb` | How CNN filters work on an image with OpenCV, then a CNN in Keras |
| `languageTranslation.ipynb` | Placeholder (empty) |
| `testter.ipynb` | Checks that NumPy, TensorFlow and Keras import correctly |

## Getting started

```bash
git clone https://github.com/monk78/Practice-Models-Machine-Learning.git
cd Practice-Models-Machine-Learning
pip install numpy pandas matplotlib scikit-learn opencv-python tensorflow keras jupyter
jupyter notebook
```

A few notebooks read data files that aren't in this repository:

- `PandasBY.ipynb`: `data/gapminder.tsv`, `data/ebola_country_timeseries.csv` and `data/weather.csv`
- `assignement.ipynb`: `tennis.csv`
- `ConvolutionalNeuralNEtwork.ipynb`: an image at `./image/raa.jpg`

> `minimal_net.ipynb` uses Python 2 `print` statements, for example `print 'training accuracy'`. Add parentheses to run it on Python 3.
