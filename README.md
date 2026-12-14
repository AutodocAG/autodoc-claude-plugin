# AUTODOC for Claude

Find parts, tyres, engine oil and accessories for your car, van, motorcycle or truck, and compare what AUTODOC's shop in your country lists for your model.

Tell Claude your country, vehicle and what you need. Search for one part or up to eight types of parts for a service or repair. You can also use a part number, the vehicle manufacturer's original number or a barcode (EAN).

Compare brands, prices including VAT, stock and delivery times where available. Check the vehicle version and any restrictions on the product page before ordering. Ask about delivery, payment or returns to get answers from AUTODOC's help pages.

AUTODOC has sold vehicle parts online since 2008, with shops in 27 European countries. No account is needed to search. When you have chosen, you order on the AUTODOC website.

## Install

After publication in the directory, use the following steps.

- claude.ai, Claude Desktop and Cowork: add AUTODOC from the directory (Customize > Plugins), then connect the AUTODOC connector on the plugin's Connectors tab.
- Claude Code: it appears in your next session on that account (or run `/reload-plugins`).

## What you can ask

- "Front brake pads for my 2015 VW Polo 1.2 TSI, 90 PS."
- "Oil filter for my 2019 Yamaha MT-07, 75 PS."
- "Winter tyres 205/55 R16."
- "Which engine oil for my 2017 Skoda Octavia 3 2.0 TDI, 150 PS?"
- "My front brakes squeak when I stop. What should I replace on my 2014 Ford Focus hatchback 1.6, 125 PS?"
- "How do I return a part I bought from AUTODOC?"

## What the tools do

Every tool only reads: none places an order, changes a basket or sees an account.

| Tool | What it does |
| --- | --- |
| `find_vehicle` | Finds your vehicle from make, model, year and engine, or the HSN and TSN codes on a German registration document |
| `identify_vin` | Identifies a car or van from its VIN (on the registration document) |
| `search_parts` | Lists the parts AUTODOC has for your vehicle: one part or up to eight types of parts for a service or repair |
| `search_products` | Searches the shop by words, part number, OE number or barcode |
| `product_details` | Gives one product's details, and whether AUTODOC lists it for your vehicle |
| `search_tyres` | Finds car and van tyres by size and season |
| `shop_help` | Gives AUTODOC's own help pages and live chat for orders, returns, delivery and payment |
| `show_cards` | Shows the cards of each further part when you ask for several parts at once |

Two more, `cards` and `search_products_from_cards`, only update the product cards on screen. The skill `autodoc-car-parts` guides Claude through catalogue searches.

## What it is not for

- Collecting the catalogue in bulk, exports or price monitoring.
- Orders: Claude cannot place or see them; it gives you AUTODOC's help pages and live chat.
- Number plates: they are not looked up.
- A check that a part fits your own vehicle: AUTODOC lists parts for a vehicle model.

## What is sent

For each search, Claude sends the AUTODOC connector (https://mcp.autodoc.dev/mcp) only what the search needs: your vehicle (make, model, year, engine, details from the registration document or the VIN), the part and where on the vehicle, your answers to its questions, the parts already searched in this chat, a part number or an AUTODOC product link, the subject of a question to AUTODOC (such as returns or an order's status), and your country and language. The conversation itself is not sent. The connector keeps recent part searches in memory for up to three minutes and product card results for up to six hours. To limit abuse, it uses the connecting client’s IP address for up to 24 hours. For a hosted assistant this is the platform’s address. For a direct connection it can be your device’s address.

Privacy policy: https://www.autodoc.de/services/datenschutz

## Troubleshooting

- Claude says the connector is not connected: open Customize > Plugins > AUTODOC > Connectors and connect it, then start a new chat.
- No cards: some apps show text only, with the products' prices and links.
- Another country's shop: name your country or the shop, such as "autodoc.co.uk".
- No parts for your vehicle: add the engine, its power or the year, or the VIN of a car or van.

## Support and security

- Support: https://www.autodoc.de/services/contacts
- Help center: https://help.autodoc.de
- Report security issues through the [contact page](https://www.autodoc.de/services/contacts). Describe how to reproduce the issue and omit personal details, VINs and order numbers.

## Licence

Apache-2.0 (`LICENSE`), for the files of this folder. AUTODOC, its name and logo are trademarks of AUTODOC SE; the licence grants no rights to them.
