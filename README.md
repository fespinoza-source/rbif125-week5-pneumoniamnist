# PneumoniaMNIST Chest X-Ray Classification

RBIF125 Week 5 project by Fernando Espinoza.

This notebook uses a small PyTorch convolutional neural network to
classify PneumoniaMNIST chest X-rays as normal or pneumonia.

## Run the notebook

Open `RBIF125_Week5_PneumoniaMNIST.ipynb` in Google Colab and run the cells
from top to bottom. The notebook installs MedMNIST and downloads the data.

## Data and results

The supplied splits contain 4,708 training images, 524 validation images,
and 624 test images. The baseline CNN reached 93.3% validation accuracy.
Adding dropout increased validation accuracy to 94.5% in this experiment.
The dropout model scored 83.5% on the held-out test set (521 of 624 correct).
