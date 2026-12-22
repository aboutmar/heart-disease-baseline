# Local data fallback

No data file is shipped with this repository. If `heart_cleveland.csv` is
absent, a successful download creates it here; commit it if you want offline runs to work from a clone.

For a machine without network access, copy one of these into this folder:

- `heart_cleveland.csv`: header row
  `age,sex,cp,trestbps,chol,fbs,restecg,thalach,exang,oldpeak,slope,ca,thal,num`
- `processed.cleveland.data`: the original headerless UCI file

Keep the original UCI row order and codes. Re-encoded copies (for example some
Kaggle `heart.csv` files) are not equivalent.

Source: Janosi, Steinbrunn, Pfisterer, Detrano. *Heart Disease*. UCI Machine
Learning Repository. https://doi.org/10.24432/C52P4X (CC BY 4.0).
