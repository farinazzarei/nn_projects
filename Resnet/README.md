# ResNet

In this project, we implemented the ResNet architecture using the PyTorch library on the CIFAR-10 dataset. We split the
dataset into training and test sets and applied several data augmentation techniques to increase the size and diversity
of the training data. First, we implemented a plain network without any residual connections and calculated the training
and test loss and accuracy. We observed that neither 20 nor 32 layers had a significant effect on improving model
performance. However, when we introduced residual connections at the output of each basic block, both loss and accuracy
improved noticeably.


## requirements
[python](https://www.python.org/downloads/)

Use the package manager [pip](https://pip.pypa.io/en/stable/) to install packages.

```bash
pip install torch
pip install scikit-learn
pip install matplotlib
```

## how to run
To run this Jupyter Notebook, you can either open it in Google Colab using the link below or run it locally using Jupyter Notebook.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farinazzarei/nn_projects/blob/main/Resnet/Resnet.ipynb)

Install Jupyter Notebook (if you don't have it yet):

```bash
pip install notebook
```
clone this repository :
```bash
git clone https://github.com/farinazzarei/nn_projects.git
cd nn_projects/Resnet
```
Launch Jupyter Notebook:
```bash
jupyter notebook
```
open the notebook file in your browser 
