# Poshmark Marketplace Database

A MySQL database modeled on [Poshmark](https://poshmark.com), an online marketplace for new and secondhand clothing. It tracks every step of a sale, from listing to like, offer, order, shipment and review. On top of the database, SQL queries answer real business questions, and a small web interface shows it working.

**Author:**

Angela Garcia-Carvajal

**Course project:**

Database Systems, Lawrence University, Fall 2026
**Tools:** MySQL, MySQL Workbench, SQL, draw.io, HTML/CSS/JavaScript, Node.js

---

## The problem

Poshmark sees activity one closet or one order at a time. Connecting all of that activity in one database shows patterns: which items sell, how fast, at what price, and who comes back. Poshmark could use those answers to price better, promote popular categories and reward loyal buyers.

I wrote **13 business questions** for the database to answer, in four themes:

- **Sales and pricing:** best-selling categories and brands, days to sell, final vs. original price, offer acceptance rate
- **Buyers and sellers:** top sellers, repeat buyers, where buyers are located, how often buyers buy bundles
- **Engagement and timing:** whether likes and shares make items sell faster, sales by day and month
- **Trends over time:** month-to-month sales, rising and falling categories, repeat buying over the year

## Database design

![ER Diagram](er-diagram.png)

- **11 entities, 14 relationships** (Crow's Foot notation): Users, Category, Brand, Listing, Listing_Like, Listing_Share, Offer, Orders, Order_Item, Shipment, Review
- **Normalized to 3NF:** brand and category live in their own tables, the seller is found through listings rather than stored twice in Orders, and derived values like days to sell are calculated, not stored
- **Data dictionary** documenting all 68 attributes, with types, ranges and keys
- **Strong vs. weak relationships:** for example, Listing_Like uses a composite key (user_id, listing_id) so a user can like an item only once, while Listing_Share has its own ID because an item can be shared many times

### Business rules the database enforces
- CHECK constraints: prices must be positive, a sale price can't exceed the asking price, ratings must be 1–5
- Triggers: a buyer can't make an offer on their own item, a listing can have only one accepted offer, and a listing can be in only one active order
- Cancelled and returned orders are kept for history but left out of sales totals

### User views and permissions
9 views for three kinds of users:
- **Buyer:** Items for sale, My orders, My offers
- **Seller:** My closet, Offers on my items, My sales
- **Analyst:** Sales, offer and engagement reports (read-only, IDs only, with no usernames or emails, to protect privacy)

Only administrators can delete data. Everyone else changes a status, so no history is lost.

## Analysis queries and findings

| Query | Technique | Finding (sample data) |
|---|---|---|
| Offer acceptance by category | Conditional aggregation (SUM / CASE) | 33% of offers accepted, at about 75–82% of the asking price |
| Monthly sales trend | CTE + LAG window function | $3,404 in sales over the year; one luxury bundle caused an August spike |
| Repeat buyers | GROUP BY / HAVING + correlated subqueries | 8 repeat buyers; Handbags was the most common top category |
| Likes and shares vs. speed of sale | Derived tables + CASE grouping | High-engagement items sold in 5.6 days on average, vs. 32.5 days for low engagement |

## Transactions and concurrency demos

I demonstrated live, with two MySQL Workbench sessions, how the database handles two users acting at the same moment:

1. **Two buyers, one item:** Buyer A starts a purchase without committing. Buyer B's purchase of the same item waits because MySQL locked the row. When Buyer A commits, a trigger rejects Buyer B's order. No double sale.
2. **Offer and accept:** A buyer's uncommitted offer is invisible to the seller (isolation). After COMMIT, the seller sees it and accepts it. When the seller tries to accept a second offer on the same item, a trigger refuses it.

## Web interface

A simple front end built with HTML, CSS and JavaScript, with a small Node.js server that runs the SQL against MySQL, since a browser can't connect to MySQL directly.

## What I learned

Most database work happens before writing any SQL: deciding what goes in each table, how the tables connect, and how to stop two users from making conflicting changes.

## Files

| File | Contents |
|---|---|
| `schema.sql` | Table definitions, keys, constraints, triggers and views |
| `sample_data.sql` | Sample data (about one year of U.S. activity) |
| `queries.sql` | Analysis queries |
| `er-diagram.png` | ER diagram |
| `data_dictionary.pdf` | Full data dictionary |
| `presentation.pdf` | Final presentation slides |

*All data is made-up sample data created for this class project. It is not real Poshmark data.*
