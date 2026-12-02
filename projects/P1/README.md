# Early Detection of Network Intrusions Using Neural Networks

## 1. Problem Statement

Traditional Intrusion Detection Systems (IDS) may require multiple network observations before identifying malicious activity. This can delay security alerts and give attackers more time to compromise network infrastructure.

This project investigates the use of **Neural Networks to classify network traffic as BENIGN or DDoS (Distributed Denial of Service)** based on network flow characteristics.

The primary goal is to explore whether neural networks can accurately identify malicious network traffic and contribute to reducing Mean Time to Detect (MTTD) cybersecurity incidents.

**Intended users:**
- Security Operations Center (SOC) analysts
- Network security administrators
- Cybersecurity incident response teams
- Organizations monitoring network infrastructure

## 2. Dataset

This project uses a network intrusion detection dataset containing benign network traffic and simulated DDoS attack traffic.

**Dataset:** [Access the Network Traffic Dataset (Google Sheets)](https://docs.google.com/spreadsheets/d/1kcK00q1Zr9xNr4wi9lwcELVwYh-A3j5vKOboRGGwPpQ/edit)

**Dataset characteristics:**
- Total cleaned records: 220,639
- Classification type: Binary classification
- Benign traffic label: `BENIGN`
- Attack traffic label: `DDoS`

**Selected network features:**
- Flow Duration
- Total Forward Packets
- Total Backward Packets
- Flow Bytes/s
- Flow Packets/s
- Packet Length Mean

The dataset is cleaned by removing duplicates, handling missing values, converting numerical features, and removing infinite values.

## 3. How to Run the Notebook

The notebook is designed to run in **Google Colab**.

1. Download or clone this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload `Project_1.ipynb` to Google Colab.
4. Ensure the Google Sheets dataset is accessible.
5. Select a runtime (CPU or GPU).
6. Execute the notebook cells sequentially using **Runtime → Run all**.
7. Wait for the preprocessing, model training, and evaluation stages to finish.

**Required Python libraries:**
- pandas
- numpy
- tensorflow
- scikit-learn
- matplotlib
- seaborn

The notebook loads the dataset directly from Google Sheets, so downloading the CSV separately is not required.

## 4. Neural Network Architectures

Two Multi-Layer Perceptron (MLP) architectures are implemented and compared.

**Original Neural Network**
- Input: 6 network traffic features
- Dense layer: 32 neurons (ReLU)
- Dropout: 20%
- Dense layer: 16 neurons (ReLU)
- Output: 1 neuron (Sigmoid)

**Improved Neural Network**
- Input: 6 network traffic features
- Dense layer: 64 neurons (ReLU)
- Batch Normalization
- Dropout: 30%
- Dense layer: 32 neurons (ReLU)
- Batch Normalization
- Dropout: 20%
- Output: 1 neuron (Sigmoid)

Both models use:
- Adam optimizer
- Binary Cross-Entropy loss
- 10 training epochs
- Batch size of 64
- Stratified training, validation, and testing splits
- StandardScaler for feature normalization

## 5. Experimental Results

The models are evaluated using Accuracy, Precision, Recall, and F1-Score on the test dataset.

| Evaluation Metric | Original Model | Improved Model |
|:---|:---:|:---:|
| Accuracy | 99.65% | **99.71%** |
| Precision | 99.63% | **99.73%** |
| Recall | 99.77% | 99.77% |
| F1-Score | 99.70% | **99.75%** |

### Results Analysis

The improved neural network achieved slightly better performance across most evaluation metrics.

In particular:
- Accuracy increased from 99.65% to 99.71%.
- Precision increased from 99.63% to 99.73%.
- Recall remained at 99.77%.
- F1-Score increased from 99.70% to 99.75%.

These results suggest that adding Batch Normalization and adjusting the network architecture can improve DDoS traffic classification performance.

## 6. Limitations and Future Improvements

Although the models achieved high classification performance, there are several limitations.

**Dataset limitations:**
- The dataset contains a temporal ordering bias, with benign traffic appearing before DDoS traffic.
- Stratified splitting distributes both classes across training, validation, and testing sets, but does not preserve a strictly chronological evaluation.

**Early detection limitations:**
- The current models classify completed network flow records.
- Actual detection time during an ongoing network attack was not directly measured.
- Therefore, high classification accuracy does not necessarily demonstrate faster MTTD.

**Future improvements:**
- Implement Recurrent Neural Networks (RNNs) or Long Short-Term Memory (LSTM) networks.
- Evaluate detection using real-time network traffic streams.
- Measure actual detection latency and MTTD.
- Test the models using additional network intrusion datasets.

## 7. Conclusion

This project demonstrates that neural networks can effectively distinguish benign network traffic from DDoS attacks using structured network flow characteristics.

The improved model achieved **99.71% test accuracy and a 99.75% F1-Score**, demonstrating strong classification performance.

Further research involving sequential neural networks and real-time traffic monitoring is needed to establish whether these models can reduce actual cybersecurity incident detection times.
