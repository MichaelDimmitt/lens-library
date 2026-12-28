# Transactions

Categories for transactions, inside their groups.

1. Income
    1. Paychecks
    2. Interest
    3. Business Income
    4. Dividends & Capital Gains
    5. Other Income
2. Gifts & Donations
    1. Charity
    2. Gifts
3. Auto & Transport
    1. Auto Payment
    2. Public Transit
    3. Gas
    4. Auto Maintenance
    5. Parking & Tolls
    6. Taxi & Ride Shares
4. Housing
    1. Mortgage
    2. Rent
    3. Home Improvement
5. Bills & Utilities
    1. Garbage
    2. Water
    3. Gas & Electric
    4. Internet & Cable
    5. Phone
6. Food & Dining
    1. Groceries
    2. Restaurants & Bars
    3. Coffee Shops
7. Travel & Lifestyle
    1. Travel & Vacation
    2. Entertainment & Recreation
    3. Personal
    4. Pets
    5. Fun Money
8. Shopping
    1. Shopping
    2. Clothing
    3. Furniture & Housewares
    4. Electronics
9. Children
    1. Child Care
    2. Child Activities
10. Education
    1. Student Loans
    2. Education
11. Health & Wellness
    1. Medical
    2. Dentist
    3. Fitness
    4. Haircuts & Grooming
12. Financial
    1. Loan Repayment
    2. Financial & Legal Services
    3. Financial Fees
    4. Cash & ATM
    5. Insurance
    6. Taxes
13. Other
    1. Uncategorized
    2. Check
    3. Miscellaneous
14. Business
    1. Advertising & Promotion
    2. Business Utilities & Communication
    3. Employee Wages & Contract Labor
    4. Business Travel & Meals
    5. Business Auto Expenses
    6. Business Insurance
    7. Office Supplies & Expenses
    8. Office Rent
    9. Postage & Shipping
15. Transfers
    1. Transfer
    2. Credit Card Payment
    3. Balance Adjustments
    4. Buy
    5. Sell

## Source

- Category names: [daily-spend](https://github.com/MichaelDimmitt/daily-spend), `logic.js`, which has most of them as a flat list.
- Groups, and the names daily-spend lacks: two unofficial copies of Monarch's defaults, [moneyflow v0.8.0](https://github.com/wesm/moneyflow/blob/v0.8.0/moneyflow/categories.py) and [Bankr pull request 17](https://github.com/jxmauricio/Bankr/pull/17).
- Not checked against Monarch's own [Default Categories](https://help.monarch.com/hc/en-us/articles/360048883851-Default-Categories) page.

Where they differ:

- *Haircuts & Grooming* is only in daily-spend, so its group here is a guess.
- *Dividends & Capital Gains*, *Buy* and *Sell* are only in Bankr.
- *Gifts* is *Gift* in daily-spend.
- The *Other* group is *Uncategorized* in moneyflow.

Inspired by Monarch, with some of my slight modifications.
