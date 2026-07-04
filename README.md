# StackGRU: A Robust Sequential Learning Model for Appliance Energy Forecasting

[![Paper](https://img.shields.io/badge/Paper-IEEE%20QPAIN%202026-blue)](https://ieeexplore.ieee.org/abstract/document/11546182)
[![Framework](https://img.shields.io/badge/Framework-PyTorch-orange)](https://pytorch.org/)
[![License](https://img.shields.io/badge/License-Academic%20Use-green)](#license)

Official implementation of:

**StackGRU: A Robust Sequential Learning Model for Appliance Energy Forecasting**

Published in **IEEE 2nd International Conference on Quantum Photonics, Artificial Intelligence, and Networking (QPAIN 2026)**

🔗 **Paper:** https://ieeexplore.ieee.org/abstract/document/11546182

---

## Overview

This repository presents **StackGRU**, a lightweight deep sequential learning framework for appliance energy forecasting.

The proposed model employs stacked Gated Recurrent Units (GRUs) to effectively learn both short-term and long-term temporal dependencies in multivariate energy consumption data.

Compared with CNN-LSTM, CNN-GRU, and StackLSTM, **StackGRU** achieves the best forecasting performance on the Appliance Energy Prediction (AEP) dataset.

---

## Features

- StackGRU implementation
- CNN-LSTM baseline
- CNN-GRU baseline
- StackLSTM baseline
- Data preprocessing
- Model training
- Model evaluation


---



## Dataset Preparation

Download the **Appliance Energy Prediction (AEP)** 

Perform preprocessing before training, including

- Missing value removal
- Outlier removal
- Feature normalization
- Feature selection
- Sliding window generation

---


## Results

| Model | MAE | RMSE |
|------|------|------|
| CNN-LSTM | 0.1130 | 0.1540 |
| CNN-GRU | 0.1472 | 0.1851 |
| StackLSTM | 0.1087 | 0.1518 |
| **StackGRU** | **0.1060** | **0.1504** | :contentReference[oaicite:2]{index=2}

---

## Citation

If you use this work, please cite:

```bibtex
@inproceedings{Mia2026StackGRU,
  title={StackGRU: A Robust Sequential Learning Model for Appliance Energy Forecasting},
  author={Mia, Md. Rokon and Rayhan, Md. and Mahmood, Mohammad Sakib and Akter, Nasrin and Hossain, Md. Arafat and Hasan, Md. Tareq},
  booktitle={2026 IEEE 2nd International Conference on Quantum Photonics, Artificial Intelligence, and Networking (QPAIN)},
  year={2026},
  organization={IEEE},
  doi={10.1109/QPAIN66565.2026.11546182}
}
```

---

## Acknowledgements

We thank the authors of the **Appliance Energy Prediction (AEP)** dataset and the PyTorch community for providing excellent open-source resources.

---

## License

This project is intended **for academic research purposes only**.

**Commercial use is not permitted.**
