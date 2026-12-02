# A3 - Dry Bean Dataset

Source: UCI ML Repository, id 602 - https://archive.ics.uci.edu/dataset/602/dry+bean+dataset

Download inside the notebook with:

```python
# pip install ucimlrepo
from ucimlrepo import fetch_ucirepo
beans = fetch_ucirepo(id=602)
X = beans.data.features
y = beans.data.targets
```

13,611 samples, 16 numeric shape features, 7 classes.
