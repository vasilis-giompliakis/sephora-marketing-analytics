# Sephora Marketing Analytics
Κοινός καθαρισμός δεδομένων για την ανάλυση προϊόντων Skincare και κριτικών.

## Έτοιμα δεδομένα ομάδας
Επιλέξτε **Code → Download ZIP** και αποσυμπιέστε το αρχείο. Ανοίξτε δικό σας notebook δίπλα στο README. Δεν χρειάζεται να τρέξετε τον καθαρισμό. Ο φάκελος reviews.parquet έχει πέντε τμήματα που διαβάζονται μαζί. Εγκαταστήστε pandas και pyarrow με `%pip install pandas pyarrow` αν λείπουν. [Πηγή και άδεια](DATA.md).

```python
import pandas as pd
products = pd.read_parquet("data/skincare_products.parquet")
reviews = pd.read_parquet("data/reviews.parquet")
assert len(products) == 2420 and len(reviews) == 1094187
```

## Αναπαραγωγή καθαρισμού από το Kaggle
1. Εγκαταστήστε τις βιβλιοθήκες με `python -m pip install -r requirements.txt`.
2. Κατεβάστε το [dataset από το Kaggle](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews) ως `sephora.zip` δίπλα στο notebook.
3. Εκτελέστε το `01_Sephora_Skincare.ipynb` στο JupyterLab με Run All.

Στον φάκελο `clean/` θα βρείτε τα `skincare_products.parquet` και `reviews.parquet`. Συνδέονται με το `product_id`.

