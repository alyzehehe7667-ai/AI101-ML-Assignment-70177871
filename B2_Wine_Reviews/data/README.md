# Data: Wine Reviews (WineEnthusiast)
Original source (Kaggle): https://www.kaggle.com/datasets/zynicide/wine-reviews  (file winemag-data-130k-v2.csv)

Version used in this work (no Kaggle needed): Hugging Face mirror `GroNLP/ik-nlp-22_winemag`,
https://huggingface.co/datasets/GroNLP/ik-nlp-22_winemag
It is a SUBSET of the original: 80,458 reviews, columns country, description, points, price, province, variety.
The notebook downloads it automatically:
```python
from datasets import load_dataset
ds = load_dataset("GroNLP/ik-nlp-22_winemag")
```
If you have winemag-data-130k-v2.csv, upload it next to the notebook and it is used instead.
Do not commit the data to GitHub.
