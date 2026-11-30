# Electric fat bikes: specs and prices (open data)

A free, regularly updated dataset of electric fat bikes: manufacturer specifications, shop prices with the date they were seen, and a daily price log. Maintained for RentFatBike.com, an independent fat bike guide.

Home page of the dataset: https://rentfatbike.com/open-data/
Price changes as they happen: https://rentfatbike.com/price-watch/

## Files

- data/fatbikes.json: all bikes, with specs, price, list price, the metrics we compute, the source link and the check date.
- data/fatbikes.csv: the same table, one row per bike, for spreadsheets.
- data/price-history.csv: one row per bike per day a price was seen: date, bike_id, bike, currency, price, list_price, in_stock.
- data/rental-providers.json and data/rental-providers.csv: fat bike rental providers in the Netherlands, each re-checked every day on its own site and listed only while its page mentions fat bikes for rent. Fields: name, place, region, url, electric_fat_bike_mentioned, first_seen, last_checked. No prices.

A GitHub Action copies the files from https://rentfatbike.com/data/ every day and commits them when something changed. The files carry their own check date.

## Fields

fatbikes.csv columns: id, brand, model, merchant, market (us or eu), currency, price, listPrice, whPer100 (battery Wh per 100 units of price), nmPer100 (torque Nm per 100 units of price), pricePerWh, discountPct, motor, torque_nm, battery_wh, top_speed_kmh, range_km_claimed, tires, brakes, suspension, gears, frame, weight_kg, payload_kg, source (the product page the figures came from), checked (the date we looked).

An empty field means the manufacturer does not state it. We never fill in a value we did not see.

## Honest limits

- These are claims by manufacturers and shops. We have not tested any bike.
- Range is a best case figure from the manufacturer. Wide tires, cold, hills and heavy riders often cut it by half.
- Prices are shop prices on the stated date. Checkout discount codes, tax and shipping per country are not visible to us.
- Prices in dollars are US shop prices, prices in euros are European shop prices.
- The price log starts on the first date in data/price-history.csv. We know nothing before that.

A snapshot of 30 November 2026 is also on Kaggle: https://www.kaggle.com/datasets/rentfatbike/electric-fat-bikes-specs-and-prices (not updated automatically; this repository is).

## Licence and how to cite

Creative Commons Attribution 4.0 (CC BY 4.0), see LICENSE. You may use the data commercially if you give credit.

Cite as:

RentFatBike.com, Electric fat bikes: specs and prices (dataset), https://github.com/holistis/fatbike-open-data, mirror of https://rentfatbike.com/open-data/, licence CC BY 4.0. Please add the check date of any price you quote.

CITATION.cff makes the "Cite this repository" button on GitHub work.

## Questions and corrections

If you find a wrong number, open an issue with the bike and the product page that shows the right one. Corrections to published numbers are made in the open.

github.com/holistis
