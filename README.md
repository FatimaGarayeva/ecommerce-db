# Elektron ticarət verilənlər bazası

Python, Pandas, NumPy və PostgreSQL ilə sərbəst iş. Praktikum: Python ilə data mühəndisliyi. Azərbaycan Texniki Universiteti, Kompüter elmləri, qrup M666a3.

Məlumatlar sintetikdir (Python ilə təsadüfi yaradılıb) və real şəxslərə aid deyil. Nəticələr real bazarı əks etdirmir.

## Layihənin tərkibi

Bütün layihə `ecommerce-db.zip` faylındadır. Açıldıqda aşağıdakı struktur alınır:

```
ecommerce-db/
├── README.md
├── requirements.txt
├── data/              # təmiz CSV-lər; data/raw/ xam (defektli) CSV-lər
├── sql/
│   ├── 01_schema.sql  # cədvəllər, Primary Key, Foreign Key
│   └── 02_analysis.sql# JOIN, GROUP BY, HAVING, CTE, Subquery
├── src/
│   ├── generate_data.py  # xam dataset yaradır
│   ├── clean_data.py     # təmizləmə və ilkin emal
│   ├── analysis.py       # Pandas + NumPy statistikası
│   ├── db.py             # PostgreSQL qoşulması
│   ├── load_data.py      # cədvəlləri yaradır, məlumatı yükləyir
│   ├── report.py         # satış hesabatı
│   └── charts.py         # qrafiklər
└── results/              # hesabatlar və charts/ qovluğu
```

## Verilənlər bazasının strukturu

```mermaid
erDiagram
    customers ||--o{ orders : "sifariş verir"
    orders ||--|{ order_items : "ibarətdir"
    products ||--o{ order_items : "daxildir"
    orders ||--|| payments : "ödənilir"
```

| Cədvəl | Sətir | Sütunlar | Açarlar |
|---|---|---|---|
| customers | 1 000 | customer_id, full_name, email, city, registered_at | PK customer_id |
| products | 200 | product_id, product_name, category, price | PK product_id |
| orders | 5 000 | order_id, customer_id, order_date, status | PK order_id; FK customer_id |
| order_items | 12 667 | order_id, product_id, quantity, unit_price | PK (order_id, product_id); FK order_id, product_id |
| payments | 5 000 | payment_id, order_id, method, amount, payment_status | PK payment_id; FK order_id (UNIQUE) |

## İşə salma

```bash
pip install -r requirements.txt
createdb ecommerce
export PGPASSWORD=parolunuz        # Windows PowerShell: $env:PGPASSWORD="parolunuz"
python src/generate_data.py        # xam dataset (data/raw)
python src/clean_data.py           # təmizləmə (data/, results/cleaning_report.txt)
python src/analysis.py             # Pandas + NumPy
python src/load_data.py            # cədvəllər və yükləmə (mövcud cədvəlləri silib yenidən yaradır)
python src/report.py               # results/sales_report.md
python src/charts.py               # results/charts/
```

## Məlumatın təmizlənməsi

Xam məlumata təkrar sətirlər, fərqli yazılışlar və iki tarix formatı bilərəkdən əlavə edilib. `clean_data.py` 583 təkrar sətri silir, mətn sahələrini standartlaşdırır, 202 tarixi YYYY-MM-DD formatına çevirir və bütövlük yoxlamaları aparır. Nəticə: 24 450 sətirdən 23 867 təmiz sətir. Ətraflı: `results/cleaning_report.txt`.

## Nəticələr

Analitik sorğular (JOIN, GROUP BY, HAVING, CTE, Subquery): `sql/02_analysis.sql`. Ümumi gəlir 5 701 154,04 AZN, orta çek 1 332,05 AZN, median 896,21 AZN. Gəlir Elektronika kateqoriyasında (60,5%) və Bakıda cəmlənib.

Qrafiklər: `results/charts/` (aylıq gəlir, kateqoriyalar, şəhərlər, sifariş məbləğinin paylanması).
