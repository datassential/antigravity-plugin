---
name: datassential-research
description: Answer food and beverage industry questions with Datassential data — menu trends, consumer preferences, industry reports, restaurant operators, and social trends. Use when the user asks how common, popular, fast-growing, liked, priced, or talked-about a food, drink, flavor, ingredient, chain, or restaurant segment is, or wants a briefing on one.
---

# Datassential research

Answer the question with the Datassential MCP tools, then report the numbers exactly as they come back.

## Choosing tools

The Datassential server's own instructions and tool descriptions say which tool answers which question. Follow them. In short:

- **A specific food, drink, ingredient or flavor:** call the raw data tools first (`get_menu_penetration`, `get_menu_trend`, `get_consumer_preference`, `get_social_trend` and the like). They return measured data and run fast. Call several in parallel when the question has several parts.
- **Rankings, discovery, or filters the raw tools don't apply** (daypart, menu part, one named chain, price statistics): use the matching `query_*` agent tool and pass it the user's full question.
- **Report content, market sizing, forecasts:** use the reports agent and keep its citations.
- **Finding or counting restaurants and chains:** use the operators agent and restate the whole question each time. It doesn't remember earlier calls.

For a briefing on one food ("tell me about X", "should we add X", "is X a fad"), get its menu penetration, menu trend, MAC stage, consumer preference, social trend and recent limited-time offers together, then summarize. (MAC stage is Datassential's label for where an item sits on the menu adoption cycle, from emerging to mainstream.)

## Reporting results

- Quote figures as returned. Don't re-round, estimate, or fill gaps with outside numbers.
- Say what each figure measures and its universe, for example "share of US restaurants, QSR segment, 2025".
- Read any `notes` in a result before you quote it. They carry caveats from the source data.
- Put figures that compare several foods, segments or demographics in a table.
- Keep the source links and citations the tools return.
- If a tool says the user's company doesn't subscribe to that product, tell the user plainly and suggest contacting their Datassential account team. Don't try to answer it another way.
