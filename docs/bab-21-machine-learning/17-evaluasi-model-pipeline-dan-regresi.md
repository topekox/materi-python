# Evaluasi Model, Pipeline, dan Regresi

## Melihat Lebih dari Accuracy

Confusion matrix menunjukkan kelas mana yang sering tertukar.

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import confusion_matrix, classification_report

X, y = load_iris(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y)

model = KNeighborsClassifier(n_neighbors=5).fit(X_train, y_train)
prediksi = model.predict(X_test)
print(confusion_matrix(y_test, prediksi))
print(classification_report(y_test, prediksi))
```

Output:

```text
[[10  0  0]
 [ 0 10  0]
 [ 0  0 10]]
              precision    recall  f1-score   support

           0       1.00      1.00      1.00        10
           1       1.00      1.00      1.00        10
           2       1.00      1.00      1.00        10

    accuracy                           1.00        30
   macro avg       1.00      1.00      1.00        30
weighted avg       1.00      1.00      1.00        30
```

## Pipeline dan Scaling

KNN menghitung jarak, sehingga skala fitur berpengaruh. Pipeline memastikan scaler hanya belajar dari data training.

```mermaid
flowchart LR
    a["Data"] --> b["StandardScaler"] --> c["KNN"] --> d["Prediksi"]
```

```python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

pipa = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5))
skor = cross_val_score(pipa, X, y, cv=5)
print(skor.round(3))
print(round(skor.mean(), 3))
```

Output:

```text
[0.967 0.967 0.933 0.933 1.   ]
0.96
```

**Cross-validation** menguji model pada beberapa pembagian data, sehingga hasilnya tidak bergantung pada satu kali pembagian.

## Sekilas Regresi

Klasifikasi memprediksi kategori, sedangkan regresi memprediksi angka.

```python
from sklearn.linear_model import LinearRegression

jam = [[1], [2], [3], [4]]
nilai = [52, 61, 70, 79]
reg = LinearRegression().fit(jam, nilai)
print(round(float(reg.predict([[5]])[0]), 1))
```

Output:

```text
88.0
```
