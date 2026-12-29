# Data Science — مجموعات بيانات وموارد تطبيقية

### العربية

مستودع يضم مجموعات بيانات تدريبية بصيغ متعددة (`CSV`، `XLSX`، `TXT`، `ZIP`) لاستخدامها في ممارسة تحليل البيانات وتنظيفها واستكشافها باستخدام **Python** و**Pandas** و**NumPy**.

### English

A curated repository of practice datasets in multiple formats (`CSV`, `XLSX`, `TXT`, `ZIP`) for practicing data exploration, cleaning, and analysis with **Python**, **Pandas**, and **NumPy**.

---

## Repository Contents | محتويات المستودع

```text
Data-Science/
├── README.md
├── .gitignore
└── DataSet/
    ├── pokemon_data.csv    # Tabular Pokemon dataset (CSV)
    ├── pokemon_data.xlsx   # Pokemon dataset (Excel workbook)
    ├── pokemon_data.txt    # Tab-delimited Pokemon dataset (TXT)
    ├── pokemon.zip         # Compressed Pokemon archive
    └── archive.zip         # Additional practice dataset archive
```

---

## Quick Start with Pandas | تجربة سريعة باستخدام Pandas

```python
import pandas as pd

# Load CSV
df_csv = pd.read_csv("DataSet/pokemon_data.csv")
print(df_csv.head())

# Load Excel (requires openpyxl)
df_xlsx = pd.read_excel("DataSet/pokemon_data.xlsx")

# Load Tab-Delimited Text
df_txt = pd.read_csv("DataSet/pokemon_data.txt", delimiter="\t")
```
