# Sephora Marketing Analytics
Κοινός καθαρισμός δεδομένων για την ανάλυση προϊόντων Skincare και κριτικών.

1. Εγκαταστήστε τις βιβλιοθήκες με `python -m pip install -r requirements.txt`.
2. Κατεβάστε το [dataset από το Kaggle](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews) ως `sephora.zip` δίπλα στο notebook.
3. Εκτελέστε το `01_Sephora_Skincare.ipynb` στο JupyterLab με Run All.

Στον φάκελο `clean/` θα βρείτε τα `skincare_products.parquet` και `reviews.parquet`. Συνδέονται με το `product_id`.

## Έτοιμα δεδομένα ομάδας
Αποσυμπιέστε το Skincare_clean.zip στον φάκελο του notebook σας. Χρειάζεστε pandas και pyarrow. [Πηγή, άδεια και αλλαγές](DATA.md).

```python
import pandas as pd
products = pd.read_parquet("clean/skincare_products.parquet")
reviews = pd.read_parquet("clean/reviews.parquet")
assert len(products) == 2420 and len(reviews) == 1094187
```
