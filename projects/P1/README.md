# Early Detection of Network Intrusions Using Neural Networks (DoS/DDoS)

## The problem

Intrusion detection systems can take several observations of network activity before they flag an attack, which gives attackers more time. This project asks whether a neural network can classify a network flow as `BENIGN` or `DDoS` from basic flow statistics alone, which would shorten the Mean Time To Detect (MTTD). The intended users are SOC analysts, network administrators and incident response teams.

## Dataset

- Source: a Google Sheets export of a network-flow benchmark with benign traffic and DoS/DDoS attacks: <https://docs.google.com/spreadsheets/d/1kcK00q1Zr9xNr4wi9lwcELVwYh-A3j5vKOboRGGwPpQ>
- Only the first 20,000 rows are used. After dropping 1,000 duplicates and 11 rows with NaN/infinite values, 18,989 rows remain: 17,872 `BENIGN` and 1,117 `DDoS` (about 5.9% attacks).
- Features (6): Flow Duration, Total Fwd Packets, Total Backward Packets, Flow Bytes/s, Flow Packets/s, Packet Length Mean.
- Split: stratified 70/15/15 (train 13,291 / val 2,849 / test 2,849), `random_state=42`, features standardised with a scaler fit on the training set only, balanced class weights to handle the imbalance.

## Models

| | Original | Improved |
|---|---|---|
| Architecture | Dense 32 → Dropout 0.2 → Dense 16 → Dense 1 (sigmoid) | Dense 64 → BatchNorm → Dropout 0.3 → Dense 32 → BatchNorm → Dropout 0.2 → Dense 1 (sigmoid) |
| Loss / optimizer | Binary cross-entropy / Adam | Binary cross-entropy / Adam |
| Training | 10 epochs, batch size 64, class weights | 10 epochs, batch size 64, class weights |

## How to run

1. Open `Project_1.ipynb` in Google Colab (it uses `google.colab` to mount Drive, though the data is read straight from the Sheet link above).
2. Make sure the Google Sheet is viewable by link, then choose **Runtime → Run all**.
3. Dependencies: pandas, numpy, scikit-learn, tensorflow/keras, matplotlib, seaborn (all preinstalled on Colab).

## Results

| Model | Val accuracy (final epoch) | Test accuracy | Test precision | Test recall | Test F1 |
|---|---|---|---|---|---|
| Original | 0.9856 | 0.9874 | 1.0000 | 0.7857 | 0.8800 |
| Improved | 0.9810 | *add from the evaluation cell* | | | |

Original model, test confusion matrix: TN 2681, FP 0, FN 36, TP 132.

## Limitations

- **Temporal bias:** in the logged window all benign traffic comes first and the attack comes later, so a chronological split leaves zero attacks in training. The notebook therefore uses a stratified random split, which lets "future" traffic inform predictions about "past" traffic and is optimistic compared with real streaming deployment.
- **Missed attacks:** the original model produced no false alarms but missed about 21% of DDoS flows (recall 0.786).
- **Subset only:** 20,000 rows is a short slice of traffic.
- **"Early" detection is not directly measured:** the models classify one flow at a time and the notebook does not measure detection time or MTTD.

## Next steps

Sequence models (RNN/LSTM) over sliding windows of flows, and a time-based evaluation that measures how many observations are needed before an attack is flagged.
