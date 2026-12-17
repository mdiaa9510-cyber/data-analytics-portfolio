# Olist E-Commerce Analytics

A Tableau story and dashboard on Olist's public Brazilian e-commerce data, covering sales, customers, delivery performance and review scores.

![Key business findings](screenshots/01-key-business-findings.png)

[Open the story on Tableau Public](https://public.tableau.com/app/profile/mohamed.diaa7252/viz/BrazilianE-Commerce_17861250884100/Story1)

## Dataset

Olist's public Brazilian e-commerce data: nine related tables (100K+ rows) covering orders, order items, customers, payments, reviews, products, sellers and geography. The source files are not committed to this repository.

## Data cleaning

The nine tables were cleaned and validated in Excel Power Query, then loaded into Tableau and modeled there for the story.

## The story

The workbook has 14 worksheets and a four-point story. The story walks through:

1. **Key business findings** - one page with the headline numbers and what to do about them.
2. **Sales & Customer Insights TOP 7** - the top 7 product categories, payment installments, new versus returning customers, and a shopping-patterns heatmap of day of week by order hour.
3. **Operations & Satisfaction** - delivery time by state on a map, review score by delivery status, the review score distribution, top sellers by revenue, and on-time versus late order counts.

![Sales and customer insights](screenshots/02-sales-and-customers.png)

![Operations and satisfaction](screenshots/03-operations-and-satisfaction.png)

## What the data says

- **$13.59M in total sales.** Health & Beauty is the strongest category at $1.26M, and the top 7 categories run Health & Beauty (18.6%), Watches & Gifts (17.8%), Bed Bath Table (15.3%), Sports & Leisure (14.6%), Computers & Accessories (13.5%), Furniture Decor (10.8%) and Cool Stuff (9.4%).
- **96.92% of customers are new and 3.08% are returning**, so repeat purchase is the biggest opportunity in the data.
- **Late delivery is expensive for satisfaction.** 91.9% of the 7,826 orders with a delivery date arrived on time and 8.1% were late, and late orders pull the average review score from 4.30 down to 2.56.
- **Reviews average 4.09**, with 77% of them at 4 or 5 stars.
- **Geography matters.** Delivery runs to 29 days in Roraima against a 12.5-day average.

The same project also had a Python side: weight is the strongest predictor of freight cost (r = 0.61), 7.48% of prices are outliers, and a three-month forecast put sales at a steady $913K to $931K.

## Tools

- Tableau: worksheets, calculated fields, parameters (Top N), dashboard and story
- Excel Power Query: cleaning and validation of the nine tables
- Python: the freight and forecasting analysis above

## Repository structure

```
├── screenshots/
│   ├── 01-key-business-findings.png
│   ├── 02-sales-and-customers.png
│   └── 03-operations-and-satisfaction.png
└── README.md
```

## How to view it

Open the [story on Tableau Public](https://public.tableau.com/app/profile/mohamed.diaa7252/viz/BrazilianE-Commerce_17861250884100/Story1). The published workbook allows downloading the image, the vector image and the data from its Download button.

The packaged workbook is not in this repository because it is 43 MB, over GitHub's file size limit for a normal commit. It downloads from the same Tableau Public page.
