Welcome to the bvb_finance wiki!

# bvb_finance App
Provides information about companies listed on Bucharest Stock Exchange
It only racks those companies that are part of a use portfolio

## App organization
It is organized around many endpoints:
1. /financial_reports
2. /market_cap
3. /portfolio

## /financial_reports Endpoint
Information provided around this endpoint uses a portfolio of companies for which reporting information is extracted from the stock exchange
See the section about `portfolio_companies.json` on the structure of the portfolio data file

Financial Reports posted on the stock exchange are searched for each company in portfolio based on the following options:
 - today
 - this week
 - this month

Once an option is chosen and the corresponding *Confirm Choice* button is pressed a table is rendered containing available documents
All documents in the table can be saved locally, all at once.

The saving location relative to repository root directory is `portfolio_data/financial_reports`
[[https://github.com/ldfdev/bvb_finance/blob/main/docs/img/financial_reports_get_reports_buttons.png|alt=financial_reports_get_reports_buttons]]
Based on the chosen option a confirmation message appears indicating the range based on which financial reports are searched, similar to 
__You have chosen start date 01.08.2024 00:00:00 & end date 16.08.2024 23:59:59__

On completion the table looks like
[[https://github.com/ldfdev/bvb_finance/blob/main/docs/img/financial_financial_reports_table_on_completion.png|alt=financial_reports_table_on_completion]]
Table can be sorted on each column
[[https://github.com/ldfdev/bvb_finance/blob/main/docs/img/table_sortable_columns.png|alt=table_sortable_columns]]
Its content can also be saved as csv from the top left *Export* button

Finally a Calendar of future financial reports is available for the companies in portfolio
[[https://github.com/ldfdev/bvb_finance/blob/main/docs/img/calendar_table.png|alt=calendar_table]]

By default calendar table is sorted by date and ticker