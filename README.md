# AI Based Smart Irrigation Advisory Framework for Precision Agriculture

This repository contains the code for our paper "AI Based Smart Irrigation Advisory Framework for Precision Agriculture".

## Overview
The framework has two connected stages:
1. **Disease classification:** a pretrained Vision Transformer (ViT-B/16) classifies tomato leaf images into 8 classes (Bacterial Spot, Early Blight, Healthy, Late Blight, Mosaic, Powdery Mildew, Septoria and Wilt) and gives a confidence score.
2. **Irrigation advisory:** a fuzzy logic system takes the predicted disease, the confidence score and the crop growth stage, and produces an irrigation recommendation of Reduce, Normal or Increase.

## Datasets
- **SLIF Tomato dataset:** 500 images per class (4,000 images), split 70% training, 15% validation and 15% testing.
- **TFDD dataset:** used as an unseen external test set for Early Blight, Healthy and Late Blight.

## Results
- Validation accuracy on the SLIF Tomato dataset: 97.17%
- External accuracy on the TFDD dataset: 29.41% (macro F1-score 28.80%), which shows limited cross-dataset generalization.

## Installation
pip install -r requirements.txt

## Usage
Open final_project.ipynb in Jupyter Notebook or Google Colab and run the cells in order."

## Citation
Surti B, Nagmote A. AI Based Smart Irrigation Advisory Framework for Precision Agriculture.
