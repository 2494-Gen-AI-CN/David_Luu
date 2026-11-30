# Early Detection of Network Intrusions Using Neural Networks

## Project overview

This project investigates whether a neural network can classify network traffic as **BENIGN** or **DDoS** using network-flow characteristics. The motivation is that identifying malicious traffic sooner can help security operations and incident-response teams investigate and respond to attacks more quickly.

The research question is:

> Can a neural network identify a cyber attack using only the first few observations of network activity, reducing the time required to detect an attack?

The notebook evaluates binary classification performance. It does **not** directly measure elapsed detection time or Mean Time To Detect (MTTD), so its results should be interpreted as classification results rather than proof of a reduction in MTTD.

## Dataset

The notebook loads its data from a Google Sheets CSV export:

- [Open the dataset (Google Sheets)](https://docs.google.com/spreadsheets/d/1kcK00q1Zr9xNr4wi9lwcELVwYh-A3j5vKOboRGGwPpQ/edit)
- [CSV export used by the notebook](https://docs.google.com/spreadsheets/d/1kcK00q1Zr9xNr4wi9lwcELVwYh-A3j5vKOboRGGwPpQ/export?format=csv)

The notebook reads up to the first **20,000 records** and selects the following columns:

- `Timestamp`
- `Flow Duration`
- `Total Fwd Packets`
- `Total Backward Packets`
- `Flow Bytes/s`
- `Flow Packets/s`
- `Packet Length Mean`
- `Label`

The target label is reduced to two classes: `BENIGN` and `DDoS`. After duplicate removal and filtering invalid or missing values, the notebook reports **18,989 rows** in the cleaned dataset. The train, validation, and test sets contain 13,291, 2,849, and 2,849 rows respectively.

## Models and methodology

Two feed-forward neural-network classifiers are trained and compared.

### Original model

- Dense layer: 32 units, ReLU
- Dropout: 0.2
- Dense layer: 16 units, ReLU
- Output: 1 unit, sigmoid

### Improved model

- Dense layer: 64 units, ReLU
- Batch normalization
- Dropout: 0.3
- Dense layer: 32 units, ReLU
- Batch normalization
- Dropout: 0.2
- Output: 1 unit, sigmoid

Both models use the Adam optimizer, binary cross-entropy loss, 10 training epochs, a batch size of 64, and class weights to help address class imbalance. The notebook uses a stratified train/validation/test split and fits `StandardScaler` on the training data before transforming the validation and test data.

## Results

The following values are the test-set metrics printed by the executed notebook. Precision, recall, and F1-score are reported for the positive class (`DDoS`).

| Test metric | Original model | Improved model |
|---|---:|---:|
| Accuracy | 98.95% | 99.47% |
| Precision | 100.00% | 98.11% |
| Recall | 82.14% | 92.86% |
| F1-score | 90.20% | 95.41% |

The improved model achieved higher test accuracy, recall, and F1-score. Its recall increased from 82.14% to 92.86%, meaning it identified a larger proportion of the DDoS examples in the test set. Its precision was slightly lower than the original model's.

These metrics describe classification performance on the notebook's held-out test set. They do not establish how many seconds or minutes earlier an attack would be detected in a live network.

## How to run the notebook

The notebook is designed for **Google Colab**.

1. Open `Project_1.ipynb` in [Google Colab](https://colab.research.google.com/) or run it in a Jupyter environment configured with the required packages.
2. Ensure the Google Sheets dataset is accessible and that the runtime has internet access to download its CSV export.
3. Run the notebook cells from top to bottom. The notebook imports the dataset, cleans and preprocesses the data, creates stratified splits, trains both models, and evaluates their test-set performance.
4. The notebook includes a Google Drive mount step for Colab. If prompted, authorize access; the dataset itself is read from the Google Sheets CSV link.
5. The improved model is saved at the end as `improved_network_intrusion_model.keras`. Download or copy this file into the project folder if it is being submitted with the project.

### Main Python dependencies

The notebook uses:

- Python 3
- pandas
- NumPy
- scikit-learn
- TensorFlow / Keras
- Matplotlib
- Seaborn

If running locally, install the packages with:

```bash
pip install pandas numpy scikit-learn tensorflow matplotlib seaborn
```

## Project files

The hand-in folder is expected to contain:

```text
projects/P1/
├── Project_1.ipynb
├── README.md
└── improved_network_intrusion_model.keras
```

Include the `.keras` file if its size meets the course hand-in requirement.

## Limitations and future work

- The experiment uses a selected subset of up to 20,000 records and only the `BENIGN` and `DDoS` labels.
- The evaluation is based on a static train/validation/test split; it is not a live network deployment.
- MTTD is discussed as motivation, but actual detection latency is not measured. A future experiment could preserve event timestamps, simulate streaming observations, define an alert threshold, and measure elapsed time from attack onset to the first correct alert.
- The results should be validated on additional data and traffic conditions before considering operational use.
