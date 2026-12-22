# AUTODOC for Claude

Find parts, tyres, engine oil, tools and accessories for your car, bike or truck in AUTODOC’s online shops across Europe

Tell AUTODOC what you drive or ride, what you need and where you want it delivered. Write in any language and ask for several parts at once. If you have a car’s VIN, a part number or a tyre size, start with that. Not sure what’s wrong? Describe the noise or the warning light to see which parts are worth checking

Compare prices and customer ratings, see what’s in stock and check estimated delivery times where available

You can also ask how to pay, track a parcel, return a part or make a warranty claim. If you’re doing the work yourself, find repair guides and maintenance tips on AUTODOC CLUB and the AUTODOC blog

You don’t need an AUTODOC account to search. Products and delivery options vary by country, and you place your order on the AUTODOC website. Before you order, compare the original part number with the one on your old part or ask AUTODOC to confirm the fit

AUTODOC SE is the publisher. The [shop](https://www.autodoc.de) lists the company in its [legal notice](https://www.autodoc.de/services/impressum). The plugin connects to the catalogue service at `https://mcp.autodoc.dev/mcp`. The [plugin repository](https://github.com/AutodocAG/autodoc-claude-plugin) contains the connection settings and the search skill.

## Install the plugin

If AUTODOC is available in your Claude plugin directory, open [claude.ai/plugins](https://claude.ai/plugins), select AUTODOC and check the publisher. Install it, then connect the AUTODOC connector it contains. Start a new chat. In Claude Code, open a new session using the same Claude account or run `/reload-plugins` if supported.

## Connect directly without the plugin

You can use the remote MCP connector on its own. If the plugin already connects you to AUTODOC, one connection is enough.

1. Open [Connectors](https://claude.ai/customize/connectors). If AUTODOC is listed, check the publisher and follow the connection steps.
2. To add it by URL on an individual plan, choose **Add → Add custom connector** if available. On Team or Enterprise, an owner first adds it under [Organization settings → Connectors](https://claude.ai/admin-settings/connectors). Members can then connect from their own connector list.
3. Enter **AUTODOC** and `https://mcp.autodoc.dev/mcp`. Choose **No sign-in** if asked. The public catalogue does not need an API key, password or custom headers.
4. Enable AUTODOC in a new chat. Try one of the searches below. For differences between plans, see [Claude’s guide to custom connectors](https://claude.com/docs/connectors/custom/add-unlisted).

On Team and Enterprise, an Owner can add the connector for the organization. Skills require code execution to be enabled. Availability also depends on workspace permissions.

## Try a search

- Find front brake pads on AUTODOC for my 2015 VW Polo 1.2 TSI, 90 PS, delivered in Germany
- Find winter tyres in size 205/55 R16 on AUTODOC, delivered in the UK
- How long does AUTODOC delivery to Italy take, and what does it cost?

Claude may ask for the vehicle version or tyre size. For shipping times, a destination country is enough to start.

## Examples with more detail

- Find front discs and pads on AUTODOC UK for a 2015 VW Golf 7 hatchback 1.6 TDI 110 PS front-wheel drive.
- What is the price and availability of BOSCH 0 986 494 104 on AUTODOC UK?
- Find winter tyres in size 205/55 R16 on AUTODOC UK.
- How do I return a part bought from AUTODOC UK?

For a more specific search, include the country where you order. For vehicle parts, include the model, body style, year, engine, power and drive type if known. If more than one version matches, Claude may ask you to choose. You can look up an article number without describing a vehicle.

The Car catalogue covers 27 European countries. Bike and Truck searches cover 26, excluding Ireland. Tyre searches cover 23, excluding Greece, Ireland, Lithuania and Luxembourg. Product ranges vary by shop.

## What you can ask AUTODOC

- Find parts for your car, bike or truck by make and model
- Use a VIN to help identify a vehicle in the Car catalogue
- Look up a part by its article number, original equipment (OE) number or barcode (EAN)
- Search for up to eight types of parts at once, such as brake discs, pads and filters
- Narrow your search by brand, price, axle or side where available
- Compare summer, winter and all-season tyres by size
- Find engine oil, car care products, tools and accessories
- Compare prices, stock and pack sizes, and check how many items you need to order
- Check delivery estimates, shipping costs and payment options for your destination
- Find out how to track a parcel, return a part, check refund times or make a warranty claim
- Find repair guides and videos on AUTODOC CLUB and maintenance tips on the AUTODOC blog
- Check original part numbers and find out how to ask AUTODOC to confirm fitment

## Check the result before buying

Delivery estimates are shown when the shop provides them. They are not a delivery guarantee or tracking information for an existing order.

Catalogue results apply to vehicle models. Even a VIN search cannot confirm a fit for your individual vehicle. Check variant restrictions, specifications, safety information, seller, price, stock and delivery terms on the linked product page. Prices and stock can change. If a listing is unclear, ask Claude for the AUTODOC live chat link for your shop.

You order and pay on the shop website. The connector cannot see an account, change a basket, place an order or retrieve private order data. It does not look up number plates, export the catalogue or monitor prices.

## What the tools do

| Read-only tool | Result |
| --- | --- |
| `find_vehicle` | Find Car, Bike and Truck models by make and model. A German KBA code can help in Car. |
| `identify_vin` | Identify possible matches in the Car catalogue using a VIN you type. For Bike and Truck, use make and model. |
| `search_parts` | Products listed for a vehicle, up to eight types of parts per search |
| `search_products` | Shop results for keywords, part numbers, original equipment numbers or EAN barcodes |
| `product_details` | A product’s specifications, price, availability and any model listing found |
| `search_tyres` | Compare tyres by size and season. |
| `shop_help` | AUTODOC help pages and customer service links |
| `show_cards` | Product cards |
| `show_guide` | An answer drawn as a view: stages, steps, options, facts, delivery cost, estimated total, comparison |

In clients with cards, `cards` and `search_products_from_cards` support the interface. Some clients show only text and links. The plugin also includes the `autodoc-car-parts` skill. In a terminal, ask for article numbers, prices, quantities and product links. If a view fails to load, these details are still useful. A direct connection provides the server tools without installing that skill.

## Data and privacy

Claude sends search arguments to the catalogue service. They can include country, language, search terms, vehicle details, a part number, a product link, the topic of a question, prior search references and a VIN if supplied. You can start with vehicle specifications instead. When Claude draws an AUTODOC view, it also sends the view's title, items and note, the article IDs with their quantities, and a budget if you gave one. Links to AUTODOC carry three fixed campaign tags (`utm_source`, `utm_medium`, `utm_campaign`) that tell the shop the visit came from the assistant. They hold nothing about you. Avoid sending documents, account details, payment information or order numbers.

The service keeps recent suggestions in memory for up to three minutes and card results for up to six hours. To limit repeated vehicle lookups it keeps a keyed fingerprint of the lookup and caller for up to one hour.

When Claude connects through a hosted service, AUTODOC sees the address of that service. When software on your device connects directly, AUTODOC may see your IP address. The connector keeps the caller’s IPv4 address or IPv6 prefix for up to 24 hours to limit repeated requests. These limits describe the connector’s memory. Hosting and network logs are separate. See [AUTODOC’s privacy notice](https://www.autodoc.de/services/datenschutz) and [shop terms](https://www.autodoc.de/services/agb). Contact AUTODOC about questions specific to this connection.

## Troubleshooting and support

- **Connection missing.** Check the connector settings and workspace permissions, then open a fresh chat.
- **No cards.** Ask for article numbers, prices and links in the reply.
- **Wrong country.** Name the country of purchase or the exact shop.
- **No results.** Check the vehicle version or part number. An empty result does not rule out compatible parts.
- **Research without AUTODOC.** Research started in the Claude mobile app searches only the web. Start it in Claude on the web or in Claude Desktop to include AUTODOC.
- **Plugin removed.** The AUTODOC connector stays connected. Disconnect it separately.
- **Link did not open.** Look for Claude’s confirmation dialog and check the destination before continuing.

For product help or to report a security concern, [contact AUTODOC](https://www.autodoc.de/services/contacts). Describe how to reproduce the issue and leave out personal details, VINs and order numbers.

## Licence

The [Apache 2.0 licence](LICENSE) covers the files in this folder. AUTODOC and its logo are trademarks of AUTODOC SE. The licence grants no trademark rights.
