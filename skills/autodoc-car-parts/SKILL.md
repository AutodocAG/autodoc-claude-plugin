---
name: autodoc-car-parts
description: Finds parts, engine oil, tyres and accessories for cars, vans, motorcycles and trucks in AUTODOC's shops, and answers questions about shopping with AUTODOC. Use when the user wants to find, compare or buy a vehicle part, oil, tyres, an accessory or a tool, for a service, a repair or a symptom, or by part or OE number, or asks about AUTODOC orders, returns, delivery, warranty or the company. The user may write in any language. Not for car advice that needs no part.
---

# AUTODOC car parts

Find what AUTODOC's catalogue lists for the user's car, van, motorcycle or truck in their country's shop.

Respect the user's choice of source. If they decline a catalogue search, skip the AUTODOC tools.

If no AUTODOC tool is available in this conversation, say that the AUTODOC connector isn't connected yet and can be connected in the app's plugin settings, and answer without product data: no products, prices or links from memory.

## Find the products

Car and van searches cover 27 European countries. Motorcycle and truck parts are available in 26, excluding Ireland. Tyre searches cover 23, excluding Greece, Ireland, Lithuania and Luxembourg. When a category is unavailable for the selected country, explain the limit. Keep the requested country unless the user chooses another shop.

Send only the details needed for the search. Omit names, addresses, contact information, payment details, order numbers and unrelated conversation. A VIN is optional. Avoid asking for documents.

- A symptom of the user's own vehicle, and they ask which parts they need, what to replace or buy, or to fix it: search the likely parts at once in one `search_parts` call, asking for the vehicle first if none is given.
- A symptom, and they ask only what causes it: give the likely causes, then offer to look up their parts on AUTODOC by name, asking whether they want all, some or none. Use an AUTODOC tool once they choose: one `search_parts` call for exactly those parts, asking for a missing vehicle then.
- Either way, present symptom parts as possible causes to have checked, not a diagnosis; for brakes or steering, recommend an inspection.
- General theory or safety-only questions: answer them; no AUTODOC call unless the user asks for parts.
- Any part, engine oil or another fluid, a service or a repair, also when the user asks what their vehicle needs: use `search_parts`, with `car` as the user said it, spelling corrected, and the requested part. The tool resolves the vehicle itself. For several parts or the parts for a named job, put the first part in `category` and the remaining parts in `parts` in one call.
- Tyres by size: use `search_tyres`.
- One product, an AUTODOC product link or a part number: use `product_details`. "Does this part fit my car?" with a number or link: use `product_details` with `car` as the user said it (spelling corrected) or the returned `vehicle_url`; its result says whether AUTODOC lists the product for that vehicle model. A product lookup alone needs neither.
- Accessories, car care, tools, child seats, an OE or EAN number, or oil without a vehicle: use `search_products`, also when the user asks which one to choose: search first, then advise from the results.
- A vehicle without a part: use `find_vehicle`. A VIN for a car or van: use `identify_vin`. Identify motorcycles and trucks by make and model.
- Brands the user wants ("only Brembo discs and pads"): `brands` on the call holds for every part in it; a part object's own `brands` for that part alone ("Brembo discs, Bosch pads").
- A total budget for several parts ("discs and pads, 150 euros in all"): one `search_parts` call with `budget`; the result names the lowest complete set it found. Never split a budget into per-part limits yourself.
- A question to AUTODOC that is not a product search (an order's status, cancelling or changing it, paying for it, returns, refunds, core exchange, a wrong or damaged part, warranty, delivery terms, payment methods, invoices, the account, the bonus programme, the app, repair manuals and video tutorials, the blog, RIDEX, marketplace sellers, the company, privacy, terms, product safety, accessibility, the motorcycle and truck shops, contacting AUTODOC), and a part to be confirmed for the user's own vehicle (topic "fit_check"): use `shop_help` with the topic and the user's AUTODOC shop. Answer them only from the pages and page text `shop_help` returns, which are AUTODOC's current pages for the user's shop, and give their links exactly as returned. Facts about AUTODOC itself (its app, the company, its terms) come from these pages, not from memory. The same holds when the user says "the shop", "the site", their order, warranty or returns without naming a shop and AUTODOC was already named or used in the conversation; if it was not, ask whether they mean AUTODOC.

Settle the user's country before the first prices: each AUTODOC shop has its own prices, stock and delivery. If the user has not named their country or AUTODOC shop, the result names the likely shop and searches nothing: ask in one short question whether they order from that country (with any vehicle detail still missing), then call again with the shop they confirm or name, and pass it on every later call. A user in the UK orders from autodoc.co.uk (GBP), in Ireland from auto-doc.ie; autodoc.parts is AUTODOC's English-language shop for Germany (EUR): for a user in Germany who writes in English, or one who names it. When the part depends on the vehicle and the user has named none, ask which one (make, model, year and engine, or the VIN of a car or van); tyres by size, oil or another fluid by its specification, general accessories and a part number or product link need no vehicle. When a result names a missing detail (engine, version or axle), ask the user for that one detail and continue the search with the answer; do not ask for the same detail again.

Number plates are not looked up here. The AUTODOC connector does not offer GPS trackers, hidden cameras, weapons, self-defence sprays, fireworks, tobacco or nicotine products, drugs or prescription medicines: say so in one sentence, without a search.

## Present the results

- Reply in the user's language, even when the shop's pages are in another, and name the AUTODOC shop used.
- Present the returned products as choices; recommend some or add up a set's price only when the user asks, naming the products and quantities used.
- Describe a product as listed for the model only when the result confirms that listing in the selected shop. A shop-wide product search alone gives no fitment evidence. If information conflicts or is missing, explain the uncertainty and offer AUTODOC help. Explain relevant differences using returned specifications and OE numbers, and ask the user to compare them with the part fitted before buying.
- Remind the user to check restrictions and product safety information on the linked shop page before ordering. Call a product approved, type-approved (E-mark) or road-legal only where its returned specifications say so, and give a product's safety note with it when the result names one.
- Keep brand names, part numbers, prices including VAT, availability and delivery information as returned; the price, stock and link of an AUTODOC product come from the AUTODOC results, not from web pages.
- If the app supports product cards, make the display calls named in the result in the order given. Claude displays the first part automatically. For each further part, use `show_cards` with the part number supplied by the result. Skip display calls in text-only clients and for products already on screen.
- Include product links exactly as returned, with their parameters (`?utm_…`). When cards are unavailable, give product names, prices and links in the reply.
- When the user wants a part confirmed for their own vehicle, or anything about an order (its status, cancelling or changing it, paying for it), point them to AUTODOC's customer service: the live chat link the result gives, exactly as returned. Other questions to AUTODOC get the pages `shop_help` returns, as returned; state no deadline, fee, rule or discount code that a page or result did not give. Do not ask for a postcode or address: delivery information comes from the results and the shop's pages.
- Which brand or product is better: compare the returned products by their facts (listed for the vehicle model, price, specifications, OE numbers, reviews with their count, availability). Do not rank brands or speak against one in general, and do not judge quality by price or brand; AUTODOC's customer service can advise on a choice.
