# Protocolo reproducible de correlación, reducción dimensional y evaluación CV

## Plantilla de evaluación rigurosa (test 20 % + 5-Fold estratificado)

```python
from sklearn.model_selection import StratifiedKFold, cross_validate, train_test_split

X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.20, stratify=y, random_state=42)
cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
res = cross_validate(pipeline, X_tr, y_tr, cv=cv, scoring=["f1", "roc_auc"])
print("F1 CV:", res["test_f1"].mean(), "+/-", res["test_f1"].std())
```

[&larr; Volver a Manuales prácticos](index.md)
