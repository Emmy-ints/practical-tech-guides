# Lookup Functions in Spreadsheets: Matching Data Without Copying It By Hand

## What a lookup does

A lookup finds a value in one column and returns a related value from the same row. It is used for prices, names and codes that are stored in another table.

Lookups keep one source of truth.

## Use an exact match

Set the function to exact match unless you need an approximate result. In Excel, XLOOKUP uses exact match by default, while VLOOKUP needs FALSE as its last argument. Approximate matching can return wrong values when the list is not sorted.

Check what the formula returns when a value is missing.

## Avoid common errors

Errors often come from extra spaces, numbers stored as text or a changed column order. Clean the source data first.

Use named ranges to make the formula easier to read.

## A worked example

A stock sheet looks up product prices from a second tab using exact match. When a product code is missing, an error message appears, which prompts the team to add the missing item.

## Common mistakes to avoid

Using approximate match on unsorted data, and leaving extra spaces in codes, cause wrong results. Do not copy values when a lookup would keep them linked.

## Final thoughts

An exact lookup on clean data gives reliable results and keeps one source of truth. For a short definition, see the lookup function entry on [SoftwareSolutions.net](https://softwaresolutions.net/).
