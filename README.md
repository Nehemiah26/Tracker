# Mini Inventory Tracker

A small browser-based inventory application built with HTML, CSS and vanilla JavaScript.

## Features
- Create inventory items with a required name and category.
- Validate quantity as a whole number greater than or equal to zero.
- View all items, search by item name, and filter by stock status.
- Edit item details and adjust quantity.
- Release one unit from stock and delete items.
- Dashboard totals for items, units, low-stock items and out-of-stock items.
- Export a CSV report that can be opened in Microsoft Excel.
- Print the inventory report or choose “Save as PDF” in the browser print dialog.
- Save data in browser Local Storage.

## Requirements
A modern web browser (Chrome, Edge, Firefox or Safari). No server or package installation is required.

## Run locally
1. Download and extract the ZIP file.
2. Open the `index.html` file in a web browser.
3. Add inventory items using the form.

## Stock status rule
The application calculates status automatically from quantity:
- 0 = Out of Stock
- 1 to 5 = Low Stock
- 6 or more = In Stock

## Trade-offs and shortcuts
- Local Storage is used instead of SQLite or a server database. Data stays in the same browser on the same device and is not shared between devices.
- CSV is used for Excel-compatible export instead of generating a native `.xlsx` workbook.
- PDF output uses the browser's print feature instead of a dedicated PDF library.
- The task is a small single-user demonstration, so login and authentication are not included.
- Stock status is calculated from quantity to avoid inconsistent values. The status dropdown is displayed for clarity, but the saved status follows the quantity rule.

## Suggested walkthrough
1. Add an item and show required-field and quantity validation.
2. Search for an item and filter by stock status.
3. Edit the item name/category and save.
4. Use + and − to adjust quantity; use “Release 1” to issue one unit.
5. Delete an item and confirm the dashboard updates.
6. Export CSV and print/save a PDF report.
7. Refresh the page to show that Local Storage retains the data.
