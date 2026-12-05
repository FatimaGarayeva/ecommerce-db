# Elektron ticarət verilənlər bazası

Python, Pandas, NumPy və PostgreSQL ilə hazırlanmış sərbəst iş.
Praktikum: Python ilə data mühəndisliyi. Azərbaycan Texniki Universiteti, Kompüter elmləri, qrup M666a3.

Məlumatlar sintetikdir (Python ilə təsadüfi yaradılıb) və real şəxslərə aid deyil.

## Layihənin tərkibi

Bütün layihə `ecommerce-db.zip` faylındadır. Açıldıqda aşağıdakı struktur alınır:

```
ecommerce-db/
├── data/          # CSV datasetlər
├── sql/
│   ├── 01_schema.sql      # cədvəllər, Primary Key və Foreign Key
│   └── 02_analysis.sql    # JOIN, GROUP BY, HAVING, CTE, Subquery
├── src/
│   ├── generate_data.py   # dataset yaradır
│   ├── analysis.py        # Pandas və NumPy
│   ├── db.py              # PostgreSQL qoşulması
│   ├── load_data.py       # cədvəlləri yaradır və məlumatı yükləyir
│   └── report.py          # satış hesabatı
└── results/
    └── sales_report.md    # yaranmış satış hesabatı
```

## Verilənlər bazasının strukturu

```mermaid
erDiagram
    customers ||--o{ orders : "sifariş verir"
    orders ||--|{ order_items : "ibarətdir"
    products ||--o{ order_items : "daxildir"
    orders ||--|| payments : "ödənilir"
```

| Cədvəl | Sətir sayı | Sütunlar | Açarlar |
|---|---|---|---|
| customers | 1 000 | customer_id, full_name, email, city, registered_at | PK customer_id |
| products | 200 | product_id, product_name, category, price | PK product_id |
| orders | 5 000 | order_id, customer_id, order_date, status | PK order_id; FK customer_id → customers |
| order_items | 12 667 | order_id, product_id, quantity, unit_price | PK (order_id, product_id); FK order_id → orders, FK product_id → products |
| payments | 5 000 | payment_id, order_id, method, amount, payment_status | PK payment_id; FK order_id → orders (UNIQUE) |

Cəmi 23 867 qeyd var. Məhdudiyyətlər: `NOT NULL`, `UNIQUE` (email), `CHECK` (qiymət və miqdar 0-dan böyükdür, status yalnız `completed`, `cancelled`, `pending`).

## İşə salma

```bash
pip install pandas numpy psycopg2-binary
createdb ecommerce
export PGPASSWORD=parolunuz
python src/generate_data.py   # 1. dataset
python src/analysis.py        # 2-3. Pandas və NumPy
python src/load_data.py       # 4. cədvəllər və yükləmə
python src/report.py          # 7. results/sales_report.md
```

Layihə Google Colab-da PostgreSQL ilə sınaqdan keçirilib.

## SQL təhlili (`sql/02_analysis.sql`)

1. **JOIN və GROUP BY:** kateqoriyalar üzrə gəlir.
2. **GROUP BY və HAVING:** gəliri 500 000 AZN-dən çox olan şəhərlər.
3. **CTE:** aylıq gəlir və əvvəlki aya görə dəyişmə (`LAG`).
4. **CTE və Subquery:** orta müştəri xərcindən çox xərcləyən ilk 10 müştəri.

## Əsas nəticələr

- Ödənilmiş 4 280 sifarişin ümumi gəliri 5 701 154,04 AZN, orta çek 1 332,05 AZN, median 896,21 AZN.
- Ən çox gəlir gətirən kateqoriya elektronikadır (3 450 876 AZN).
- Ən çox satış Bakı üzrədir (2 986 066 AZN).

Nəticələr sintetik məlumatlara əsaslanır və real bazarı əks etdirmir.
