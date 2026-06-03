# 📊 E-commerce Sales Analytics | Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Advanced-blue?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-Superstore-green?style=for-the-badge)

---

## 📌 Project Overview

This Power BI project demonstrates end-to-end analytics on the **Sample Superstore** dataset (2014–2017), covering sales performance, product profitability, and customer segmentation using advanced DAX measures and an interactive multi-page dashboard.

---

## 📸 Dashboard Preview

![Executive Overview](https://github.com/olenapanchuk24/powerbi-ecommerce-sales-analytics/blob/main/executive_overview.png?raw=true)

![Product Analysis](https://github.com/olenapanchuk24/powerbi-ecommerce-sales-analytics/blob/main/product_analysis.png?raw=true)

![Customer Segments](https://github.com/olenapanchuk24/powerbi-ecommerce-sales-analytics/blob/main/customer_segments.png?raw=true)

---

## 🗂️ Dashboard Structure

### Page 1 — Executive Overview
High-level KPIs with YoY dynamics and quarterly sparklines:
- **Total Sales**, **Total Profit**, **Total Orders**, **Profit Margin %**
- Sales Mix by Customer Segment (Donut Chart)
- Regional Sales Performance (Bar Chart)
- Monthly Sales Trend: Actual vs YTD (Line Chart)

### Page 2 — Product Analysis
- Sales & Profit by Category with drill-down to Sub-Category (Matrix)
- Top 10 Sub-Categories by Revenue (Bar Chart)
- Profitability vs Discount by Category (Scatter Chart)

### Page 3 — Customer Segments
- Total Customers, Avg Order Value, Avg Ship Days, Loss-Making Orders
- Customer RFM Analysis (Table: Customer Sales, Orders, Recency Days)
- Top 10 Customers by Revenue (Bar Chart)

---

## 🧮 DAX Highlights

| Category | Measures |
|---|---|
| Base | Total Sales, Total Profit, Profit Margin %, Avg Order Value |
| Time Intelligence | Sales YTD, Sales LY, Sales YoY %, Sales MoM %, Rolling 3M Sales |
| Advanced | Sales % of Total, Loss Orders, Avg Ship Days |
| RFM | Customer Sales, Customer Orders, Recency Days (calculated columns) |

---

## 🛠️ Data Model

Star Schema with 4 tables:
- **Orders** — fact table (sales transactions)
- **Customers** — dimension (segment, region, geography)
- **Products** — dimension (category, sub-category)
- **Calendar** — date dimension created via `CALENDARAUTO()` DAX function

**Data preparation notes:**
- `Order Date` and `Ship Date` were stored in US format (MM/DD/YYYY). Converted using *Change Type → Using Locale → English (United States)* to ensure correct parsing
- `Postal Code` kept as Text type to preserve leading zeros
- `Ship Days` calculated in Power Query as `Duration.Days([Ship Date] - [Order Date])`
- Flat CSV normalized into Star Schema via Power Query query duplication

---

## 📈 Key Insights (2016)

- **Technology** is the most profitable category (Profit Margin ~18%) with the lowest average discount (13%)
- **Furniture** shows near-zero profitability (3%) despite high discount rates (17%) — discount strategy requires revision
- **Consumer segment** accounts for ~51% of total revenue
- **West region** leads in sales volume; **South** underperforms across all metrics
- Customers with higher order frequency (RFM) tend to generate 3–5x more revenue than one-time buyers

---

## 📁 Repository Structure

```
├── data/
│   └── superstore.csv
├── screenshots/
│   ├── executive_overview.png
│   ├── product_analysis.png
│   └── customer_segments.png
├── e-commerce sales analytica.pbix
└── README.md
```

---

## 🚀 How to Use

1. Download the `.pbix` file
2. Open in Power BI Desktop (May 2023 or later recommended)
3. Dataset is embedded — no additional setup required
4. Use Year / Quarter / Segment slicers to filter all pages simultaneously

---

---

## 📌 Опис проєкту

Цей проєкт у Power BI демонструє наскрізну аналітику на основі датасету **Sample Superstore** (2014–2017): аналіз продажів, прибутковості продуктів та сегментації клієнтів з використанням просунутих DAX-мір та інтерактивного багатосторінкового дашборду.

---

## 📸 Попередній перегляд

![Executive Overview](https://github.com/olenapanchuk24/powerbi-ecommerce-sales-analytics/blob/main/executive_overview.png?raw=true)

![Product Analysis](https://github.com/olenapanchuk24/powerbi-ecommerce-sales-analytics/blob/main/product_analysis.png?raw=true)

![Customer Segments](https://github.com/olenapanchuk24/powerbi-ecommerce-sales-analytics/blob/main/customer_segments.png?raw=true)

---

## 🗂️ Структура дашборду

### Сторінка 1 — Executive Overview
Ключові KPI з динамікою YoY та поквартальними sparkline-графіками:
- **Total Sales**, **Total Profit**, **Total Orders**, **Profit Margin %**
- Розподіл продажів за сегментами клієнтів (кільцева діаграма)
- Продажі за регіонами (гістограма)
- Щомісячний тренд продажів: факт vs YTD (лінійний графік)

### Сторінка 2 — Product Analysis
- Продажі та прибуток за категоріями з drill-down до субкатегорій (матриця)
- Топ-10 субкатегорій за виручкою (гістограма)
- Прибутковість vs знижка за категоріями (точкова діаграма)

### Сторінка 3 — Customer Segments
- Total Customers, Avg Order Value, Avg Ship Days, Loss-Making Orders
- RFM-аналіз клієнтів (таблиця: продажі, кількість замовлень, Recency)
- Топ-10 клієнтів за виручкою (гістограма)

---

## 🧮 Ключові DAX-міри

| Категорія | Міри |
|---|---|
| Базові | Total Sales, Total Profit, Profit Margin %, Avg Order Value |
| Time Intelligence | Sales YTD, Sales LY, Sales YoY %, Sales MoM %, Rolling 3M Sales |
| Просунуті | Sales % of Total, Loss Orders, Avg Ship Days |
| RFM | Customer Sales, Customer Orders, Recency Days (обчислювані стовпці) |

---

## 🛠️ Модель даних

Star Schema з 4 таблицями:
- **Orders** — таблиця фактів
- **Customers** — вимір (сегмент, регіон, географія)
- **Products** — вимір (категорія, субкатегорія)
- **Calendar** — таблиця дат, створена через `CALENDARAUTO()` у DAX

**Нотатки щодо підготовки даних:**
- `Order Date` та `Ship Date` зберігались у форматі US (MM/DD/YYYY). Конвертовано через *Change Type → Using Locale → English (United States)*
- `Postal Code` збережено як Text для коректного відображення ведучих нулів
- `Ship Days` розраховано в Power Query: `Duration.Days([Ship Date] - [Order Date])`
- Плоский CSV нормалізовано у Star Schema через дублювання запитів у Power Query

---

## 📈 Ключові висновки (2016)

- **Technology** — найприбутковіша категорія (маржа ~18%) з найнижчою середньою знижкою (13%)
- **Furniture** — маржа майже нульова (3%) при високих знижках (17%) — стратегія знижок потребує перегляду
- **Consumer сегмент** формує ~51% загальної виручки
- **Регіон West** лідирує за обсягом продажів; **South** відстає за всіма метриками
- Клієнти з високою частотою замовлень (RFM) генерують у 3–5 разів більше виручки порівняно з разовими покупцями

---

## 🚀 Як використати

1. Завантажте файл `.pbix`
2. Відкрийте у Power BI Desktop (рекомендовано травень 2023 або новіше)
3. Датасет вбудований — додаткове налаштування не потрібне
4. Використовуйте слайсери Year / Quarter / Segment для фільтрації всіх сторінок одночасно

---

*Created by Olena | Data Analyst | Power BI Portfolio Project*
